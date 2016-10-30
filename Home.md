![logo](GongSolutions.Wpf.DragDrop.Full.png)

## Introduction

The **GongSolutions.WPF.DragDrop** library is an easy to use drag'n'drop framework for WPF.

## Features

+ Works with MVVM : the logic for the drag and drop can be placed in a ViewModel. No code needs to be placed in codebehind, instead attached properties are used to bind to a drag handler/drop handler in a ViewModel.
+ Works with multiple selections.
+ Can drag data within the same control to re-order, or between controls.
+ Works with `ListBox`, `ListView`, `TreeView`, `DataGrid` and any other `ItemsControl`.
+ Can insert, move or copy an item into a collection of the same control or into another.
+ Can display Adorners to give the user visual feedback of the operation in progress.
+ Has sensible defaults so that you have to write less code for common operations.

## Want to say thanks?

+ This framework is free, can be used in commercial applications too, so please hit the :star: Star :star: button, cause this is the only payment (Cash donations are also being accepted ;-P ).

## Installation

You can download or fork the source code and compile it. You need at least VS Community 2015 or higher.  
Or: You take the latest version from NuGet: [https://www.nuget.org/packages/gong-wpf-dragdrop](https://www.nuget.org/packages/gong-wpf-dragdrop/)

## Strong naming

I will not do this anymore for this packages (started with v1.0). If you need this then you should use the [Strong Namer](https://github.com/dsplaisted/strongnamer) from @dsplaisted, it's an easy to add NuGet package which will help you.

## Namespace

To use `GongSolutions.WPF.DragDrop` in your application you need to add the namespace to your Xaml files.

```xaml
xmlns:dd="urn:gong-wpf-dragdrop"
```

or

```xaml
xmlns:dd="clr-namespace:GongSolutions.Wpf.DragDrop;assembly=GongSolutions.Wpf.DragDrop"
```
