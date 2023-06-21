# MessageBoxX 消息框X
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.12`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`MessageBoxX`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.WPF.UI/Helpers/MessageBoxX.cs_  
静态类  
  
提供一系列属性和方法, 用于显示消息框。  
_MessageBoxX_ 不依赖任何 `Panuon.WPF.UI` 中的资源字典，即使不引用 `Control.xaml` ，也可使用 _MessageBoxX 消息框X_ 或自定义它的样式。

[滚动至示例](#示例)
  
***
  
## 备注

### 自定义样式提示
如果消息框打开时闪烁过于明显，请考虑参考示例中的方法将 _`SizeToContent`_ 属性设置为False，并手动指定窗体大小。

### 注意
和原生的 _MessageBox_ 不同， _MessageBoxX_ 是基于 _WindowX 窗体X_  重新制作的。这意味着 _MessageBoxX_ 不支持服务级别的消息弹框，一些表现行为也可能与 _MessageBox_ 不一致。  
请注意，_Panuon.WPF.UI.Configurations.MessageBoxXSetting_ 和  
 _Panuon.WPF.UI.MessageBoxXSettings_ 是两个完全不同的类型（后者带`s`）。  
要统一修改所有 _MessageBoxX 消息框X_ 的样式，你可以在 `cs代码` 中直接修改 _`MessageBoxXSettings.Setting`_ 属性中的内容，或者也可以选择像[示例3](#示例3) 中那样，将属性定义放置在 App.xaml 中。在使用后一种方案时，你仍然可以在 `cs代码` 中使用前一种方案来覆盖属性的值。  
如果要单独为某个 _MessageBoxX 消息框X_ 指定样式，请使用带有 `setting` 参数的 _`Show`_ 重载方法，并在 `cs代码` 中创建 _MessageBoxSetting_ 对象（或资源字典中创建，并使用 `Application.Current.FindResource()` 等类似的方法找到对象并传入（见[示例2](#示例2)））。
  
***
  
## 方法

### _Show_
该方法带有多个重载，请根据实际需要，选择合适的重载方法。  
全部参数:&nbsp;&nbsp;&nbsp;&nbsp;_`Window owner, string message, string caption, MessageBoxButton button, MessageBoxIcon icon, DefaultButton defaultButton, MessageBoxXSetting setting, int? countdown`_  
显示一个消息框。  
`owner`: 指定消息框的 _`Owner`_ 窗体。如果此参数为空，消息框会显示在屏幕的中央。当此参数不为空时，消息框会显示在该参数窗体的中央。如果该参数窗体是 [_WindowX 窗体X_](WindowX-zh-cn) 类型，消息框在打开和关闭时会自动控制该窗体的遮罩层。  
`message`: 要显示的消息主体。  
`caption`: 要显示的标题。  
`button`: 要显示的按钮。`[OK]` 表示显示“确定”按钮。`OKCancel` 表示显示“确定”和“取消”按钮。`YesNoCancel` 表示显示“是”、“否”和“取消”按钮。`YesNo` 表示显示“是”和“否”按钮。  
`icon`: 要显示在消息主体左侧的图标。`[None]` 表示不显示图标。`Info` 表示显示消息图标。`Warning` 表示显示警告图标。`Error` 表示显示错误图标。`Success` 表示显示成功图标。`Question` 表示显示询问图标。  
`defaultButton`: 按下Enter键时默认触发的按钮。`[Unset]`表示不指定默认按钮。`YesOK`表示优先将“是”按钮设置为默认，否则再考虑“确定”按钮。`NoCancel`表示优先将“否”按钮设置为默认，否则再考虑“取消”按钮。`CancelNo`表示优先将“取消”按钮设置为默认，否则再考虑“否”按钮。  
`setting`: 消息框的属性设定。如果此参数不为空，将不再使用 _`MessageBoxXSettings.Setting`_ 属性中的值。  
`countdown`: 指定窗体倒计时（单位为秒）。倒计时结束时，会触发 `defaultButton` 参数中指定的默认按钮（如果使用了该参数且 `defaultButton` 参数的值为 `Unset`， 将引发异常。）。  
  
***
  
## MessageBoxXSetting 中的属性

### _InverseButtonsSequence_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否反转按钮组的排列顺序。  
  

### _ButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[ButtonStyle](#ButtonStyle)]`  
获取或设置 _Button 按钮_ 控件的样式。  
  

