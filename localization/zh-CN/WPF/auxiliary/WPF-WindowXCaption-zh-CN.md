# WindowXCaption 窗体X标题栏辅助类
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.17-alpha`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`WindowXCaption`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Helpers/WindowXCaption.cs_  
静态类  
  
提供一系列属性和方法, 用于定义 [_Window_](WindowX-zh-CN) 控件的标题栏样式。  
  
***
  
## 备注

### 属性间的相互作用
该类型没有此内容。  
  
### 自定义样式提示
_`WindowXCaption.Background`_ 附加属性默认与窗体的 _`Background`_ 属性绑定。如果在后者上使用了渐变色色彩画刷或图像色彩画刷，建议将 _`WindowXCaption.Background`_ 附加属性设置为 `Transparent` 以获得更好的显示效果。   
当 _`WindowXCaption.Background`_ 附加属性的值设为 `Transparent` 或 `Null` 时, _`WindowXCaption.ShadowColor`_ 附加属性将失效，窗体标题栏不会具有阴影效果。  
如果在 _`WindowXCaption.HeaderTemplate`_ 附加属性的模板中添加了可以使用鼠标交互的控件（例如 _`Button`_ , _`TextBox`_ 等），必须在这些控件上添加 `pu:WindowX.IsDragMoveArea="False"` 。否则，鼠标可能无法点击到这些控件。  
若要在 _`WindowXCaption.HeaderTemplate`_ 中的控件上绑定ViewModel中的属性，应当使用 `FooProperty="{Binding DataContext.FooProperty, RelativeSource={RelativeSource AncestorType=pu:WindowX}}"`。
  
***
  
## 附加属性

### _Height_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Double`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`35.0`  
获取或设置窗体标题栏区域的显示高度。当该属性的值发生变化时，将同时改变 _`WindowChrome.WindowChrome.Height`_ 附加属性的值，这将影响标题栏可拖拽区域的高度。若将该值设为 `0`，标题栏将被隐藏。  
  
### _Padding_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Thickness`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置窗体标题栏区域的内边距。  
  
### _Foreground_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Binding Foreground}`  
获取或设置窗体标题栏区域的前景色彩画刷。  
  
### _Background_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Binding Background}`  
获取或设置窗体标题栏区域的背景色彩画刷。  
 
### _BorderBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`Null`  
获取或设置窗体标题栏区域的边框色彩画刷。  
  
### _BorderThickness_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Thickness`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0,0,0,0`  
获取或设置窗体标题栏区域的边框色彩画刷。  
 
### _ShadowColor_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`Null`  
获取或设置窗体标题栏区域的阴影颜色。若要更改阴影的模糊半径、深度等属性，请参考 _`ShadowHelper`_ 辅助类。  
  
