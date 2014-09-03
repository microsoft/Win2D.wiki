Win2D is a work in progress and is evolving rapidly. The goal of releasing this code in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* WinRT IVector[T] collection implementation
* Effects: finish initial gaussian blur implementation and push it to master
* Effects: use code generation tool to add many more effect types
* CanvasTextFormat naming: FontFamilyName -> FontFamily?
* Consider whether we really need the CanvasRoundedRectangle and CanvasEllipse structs
* Consider whether our API should use Vector2 in place of Point
* Drawing function convenience overloads (pass x,y instead of Point, Color instead of Brush)
* Image/Bitmap brushes
* Linear and radial gradient brushes
* Can draw onto a bitmap
* Can draw to a command list

##### Bitmaps:
* WinRT IAsync implementation
* Change IAsyncOperation<ICavasBitmap*> return type to IAsyncOperation<CavasBitmap*> in LoadAcync method in CanvaBitmap
* Add functionality for LoadAsync method to accept URL
* Easy way to save bitmaps
* Read and write the pixels in a bitmap to/from the CPU
* Review image/bitmap API for completeness
* Create a bitmap from WinRT projection of a DXGI surface

##### Geometry:
* Draw triangle helper
* Geometry primitives (rectangle, ellipse, etc.)
* Design for rationalizing different approaches to cacheable tessellation (geometry realization, mesh geometry, etc.)
* Path geometry
* Geometry operations (union, intersect etc.)
* Geometry realization
* Mesh geometry

##### Layers:
* Design for rationalizing layers and axis aligned clip
* Layers
* Axis aligned clip
* Project interpolation modes and composite modes

##### Better text support:
* I can draw a text layout
* I can measure the extents of some text
* Evaluate interop behavior of CanvasTextFormat once we have some more experience with using it
* Reconcile the various text direction / flow options between XAML and DWrite
* Simple custom font loading

##### CanvasControl improvements:
* Multiple CanvasControls should share a single CanvasDevice
* CanvasControl should allow specific CanvasDevice to be selected by the user
* CanvasControl calls DXGIDevice::Trim on application suspending
* CanvasControl handles lost devices
* Should CanvasControl expose a CanvasBackground setting?
* How should CanvasControl display itself in the XAML designer?
* CanvasControl is available in the Visual Studio toolbox
* Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
* Discuss and implement CanvasDrawingSession resetting the transform to identity
* Use unbatched surface image source
* Use batched surface image source where suitable (perf optimization)
* CanvasImageSource - confusing behavior with multiple CreateDrawSession calls

##### Different kinds of swapchain:
* Can draw to a XAML swapchain
* XAML animated canvas control
* Animated canvas control VS template for app developers
* Can draw to a CoreWindow swapchain
* ICoreWindow VS template for app developers
* Can draw to a virtual surface image source
* XAML virtual canvas control

##### Make debugging easier:
* Figure out debug layer / error reporting mechanism

##### Performance:
* Math C++ implementation optimized to use SIMD/DirectXMath
* Make sure our fast path drawing methods are as fast as possible
* Investigate optimizing exclusiveto interfaces to use static_cast rather than QI

##### Boring engineering infrastructure tasks:
* Can we get rid of CanvasHardwareAcceleration.Unknown?
* Simplify or automate pattern for creating interoperable types
* Interop - find some way to make it hard to accidentally call Make<Foo>(...) rather than fooManager->Create(...)
* Determine SAL annotation strategy and get all existing code inline with it
* Remove checked in PFX files
* Automate the windows phone unit tests
* Merge CsConsumer awesomeness into ExampleGallery, then retire CsConsumer and CppConsumer
* Publish Windows Canvas binaries, so developers won't have to compile the source themselves
* Generate IDL files from merged winmd that we can ship with our other published headers

##### Image effect loose ends:
* Effects: hook up interop for imaging types (convert back and forth between WinRT and underlying D2D types)
* Create custom imaging effects
* Matrix5x4 type (used for imaging color transforms)

##### Future ambitions, currently only vaguely understood:
* Available in a default VS install File/New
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
* Consider making CanvasDrawingSession's constructor take a DrawingStateBlock
* Drawing offset and scaling factor is available to native code that needs to understand how things are translated
* Projected exception for lost device
* Geometry tessellate
* Extracting the contents of a geometry
* Extracting the contents of a command list
* Printing
* Stereoscopic rendering