### _WindowXStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[WindowXStyle](#WindowXStyle)]`  
获取或设置 _WindowX 窗体X_ 控件的样式。  
  

### _ContentTemplate_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.DataTemplate`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[ContentTemplate](#ContentTemplate)]`  
获取或设置消息框的内容模板。  
  

### _OKButtonContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`OK`]&nbsp;/&nbsp;`确 定(zh-CN)`&nbsp;/&nbsp;`確 認(jp-JP)`  
获取或设置“确定”按钮的内容。  
  

### _CancelButtonContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Cancel`]&nbsp;/&nbsp;`取 消(zh-CN)`&nbsp;/&nbsp;`キャンセル(jp-JP)`  
获取或设置“取消”按钮的内容。  
  
  
### _OKButtonContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Yes`]&nbsp;/&nbsp;`是(zh-CN)`&nbsp;/&nbsp;`はい(jp-JP)`  
获取或设置“是”按钮的内容。  
  
  
### _OKButtonContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`No`]&nbsp;/&nbsp;`否(zh-CN)`&nbsp;/&nbsp;`いいえ(jp-JP)`  
获取或设置“否”按钮的内容。  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### _ButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;`{ComponentResourceKey ResourceId=ButtonStyle, TypeInTargetAssembly={x:Type pu:MessageBoxX}}`  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;`{pu:MessageBoxX.ButtonStyle}`  

消息框按钮的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=ButtonStyleKey, TypeInTargetAssembly={x:Type pu:MessageBoxX}}"
       TargetType="Button"
       BasedOn="{StaticResource {x:Static pu:StyleKeys.ButtonStyleKey}}">
    <Setter Property="Height"
            Value="30" />
    <Setter Property="Padding"
            Value="15,0" />
    <Setter Property="Margin"
            Value="0,0,5,0" />
    <Style.Triggers>
        <Trigger Property="IsDefault"
                 Value="True">
            <Setter Property="Background"
                    Value="#D1D1D1" />
        </Trigger>
    </Style.Triggers>
</Style>
```

### _ContentTemplate_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;`{ComponentResourceKey ResourceId=ContentTemplateKey, TypeInTargetAssembly={x:Type pu:MessageBoxX}}`  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;`{x:Static pu:MessageBoxX.ContentTemplateKey}`  

消息框的内容模板。  

```
<DataTemplate x:Key="{ComponentResourceKey ResourceId=ContentTemplateKey, TypeInTargetAssembly={x:Type pu:MessageBoxX}}">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <pu:StateControl CurrentState="{Binding MessageBoxIcon}"
                         VerticalAlignment="Center"
                         Margin="10,0,20,0"
                         FontSize="40"
                         FontFamily="/Panuon.WPF.UI;component/Resources/Fonts/#PanuonIcon">
            <pu:StateItem State="Info">
                <TextBlock Foreground="#80BEE8"
                           Text="&#xe92f;" />
            </pu:StateItem>
            <pu:StateItem State="Question">
                <TextBlock Foreground="#80BEE8"
                           Text="&#xe937;" />
            </pu:StateItem>
            <pu:StateItem State="Warning">
                <TextBlock Foreground="#F9D01A"
                           Text="&#xe931;" />
            </pu:StateItem>
            <pu:StateItem State="Error">
                <TextBlock Foreground="#FF5656"
                           Text="&#xe933;" />
            </pu:StateItem>
            <pu:StateItem State="Success">
                <TextBlock Foreground="#75CD43"
                           Text="&#xe935;" />
            </pu:StateItem>
        </pu:StateControl>
        <TextBox Grid.Column="1"
                 Text="{Binding Message}"
                 Foreground="{Binding Foreground, RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}"
                 TextWrapping="Wrap"
                 BorderThickness="0"
                 VerticalContentAlignment="Center" />
    </Grid>
