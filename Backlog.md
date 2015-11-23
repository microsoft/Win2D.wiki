To help you understand where Win2D is heading, this backlog lists the work we plan to do and the order in which we plan to do it. Things near the top of the list are well understood and will happen in the next sprint or two, while items further down won't show up until later in the year and are more likely to move around or change as our understanding of them evolves.

If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* Support ID2D1ImageSource for loading and drawing greater-than-max-texture-size images
* Profile flip/rotate bitmap loading and caching - which order of these performs best?
* Support IWICImageEncoder for saving out greater-than-max-texture-size images
* Mandlebrot and Virtual Control examples leak on TH2 (not TH1)
* Get maxBidiReorderingDepth and widthIncludingTrailingWhitespace metrics off a text layout
* Expose PANOSE properties
* Add typography options
* Add a way to retrieve text analysis results
* Expose effect configuration properties (D2D1_PROPERTY_CACHED, D2D1_PROPERTY_PRECISION)
* Expose effect dirty rect tracking (GetEffectInvalidRectangles, GetEffectRequiredInputRectangles, InvalidateEffectInputRectangle)

##### API completeness:
* Expose Device.ClearResources
* Expose Device.MaximumTextureMemory
* Expose Device.RenderingPriority
* Read bitmap contents without memory allocation (GetPixelBytes overload that takes an IBuffer)
* CanvasBitmap.CopyPixelsFromBitmap should support copying between bitmaps of different devices
* Support DXT block compressed data in Win2D
* Support saving CanvasBitmap with pixel formats other than 32bppPBGRA to disk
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
* DPI Example should have CanvasVirtualControl in it
* Video demo in ExampleGallery crashes if device doesn't have internet connection
* Camera effects demo layout needs to be tweak for wide screens (the bottom of the image is cropped otherwise)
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
* You can query a text layout for whether a particular range uses a font fallback
* Enable font streaming
* Expose font file accessors
* Expose text operations in design space
* Expose pair kerning options

##### Boring engineering infrastructure tasks:
* Strong name on Microsoft.Graphics.Canvas.Numerics.dll (github #188)
* Try running Example Gallery (and test.external?) with the D2D debug layer enabled
* Get consistent about threading/marshaling_behavior metadata on our runtimeclasses
* Verify that our GetResults methods won't return failures that should actually be reported via the completion handler
* Use the RaiseException trick to give the game loop thread a human readable name
* Remove checked in PFX files
