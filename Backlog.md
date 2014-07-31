Canvas is a work in progress and is evolving rapidly. The goal of releasing this code in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/WindowsCanvas/issues/new) using the "backlog suggestion" label.

1. Developers can set state on a drawing session
1. Consistent coordinate system between XAML and our API  (DIPs, pixels, rotation, high DPI)
1. Drawing function convenience overloads (pass x,y instead of Point, Color instead of Brush)
1. Draw circle helper
1. Define process for creating reference documentation and document types created so far
1. Draw triangle helper
1. Easy way to load bitmaps
1. Image/Bitmap brushes
1. Linear and radial gradient brushes
1. Can draw onto a bitmap
1. Can draw to a command list
1. Easy way to save bitmaps
1. Read and write the pixels in a bitmap to/from the CPU
1. Create a bitmap from WinRT projection of a DXGI surface
1. Geometry primitives (rectangle, ellipse, etc.)
1. Design for rationalizing different approaches to cacheable tessellation (geometry realization, mesh geometry, etc.)
1. Path geometry
1. Geometry operations (union, intersect etc.)
1. Geometry realization
1. Mesh geometry
1. Design for rationalizing layers and axis aligned clip
1. Layers
1. Axis aligned clip
1. I can draw a text layout
1. I can measure the extents of some text
1. Evaluate interop behavior of CanvasTextFormat once we have some more experience with using it
1. Reconcile the various text direction / flow options between XAML and DWrite
1. CanvasControl is available in the Visual Studio toolbox
1. Multiple CanvasControls should share a single CanvasDevice
1. CanvasControl should allow specific CanvasDevice to be selected by the user
1. CanvasControl calls DXGIDevice::Trim on application suspending
1. CanvasControl handles lost devices
1. Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
1. Use unbatched surface image source
1. Use batched surface image source where suitable (perf optimization)
1. CanvasImageSource - confusing behavior with multiple CreateDrawSession calls
1. Can draw to a XAML swapchain
1. XAML animated canvas control
1. Animated canvas control VS template for app developers
1. Can draw to a CoreWindow swapchain
1. ICoreWindow VS template for app developers
1. Can draw to a virtual surface image source
1. XAML virtual canvas control
1. Determine SAL annotation strategy and get all existing code inline with it
1. Figure out debug layer / error reporting mechanism
1. Simple custom font loading
1. Publish Windows Canvas binaries, so developers won't have to compile the source themselves
1. Generate IDL files from merged winmd that we can ship with our other published headers
1. Easily apply image effects (blur, color filters, etc.) to graphics and media
1. Math C++ implementation optimized to use SIMD/DirectXMath
1. Consume built-in imaging effects
1. Create custom imaging effects
1. Matrix5x4 type (used for imaging color transforms)
1. Available in a default VS install File/New
1. Review code snippets and fill any holes
1. Create samples
1. Draw using floating point high precision color values (unlike WinRT color which is only 8 bit per channel)
1. Inking
1. High performance 2D sprites
1. Rationalize WIC projections in WinRT
1. All DWrite functionality is available in WinRT
1. Get the contours of glyphs
1. Easy way to save and restore state
1. Push/pop scoped transforms
1. Consider making CanvasDrawingSession's constructor take a DrawingStateBlock
1. Drawing offset and scaling factor is available to native code that needs to understand how things are translated
1. Make sure our fast path drawing methods are as fast as possible
1. Investigate optimizing exclusiveto interfaces to use static_cast rather than QI
1. Projected exception for lost device
1. Geometry tessellate
1. Extracting the contents of a geometry
1. Extracting the contents of a command list
1. Printing
1. Stereoscopic rendering
