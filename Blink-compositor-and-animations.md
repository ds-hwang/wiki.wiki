# CompositorAnimation
## Parsing
### RenderLayerCompositors
* Make RenderLayerCompositors
```
WebCore::RenderLayerCompositor::RenderLayerCompositor() at RenderLayerCompositor.cpp:220 0x7ffff2138d78	
WebCore::RenderView::compositor() at RenderView.cpp:1,134 0x7ffff21f614b	
WebCore::RenderLayerStackingNode::compositor() at RenderLayerStackingNode.cpp:104 0x7ffff214ff69	
WebCore::RenderLayerStackingNode::dirtyZOrderLists() at RenderLayerStackingNode.cpp:155 0x7ffff21502c0	
WebCore::RenderLayerStackingNode::updateStackingNodesAfterStyleChange() at RenderLayerStackingNode.cpp:405 0x7ffff21512c2	
WebCore::RenderLayer::styleChanged() at RenderLayer.cpp:3,965 0x7ffff212ec20	
WebCore::RenderLayerModelObject::styleDidChange() at RenderLayerModelObject.cpp:167 0x7ffff215805c	
WebCore::RenderBox::styleDidChange() at RenderBox.cpp:233 0x7ffff20951bc	
WebCore::RenderBlock::styleDidChange() at RenderBlock.cpp:288 0x7ffff20364ad	
WebCore::RenderView::styleDidChange() at RenderView.cpp:1,154 0x7ffff21f629e	
WebCore::RenderObject::setStyle() at RenderObject.cpp:1,918 0x7ffff2189bbb	
WebCore::Document::attach() at Document.cpp:1,963 0x7ffff14f5f3a	
WebCore::DOMWindow::installNewDocument() at DOMWindow.cpp:392 0x7ffff1ebef18	
WebCore::DocumentLoader::createWriterFor() at DocumentLoader.cpp:920 0x7ffff1e73743	
WebCore::DocumentLoader::ensureWriter() at DocumentLoader.cpp:572 0x7ffff1e718db	
WebCore::DocumentLoader::ensureWriter() at DocumentLoader.cpp:563 0x7ffff1e7180c	
WebCore::DocumentLoader::commitData() at DocumentLoader.cpp:585 0x7ffff1e719d2	
WebCore::DocumentLoader::dataReceived() at DocumentLoader.cpp:614 0x7ffff1e71d35	
WebCore::RawResource::appendData() at RawResource.cpp:48 0x7ffff1d43e9d	
WebCore::ResourceLoader::didReceiveData() at ResourceLoader.cpp:353 0x7ffff1d61f20	
webkit_glue::WebURLLoaderImpl::Context::OnReceivedData() at weburlloader_impl.cc:586 0x7fffe74186ac	
```

* enableCompositingMode()
```
WebCore::RenderLayerCompositor::enableCompositingMode() at RenderLayerCompositor.cpp:231 0x7ffff213901f	
WebCore::RenderLayerCompositor::updateCompositingLayers() at RenderLayerCompositor.cpp:379 0x7ffff213996c	
WebCore::FrameView::updateCompositingLayersAfterStyleChange() at FrameView.cpp:720 0x7ffff1f005ea	
WebCore::Document::attach() at Document.cpp:1,964 0x7ffff14f5f5a	
WebCore::DOMWindow::installNewDocument() at DOMWindow.cpp:392 0x7ffff1ebef18	
...
```

