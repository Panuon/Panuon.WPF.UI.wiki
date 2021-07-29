# 快速开始
[返回目录](index-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.12-alpha`_ 或更新的版本  

## Step 1 添加引用
从你项目里的Nuget包管理器中，搜索并安装`Panuon.UI.Silver`包，这将自动为你安装另一个依赖包`Panuon.UI.Core`。如果你的项目使用Net 4.0，还将自动为你安装`Microsoft.Windows.Shell`包。

## Step 2 添加资源字典
如果只想使用`Panuon.UI.Silver`中的自定义控件（例如 _`WindowX`_， _`Pagination`_ 等），无需添加任何资源字典即可在你的项目中使用。  
  
如果你需要使用原生控件的样式（例如 _`Button`_, _`TextBox`_ 等），则需要在 `App.xaml` 或控件的 `Resources` 中添加对资源字典 `<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Control.xaml" />` 的引用。事实上，该资源字典是一个资源字典集合，它包含了`Panuon.UI.Silver`中所有支持的原生控件样式。如果你只想使用部分原生控件的样式，也可以只添加部分控件的资源字典。  
  
 `<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Button.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/CheckBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ComboBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ComboBoxItem.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ContextMenu.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/DataGrid.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Expander.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/GroupBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Label.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ListBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ListBoxItem.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ListView.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ListViewItem.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Menu.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/MenuItem.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ProgressBar.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/PasswordBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/RadioButton.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/RepeatButton.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ScrollBar.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ScrollViewer.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/Slider.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/TabControl.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/TabItem.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/TextBox.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ToggleButton.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/ToolTip.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/TreeView.xaml" />`  
`<ResourceDictionary Source="pack://application:,,,/Panuon.UI.Silver;component/Styles/TreeViewItem.xaml" />`  
  
***
  