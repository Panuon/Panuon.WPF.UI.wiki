# Toast 弹出消息
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.12`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`Toast`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.WPF.UI/Helpers/Toast.cs_  
静态类  
  
提供一系列属性和方法, 用于在 _WindowX 窗体X_ 上显示弹出消息。  
_Toast 弹出消息_ 不依赖任何 `Panuon.WPF.UI` 中的资源字典，即使不引用 `Control.xaml` ，也可使用 _Toast 弹出消息_ 或自定义它的样式。  


[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
该类型没有此内容。  
  
### 自定义样式提示
该类型没有此内容。  
  
***
  
## 方法

### _Show_
该方法带有多个重载，请根据实际需要，选择合适的重载方法。  
全部参数:&nbsp;&nbsp;&nbsp;&nbsp;_`WindowX window, string message, ToastPosition position, double offset, int durationMs, ToastSetting setting, ToastWindow targetWindow`_  
返回值:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.IPendingHandler`_
显示一个弹出消息。  
`window`: 指定要弹出消息的 _WindowX 窗体X_ 。如果此参数为空，弹出消息会使用 `targetWindow` 参数的值来寻找承载消息的窗体容器。但是，如果没有通过 `targetWindow` 参数找到对应的窗体，或目标窗体不是 _WindowX 窗体X_ 类型，将会引发异常。  
`message`: 要显示的消息。  
`position`: 要显示的消息位置，相对于窗体。  
`offset`: 消息的坐标位置偏移量，相对于窗体边缘。  
`durationMs`: 消息的持续时间，单位为毫秒。  
`setting`: 弹出消息的属性设定。如果此参数不为空，将不再使用 _`ToastSettings.Setting`_ 属性中的值。  
`targetWindow`: 弹出消息自适应寻找窗体的逻辑。`MainWindow` 表示将在当前 `Application.Current.MainWindow` 窗体上弹出消息。`ActiveWindow` 表示将在当前 `Application.Current.Windows` 中寻找 `IsActive=True` 的窗体。注意，如果没有找到对应的窗体，或目标窗体不是 _WindowX 窗体X_ 类型，将会引发异常。  
  
***
  
## ToastSetting 中的属性

### _LabelStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[LabelStyle](#LabelStyle)]`  
获取或设置取消 _Button 按钮_ 控件的样式。  
  
### _DefaultPosition_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.ToastPosition`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Bottom`]&nbsp;/&nbsp;`Left`&nbsp;/&nbsp;`Top`&nbsp;/&nbsp;`Right`&nbsp;/&nbsp;`Center`  
获取或设置默认弹出消息的位置。  
  
### _Spacing_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Double`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`20`  
获取或设置距离窗体边缘的默认间距。  
  
### _AnimationEase_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.AnimationEase`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`None`]&nbsp;/&nbsp;`BackIn`&nbsp;/&nbsp;`BackOut`&nbsp;/&nbsp;`BackInOut`_ ...  
获取或设置消息弹出动画使用的缓动函数。有关WPF缓动函数的更多信息，请查阅 `EasingFunction` 相关的文档。  
  
### _AnimationDuration_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Duration`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0:0:0.5` ...  
获取或设置消息弹出动画的持续时间。  

***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  
  
### _LabelStyleKey_

资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=LabelStyleKey, TypeInTargetAssembly={x:Type pu:Toast}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:Toast.LabelStyleKey}_  

弹出消息标签的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=LabelStyleKey, TypeInTargetAssembly={x:Type local:Toast}}"
       TargetType="Label"
       BasedOn="{StaticResource {x:Static rs:StyleKeys.LabelStyle}}">
    <Setter Property="local:IconHelper.FontFamily" Value="{Binding IconFontFamily, Source={x:Static local:GlobalSettings.Setting}}" />
    <Setter Property="local:IconHelper.FontSize" Value="{Binding IconFontSize, Source={x:Static local:GlobalSettings.Setting}}" />
    <Setter Property="local:ShadowHelper.BlurRadius" Value="25" />
    <Setter Property="FontFamily" Value="{Binding FontFamily, Source={x:Static local:GlobalSettings.Setting}}" />
    <Setter Property="FontSize" Value="{Binding FontSize, Source={x:Static local:GlobalSettings.Setting}}" />
    <Setter Property="MaxWidth" Value="350" />
    <Setter Property="VerticalContentAlignment" Value="Stretch" />
    <Setter Property="HorizontalContentAlignment" Value="Stretch" />
    <Setter Property="Padding" Value="15,7" />
    <Setter Property="Background" Value="Black" />
    <Setter Property="Foreground" Value="White" />
    <Setter Property="local:LabelHelper.CornerRadius" Value="2" />
    <Setter Property="local:LabelHelper.ShadowColor" Value="Gray" />
</Style>
```

***
  
## 示例

### 示例1
<img height="100" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/toast1.gif"></img>

```
using Panuon.WPF.UI;
···

Toast.Show(window, "This is a toast message.");

//或者在WindowX中调用
Toast("This is a toast message.");
```

### 示例2
<img height="100" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/toast2.gif"></img>

将以下定义放置在 `App.xaml` 中的 `ResourceDictionary` 中（或其他资源字典文件中，但要确保在 `App.xaml` 中引用，或通过 `cs代码` 装填到 `Application.Current.Resources.MergedDictionaries` 中）。如果不清楚如何放置，请下载源代码并查看 `Samples` 项目。  

```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
xmlns:puconfig="clr-namespace:Panuon.WPF.UI.Configurations;assembly=Panuon.WPF.UI"
···

<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:pu="https://opensource.panuon.com/wpf-ui">
    <!--注意，出于某种未知的原因，无论是否在App.xaml中直接定义，都需要在根资源字典中再嵌套一层资源字典。-->
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary>
            <!--x:Key的值是任意的，没有特殊要求-->
            <pu:ToastSettings x:Key="toastSetting" Spacing="25">
                <pu:ToastSettings.LabelStyle>
                    <Style TargetType="Label" BasedOn="{StaticResource {x:Static pu:Toast.LabelStyleKey}}">
                        <Setter Property="Background" Value="#80BEE8" />
                        <Setter Property="Foreground" Value="#FFFFFF" />
                        <Setter Property="pu:LabelHelper.CornerRadius" Value="15" />
                        <Setter Property="pu:LabelHelper.ShadowColor" Value="#80BEE8" />
                        <Setter Property="pu:ShadowHelper.Opacity" Value="0.5" />
                    </Style>
                </pu:ToastSettings.LabelStyle>
            </pu:ToastSettings>
        </ResourceDictionary>
    </ResourceDictionary.MergedDictionaries>
</ResourceDictionary>
```

```
using Panuon.WPF.UI;
···

Toast.Show(window, "This is a toast message.");

//或者在WindowX中调用
Toast("This is a toast message.");
```

***