To help you understand where Win2D is heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* Holidays!
* On SP3 device is lost after suspend/resume and CanvasVirtualControl gets upset (GitHub #194)
* Win2D APIs that lock D3D bitmaps fail for A8 format on FL9.x devices, due to D2D internally emulating A8 via BGRA32
* Revisit how zero sized CanvasBitmaps work
* InkExample flicker when drying large amounts of ink (GitHub# 181)
* Poor exception message when canvas size is too large (github #122)
* Try running Example Gallery (and test.external?) with the D2D debug layer enabled

##### API completeness:
* Support saving CanvasBitmap with pixel formats other than 32bppPBGRA to disk
* Need way to load CanvasBitmap and preserve source format (eg float images should be loaded as float rather than converted to unorm int)
* Add a way to retrieve text analysis results
* TryFindFontFace only works with fonts created from the same collection on Win8.1
* Create a CanvasFontSet from a URI
* CanvasVirtualBitmap should have a get_Device property
* Project LookupTable3DEffect
* Project ColorManagementEffect
* Project HistogramEffect (special case as it doesn't produce a regular image output)
* Should be able to GetOrCreate from any ID2D1Effect instance to something that I can set as an effect source or pass to DrawImage
* Do a final scrub over all of D2D and DWrite to make sure we didn't miss any API surface

##### Controls:
* Validate virtual image source multithreaded rendering design
* CanvasAnimatedControl.Size should be synchronized with the update/draw loop
* CanvasAnimatedControl doesn't display the proper clear color in the VS XAML designer
* CanvasVirtualControl doesn't show the correct ClearColor in the designer
* XAML Loaded vs. Unloaded events aren't reliably sequenced

##### Repay debts:
* Remove workaround for intellisense xml (devdiv:1200085)

##### Developer conveniences:
* ICanvasImage.GetBounds should have an overload that takes a device and (maybe) a dpi
* CanvasImageSource.CreateDrawingSession on non-UI thread generates unhelpful error
* Should CanvasBitmap.SaveAsync fail if there's an active drawing session? (stackoverflow question)
* CanvasVirtualImageSource & CanvasImageSource should detect and generate a clear error if you attempt to create multiple simultaneous drawing sessions
* It's too hard to maintain a rendertarget the same size as a CanvasAnimatedControl
* Ability to clone a CanvasTextFormat
* Consider adding CanvasStrokeStyle.Hairline (static property to create a hairline stroke style)

##### Docs & samples:
* Add Arabic text to custom text layout sample
* Word art sample
* ExampleGallery maybe should use BackRequestedEventArgs (rather than the phone-specific hardware back button)
* Scrub interop docs to ensure mention of Win10 types with interop
* Doc for TargetElapsedTime leaves you asking what units it's in
* Doc describing potential sampling issues when drawing abutting rects?
* exportsample should put RuntimeDirective.rd.xml only into the projects that reference it
* exportsample should not put UAP-specific TargetPlatformVersion style properties into non-UAP projects

##### Performance:
* Do profiling!
* Instrumentation to enable performance investigations (eg d3d debug markers or etw)
* Investigate perf glitch in CustomFont demo
* DrawText in perf demo hits TextLayout::SlowPath in DWrite, triples time spent in DoLayout vs. an equivalent Direct2D app
* Investigate performance glitch when changing Example Gallery custom fonts to draw everything as a single text layout

##### Text completeness:
* Exposure of IDWriteFontSetBuilder
* Support custom (non-system) font fallbacks
* Expose glyph design metrics (converted to em space)
* Enable font streaming
* Expose font file accessors
* Expose pair kerning options

##### Boring engineering infrastructure tasks:
* Get consistent about threading/marshaling_behavior metadata on our runtimeclasses
* Verify that our GetResults methods won't return failures that should actually be reported via the completion handler
* Use the RaiseException trick to give the game loop thread a human readable name
* Remove checked in PFX files
