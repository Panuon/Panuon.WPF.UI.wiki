# 命名与约定
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.17-alpha`_ 或更新的版本  
  
本篇文档假定你已清楚如何使用WPF资源字典。资源字典可以被添加在App.xaml中来获得全局效果，或是放置在控件的Resources属性中来影响该控件及子控件的效果。有关如何使用资源字典（`ResourceDictionary`），或如何使用合并资源字典（`MergedResourceDictionaries`），请使用这些关键字查阅WPF教程。  
另外，本篇文档中提及的 `Xxx` 均表示可能出现的前缀或后缀英文单词，而非实际的属性名称。  
  
***
  
## 命名
  
### 原生控件的辅助类
所有支持的WPF原生控件都通过Helper辅助类来调整样式。例如， _`Button`_ 控件的辅助类为 _`ButtonHelper`_ ， _`TextBox`_ 控件的辅助类为 _`TextBoxHelper`_ 。  
在Visual Studio编辑器的 _`Button`_ 控件上，输入以下代码中的最后一个小数点后，弹出的智能感知中就会展示出所有支持的属性。  
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
...

<Button pu:ButtonHelper.
```
善加利用Visual Studio的智能感知功能，可以帮助你更好地熟悉控件库的使用。  
  
### 特殊的通用辅助类
[_`GlobalSettings`_](GlobalSettings-zh-CN) 辅助类可以全局设置所有控件渐变动画的时长、禁用时的透明度、字体、图标字体等属性。  
[_`WindowXCaption`_](WindowXCaption-zh-CN) 辅助类可以且仅可以用于调整 _`WindowX`_ 控件的标题栏区域。  
[_`WindowXModalDialog`_](WindowXModalDialog-zh-CN) 辅助类可以且仅可以用于调整  _`WindowX`_ 控件的模态按钮栏区域。  
[_`IconHelper`_](IconHelper-zh-CN) 辅助类可以用于调整任何带有 _`Icon`_ 属性的控件（例如 _`Button`_ 、 _`DateTimePicker`_ 等）的图标样式。  
[_`ShadowHelper`_](ShadowHelper-zh-CN) 辅助类可以用于调整任何带有 _`ShadowColor`_ 或 _`XxxShadowColor`_ 属性（例如 _`HoverShadowColor`_ 和 _`CheckedShadowColor`_ 等）的控件（例如 _`Button`_ 、 _`DateTimePicker`_ 等）的阴影效果。  
[_`DropDownHelper`_ ](DropDownHelper-zh-CN)辅助类可以用于调整任何带有 _`PopupX`_ 弹出框的控件（例如 _`ComboBox`_ 、 _`Menu`_ 、 _`ContextMenu`_ 、 _`DateTimePicker`_ 、 _`DropDown`_ 等，详见控件文档）的弹出框样式。  

### 属性
无论是原生控件还是Panuon.UI.Silver中提供的自定义控件，所有属性均采用相似的命名方式。  
  
#### 常规
  
定义悬浮效果的属性名称通常为`HoverXxx`，而定义选中效果的属性名称为`SelectedXxx`或`CheckedXxx`，等。  
对于复杂控件，例如 _`DataGrid`_ ，属性还会增加前缀。例如，修改标头样式的属性名称为 `ColumnHeaderXxx`，修改单元格样式的属性名称为`CellXxx`，修改行样式的属性名称为`RowXxx`，等。  
  
#### 派生自ItemsControl的控件
  
对于派生自ItemsControl的原生控件（例如 _`ComboBox`_ 、_`ListBox`_ 、 _`TabControl`_ 等），其控件和子项控件的属性会分别使用 _`XxxHelper`_ 和 _`XxxItemHelper`_ 做区分。例如， _`ComboBox`_ 控件的样式需要使用 _`ComboBoxHelper`_ 辅助类调整，而 _`ComboBoxItem`_ 控件的属性则通过 _`ComboBoxItemHelper`_ 辅助类来调整。  
  
此外，对于派生自ItemsControl的所有控件（包括原生控件以及自定义控件 _`CalendarX`_ ， _`Pagination`_ 等），所有以 _`Items`_ 为前缀的属性都具有统一设置其所有子项控件中对应属性的效果。  
这是一个示例：
```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
···

<ComboBox pu:ComboBoxHelper.ItemsHoverBackground="Red">
    <ComboBoxItem Content="Item 1" />
    <ComboBoxItem Content="Item 2" />
    <ComboBoxItem Content="Item 3"
                  pu:ComboBoxItemHelper.HoverBackground="Blue" />
</ComboBox>
```
当鼠标悬浮在第1、2个 _`ComboBoxItem`_ 上时，它的背景色会变成红色；当鼠标悬浮在第3个子项上时， _`ComboBoxItem`_ 的背景色会变成蓝色。  
  
***
  
## 样式
以下内容仅针对WPF中原生控件的使用。对于Panuon.UI.Silver中提供的自定义控件，无需引用任何资源字典即可使用。  

### 覆盖所有支持的控件样式
使用以下资源字典：
```
<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Control.xaml" />
```
  
### 覆盖某种控件的所有样式
使用控件文档中提供的`概述 -> 全局资源字典`。全局资源字典通常为以下格式（以控件文档中提供的为准）：  
```
<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/$TypeName$.xaml" />  
```

