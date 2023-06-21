# PendingBox 等待框
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.12`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`PendingBox`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.WPF.UI/Helpers/PendingBox.cs_  
静态类  
  
提供一系列属性和方法, 用于显示等待框。  
_PendingBox 等待框_ 不依赖任何 `Panuon.WPF.UI` 中的资源字典，即使不引用 `Control.xaml` ，也可使用 _PendingBox 等待框_ 或自定义它的样式。  

[滚动至示例](#示例)
  
***
  
## 备注

### 自定义样式提示
当 `CreateOnNewThread` 属性为 `True` 时（它的默认值为 `True`）， 你无法在等待框的内部样式中使用 `Panuon.WPF.UI` 中提供的任何资源（例如 `Style`），因为它们无法跨越线程。因此，_`PendingBox 等待框`_ 是基于自定义或原生控件样式制作的。   
除非将 `CreateOnNewThread` 属性显式设置为 `False` ，否则你也应当使用原生控件来完成样式设计。  

### 注意
_`PendingBox 等待框`_ 不会阻塞当前的进程。  
默认情况下，等待框会在一个新的线程上启动。这意味着，即使你在打开等待框后执行一个UI线程上的耗时操作，等待框的UI线程也不会被干扰（即不会出现假死状态）。但如果你在调用 _`Show`_ 方法后立即执行UI线程耗时操作，则可能会出现 `owner` 窗体遮罩层无法打开的情况（如果 `owner` 参数为 _`Panuon.WPF.UI.WindowX`_ 类型），如果遇到这种情况，可以尝试在执行代码前，调用 `await Task.Delay(300);`。  

请注意，_Panuon.WPF.UI.Configurations.PendingBoxSetting_ 和  
 _Panuon.WPF.UI.PendingBoxSettings_ 是两个完全不同的类型（后者带`s`）。  
要统一修改所有 _PendingBox 等待框_ 的样式，你可以在 `cs代码` 中直接修改 _`PendingBoxSettings.Setting`_ 属性中的内容，或者也可以选择像[示例3](#示例3) 中那样，将属性定义放置在 App.xaml 中。在使用后一种方案时，你仍然可以在 `cs代码` 中使用前一种方案来覆盖属性的值。  
如果要单独为某个 _PendingBox 等待框_ 指定样式，请使用带有 _`setting`_ 参数的 _`Show`_ 重载方法，并在 `cs代码` 中创建 _MessageBoxSetting_ 对象（或资源字典中创建，并使用 `Application.Current.FindResource()` 等类似的方法找到对象并传入（见[示例2](#示例2)））。
  
***
  
## 方法

### _Show_
该方法带有多个重载，请根据实际需要，选择合适的重载方法。  
全部参数:&nbsp;&nbsp;&nbsp;&nbsp;_`Window owner, string message, string caption, bool canCancel, MessageBoxXSetting setting`_  
返回值:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.IPendingHandler`_
显示一个等待框。  
`owner`: 指定等待框的 _`Owner`_ 窗体。如果此参数为空，等待框会显示在屏幕的中央。当此参数不为空时，等待框会显示在该参数窗体的中央。如果该参数窗体是 [_WindowX 窗体X_](WindowX-zh-cn) 类型，等待框在打开和关闭时会自动控制该窗体的遮罩层。  
`message`: 要显示的消息主体。  
`caption`: 要显示的标题。  
`canCancel`: 是否显示取消按钮并允许用户取消等待。  
`setting`: 等待框的属性设定。如果此参数不为空，将不再使用 _`PendingBoxSettings.Setting`_ 属性中的值。  
`返回值`: 通过此手柄来控制等待框的文本内容、处理取消和关闭事件，或关闭等待框。
  
***
  
## PendingBoxSetting 中的属性

### _InteropOwnersMask_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`True`  
获取或设置是否控制 `owner` 方法参数窗体的遮罩层（当 `owner` 是 _WindowX 窗体X_ 类型时）。  
  

