Win2D is a work in progress and is evolving rapidly. The goal of releasing this code in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* Easy way to save bitmaps
* Read and write the pixels in a bitmap to/from the CPU
* Review image/bitmap API for completeness and fill in whatever is missing
* I want to be able to find out the extents of a CanvasImage so that I can make sensible decisions about where to draw it
* Verify CanvasBitmap::LoadAsync behaves correctly with various network related failures
* Can draw to a command list

##### Make CanvasControl robust enough to publish an app using it:
* Investigate potential CanvasControl leaks with installed event handlers
* Use unbatched surface image source
* CanvasControl calls DXGIDevice::Trim on application suspending
* Example Gallery fails store app verifier complaining about "Direct3D feature level support"
* CanvasControl handles lost devices
* Should CanvasControl do more to help with asynchronous loading?

##### Animated rendering:
* Can draw to a XAML swapchain
* XAML animated canvas control
* Animated canvas control VS template for app developers

##### Geometry:
* Draw triangle helper
* Geometry primitives (rectangle, ellipse, etc.)
* Design for rationalizing different approaches to cacheable tessellation (geometry realization, mesh geometry, etc.)
* Path geometry
* Geometry operations (union, intersect etc.)
* Geometry realization
* Mesh geometry

##### Image effects:
* Add Matrix5x4 type and project Color Matrix effect
* Project Convolve Matrix, Discrete Transfer, and Table Transfer effects (requires Blob support)
* Project HistogramEffect (special case as it doesn't produce a regular image output)
* Project ColorManagementEffect
* Detailed exception error when trying to set wrong parameter type into an effect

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
* Should CanvasControl expose a CanvasBackground setting?
* How should CanvasControl display itself in the XAML designer?
* CanvasControl is available in the Visual Studio toolbox
* Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
* Discuss and implement CanvasDrawingSession resetting the transform to identity
* Use batched surface image source where suitable (perf optimization)
* CanvasImageSource - confusing behavior with multiple CreateDrawSession calls

##### More  kinds of swapchain:
* Can draw to a CoreWindow swapchain
* ICoreWindow VS template for app developers
* Can draw to a virtual surface image source
* XAML virtual canvas control

##### Interop completeness and quality:
* Polymorphic interop ICanvasImage from CanvasBitmap, CanvasEffect and CanvasCommandList
* Revisit ICanvasBitmapResourceCreationAdapter's interface and implementation
* Hook up interop for image effect types (convert back and forth between WinRT and underlying D2D types)
* GetOrCreate() should fail at compile-time based on whether or not the wrapper needs a device
* Interop - find some way to make it hard to accidentally call Make<Foo>(...) rather than fooManager->Create(...)

##### Performance:
* Math C++ implementation optimized to use SIMD/DirectXMath
* Make sure our fast path drawing methods are as fast as possible
* Investigate making PPL work with async tasks; change CanvasBitmap to use them for chaining tasks
* Investigate optimizing exclusiveto interfaces to use static_cast rather than QI
* I want to load DDS files for use with CanvasBitmap
* Consider making ImageBrush lazily create underlying D2D brushes

##### Boring engineering infrastructure tasks:
* Publish binaries, so developers won't have to compile the source themselves
* Publish samples separately from the product source (eg. MSDN Code Gallery?)
* Can we get rid of CanvasHardwareAcceleration.Unknown?
* Hook into the D2D debug layer
* Find way to share test helpers.h code between test.internal and test.external
* Use RAII wrapper for calls to CoTaskMemAlloc
* Determine SAL annotation strategy and get all existing code inline with it
* Remove checked in PFX files
* Automate the windows phone unit tests
* Merge CsConsumer awesomeness into ExampleGallery, then retire CsConsumer and CppConsumer
* All our runtimeclasses should be tested for interface transitivity
* Generate IDL files from merged winmd that we can ship with our other published headers

##### Future ambitions, currently only vaguely understood:
* Create custom imaging effects
* Available in a default VS install File/New
* Review code snippets and fill any holes
* Create samples
* Example Gallery could have prettier icons
* Draw using floating point high precision color values (unlike WinRT color which is only 8 bit per channel)
* High performance 2D sprites
* Support spritesheets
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