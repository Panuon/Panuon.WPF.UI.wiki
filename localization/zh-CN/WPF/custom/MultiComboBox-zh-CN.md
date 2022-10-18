# MultiComboBox 多选下拉框
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.6`_ 或更新的版本  

## 概述
  
此文档待补充。  
  
***
  
## 示例

### 示例1
<img height="250" src="https://user-images.githubusercontent.com/23360265/196411340-e751c405-d7ce-42e2-984f-0144c96d557d.png"></im>
  
```
<pu:MultiComboBox Height="40"
                  Width="250">
    <pu:MultiComboBoxItem Content="Item 1"
                          IsSelected="True" />
    <pu:MultiComboBoxItem Content="Item 2" />
    <pu:MultiComboBoxItem Content="Item 3"
                          IsSelected="True" />
</pu:MultiComboBox>
```

### 示例2
<img height="250" src="https://user-images.githubusercontent.com/23360265/196421201-07a5490c-8749-494e-ac2a-d7a95e6f6eab.png"></img>

```
xmlns:pu="clr-namespace:Panuon.WPF.UI;assembly=Panuon.WPF.UI"
xmlns:purs="clr-namespace:Panuon.WPF.UI.Resources;assembly=Panuon.WPF.UI"
...

<pu:MultiComboBox Height="40"
                  Width="250"
                  BorderBrush="#6CBCEA"
                  CornerRadius="5"
                  ItemsRemoveButtonVisibility="Visible"
                  ClearButtonVisibility="VisibleOnFocusedAndNonnull"
                  ItemsSelectedBackground="#226CBCEA">
    <pu:MultiComboBox.SelectionBoxItemLabelStyle>
        <Style TargetType="Label"
               BasedOn="{StaticResource {x:Static pu:MultiComboBox.SelectionBoxItemLabelStyle}}">
            <Setter Property="Foreground"
                    Value="#6CBCEA" />
            <Setter Property="Background"
                    Value="#336CBCEA" />
            <Setter Property="pu:LabelHelper.CornerRadius"
                    Value="2" />
            <Setter Property="Padding"
                    Value="7,0" />
        </Style>
    </pu:MultiComboBox.SelectionBoxItemLabelStyle>
    <pu:MultiComboBox.CheckBoxStyle>
        <Style TargetType="CheckBox"
               BasedOn="{StaticResource {x:Static pu:MultiComboBox.CheckBoxStyle}}">
            <Setter Property="Foreground"
                    Value="#F1F1F1" />
            <Setter Property="pu:CheckBoxHelper.BoxHeight"
                    Value="18" />
            <Setter Property="pu:CheckBoxHelper.BoxWidth"
                    Value="18" />
            <Setter Property="pu:CheckBoxHelper.CornerRadius"
                    Value="2" />
            <Setter Property="pu:CheckBoxHelper.HoverBorderBrush"
                    Value="#6CBCEA" />
            <Setter Property="pu:CheckBoxHelper.CheckedBackground"
                    Value="#6CBCEA" />
            <Setter Property="pu:CheckBoxHelper.CheckedBorderThickness"
                    Value="0" />
            <Setter Property="pu:CheckBoxHelper.CheckedGlyphBrush"
                    Value="#FFFFFF" />
        </Style>
    </pu:MultiComboBox.CheckBoxStyle>
    <pu:MultiComboBoxItem Content="Item 1"
                          IsSelected="True" />
    <pu:MultiComboBoxItem Content="Item 2" />
    <pu:MultiComboBoxItem Content="Item 3"
                          IsSelected="True" />
</pu:MultiComboBox>
```