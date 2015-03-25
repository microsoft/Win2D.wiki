Win2D is a work in progress and is evolving rapidly. The goal of releasing this code in an early, incomplete state is to get feedback on the design and functionality. To help you understand where we are heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* CanvasTextLayout allows a CanvasBrush to override a region of the layout (multiple colors within a single layout)
* CanvasTimingInformation.IsRunningSlowly does not work correctly
* Need a way to RunAsync on CanvasAnimatedControl's update/render thread
* CanvasSwapChain.ResizeBuffers should allow the DPI to change as well as the size
* AnimatedControl - what happens if SetPointerCapture called and then game loop thread torn down? (Pointer capture has thread affinity)
* AnimatedControl - verify SetPointerCapture / ReleasePointerCapture works on phone
* Can we get rid of CanvasHardwareAcceleration.Unknown?
* Discuss and implement CanvasDrawingSession resetting the transform to identity
* Revisit DrawImage overloads to minimize frustration factor
* Debt: shorten include paths, make sure that the correct pch.h gets picked up in all cases
* CanvasAnimatedControl should skip Draw if the window is invisible (eg. app minimized)
* Should StepTimer sleep or busy wait, if there are a lot of ticks left?
* Evaluate whether any more structure in the Microsoft.Graphics.Canvas namespace would help remove clutter
* Reconcile the various text direction / flow options between XAML and DWrite
* Hooking events creates cycles that prevents our controls ever getting recycled
* Example Gallery should have prettier icons
* Review D2D API for all areas exposed in Win2D, to make sure we're not missing any knobs, bells or whistles
* CanvasAnimatedControl Unload event handler crash

##### Soon but not this sprint:
* Ship the ABI header
* Publish samples separately from the product source (eg. MSDN Code Gallery?)
* Publish Example Gallery to the Windows and Phone store
* Multiple controls should share a single CanvasDevice
* Controls should allow a specific CanvasDevice to be selected by the user
* Easy way to turn on the debug layer when using CanvasControl or CanvasAnimatedControl
* Should we enable the D3D debug layer when CanvasDebugLevel is set?
* CanvasImageBrush cannot set opacity before sourcerect when source is not bitmap

##### Interop completeness and quality:
* Polymorphic interop ICanvasImage from CanvasBitmap, CanvasEffect and CanvasCommandList
* Hook up interop for image effect types (convert back and forth between WinRT and underlying D2D types)
* Evaluate interop behavior of CanvasTextFormat once we have some more experience with using it
* Update docs to indicate interop type when it's not clear
* Revisit ICanvasBitmapResourceCreationAdapter's interface and implementation
* GetOrCreate() should fail at compile-time based on whether or not the wrapper needs a device
* ResourceTracker.h should use strings.h rather than embedding error message literal
* Interop - find some way to make it hard to accidentally call Make<Foo>(...) rather than fooManager->Create(...)

##### Image effects completeness:
* Project ColorManagementEffect
* Project HistogramEffect (special case as it doesn't produce a regular image output)
* Work through implications of effects in command lists

##### CanvasAnimatedControl improvements:
* Revisit design of having input events not fire if CanvasAnimatedControl is paused
* Update Example Gallery game of life to use CanvasAnimatedControl
* CanvasAnimatedControl supports keyboard input
* CanvasAnimatedControl supports scaler to render at non-display resolution
* CanvasAnimatedControl resizing isn't synchronized with the UI thread
* CanvasAnimatedControl.Size should be synchronized with the update/draw loop
* CanvasAnimatedControl doesn't display the proper clear color in the VS XAML designer

##### Controls and drawing:
* Drawing sessions are efficiently created and managed (DeviceContext pooling etc.) and do not leak state across different drawing sessions
* It should be easier to write robust code that doesn't use CanvasControl
* CanvasCreateResourcesEventArgs should be activatable
* Allow gradient brush RelativeToBoundingBox co-ordinate mode

##### Virtual surfaces:
* Can draw to a virtual surface image source
* XAML virtual canvas control

##### Richer CoreWindow support:
* ICoreWindow VS template for app developers
* CoreWindow swap chains: expose overlapping / foreground swap chains
* Swap chains: expose DXGI_SCALING_ASPECT_RATIO_STRETCH
* Make CanvasSwapChain.ResizeBuffers work with phone 8.1 CoreWindow

##### Performance:
* Make sure our fast path drawing methods are as fast as possible
* Investigate optimizing exclusiveto interfaces to use static_cast rather than QI
* Investigate performance glitch when changing Example Gallery custom fonts to draw everything as a single text layout
* CanvasBitmap.CopyPixelsFromBitmap should support copying between bitmaps of different devices
* I want to load DDS files for use with CanvasBitmap
* Ensure CanvasBitmap GetBytes+SetBytes work with BC* image formats
* Consider making ImageBrush lazily create underlying D2D brushes

##### Boring engineering infrastructure tasks:
* Consume Win2D via nuget packages within Win2D.sln
* We should consider renaming the top-level 'tests' folder to 'demos' (or merging with 'samples'?)
* Scrub docs to specify when a parameter is optional
* Deferred drawing errors are reported in a helpful way (use unbatched surface image source?)
* Hook into the D2D debug layer
* Find way to share test helpers.h code between test.internal and test.external
* Rationalize namespaces
* It is too difficult to run the Windows Store style tests on a fresh box
* Remove checked in PFX files
* Automate the windows phone unit tests
* Merge CsConsumer awesomeness into ExampleGallery, then retire CsConsumer
* All our runtimeclasses should be tested for interface transitivity
* Remove canvas.codegen.cpp (as it is empty)

##### Future ambitions, currently only vaguely understood:
* Create custom imaging effects
* High performance 2D sprites
* Support spritesheets
* Draw using floating point high precision color values (unlike WinRT color which is only 8 bit per channel)
* Support saving CanvasBitmap with pixel formats other than 32bppPBGRA to disk
* All DWrite functionality is available in WinRT
* Ensure CanvasTextFormat exposes optical alignment and other IDWriteTextFormat1 functionality
* CanvasTextFormat doesn't correctly handle UTF-32 trimming delimiters
* Expose DWrite built-in ellipsis trimming sign
* Expose general (non-ellipsis) DWrite trimming signs
* Get the contours of glyphs
* Drawing offset and scaling factor is available to native code that needs to understand how things are translated
* Extracting the contents of a command list
* Support large (greater than GPU HW limit) images
* Printing
