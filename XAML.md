### XAML

All MGUI-related controls can be created and manipulated through c# code, but in many cases, XAML is preferable as it's often more concise. XAML strings can be parsed into `MGElement` instances via the `Load<T>(...)` and `LoadRootWindow(...)` static methods in [MGUI.Core.UI.XAML.XAMLParser](https://github.com/Videogamers0/MGUI/blob/master/MGUI.Core/UI/XAML/XAMLParser.cs)

Recommended usage:
- Add a .xaml file to your project, with `Build Action` = `Embedded Resource`
- In your c# code:
  - Read the embedded resource into a string
  - Call `MGUI.Core.UI.XAML.XAMLParser.LoadRootWindow(...)` or `MGUI.Core.UI.XAML.XAMLParser.Load<T>(...)`

```c#
public static string ReadEmbeddedResourceAsString(Assembly CurrentAssembly, string ResourceName)
{
    using (Stream ResourceStream = CurrentAssembly.GetManifestResourceStream(ResourceName))
    using (StreamReader Reader = new StreamReader(ResourceStream))
    return Reader.ReadToEnd();
}

...

//  Parse the XAML into an MGWindow instance
MGDesktop Desktop = ...
Assembly CurrentAssembly = Assembly.GetExecutingAssembly();
string ResourceName = $"{nameof(MyProject)}.{nameof(XAMLResources)}.Window1.xaml"; // Fill this in with your resource name
string XAMLString = ReadEmbeddedResourceAsString(CurrentAssembly, ResourceName);
MGWindow Window = XAMLParser.LoadRootWindow(Desktop, XAMLString, false);
```

XAML is initially parsed to a middleman type, whose name is prefixed with "XAML", such as `XAMLWindow` or `XAMLButton`. These objects are then converted to `MGElement` instances such as `MGWindow` or `MGButton`.

Sample XAML:
```xaml
<XAMLWindow xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core" 
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Left="100" Top="100" Width="200" Height="100"
            BorderBrush="Crimson" BorderThickness="2" Background="White" TextForeground="Black" 
            Padding="10" TitleText="XAML Test" IsUserResizable="False">
    <XAMLTextBlock Text="Hello World" Padding="10" Background="LightGray" TextAlignment="Center" />
</XAMLWindow>
```

Result:

