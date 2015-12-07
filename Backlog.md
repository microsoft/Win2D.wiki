To help you understand where Win2D is heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* Add a way to retrieve text analysis results
* You can query a text layout for whether a particular range uses a font fallback
* Create a CanvasFontSet from a URI
* TryFindFontFace only works with fonts created from the same collection on Win8.1
* Support IWICImageEncoder for saving out greater-than-max-texture-size images
* ICanvasImage.Bounds is documented to report the bounds in DIPS, but it looks like this depends on the value of the Units property.  The docs or implementation need updating.
* Support DXT block compressed data in Win2D
* Support saving CanvasBitmap with pixel formats other than 32bppPBGRA to disk
* CanvasBitmap.SaveAsync reinterprets images as BGRA32 (rather than converting or failing)
* Expose Device.ClearResources
* Expose Device.MaximumTextureMemory
* Expose Device.RenderingPriority
* CanvasBitmap.CopyPixelsFromBitmap should support copying between bitmaps of different devices
* Read bitmap contents without memory allocation (GetPixelBytes overload that takes an IBuffer)
* Strong name on Microsoft.Graphics.Canvas.Numerics.dll (github #188)

##### API completeness:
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
* CanvasImageSource.CreateDrawingSession on non-UI thread generates unhelpful error
* Should CanvasBitmap.SaveAsync fail if there's an active drawing session? (stackoverflow question)
* CanvasVirtualImageSource & CanvasImageSource should detect and generate a clear error if you attempt to create multiple simultaneous drawing sessions
* Poor exception message when canvas size is too large (github #122)
* It's too hard to maintain a rendertarget the same size as a CanvasAnimatedControl
* Ability to clone a CanvasTextFormat
* Consider adding CanvasStrokeStyle.Hairline (static property to create a hairline stroke style)

##### Docs & samples:
* ExampleGallery maybe should use BackRequestedEventArgs (rather than the phone-specific hardware back button)
* Scrub interop docs to ensure mention of Win10 types with interop
* Doc for TargetElapsedTime leaves you asking what units it's in
* Doc describing potential sampling issues when drawing abutting rects?
* Word art sample
* exportsample should put RuntimeDirective.rd.xml only into the projects that reference it
* exportsample should not put UAP-specific TargetPlatformVersion style properties into non-UAP projects

##### Performance:
* Do profiling!
* Instrumentation to enable performance investigations (eg d3d debug markers or etw)
* Investigate perf glitch in CustomFont demo
* DrawText in perf demo hits TextLayout::SlowPath in DWrite, triples time spent in DoLayout vs. an equivalent Direct2D app
* Investigate performance glitch when changing Example Gallery custom fonts to draw everything as a single text layout

##### Text completeness:
* Expose glyph design metrics (converted to em space)
* Enable font streaming
* Expose font file accessors
* Expose pair kerning options

##### Boring engineering infrastructure tasks:
* Try running Example Gallery (and test.external?) with the D2D debug layer enabled
* Get consistent about threading/marshaling_behavior metadata on our runtimeclasses
* Verify that our GetResults methods won't return failures that should actually be reported via the completion handler
* Use the RaiseException trick to give the game loop thread a human readable name
* Remove checked in PFX files
