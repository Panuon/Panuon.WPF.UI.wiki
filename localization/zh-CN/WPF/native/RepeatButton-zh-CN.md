# RepeatButton 重复按钮
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.11.0`_ 或更新的版本  


## 概述

辅助类名:&nbsp;&nbsp;&nbsp;&nbsp;_`RepeatButtonHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.WPF.UI/Helpers/RepeatButtonHelper.cs_  
全局资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.WPF.UI;component/Styles/RepeatButton.xaml_  
独立资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.WPF.UI;component/Styles/RepeatButtonStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_pu:StyleKeys.RepeatButtonStyle_  
静态类  

提供一系列属性和方法, 用于自定义 _RepeatButton 重复按钮_ 的样式。 
此类型仅可以在 _RepeatButton 重复按钮_ 上使用。  

[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 `0.4`）。有关全局设置的更多内容, 请查看[_`GlobalSettings`_ 辅助类](GlobalSettings-zh-CN)。  
  
### 自定义样式提示
_`HoverBackground`_ 和 _`ClickBackground`_ 属性的默认值会设置成比 _`Background`_ 属性更浅的颜色(如果后者为 _`System.Media.SolidColorBrush`_ 类型)，如果不需要显示悬浮背景色和点击背景色，可以将其设置为 `Null` (在Xaml中为 `{x:Null}` )。  
_`BorderThickness`_ 属性的默认值为 `0,0,0,0`， _`Padding`_ 属性的默认值为 `5,0,5,0` ， _`IconHelper.Margin`_ 属性的默认值为 `0,0,5,0` 。  
若要更改通过 _`Icon`_ 属性定义的图标的其他属性, 请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  
若要更改通过 _`ShadowColor`_ 属性定义的阴影效果的详细数值, 请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
### 注意
当 _`IsPending`_ 属性为`True`时，按钮不会被禁用。使用该属性时，你可能需要编写额外的代码来防止重复触发按钮事件，或在样式的触发器中将 _`IsEnabled`_ 属性置为`False`。  
  
***
  
## 附加属性

### `Icon`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮的图标，图标显示的位置可以使用 _`IconPlacement`_ 属性控制。若要更改图标的间距、字体等属性，请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  
  
### `IconPlacement`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.IconPlacement`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Left`]&nbsp;/&nbsp;`Top`&nbsp;/&nbsp;`Right`&nbsp;/&nbsp;`Bottom`  
获取或设置图标相对于内容的位置。`Left` 表示显示在内容的左侧，`Top` 表示显示在内容的上方，`Right` 表示显示在内容的右侧，`Bottom` 表示显示在内容的下方。  
  
### `CornerRadius`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.CornerRadius`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置按钮的圆角大小。  
  
### `IsPending`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置按钮是否处于等待状态，等待状态下按钮的左侧将显示一个 _`Spin`_ 控件，控件的样式可以使用 _`PendingSpinStyle`_ 属性控制。  
`与旧版本不同，当 IsPending=True 时，按钮不会被禁用。若要实现该效果，可以通过在Style中添加Trigger的方式来实现。`  
  
### `PendingSpinStyle`  
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[PendingSpinStyle](#PendingSpinStyle)]`  
获取或设置按钮处于等待状态时，显示的 _`Spin`_ 控件的样式。有关此属性的使用方式，请查看[`示例2`](#示例2)。  
  
### `ShadowColor`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Color ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
### `HoverBackground`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性较深的颜色)`  
获取或设置按钮悬浮时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `HoverForeground`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮悬浮时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `HoverBorderBrush`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮悬浮时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `HoverBorderThickness`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Windows.Thickness ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮悬浮时的边框粗细画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `HoverCornerRadius`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Windows.Thickness ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮悬浮时的圆角。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `HoverShadowColor`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Color ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮悬浮时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
### `ClickBackground`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性更深的颜色)`  
获取或设置按钮点击时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `ClickForeground`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮点击时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `ClickBorderBrush`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Media.Brush_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮点击时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `ClickBorderThickness`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Windows.Thickness ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮点击时的边框粗细画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `ClickCornerRadius`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_System.Windows.Thickness ?_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_{Null}_  
获取或设置按钮点击时的圆角。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
### `ClickEffect`
类型:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI.ClickEffect_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`None`]&nbsp;/&nbsp;`Sink`&nbsp;/&nbsp;`Shake`  
获取或设置按钮的点击特效。`None` 表示没有点击特效，`Sink` 表示点击时下沉，`Shake` 表示点击时抖动。  
  
### `ClassName`

***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### `PendingSpinStyle_
 
样式资源：&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_{StaticResource {x:Static pu:RepeatButtonHelper.PendingSpinStyleKey}}_

等待时 _`Spin`_ 控件的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=PendingSpinStyleKey, TypeInTargetAssembly={x:Type pu:RepeatButtonHelper}}"
       TargetType="local:Spin">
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
<img height="80" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/Button1.png"></img>
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<RepeatButton Height="40"
        Width="170"
        Content="RepeatButton"
        Background="#36AAF7"
        Foreground="#FFFFFF"
        pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
        pu:IconHelper.Margin="0,0,10,0"
        pu:RepeatButtonHelper.Icon="&#xe939;"
        pu:RepeatButtonHelper.CornerRadius="4"
        pu:RepeatButtonHelper.ShadowColor="#36AAF7"
        pu:ShadowHelper.BlurRadius="15"
        pu:ShadowHelper.ShadowDepth="5" />
```

### 示例2
<img height="80" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/Button2.gif"></img>
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<RepeatButton Height="40"
              Width="170"
              Content="RepeatButton"
              Background="#36AAF7"
              Foreground="#FFFFFF"
              pu:RepeatButtonHelper.IsPending="True"
              pu:RepeatButtonHelper.CornerRadius="4"
              pu:RepeatButtonHelper.ClickEffect="Shake">
    <pu:RepeatButtonHelper.PendingSpinStyle>
        <Style TargetType="pu:Spin"
               BasedOn="{StaticResource {x:Static pu:RepeatButtonHelper.PendingSpinStyleKey}}">
            <Setter Property="Margin"
                    Value="0,0,10,0" />
            <Setter Property="SpinStyle"
                    Value="Ring2" />
        </Style>
    </pu:RepeatButtonHelper.PendingSpinStyle>
</RepeatButton>
```

### 示例3
<img height="120" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/RepeatButton3.png"></img>
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<RepeatButton Height="100"
              Width="100"
              Content="Scan"
              Background="#FF6B81"
              Foreground="#FFFFFF"
              pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
              pu:IconHelper.FontSize="30"
              pu:IconHelper.Margin="0,0,0,7"
              pu:RepeatButtonHelper.Icon="&#xe959;"
              pu:RepeatButtonHelper.IconPlacement="Top"
              pu:RepeatButtonHelper.CornerRadius="50" />
```

### 示例4
<img height="70" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/RepeatButton4.png"></img>
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
···

<RepeatButton Height="40"
              Width="40"
              Content="&#xe966;"
              Background="#FFA46B"
              Foreground="#FFFFFF"
              FontFamily="{StaticResource PanuonIconFont}"
              FontSize="16"
              pu:RepeatButtonHelper.CornerRadius="5" />
```
  
***
