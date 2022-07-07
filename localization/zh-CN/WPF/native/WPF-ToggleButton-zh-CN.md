# ToggleButton 切换按钮
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.12-alpha`_ 或更新的版本  


## 概述

辅助类名:&nbsp;&nbsp;&nbsp;&nbsp;_`ToggleButtonHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Helpers/ToggleButtonHelper.cs_  
全局资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/ToggleButton.xaml_  
独立资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/ToggleButtonStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_purs:StyleKeys.ToggleButtonStyle_  
静态类  
  
提供一系列属性和方法, 用于自定义 _ToggleButton_ 控件的样式。 
此类型仅可以在 _ToggleButton_ 控件上使用。  

[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 `0.4`）。有关全局设置的更多内容, 请查看[_`GlobalSettings`_ 辅助类](GlobalSettings-zh-CN)。  
  
### 自定义样式提示
_`HoverBackground`_ 和 _`CheckedBackground`_ 属性的默认值会设置成比 _`Background`_ 属性更浅或更深的颜色(如果后者为 _`System.Media.SolidColorBrush`_ 类型)，如果不需要显示悬浮背景色和点击背景色，可以将其设置为 `Null` (在Xaml中为 `{x:Null}` )。  
_`BorderThickness`_ 属性的默认值为 `0,0,0,0` ， _`Padding`_ 属性的默认值为 `5,0,5,0` ， _`IconHelper.Margin`_ 属性的默认值为 `0,0,5,0` 。  
若要更改通过 _`Icon`_ 属性定义的图标的其他属性, 请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  
若要更改通过 _`ShadowColor`_ 属性定义的阴影效果的详细数值, 请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
### 注意
当 _`IsPending`_ 属性为`True`时，按钮不会被禁用。使用该属性时，你可能需要编写额外的代码来防止重复触发按钮事件，或在样式的触发器中将 _`IsEnabled`_ 属性置为`False`。  
  
***
  
## 附加属性

### _Icon_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮的图标，图标显示的位置可以使用 _`IconPlacement`_ 属性控制。若要更改图标的间距、字体等属性，请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  
  

### _IconPlacement_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.IconPlacement`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_[Left]&nbsp;/&nbsp;Top&nbsp;/&nbsp;Right&nbsp;/&nbsp;Bottom_  
获取或设置图标相对于内容的位置。`Left` 表示显示在内容的左侧，`Top` 表示显示在内容的上方，`Right` 表示显示在内容的右侧，`Bottom` 表示显示在内容的下方。  
  
  
### _CornerRadius_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.CornerRadius`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置切换按钮的圆角大小。  
  

### _IsPending_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置切换按钮是否处于等待状态，等待状态下切换按钮的左侧将显示一个 _`Spinner`_ 控件，控件的样式可以使用 _`PendingSpinnerStyle`_ 属性控制。  
`与旧版本不同，当 IsPending=True 时，切换按钮不会被禁用。若要实现该效果，可以通过在Style中添加Trigger的方式来实现。`  
  
  
### _PendingSpinnerStyle_  
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_[见资源键[PendingSpinnerStyle](#PendingSpinnerStyle)]_  
获取或设置切换按钮处于等待状态时，显示的 _`Spinner`_ 控件的样式。有关此属性的使用方式，请查看[`示例2`](#示例2)。  
  
  
### _ShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  

### _HoverBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性较深的颜色)`  
获取或设置切换按钮悬浮时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮悬浮时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮悬浮时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮悬浮时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _CheckedBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性更深的颜色)`  
获取或设置切换按钮在选中状态下的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _CheckedForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮在选中状态下的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _CheckedBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮在选中状态下的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _CheckedShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮在选中状态下的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _CheckedContent_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置切换按钮在选中状态下的内容。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](WPF-Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### _PendingSpinnerStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_`{ComponentResourceKey ResourceId=PendingSpinnerStyle, TypeInTargetAssembly={x:Type pu:ToggleButtonHelper}}`_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_`{pu:ToggleButtonHelper.PendingSpinnerStyle}`_  

等待时 _`Spinner`_ 控件的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=PendingSpinnerStyle, TypeInTargetAssembly={x:Type pu:ToggleButtonHelper}}"
       TargetType="local:Spinner">
    <Setter Property="Margin"
            Value="0,0,5,0" />
    <Setter Property="GlyphBrush"
            Value="{Binding Path=(i:VisualStateHelper.Foreground), RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Width"
            Value="{Binding FontSize, Converter={StaticResource {x:Static rs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=6, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Height"
            Value="{Binding FontSize, Converter={StaticResource {x:Static rs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=6, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
</Style>
```
  
***
  
## 示例

### 示例1
<img height="80" src="https://user-images.githubusercontent.com/23360265/151112048-03a59169-af8a-46de-b452-17e4b081be58.png"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<ToggleButton Height="40"
              Width="170"
              Content="Button"
              Background="#36AAF7"
              Foreground="#FFFFFF"
              pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
              pu:IconHelper.Margin="0,0,10,0"
              pu:ToggleButtonHelper.Icon="&#xe939;"
              pu:ToggleButtonHelper.CornerRadius="4"
              pu:ToggleButtonHelper.ShadowColor="#36AAF7"
              pu:ShadowHelper.BlurRadius="15"
              pu:ShadowHelper.ShadowDepth="5">
</ToggleButton>
```

### 示例2
<img height="80" src="https://user-images.githubusercontent.com/23360265/151114669-a3406d42-12ca-488f-9528-f8a41b138833.gif"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<ToggleButton Height="40"
              Width="170"
              Content="Button"
              Background="#36AAF7"
              Foreground="#FFFFFF"
              pu:ToggleButtonHelper.IsPending="True"
              pu:ToggleButtonHelper.CornerRadius="4">
    <pu:ToggleButtonHelper.PendingSpinnerStyle>
        <Style TargetType="pu:Spinner"
               BasedOn="{StaticResource {x:Static pu:ToggleButtonHelper.PendingSpinnerStyle}}">
            <Setter Property="Margin"
                    Value="0,0,10,0" />
            <Setter Property="SpinnerStyle"
                    Value="Ring2" />
        </Style>
    </pu:ToggleButtonHelper.PendingSpinnerStyle>
</ToggleButton>
```


### 示例3
<img height="120" src="https://user-images.githubusercontent.com/23360265/151112414-429fcef5-684d-4f34-8e9a-5cc40f9a42bf.png
"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<ToggleButton Height="100"
              Width="100"
              Content="Scan"
              Background="#FF6B81"
              Foreground="#FFFFFF"
              pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
              pu:IconHelper.FontSize="30"
              pu:IconHelper.Margin="0,0,0,7"
              pu:ToggleButtonHelper.Icon="&#xe959;"
              pu:ToggleButtonHelper.IconPlacement="Top"
              pu:ToggleButtonHelper.CornerRadius="50">
</ToggleButton>
```

### 示例4
<img height="70" src="https://user-images.githubusercontent.com/23360265/151112799-286b6c1c-9025-474f-97b5-e9d4f978b565.png"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<ToggleButton Height="40"
              Width="40"
              Content="&#xe966;"
              Background="#FFA46B"
              Foreground="#FFFFFF"
              FontFamily="{StaticResource PanuonIconFont}"
              FontSize="16"
              pu:ToggleButtonHelper.CornerRadius="5">
</ToggleButton>
```
  
***