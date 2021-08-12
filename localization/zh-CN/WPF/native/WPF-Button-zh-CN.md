# Button 按钮
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.12-alpha`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`ButtonHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Helpers/ButtonHelper.cs_  
全局资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/Button.xaml_  
独立资源字典:&nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/ButtonStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_purs:StyleKeys.ButtonStyle_  
静态类  
  
提供一系列属性和方法, 用于自定义 _Button_ 控件的样式。 

[滚动至示例](#示例)

***

## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 _0.4_）。有关全局设置的更多内容, 请参考 _`GlobalSettings`_ 辅助类。  
当 _`IsMaskVisible`_ 属性的值设为 _True_ 时,  _`DisableDragMove`_ 的属性值将被置为 _True_ 。  

### 自定义样式提示
_`HoverBackground`_ 和 _`ClickBackground`_ 属性的默认值会设置成比 _`Background`_ 属性更深的颜色(如果后者为 _`System.Media.SolidColorBrush`_ 类型)，如果不需要显示悬浮背景色和点击背景色，可以将其设置为 `Null` (在Xaml中为 `{x:Null}` )。  
_`BorderThickness`_ 属性的默认值为 `0,0,0,0` 。  
若要更改通过 _`ShadowColor`_ 属性定义的阴影效果的详细数值, 请参考 _`ShadowHelper`_ 阴影辅助类。  

## 附加属性

### _IsEscEnabled_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否允许用户按下Esc键来关闭窗体。  
  
