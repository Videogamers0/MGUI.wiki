This is a tutorial to get you started with arranging your UI. If you're already familiar with [WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/?view=netdesktop-6.0), you probably already know most of what this tutorial covers, since MGUI is heavily inspired by WPF and has many similar properties and functionality.

-------------------

# Getting Started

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

<sub>XAML:</sub>
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Width="220" SizeToContent="Height" WindowStyle="None">
    <CheckBox IsChecked="True">
        <TextBlock FontSize="9" Foreground="Black" Text="The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content" />
    </CheckBox>
</Window>
```

<sub>c#:</sub>
```c#
MGWindow Window1 = new(Desktop, 0, 0, 220, 100);
MGCheckBox CheckBox = new(Window1, true);
MGTextBlock Text = new(Window1, "The CheckBox is the Window's Content, and this TextBlock is the CheckBox's Content", Color.Black, 9);
CheckBox.SetContent(Text);
Window1.SetContent(CheckBox);
Window1.WindowStyle = WindowStyle.None;
Window1.ApplySizeToContent(SizeToContent.Height, 0, 0);
```
![window2](https://user-images.githubusercontent.com/9426230/209882901-2eee6eb1-951b-439c-838a-9d7b2115d742.png)

(The background of the Window is Transparent. In this example it's just using Color.CornflowerBlue as that's what the screen was cleared with before drawing the UI)

# Common Controls

A control (also commonly referred to as an 'element') generally just refers to any class that represents a visible object in your user interface.

The most commonly-used controls are:

| Control | Example | Purpose |
| ------- | ------- | ------- |
| `Border` | ![controls2](https://user-images.githubusercontent.com/9426230/210031830-6c10a071-8c6c-47ff-956b-7c78919670c0.png) | Acts as an outline for arbitrary content |
| `Button` | ![controls3](https://user-images.githubusercontent.com/9426230/210031971-69d914b8-df29-4a71-8e0b-0819b197b1cd.png) | Rectangular clickable shape that invokes some `Action` when clicked |
| `CheckBox` | ![controls4](https://user-images.githubusercontent.com/9426230/210032428-a884af4c-24ee-4ffd-b237-d30b6c2237e2.gif) | A 2-state button that cycles through checked and unchecked states when clicked<br>Unlike `ToggleButton`, the `Content` of a `CheckBox` is placed outside of the checkable button |
| `ComboBox` | ![controls5](https://user-images.githubusercontent.com/9426230/210032922-7db95e6e-9b34-417f-89e2-f154697399de.gif) | Sometimes called a 'Dropdown', 'Dropdown Box' Dropdown List' etc,<br>allows user to choose 1 value from a predefined list of values.<br>Value choices are displayed in a floating window that is contextually visible. |
| `Image` | ![controls6](https://user-images.githubusercontent.com/9426230/210033036-e4790da3-b971-4a9c-8ac5-3e60b0da2fcd.png) | Draws a `Texture2D` |
| `RadioButton` | ![controls6](https://user-images.githubusercontent.com/9426230/210033365-4afe45ef-5840-4306-b868-d8624516c019.gif) | A 2-state button (like a `CheckBox`) that allows mutual exclusion.<br>Several `RadioButtons` are added to a `RadioButtonGroup` so that only 1 `RadioButton` may be checked at a time |
| `ScrollViewer` | ![controls7](https://user-images.githubusercontent.com/9426230/210033870-c2fbc2b1-a3f4-4c3e-86f0-0bb434e7a4dd.gif) | Enables vertical and/or horizontal scrollbars around content that might require more space than is available |
| `Slider` | ![controls8](https://user-images.githubusercontent.com/9426230/210034127-3481f00a-856b-4316-89ae-ee757b164756.gif) | Draggable number-line to allow choosing a numeric value |
| `TabControl` | ![controls9](https://user-images.githubusercontent.com/9426230/210043508-e6e849e6-b1f9-472b-b545-a0703b2b1028.gif) | Hosts 0 to many `TabItems` |
| `TabItem` | | A single tab within a `TabControl` |
| `TextBlock` | ![controls10](https://user-images.githubusercontent.com/9426230/210043511-6b206a18-2e41-4b0b-8cb4-37a961e8bee6.png) | Renders Text content<br>[Supported markdown can be found here](https://github.com/Videogamers0/MGUI/wiki/Text-Formatting) |
| `TextBox` | ![controls11](https://user-images.githubusercontent.com/9426230/210043976-f79c4211-bb36-4219-a02f-e57f324921b0.gif) | Allows user to input a text value |
| `ToggleButton` | ![controls12](https://user-images.githubusercontent.com/9426230/210044626-b24962cf-2d7d-479d-aff0-e1bbbec6d4b9.gif) | A 2-state button that cycles through checked and unchecked states when clicked<br>Unlike `CheckBox`, the `Content` of a `ToggleButton` is placed directly inside the checkable button |
| `ToolTip` | ![controls13](https://user-images.githubusercontent.com/9426230/210046818-e78a0158-87f7-437a-8690-79e79d368f67.gif) | Content that is attached to a parent, and is contextually visible when the parent is hovered by the mouse<br>`ToolTips` typically follow the mouse cursor (I.E. the top-left corner of the `ToolTip` is positioned where the mouse cursor is)
| `Window` | ![controls1](https://user-images.githubusercontent.com/9426230/210030693-c6039f52-bb25-47db-899e-6e8b03a9a31f.png) | The outermost control that other content is placed upon, like a canvas to paint with your UI |

# Box Model

MGUI controls _mostly_ adhere to the [Box Model](https://www.w3schools.com/css/css_boxmodel.asp) (except not all elements have a `Border`)

![box model1](https://user-images.githubusercontent.com/9426230/209903043-5e7d22e5-8858-4ed0-8bbb-bae3eb4d0244.png)

- `Margin` is empty space reserved outside of the bounds an element draws itself to
- `Padding` is empty space reserved inside the bounds an element draws itself to, but outside the bounds of the element's `Content`

For layout purposes (I.E. measuring how much space an element requires), an element's bounds is Margin+Border+Padding+Content. For rendering purposes (I.E. actually drawing the element), an element's bounds is Border+Padding+Content. The `Background` of an element spans Padding+Content.

Most elements, but not all, have a `Border` built-in to them. If you wish to have a `Border` around an element that doesn't have a built-in `Border`, just wrap it inside of a `Border`:

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Border BorderBrush="Turquoise" BorderThickness="2" Background="Gray">
        <CheckBox Content="CheckBoxes don't have a built-in Border" />
    </Border>
</Window>
```
![border1](https://user-images.githubusercontent.com/9426230/209903371-1b26a676-5f17-4bc5-9c3e-988626e8e4e6.png)

`Margin`, `Padding`, and `BorderThickness` are all of type: `Thickness`.<br>Thicknesses are commonly defined in XAML as a comma delimited string: "{_Left_}, {_Top_}, {_Right_}, {_Bottom_}", or "{_Left+Right_}, {_Top+Bottom_}", or "{_All_}"

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Border BorderBrush="Green" BorderThickness="4, 7, 2, 10" Background="White" Width="50" Height="50" />
</Window>
```
![border2](https://user-images.githubusercontent.com/9426230/209904055-b9a86781-6a35-4f72-baa6-cd54d0d928ed.png) Left is 4px, Top is 7px, Right is 2px, Bottom is 10px

# Size and Alignment

All elements expose these common properties for sizing:

| Type | Property | Description |
| ---- | -------- | ----------- |
| int? | `MinWidth` / `MinHeight` | Min Width/Height in pixels, does not include `Margin`. 0 if null |
| int? | `MaxWidth` / `MaxHeight` | Max Width/Height in pixels, does not include `Margin`. `int.MaxValue` if null |
| int? | `PreferredWidth` / `PreferredHeight` | Desired Width/Height in pixels, does not include `Margin`.<br>If null, element is dynamically sized to be just big enough to draw itself and its `Content`<br>This value is clamped to the range [`MinWidth`, `MaxWidth`] or [`MinHeight`, `MaxHeight`] when possible |
| int | `ActualWidth` / `ActualHeight` | Readonly. The actual Width/Height in pixels, does not include `Margin`.<br>This value isn't updated immediately when changing size-related properties.<br>It's updated the next time the layout of the element is recalculated, during an Update tick |

All elements expose these common properties for alignment:

| Type | Property |
| ---- | -------- |
| HorizontalAlignment | `HorizontalAlignment` |
| HorizontalAlignment | `HorizontalContentAlignment` |
| VerticalAlignment | `VerticalAlignment` |
| VerticalAlignment | `VerticalContentAlignment` |

All alignment properties default to `Stretch`, meaning they will attempt to give as much space as possible to their child, and attempt to take up as much space as their parent offers.

## Understanding Alignments

Content alignments (`HorizontalContentAlignment` / `VerticalContentAlignment`) determine what space an element offers to its children.<br>Regular alignments (`HorizontalAlignment` / `VerticalAlignment`) determine what space an element consumes from what its parent offers.<br>Alignments are processed top-down, starting from the root-level `Window` element.

To understand how space is allocated, let's walk through a simple example. Suppose you have the following `Window`:
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Width="200" Height="100" 
        Background="Cyan" Padding="6" IsUserResizable="False" IsTitleBarVisible="False"
        BorderBrush="Gray" BorderThickness="2">
    <Border BorderBrush="Red" BorderThickness="2" Background="Green" Padding="12">
        <TextBlock Background="Orange" Text="Hello World" />
    </Border>
</Window>
```
![alignment1](https://user-images.githubusercontent.com/9426230/209905765-7419c6fb-8552-4b7d-91f1-50f5cd6f6702.png)

The `Window` is explicitly sized with `Width="200"`, `Height="100"`.<br>The `Window` reserves 6px of `Padding` on each side, and 2px of `BorderThickness` on each side, leaving 184x84 leftover space.<br>Since the `Window's` `VerticalContentAlignment` and `HorizontalContentAlignment` both default to `Stretch`, the `Window` attempts to give all this remaining space to its `Content` (The `Border`).

The `Border` has `VerticalAlignment` and `HorizontalAlignment` set to the default of `Stretch`, so the `Border` decides to consume all 184x84 space that its parent offers.<br>The `Border` reserves 12px `Padding` on each side, and 2px of `BorderThickness` on each side, leaving 156x56 leftover space.<br>Since the `Border's` `VerticalContentAlignment` and `HorizontalContentAlignment` both default to `Stretch`, the `Border` attempts to give all this remaining space to its `Content` (The `TextBlock`).

The `TextBlock` has `VerticalAlignment` and `HorizontalAlignment` set to the default of `Stretch`, so the `TextBlock` decides to consume all 156x56 space that its parent offers.

------------------

Suppose we set the `Border's` `VerticalAlignment=Center`:
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Width="200" Height="100" 
        Background="Cyan" Padding="6" IsUserResizable="False" IsTitleBarVisible="False"
        BorderBrush="Gray" BorderThickness="2">
    <Border VerticalAlignment="Center" BorderBrush="Red" BorderThickness="2" Background="Green" Padding="12">
        <TextBlock Background="Orange" Text="Hello World" />
    </Border>
</Window>
```
![alignment2](https://user-images.githubusercontent.com/9426230/209906586-2a84203c-324b-4f6e-bed8-67ca5315eab2.png)

Now the `Border` is still offered 184x84 by its parent (the `Window`), but decides to only consume 47px of Height because that's the minimum Height it needs to draw itself and its `Content`. Those 47px are taken from the center of the Rectangular bounding box it was offered.

-------------

Now try setting the `TextBlock's` `HorizontalAlignment=Right`:
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Left="200" Top="200" Width="200" Height="100" 
        Background="Cyan" Padding="6" IsUserResizable="False" IsTitleBarVisible="False"
        BorderBrush="Gray" BorderThickness="2">
    <Border VerticalAlignment="Center" BorderBrush="Red" BorderThickness="2" Background="Green" Padding="12">
        <TextBlock HorizontalAlignment="Right" Background="Orange" Text="Hello World" />
    </Border>
</Window>
```
![alignment3](https://user-images.githubusercontent.com/9426230/209906866-0aaec0d3-43f6-4329-8e2f-ac10396b3811.png)

What if we also set the `Border's` `HorizontalContentAlignment=Left`?:
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Left="200" Top="200" Width="200" Height="100" 
        Background="Cyan" Padding="6" IsUserResizable="False" IsTitleBarVisible="False"
        BorderBrush="Gray" BorderThickness="2">
    <Border VerticalAlignment="Center" HorizontalContentAlignment="Left" BorderBrush="Red" BorderThickness="2" Background="Green" Padding="12">
        <TextBlock HorizontalAlignment="Right" Background="Orange" Text="Hello World" />
    </Border>
</Window>
```
![alignment4](https://user-images.githubusercontent.com/9426230/209906978-f6c66ea4-f821-4ec0-93f8-8f241ab98360.png)

The `HorizontalContentAlignment` of the parent (`Border`) took precedence over the `HorizontalAlignment` of the child (`TextBlock`), so the child ends up aligned Left. In other words, the Horizontal positioning of the innermost child (`TextBlock`) is dependent on these properties, in this order:

1. `Window's` `HorizontalContentAlignment`
2. `Border's` `HorizontalAlignment`
3. `Border's` `HorizontalContentAlignment`
4. `TextBlock's` `HorizontalAlignment`

Because alignments are processed in top-down order.

# Containers

What if you wanted to put 2 `CheckBoxes` inside a `Window`? A `Window` can only have 1 element as its `Content`, so you'd need to wrap the `CheckBoxes` inside a container that supports multiple children.

Each container defines its own rules for how it arranges its children. 

## StackPanel

`StackPanels` arrange their children in order, either from Left to Right (`Orientation=Horizontal`) or Top to Bottom (`Orientation=Vertical`).

<sub>XAML:</sub>
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <StackPanel Orientation="Vertical" Background="MediumPurple">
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

`StackPanels` only allocate as much space as is requested to the children. They make no guarantee that the children will fill all of the `StackPanel's` available space.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <StackPanel Orientation="Horizontal" Background="Red" Width="300" Height="100">
        <Border Background="Green" Content="This element requests 150px" Width="150" />
        <Border Background="Orange" Content="This element requests 100px" Width="100" />
    </StackPanel>
</Window>
```
![window5](https://user-images.githubusercontent.com/9426230/209892002-c203e123-bff8-4c56-af35-d12fc9fe80c3.png)

<sub>StackPanel Width=300<br>
StackPanel Remaining Width to allocate=300<br>
1st child requests 150, receives 150<br>
StackPanel Remaining Width to allocate=300-150=150<br>
2nd child requests 100, receives 100<br>
StackPanel Remaining Width to allocate=150-100=50, no children receive this Width</sub>

If there isn't enough space for all the children, space is allocated first-come first-serve until it runs out.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <StackPanel Orientation="Horizontal" Background="Red" Width="220" Height="100">
        <Border Background="Green" Content="This element requests 150px" Width="150" />
        <Border Background="Orange" Content="This element requests 100px" Width="100" />
    </StackPanel>
</Window>
```
![window4](https://user-images.githubusercontent.com/9426230/209891855-025f2cc4-36d5-42ac-bd79-03b638907aa4.png)

<sub>StackPanel Width=220<br>
StackPanel Remaining Width to allocate=220<br>
1st child requests 150, receives 150<br>
StackPanel Remaining Width to allocate=220-150=70<br>
2nd child requests 100, receives 70</sub>

If you want a uniform padding between children, set `StackPanel.Spacing` to a non-zero value.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <StackPanel Orientation="Horizontal" Background="Red" Height="50" Spacing="20">
        <Border Background="Green" Content="1" Width="40" />
        <Border Background="Purple" Content="2" Width="40" />
        <Border Background="Brown" Content="3" Width="40" />
        <Border Background="Magenta" Content="4" Width="40" />
    </StackPanel>
</Window>
```
![window6](https://user-images.githubusercontent.com/9426230/209892313-6a3d6f66-0ac5-4db8-a49d-331dbc9b33d3.png)

## DockPanel

`DockPanels` arrange their children by 'docking' them to an edge (Left, Top, Right, or Bottom). Use the `Dock` property to specify which edge the child should be anchored to. The last child is given all the remaining space, effectively ignoring its `Dock` value.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <DockPanel Background="Red" Width="250" Height="120">
        <Border Dock="Left" Background="Green" Content="Docked Left" />
        <Border Dock="Top" Background="Purple" Content="Docked Top" />
        <Border Dock="Bottom" Background="Orange" Content="Docked Bottom but is last child, spans all remaining space" />
    </DockPanel>
</Window>
```
![dockpanel1](https://user-images.githubusercontent.com/9426230/209892656-3e111d86-3786-4c96-bda8-4bb253951cc3.png)

If you don't want the last child to fill all remaining space, then just add a graphic-less dummy child to the end of the `DockPanel's` children:
```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <DockPanel Background="Red" Width="250" Height="120">
        <Border Dock="Left" Background="Green" Content="Docked Left" />
        <Border Dock="Top" Background="Purple" Content="Docked Top" />
        <Border Dock="Bottom" Background="Orange" Content="Docked Bottom" />
        
        <!-- This element has no graphics, it's just here to fill all remaining space of the DockPanel -->
        <!-- We could also use a Border with BorderThickness=0, Background=Transparent, or a ContentPresenter with Background=Transparent etc -->
        <Spacer />
    </DockPanel>
</Window>
```
![dockpanel4](https://user-images.githubusercontent.com/9426230/209893562-21af6870-0780-4464-a574-5285b54d908c.png)

You can dock multiple children to the same edge:

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <DockPanel Background="Red" Width="250" Height="120">
        <Border Dock="Left" Background="Green" Content="Docked Left" />
        <Border Dock="Top" Background="Purple" Content="Docked Top #1" />
        <Border Dock="Top" Background="Magenta" Content="Docked Top #2" />
        <Border Dock="Bottom" Background="Orange" Content="Last child" />
    </DockPanel>
</Window>
```
![dockpanel2](https://user-images.githubusercontent.com/9426230/209892819-1af6bd34-df53-4e88-8f6a-516b66f55dfa.png)

The space is allocated inwards. The first child to be docked to the edge will be closer to the outermost edge of the entire `DockPanel`. Space is also allocated in first-come first-serve order. Try docking multiple children to the same edge, but don't add those children to the `DockPanel` consecutively:

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <DockPanel Background="Red" Width="250" Height="120">
        <Border Dock="Top" Background="Purple" Content="Docked Top #1" />
        <Border Dock="Left" Background="Green" Content="Docked Left" />
        <Border Dock="Top" Background="Magenta" Content="Docked Top #2" />
        <Border Dock="Bottom" Background="Orange" Content="Last child" />
    </DockPanel>
</Window>
```
![dockpanel3](https://user-images.githubusercontent.com/9426230/209893026-afc37366-218d-4201-9a84-ccfbe5263e05.png)

<sub>The Purple Border is docked to the top first, receiving the remaining unallocated width of the `DockPanel`, and just as much height as it needed.<br>
Then the Green Border is docked to the left, receiving the remaining unallocated height of the `DockPanel`, and just as much width as it needed.<br>
Then the Magenta Border is docked to the top, receiving the remaining unallocated width of the `DockPanel`, and just as much height as it needed.<br>
Then the Orange Border fills all remaining unallocated width and height of the `DockPanel`, because it is the last child.</sub>

## OverlayPanel

`OverlayPanels` arrange their children on top of each other. Children are drawn in ascending order of their `ZIndex` values, or in the order they were added to the `OverlayPanel` if no `ZIndex` is specified.

(Tip: You can easily specify Alpha transparency in XAML by multiplying a color by a decimal value, such as `Background="Purple * 0.7"`)

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <OverlayPanel Background="White" Width="200" Height="60">
        <Border Background="Orange" VerticalAlignment="Bottom" Content="First child" />
        <Border Background="Purple * 0.7" VerticalAlignment="Stretch" Content="Second child" />
    </OverlayPanel>
</Window>
```
![overlay1](https://user-images.githubusercontent.com/9426230/209893992-ab2dd480-fb27-46cc-93de-ff7d5d65a490.png)

If we swapped the order of the children, we'd get:

![overlay2](https://user-images.githubusercontent.com/9426230/209894104-0440c4e7-b8d3-479d-b980-00e5bad0ca9a.png)

You can also specify an `Offset` to apply to the children (Default value = `"0, 0, 0, 0"` (Left, Top, Right, Bottom))

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <OverlayPanel Background="Red" Width="200" Height="50">
        <Border Background="Purple" VerticalAlignment="Stretch" Content="First child" Offset="15, 3, 6, 25" />
        <Border Background="Orange" VerticalAlignment="Bottom" Content="Second child" Offset="5, 0, 12, 10" />
    </OverlayPanel>
</Window>
```
![overlay3](https://user-images.githubusercontent.com/9426230/209894320-e686b8bc-9132-40cf-8f02-a77d6f71bf03.png)

If you want more control over the ordering of the children, you can specify a `ZIndex` value on each child.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <OverlayPanel Background="Red" Width="200" Height="50">
        <Border Background="Purple" Content="First child" Offset="15, 3, 62, 25" ZIndex="0.01" />
        <Border Background="Orange" Content="Second child" Offset="5, 0, 50, 10" ZIndex="10" VerticalAlignment="Bottom" />
        <Border Background="Green" Content="Third child" Offset="120, 10, 4, 18" ZIndex="-10" />
    </OverlayPanel>
</Window>
```

![overlay4](https://user-images.githubusercontent.com/9426230/210911988-33365981-e370-43e3-ac6e-e1ad3ebc20b2.png)

Even though the Green `Border` is added last, it appears underneath the other children because it has the lowest `ZIndex` value. (Children without a `ZIndex` are rendered first. If multiple children have the same `ZIndex`, ordering is based on the order the child was added to the panel)



## Grid

`Grids` arrange their children according to the row+column (cell) they're placed in. You must configure at least one `RowDefinition` and at least one `ColumnDefinition`. These definitions define sizing constraints that are used to arrange the cells' contents. Then you must specify the `Row` and `Column` zero-based index that each child resides in.

### Definitions

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Length="45px" />
            <RowDefinition Length="75px" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Length="100px" />
            <ColumnDefinition Length="80px" />
        </Grid.ColumnDefinitions>

        <Border Row="0" Column="0" Background="Red" Content="Content of Cell=(0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of Cell=(0,1)" />
        <Border Row="1" Column="0" Background="Green" Content="Content of Cell=(1,0)" />
        <Border Row="1" Column="1" Background="MediumPurple" Content="Content of Cell=(1,1)" />
    </Grid>
</Window>
```
![grid1](https://user-images.githubusercontent.com/9426230/212405045-8f242c47-2247-4e4e-935e-2f08946e4c8f.png)

Each `RowDefinition` or `ColumnDefinition` must have a `Length` value. `Lengths` can be defined using one of these 3 formats:

| Length Type | Examples | Description |
| ----------- | -------- | ----------- |
| `Auto` | `Length="Auto"` | _Auto_-sized definitions will compute the minimally-required size needed to display all the contents within that row or column.<br><br>For a `RowDefinition`, the `Grid` measures all children within that row, and sets the Row's Height to the maximum Height of those children. For a `ColumnDefinition`, the `Grid` measures all children within that column, and sets the Column's Width to the maximum Width of those children. |
| `Pixel` | `Length="100px"`<br>`Length="45"` | _Pixel_-sized definitions are explicitly sized by a given number of pixels. Pixels must be a positive integer value, optionally suffixed with `px` |
| `Weighted` | `Length="*"`<br>`Length="0.4*"` | _Weighted_-sized definitions consume a percentage of the grid's available space.<br><br>If you have multiple weighted definitions, they will each receive a proportional percentage of the remaining space.<br>**Example**: Row1's `Length` is `0.8*`, Row2's `Length` is `1.3*`. Row1 will receive 0.8/(0.8+1.3)=38.1% of the space, Row2 will receive 1.3/(0.8+1.3)=61.9%<br><br>`Weighted` definitions are allocated space _after_ `Auto` and `Pixel` sized definitions. |

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="White" Height="300" Width="450">
        <Grid.RowDefinitions>
            <RowDefinition Length="Auto" />
            <RowDefinition Length="100px" />
            <RowDefinition Length="0.65*" />
            <RowDefinition Length="0.35*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Length="Auto" />
            <ColumnDefinition Length="80" />
            <ColumnDefinition Length="*" />
        </Grid.ColumnDefinitions>

        <Border Row="0" Column="0" Background="Red" Content="(0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="(0,1)" />
        <Border Row="0" Column="2" Background="Green" Content="(0,2)" />
        
        <Border Row="1" Column="0" Background="MediumPurple" Content="(1,0)" />
        <Border Row="1" Column="1" Background="Purple" Content="(1,1)" />
        <Border Row="1" Column="2" Background="LightGray" Content="(1,2)" />
        
        <Border Row="2" Column="0" Background="Magenta" Content="(2,0)" />
        <Border Row="2" Column="1" Background="Cyan" Content="(2,1)" />
        <Border Row="2" Column="2" Background="Navy" Content="(2,2)" />
        
        <Border Row="3" Column="0" Background="Gold" Content="(3,0)" />
        <Border Row="3" Column="1" Background="Crimson" Content="(3,1)" />
        <Border Row="3" Column="2" Background="Coral" Content="(3,2)" />
    </Grid>
</Window>
```
![grid2](https://user-images.githubusercontent.com/9426230/212409905-fec1cde1-0ac2-4b91-bebf-7392a4b8fe4f.png)

### Size Constraints

You may specify minimum/maximum constraints on each `RowDefinition` or `ColumnDefinition`.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="White" Height="300" Width="200">
        <Grid.RowDefinitions>
            <RowDefinition Length="*" MaxHeight="70" />
            <RowDefinition Length="*" />
            <RowDefinition Length="*" MinHeight="190" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Length="*" />
        </Grid.ColumnDefinitions>

        <Border Row="0" Column="0" Background="Red" Content="(0,0)" />
        <Border Row="1" Column="0" Background="Orange" Content="(0,1)" />
        <Border Row="2" Column="0" Background="Magenta" Content="(0,2)" />
    </Grid>
</Window>
```
![grid3](https://user-images.githubusercontent.com/9426230/212412761-15ba3c47-987c-4caf-b434-dffc134a1190.png)

The `Grid` is explicitly set to `Height="300"`. It contains 3 `RowDefinitions`, each requesting 1/3 of the height. Normally, each of these rows would receive 1/3*300=100px of height. But because there are `MinHeight` and `MaxHeight` constraints, the calculation changes as follows:

- (There are currently **300px** of remaining unallocated Height, and the sum of the weights is currently **3.0**)
- `RowDefinitions` with a `MaxHeight` are processed first (because if the Row's Height is truncated, it frees up more Height for the next Row to consume) 
  - This row is processed: `<RowDefinition Length="*" MaxHeight="70" />`
  - It receives `Math.Clamp(1.0 / 3.0 * 300, 0, 70)` = 70px.
- (There are now 300-70=**230px** of remaining unallocated Height, and the sum of the remaining weights is now **2.0**)
- `RowDefinitions` with a `MinHeight` are processed next (because if the Row's Height is increased to it's `MinHeight`, it consumes more Height than usual, leaving less leftover Height for the next `Weighted` Rows to consume) 
  - This row is processed: `<RowDefinition Length="*" MinHeight="190" />`
  - It receives `Math.Clamp(1.0 / 2.0 * 230, 190, int.MaxValue)` = 190px.
- (There are now 230-190=**40px** of remaining unallocated Height, and the sum of the remaining weights is now **1.0**)
- `RowDefinitions` without a `MinHeight` nor a `MaxHeight` are processed last
  - This row is processed: `<RowDefinition Length="*" />`
  - It receives `Math.Clamp(1.0 / 1.0 * 40, 0, int.MaxValue)` = 40px.

### Alternative Syntax

For convenience, you can also specify several `RowDefinitions` or `ColumnDefinitions` using a single string value that is parsed to a list of values, by utilizing the `RowLengths` and `ColumnLengths` string properties instead of the `RowDefinitions` and `ColumnDefinitions` List properties.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="White" Height="300" Width="200" RowLengths="*[,70],*,*[190,]" ColumnLengths="*">
        <Border Row="0" Column="0" Background="Red" Content="(0,0)" />
        <Border Row="1" Column="0" Background="Orange" Content="(0,1)" />
        <Border Row="2" Column="0" Background="Magenta" Content="(0,2)" />
    </Grid>
</Window>
```

Values are delimited by a comma `,`, and can optionally contain Minimum/Maximum size constraints inside Brackets `[` `]`<br>
- `RowLengths="*[,70],*,*[190,]"` parses to 3 `RowDefinitions`:
  - `*[,70]`
    - `Length="*"`, `MinHeight=null`, `MaxHeight="70"`
  - `*`
    - `Length="*"`, `MinHeight=null`, `MaxHeight=null`
  - `*[190,]`
    - `Length="*"`, `MinHeight="190", `MaxHeight=null`

Complex example: `ColumnLengths="Auto[20,50],1.2*[,200],16px,60,*,1.5*[80,300]"`

### Rendering Order

You can add multiple children to the same cell. The children are drawn in the order they were added, so children added last appear on top.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="LightGray" Padding="5" RowLengths="Auto" ColumnLengths="Auto">
        <Border Row="0" Column="0" Background="Red" Content="First Child of (0,0)" Margin="0,0,12,12" />
        <Border Row="0" Column="0" Background="LightBlue * 0.85" Content="Second Child of (0,0)" Margin="12,12,0,0" />
    </Grid>
</Window>
```
![grid4](https://user-images.githubusercontent.com/9426230/212436575-edc9f9f5-363e-42c0-8637-e828541ebaf1.png)

### RowSpan / ColumnSpan

Use the `RowSpan` or `ColumnSpan` properties to allow a child to span multiple cells.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="LightGray" RowLengths="70,60" ColumnLengths="140,140">
        <Border Row="0" Column="0" Background="Red" Content="Content of (0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of (0,1)" />
        <Border Row="1" Column="0" Background="Magenta" Content="Content of (1,0)" />
        <Border Row="1" Column="1" Background="MediumPurple" Content="Content of (1,1)" />
        
        <Border Row="0" Column="0" ColumnSpan="2" Background="LightBlue" Opacity="0.8" Content="Stretches (0,0) to (0,1), centered" HorizontalAlignment="Center" VerticalAlignment="Center" />
        <Border Row="1" Column="0" ColumnSpan="2" Background="Green" Opacity="0.8" Content="Stretches (1,0) to (1,1), aligned bottom" VerticalAlignment="Bottom" Margin="0,0,0,5" />
        <Border Row="0" Column="0" RowSpan="2" ColumnSpan="2" Background="Blue" Opacity="0.8" Content="Stretches (0,0) to (1,1), centered" 
                HorizontalAlignment="Center" VerticalAlignment="Center" />
    </Grid>
</Window>
```
![grid5](https://user-images.githubusercontent.com/9426230/212438000-459efd7d-3cc6-4c9a-b971-824a0e251e7e.png)

Warning - If a child spans multiple cells, the `Grid` measurement logic still treats it as if it only exists in a single cell. This may cause unexpected results if your `RowDefinitions` or `ColumnDefinitions` are using `Length="Auto"`.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="LightGray" RowLengths="50" ColumnLengths="Auto,Auto">
        <Border Row="0" Column="0" Background="Red" Content="Content of (0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of (0,1)" />
        <Border Row="0" Column="0" ColumnSpan="2" Background="MediumPurple" Content="Stretches from (0,0) to (0,1)" VerticalAlignment="Bottom" Margin="5" />
    </Grid>
</Window>
```
![grid6](https://user-images.githubusercontent.com/9426230/212438580-edb9ec0e-7d5f-4964-a22b-eaa5abef2157.png)

As a workaround, consider setting `GridAffectsMeasure="false"` on the child that spans multiple cells:

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="LightGray" RowLengths="50" ColumnLengths="Auto,Auto">
        <Border Row="0" Column="0" Background="Red" Content="Content of (0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of (0,1)" />
        <Border Row="0" Column="0" ColumnSpan="2" GridAffectsMeasure="False" Background="MediumPurple" Content="Stretches from (0,0) to (0,1)" VerticalAlignment="Bottom" Margin="5" />
    </Grid>
</Window>
```
![grid7](https://user-images.githubusercontent.com/9426230/212438759-b28ed435-f2eb-4368-ae8b-85fbf8189a53.png)

### Cell Spacing

Use the `RowSpacing` and `ColumnSpacing` properties to apply padding between each row or column.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="LightGray" Padding="2" RowLengths="45,75,60" ColumnLengths="100,80" RowSpacing="8" ColumnSpacing="20">
        <Border Row="0" Column="0" Background="Red" Content="Content of Cell=(0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of Cell=(0,1)" />
        <Border Row="1" Column="0" Background="Green" Content="Content of Cell=(1,0)" />
        <Border Row="1" Column="1" Background="MediumPurple" Content="Content of Cell=(1,1)" />
        <Border Row="2" Column="0" Background="Magenta" Content="Content of Cell=(2,0)" />
        <Border Row="2" Column="1" Background="Coral" Content="Content of Cell=(2,1)" />
    </Grid>
</Window>
```
![grid8](https://user-images.githubusercontent.com/9426230/212439266-bba63f19-42a8-4682-a52f-98e332cd7f9a.png)

### GridLines

Use the `GridLinesVisibility`, `GridLineIntersectionHandling`, `GridLineMargin`, `HorizontalGridLineBrush`, and `VerticalGridLineBrush` properties to manage the `Grid's` gridlines.

| Type | Property | Possible Values | Description |
| ---- | -------- | --------------- | ----------- |
| `GridLinesVisibility` | `GridLinesVisibility` | `None`, `InnerHorizontal`, `TopEdge`, `BottomEdge`, `InnerVertical`, `LeftEdge`, `RightEdge`, `All`, `AllHorizontal`, `AllVertical` | Determines which grid lines, if any, will be visible. This is a `Flags` enum, so you may use bitwise operators to combine them, such as `TopEdge \| BottomEdge \| LeftEdge` if you only wanted gridlines on certain locations. |
| `GridLineIntersection` | `GridLineIntersectionHandling` | `HorizontalThenVertical`, `VerticalThenHorizontal` | Determines the order in which grid lines are drawn, which affects how the intersection points of the gridlines will appear. |
| `int` | `GridLineMargin` | | Can be used to reserve a defined amount of empty space around the gridlines. You can also think of this as a margin around each cell in the `Grid` |
| `IFillBrush` | `HorizontalGridLineBrush` | | The brush used to draw horizontal gridlines. |
| `IFillBrush` | `VerticalGridLineBrush` | | The brush used to draw vertical gridlines. |

Example:

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="Cyan" Padding="2" RowLengths="45,75,60" ColumnLengths="100,80" RowSpacing="12" ColumnSpacing="12"
          GridLinesVisibility="All" GridLineMargin="3" GridLineIntersectionHandling="HorizontalThenVertical" HorizontalGridLineBrush="Purple" VerticalGridLineBrush="MediumPurple">
        <Border Row="0" Column="0" Background="Red" Content="Content of Cell=(0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of Cell=(0,1)" />
        <Border Row="1" Column="0" Background="Green" Content="Content of Cell=(1,0)" />
        <Border Row="1" Column="1" Background="MediumPurple" Content="Content of Cell=(1,1)" />
        <Border Row="2" Column="0" Background="Magenta" Content="Content of Cell=(2,0)" />
        <Border Row="2" Column="1" Background="Coral" Content="Content of Cell=(2,1)" />
    </Grid>
</Window>
```
![grid9](https://user-images.githubusercontent.com/9426230/212441185-154d09e2-1e43-41c0-8952-62ea163a8bd5.png)

The horizontal gridlines are 4px tall because `RowSpacing-GridLineMargin*2=4`.The vertical gridlines are 4px wide because `ColumnSpacing-GridLineMargin*2=4`. So the spacing properties define how much empty space is between consecutive rows or columns, and then the `GridLineMargin` is reserved on each edge of that space. All leftover space is used to fill in the gridline.

(Note: The `GridLineMargin` is not reserved along the outer edges of the `Grid`. If you want empty space along the outer edge, set `Grid.Padding` to a non-zero value instead.)

### Selection

Use the `SelectionMode`, `SelectionBackground`, `SelectionOverlay`, and `CanDeselectByClickingSelectedCell` properties to manage `Grid's` selection capabilities. Use `Grid.CurrentSelection.GetCells()` method to get the cells that are currently selected (`CurrentSelection` may be null).

| Type | Property | Values | Description |
| ---- | -------- | ------ | ----------- |
| `GridSelectionMode` | `SelectionMode` | `None`, `Row`, `Column`, `Cell` | Determines what type of selection the user may make by clicking within the `Grid`. |
| `IFillBrush` | `SelectionBackground` | | A brush that is drawn _underneath_ selected cell(s). The content of the cell is drawn after this brush. |
| `IFillBrush` | `SelectionOverlay` | | A brush that is drawn _overtop of_ selected cell(s). The content of the cell is drawn before this brush. This brush should typically have some transparency. |
| bool | `CanDeselectByClickingSelectedCell` | | If true, user may click on a selected cell to set the `Grid's` `CurrentSelection` back to null. |
| `GridSelection` | `CurrentSelection` | | Retrieves the current selection of the `Grid`, if any (can be null) |

Example: (`SelectionMode="Cell"`)

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Background="Cyan" Padding="2" RowLengths="45,75" ColumnLengths="100,80" RowSpacing="12" ColumnSpacing="12" SelectionMode="Cell" SelectionOverlay="Yellow * 0.5">
        <Border Row="0" Column="0" Background="Red" Content="Content of Cell=(0,0)" />
        <Border Row="0" Column="1" Background="Orange" Content="Content of Cell=(0,1)" />
        <Border Row="1" Column="0" Background="Green" Content="Content of Cell=(1,0)" />
        <Border Row="1" Column="1" Background="MediumPurple" Content="Content of Cell=(1,1)" />
    </Grid>
</Window>
```
![grid10](https://user-images.githubusercontent.com/9426230/212442628-e65d7e1b-1190-480e-94c6-2a4012b08f44.gif)

Try setting `SelectionMode` to `Row`:

![grid11](https://user-images.githubusercontent.com/9426230/212442763-095bf90f-2ca4-49b7-b675-2fb55df441a8.gif)

### GridSplitters

`GridSplitters` can be placed within a `Grid`, allowing the user to click and drag them to dynamically resize the `Grid's` rows or columns.

```xaml
<Window xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
        Left="200" Top="200" MinHeight="0" SizeToContent="WidthAndHeight" WindowStyle="None">
    <Grid Width="500" Height="500" Background="LightGray" RowLengths="200[100,],16,*[100,]" ColumnLengths="*[100,],12,200[100,]">
        <Border Row="0" Column="0" Background="Red" Content="Content of Cell=(0,0)" />
        <Border Row="2" Column="0" Background="Magenta" Content="Content of Cell=(2,0)" />
        <Border Row="0" Column="2" Background="Orange" Content="Content of Cell=(0,2)" />
        <Border Row="2" Column="2" Background="MediumPurple" Content="Content of Cell=(2,2)" />

        <GridSplitter Row="1" Column="0" ColumnSpan="3" />
        <GridSplitter Row="0" Column="1" RowSpan="3" />
    </Grid>
</Window>
```
![grid12](https://user-images.githubusercontent.com/9426230/212444984-80a72eac-e237-442c-bb86-e193d28be419.gif)

It's common to make vertical `GridSplitters` span multiple rows via `RowSpan`, or horizontal `GridSplitters` span multiple columns via `ColumnSpan`). Also notice that the resizing still respected the `MinHeight` and `MinWidth` values applied to the rows and columns in the above example.



TODO: Other containers such as HeaderedContentPresenter and UniformGrid.
More documentation coming soon... probably...