### _CreateOnNewThread_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`True`  
获取或设置是否在新线程上打开等待框。当此属性值为 `True` 时，`Panuon.WPF.UI`会创建一个新的线程来承载等待框。这在执行UI线程长时操作时非常有用。  
如果 `owner` 窗体的遮罩层无法及时打开，请尝试在执行代码前调用 `await Task.Delay(300);`。  
  
  
### _CancelButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[CancelButtonStyle](#CancelButtonStyle)]`  
获取或设置取消 _Button 按钮_ 控件的样式。  
  

### _WindowStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[WindowStyle](#WindowStyle)]`  
获取或设置 _Window 窗体_ 控件的样式。  
  
 
### _SpinStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[SpinStyle](#SpinStyle)]`  
获取或设置等待 _Spin 等待中_ 控件的样式。  
  
  
### _ContentTemplate_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.DataTemplate`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[ContentTemplate](#ContentTemplate)]`  
获取或设置等待框的内容模板。  
  
  
### _CancelButtonContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Cancel`]&nbsp;/&nbsp;`取 消(zh-CN)`&nbsp;/&nbsp;`キャンセル(jp-JP)`  
获取或设置“取消”按钮的内容。  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  
  
### _CancelButtonStyleKey_

资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=CancelButtonStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:PendingBox.CancelButtonStyleKey}_  

等待框取消按钮的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=CancelButtonStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}"
       TargetType="Button">
    <Setter Property="BorderThickness"
            Value="0" />
    <Setter Property="Background"
            Value="#F1F1F1" />
    <!--如果你将PendingBox.Settings.CreateOnNewThread属性设置为False，则可以使用Panuon.WPF.UI中提供的按钮样式来代替自定义按钮样式。-->
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="Button">
                <Border Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="{TemplateBinding BorderThickness}">
                    <ContentPresenter Margin="20,7"
                                      VerticalAlignment="Center"
                                      HorizontalAlignment="Center" />
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
    <Style.Triggers>
        <Trigger Property="IsPressed"
                 Value="True">
            <Setter Property="Background"
                    Value="#FAFAFA" />
        </Trigger>
    </Style.Triggers>
</Style>
```

### _ContentTemplate_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=ContentTemplateKey, TypeInTargetAssembly={x:Type pu:PendingBox}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:PendingBox.ContentTemplateKey}_  

等待框的内容模板。  

```
<DataTemplate x:Key="{ComponentResourceKey ResourceId=ContentTemplateKey, TypeInTargetAssembly={x:Type pu:PendingBox}}">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>
        <TextBlock x:Name="PART_CaptionTextBlock"
                   Margin="5,5,0,0" />
        <Grid Grid.Row="1"
              Margin="40,20">
            <Grid.RowDefinitions>
                <RowDefinition />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto" />
                    <ColumnDefinition />
                </Grid.ColumnDefinitions>
                <local:Spin x:Name="PART_Spin" />
                <TextBlock x:Name="PART_MessageTextBlock"
                           Grid.Column="1"
                           Margin="20,0,0,0"
                           TextWrapping="Wrap"
                           HorizontalAlignment="Center"
                           VerticalAlignment="Center" />
            </Grid>
            <Button x:Name="PART_CancelButton"
                    Grid.Row="1"
                    Visibility="Collapsed"
                    HorizontalAlignment="Center"
                    Style="{x:Null}" />
        </Grid>
    </Grid>
</DataTemplate>
```

### _WindowStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;`{ComponentResourceKey ResourceId=WindowStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}`  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;`{x:Static pu:PendingBox.WindowStyleKey}`  

等待框窗体的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=WindowXStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}"
       TargetType="pu:WindowX"
       BasedOn="{StaticResource {x:Static irs:StyleKeys.WindowXStyle}}">
    <Setter Property="pu:WindowXCaption.Buttons"
            Value="Close" />
    <Setter Property="MinWidth"
            Value="350" />
    <Setter Property="MaxWidth"
            Value="500" />
    <Setter Property="MaxHeight"
            Value="350" />
    <Setter Property="MinHeight"
            Value="200" />
    <Setter Property="SizeToContent"
            Value="WidthAndHeight" />
    <Setter Property="Padding"
            Value="15,0,15,15" />
    <Setter Property="ShowInTaskbar"
            Value="False" />
    <Setter Property="InteropOwnersMask"
            Value="True" />
    <Setter Property="ResizeMode"
            Value="NoResize" />
</Style>
```
  
