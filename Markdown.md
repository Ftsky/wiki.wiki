# 基础语法  
## 1 标题语法  
# Heading level 1  
## Heading level 2  
### Heading level 3  

## 2 段落语法  
I really like using Markdown.  

I think I'll use it to format all of my documents from now on.
## 3 换行语法  
This is first line.  
This is the second line.<br>
And this is the third line.  
## 4 强调语法  
### 4.1 加粗  
I just love **bold text**.  
I just love __bold text__.  
Love**is**bold.  
### 4.2 斜体  
Italicized text is the *cat's meow*.  
Italicized text is the _cat's meow_.  
A*cat*meow.  
### 4.3 加粗+斜体  
This text is ***really important***.  
This text is ___really important___.  
This text is __*really important*__.  
This text is **_really important_**.  
This text is really***very***important.  
## 5 引用语法  
> Dorothy followed her through many of the beautiful rooms in her castle.  
>
>> The witch bade her clean the pots and kerrles and sweep the floor and keep the fire fed with wood.

> #### The quarterly results look great!  
>
> - Revemie was off the chart.  
> - Profits were higher than ever.  
>
> *Everything* is going according to **plan**.  
## 6 列表语法
### 6.1 有序列表
1. First item  
2. Second item  
3. Third item  
4. Forth item  
### 6.2 二级有序列表
1. First item  
2. Second item  
3. Third item  
    1. Idented item  
    2. Idented item  
        > I need to add another paragraph below the second list item.  
4. Forth item  
### 6.3 无序列表
- First item  
- Second item  
- Third item  
- Forth item  

+ First item  
+ Second item  
+ Third item  
+ Forth item  

* First item  
* Second item  
* Third item  

        <html>
          <head>
            <title>Test</title>
          </head>

* Forth item  
### 6.4 有序列表+代码
1.  Open the file.
2.  Find the following code block on line 21:

        <html>
          <head>
            <title>Test</title>
          </head>

3.  Update the title to match the name of your website.
### 6.5 有序列表+图片
1.  Open the file containing the Linux mascot.
2.  Marvel at its beauty.

    ![Tux, the Linux mascot](./tux.png)

3.  Close the file.
### 6.6 有序列表+无序列表
1. First item
2. Second item
3. Third item
    - Indented item
    - Indented item
4. Fourth item
## 7 代码语法
### 7.1 单词或短语为代码
At the command prompt, type `nano`.  
### 7.2 转义反引号
``Use `code` in your Markdown file.``  
### 7.3 代码块  
    <html>
      <head>
        <title>Test</title>
      </head>
## 8 分割线语法
First

***

Second

---

Third

___

Forth
## 9 链接语法
### 9.1 链接
这是一个链接[Markdown语法](https://markdown.com.cn)。  
这是一个链接[Markdown语法](https://markdown.com.cn "最好的markdown教程")。  
### 9.2 网址和Email地址
<https://markdown.com.cn>  
<tengfei.cao@anlogic.com>  
### 9.3 带格式化的链接
I love supporting the **[EFF](https://eff.org)**.  
This is the *[Markdown Guide](https://www.markdownguide.org)*.  
See the section on [`code`](#code).  
### 9.4 引用类型链接
[hobbit-hole][1]  
[hobbit-hole][2]  
[hobbit-hole][3]  
[hobbit-hole][4]  
[hobbit-hole][5]  
[hobbit-hole][6]  
[hobbit-hole][7]  

[1]: https://en.wikipedia.org/wiki/Hobbit#Lifestyle  
[2]: https://en.wikipedia.org/wiki/Hobbit#Lifestyle "Hobbit lifestyles2"  
[3]: https://en.wikipedia.org/wiki/Hobbit#Lifestyle 'Hobbit lifestyles3'  
[4]: https://en.wikipedia.org/wiki/Hobbit#Lifestyle (Hobbit lifestyles4)  
[5]: <https://en.wikipedia.org/wiki/Hobbit#Lifestyle> "Hobbit lifestyles5"  
[6]: <https://en.wikipedia.org/wiki/Hobbit#Lifestyle> 'Hobbit lifestyles6'  
[7]: <https://en.wikipedia.org/wiki/Hobbit#Lifestyle> (Hobbit lifestyles7)  
## 10 图片语法
![图片alt](./tux.png "小企鹅")  
[![图片alt](./tux.png "小企鹅")](https://markdown.com.cn)
## 11 转义字符语法
### 11.1 可作转义的字符
反斜杠字符`\`对字符进行转义  
`\ 反斜杠`  
`` ` 单反引号``  
`* 星号`  
`_ 下划线`  
`{} 花括号`  
`[] 方括号`  
`() 小括号`  
`# 井号`  
`+ 加号`  
`- 减号`  
`. 点`  
`! 叹号`  
`| 管道`  
### 11.2 特殊字符自动转义
HTML文件中两个需要特殊处理的字符`<`和`&`，否则会被转换为`&lt;`和`&amp;`  
Markdown只在非HTML实体中进行转换  
AT&T  
&copy;  
4 < 5  
当前测试的和语法不太一样，没有自动转换，只在组成特殊符号的时候转换了  
## 12 内嵌HTML标签
### 12.1 行级内联标签
This **word** is bold. This <em>word</em> is italic.  
### 12.2 区块标签
This is a regular paragraph.  

<table>
  <tr>
    <td>Foo</td>
  </tr>
</table>

This is another regular paragraph.  
# 基础语法结束  

---

# 扩展语法开始  