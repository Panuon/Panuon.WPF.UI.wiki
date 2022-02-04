# WindowX 窗体X
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.12-alpha`_ 或更新的版本  


## 概述

类名:&nbsp;&nbsp;&nbsp;&nbsp;_`WindowX`_  
命名空间:&nbsp;&nbsp;&nbsp;&nbsp;_Panuon.UI.Silver_  
位于:&nbsp;&nbsp;&nbsp;&nbsp;_SharedResources/Panuon.UI.Silver/Controls/WindowX.cs_  
继承自:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Windows.Window`_, _`System.ComponentModel.INotifyPropertyChanged`_  
  
提供一系列属性和方法, 用于扩展 _Window_ 控件的功能。  
有关为窗体自定义标题栏的更多内容, 请参考 [_WindowXCaption_](WPF-WindowXCaption-zh-CN) 辅助类。  

[滚动至示例](#示例)

***

## 备注

### 属性间的相互作用
当 _`IsEnabled`_ 属性的值设为 _False_ 时,  _`Opacity`_ 的属性值将与 _`GlobalSettings.Setting.DisabledOpacity`_ 属性的值绑定（它的默认值为 `0.4`）。有关全局设置的更多内容, 请参考 _`GlobalSettings`_ 辅助类。  
当 _`IsMaskVisible`_ 属性的值设为 `True` 时,  _`DisableDragMove`_ 的属性值将被置为 `True` 。  
  
### 自定义样式提示
_`InteropOwnersMask`_ 属性的默认值为 `True` , 父窗体的遮罩层将随当前窗体的打开或关闭同步发生变化。  
_`WindowX`_ 默认不支持圆角, 但你仍然可以通过修改 _`WindowChrome.WindowChrome`_ 属性来定义窗体圆角（但这将使你的窗体失去阴影，或失去拖拽调整窗体大小的功能。在Net40中修改 _`WindowChrome.WindowChrome`_ , 你还需要引用 `xmlns:shell="http://schemas.microsoft.com/winfx/2006/xaml/presentation/shell"` 命名空间）。要查看设置圆角后的效果，参见[示例4](#示例4)。  
在使用 _`WindowX`_ 时，你的页面后端 `.xaml.cs` 中的窗体继承基类也要从 _`Window`_ 更改为 _`Panuon.UI.Silver.WindowX`_。否则将引发编译失败。  
  
***
  
## 依赖属性

### _IsEscEnabled_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否允许用户按下Esc键来关闭窗体。  
  

### _CanClose_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_True_  
获取或设置是否允许当前窗体被用户关闭（包括强制关闭）。调用 _`Close()`_ 仍然可以正常关闭窗体。  
  
  
### _DisableDragMove_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否允许当前窗体被拖拽更改位置。  
  
  
### _IsMaskVisible_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否显示窗体遮罩。  
  
  
### _MaskBrush_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Media.Brush`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`#B3FFFFFF`  
获取或设置窗体遮罩的色彩画刷。  
  
  
### _Overlayer_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置覆盖层的内容。覆盖层位于窗体遮罩之上。  
  
  
### _IsOverlayerVisible_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_False_  
获取或设置是否显示覆盖层。  

  
### _Backstage_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Object`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`{Null}`  
获取或设置幕布层的内容。幕布层位于窗体内容与窗体遮罩之间。  
  
  
### _IsOverlayerVisible_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`False`  
获取或设置是否显示幕布层。  

  
### _InteropOwnersMask_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`True`  
获取或设置是否自动与 _`Owner`_ 窗体的遮罩层进行交互。若父窗体为 _`WindowX`_ 类型：窗体打开时自动打开父窗体的窗体遮罩；窗体关闭时, 若父窗体没有其他的子窗体, 则自动关闭父窗体的窗体遮罩。  


### _Effect_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`Panuon.UI.Silver.WindowXEffect`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;`Null`  
获取或设置窗体X的特效（可用的特效仅对WindowX控件生效，不支持其他控件）。较早的Windows版本可能不支持使用特效。  
`该属性自v2.2.12-alpha以上可用。`  

#### Aero 玻璃特效
```
<pu:WindowX.Effect>
    <pu:AeroWindowXEffect Background="#66FFFFFF" />
</pu:WindowX.Effect>
```
<img height="250" src="https://user-images.githubusercontent.com/23360265/128792061-4547fe87-1f4e-4959-bbcb-f1a1fe027f99.png"></img>

#### Acrylic 亚克力特效
请注意，由于系统原因，在Windows 10 1903以上的版本中，启用此特效并拖拽、缩放窗体会造成显著延迟与卡顿。  

```
<pu:WindowX.Effect>
    <pu:AcrylicWindowXEffect AccentColor="#66FFFFFF" />
</pu:WindowX.Effect>
```
<img height="250" src="https://user-images.githubusercontent.com/23360265/128792643-a7c2b863-07ab-4077-a548-1cbfe88cad96.png"></img>

***
 
## 附加属性

### _IsDragMoveArea_
类型:&nbsp;&nbsp;&nbsp;&nbsp;_`System.Boolean`_  
默认值:&nbsp;&nbsp;&nbsp;&nbsp;_False_  
获取或设置是否将该控件标记为窗体拖拽区域的一部分。请注意, 如果没有为控件指定非 _Null_ 的背景色, 拖拽可能不会生效。  
  
***

## 方法

### _Minimize()_
最小化当前窗体。  

### _Maximize()_
最大化当前窗体。  

### _Normalmize()_
正常化窗体大小。  

### _MaximizeOrRestore()_
最大化窗体（如果窗体状态为正常化）或正常化窗体（如果窗体状态为最大化）。  

### _MinimizeOrRestore()_
最小化窗体（如果窗体状态为正常化）或正常化窗体（如果窗体状态为最小化）。  

### _NotifyOfPropertyChange([CallerMemberName] string propertyName = null)_
通知属性发生了变化。仅在 _`DataContext = this`_ 时可用。  

### _NotifyOfPropertyChange<TProperty>(Expression<Func<TProperty>> property)_
通知属性发生了变化。仅在 _`DataContext = this`_ 时可用。  

### _Set<T>(ref T identifer, T value, [CallerMemberName] string propertyName = null)_
设置字段对应的属性值, 并通知属性发生了变化。仅在 _`DataContext = this`_ 时可用。  

***

## 命令
  
### _MinimizeCommand_
最小化命令。

### _MaximizeCommand_
最大化命令。

### _CloseCommand_
关闭命令。

## 公开的资源键
有关如何使用资源键的更多内容, 请参考[命名与约定]()。  
一些无法从外部访问的属性已被隐去。  

### _MinimizeButtonStyle_

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=MinimizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:WindowXCaption.MinimizeButtonStyle}_  
`在2.2.12-alpha之前，此资源键的名称为 ` _`WindowXMinimizeButtonStyle`_ 。  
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

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=MaximizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:WindowXCaption.MaximizeButtonStyle}_  
窗体X的最大化按钮样式。  
`在2.2.12-alpha之前，此资源键的名称为 ` _`WindowXMaximizeButtonStyle`_ 。  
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

