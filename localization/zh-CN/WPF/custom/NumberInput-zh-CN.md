# NumberInput 数字输入框
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.8`_ 或更新的版本  

## 概述
  
此文档待补充。  
  
***
  
## 示例

### 示例1
<img src="https://user-images.githubusercontent.com/23360265/222187477-62321dcb-1984-472a-81a9-3a000dd45681.png"></im>
  
```

<pu:NumberInput Height="30"
                Width="180"
                Minimum="0"
                Maximum="100"
                Interval="0.5"
                Value="50"
                Watermark="Input number"
                ValueChanged="NumberInput_ValueChanged" />
```

### 示例2
<img src="https://user-images.githubusercontent.com/23360265/222192670-871d5ffd-763e-4e5c-bac3-5990c9d12c1a.png"></img>

```
xmlns:pu="clr-namespace:Panuon.WPF.UI;assembly=Panuon.WPF.UI"
xmlns:purs="clr-namespace:Panuon.WPF.UI.Resources;assembly=Panuon.WPF.UI"
...

<pu:NumberInput Height="30"
                Width="180"
                Minimum="0"
                Maximum="100"
                Value="50"
                Watermark="数字"
                UpDownButtonsOrientation="Horizontal"
                ValueChanged="NumberInput_ValueChanged">
    <pu:NumberInput.UpDownButtonStyle>
        <Style TargetType="RepeatButton"
               BasedOn="{StaticResource {x:Static pu:NumberInput.UpDownButtonStyle}}">
            <Style.Triggers>
                <Trigger Property="Tag"
                         Value="Up">
                    <Setter Property="Content"
                            Value="&#xe934;" />
                </Trigger>
                <Trigger Property="Tag"
                         Value="Down">
                    <Setter Property="Content"
                            Value="&#xe935;" />
                </Trigger>
            </Style.Triggers>
        </Style>
    </pu:NumberInput.UpDownButtonStyle>
</pu:NumberInput>
```