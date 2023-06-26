# Timeline 时间轴控件
[返回目录](Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v1.1.13`_ 或更新的版本  

## 概述
  
此文档待补充。  
  
***
  
## 示例

### 示例1
<img height="250" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/timeline1.gif"></img>
  
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
...

<pu:Timeline ItemsToggleStroke="#80BEE8"
             ItemsToggleStrokeThickness="1.5"
             ItemsStickFill="#80BEE8"
             ItemsStickThickness="1.5"
             Foreground="Gray"
             ItemsHeaderForeground="Black"
             ItemsHeaderFontSize="16">
    <pu:TimelineItem Header="Time 1"
                     Content="Content of time 1." />
    <pu:TimelineItem Header="Time 2"
                     Content="Content of time 1." />
    <pu:TimelineItem IsPending="True"
                     Header="Time 3"
                     Content="Content of time 1." />
</pu:Timeline>
```


### 示例2
<img height="250" src="https://panuon-1308413386.cos.accelerate.myqcloud.com/panuon-wpf-ui/timeline3.gif"></img>
  
```
xmlns:pu="https://opensource.panuon.com/wpf-ui"
...

<pu:Timeline pu:IconHelper.Foreground="#80BEE8"
             ItemsToggleStroke="#80BEE8"
             ItemsToggleStrokeThickness="1.5"
             ItemsStickFill="#80BEE8"
             ItemsStickThickness="1.5"
             Foreground="Gray"
             ItemsHeaderForeground="Black"
             ItemsHeaderFontSize="16"
             ItemsCompletedToggleFill="#80BEE8"
             ShowIndex="True">
    <pu:TimelineItem IsCompleted="True"
                     Header="Time 1"
                     Content="Content of time 1." />
    <pu:TimelineItem IsPending="True"
                     Header="Time 2"
                     Content="Content of time 1." />
    <pu:TimelineItem Header="Time 3"
                     Content="Content of time 1." />
</pu:Timeline>
```