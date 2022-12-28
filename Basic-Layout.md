This is a tutorial to get you started with arranging your UI. If you're already familiar with [WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/?view=netdesktop-6.0), you probably already know everything this tutorial will explain.

-------------------

### Getting Started

UI's with MGUI are defined hierarchically. The `MGWindow` is the outermost node of the visual tree. Most controls have a `Content` property, allowing you to specify exactly 1 child node, and that child node could then have its own `Content`, resulting in a tree structure (visual tree).

<sub>XAML:</sub>
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Width="220" Height="100" Background="White">
    <CheckBox IsChecked="true">
        <TextBlock FontSize="9" Foreground="Black" Text="The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content" />
    </CheckBox>
</Window>
```

<sub>c#:</sub>
```c#
MGWindow Window1 = new(Desktop, 0, 0, 220, 100);
Window1.BackgroundBrush.NormalValue = SolidFillBrushes.White;
MGCheckBox CheckBox = new(Window1, true);
MGTextBlock Text = new(Window1, "The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content", Color.Black, 9);
CheckBox.SetContent(Text);
Window1.SetContent(CheckBox);
```

![window1](https://user-images.githubusercontent.com/9426230/209874328-fe94fc6f-d65e-42de-98bc-feb92151ac6a.png)

Oftentimes you won't want the window to actually look like a window, and will instead just use it as an blank slate for your UI content. This can be achieved manually by doing things like hiding the title bar, setting the Padding and BorderThickness to 0, setting the Background to Transparent etc, or by setting `MGWindow.WindowStyle=WindowStyle.None`:

![window2](https://user-images.githubusercontent.com/9426230/209882901-2eee6eb1-951b-439c-838a-9d7b2115d742.png)

(The background of the Window is Transparent. In this example it's just using Color.CornflowerBlue as that's what the screen was cleared with before drawing the UI)

<sub>XAML:</sub>
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Width="220" Background="White" SizeToContent="Height" WindowStyle="None">
    <CheckBox IsChecked="True">
        <TextBlock FontSize="9" Foreground="Black" Text="The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content" />
    </CheckBox>
</Window>
```

<sub>c#:</sub>
```c#
MGWindow Window1 = new(Desktop, 0, 0, 220, 100);
Window1.BackgroundBrush.NormalValue = SolidFillBrushes.White;
MGCheckBox CheckBox = new(Window1, true);
MGTextBlock Text = new(Window1, "The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content", Color.Black, 9);
CheckBox.SetContent(Text);
Window1.SetContent(CheckBox);
Window1.WindowStyle = WindowStyle.None;
Window1.ApplySizeToContent(SizeToContent.Height, 0, 0);
```

### Containers

What if you wanted to put 2 `CheckBoxes` inside the `Window`? A `Window` can only have 1 element as its `Content`, so you'd need to wrap the `CheckBoxes` inside a container that supports multiple children.

Each container defines its own rules for how it arranges its children. The simplest container is a `StackPanel`, which arranges its children in order, either from Left to Right (`Orientation=Horizontal`) or Top to Bottom (`Orientation=Vertical`).

<sub>XAML:</sub>
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Background="White" MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <StackPanel Orientation="Vertical" Background="Red * 0.2">
        <CheckBox IsChecked="False">
            <TextBlock FontSize="9" Foreground="Black" Text="This CheckBox is unchecked" />
        </CheckBox>
        <CheckBox IsChecked="True">
            <TextBlock FontSize="9" Foreground="Black" Text="This CheckBox is checked" />
        </CheckBox>
    </StackPanel>
</Window>
```

![window3](https://user-images.githubusercontent.com/9426230/209884893-3903e27b-853b-45a6-9026-c55fa06ac73f.png)

TODO: Documentation