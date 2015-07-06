什么是 HTML？

HTML 是用来描述网页的一种语言。
•HTML 指的是超文本标记语言 (Hyper Text Markup Language)
•HTML 不是一种编程语言，而是一种标记语言 (markup language)
•标记语言是一套标记标签 (markup tag)
•HTML 使用标记标签来描述网页





HTML 标签

HTML 标记标签通常被称为 HTML 标签 (HTML tag)。
•HTML 标签是由尖括号包围的关键词，比如 <html>
•HTML 标签通常是成对出现的，比如 <b> 和 </b>
•标签对中的第一个标签是开始标签，第二个标签是结束标签
•开始和结束标签也被称为开放标签和闭合标签


例子解释
•<html> 与 </html> 之间的文本描述网页
•<body> 与 </body> 之间的文本是可见的页面内容
•<h1> 与 </h1> 之间的文本被显示为标题
•<p> 与 </p> 之间的文本被显示为段落





常用的 HTML 标签:




1.HTML 标题

HTML 标题（Heading）是通过 <h1> - <h6> 等标签进行定义的。

实例
<h1>This is a heading</h1>
<h2>This is a heading</h2>
<h3>This is a heading</h3>





注释：浏览器会自动地在标题的前后添加空行。

注释：默认情况下，HTML 会自动地在块级元素前后添加一个额外的空行，比如段落、标题元素前后。




应该将 h1 用作主标题（最重要的），其后是 h2（次重要的），再其次是 h3，以此类推。


HTML 水平线

<hr /> 标签在 HTML 页面中创建水平线。hr 元素可用于分隔内容。



HTML 注释
可以将注释插入 HTML 代码中，这样可以提高其可读性，使代码更易被人理解。浏览器会忽略注释，也不会显示它们。

注释是这样写的：

实例
<!-- This is a comment -->


2.HTML 段落

HTML 段落是通过 <p> 标签进行定义的。

实例
<p>This is a paragraph.</p>
<p>This is another paragraph.</p>





浏览器会自动地在段落的前后添加空行。（<p> 是块级元素）

提示：使用空的段落标记 <p></p> 去插入一个空行是个坏习惯。用 <br /> 标签代替它！（但是不要用 <br /> 标签去创建列表。不要着急，您将在稍后的篇幅学习到 HTML 列表。）

<pre>



这是
 预格式文本。
 它保留了      空格
 和换行。
</pre>
3.HTML 链接




HTML 链接是通过 <a> 标签进行定义的。







实例
<a href="http://www.w3school.com.cn">This is a link</a>


注释：在 href 属性中指定链接的地址。


我们通过使用 <a> 标签在 HTML 中创建链接。

有两种使用 <a> 标签的方式：
1.通过使用 href 属性 - 创建指向另一个文档的链接
2.通过使用 name 属性 - 创建文档内的书签





HTML 链接 - target 属性

使用 Target 属性，你可以定义被链接的文档在何处显示。

下面的这行会在新窗口打开文档：
<a href="http://www.w3school.com.cn/" target="_blank">Visit W3School!</a>






首先，我们在 HTML 文档中对锚进行命名（创建一个书签）：
<a name="tips">基本的注意事项 - 有用的提示</a>


然后，我们在同一个文档中创建指向该锚的链接：
<a href="#tips">有用的提示</a>


您也可以在其他页面中创建指向该锚的链接：
<a href="http://www.w3school.com.cn/html/html_links.asp#tips">有用的提示</a>


在上面的代码中，我们将 # 符号和锚名称添加到 URL 的末端，就可以直接链接到 tips 这个命名锚了。











4.HTML 图像

HTML 图像是通过 <img> 标签进行定义的。

实例
<img src="w3school.jpg" width="104" height="142" />



图像标签（<img>）和源属性（Src）src 指 "source"。源属性的值是图像的 URL 地址。





替换文本属性（Alt）

alt 属性用来为图像定义一串预备的可替换的文本。替换文本属性的值是用户定义的。
<img src="boat.gif" alt="Big Boat">





背景图片本例演示如何向 HTML 页面添加背景图片。<body background="/i/eg_background.jpg">

5.HTML 表格

表格

表格由 <table> 标签来定义。每个表格均有若干行（由 <tr> 标签定义），每行被分割为若干单元格（由 <td> 标签定义）。字母 td 指表格数据（table data），即数据单元格的内容。数据单元格可以包含文本、图片、列表、段落、表单、水平线、表格等等。

