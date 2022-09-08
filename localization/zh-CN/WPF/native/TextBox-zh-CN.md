# TextBox 输入框
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.0.0`_ 或更新的版本  


## 概述

辅助类名:&nbsp;&nbsp;&nbsp;&nbsp;_`TextBoxHelper`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.WPF.UI_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.WPF.UI/Helpers/TextBoxHelper.cs_  
全局资源字典: &nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.WPF.UI;component/Styles/TextBox.xaml_  
独立资源字典: &nbsp;&nbsp;&nbsp;&nbsp;_pack://application:,,,/Panuon.WPF.UI;component/Styles/TextBoxStyle.xaml_  
独立资源样式键:&nbsp;&nbsp;&nbsp;&nbsp;_purs:StyleKeys.TextBoxStyle_  
静态类  

提供一系列属性和方法, 用于自定义 _TextBox_ 控件的样式。  
此类型仅可以在 _TextBox_ 控件上使用。  

[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 `0.4`）。有关全局设置的更多内容, 请查看[_`GlobalSettings`_ 辅助类](GlobalSettings-zh-CN)。  
  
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
获取或设置输入框的图标。若要更改图标的间距、字体等属性，请查看[_`IconHelper`_ 辅助类](IconHelper-zh-CN)。  


### _Watermark_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框的水印内容。  


### _WatermarkForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;``(相较于Foreground属性较浅的颜色)`  
获取或设置输入框水印文本的前景色彩画刷。  


### _CornerRadius_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.CornerRadius`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置输入框的圆角大小。  
  

### _ShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看 [_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _HoverBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性较深的颜色)`  
获取或设置输入框悬浮时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _HoverForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框悬浮时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
`此属性仅支持支持纯色画刷（即SolidColorBrush）。如果设置为渐变画刷，将引发WPF内部错误。`  
  
  
### _HoverBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框悬浮时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
 

### _HoverShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框悬浮时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查看 [_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _FocusedBackground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`(相较于Background属性更深的颜色)`  
获取或设置输入框获得键盘焦点时的背景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框获得键盘焦点时的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedBorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框获得键盘焦点时的边框色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  
  
### _FocusedBorderThickness_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Thickness ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框获得键盘焦点时的边框粗细。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
 
  
### _FocusedWatermarkForeground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框获得键盘焦点时水印文本的前景色彩画刷。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。  
  

### _FocusedShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置输入框获得键盘焦点时的阴影颜色。此属性可以通过设置为 `Null` (在Xaml中为 `{x:Null}`)来取消效果。若要更改阴影的模糊半径、深度等属性，请查[_`ShadowHelper`_ 辅助类](ShadowHelper-zh-CN)。  
  
  
### _ClearButtonVisibility_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.AuxiliaryButtonVisibility`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Collapsed`]&nbsp;/&nbsp;`Visible`&nbsp;/&nbsp;`VisibleOnNonnull`&nbsp;/&nbsp;`VisibleOnHover`&nbsp;/&nbsp;`VisibleOnHoverAndNonnull`&nbsp;/&nbsp;`VisibleOnFocused`&nbsp;/&nbsp;`VisibleOnFocusedAndNonnull`_  
获取或设置是否在输入框的尾部显示清空按钮。`Collapsed` 表示始终不显示，`Visible` 表示始终显示，`VisibleOnNonnull` 表示当输入框的文本不为空时显示，`VisibleOnHover` 表示当鼠标悬浮在输入框上时显示，`VisibleOnHoverAndNonnull` 表示当鼠标悬浮在输入框上且文本不为空时显示，`VisibleOnFocused` 表示当输入框获得键盘焦点时显示，`VisibleOnFocusedAndNonnull` 表示当输入框获得键盘焦点且文本不为空时显示。  
  
  
### _ClearButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置用于清空输入框文本的 _`Button`_ 控件的样式。有关此属性的使用方式，请查看[`示例2`](#示例2)。  
  