* iframe RenderLayerCompositors
```
WebCore::RenderLayerCompositor::RenderLayerCompositor() at RenderLayerCompositor.cpp:220 0x7ffff2138d78	
WebCore::RenderView::compositor() at RenderView.cpp:1,134 0x7ffff21f614b	
WebCore::RenderLayerStackingNode::compositor() at RenderLayerStackingNode.cpp:104 0x7ffff214ff69	
WebCore::RenderLayerStackingNode::dirtyZOrderLists() at RenderLayerStackingNode.cpp:155 0x7ffff21502c0	
WebCore::RenderLayerStackingNode::updateStackingNodesAfterStyleChange() at RenderLayerStackingNode.cpp:405 0x7ffff21512c2	
WebCore::RenderLayer::styleChanged() at RenderLayer.cpp:3,965 0x7ffff212ec20	
WebCore::RenderLayerModelObject::styleDidChange() at RenderLayerModelObject.cpp:167 0x7ffff215805c	
WebCore::RenderBox::styleDidChange() at RenderBox.cpp:233 0x7ffff20951bc	
WebCore::RenderBlock::styleDidChange() at RenderBlock.cpp:288 0x7ffff20364ad	
WebCore::RenderView::styleDidChange() at RenderView.cpp:1,154 0x7ffff21f629e	
WebCore::RenderObject::setStyle() at RenderObject.cpp:1,918 0x7ffff2189bbb	
WebCore::Document::attach() at Document.cpp:1,963 0x7ffff14f5f3a	
WebCore::DOMWindow::installNewDocument() at DOMWindow.cpp:392 0x7ffff1ebef18	
WebCore::DocumentLoader::createWriterFor() at DocumentLoader.cpp:920 0x7ffff1e73743	
WebCore::DocumentLoader::ensureWriter() at DocumentLoader.cpp:572 0x7ffff1e718db	
WebCore::DocumentLoader::ensureWriter() at DocumentLoader.cpp:563 0x7ffff1e7180c	
WebCore::DocumentLoader::commitData() at DocumentLoader.cpp:585 0x7ffff1e719d2	
WebCore::DocumentLoader::finishedLoading() at DocumentLoader.cpp:314 0x7ffff1e7004c	
WebCore::DocumentLoader::maybeLoadEmpty() at DocumentLoader.cpp:807 0x7ffff1e72c28	
WebCore::DocumentLoader::startLoadingMainResource() at DocumentLoader.cpp:820 0x7ffff1e72d7a	
WebCore::FrameLoader::init() at FrameLoader.cpp:178 0x7ffff1e7ddef	
WebCore::Frame::init() at Frame.h:243 0x7ffff03c792a	
blink::WebFrameImpl::createChildFrame() at WebFrameImpl.cpp:2,186 0x7ffff03c5b56	
blink::FrameLoaderClientImpl::createFrame() at FrameLoaderClientImpl.cpp:600 0x7ffff0367ba9	
WebCore::HTMLFrameOwnerElement::loadOrRedirectSubframe() at HTMLFrameOwnerElement.cpp:141 0x7ffff17814ff	
WebCore::HTMLFrameElementBase::openURL() at HTMLFrameElementBase.cpp:93 0x7ffff17801b1	
WebCore::HTMLFrameElementBase::setNameAndOpenURL() at HTMLFrameElementBase.cpp:142 0x7ffff1780671	
WebCore::HTMLFrameElementBase::didNotifySubtreeInsertionsToDocument() at HTMLFrameElementBase.cpp:159 0x7ffff17806e7	
WebCore::ChildNodeInsertionNotifier::notify() at ContainerNodeAlgorithms.h:230 0x7ffff14dfe69	
WebCore::ContainerNode::parserAppendChild() at ContainerNode.cpp:631 0x7ffff14dd013	
WebCore::insert() at HTMLConstructionSite.cpp:107 0x7ffff18867ec	
WebCore::executeInsertTask() at HTMLConstructionSite.cpp:114 0x7ffff188685c	
WebCore::HTMLConstructionSite::executeTask() at HTMLConstructionSite.cpp:171 0x7ffff1886cc2	
WebCore::HTMLConstructionSite::executeQueuedTasks() at HTMLConstructionSite.cpp:309 0x7ffff188778f	
WebCore::HTMLTreeBuilder::constructTree() at HTMLTreeBuilder.cpp:390 0x7ffff18bce08	
WebCore::HTMLDocumentParser::constructTreeFromCompactHTMLToken() at HTMLDocumentParser.cpp:606 0x7ffff1892136	
WebCore::HTMLDocumentParser::processParsedChunkFromBackgroundParser() at HTMLDocumentParser.cpp:424 0x7ffff1890fa7	
WebCore::HTMLDocumentParser::pumpPendingSpeculations() at HTMLDocumentParser.cpp:469 0x7ffff189152a	
WebCore::HTMLDocumentParser::didReceiveParsedChunkFromBackgroundParser() at HTMLDocumentParser.cpp:317 0x7ffff18901b7	
WTF::FunctionWrapper<void () at Functional.h:210 0x7ffff1882c2b	
```

### Animation layer
* Mark composited animation

