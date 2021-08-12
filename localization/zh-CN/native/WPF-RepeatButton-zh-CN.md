# RepeatButton 重复按钮
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.12-alpha`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`RepeatButtonHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Helpers/RepeatButtonHelper.cs_  
全局资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/RepeatButton.xaml_  
独立资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/RepeatButtonStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_purs:StyleKeys.RepeatButtonStyle_  
静态类  
  
提供一系列属性和方法, 用于自定义 _RepeatButton_ 控件的样式。 

[滚动至示例](#示例)

***

## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 _0.4_）。有关全局设置的更多内容, 请参考 _`GlobalSettings`_ 辅助类。  
当 _`IsMaskVisible`_ 属性的值设为 _True_ 时,  _`DisableDragMove`_ 的属性值将被置为 _True_ 。  

### 自定义样式提示
_`HoverBackground`_ 和 _`ClickBackground`_ 属性的默认值会设置成比 _`Background`_ 属性更深的颜色(如果后者为 _`System.Media.SolidColorBrush`_ 类型)，如果不需要显示悬浮背景色和点击背景色，可以将其设置为 `Null` (在Xaml中为 `{x:Null}` )。  
_`BorderThickness`_ 属性的默认值为 `0,0,0,0` 。  
若要更改通过 _`Icon`_ 属性定义的图标的其他属性, 请参考 _`IconHelper`_ 辅助类。  
若要更改通过 _`ShadowColor`_ 属性定义的阴影效果的详细数值, 请参考 _`ShadowHelper`_ 辅助类。  

## 附加属性

### _Icon_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮的图标，图标显示的位置可以使用 _`IconPlacement`_ 属性控制。若要更改图标的间距、字体等属性，请参考 _`IconHelper`_ 辅助类。  
  

### _IconPlacement_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.IconPlacement`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_[Left]&nbsp;/&nbsp;Top&nbsp;/&nbsp;Right&nbsp;/&nbsp;Bottom_  
获取或设置图标相对于内容的位置。`Left` 表示显示在内容的左侧，`Top` 表示显示在内容的上方，`Right` 表示显示在内容的右侧，`Bottom` 表示显示在内容的下方。  
  
  
### _CornerRadius_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.CornerRadius`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置重复按钮的圆角大小。  
  

### _IsPending_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮是否处于等待状态，等待状态下重复按钮的左侧将显示一个 _`Spinner`_ 控件，控件的样式可以使用 _`PendingSpinnerStyle`_ 属性控制。  
`与旧版本不同，当 IsPending=True 时，重复按钮不会被禁用。若要实现该效果，可以通过在Style中添加Trigger的方式来实现。`  
  
  
### _PendingSpinnerStyle_  
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_[见资源键[PendingSpinnerStyle](#PendingSpinnerStyle)]_  
获取或设置重复按钮处于等待状态时，显示的 _`Spinner`_ 控件的样式。有关此属性的使用方式，请参考 [`示例2`](#示例2)。  
  
  
### _ShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮的阴影颜色。若要更改阴影的模糊半径、深度等属性，请参考 _`ShadowHelper`_ 辅助类。  
  
  
### _ClickEffect_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.ClickEffect`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_[None]&nbsp;/&nbsp;Sink&nbsp;/&nbsp;Shake_  
获取或设置重复按钮的点击特效。`None` 表示没有点击特效，`Sink` 表示点击时下沉，`Shake` 表示点击时抖动。  
  
  
### _HoverBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性较深的颜色)`  
获取或设置重复按钮悬浮时的背景色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮悬浮时的前景色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮悬浮时的边框色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _ClickBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性更深的颜色)`  
获取或设置重复按钮点击时的背景色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _ClickForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮点击时的前景色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _ClickBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置重复按钮点击时的边框色彩画刷。此属性可以设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  