</DataTemplate>
```

### _WindowXStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;`{ComponentResourceKey ResourceId=WindowXStyleKey, TypeInTargetAssembly={x:Type pu:MessageBoxX}}`  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;`{x:Static pu:MessageBoxX.WindowXStyleKey}`  

消息框窗体的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=WindowXStyleKey, TypeInTargetAssembly={x:Type pu:MessageBoxX}}"
       TargetType="pu:WindowX"
       BasedOn="{StaticResource {x:Static irs:StyleKeys.WindowXStyleKey}}">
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
  
***
  
## 示例

### 示例1
<img height="150" src="https://user-images.githubusercontent.com/23360265/177315655-9183bf1f-c618-4402-873d-f901a880ebde.png"></img>

```
using Panuon.WPF.UI;
···

MessageBoxX.Show(this, "你有一条新消息。", "提示", MessageBoxButton.OK, MessageBoxIcon.Info, DefaultButton.YesOK, 5);
```
  
### 示例2
<img height="150" src="https://user-images.githubusercontent.com/23360265/177323914-a8aad1b9-8292-43df-b965-dc26d1e9af70.png"></img>

将以下定义放置在 `App.xaml` 中的 `ResourceDictionary` 中（或其他资源字典文件中，但要确保在 `App.xaml` 中引用，或通过 `cs代码` 装填到 `Application.Current.Resources.MergedDictionaries` 中）。如果不清楚如何放置，请下载源代码并查看 `Samples` 项目。  

```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
xmlns:puconfig="clr-namespace:Panuon.WPF.UI.Configurations;assembly=Panuon.WPF.UI"
···

<puconfig:MessageBoxXSetting x:Key="CustomSetting"
                             OKButtonContent="OK"
                             YesButtonContent="YES"
                             NoButtonContent="NO"
                             CancelButtonContent="CANCEL" />
```

```
using Panuon.WPF.UI;
using Panuon.WPF.UI.Configurations;
···

var setting = Application.Current.FindResource("CustomSetting") as MessageBoxXSetting;
MessageBoxX.Show(this, "你有一条新消息。", "提示", MessageBoxButton.OK, MessageBoxIcon.Info, DefaultButton.YesOK, setting, 5);
```

### 示例3
<img height="150" src="https://user-images.githubusercontent.com/23360265/177316099-138ffde7-e4ea-4a71-8d74-861c0cac8a2b.png"></img>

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
            <pu:MessageBoxXSettings x:Key="messageSetting">
                <pu:MessageBoxXSettings.WindowXStyle>
                    <Style TargetType="pu:WindowX" BasedOn="{StaticResource {x:Static pu:MessageBoxX.WindowXStyleKey}}">
                        <Setter Property="SizeToContent"
                                Value="Manual" />
                        <Setter Property="Width"
                                Value="400" />
                        <Setter Property="Height"
                                Value="200" />
                    </Style>
                </pu:MessageBoxXSettings.WindowXStyle>
                <pu:MessageBoxXSettings.ButtonStyle>
                    <Style TargetType="Button" BasedOn="{StaticResource {x:Static pu:MessageBoxX.ButtonStyleKey}}">
                        <Setter Property="pu:ButtonHelper.CornerRadius"
                                Value="4" />
                        <Style.Triggers>
                            <Trigger Property="IsDefault"
                                     Value="True">
                                <Setter Property="Foreground"
                                        Value="#FFFFFF" />
                                <Setter Property="Background"
                                        Value="#80BEE8" />
                            </Trigger>
                        </Style.Triggers>
                    </Style>
                </pu:MessageBoxXSettings.ButtonStyle>
            </pu:MessageBoxXSettings>
        </ResourceDictionary>
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```