上述代码中的 _`$TypeName$`_ 应被替换为对应的原生控件名称，例如 _`Button`_ 、 _`TextBox`_ 等。例如：

```
<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Button.xaml" />  
```

`注意：使用ComboBox、ListBox、Menu等控件的样式时，需要额外引用对应的Item控件类型的资源字典，例如ComboBoxItem.xaml；ContextMenu控件除外，仅需要引用ContextMenu.xaml即可。`  

### 单独应用到某个控件
  
#### Step 1 添加资源字典
使用控件文档中提供的`概述 -> 独立资源字典`。独立资源字典通常为以下格式（以控件文档中提供的为准）：  
```
<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/$TypeName$Style.xaml" />  
```

上述代码中的 _`$TypeName$`_ 应当被替换为对应的原生控件名称，例如 _`Button`_ 、 _`TextBox`_ 等。例如：

```
<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ButtonStyle.xaml" />  
```

#### Step 2 继承样式或直接使用
使用控件文档中提供的`概述 -> 独立资源样式键`。独立资源样式键通常为以下格式（以控件文档中提供的为准）：  
`purs:StyleKeys.$TypeName$Style`  
上述格式中的 _`$TypeName$`_ 应当被替换为对应的原生控件名称，例如 _`Button`_ 、 _`TextBox`_ 等。  
这是一个代码示例：

```
xmlns:pu="clr-namespace:Panuon.UI.Silver;assembly=Panuon.UI.Silver"
xmlns:purs="clr-namespace:Panuon.UI.Silver.Resources;assembly=Panuon.UI.Silver"
···

<Window.Resources>
    <ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ButtonStyle.xaml" /> 
</Window.Resources>

···

<Style x:Key="MyButtonStyle"
       BasedOn="{StaticResource {x:Static purs:StyleKeys.ButtonStyle}}">
</Style>
···

<Button Style="{StaticResource MyButtonStyle}">
</Button>

<Button Style="{StaticResource {x:Static purs:StyleKeys.ButtonStyle}}">
</Button>
```

`注意：使用ComboBox、ListBox、Menu等控件的样式时，需要额外引用对应的Item控件类型的资源字典，例如ComboBoxItem.xaml，并在控件的ItemContainerStyle属性中编写其Item的样式（继承purs:StyleKeys.XxxItemStyle）；ContextMenu控件除外。`  
  
***
  
## 组件资源键
如果Panuon.UI.Silver在控件内使用了另一个控件（例如 _`WindowX`_ 标题栏中的最小化按钮 _`Button`_ 控件），并且你需要重新定义该控件的样式，就需要通过继承资源键的方式来继承原有样式的属性值，并在此基础上进行修改。  
`自定义控件（如WindowX 、 CalendarX等）中的组件资源键样式不依赖任何资源字典。在不引用任何资源字典的情况下就能继承资源键中的样式。`  
通常情况下，组件资源键的样式中只包含与显示效果有关的属性。这意味着，继承组件资源键的样式并不是必须的；但如果不从该资源键上继承样式，你可能需要通过添加更多的新属性来保证显示效果。  
  
`自2.2.17-alpha以上版本开始，所有名为ItemContainerStyle的属性都不再提供组件资源键。对于原生控件（例如ComboBoxItem），需要继承{StaticResource {x:Type ComboBoxItem}}样式；对于自定义控件（例如CalendarXItem），无需继承任何样式。有关继承样式的说明和示例，请参考对应的控件文档。`

### 资源键格式
资源键的格式通常为（以控件文档中提供的为准）：  
`{ComponentResourceKey ResourceId=$PropertyName$, TypeInTargetAssembly={x:Type $TypeName$}}`  
上述格式中的 _`$PropertyName$`_ 应当被替换为属性的名称，例如 _`MinimizeButtonStyle`_ 、 _`ClearButtonStyle`_ 等；_`$TypeName$`_ 则应当被替换为属性类型类型的名称，例如 _`pu:WindowXCaption`_ 、 _`pu:ButtonHelper`_ 、 _`pu:CalendarX`_ 等。  
这是一个代码示例：
```
<pu:WindowXCaption.MinimizeButtonStyle>
    <Style TargetType="Button"
           BasedOn="{ComponentResourceKey ResourceId=MinimizeButtonStyle, TypeInTargetAssembly={x:Type pu:WindowXCaption}}">
    </Style>
</pu:WindowXCaption.MinimizeButtonStyle>
```
上述示例演示了继承WindowX最小化按钮样式的方法。其中，`ResourceId`的内容与 _`WindowXCaption.MinimizeButtonStyle`_ 附加属性的名称保持一致，`TypeInTargetAssembly` 的内容则与类型 _`pu:WindowXCaption`_ 保持一致。在Panuon.UI.Silver中，所有的资源键命名都遵循这种格式。  
  
#### 资源键简化
在v2.2.17-alpha以上的版本中，Panuon.UI.Silver提供了更加简便的方式来访问资源键。  
通常情况下，简化资源键与属性的全称保持一致。  
上述示例可以被以下代码替代：

```
<pu:WindowXCaption.MinimizeButtonStyle>
    <Style TargetType="Button"
           BasedOn="{StaticResource pu:WindowXCaption.MinimizeButtonStyle}}">
    </Style>
</pu:WindowXCaption.MinimizeButtonStyle>
```