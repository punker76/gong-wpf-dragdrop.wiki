## Release History

+ **1.0.0** (tba 2016)
	- [#107](https://github.com/punker76/gong-wpf-dragdrop/pull/107), [#108](https://github.com/punker76/gong-wpf-dragdrop/pull/108): Fixed Group insertion adorner
	- [#116](https://github.com/punker76/gong-wpf-dragdrop/issues/116), [#117](https://github.com/punker76/gong-wpf-dragdrop/pull/117): Fixed weird behavior of Drag Adorner when dragging to window border
	- [#118](https://github.com/punker76/gong-wpf-dragdrop/pull/118): Added HitTest4Type for ButtonBase (@toengi)
	- [#120](https://github.com/punker76/gong-wpf-dragdrop/pull/120): Added DragDirectlySelectedOnly. Don't search for closest item. This allows to start selection when drag starts on empty space inside ListBox. (@sm-g)
	- [#89](https://github.com/punker76/gong-wpf-dragdrop/issues/89), [#91](https://github.com/punker76/gong-wpf-dragdrop/pull/91): Support for DragDropContext. Added optional DragDropContext dependency property for declarative of DragDrop operations. (@abbottdev)
	- SHA 65679a37: New IsSameDragDropContextAsSource property
	- SHA 51933a63: Add UnfilteredInsertIndex to DropInfo
	- [#122](https://github.com/punker76/gong-wpf-dragdrop/pull/122): Support drag after last item in grouped list (@sm-g)
	- [#106](https://github.com/punker76/gong-wpf-dragdrop/issues/106), [#126](https://github.com/punker76/gong-wpf-dragdrop/pull/126): Default drop handler changes
		* Call DragOver in drop event too
		* ICloneable support for copy or link effect
	- [#125](https://github.com/punker76/gong-wpf-dragdrop/pull/125): Fixed an issue when the ItemPresenter contains more ContentControls (@gerritvanroekel)
	- SHA 0e8526bb: Fixed more grouping usage
	- [#128](https://github.com/punker76/gong-wpf-dragdrop/pull/128): Empty TreeViewItem and common/default moving support
		* it's now possible to drop data on empty treeview items
		* re-create the `EffectAdorner` if drag&drop `Effects` are changed
		* the drop target adorner is now expanded to the right
		* change default behavior (move or copy, now default is copy), changable by `DragDropCopyKeyState`
	- [#127](https://github.com/punker76/gong-wpf-dragdrop/issues/127), [#130](https://github.com/punker76/gong-wpf-dragdrop/pull/130): Fixed Shift+Click of multi-selectable controls (works now as windows file explorer)
	- [#109](https://github.com/punker76/gong-wpf-dragdrop/issues/109), [#132](https://github.com/punker76/gong-wpf-dragdrop/pull/132): TabControl support and some improvements
		* support `TabControl` for drag&drop actions
		* support directly `TabItem`, `ListViewItem`, `ListBoxItem` and `TreeViewItem`
	- SHA: 96aad904d1e1ea1321fa01ce863d086248c88ef3 Search in x and y directions for possible items if the items control orientation is horizontal.
	- SHA: b73562542356e93b32d93c56396fc6d7dd5170c1 Minor drop insertion fix with RightToLeft flow direction.
	- [#143](https://github.com/punker76/gong-wpf-dragdrop/pull/143): Allow target adorners on non-ItemsControls (@emsaks)
	- [#139](https://github.com/punker76/gong-wpf-dragdrop/issues/139): Fixed COMException error when dragging over Skype: Provide new method `TryCatchOccurredException` in `IDragSource` to handle exceptions (thx to @Antonyo)
	- [#161](https://github.com/punker76/gong-wpf-dragdrop/pull/161) Make DefaultDragHandler.CanStartDrag virtual (@Hinidu)
	- [#172](https://github.com/punker76/gong-wpf-dragdrop/issues/172) Fix DragAdorner cliping last right and bottom pixels [#173](https://github.com/punker76/gong-wpf-dragdrop/pull/173) (@andrewst)
	- [#162](https://github.com/punker76/gong-wpf-dragdrop/issues/162) Fix for copy functionallity [#164](https://github.com/punker76/gong-wpf-dragdrop/pull/164)
	- [#168](https://github.com/punker76/gong-wpf-dragdrop/issues/168), [#193](https://github.com/punker76/gong-wpf-dragdrop/pull/193), [#181](https://github.com/punker76/gong-wpf-dragdrop/issues/181), [#182](https://github.com/punker76/gong-wpf-dragdrop/pull/182), [#179](https://github.com/punker76/gong-wpf-dragdrop/issues/179), [#159](https://github.com/punker76/gong-wpf-dragdrop/issues/159) Enable drop targets if ItemsControl are in ItemsControl and the ItemsControl is empty
	- [#60](https://github.com/punker76/gong-wpf-dragdrop/issues/60), [#150](https://github.com/punker76/gong-wpf-dragdrop/issues/150) Fix RelativeInsertPosition flag enumeration
	- [#158](https://github.com/punker76/gong-wpf-dragdrop/issues/158) Fix performance issue when dragging an item in a ListView/ItemsControl
	- [#188](https://github.com/punker76/gong-wpf-dragdrop/issues/188) Fix wrong start index with ItemsControl [#196](https://github.com/punker76/gong-wpf-dragdrop/pull/196), [#181](https://github.com/punker76/gong-wpf-dragdrop/issues/181), [#182](https://github.com/punker76/gong-wpf-dragdrop/pull/182) (@faeriedust)
	- [#165](https://github.com/punker76/gong-wpf-dragdrop/pull/165), [#171](https://github.com/punker76/gong-wpf-dragdrop/issues/171) Find correct current adorner layer (root element) (@starguy)
	- [#88](https://github.com/punker76/gong-wpf-dragdrop/issues/88) Fix finding target orientaion and flow direction (e.g. for TreeView with WrapPanel)
	- [#104](https://github.com/punker76/gong-wpf-dragdrop/issues/104) Add XmlnsDefinition to AssemblyInfo, which can be used now in Xaml like this: `xmlns:dd="urn:gong-wpf-dragdrop"`
	- [#146](https://github.com/punker76/gong-wpf-dragdrop/issues/146) Fix `The specified Visual is not an ancestor of this Visual` exception
	- [#167](https://github.com/punker76/gong-wpf-dragdrop/issues/167) Fix `VisualTreeHelper.HitTest` exception with Viewport3D usage (HitTestParameters are not supported on Viewport3DVisual)
	- [#151](https://github.com/punker76/gong-wpf-dragdrop/issues/151) Add new attached dependency property `UseVisualSourceItemSizeForDragAdorner`, so the `DragAdorner` uses the size of the visual source item as minimum value.
	- [#187](https://github.com/punker76/gong-wpf-dragdrop/issues/187) Change `DragSourceIgnore` attached property to use `FrameworkPropertyMetadataOptions.Inherits` flag which makes this functionality much more useful and easier to control (thx to @mtdaniels)
	- [#199](https://github.com/punker76/gong-wpf-dragdrop/pull/199) Use target root element to display adorners (@ltrzesniewski)
	- **BREAKING CHANGE** for strong naming: I will not do this anymore for this packages. If you need this then you should use the [Strong Namer](https://github.com/dsplaisted/strongnamer) from @dsplaisted, it's an easy to add NuGet package which will help you.
	- [#198](https://github.com/punker76/gong-wpf-dragdrop/pull/198)
		+ Capture the items with right Dpi. Add a DpiHelper class, cause Microsoft hides this relevant helper class and it's methods.
		+ Show DragAdorner also on elements which are not allowed for hit test.
		+ No Drag&Drop for NewItemPlaceholder in `DataGrid` and consider NewItemPlaceholderPosition to insert items at DefaultDropHandler.
		+ Add new `TargetScrollViewer` property to DropInfo.
		+ Check for ViewPort size on target insertion adorner.
		+ Add new attached property `ItemsPanelOrientation`. This property allows the user to force the Orientation of the ItemsControl (ItemsPanel). Changes taken from #155 by @jankrib.
+ **0.1.4.1** (20 June, 2014), **0.1.4.3** (11 Aug, 2014)
	- [#102](https://github.com/punker76/gong-wpf-dragdrop/issues/102): All assemblies in Nuget Package 0.1.4 are compiled against v4 runtime.
+ **0.1.4** (30 May, 2014)
	- [#80](https://github.com/punker76/gong-wpf-dragdrop/pull/80): Handle non-collection targets (DefaultDropHandler was trying to dereference null when the drop target
wasn't a collection).
	- [#81](https://github.com/punker76/gong-wpf-dragdrop/pull/81): Added DragAdornerTemplateSelector.
	- [#82](https://github.com/punker76/gong-wpf-dragdrop/issues/82): Drop Event does not properly bubble. (PR #101)
	- [#83](https://github.com/punker76/gong-wpf-dragdrop/issues/83): DragDrop initiated a Messagebox (left mouse button release bug). (PR #100)
	- [#84](https://github.com/punker76/gong-wpf-dragdrop/issues/84): Listview datatemplate with combobox has drag issues. (PR #87 #94)
	- [#85](https://github.com/punker76/gong-wpf-dragdrop/issues/85): Drop to TextBox no longer working. (PR #86)
	- [#92](https://github.com/punker76/gong-wpf-dragdrop/issues/92): Unable to cast object of type 'System.Windows.Documents.Run' to type 'System.Windows.Media.Visual'. (PR #94)
	- [#97](https://github.com/punker76/gong-wpf-dragdrop/issues/97): Highlight adorner not outlining everything. (PR #99)
	- [#98](https://github.com/punker76/gong-wpf-dragdrop/issues/98): Assembly is not signed.
+ **0.1.3.11** (14 Oct, 2013)
	- Issue [#73](https://github.com/punker76/gong-wpf-dragdrop/pull/73): Fix crash on click inside ItemsControl where ItemsSource.Count == 0.
	- Issue [#76](https://github.com/punker76/gong-wpf-dragdrop/pull/76): Allowed drops to main window where the visual parent would be null.
	- Issue [#77](https://github.com/punker76/gong-wpf-dragdrop/pull/77): Extended IDragSource for drag cancellation.
	- Issue [#78](https://github.com/punker76/gong-wpf-dragdrop/pull/78): Fix default drag adorner with right to left option.
	- Issue [#79](https://github.com/punker76/gong-wpf-dragdrop/pull/79): Add Property "SourceIndex" also to IDragInfo (same as in IDropInfo).
+ **0.1.3.10** (11 Aug, 2013)
	- minor change to default insertion adorner (bigger triangle size)
	- nuget package for NET 3.5 should be working (DataGrid)
	- Issue [#62](https://github.com/punker76/gong-wpf-dragdrop/issues/62): Now we can resize GridView and DataGrid columns.
	- Issue [#25](https://github.com/punker76/gong-wpf-dragdrop/issues/25): Don't allow dragging item onto scroll bars.
	- Issue [#30](https://github.com/punker76/gong-wpf-dragdrop/issues/30): Add support for derived item container classes.
	- Issue [#69](https://github.com/punker76/gong-wpf-dragdrop/issues/69): Don't clip Drag Adorner.
	- Issue [#33](https://github.com/punker76/gong-wpf-dragdrop/issues/33): Dragging a single item from a grouped datagrid will often return CollectionViewGroupInternal rather than the item.
	- Issue [#70](https://github.com/punker76/gong-wpf-dragdrop/issues/70): Fix Drag&Drop to empty DataGrid.
	- Issue [#14](https://github.com/punker76/gong-wpf-dragdrop/issues/14): Raise DropCompleted / DragCompleted
+ **0.1.3.8** (20 July, 2013)
	- Issue [#38](https://github.com/punker76/gong-wpf-dragdrop/issues/38):
		- add DragMouseAnchorPoint dependency property for drag adorner positioning
		- better capture screen for default drag adorner
	- Issue [#42](https://github.com/punker76/gong-wpf-dragdrop/issues/42): Now we can have items deriving from ContentControl.
+ **0.1.3.7** (5 June, 2013)
	- Issue [#57](https://github.com/punker76/gong-wpf-dragdrop/issues/57): Remove opacity modification of adorned item (will be used only for default adorned items)
	- Fix possible exception with drag&drop from outside the window or something else
	- Issue [#49](https://github.com/punker76/gong-wpf-dragdrop/issues/49): The Dropped function from IDragSource is called on the target and not the Source
	- Issue [#37](https://github.com/punker76/gong-wpf-dragdrop/issues/37), Issue [#12](https://github.com/punker76/gong-wpf-dragdrop/issues/12):
		- Slider in list item can't be changed. DD thinks the list item is being dragged.
		- Text box on a list item: when I try to select the text by doing a drag selection the list item starts to be dragged.
	- Issue [#63](https://github.com/punker76/gong-wpf-dragdrop/pull/63): Multiple items deselected in ListView and other subclasses of ListBox. thx to [rdingwall](https://github.com/rdingwall) (Richard Dingwall)
		- Fixed over-strict IsAssignableFrom, was causing bug where ListViews and other subclasses of ListBox would lose their selections if multiple items were selected.
	- Issue [#15](https://github.com/punker76/gong-wpf-dragdrop/issues/15): A drop target can now be placed on a child element of a grid, listbox or something else (more mvvm like). The NotHandled property can be used to allow bubbling the drag over event.
	- Issue [#64](https://github.com/punker76/gong-wpf-dragdrop/issues/64): Now it's possible to use ItemsControl itself as drag source and drop target.
	- Issue [#59](https://github.com/punker76/gong-wpf-dragdrop/issues/59): Fix Exception when using WPF UserControl under ElementHost in an Excel AddIn. If no window is found, search again for a UserControl.
+ **0.1.3.6** (25 March, 2013)
	- add changes from mitchel.jon (latest google code) branch
		- Made changes to make the drag drop look more like the Windows 7 file explorer drag drop.
		- Displays the drag adorner all the time even when the DragDropEffect is None.
		- Offset the adorner so that the cursor is sat at the bottom middle of the adornment.
		- Added a DragDropEffect adorner object to allow the addition of a WPF adornment for feedback instead of the standard monochrome cursor.
		- Added dependency properties to allow the user to define their own DragDropEffect adorners.
		- Added default DragDropEffect adorners for the effect None/Copy/Move/Link.
		- Changed the events to tunnel instead of bubble. - Improved drag effect adorner.
		- Removed flicker from drag adorner.
		- Added support for controls that inherit from TreeView. (might work with other derived controls, but not tested)
		- Added drop destination text to DropInfo for the effect adorner to display.
		- Fixed issue with cursor override not being reset on drop.
		- A few updates to improve drag and drop for TreeViews.
		- Added RelativeInsertPosition.TargetItemCenter enum so that the DropInfo can tell the end user that the drop area is the middle 50% of the target item.
		- Marked assembly as CLSCompliant.
		- Add the cursor position relative to the dragged item when stating a drag operation to the DragInfo object. The allows me to position the default drag adorner under the cursor correctly.
		- Added the ability to explicitly ignore drag and drop for a particular control in visual tree. e.g. If you have a TextBox in a list control that supports drag and drop, you can't do a drag selection of the text in the TextBox. If you explicitly ignore it then drag selection will work correctly.
		- Fixed cast exception when attempting to start a drag operation from a FrameworkContentElement. Need to use its parent as it can't be cast as a UIElement.

	- new property UseDefaultDragAdorner: if no drag adorner template is given use a simple default adorner (default is false)
	- new property UseDefaultEffectDataTemplate: if no effect data template is given use a default template (default is false)
	- fix size of default drag adorner

	- Issue [#38](https://github.com/punker76/gong-wpf-dragdrop/issues/38): display visual of dragged item instead of using template
	- Issue [#39](https://github.com/punker76/gong-wpf-dragdrop/issues/39): Highlight adorner outlines too much when TreeView item is collapsed
	- Issue [#55](https://github.com/punker76/gong-wpf-dragdrop/issues/55): Wrong behaviour when listbox panel is StackPanel FlowDirection="RightToLeft" Orientation="Horizontal"
+ **0.1.3.5** (17 March, 2013)
	- Issue #17: 'System.Windows.Documents.Run' is not a Visual or Visual3D' Exception
	- Pull request #52: Sometimes ItemsControlExtensions throws an ArgumentOutOfRangeException
	- Pull request #53: Add support for custom IDataObject implementations
	- Issue #22: Problem with drag n drop when ContextMenu is open
	- .NET 3.5 and .NET 4 nuget target
+ **0.1.3.4** (18 Feb, 2013)
	- Issue #45: After doublclick, item loose focus. No drag drop stuff with multiple mouse clicks!
	- Issue #46: Added a KeyStates property to the DropInfo class.
	- Issue #40 make DefaultDropHandler and some methods public
+ **0.1.3.3** (16 Feb, 2013)
	- Fix Issue [34](https://code.google.com/archive/p/gong-wpf-dragdrop/issues/34): Error with HitTestScrollBar thx to [rdingwall](https://github.com/rdingwall) (Richard Dingwall)
	- Fix for possible exception: Unable to cast object of type 'System.Windows.Documents.Run' to type 'System.Windows.UIElement'. thx to [rdingwall](https://github.com/rdingwall) (Richard Dingwall)
+ **0.1.3.2** (15 Feb, 2013)
	- add icon url and license url for nuget package
	- add Steven Kirk to authors and owners
+ **0.1.3.1** (7 Feb, 2013)
	- Fix possible null pointer exception for getting the item parent at DragInfo. 
	- Create NuGet package.
+ **0.1.3** (July, 2010)
	- Added a Dropped method to IDragSource which is called to notify the drag handler that a drop has been performed.
	- Issue #24. Applied patch from aamillsbit to use interfaces for Drag and Drop Info. Makes it easier to unit test handlers.
	- Issue #20: Deselect selected ListViewItem
	Make selection in MouseLeftButtonUp work when Ctrl key is pressed.
	- Issue #19: DropPosition
	Add DropPosition as public property of DropInfo.
	- Issue #21: Select single item (ListViewItem) from current selection.
	Set SelectedItem to null before setting it to the new value. Do this because if the new value was the first item already selected in the control, nothing would happen.
	- Fix Issue #9: Drag ListBoxItem that includes a TextBox. When a TextBox is included in a list box's data template, System.Windows.DragDrop.DoDragDrop() ends up being called twice, which results in m_DragInfo being null when the second call to the method exits. Make sure that DoDragDrop is only called once.
	- Fix for issue #11: Patch from sportfrank which fixes adorners not being shown on windows other than the main window.
	- Fix for Issue #8: DragSource with extended selection. Make clicking on an already selected item select only that item on mouse up. Added additional check for null m_DragInfo to handle case where drag is cancelled.
	- Made changes to make the drag drop look more like the Windows 7 file explorer drag drop.
		- Displays the drag adorner all the time even when the DragDropEffect is None.
		- Offset the adorner so that the cursor is sat at the bottom middle of the adornment.
		- Added a DragDropEffect adorner object to allow the addition of a WPF adornment for feedback instead of the standard monochrome cursor.
		- Added dependency properties to allow the user to define their own DragDropEffect adorners.
		- Added default DragDropEffect adorners for the effect None/Copy/Move/Link.
+ **0.1.2** (20 Dec, 2009)
	- Added support for groups within ItemsControls.
	- Use a better algorithm to determine the InsertPosition of a drop.
+ **0.1.1** (25 Nov, 2009)
	- Fixed a bug where mouse clicks were being unnecessarily swallowed on multi-selectable ItemsControls.
	- Documented most commonly used classes.
+ **0.1.0** (11 Nov, 2009)
	- Initial Release.

The original source is from https://code.google.com/archive/p/gong-wpf-dragdrop (but this git repository is now the main source).