### _InputLimit_ 
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.WPF.UI.InputLimits`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`None`]&nbsp;/&nbsp;`Digit`&nbsp;/&nbsp;`LowerCaseLetters`&nbsp;/&nbsp;`UpperCaseLetters`&nbsp;/&nbsp;`Point`&nbsp;/&nbsp;`MultiplePoints`&nbsp;/&nbsp;`At`&nbsp;/&nbsp;`MultipleAts`&nbsp;/&nbsp;`Space`&nbsp;/&nbsp;`MultipleSpaces`_  
获取或设置允许用户在文本框中输入哪些内容。此属性只能限制用户新输入或粘贴的内容，不能用于验证和剔除已有的内容。`None` 表示不限制输入内容，`Digit` 表示允许用户输入数字(0-9)，`LowerCaseLetters` 表示允许用户输入小写字母(a-z)，`UpperCaseLetters` 表示允许用户输入大写字母(A-Z)，`Point` 表示允许 `Text` 中存在单个小数点(.)，`MultiplePoints` 表示允许 `Text` 中存在多个小数点(.)，`At` 表示允许 `Text` 中存在单个关于符号(@)，`MultipleAts` 表示允许 `Text` 中存在多个关于符号(@)，`Space` 表示允许 `Text` 中存在单个空格( )，`MultipleSpaces` 表示允许 `Text` 中存在多个空格( )。   
当此属性的值不为 `None` 时，输入法将被禁用。此属性的枚举类型是一个标识(Flag)，你可以同时使用多个标识来组合效果。例如：  

```
pu:TextBoxHelper.InputLimits="Digit,Point"

TextBoxHelper.SetInputLimits(textBox, InputLimits.Digit | InputLimits.Point);
```
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### _ClearButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=ClearButtonStyle, TypeInTargetAssembly={x:Type pu:TextBoxHelper}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:TextBoxHelper.ClearButtonStyle}_  

清空按钮的 _`Button`_ 控件样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=ClearButtonStyle, TypeInTargetAssembly={x:Type local:TextBoxHelper}}"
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
            Value="/Panuon.WPF.UI;component/Resources/Fonts/#PanuonIcon" />
    <Setter Property="FontSize"
            Value="{Binding FontSize, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Content"
            Value="&#xe92d;" />
    <Setter Property="Foreground"
            Value="{Binding Foreground, RelativeSource={RelativeSource AncestorType=TextBox}, Mode=OneWay}" />
</Style>
```
  
***
  
## 示例

### 示例1
<img height="80" src="https://user-images.githubusercontent.com/23360265/151594226-c92e0300-41b5-4e8e-9b13-6808a0b59127.png"></img>
```
xmlns:pu="clr-namespace:Panuon.WPF.UI;assembly=Panuon.WPF.UI"
···

<TextBox Height="40"
         Width="200"
         pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
         pu:TextBoxHelper.Icon="&#xe939;"
         pu:TextBoxHelper.Watermark="Input your text"
         pu:TextBoxHelper.CornerRadius="4"
         pu:TextBoxHelper.FocusedForeground="#36AAF7"
         pu:TextBoxHelper.FocusedBorderBrush="#36AAF7"
         pu:TextBoxHelper.FocusedShadowColor="#36AAF7"
         pu:ShadowHelper.Opacity="0.5"
         pu:ShadowHelper.BlurRadius="15"
         pu:ShadowHelper.ShadowDepth="5">
</TextBox>
```

### 示例2
<img height="80" src="https://user-images.githubusercontent.com/23360265/151596258-e8e6ca4e-a733-40fa-a762-c64ddf80e73a.png"></img>
```
xmlns:pu="clr-namespace:Panuon.WPF.UI;assembly=Panuon.WPF.UI"
xmlns:purs="clr-namespace:Panuon.WPF.UI.Resources;assembly=Panuon.WPF.UI"
···

<TextBox Height="40"
         Width="200"
         Padding="10,0"
         Background="#1E1F24"
         Foreground="#FFFFFF"
         BorderBrush="LightGray"
         pu:IconHelper.FontFamily="{StaticResource PanuonIconFont}"
         pu:TextBoxHelper.Watermark="Input your text"
         pu:TextBoxHelper.CornerRadius="4"
         pu:TextBoxHelper.ClearButtonVisibility="VisibleOnFocused">
    <pu:TextBoxHelper.ClearButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource {x:Static pu:TextBoxHelper.ClearButtonStyle}}">
            <Setter Property="Content"
                    Value="&#xe933;" />
            <Setter Property="FontSize"
                    Value="16" />
        </Style>
    </pu:TextBoxHelper.ClearButtonStyle>
</TextBox>
```
  
***