### _SpinStyleKey_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;`{ComponentResourceKey ResourceId=SpinStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}`  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;`{pu:PendingBox.SpinStyleKey}`  

等待框 _Spin 控件_ 的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=SpinStyleKey, TypeInTargetAssembly={x:Type pu:PendingBox}}"
       TargetType="pu:Spin">
    <Setter Property="Width" Value="50" />
    <Setter Property="Height" Value="50" />
</Style>
```
  
***
  
## 示例

### 示例1
<img height="150" src="https://user-images.githubusercontent.com/23360265/177522176-502c6ac2-6043-41cf-b5ca-3370c34286b1.png"></img>

```
using Panuon.WPF.UI;
···

var handler = PendingBox.Show(this, "正在执行...", "提示");
```

### 示例2
<img height="150" src="https://user-images.githubusercontent.com/23360265/177522605-93ec0902-6c87-4574-a989-04a934fdaf7e.png"></img>

将以下定义放置在 `App.xaml` 中的 `ResourceDictionary` 中（或其他资源字典文件中，但要确保在 `App.xaml` 中引用，或通过 `cs代码` 装填到 `Application.Current.Resources.MergedDictionaries` 中）。如果不清楚如何放置，请下载源代码并查看 `Samples` 项目。  

```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
xmlns:puconfig="clr-namespace:Panuon.WPF.UI.Configurations;assembly=Panuon.WPF.UI"
···

<puconfig:PendingBoxSetting x:Key="CustomPendingSetting"
                             CancelButtonContent="CANCEL" />
```

```
using Panuon.WPF.UI;
using Panuon.WPF.UI.Configurations;
···

