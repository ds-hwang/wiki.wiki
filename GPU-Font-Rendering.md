# SDF
## Generation of SDF bitmap avoiding edge defeat
1. Generate glyph contours via Freetype
1. Generate shadow glyph via [z=min((1-abs(x)),(1-abs(y)))](http://www.wolframalpha.com/input/?i=z%3Dmin%28%281-abs%28x%29%29%2C%281-abs%28y%29%29%29)
 * Above formula avoids edge defeat of SDF, but impossible :-1: via brute-force
 * Above formula converts circle to rounded rect.
 * [Gaussian z=e^(-x^2 -y^2)](http://www.wolframalpha.com/input/?i=z%3De%5E%28-x%5E2+-y%5E2%29), [Bilinear z=(1-abs(x))(1-abs(y))](http://www.wolframalpha.com/input/?i=z%3D%281-abs%28x%29%29%281-abs%28y%29%29)

## How about using glyph bitmap as SDF?
1. Generate glyph bitmap via Freetype
1. Use the bitmap as SDF bitmap.
1. Need to experiment

# Reference
# Reference
* Signed Distance Field
  * [Valve - Improved Alpha-Tested Magnification for Vector Textures and Special Effects](http://www.valvesoftware.com/publications/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf)
  * [Multi-channel signed distance field generator](https://github.com/Chlumsky/msdfgen)
  * [Real-Time Texture-Mapped Vector Glyphs](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.154.9948&rep=rep1&type=pdf)
  * [libGDX](https://github.com/libgdx/libgdx/wiki/Distance-field-fonts) implementation detail of valve's paper.
  * [GLyphy](https://code.google.com/p/glyphy/) is a signed-distance-field (SDF) text renderer. [Video](http://vimeo.com/83732058), [Slide](http://behdad.org/glyphy_slides.pdf)
  * [Freetype-gl](https://code.google.com/p/freetype-gl/)
  * [Anti-aliased Euclidean distance transform](http://vcl.itn.liu.se/publications/2011/GS11/edtaa_preprint.pdf)
* Vector Texture Maps
  * [Vector Texture Maps on the GPU - easy AA](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.101.2464&rep=rep1&type=pdf)
  * [Vector Texture Maps on the GPU - correct AA](http://alice.loria.fr/publications/papers/2005/VTM/vtm.pdf)
  * [WRATH](https://github.com/nomovok-opensource/wrath)
* Other Font technique
  * [Higher Quality 2D Text Rendering](http://jcgt.org/published/0002/01/04/paper.pdf) : Good gpu rendering history, and it explain how to translate sub-pixel layer by sub-pixel.
  * [Android Font Rendering](https://medium.com/on-coding/androids-font-renderer-c368bbde87d9)
  * [grid bezier vector textures with webgl demo](https://plus.google.com/109138967112018538317)
* Font general
  * [Adobe: Type rendering on the web series](http://blog.typekit.com/2010/10/05/type-rendering-on-the-web/)
  * [Hinting](https://www.typotheque.com/articles/hinting)
  * [Font Rasterization](http://www.antigrain.com/research/font_rasterization/) : subpixel + y-directional hinting.
  * [Subpixel rendering](https://www.grc.com/cleartype.htm)
* 2D Vector graphics via GPU
  * [Loop-Blinn Rendering Vector Art on the GPU](http://http.developer.nvidia.com/GPUGems3/gpugems3_ch25.html)
  * [Chapter 22. Fast Prefiltered Lines](http://http.developer.nvidia.com/GPUGems2/gpugems2_chapter22.html)
  * [OpenGL Tessellation via glu](http://www.songho.ca/opengl/gl_tessellation.html#winding_rules)
  * [Edge distance AA of WebKit](http://abandonedwig.info/blog/2013/02/24/edge-distance-anti-aliasing.html)
  * [Distance Approximations for Rasterizing Implicit Curves](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.62.4283&rep=rep1&type=pdf) : sd = f/gradient
  * [Nvidia path extentions paper](https://www.graphics.rwth-aachen.de/media/teaching_files/kilgard_2012_pathrendering.pdf)
  * [Gamma FAQ](http://www.poynton.com/GammaFAQ.html)