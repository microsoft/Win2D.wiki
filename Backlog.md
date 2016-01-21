If you have feedback on the contents or ordering of this backlog, please create an [issue](https://github.com/Microsoft/Win2D/issues/new) using the "backlog suggestion" label.

##### Current sprint (actively being worked on as you read this):
* Make sure the methods on CanvasTextAnalyzer have consistent names
* Add Arabic text to custom text layout sample
* Mechanism for detecting if a custom font failed to load or was not valid
* DrawText in perf demo hits TextLayout::SlowPath in DWrite, triples time spent in DoLayout vs. an equivalent Direct2D app
* Do a final scrub over all of D2D and DWrite to make sure we didn't miss any API surface
* Get consistent about threading/marshaling_behavior metadata on our runtimeclasses
* Remove workaround for intellisense xml (devdiv:1200085)
* ExampleGallery maybe should use BackRequestedEventArgs (rather than the phone-specific hardware back button)
* CanvasAnimatedControl.Size should be synchronized with the update/draw loop
* CanvasAnimatedControl doesn't display the proper clear color in the VS XAML designer
* CanvasVirtualControl doesn't show the correct ClearColor in the designer
* GetBounds should have an overload that takes a device and (maybe) a dpi
* Create a CanvasFontSet from a URI (github #211)
* TryFindFontFace only works with fonts created from the same collection on Win8.1

##### D2D completeness:
* Way to load & save CanvasBitmap preserving source format (eg float images should be loaded & save as float rather than converted to unorm int)
* Should be able to GetOrCreate from any ID2D1Effect instance to something that I can set as an effect source or pass to DrawImage

##### DWrite completeness:
* Expose IDWriteTextAnalyzer1::GetGlyphOrientationTransform
* Expose IDWriteTextAnalyzer::GetTextComplexity
* Expose IDWriteTextAnalyzer1::GetBaseline
* Expose GDI-compatible glyph placements
* Expose IDWriteTextAnalyzer::ApplyCharacterSpacing
* Exposure of IDWriteFontSetBuilder
* Support custom (non-system) font fallbacks
* Expose glyph design metrics (converted to em space)
* Enable font streaming
* Expose font file accessors
* Expose pair kerning options

##### Other:
* Sample showing how to implement word art
* Ability to clone a CanvasTextFormat
* Remove checked in PFX files