```
WebCore::RenderLayerCompositor::directReasonsForCompositing() at RenderLayerCompositor.cpp:1,537 0x7ffff213db5d	
WebCore::RenderLayerCompositor::updateDirectCompositingReasons() at RenderLayerCompositor.cpp:1,493 0x7ffff213d923	
WebCore::RenderLayerCompositor::updateLayerCompositingState() at RenderLayerCompositor.cpp:609 0x7ffff213a7bc	
WebCore::RenderLayer::styleChanged() at RenderLayer.cpp:3,987 0x7ffff212ed07	
WebCore::RenderLayerModelObject::styleDidChange() at RenderLayerModelObject.cpp:167 0x7ffff215805c	
WebCore::RenderBox::styleDidChange() at RenderBox.cpp:233 0x7ffff20951bc	
WebCore::RenderBlock::styleDidChange() at RenderBlock.cpp:288 0x7ffff20364ad	
WebCore::RenderBlockFlow::styleDidChange() at RenderBlockFlow.cpp:1,683 0x7ffff206c9ce	
WebCore::RenderObject::setStyle() at RenderObject.cpp:1,918 0x7ffff2189bbb	
WebCore::RenderObject::setAnimatableStyle() at RenderObject.cpp:1,784 0x7ffff21891e2	
WebCore::Element::recalcOwnStyle() at Element.cpp:1,571 0x7ffff153f786	
WebCore::Element::recalcStyle() at Element.cpp:1,522 0x7ffff153f327	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Document::recalcStyle() at Document.cpp:1,709 0x7ffff14f4a80	
WebCore::Document::updateStyleIfNeeded() at Document.cpp:1,749 0x7ffff14f4de0	
WebCore::Document::implicitClose() at Document.cpp:2,373 0x7ffff14f7499	
WebCore::FrameLoader::checkCompleted() at FrameLoader.cpp:454 0x7ffff1e7ee3f	
WebCore::FrameLoader::finishedParsing() at FrameLoader.cpp:388 0x7ffff1e7eb6f	
WebCore::Document::finishedParsing() at Document.cpp:4,282 0x7ffff14ff6e8	
WebCore::HTMLConstructionSite::finishedParsing() at HTMLConstructionSite.cpp:530 0x7ffff1888a13	
WebCore::HTMLTreeBuilder::finished() at HTMLTreeBuilder.cpp:2,846 0x7ffff18c9a5c	
WebCore::HTMLDocumentParser::end() at HTMLDocumentParser.cpp:756 0x7ffff1893327	
```

* make Compositor

```
WebCore::RenderLayerCompositor::needsOwnBacking() at RenderLayerCompositor.cpp:1,503 0x7ffff213d9bd	
WebCore::RenderLayerCompositor::allocateOrClearCompositedLayerMapping() at RenderLayerCompositor.cpp:530 0x7ffff213a3ac	
WebCore::RenderLayerCompositor::updateLayerCompositingState() at RenderLayerCompositor.cpp:610 0x7ffff213a7db	
WebCore::RenderLayer::styleChanged() at RenderLayer.cpp:3,987 0x7ffff212ed13	
WebCore::RenderLayerModelObject::styleDidChange() at RenderLayerModelObject.cpp:167 0x7ffff2158068	
WebCore::RenderBox::styleDidChange() at RenderBox.cpp:233 0x7ffff20951c8	
WebCore::RenderReplaced::styleDidChange() at RenderReplaced.cpp:72 0x7ffff219b16c	
WebCore::RenderWidget::styleDidChange() at RenderWidget.cpp:221 0x7ffff21fd596	
WebCore::RenderObject::setStyle() at RenderObject.cpp:1,918 0x7ffff2189bc7	
WebCore::RenderObject::setAnimatableStyle() at RenderObject.cpp:1,784 0x7ffff21891ee	
WebCore::Element::recalcOwnStyle() at Element.cpp:1,571 0x7ffff153f786	
WebCore::Element::recalcStyle() at Element.cpp:1,522 0x7ffff153f327	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Element::recalcChildStyle() at Element.cpp:1,630 0x7ffff153fb79	
WebCore::Element::recalcStyle() at Element.cpp:1,528 0x7ffff153f377	
WebCore::Document::recalcStyle() at Document.cpp:1,709 0x7ffff14f4a80	
WebCore::Document::updateStyleIfNeeded() at Document.cpp:1,749 0x7ffff14f4de0	
WebCore::Document::implicitClose() at Document.cpp:2,373 0x7ffff14f7499	
WebCore::FrameLoader::checkCompleted() at FrameLoader.cpp:454 0x7ffff1e7ee4b	
WebCore::FrameLoader::completed() at FrameLoader.cpp:612 0x7ffff1e7f986	
WebCore::FrameLoader::checkCompleted() at FrameLoader.cpp:458 0x7ffff1e7ee6e	
WebCore::FrameLoader::finishedParsing() at FrameLoader.cpp:388 0x7ffff1e7eb7b	
WebCore::Document::finishedParsing() at Document.cpp:4,282 0x7ffff14ff6e8	
WebCore::HTMLConstructionSite::finishedParsing() at HTMLConstructionSite.cpp:530 0x7ffff1888a13	
WebCore::HTMLTreeBuilder::finished() at HTMLTreeBuilder.cpp:2,846 0x7ffff18c9a5c	
WebCore::HTMLDocumentParser::end() at HTMLDocumentParser.cpp:756 0x7ffff1893327	
```

