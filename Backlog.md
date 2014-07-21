Windows Canvas is a work in progress and is evolving rapidly. The goal of releasing this code 
in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists all the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two (we are using 2-week coding sprints), while things further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/WindowsCanvas/issues) using the "backlog suggestion" label.

* Add a test application; "everything" app
* Make sure we can build without Phone tools installed, using VS Express SKU, etc.
* Developers can set state on a drawing session (transform etc.)
* Consistent coordinate system between XAML and Canvas APIs (DIPs, pixels, rotation, high DPI)
* Create reference documentation
* Can draw to XAML swapchains
* XAML animated canvas control (makes it easier to draw to XAML swapchains)
* Animated canvas control Visual Studio template
* Figure out debug layer / error reporting mechanism
* Determine SAL annotation strategy and get all existing code inline with it
* Drawing function convenience overloads (allow passing x,y instead of Point, Color instead of Brush, etc.)
* Draw circle helper
* Draw triangle helper
* Easy way to load bitmaps
* Image/Bitmap brushes
* Linear and radial gradient brushes
* Can draw onto a bitmap
* Can draw to a command list
* Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
* Create a bitmap from WinRT projection of a DXGI surface
* Easy way to save bitmaps
* Read and write the pixels in a bitmap to/from the CPU
* Can draw to a CoreWindow swapchain
* Can draw to a virtual surface image source
* XAML virtual canvas control
* ICoreWindow VS template for app developers
* Geometry primitives (rectangle, ellipse, etc.)
* Path geometry
* Geometry operations (union, intersect etc.)
* Geometry realization
* Mesh geometry
* Layers
* Axis aligned clip
* Text layout
* I can measure the extents of some text
* Reconcile the various text direction / flow options between XAML and DWrite
* Simple custom font loading
* Publish Windows Canvas binaries, so developers won't have to compile the source themselves
* Generate IDL files from merged winmd that we can ship with our other published headers
* Easily apply image effects (blur, color filters, etc.) to graphics and media
* Consume built-in imaging effects
* Create custom imaging effects
* Matrix5x4 type (used for imaging color transforms)
* Make Windows Canvas available in a default Visual Studio install File/New
* Review code snippets and fill any holes
* Create samples
* Draw using floating point high precision color values (unlike WinRT color which is only 8 bit per channel)
* Inking
* High performance 2D sprites
* Rationalize WIC projections in WinRT
* All DWrite functionality is available in WinRT
* Get the contours of glyphs
* Easy way to save and restore state
* Push/pop scoped transforms
* Drawing offset and scaling factor is available to native code that needs to understand how things are translated
* Make sure our fast path drawing methods are as fast as possible
* Investigate optimizing exclusiveto interfaces to use static_cast rather than QI
* Projected exception for lost device
* Geometry tessellate
* Extracting the contents of a geometry
* Extracting the contents of a command list
* Printing
* Stereoscopic rendering
