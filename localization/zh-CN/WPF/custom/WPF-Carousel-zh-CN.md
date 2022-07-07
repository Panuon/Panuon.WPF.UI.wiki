# Carousel 轮播
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.20`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`Carousel`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Controls/Carousel.cs_  
继承自:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Controls.Control`_   

提供一系列属性和方法, 用于滚动播放一组指定的内容。  
该控件以 _CarouselPanel 轮播面板_ 为核心，提供了翻页按钮、位置指示器、自动播放等功能。

[滚动至示例](#示例)
  
***
  
## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 _0.4_）。有关全局设置的更多内容, 请查看[_`GlobalSettings`_ 辅助类](GlobalSettings-zh-CN)。  
  
### 自定义样式提示
_`BorderThickness`_ 属性的默认值为 `0,0,0,0`。  
  
***
  
## 依赖属性

### _Animation_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.CarouselAnimation`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Slide`]&nbsp;/&nbsp;`Fade`&nbsp;/&nbsp;`Scale`&nbsp;/&nbsp;`Flow`  
获取或设置轮播动画。`Slide` 表示使用滑动动画，`Fade` 表示使用渐入渐出动画，`Scale` 表示使用中心缩放动画，`Flow` 表示使用快速滑动动画（行程较 `Slider` 大幅缩短）。  
请注意， _`Panuon.UI.Silver.CarouselAnimation`_ 是一组Flag值，可以同时使用多个动画（`Flow` 和 `Slide` 不能同时出现）。  

```
carousel.Animation = CarouselAnimation.Fade | CarouselAnimation.Slide;
```

```
Animation="Fade,Slide"
```
  
  
### _AnimationEase_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.AnimationEase`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`None`]&nbsp;/&nbsp;`BackIn`&nbsp;/&nbsp;`BackOut`&nbsp;/&nbsp;`BackInOut`_ ...  
获取或设置轮播动画使用的缓动函数。有关WPF缓动函数的更多信息，请查阅 `EasingFunction` 相关的文档。  
  
  
### _AnimationDuration_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Duration`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0:0:0.3` ...  
获取或设置轮播动画的持续时间。  
  
  
### _CurrentIndex_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Int32`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`0`  
获取或设置轮播当前的索引位置。从0开始。  
  
  
### _Orientation_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Controls.Orientation`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Horizontal`]&nbsp;/&nbsp;`Vertical`  
获取或设置轮播的排布方向，这将影响动画的切换效果。`Horizontal` 表示水平方向排布，`Fade` 表示垂直方向排布。  
  
   
### _IsCyclic_  
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`True`  
获取或设置轮播是否为无限循环。  
当此属性的值为True时，翻页按钮将永远不会被禁用。如果 _`CurrentIndex`_ 为 `0` 且继续减少，它的值将被置为 `Children.Count - 1` ；如果 _`CurrentIndex`_ 为 `Children.Count - 1` 且继续增加，它的值将被置为 `0`。  
  
  
### _AutoPlayDuration_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Color ?`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置自动播放的时间间隔。如果 _`IsCyclic`_ 的值为 `False` ，自动播放将在一轮循环结束后自动停止。  
  
  
### _PageTurnButtonStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[PageTurnButtonStyle](#PageTurnButtonStyle)]`  
获取或设置翻页按钮的样式。  
  
  
### _PageTurnButtonVisibility_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.DecorationVisibility`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`VisibleOnHover`]&nbsp;/&nbsp;`Visible`&nbsp;/&nbsp;`Collapsed`  
获取或设置翻页按钮的可见性。`Visible` 表示始终显示，`VisibleOnHover` 表示悬浮时显示，`Collapsed` 表示始终隐藏。  
  
  
### _CanTurnPageWithKeys_  
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`True`  
获取或设置是否允许使用左右键或上下键（当 _`Origintation`_ 为 `Vertical` 时）控制翻页。  
  
  
### _IndicatorPosition_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.IndicatorPosition`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`LeftOrTop`]&nbsp;/&nbsp;`RightOrBottom`  
获取或设置翻页按钮的可见性。`LeftOrTop` 表示显示在左侧或顶部（当 _`Origintation`_ 为 `Vertical` 时），`RightOrBottom` 表示显示在右侧或底部（当 _`Origintation`_ 为 `Vertical` 时）。  
  
  
### _IndicatorPaginationStyle_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Style`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`[见资源键[IndicatorPaginationStyle](#IndicatorPaginationStyle)]`  
获取或设置指示器 _Pagination 翻页_ 控件的样式。  
  
  
### _IndicatorVisibility_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.DecorationVisibility`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;[`Visible`]&nbsp;/&nbsp;`VisibleOnHover`&nbsp;/&nbsp;`Collapsed`  
获取或设置指示器的可见性。`Visible` 表示始终显示，`VisibleOnHover` 表示悬浮时显示，`Collapsed` 表示始终隐藏。  
  
***
  
## 方法

### _PageUp()_
向前翻页。  

### _PageDown()_
向后翻页。  
  
***
  
## 命令

### _PageUpCommand_
向前翻页。  

### _PageDownCommand_
向后翻页。  
  
***
  
## 公开的资源键
有关如何使用资源键的更多内容, 请查看[命名与约定-资源键](WPF-Contract-zh-CN#资源键)。  
一些无法从外部访问的属性已被隐去。  

### _PageTurnButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=PageTurnButtonStyle, TypeInTargetAssembly={x:Type pu:Carousel}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:Carousel.PageTurnButtonStyle}_  

翻页 _`RepeatButton 按钮`_ 控件的样式。  
  
```
<Style x:Key="{ComponentResourceKey ResourceId=PageTurnButtonStyle, TypeInTargetAssembly={x:Type pu:Carousel}}"
       TargetType="RepeatButton"
       BasedOn="{StaticResource {x:Static purs:StyleKeys.RepeatButtonStyle}}">
    <Setter Property="Width"
            Value="40" />
    <Setter Property="Height"
            Value="40" />
    <Setter Property="Margin"
            Value="10" />
    <Setter Property="FontSize"
            Value="20" />
    <Setter Property="Background"
            Value="#33000000" />
    <Setter Property="pu:RepeatButtonHelper.HoverBackground"
            Value="#55000000" />
    <Setter Property="pu:RepeatButtonHelper.ClickBackground"
            Value="#33000000" />
    <Setter Property="Foreground"
            Value="#FFFFFF" />
    <Setter Property="pu:RepeatButtonHelper.CornerRadius"
            Value="{Binding ActualHeight, Converter={StaticResource {x:Static purs:ConverterKeys.DoubleDivideByConverter}}, ConverterParameter=2, RelativeSource={RelativeSource AncestorType=pu:Carousel}, Mode=OneWay}" />
    <Setter Property="FontFamily"
            Value="/Panuon.UI.Silver;component/Resources/#PanuonIcon" />
    <Style.Triggers>
        <Trigger Property="Tag"
                 Value="UpLeft">
            <Setter Property="Content"
                    Value="&#xe901;" />
        </Trigger>
        <Trigger Property="Tag"
                 Value="UpTop">
            <Setter Property="Content"
                    Value="&#xe902;" />
        </Trigger>
        <Trigger Property="Tag"
                 Value="DownRight">
            <Setter Property="Content"
                    Value="&#xe903;" />
        </Trigger>
        <Trigger Property="Tag"
                 Value="DownBottom">
            <Setter Property="Content"
                    Value="&#xe904;" />
        </Trigger>
    </Style.Triggers>
</Style>
```
  
### _IndicatorPaginationStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=IndicatorPaginationStyle, TypeInTargetAssembly={x:Type pu:Carousel}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:Carousel.IndicatorPaginationStyle}_  

指示器 _`Pagination 分页`_ 控件的样式。  

```
<Style x:Key="{ComponentResourceKey ResourceId=IndicatorPaginationStyle, TypeInTargetAssembly={x:Type pu:Carousel}}"
       TargetType="pu:Pagination">
    <Setter Property="Margin"
            Value="15" />
    <Setter Property="ItemsWidth"
            Value="12" />
    <Setter Property="ItemsHeight"
            Value="12" />
    <Setter Property="ItemsCornerRadius"
            Value="6" />
    <Setter Property="ItemsBackground"
            Value="#55FFFFFF" />
    <Setter Property="ItemsSelectedBackground"
            Value="#FFFFFF" />
    <Setter Property="ItemContainerStyle">
        <Setter.Value>
            <Style TargetType="pu:PaginationItem">
                <Setter Property="Cursor"
                        Value="Hand" />
                <Setter Property="ContentTemplate">
                    <Setter.Value>
                        <DataTemplate></DataTemplate>
                    </Setter.Value>
                </Setter>
            </Style>
        </Setter.Value>
    </Setter>
</Style>
```
  
***
  
## 示例

### 示例1
<img height="150" src="https://user-images.githubusercontent.com/23360265/177501506-b2a5f374-4dbe-4eaa-a83e-355a4f3d23b0.gif"></img>

```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<pu:Carousel Width="500"
             Height="300"
             Animation="Slide,Fade"
             TextBlock.Foreground="White"
             TextBlock.FontSize="40"
             TextBlock.TextAlignment="Center">
    <Border Background="#1ABBEA">
        <TextBlock Text="Item 1"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#F6AC0C">
        <TextBlock Text="Item 2"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#FF5CAC">
        <TextBlock Text="Item 3"
                   VerticalAlignment="Center" />
    </Border>
</pu:Carousel>
```

### 示例2
<img height="150" src="https://user-images.githubusercontent.com/23360265/177503285-e3f1266b-f59a-4726-8148-d34fd58aa5db.gif"></img>

```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<pu:Carousel Width="500"
             Height="300"
             Animation="Scale,Fade"
             AnimationEase="CubicOut"
             AnimationDuration="0:0:1"
             TextBlock.Foreground="White"
             TextBlock.FontSize="40"
             TextBlock.TextAlignment="Center">
    <pu:Carousel.IndicatorPaginationStyle>
        <Style TargetType="pu:Pagination"
               BasedOn="{StaticResource {x:Static pu:Carousel.IndicatorPaginationStyle}}">
            <Setter Property="ItemsWidth"
                    Value="30" />
            <Setter Property="ItemsHeight"
                    Value="8" />
            <Setter Property="ItemsCornerRadius"
                    Value="2" />
        </Style>
    </pu:Carousel.IndicatorPaginationStyle>
    <Border Background="#1ABBEA">
        <TextBlock Text="Item 1"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#F6AC0C">
        <TextBlock Text="Item 2"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#FF5CAC">
        <TextBlock Text="Item 3"
                   VerticalAlignment="Center" />
    </Border>
</pu:Carousel>
```

### 示例3
<img height="150" src="https://user-images.githubusercontent.com/23360265/177506880-b5e09d25-7b99-4a64-b75f-9ec4a1feaa4b.gif"></img>

```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<pu:Carousel Width="500"
             Height="300"
             Animation="Flow,Fade"
             Orientation="Vertical"
             AnimationEase="CubicOut"
             TextBlock.Foreground="White"
             TextBlock.FontSize="40"
             TextBlock.TextAlignment="Center">
    <pu:Carousel.IndicatorPaginationStyle>
        <Style TargetType="pu:Pagination"
               BasedOn="{StaticResource {x:Static pu:Carousel.IndicatorPaginationStyle}}">
            <Setter Property="ItemsWidth"
                    Value="NaN" />
            <Setter Property="ItemsHeight"
                    Value="NaN" />
            <Setter Property="ItemsBackground"
                    Value="Transparent" />
            <Setter Property="ItemsForeground"
                    Value="#55FFFFFF" />
            <Setter Property="ItemsSelectedBackground"
                    Value="{x:Null}" />
            <Setter Property="ItemsSelectedForeground"
                    Value="#FFFFFF" />
            <Setter Property="ItemContainerStyle">
                <Setter.Value>
                    <Style TargetType="pu:PaginationItem">
                        <Setter Property="Cursor"
                                Value="Hand" />
                        <Setter Property="ContentTemplate">
                            <Setter.Value>
                                <DataTemplate>
                                    <TextBlock Text="&#xe954;"
                                               FontFamily="{StaticResource PanuonIconFont}"
                                               FontSize="20" />
                                </DataTemplate>
                            </Setter.Value>
                        </Setter>
                    </Style>
                </Setter.Value>
            </Setter>
        </Style>
    </pu:Carousel.IndicatorPaginationStyle>
    <Border Background="#1ABBEA">
        <TextBlock Text="Item 1"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#F6AC0C">
        <TextBlock Text="Item 2"
                   VerticalAlignment="Center" />
    </Border>
    <Border Background="#FF5CAC">
        <TextBlock Text="Item 3"
                   VerticalAlignment="Center" />
    </Border>
</pu:Carousel>
```
  
***