* start animation

```
WebCore::Animation::maybeStartAnimationOnCompositor() at Animation.cpp:163 0x7ffff1b2a12b	
WebCore::Player::maybeStartAnimationOnCompositor() at Player.cpp:94 0x7ffff1b3ec5c	
WebCore::CSSPendingAnimations::startPendingAnimations() at CSSPendingAnimations.cpp:54 0x7ffff1b5ee74	
WebCore::DocumentAnimations::serviceAfterStyleRecalc() at DocumentAnimations.cpp:101 0x7ffff1b3311a	
WebCore::Document::updateStyleIfNeeded() at Document.cpp:1,750 0x7ffff14f4dec	
WebCore::Document::implicitClose() at Document.cpp:2,373 0x7ffff14f7499	
WebCore::FrameLoader::checkCompleted() at FrameLoader.cpp:454 0x7ffff1e7ee4b	
WebCore::FrameLoader::finishedParsing() at FrameLoader.cpp:388 0x7ffff1e7eb7b	
WebCore::Document::finishedParsing() at Document.cpp:4,282 0x7ffff14ff6e8	
WebCore::HTMLConstructionSite::finishedParsing() at HTMLConstructionSite.cpp:530 0x7ffff1888a13	
WebCore::HTMLTreeBuilder::finished() at HTMLTreeBuilder.cpp:2,846 0x7ffff18c9a5c	
WebCore::HTMLDocumentParser::end() at HTMLDocumentParser.cpp:756 0x7ffff1893327	
```


# Layout
```
WebCore::RenderLayerCompositor::needsOwnBacking() at RenderLayerCompositor.cpp:1,504 0x7ffff213d9d6	
WebCore::RenderLayerCompositor::allocateOrClearCompositedLayerMapping() at RenderLayerCompositor.cpp:530 0x7ffff213a3ac	
WebCore::RenderLayerCompositor::assignLayersToBackings() at RenderLayerCompositor.cpp:983 0x7ffff213bdb5	
WebCore::RenderLayerCompositor::assignLayersToBackings() at RenderLayerCompositor.cpp:1,003 0x7ffff213bee4	
WebCore::RenderLayerCompositor::assignLayersToBackings() at RenderLayerCompositor.cpp:1,003 0x7ffff213bee4	
WebCore::RenderLayerCompositor::updateCompositingLayers() at RenderLayerCompositor.cpp:444 0x7ffff2139d12	
WebCore::RenderLayerCompositor::finishCompositingUpdateForFrameTree() at RenderLayerCompositor.cpp:365 0x7ffff21398a5	
WebCore::RenderLayerCompositor::finishCompositingUpdateForFrameTree() at RenderLayerCompositor.cpp:359 0x7ffff21397f6	
WebCore::RenderLayerCompositor::updateCompositingLayers() at RenderLayerCompositor.cpp:376 0x7ffff2139943	
blink::PageWidgetDelegate::layout() at PageWidgetDelegate.cpp:89 0x7ffff0377f24	
blink::WebViewImpl::layout() at WebViewImpl.cpp:1,811 0x7ffff04203a6	
content::RenderWidgetCompositor::Layout() at render_widget_compositor.cc:578 0x7fffee0848d5	
cc::LayerTreeHost::Layout() at layer_tree_host.cc:266 0x7ffff7c4c9ef	
cc::ThreadProxy::BeginMainFrame() at thread_proxy.cc:843 0x7ffff7ca8885	
```