![MGUI_XAML1](https://user-images.githubusercontent.com/9426230/202819782-f35c7c54-0717-4833-8532-ec7807917f59.png)

Notice that we've defined the default xml namespace as `clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core` You also could have achieved the same result with this XAML:
```xaml
<Window Left="100" Top="100" Width="200" Height="100"
        BorderBrush="Crimson" BorderThickness="2" Background="White" TextForeground="Black" 
        Padding="10" TitleText="XAML Test" IsUserResizable="False">
    <TextBlock Text="Hello World" Padding="10" Background="LightGray" TextAlignment="Center" />
</Window>
```

The XAMLParser will automatically replace element aliases such as `Window` with their corresponding `XAMLWindow` if you set the `SantitizeXAMLString` parameter to `true` when calling `XAMLParser.Load<T>(...)`/`XAMLParser.LoadRootWindow(...)`. But you may prefer to use the actual name instead of an alias because then the Visual Studio XAML editor window can provide autocomplete suggestions.

![MGUI_XAML_Autocomplete](https://user-images.githubusercontent.com/9426230/202820774-decaa373-b314-4ef5-9933-31be4430c222.png)

A few common properties also have optional abbreviated property names:

| Property | Abbreviation(s) |
| -------- | --------------- |
| HorizontalAlignment | HA |
| HorizontalContentAlignment | HCA |
| VerticalAlignment | VA |
| VerticalContentAlignment | VCA |
| Background | BG |
| BorderBrush | BB |
| BorderThickness | BT |

### Referencing XAML Elements in c#

Everything that can be done in XAML can also be done in c#. But not everything that can be done in c# can be done in XAML. Oftentimes you will need to apply a `Name` to an element defined in XAML.
```xaml
<XAMLWindow xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core" 
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Left="100" Top="100" Width="200" Height="100"
            IsTitleBarVisible="False" IsUserResizable="False" Padding="0" BorderThickness="0">
    <XAMLButton Name="Button_Sample1" Content="Click me" HorizontalContentAlignment="Center" VerticalContentAlignment="Center" />
</XAMLWindow>
```
Then you can retrieve the element in your c# code using `MGWindow.GetElementByName<T>(string)` instance method:
```c#
MGWindow Window1 = XAMLParser.LoadRootWindow(Desktop, XAMLString, false);
MGButton Button_Sample1 = Window1.GetElementByName<MGButton>("Button_Sample1");
Button_Sample1.AddCommandHandler((button, e) =>
{
    //  This delegate is invoked when the button is clicked
    button.SetContent("Clicked");
});
```

### Generic Types

Some `MGElement` types have a generic type parameter, such as `MGComboBox<TItemType`, `MGListBox<TItemType>`, and `MGListView<TItemType>`. To specify a generic type in XAML, use the [x:Type Markup Extension](https://learn.microsoft.com/en-us/dotnet/desktop/xaml-services/xtype-markup-extension). For example, suppose you have a simple `Person` object:
```c#
public readonly record struct Person(int Id, string FirstName, string LastName, bool IsMale);
```
And you want to use this type for an `MGListView<TItemType>`'s ItemsSource.
```xaml
<XAMLWindow xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core" 
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Left="100" Top="100" Width="300" Height="300"
            TitleText="ListView Sample">
    <XAMLListView Name="ListView_Sample1" xmlns:local="clr-namespace:MGUI.Samples;assembly=MGUI.Samples" ItemType="{x:Type local:Person}">
        <XAMLListViewColumn Width="50">
            <XAMLListViewColumn.Header>
                <XAMLTextBlock IsBold="True" TextAlignment="Center" Text="Id" />
            </XAMLListViewColumn.Header>
        </XAMLListViewColumn>
        <XAMLListViewColumn Width="*">
            <XAMLListViewColumn.Header>
                <XAMLTextBlock IsBold="True" TextAlignment="Center" Text="First Name" />
            </XAMLListViewColumn.Header>
        </XAMLListViewColumn>
        <XAMLListViewColumn Width="*">
            <XAMLListViewColumn.Header>
                <XAMLTextBlock IsBold="True" TextAlignment="Center" Text="Last Name" />
            </XAMLListViewColumn.Header>
        </XAMLListViewColumn>
    </XAMLListView>
</XAMLWindow>
```
Then in your c# code:
```c#
MGWindow Window1 = XAMLParser.LoadRootWindow(Desktop, XAMLString, false);

//  Get the ListView
MGListView<Person> ListView_Sample1 = Window1.GetElementByName<MGListView<Person>>("ListView_Sample1");

//  Set the ItemTemplate of each column
ListView_Sample1.Columns[0].ItemTemplate = (person) => new MGTextBlock(Window1, person.Id.ToString()) { HorizontalAlignment = HorizontalAlignment.Center };
ListView_Sample1.Columns[1].ItemTemplate = (person) => new MGTextBlock(Window1, person.FirstName, person.IsMale ? Color.Blue : Color.Pink);
ListView_Sample1.Columns[2].ItemTemplate = (person) => new MGTextBlock(Window1, person.LastName, person.IsMale ? Color.Blue : Color.Pink);

//  Set the row data
List<Person> People = new()
{
    new(1, "John", "Smith", true),
    new(2, "James", "Johnson", true),
    new(3, "Emily", "Doe", false),
    new(4, "Chris", "Brown", true),
    new(5, "Melissa", "Wilson", false),
    new(6, "Richard", "Anderson", true),
    new(7, "Taylor", "Moore", false),
    new(8, "Tom", "Lee", true),
    new(9, "Joe", "White", true),
    new(10, "Alice", "Wright", false)
};
ListView_Sample1.SetItemsSource(People);
```

Result:

![MGUI_XAML_ListView1](https://user-images.githubusercontent.com/9426230/202824143-51c975f6-53ea-4f8e-9090-a870cce9f93c.png)

### Styles

Styles allow you to conveniently set properties of all child elements to a particular value.
```xaml
<XAMLWindow xmlns="clr-namespace:MGUI.Core.UI.XAML;assembly=MGUI.Core"
            Left="50" Top="50" Width="200" Height="200" IsUserResizable="False" TitleText="Styles Sample">
    <XAMLStackPanel Orientation="Vertical">
        <XAMLStackPanel.Styles>
            <XAMLStyle TargetType="TextBlock">
                <XAMLStyleSetter Property="HorizontalAlignment" Value="Right" />
            </XAMLStyle>
        </XAMLStackPanel.Styles>

        <XAMLTextBlock Text="One" IsStyleable="False" />
        <XAMLTextBlock Text="Two" />
        <XAMLStackPanel Orientation="Vertical">
            <XAMLStackPanel.Styles>
                <XAMLStyle TargetType="TextBlock" Name="Test1">
                    <XAMLStyleSetter Property="HorizontalAlignment" Value="Center" />
                    <XAMLStyleSetter Property="Foreground" Value="Red" />
                </XAMLStyle>
            </XAMLStackPanel.Styles>
            <XAMLTextBlock Text="Three" StyleNames="Test1" />
            <XAMLTextBlock Text="Four" StyleNames="Test1" Foreground="Orange" />
            <XAMLTextBlock Text="Five" Foreground="Blue" />
        </XAMLStackPanel>
        <XAMLTextBlock Text="Six" />
        <XAMLTextBlock Text="Seven" />
    </XAMLStackPanel>
</XAMLWindow>
```
Result:

![MGUI_XAML_Styles1](https://user-images.githubusercontent.com/9426230/202824832-cecc8617-befe-4f23-9d7f-016f392e424c.png)

- The 1st `XAMLStackPanel` defines a style that sets `HorizontalAlignment=Right` on all `XAMLTextBlock` children. This style is **implicit** because it doesn't have a name. **Implicit** styles are applied to all children of the given `TargetType`.
- The 2nd `XAMLStackPanel` defines a style that sets `HorizontalAlignment=Center` and `Foreground=Red` on all `XAMLTextBlock` children. This style is **explicit** because its been given the name `Test1`. **Explicit** styles are only applied to children of the given `TargetType` that include that style name in their `StyleNames` property.

- The 1st `MGTextBlock` ignores its parent's style because `IsStyleable=false`
- The 2nd `MGTextBlock` inherits `HorizontalAlignment=Right` from the 1st style
- The 3rd `MGTextBlock` inherits `HorizontalAlignment=Right` from the 1st style, but also `HorizontalAlignment=Center` from the 2nd style. `HorizontalAlignment=Center` takes precedence because it's defined closer to the hierarchical level of the textblock. It also inherits `Foreground=Red` from 2nd style.
- The 4th `MGTextBlock` inherits the same property values as the 3rd, but explicitly overwrites the styled Foreground value with its own value.
- The 5th `MGTextBlock` only inherits `HorizontalAlignment=Right` from the 1st `XAMLStyle`. It does not inherit anything from the 2nd style because the 2nd style is explicitly named "Test1", and this element does not contain `StyleNames="Test1"`

The `StyleNames` property can contain several explicit styles, by separating multiple names with a comma.

### Type Converters

TODO: Finish documentation, XAMLColor/XAMLThickness/XAMLRectangle/XAMLFillBrush/XAMLBorderBrush