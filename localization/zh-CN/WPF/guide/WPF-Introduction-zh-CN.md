# 简介
[返回目录](WPF-Home-zh-CN)  

适用于:&nbsp;&nbsp; _`v2.2.17-alpha`_ 或更新的版本  
  
***
  
## Panuon.WPFKits.UI 是什么

有关与Panuon.UI.Silver控件库的关系，请参考[发行日志 -> 1.0](WPF-Release-zh-CN#1.0)。  
  
Panuon.WPFKits.UI是一个小型的UI设计引擎。它能帮助你快速完成样式和控件的UI设计，而不必深入了解或修改WPF的Style、ControlTemplate等知识。与你见过的绝大多数控件库不同，Panuon.WPFKits.UI本身不提供任何的主题系统，它只封装了大量的细分属性，你可以通过修改属性来快速地调整UI效果。  
例如，在WPF的原生状态下，要修改 `Button 按钮` 控件的悬浮背景色，你需要修改按钮的 `Style` 属性，并在它内部的 `ControlTemplate` 中编写 `Trigger` 和 `Storyboard` 来实现悬浮渐变效果。但现在，Panuon.WPFKits.UI为你提供了一个更简单的方式。你只需要在 `Button 按钮` 控件上添加一条 `pu:ButtonHelper.HoverBackground="#FF0000"` 属性，即可实现背景色悬浮渐变到红色的效果。  
Panuon.WPFKits.UI提供了数百个属性，使你能够方便地修改WPF中没有直接提供的效果，这有助于你快速地完成UI设计（尤其是在你有一张UI设计图纸的情况下）。如果你不清楚如何设计UI界面，你可以前往 `UI中国` 、 `dribbble` 等设计网站查看其他设计师的优秀作品。

## 许可信息

Panuon.WPFKits.UI 使用 Apache-2.0 开源协议（Panuon.UI.Silver则使用MIT协议），更改开源协议是出于版权保护的考虑。  
当你在个人或企业软件上使用Panuon.WPFKits.UI 时，无需事先声明，也无需向 `PanuonOrg` 付费。  
当然，`PanuonOrg` 也不会对本开源项目的可靠性和稳定性保有任何承诺，也不对使用了本开源项目的软件承担任何的责任。在非法用途上使用本开源项目、或是因为本开源项目中的漏洞或其他问题而产生的任何损失，由开发者或企业自行承担。  
在大多数情况下，Panuon.WPFKits.UI 允许你自由修改其中的代码，并且无需做出声明。但如果你修改了控件库的名称（尤其是删除了 `Panuon` 名称），则必须在你程序内的 `关于` 页面或其他 `可见位置` 做出声明。如果你将本开源库（无论是原生还是修改版）单独用于销售盈利， `PanuonOrg` 有权追究法律责任。  
  
另请注意，`Panuon` 是 `上海坂悦计算机网络公司` 持有的商标。当你在为软件产品注册计算机软件著作权时，不应包含本开源项目的任何源代码。

## Panuon.WPFKits.UI 是否有内置彩蛋

无论是过去还是未来，`PanuonOrg` 提供的开源库都不会有隐藏的彩蛋、故意制造破坏等行为。这违背了开源的初衷，行为极其不负责任。
