# GEM design
* According to [GEM vs TTM](https://lwn.net/Articles/283793/)
* Keith Packard's introduction to GEM includes a document describing the API as it exists so far. There are a number of significant differences in how GEM does things. To begin with,  **GEM allocates graphical buffer objects using normal, anonymous, user-space memory**. That means that **these buffers can be forced out to swap when memory gets tight**. There are clear advantages to this approach, and not just in memory flexibility: it also makes the implementation of suspend and resume easier by automatically providing backing store for all buffer objects.
* **The GEM API tries to do away with the mapping of buffers into user space**. That mapping is expensive to do and brings all sorts of interesting issues with cache coherency between the CPU and GPU. So, instead, **buffer objects are accessed with simple read() and write() calls**. Or, at least, that's the way it would be if the GEM developers could attach a file descriptor to each buffer object. The kernel, however, does not make the management of that many file descriptors easy (yet), so the real API uses separate handles for buffer objects and a series of ioctl() calls.
* That said, it is possible to map a buffer object into user space. But then **the user-space driver must take explicit responsibility for the management of cache coherency**. To that end there is a set of ioctl() calls for managing the "domain" of a buffer; the domain, essentially, describes which component of the system owns the buffer and is entitled to operate on it. Changing the domains (there are two, one for read access and one for writes) of a buffer will perform the necessary cache flushes. In a sense, this mechanism resembles the streaming DMA API, where the ownership of DMA buffers can be switched between the CPU and the peripheral controller. That is not entirely surprising, as a very similar problem is being solved.
* This API also does away with the need for explicit fence operations. Instead, a CPU operation which requires access to a buffer will simply wait, if necessary, for the GPU to finish any outstanding operations involving that buffer.
* **The use of anonymous memory also raises some performance concerns: a first-person shooter game will not provide the same experience if its blood-and-gore textures must be continually paged in**. **Anonymous memory can also be high memory**, and, thus, not necessarily accessible via a 32-bit pointer. Some GPU hardware cannot address high memory; that will likely force the use of bounce buffers within the kernel. In the end, GEM will have to prove that it can deliver good performance; GEM's developers are highly motivated to make their hardware look good, so there is a reasonable chance that things will work out on this front.

# varioius mmap path
* dma-buf mmap
```
[  145.585728]  [<ffffffff9ed14245>] shmem_mmap+0x3d/0x79
[  145.585734]  [<ffffffff9ef9c2cb>] i915_gem_dmabuf_mmap+0xba/0xe7
[  145.585741]  [<ffffffff9efce60e>] dma_buf_mmap_internal+0xc6/0xcf
[  145.585748]  [<ffffffff9ed28985>] mmap_region+0x23a/0x438
[  145.585769]  [<ffffffff9ed28e51>] do_mmap_pgoff+0x2ce/0x332
[  145.585776]  [<ffffffff9ed185de>] vm_mmap_pgoff+0x88/0xd0
[  145.585783]  [<ffffffff9ed27820>] SyS_mmap_pgoff+0x9a/0xe6
[  145.585791]  [<ffffffff9ec06ecb>] SyS_mmap+0x22/0x24
[  145.585798]  [<ffffffff9f22e75c>] system_call_fastpath+0x20/0x25
[  145.585803] ---[ end trace bb07f152a29c822e ]---
```

* gem map ioctl (i.e. ./mmap_test -g)
```
//DRM_IOCTL_I915_GEM_MMAP
[  238.027138]  [<ffffffff8d114245>] shmem_mmap+0x3d/0x79
[  238.027144]  [<ffffffff8d128985>] mmap_region+0x23a/0x438
[  238.027150]  [<ffffffff8d128e51>] do_mmap_pgoff+0x2ce/0x332
[  238.027157]  [<ffffffff8d1185de>] vm_mmap_pgoff+0x88/0xd0
[  238.027163]  [<ffffffff8d11865b>] vm_mmap+0x35/0x37
[  238.027170]  [<ffffffff8d3474ea>] i915_gem_mmap_ioctl+0x5b/0x7f
[  238.027177]  [<ffffffff8d31e162>] drm_ioctl+0x2f2/0x421
[  238.027183]  [<ffffffff8d34748f>] ? __wait_seqno+0x49e/0x49e
[  238.027191]  [<ffffffff8d21f781>] ? ioctl_has_perm+0xa8/0xed
[  238.027198]  [<ffffffff8d156f4b>] do_vfs_ioctl+0x354/0x416
[  238.027205]  [<ffffffff8d157064>] SyS_ioctl+0x57/0x79
[  238.027212]  [<ffffffff8d62e75c>] system_call_fastpath+0x20/0x25
[  238.027218] ---[ end trace e0b22628a82ca39b ]---
```

* gem mmap (i.e. ./mmap_test -g -s)
```
// see map_gtt() in intel_bufmgr_gem.c in libdrm
// DRM_IOCTL_I915_GEM_MMAP_GTT first
[  416.498031]  [<ffffffff8d34b0ef>] i915_gem_mmap_gtt+0x4f/0x158
[  416.498037]  [<ffffffff8d34b215>] i915_gem_mmap_gtt_ioctl+0x1d/0x1f
[  416.498045]  [<ffffffff8d31e162>] drm_ioctl+0x2f2/0x421
[  416.498051]  [<ffffffff8d34b1f8>] ? i915_gem_mmap_gtt+0x158/0x158
[  416.498058]  [<ffffffff8d21f781>] ? ioctl_has_perm+0xa8/0xed
[  416.498065]  [<ffffffff8d156f4b>] do_vfs_ioctl+0x354/0x416
[  416.498071]  [<ffffffff8d157064>] SyS_ioctl+0x57/0x79
[  416.498078]  [<ffffffff8d62e75c>] system_call_fastpath+0x20/0x25
[  416.498084] ---[ end trace e0b22628a82ca3a1 ]---

// and then mmap
[   73.990607]  [<ffffffffb8b1f7d5>] drm_gem_mmap_obj+0x80/0x10f
[   73.990613]  [<ffffffffb8b1f8fb>] drm_gem_mmap+0x97/0xc3
[   73.990619]  [<ffffffffb8928938>] mmap_region+0x23a/0x438
[   73.990625]  [<ffffffffb8928e04>] do_mmap_pgoff+0x2ce/0x332
[   73.990631]  [<ffffffffb8918591>] vm_mmap_pgoff+0x88/0xd0
[   73.990638]  [<ffffffffb89277d3>] SyS_mmap_pgoff+0x9a/0xe6
[   73.990645]  [<ffffffffb8806ecb>] SyS_mmap+0x22/0x24
[   73.990652]  [<ffffffffb8e2e79f>] tracesys+0xe7/0xec
[   73.990658] ---[ end trace 7a0f5788d825809a ]---
```

* dumb mmap ioctl
```
[  522.491588]  [<ffffffff8d34b0ef>] i915_gem_mmap_gtt+0x4f/0x158
[  522.491596]  [<ffffffff8d34b0a0>] ? i915_gem_inactive_scan+0xac/0xac
[  522.491607]  [<ffffffff8d32dabc>] drm_mode_mmap_dumb_ioctl+0x33/0x35
[  522.491616]  [<ffffffff8d31e162>] drm_ioctl+0x2f2/0x421
[  522.491624]  [<ffffffff8d32da89>] ? drm_mode_create_dumb_ioctl+0x2f/0x2f
[  522.491635]  [<ffffffff8d21f781>] ? ioctl_has_perm+0xa8/0xed
[  522.491644]  [<ffffffff8d156f4b>] do_vfs_ioctl+0x354/0x416
[  522.491653]  [<ffffffff8d157064>] SyS_ioctl+0x57/0x79
[  522.491662]  [<ffffffff8d62e75c>] system_call_fastpath+0x20/0x25
[  522.491669] ---[ end trace e0b22628a82ca427 ]---

// and then go to drm_gem_mmap_obj
```

* system mmap
```
[  145.585728]  [<ffffffff9ed14245>] shmem_mmap+0x3d/0x79
[  145.585748]  [<ffffffff9ed28985>] mmap_region+0x23a/0x438
[  145.585769]  [<ffffffff9ed28e51>] do_mmap_pgoff+0x2ce/0x332
[  145.585776]  [<ffffffff9ed185de>] vm_mmap_pgoff+0x88/0xd0
[  145.585783]  [<ffffffff9ed27820>] SyS_mmap_pgoff+0x9a/0xe6
[  145.585791]  [<ffffffff9ec06ecb>] SyS_mmap+0x22/0x24
[  145.585798]  [<ffffffff9f22e75c>] system_call_fastpath+0x20/0x25
[  145.585803] ---[ end trace bb07f152a29c822e ]---
```

# Log
```
static int dma_buf_mmap_internal(struct file *file, struct vm_area_struct *vma)
{
...
	/* check for overflowing the buffer's size */
	if (WARN_ON(vma->vm_pgoff + ((vma->vm_end - vma->vm_start) >> PAGE_SHIFT) >
	    dmabuf->size >> PAGE_SHIFT)) {
		printk(KERN_ERR "****** %s %d: PAGE_SHIFT:%d bo_size:%zu"
			"vm_start:%lu vm_end:%lu vm_pgoff:%lu\n",
			__FUNCTION__,__LINE__, PAGE_SHIFT, dmabuf->size,
			vma->vm_start, vma->vm_end, vma->vm_pgoff);
		return -EINVAL;
	}
```
```
[  118.864403] ****** dma_buf_mmap_internal 94: PAGE_SHIFT:12 bo_size:20971520
 vm_start:134800872505344 vm_end:134800889913344 vm_pgoff:0
```