资源键全称:&nbsp;&nbsp;&nbsp;&nbsp;_{ComponentResourceKey ResourceId=CloseButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}_  
缩略资源键:&nbsp;&nbsp;&nbsp;&nbsp;_{pu:WindowXCaption.CloseButtonStyle}_  
窗体X的关闭按钮样式。  
`在2.2.12-alpha之前，此资源键的名称为 ` _`WindowXCloseButtonStyle`_ 。    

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

## 示例

### 示例1
<img height="250" src="https://user-images.githubusercontent.com/23360265/126953471-8b601597-4d21-4fc1-8b62-a322e83e7852.png"></img>

```
<pu:WindowX x:Class="WpfApplication.FooView"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:WpfApplication"
            xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
            mc:Ignorable="d"
            Title="FooView"
            Height="250"
            Width="400"
            BorderThickness="1">
    <Window.BorderBrush>
        <LinearGradientBrush StartPoint="0,0"
                             EndPoint="0,1">
            <GradientStop Offset="0"
                          Color="#6CBCEA" />
            <GradientStop Offset="1"
                          Color="#005869" />
        </LinearGradientBrush>
    </Window.BorderBrush>
</pu:WindowX>
```

### 示例2
<img height="250" src="https://user-images.githubusercontent.com/23360265/126951142-5dfddc04-7c1e-454e-9d70-b6ab66263f27.png"></img>

