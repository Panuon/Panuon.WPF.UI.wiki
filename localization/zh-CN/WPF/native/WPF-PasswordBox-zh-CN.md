# PasswordBox 密码输入框
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.17-alpha`_ 或更新的版本  


## 概述

辅助类名:&nbsp;&nbsp;&nbsp;&nbsp;_`PasswordBoxHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Helpers/PasswordBoxHelper.cs_  
全局资源字典: &nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/PasswordBox.xaml_  
独立资源字典: &nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.UI.Silver;component/Styles/PasswordBoxStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_purs:StyleKeys.PasswordBoxStyle_  
静态类  

提供一系列属性和方法, 用于自定义 _PasswordBox_ 控件的样式。  
此类型仅可以在 _PasswordBox_ 控件上使用。  

[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 `0.4` ）。有关全局设置的更多内容, 请查看[_`GlobalSettings`_ 辅助类](GlobalSettings-zh-CN)。  
  
### 自定义样式提示
_`WatermarkForeground`_ 的默认值会设置成比 _`Foreground`_ 属性更浅的颜色(如果后者为 _`System.Media.SolidColorBrush`_ 类型)。  
_`Padding`_ 属性的默认值为 `5,0,5,0` ， _`IconHelper.Margin`_ 属性的默认值为 `10,0,0,0` 。  
若要更改通过 _`Icon`_ 属性定义的图标的其他属性, 请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  
若要更改通过 _`ShadowColor`_ 附加属性定义的阴影效果的详细属性, 请查看[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
### 注意
_`HoverForeground`_ 附加属性仅支持纯色画刷（即 _`System.Media.SolidColorBrush`_ ）。如果设置为渐变画刷，将引发WPF内部错误。   
  
***
  
## 附加属性

### _Icon_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框的图标。若要更改图标的间距、字体等属性，请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  


### _Watermark_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框的水印内容。  


### _WatermarkForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;``(相较于Foreground属性较浅的颜色)`  
获取或设置密码输入框水印文本的前景色彩画刷。  


### _CornerRadius_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.CornerRadius`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置密码输入框的圆角大小。  
  

### _ShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看 [_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _HoverBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性较深的颜色)`  
获取或设置密码输入框悬浮时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框悬浮时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
`此属性仅支持支持纯色画刷（即SolidColorBrush）。如果设置为渐变画刷，将引发WPF内部错误。`  
  
  
### _HoverBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框悬浮时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
 

### _HoverShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框悬浮时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看 [_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _FocusedBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性更深的颜色)`  
获取或设置密码输入框获得键盘焦点时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框获得键盘焦点时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框获得键盘焦点时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedBorderThickness_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Thickness ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框获得键盘焦点时的边框粗细。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
 
  
### _FocusedWatermarkForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框获得键盘焦点时水印文本的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  

### _FocusedShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置密码输入框获得键盘焦点时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _ClearButtonVisibility_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.AuxiliaryButtonVisibility`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Collapsed`]&nbsp;/&nbsp;`Visible`&nbsp;/&nbsp;`VisibleOnNonnull`&nbsp;/&nbsp;`VisibleOnHover`&nbsp;/&nbsp;`VisibleOnHoverAndNonnull`&nbsp;/&nbsp;`VisibleOnFocused`&nbsp;/&nbsp;`VisibleOnFocusedAndNonnull`_  
获取或设置是否在密码输入框的尾部显示清空按钮。`Collapsed` 表示始终不显示，`Visible` 表示始终显示，`VisibleOnNonnull` 表示当密码输入框的文本不为空时显示，`VisibleOnHover` 表示当鼠标悬浮在密码输入框上时显示，`VisibleOnHoverAndNonnull` 表示当鼠标悬浮在密码输入框上且文本不为空时显示，`VisibleOnFocused` 表示当密码输入框获得键盘焦点时显示，`VisibleOnFocusedAndNonnull` 表示当密码输入框获得键盘焦点且文本不为空时显示。  
  
  
### _ClearButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置用于清空密码输入框文本的 _`Button`_ 控件的样式。有关此属性的使用方式，请查看[`示例2`](#示例2)。  
  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](WPF-Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### _ClearButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=ClearButtonStyle, TypeInTargetAssembly={x:Type pu:PasswordBoxHelper}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:PasswordBoxHelper.ClearButtonStyle}_  

清空按钮的 _`Button`_ 控件样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=ClearButtonStyle, TypeInTargetAssembly={x:Type local:PasswordBoxHelper}}"
       TargetType="Button"
       BasedOn="{StaticResource {x:Static rs:StyleKeys.ButtonStyle}}">
    <Setter Property="Margin"
            Value="0,0,5,0" />
    <Setter Property="Background"
            Value="Transparent" />
    <Setter Property="local:ButtonHelper.HoverBackground"
            Value="{x:Null}" />
    <Setter Property="local:ButtonHelper.ClickBackground"
            Value="{x:Null}" />
    <Setter Property="FontFamily"
            Value="/Panuon.UI.Silver;component/Resources/Fonts/#PanuonIcon" />
    <Setter Property="FontSize"
            Value="{Binding FontSize, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Content"
            Value="&#xe92d;" />
    <Setter Property="Foreground"
            Value="{Binding Foreground, RelativeSource={RelativeSource AncestorType=PasswordBox}, Mode=OneWay}" />
</Style>
```
  
***
  
## 示例

### 示例1
<img height="120" src="https://user-images.githubusercontent.com/23360265/151971937-f4db2913-1da3-41b3-90b0-7510627717b6.png"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<PasswordBox Height="40"
         Width="200"
         pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
         pu:PasswordBoxHelper.Icon="&#xe939;"
         pu:PasswordBoxHelper.Watermark="Input your password"
         pu:PasswordBoxHelper.CornerRadius="4"
         pu:PasswordBoxHelper.FocusedForeground="#36AAF7"
         pu:PasswordBoxHelper.FocusedBorderBrush="#36AAF7"
         pu:PasswordBoxHelper.FocusedShadowColor="#36AAF7"
         pu:ShadowHelper.Opacity="0.5"
         pu:ShadowHelper.BlurRadius="15"
         pu:ShadowHelper.ShadowDepth="5">
</PasswordBox>
```

### 示例2
<img height="100" src="https://user-images.githubusercontent.com/23360265/151974250-72713384-8036-4306-9331-38e65382c299.png"></img>
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
xmlns:purs="clr-namespace:Panuon.UI.Silver.Resources;assembly=Panuon.UI.Silver"
···

<PasswordBox Height="40"
             Width="200"
             Padding="10,0"
             Background="#1E1F24"
             Foreground="#FFFFFF"
             BorderBrush="LightGray"
             pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
             pu:PasswordBoxHelper.Watermark="Input your password"
             pu:PasswordBoxHelper.CornerRadius="4"
             pu:PasswordBoxHelper.ClearButtonVisibility="VisibleOnFocused"
             pu:PasswordBoxHelper.PlainButtonVisibility="VisibleOnFocused">
    <pu:PasswordBoxHelper.ClearButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource {x:Static pu:PasswordBoxHelper.ClearButtonStyle}}">
            <Setter Property="Content"
                    Value="&#xe933;" />
            <Setter Property="FontSize"
                    Value="16" />
        </Style>
    </pu:PasswordBoxHelper.ClearButtonStyle>
    <pu:PasswordBoxHelper.PlainButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource {x:Static pu:PasswordBoxHelper.PlainButtonStyle}}">
            <Setter Property="FontSize"
                    Value="16" />
        </Style>
    </pu:PasswordBoxHelper.PlainButtonStyle>
</PasswordBox>
```
  
***