表格的表头

表格的表头使用 <th> 标签进行定义。

大多数浏览器会把表头显示为粗体居中的文本：
<table border="1">
<tr>
<th>Heading</th>
<th>Another Heading</th>


表格和边框属性

如果不定义边框属性，表格将不显示边框。有时这很有用，但是大多数时候，我们希望显示边框。

使用边框属性来显示一个带有边框的表格：
<table border="1">


HTML 元素




HTML 文档是由 HTML 元素定义的。





HTML 元素

HTML 元素指的是从开始标签（start tag）到结束标签（end tag）的所有代码。


开始标签

元素内容

结束标签

<p> This is a paragraph </p> 
<a href="default.htm" > This is a link </a> 
<br />     




注释：开始标签常被称为开放标签（opening tag），结束标签常称为闭合标签（closing tag）。





空的 HTML 元素

没有内容的 HTML 元素被称为空元素。空元素是在开始标签中关闭的。

<br> 就是没有关闭标签的空元素（<br> 标签定义换行）。

在 XHTML、XML 以及未来版本的 HTML 中，所有元素都必须被关闭。

在开始标签中添加斜杠，比如 <br />，是关闭空元素的正确方法，HTML、XHTML 和 XML 都接受这种方式。

即使 <br> 在所有浏览器中都是有效的，但使用 <br /> 其实是更长远的保障。




HTML 参考手册

http://www.w3school.com.cn/tags/index.asp






标签

描述

<html> 定义 HTML 文档。 
<body> 定义文档的主体。 
<h1> to <h6> 定义 HTML 标题 
<hr> 定义水平线。 
<!--> 定义注释。
 


标签

描述

<p> 定义段落。 
<br /> 插入单个折行（换行）。 








HTML 属性

HTML 标签可以拥有属性。属性提供了有关 HTML 元素的更多的信息。

属性总是以名称/值对的形式出现，比如：name="value"。

属性总是在 HTML 元素的开始标签中规定。


始终为属性值加引号




属性值应该始终被包括在引号内。双引号是最常用的，不过使用单引号也没有问题。




<p>一打有 <del>二十</del> <ins>十二</ins> 件。</p>      // del  ins

 

文本格式化标签


<b> 定义粗体文本。 
<big> 定义大号字。 
<em> 定义着重文字。 
<i> 定义斜体字。 
<small> 定义小号字。 
<strong> 定义加重语气。 
<sub> 定义下标字。 
<sup> 定义上标字。 
<ins> 定义插入字。 
<del> 定义删除字。 


“计算机输出”标签


标签

描述

<code> 定义计算机代码。 
<kbd> 定义键盘码。 
<samp> 定义计算机代码样本。 
<tt> 定义打字机代码。 
<var> 定义变量。 
<pre> 定义预格式文本。 
<listing> 不赞成使用。使用 <pre> 代替。 
<plaintext> 不赞成使用。使用 <pre> 代替。 
<xmp> 不赞成使用。使用 <pre> 代替。 


“计算机输出”标签


标签

描述

<code> 定义计算机代码。 
<kbd> 定义键盘码。 
<samp> 定义计算机代码样本。 
<tt> 定义打字机代码。 
<var> 定义变量。 
<pre> 定义预格式文本。 
<listing> 不赞成使用。使用 <pre> 代替。 
<plaintext> 不赞成使用。使用 <pre> 代替。 
<xmp> 不赞成使用。使用 <pre> 代替。 



通过使用 HTML4.0，所有的格式化代码均可移出 HTML 文档，然后移入一个独立的样式表。


<html>

 <head>
 <style type="text/css">
 h1 {color: red}
 p {color: blue}
 </style>
 </head>

 <body>
 <h1>header 1</h1>
 <p>A paragraph.</p>
 </body>

 </html>
 
header 1

A paragraph.
 





<style> 定义样式定义。 
<link> 定义资源引用。 
<div> 定义文档中的节或区域（块级）。 
<span> 定义文档中的行内的小块或区域。 
<font> 规定文本的字体、字体尺寸、字体颜色。不赞成使用。请使用样式。 
<basefont> 定义基准字体。不赞成使用。请使用样式。 
<center> 对文本进行水平居中。不赞成使用。请使用样式。 