### _HeaderTemplate_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.DataTemplate`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;  
获取或设置窗体标题栏区域的标头模板（替换`Icon` 和 `Title` 的位置）。有关此属性的使用方式，请参考 [`示例2`](WindowX-zh-CN#示例2) 和 [`示例3`](WindowX-zh-CN#示例3)。  
  
### _HeaderAlignment_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.WindowXHeaderAlignment`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Left`]&nbsp;/&nbsp;`Center`&nbsp;/&nbsp;`Stretch`  
获取或设置标头模板在窗体标题栏区域的位置。`Left` 表示铺满标题栏区域的左侧（相对于右侧的按钮组），`Center` 表示在标题栏区域居中，`Stretch` 表示铺满整个标题栏区域（右侧按钮组将置顶）。  
  
### _ExtendControl_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`Null`  
获取或设置窗体标题栏区域的扩展控件。扩展控件将显示在按钮组（最小化、最大化、关闭）的左侧。  
  
### _Buttons_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.CaptionButtons`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`All`]&nbsp;/&nbsp;`Close`&nbsp;/&nbsp;`MinimizeClose`&nbsp;/&nbsp;`MaximizeClose`&nbsp;/&nbsp;`None`  
获取或设置窗体标题栏区域中显示的按钮组。`All` 表示显示所有的按钮（最大化、最小化、关闭），`Close` 表示只显示关闭按钮，`MinimizeClose` 表示只显示最小化和关闭按钮，`MaximizeClose` 表示只显示最大化和关闭按钮，`None` 表示全部隐藏。  
  
### _MinimizeButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[MinimizeButtonStyle](#MinimizeButtonStyle)]`  
获取或设置最小化按钮的样式。  
   
### _MaximizeButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[MaximizeButtonStyle](#MaximizeButtonStyle)]`  
获取或设置最大化按钮的样式。  
   
### _CloseButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[CloseButtonStyle](#CloseButtonStyle)]`  
获取或设置最小化按钮的样式。  
   
### _BackstageMinimizeButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Binding WindowXCaption.MinimizeButtonStyle}`  
获取或设置当窗体幕布层显示时，最小化按钮的样式。  
   
### _BackstageMaximizeButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Binding WindowXCaption.MaximizeButtonStyle}`  
获取或设置当窗体幕布层显示时，最大化按钮的样式。  
   
### _BackstageCloseButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Binding WindowXCaption.CloseButtonStyle}`  
获取或设置当窗体幕布层显示时，最小化按钮的样式。  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请参考[命名与约定](#WPF-Contract-zh-CN)。  
一些无法从外部访问的属性已被隐去。  

### _MinimizeButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_`{ComponentResourceKey ResourceId=MinimizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}`_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_`{pu:WindowXCaption.MinimizeButtonStyle}`_  

窗体X的最小化按钮样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=MinimizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}"
       TargetType="Button"
       BasedOn="{StaticResource {x:Static rs:StyleKeys.ButtonStyle}}">
    <Setter Property="Background"
            Value="Transparent" />
    <Setter Property="pu:ButtonHelper.HoverBackground"
            Value="#CCCCCC" />
    <Setter Property="pu:ButtonHelper.HoverForeground"
            Value="White" />
    <Setter Property="VerticalAlignment"
            Value="Top" />
    <Setter Property="HorizontalAlignment"
            Value="Right" />
    <Setter Property="Foreground"
            Value="{Binding Path=(pu:WindowXCaption.Foreground), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Height"
            Value="{Binding Path=(pu:WindowXCaption.Height), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Width"
            Value="{Binding Path=(pu:WindowXCaption.Height), Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=5,RelativeSource={RelativeSource AncestorType=pu:WindowX},Mode=OneWay}" />
    <Setter Property="MaxHeight"
            Value="35" />
    <Setter Property="MaxWidth"
            Value="40" />
    <Setter Property="Padding"
            Value="0" />
    <Setter Property="FontFamily"
            Value="/Panuon.UI.Silver;component/Resources/Fonts/#PanuonIcon" />
    <Setter Property="FontSize"
            Value="{Binding FontSize, Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=4, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Content"
            Value="&#xe92a;" />
</Style>
```

### _MaximizeButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_`{ComponentResourceKey ResourceId=MaximizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}`_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_`{pu:WindowXCaption.MaximizeButtonStyle}`_  
`在2.2.12-alpha之前，此资源键的名称为 ` _`WindowXMaximizeButtonStyle`_ 。  

窗体X的最大化按钮样式。  
```
<Style x:Key="{ComponentResourceKey ResourceId=MaximizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}"
       TargetType="Button"
       BasedOn="{StaticResource {x:Static rs:StyleKeys.ButtonStyle}}">
    <Setter Property="Background"
            Value="Transparent" />
    <Setter Property="pu:ButtonHelper.HoverBackground"
            Value="#CCCCCC" />
    <Setter Property="pu:ButtonHelper.HoverForeground"
            Value="White" />
    <Setter Property="VerticalAlignment"
            Value="Top" />
    <Setter Property="HorizontalAlignment"
            Value="Right" />
    <Setter Property="Foreground"
            Value="{Binding Path=(pu:WindowXCaption.Foreground), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Height"
            Value="{Binding Path=(pu:WindowXCaption.Height), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Width"
            Value="{Binding Path=(pu:WindowXCaption.Height), Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=5,RelativeSource={RelativeSource AncestorType=pu:WindowX},Mode=OneWay}" />
    <Setter Property="MaxHeight"
            Value="35" />
    <Setter Property="MaxWidth"
            Value="40" />
    <Setter Property="Padding"
            Value="0" />
    <Setter Property="FontFamily"
            Value="/Panuon.UI.Silver;component/Resources/Fonts/#PanuonIcon" />
    <Setter Property="FontSize"
            Value="{Binding FontSize, Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=4, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Content"
            Value="&#xe92b;" />
</Style>
```

### _MinimizeButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_`{ComponentResourceKey ResourceId=CloseButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}`_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_`{pu:WindowXCaption.CloseButtonStyle}`_  
`在2.2.12-alpha之前，此资源键的名称为 ` _`WindowXCloseButtonStyle`_ 。    

窗体X的关闭按钮样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=MinimizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}"
       TargetType="Button"
       BasedOn="{StaticResource {x:Static rs:StyleKeys.ButtonStyle}}">
    <Setter Property="Background"
            Value="Transparent" />
    <Setter Property="pu:ButtonHelper.HoverBackground"
            Value="#D64343" />
    <Setter Property="pu:ButtonHelper.HoverForeground"
            Value="White" />
    <Setter Property="VerticalAlignment"
            Value="Top" />
    <Setter Property="HorizontalAlignment"
            Value="Right" />
    <Setter Property="Foreground"
            Value="{Binding Path=(pu:WindowXCaption.Foreground), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Height"
            Value="{Binding Path=(pu:WindowXCaption.Height), RelativeSource={RelativeSource AncestorType=pu:WindowX}, Mode=OneWay}" />
    <Setter Property="Width"
            Value="{Binding Path=(pu:WindowXCaption.Height), Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=5,RelativeSource={RelativeSource AncestorType=pu:WindowX},Mode=OneWay}" />
    <Setter Property="MaxHeight"
            Value="35" />
    <Setter Property="MaxWidth"
            Value="40" />
    <Setter Property="Padding"
            Value="0" />
    <Setter Property="FontFamily"
            Value="/Panuon.UI.Silver;component/Resources/Fonts/#PanuonIcon" />
    <Setter Property="FontSize"
            Value="{Binding FontSize, Converter={StaticResource {x:Static purs:ConverterKeys.DoublePlusConverter}}, ConverterParameter=4, RelativeSource={RelativeSource TemplatedParent}, Mode=OneWay}" />
    <Setter Property="Content"
            Value="&#xe92d;" />
</Style>
```
  
***
