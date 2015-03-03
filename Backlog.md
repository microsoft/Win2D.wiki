Win2D is a work in progress and is evolving rapidly. The goal of releasing this code in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* I can draw a text layout
* I can measure the extents of some text
* Extracting the contents of a geometry
* Geometry tessellate
* DrawGeometry helper overloads that take a position parameter to translate the geometry
* BeginFigure should have an overload that takes x,y floats rather than Vector2, same as the various Add* methods
* Easier to use arc helper for building path geometries
* Draw helpers such as triangle, line list, maybe bezier and arc?
* As we gain experience using geometry, reevaluate whether EndFigure should have an overload that omits the CanvasFigureLoop parameter
* FillOpacityMask
* CreateLayer helper overload to directly specify a bitmap rather than having to create an image brush
* CanvasBitmap documentation refresh for new async loading pattern

##### Soon but not this sprint:
* Hooking events creates cycles that prevents our controls ever getting recycled
* Can draw to a CoreWindow swapchain
* Make CanvasSwapChain.ResizeBuffers work with phone 8.1 CoreWindow
* ICoreWindow VS template for app developers
* Evaluate interop behavior of CanvasTextFormat once we have some more experience with using it
* Reconcile the various text direction / flow options between XAML and DWrite

##### CanvasAnimatedControl improvements:
* Need way to RunAsync on CanvasAnimatedControl's update/render thread
* Revisit design of having input events not fire if CanvasAnimatedControl is paused
* Update Example Gallery game of life to use CanvasAnimatedControl
* CanvasAnimatedControl supports keyboard input
* CanvasAnimatedControl supports scaler to render at non-display resolution
* CanvasAnimatedControl should skip Draw if the window is invisible (eg. app minimized)
* Should StepTimer sleep or busy wait, if there are a lot of ticks left?
* AnimatedControl - what happens if SetPointerCapture called and then game loop thread torn down? (Pointer capture has thread affinity)
* AnimatedControl - verify SetPointerCapture / ReleasePointerCapture works on phone
* CanvasAnimatedControl doesn't display the proper clear color in the VS XAML designer

##### CanvasControl improvements:
* CanvasControl extension method / headers to make it nicer to set asynchronous create resources
* Multiple CanvasControls should share a single CanvasDevice
* CanvasCreateResourcesEventArgs should be activatable
* CanvasControl should allow specific CanvasDevice to be selected by the user
* CanvasControl is available in the Visual Studio toolbox
* Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
* Debt: CanvasDrawingSession architecture is focused on CanvasImageSource and doesn't fit nicely with anything else
* Discuss and implement CanvasDrawingSession resetting the transform to identity
* It should be easier to write robust code that doesn't use CanvasControl

##### Virtual surfaces:
* Can draw to a virtual surface image source
* XAML virtual canvas control

##### Interop completeness and quality:
* Polymorphic interop ICanvasImage from CanvasBitmap, CanvasEffect and CanvasCommandList
* Update docs to indicate interop type when it's not clear
* Revisit ICanvasBitmapResourceCreationAdapter's interface and implementation
* GetOrCreate() should fail at compile-time based on whether or not the wrapper needs a device
* Interop - find some way to make it hard to accidentally call Make<Foo>(...) rather than fooManager->Create(...)

##### Image effects completeness:
* Hook up interop for image effect types (convert back and forth between WinRT and underlying D2D types)
* Project ColorManagementEffect
* Project HistogramEffect (special case as it doesn't produce a regular image output)
* Work through implications of effects in command lists

##### Performance:
* Make sure our fast path drawing methods are as fast as possible
* Investigate optimizing exclusiveto interfaces to use static_cast rather than QI
* CanvasBitmap.CopyPixelsFromBitmap should support copying between bitmaps of different devices
* I want to load DDS files for use with CanvasBitmap
* Ensure CanvasBitmap GetBytes+SetBytes work with BC* image formats
* Consider making ImageBrush lazily create underlying D2D brushes

##### Boring engineering infrastructure tasks:
* Consume Win2D via nuget packages within Win2D.sln
* We should consider renaming the top-level 'tests' folder to 'demos' (or merging with 'samples'?)
* Publish samples separately from the product source (eg. MSDN Code Gallery?)
* Scrub docs to specify when a parameter is optional
* Can we get rid of CanvasHardwareAcceleration.Unknown?
* Deferred drawing errors are reported in a helpful way (use unbatched surface image source?)
* Hook into the D2D debug layer
* Find way to share test helpers.h code between test.internal and test.external
* Debt: Codegen.exe exposes functionality that is consumed by mock.exe - this should be factored out to common non-exe assembly
* Determine SAL annotation strategy and get all existing code inline with it
* Use Sandcastle nuget package so there's one less step in configuring a new PC
* It is too difficult to run the Windows Store style tests on a fresh box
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
* Support saving CanvasBitmap with pixel formats other than 32bppPBGRA to disk
* High performance 2D sprites
* Support spritesheets
* Rationalize WIC projections in WinRT
* Support animated GIF rendering
* All DWrite functionality is available in WinRT
* Get the contours of glyphs
* Easy way to save and restore state
* Push/pop scoped transforms
* Consider making CanvasDrawingSession's constructor take a DrawingStateBlock
* Drawing offset and scaling factor is available to native code that needs to understand how things are translated
* Projected exception for lost device
* Extracting the contents of a command list
* Support large (greater than GPU HW limit) images
* Printing
* Stereoscopic rendering