### 示例4
<img height="150" src="https://user-images.githubusercontent.com/23360265/177324618-16657b74-12be-4a8e-a48d-3c680a61139a.png"></img>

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
            <pu:MessageBoxXSettings x:Key="messageSetting" OKButtonContent="OK" YesButtonContent="YES" NoButtonContent="NO" CancelButtonContent="CANCEL">
                <pu:MessageBoxXSettings.WindowXStyle>
                    <Style TargetType="pu:WindowX" BasedOn="{StaticResource {x:Static pu:MessageBoxX.WindowXStyleKey}}">
                        <Setter Property="SizeToContent" Value="Manual" />
                        <Setter Property="Width" Value="400" />
                        <Setter Property="Height" Value="250" />
                        <Setter Property="Background" Value="#1E1E1E" />
                        <Setter Property="Foreground" Value="#FFFFFF" />
                        <Setter Property="pu:WindowXModalDialog.ButtonPanelHorizontalAlignment" Value="Center" />
                    </Style>
                </pu:MessageBoxXSettings.WindowXStyle>
                <pu:MessageBoxXSettings.ButtonStyle>
                    <Style TargetType="Button" BasedOn="{StaticResource {x:Static pu:MessageBoxX.ButtonStyleKey}}">
                        <Setter Property="pu:ButtonHelper.CornerRadius" Value="4" />
                        <Style.Triggers>
                            <Trigger Property="IsDefault" Value="True">
                                <Setter Property="Foreground" Value="#FFFFFF" />
                                <Setter Property="Background" Value="#80BEE8" />
                            </Trigger>
                        </Style.Triggers>
                    </Style>
                </pu:MessageBoxXSettings.ButtonStyle>
                <pu:MessageBoxXSettings.ContentTemplate>
                    <DataTemplate>
                        <Grid>
                            <Grid.RowDefinitions>
                                <RowDefinition Height="Auto" />
                                <RowDefinition />
                            </Grid.RowDefinitions>
                            <pu:StateControl CurrentState="{Binding MessageBoxIcon}" HorizontalAlignment="Center" Margin="0,10,0,10" FontSize="80"
                                             FontFamily="/Panuon.WPF.UI;component/Resources/Fonts/#PanuonIcon">
                                <pu:StateItem State="Info">
                                    <TextBlock Foreground="#80BEE8" Text="&#xe92f;" />
                                </pu:StateItem>
                                <pu:StateItem State="Question">
                                    <TextBlock Foreground="#80BEE8" Text="&#xe937;" />
                                </pu:StateItem>
                                <pu:StateItem State="Warning">
                                    <TextBlock Foreground="#F9D01A" Text="&#xe931;" />
                                </pu:StateItem>
                                <pu:StateItem State="Error">
                                    <TextBlock Foreground="#FF5656" Text="&#xe933;" />
                                </pu:StateItem>
                                <pu:StateItem State="Success">
                                    <TextBlock Foreground="#75CD43" Text="&#xe935;" />
                                </pu:StateItem>
                            </pu:StateControl>
                            <TextBox Grid.Row="1" Text="{Binding Message}" Foreground="{Binding Foreground, RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}"
                                     TextWrapping="Wrap" Background="Transparent" BorderThickness="0" HorizontalContentAlignment="Center" />
                        </Grid>
                    </DataTemplate>
                </pu:MessageBoxXSettings.ContentTemplate>
            </pu:MessageBoxXSettings>
        </ResourceDictionary>
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```
  
```
using Panuon.WPF.UI;
···

MessageBoxX.Show(this, "你有一条新消息。", "提示", MessageBoxButton.OK, MessageBoxIcon.Info, DefaultButton.YesOK, 5);
```
  
***