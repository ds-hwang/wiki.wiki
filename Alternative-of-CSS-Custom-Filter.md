# Summary
* Provide what vertex shader of CSS Custom Filter can do.
* All computations are executed in RAF.
* From cc's perspective, it is not very different from many layers with CSS Transform.

# Motivation
* CSS Custom Filter was dead, because of conflict of cc's architecture
 * Ubercomp don't want to execute CSS Custom shaders. it's new attack surface.
 * too many constraints to use it. who can know what can do?

# Some detail
## css vs element
* CSS Lattice dont imply any semantic, so it should be css feature.

## conflict free from cc?
* all computations are executed in javascript like webgl.
* however, trivial transform animation can be done in cc.

## expected example
### CSS Vertex filter
* asm is executed in RAF in isolate javascript context in main thread.
```
<html>
<head>                                                      
    ...   
<style>
#shaded {
    filter: vertex(url('wobble.asm')                               /* wobble effect */
                   40 40,                                         /* mesh lines/cols */
                   amplitude 60,                                  /* wobble strength */
                   amount 0.0);                                   /* effect amount */
    transition: filter ease-in-out 2s;
    ...;
}

#shaded:hover {
    filter: vertex(url('wobble.asm')
                   40 40, 
                   amplitude 60, 
                   amount 1.0);
}
</style>
</head>
<body>
    <div id="shaded">
        <div id="multi-col">
            <h2>The Creative Web</h2>
            <!-- Same as previous example -->
        </div>
    </div>
</body>
</html>
```
* asm source
```
void wobble(stdlib, a_position, amplitude, amount) {
    "use asm";
    const float rotate = 20.0;
    vec4 pos = vec4(a_position, 1.0);

    float r = 1.0 - abs((amount - 0.5) / 0.5);
    float a = r * rotate * PI / 180.0;

    mat4 rotateX(float a) {...}
    mat4 rotateY(float a) {...}
    mat4 rotateZ(float a) {...}

    mat4 rotX = rotateX(a);
    mat4 rotY = rotateY(a / 4.0);
    mat4 rotZ = rotateZ(a / 8.0);

    float dx = 0.01 * cos(3.0 * PI * (pos.x + amount)) * r;
    float dy = 0.01 * cos(3.0 * PI * (pos.y + amount)) * r;
    float dz = 0.1 * cos(3.0 * PI * (pos.x + pos.y + amount)) * r;

    pos.x += dx;
    pos.y += dy;
    pos.z += dz;

    return rotZ * rotY * rotX * pos;
}
```

* use same way to [css painting](https://drafts.css-houdini.org/css-paint-api/#paintrenderingcontext2d)

### CSS Lattice
```
<html>
<head>                                                      
    ...   
<style>
#particles {
  lattice: 40 40;
  lattice-attach: attach;
  lattice-entries: entry(0, 0, (0.1,0.1,0), (0.2,0.1,0), (0.1,0.3,0)) entry(0, 1, (0.2,0.1,0), (0.3,0.1,0), (0.2,0.3,0));
  transition: lattice-entries ease-in-out 2s;
  backface-visibility: hidden;
}

#particles:hover {
  lattice-entries: entry(0, 0, (0.1,0.2,0.2), (0.2,0.1,-0.1), (0.1,0.3,0)) entry(0, 1, (0.2,0.3,0), (0.3,0.2,0.2), (0.2,0.4,0));
}
</style>
</head>
<body>
<div id="particles"></div>
</body>
</html>
```

# CSS Shader Document of Adobe
 * [blink-dev : Intent to Implement: CSS Custom Filters (aka CSS Shaders)](https://groups.google.com/a/chromium.org/forum/?fromgroups=#!topic/blink-dev/cl05kpmPTRs)
 * [Filter Effects Module Level 1](https://dvcs.w3.org/hg/FXTF/raw-file/tip/filters/index.html#custom-filter)
 * [Introducing CSS shaders: Cinematic effects for the web](http://www.adobe.com/devnet/html5/articles/css-shaders.html)
 * [Getting started with CSS custom filters](http://alteredqualia.com/css-shaders/article/)
 * [Custom Filters Implementation Proposal in Chromium](https://docs.google.com/a/intel.com/document/d/1plAtevLg4179nEP32oOjeGI9SDxaGfy1TgnBPpPR2-c/edit)
 * [CSS Custom Filters Shader Validation and Rewriting](https://docs.google.com/a/intel.com/document/d/1Iq1-q3rTyOjVJA0hLp8GQDKgFTdSoLeF_5QhcWvEGTg/edit#heading=h.eejzm8x1ha1f)
 * [CSS Custom Filters Concerns and Resolutions for the Chromium Implementation](https://docs.google.com/a/intel.com/document/d/1qDGmAIXdShzO7J9o6_lrCENGgkq-gKWcOiGqERppHCo/edit)
 * [Shader Control Flow Analysis](https://code.google.com/p/mvujovic/wiki/ShaderControlFlowAnalysis)
 * [CSS Shaders Security](http://www.w3.org/Graphics/fx/wiki/CSS_Shaders_Security)
