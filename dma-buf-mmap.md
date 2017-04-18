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

* gem mmap
```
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

* system mmap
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