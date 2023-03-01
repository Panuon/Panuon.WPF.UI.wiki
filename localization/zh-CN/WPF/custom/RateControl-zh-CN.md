# RateControl 评分控件
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.8`_ 或更新的版本  

## 概述
  
此文档待补充。  
  
***
  
## 示例

### 示例1
<img src="https://user-images.githubusercontent.com/23360265/222193466-7c1cb441-04f9-4eb5-bf6d-d4bc4aca85f0.png"></im>
  
```
<pu:RateControl FontSize="30"
                Rate="2.5"
                CanSelectHalf="True"
                RateChanged="RateControl_RateChanged" />
```

### 示例2
<img src="https://user-images.githubusercontent.com/23360265/222195830-8d07f457-77f7-4a7a-b72c-b6f6ec4545e7.png"></img>

```
xmlns:pu="clr-namespace:Panuon.WPF.UI;assembly=Panuon.WPF.UI"
xmlns:purs="clr-namespace:Panuon.WPF.UI.Resources;assembly=Panuon.WPF.UI"
...

<pu:RateControl FontSize="30"
                Rate="2.5"
                CanSelectHalf="True"
                IsReadOnly="True"
                Foreground="HotPink"
                RateChanged="RateControl_RateChanged">
    <pu:RateControl.GlyphTemplate>
        <DataTemplate>
            <TextBlock x:Name="TxtGlyph"
                       Cursor="Hand"
                       Text="&#xe96f;"
                       FontFamily="/Panuon.WPF.UI;component/Resources/#PanuonIcon" />
            <DataTemplate.Triggers>
                <DataTrigger Binding="{Binding Rate}"
                             Value="0.5">
                    <Setter TargetName="TxtGlyph"
                            Property="Text"
                            Value="&#xe970;" />
                </DataTrigger>
                <DataTrigger Binding="{Binding Rate}"
                             Value="1">
                    <Setter TargetName="TxtGlyph"
                            Property="Text"
                            Value="&#xe971;" />
                </DataTrigger>
            </DataTemplate.Triggers>
        </DataTemplate>
    </pu:RateControl.GlyphTemplate>
</pu:RateControl>
```