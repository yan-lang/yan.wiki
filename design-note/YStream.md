YStream用于打印某个类的一些成员变量。在Yan项目中主要用于方便打印语法树到XML。

## Annotation

为了简化代码，YStream使用了Java的Annotation特性，并参考了[XStream](https://x-stream.github.io/annotations-tutorial.html)的设计。

YStream总共使用5个Annotation：

1. YStreamAlias
2. YStreamAsAttribute
3. YStreamAsText
4. YStreamCategory
5. YStreamImplicit
6. YStreamProcessable

## 处理流程

对每个Object，

1. 先判断其是否Collection，
   1. 若是，再判断其类型是否是Processable，不是则返回`<object名字>toString()</object名字>`
   2. 若是，则继续
2. 先打印类名或其Alias
3. 遍历每个field，若用category标记则继续，否则跳过
4. 判断是否asAtrribute或AsText，只能有一个，否则抛出异常`YStreamIncompatiableAnnotation`。使用toString作为attribute或text的值。
5. 对于Collection，如果没有Implicit，则是field名字，每一行用collection内容类型的名字。
6. Implicit不nest一级，内容名称使用Implicit的名字。