var setting = Application.Current.FindResource("CustomPendingSetting") as PendingBoxSetting;
var handler = PendingBox.Show(this, "正在执行...", "提示", true, setting);
```

### 示例3
<img height="150" src="https://user-images.githubusercontent.com/23360265/177523202-3256f6bb-623d-4757-b5db-97f3084cc230.png"></img>

将以下定义放置在 `App.xaml` 中的 `ResourceDictionary` 中（或其他资源字典文件中，但要确保在 `App.xaml` 中引用，或通过 `cs代码` 装填到 `Application.Current.Resources.MergedDictionaries` 中）。如果不清楚如何放置，请下载源代码并查看 `Samples` 项目。  

```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:pu="https://opensource.panuon.com/wpf-ui">
    <!--注意，出于某种未知的原因，无论是否在App.xaml中直接定义，都需要在根资源字典中再嵌套一层资源字典。-->
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary>
            <!--x:Key的值是任意的，没有特殊要求-->
            <pu:PendingBoxSettings x:Key="pendingSetting">
                <pu:PendingBoxSettings.SpinStyle>
                    <Style BasedOn="{StaticResource {x:Static pu:PendingBox.SpinStyleKey}}" TargetType="pu:Spin">
                        <Setter Property="SpinStyle" Value="Ring2" />
                        <Setter Property="GlyphBrush" Value="#6CBCEA" />
                    </Style>
                </pu:PendingBoxSettings.SpinStyle>
                <pu:PendingBoxSettings.CancelButtonStyle>
                    <!--注意：PendingBox.Settings.CreateOnNewThread为True时，不能使用Panuon.WPF.UI中提供的按钮样式-->
                    <Style BasedOn="{StaticResource {x:Static pu:PendingBox.CancelButtonStyleKey}}"
                           TargetType="Button">
                        <Setter Property="Background" Value="#6CBCEA" />
                        <Setter Property="Foreground" Value="White" />
                        <Style.Triggers>
                            <Trigger Property="IsPressed" Value="True">
                                <Setter Property="Background" Value="#6CABEA" />
                            </Trigger>
                        </Style.Triggers>
                    </Style>
                </pu:PendingBoxSettings.CancelButtonStyle>
            </pu:PendingBoxSettings>
        </ResourceDictionary>
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```

### 示例4
<img height="150" src="https://user-images.githubusercontent.com/23360265/177525546-9632b248-a902-4b5c-8c7e-0dad1abc82d2.png"></img>

将以下定义放置在 `App.xaml` 中的 `ResourceDictionary` 中（或其他资源字典文件中，但要确保在 `App.xaml` 中引用，或通过 `cs代码` 装填到 `Application.Current.Resources.MergedDictionaries` 中）。如果不清楚如何放置，请下载源代码并查看 `Samples` 项目。  

```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:pu="https://opensource.panuon.com/wpf-ui">
    <!--注意，出于某种未知的原因，无论是否在App.xaml中直接定义，都需要在根资源字典中再嵌套一层资源字典。-->
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary>
            <!--x:Key的值是任意的，没有特殊要求-->
            <pu:PendingBoxSettings x:Key="pendingSettings">
                <pu:PendingBoxSettings.WindowStyle>
                    <Style TargetType="Window" BasedOn="{StaticResource {x:Static pu:PendingBox.WindowStyleKey}}">
                        <Setter Property="Padding" Value="20,0,20,20" />
                        <Setter Property="MinWidth" Value="300" />
                        <Setter Property="MinHeight" Value="180" />
                        <Setter Property="MaxWidth" Value="300" />
                        <Setter Property="MaxHeight" Value="180" />
                        <Setter Property="SizeToContent" Value="Manual" />
                        <Setter Property="Foreground" Value="White" />
                        <Setter Property="pu:WindowXCaption.Background" Value="Transparent" />
                        <Setter Property="BorderBrush" Value="Gray" />
                        <Setter Property="BorderThickness" Value="1" />
                        <Setter Property="Background" Value="#1E1E1E" />
                    </Style>
                </pu:PendingBoxSettings.WindowStyle>
                <pu:PendingBoxSettings.SpinStyle>
                    <Style TargetType="pu:Spin" BasedOn="{StaticResource {x:Static pu:PendingBox.SpinStyleKey}}">
                        <Setter Property="SpinStyle" Value="Ring2" />
                        <Setter Property="Width" Value="50" />
                        <Setter Property="Height" Value="50" />
                        <Setter Property="Margin" Value="0,0,0,20" />
                        <Setter Property="GlyphSize" Value="2" />
                        <Setter Property="GlyphBrush" Value="#1ABBEA" />
                    </Style>
                </pu:PendingBoxSettings.SpinStyle>
                <pu:PendingBoxSettings.ContentTemplate>
                    <DataTemplate>
                        <Grid VerticalAlignment="Center">
                            <Grid.RowDefinitions>
                                <RowDefinition Height="Auto" />
                                <RowDefinition Height="Auto" />
                                <RowDefinition />
                                <RowDefinition Height="Auto" />
                            </Grid.RowDefinitions>
                            <pu:Spin x:Name="PART_Spin" />
                            <TextBlock x:Name="PART_CaptionTextBlock" Grid.Row="1" Margin="5,5,0,0" extAlignment="Center" />
                            <TextBlock x:Name="PART_MessageTextBlock" Grid.Row="2" TextWrapping="Wrap" TextAlignment="Center" />
                            <Button x:Name="PART_CancelButton" Grid.Row="3" Visibility="Collapsed" HorizontalAlignment="Center" Style="{x:Null}" />
                        </Grid>
                    </DataTemplate>
                </pu:PendingBoxSettings.ContentTemplate>
            </pu:PendingBoxSettings>
        </ResourceDictionary>
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```
  
```
using Panuon.WPF.UI;
···

var handler = PendingBox.Show(this, "正在执行...", "提示");
```

***