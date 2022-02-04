# 发布日志
[返回目录](WPF-Home-zh-CN)  
  
索引：  
[2.2.17-alpha](#2.2.17-alpha)
***
  
## 2.2.17-alpha
_2022/2/4_  
  
本次发布更新了较多内容，请谨慎完成更新。  

### 修复
修复了 _`SeparatorX`_ 控件可能会造成窗体的 _`SizeToContent`_ 失去效果的问题。  
修复了 _`WindowX`_ 在全屏模式下拖拽变回正常大小后，点击最大化按钮后窗体仍会覆盖任务栏的问题。  

### 新增
新功能：  
_`MessageBoxX`_ 新增了`countdown`参数。此参数可以用于设置触发默认按钮的倒计时。倒计时的秒数会显示在默认按钮的内容末尾。  
_`TextBoxHelper`_ 新增了 _`FocusedBorderThickness`_ 属性。  
_`ToggleButtonHelper`_ 新增了 _`CheckedShadowColor`_ 属性。  
_`DataGridHelper`_ 新增了 _`CornerRadius`_ （圆角）、 _`ShadowColor`_ （阴影）、 _`IsHorizontalScrollBarCrossingFrozenColumns`_ （使水平滚动条在显示上跨过冻结的列）、 _`IsVerticalScrollBarCrossingColumnHeaderPanel`_ （使垂直滚动条在显示上跨过列标头栏）等十余个属性。  

新控件：  
_`CalendarX`_ / _`CalendarXItem`_ 日历控件  
_`DateTimePicker`_ 日期时间选择器（时间选择暂未支持）  
_`Breadcrumb`_ / _`BreadcrumbItem`_ 面包屑导航  
_`SearchBox`_ 搜索控件

### 改动
上个版本中发布的ComponentKeys键类现已删除。现在，组件资源键可以使用更简单的方式，并且无需引用资源字典。有关使用缩略资源键的方法，请参考[命名与约定 - 资源键简化](WPF-Contract-zh-CH#资源键简化)。所有示例项目和文档代码示例都已更新。  
  
所有的 _`WatermarkBrush`_ 属性，或以此名称为尾缀的属性都被重命名为 _`WatermarkForeground`_ 。可以使用`重命名 - 整个解决方案/区分大小写/不全字匹配`来完成这一变更。  

_`ColumnBindingAttribute`_ 特性中新增了一些构造器。 _`Mode`_ 属性重命名为 _`BindingMode`_ 。  
_`ColumnCellAttribute`_ 和 _`ColumnHeaderAttribute`_ 特性中构造器的参数顺序发生了改变。此外，新增了 _`Foreground`_ 、 _`ForegroundBrushKey`_ 、 _`Background`_ 和 _`BackgroundBrushKey`_ 属性。  
_`ColumnWidthAttribute`_ 特性中删除了一些构造器。现在， _`Width`_ 和 _`Height`_ 属性可以直接访问了，无需通过构造器。  

####