```
<pu:WindowX x:Class="WpfApplication.FooView"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:WpfApplication"
            xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
            mc:Ignorable="d"
            Title="FooView"
            Height="350"
            Width="500"
            pu:WindowXCaption.Height="40"
            pu:WindowXCaption.Buttons="Close">
    <pu:WindowXCaption.HeaderTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <Image Margin="10,0,0,0"
                       Source="/Samples;component/Resources/Logo.png"
                       RenderOptions.BitmapScalingMode="HighQuality"
                       Height="25" />
            </StackPanel>
        </DataTemplate>
    </pu:WindowXCaption.HeaderTemplate>
    <pu:WindowXCaption.ExtendControl>
        <StackPanel Orientation="Horizontal">
            <Button Width="40"
                    Height="35"
                    FontSize="18"
                    Background="Transparent"
                    pu:ButtonHelper.HoverBackground="#CCCCCC"
                    pu:ButtonHelper.HoverForeground="#FFFFFF"
                    VerticalAlignment="Top"
                    FontFamily="{StaticResource PanuonIconFont}"
                    Content="&#xe98f;" />
            <pu:DropDown Width="40"
                         Height="35"
                         VerticalAlignment="Top"
                         pu:ShadowHelper.BlurRadius="10"
                         pu:ShadowHelper.ShadowDepth="3"
                         pu:DropDownHelper.Placement="BottomLeft"
                         pu:DropDownHelper.CornerRadius="5,1,5,5"
                         pu:DropDownHelper.ClipDockSideShadow="False"
                         StaysOpen="False">
                <pu:DropDown.Content>
                    <ToggleButton Background="Transparent"
                                  pu:ToggleButtonHelper.HoverBackground="#CCCCCC"
                                  pu:ToggleButtonHelper.HoverForeground="#FFFFFF"
                                  pu:ToggleButtonHelper.CheckedBackground="#CCCCCC"
                                  pu:ToggleButtonHelper.CheckedForeground="#FFFFFF"
                                  IsChecked="{Binding IsOpen, RelativeSource={RelativeSource AncestorType=pu:DropDown}}"
                                  Content="&#xe939;"
                                  FontSize="18"
                                  FontFamily="{StaticResource PanuonIconFont}" />
                </pu:DropDown.Content>
                <StackPanel Height="150"
                            Width="120">
                    
                </StackPanel>
            </pu:DropDown>
        </StackPanel>
    </pu:WindowXCaption.ExtendControl>
    <Grid>
    </Grid>
</pu:WindowX>
```

### 示例3
<img height="250" src="https://user-images.githubusercontent.com/23360265/128981720-709ed8a2-a056-4662-94b4-1c5c863b5c62.png"></img>
  
```
<pu:WindowX x:Class="WpfApplication.FooView"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:WpfApplication"
            xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
            mc:Ignorable="d"
            Title="FooView"
            Height="350"
            Width="500"
            Background="#1E1E1E"
            Foreground="#FFFFFF"
            BorderBrush="#2E2E2E"
            BorderThickness="1"
            pu:WindowXCaption.BorderBrush="#3E3E3E"
            pu:WindowXCaption.BorderThickness="0,0,0,1"
            pu:WindowXCaption.HeaderAlignment="Center"
            pu:WindowXCaption.Background="#2A2A2A"
            pu:WindowXCaption.ShadowColor="#7E8E8E"
            pu:ShadowHelper.BlurRadius="15"
            pu:ShadowHelper.ShadowDepth="2">
    <pu:WindowXCaption.HeaderTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding Title, RelativeSource={RelativeSource AncestorType=pu:WindowX}}" 
                       VerticalAlignment="Center"
                       HorizontalAlignment="Center"/>
        </DataTemplate>
    </pu:WindowXCaption.HeaderTemplate>
    <pu:WindowXCaption.MinimizeButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource pu:WindowXCaption.MinimizeButtonStyle}}">
            <Setter Property="FontSize"
                    Value="14" />
            <Setter Property="pu:ButtonHelper.HoverBackground"
                    Value="{x:Null}" />
            <Setter Property="pu:ButtonHelper.HoverForeground"
                    Value="#AAAAAA" />
        </Style>
    </pu:WindowXCaption.MinimizeButtonStyle>
    <pu:WindowXCaption.MaximizeButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource pu:WindowXCaption.MaximizeButtonStyle}}">
            <Setter Property="FontSize"
                    Value="14" />
            <Setter Property="pu:ButtonHelper.HoverBackground"
                    Value="{x:Null}" />
            <Setter Property="pu:ButtonHelper.HoverForeground"
                    Value="#AAAAAA" />
        </Style>
    </pu:WindowXCaption.MaximizeButtonStyle>
    <pu:WindowXCaption.CloseButtonStyle>
        <Style TargetType="Button"
               BasedOn="{StaticResource pu:WindowXCaption.CloseButtonStyle}}">
            <Setter Property="FontSize"
                    Value="14" />
            <Setter Property="pu:ButtonHelper.HoverBackground"
                    Value="{x:Null}" />
            <Setter Property="pu:ButtonHelper.HoverForeground"
                    Value="#FF4C4C" />
        </Style>
    </pu:WindowXCaption.CloseButtonStyle>
    <Grid>

    </Grid>
</pu:WindowX>
```

### 示例4
<img height="250" src="https://user-images.githubusercontent.com/23360265/151109573-f8b69165-454c-4887-a842-3dd0e3d75c82.png"></img>
 
```
<pu:WindowX x:Class="WpfApplication.FooView"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
            xmlns:local="clr-namespace:WpfApplication"
            mc:Ignorable="d"
            Title="FooView"
            Height="250"
            Width="400">
    <WindowChrome.WindowChrome>
        <WindowChrome ResizeBorderThickness="5"
                      GlassFrameThickness="0"
                      CornerRadius="25"/>
    </WindowChrome.WindowChrome>
    <Grid>

    </Grid>
</pu:WindowX>
```