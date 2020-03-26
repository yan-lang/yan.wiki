报错系统接受其他系统传来的错误，格式化输出到指定的流，或存储到内部数据结构，等待调用。

## 报错格式

- 采用C++风格

```
代码源名称:行号:列号 错误类型: 错误信息
错误代码上下文
指示箭头
提示缺少字符[可选]
...
错误数目提示

例子:
test.c:2:9: error: expected ';' after expression
        print()
               ^
               ;
1 warning and 1 error generated.
```

- Repl的代码源为`stdin`
- 错误类型有三种：
  - error: 导致程序无法运行的错误
  - warning: 不好的写法
  - note: 当出现warning或error时，额外需要指示的地方。如变量重复定义，用note指示上一个定义的位置。

## 接口

```
interface Error
	String getSourceName()
	int getLine()
	int getColumn()
	
	enum Type: error, warning, note
	Type getType()
	
	String getMessage()
	String getSource()
	
	String getHint()  # 提示字符/字符串,箭头下面的
	
	String toString()
```

- 根据`Line`，`Column`还有`Source`我们可以计算出错误所在的上下文
  - 如何呈现上下文由报错系统实现。

## 实现

**报错系统需要处理哪些异常？**

报错系统只负责编译器和解释器中的错误。对于命令行参数解析的错误应有命令行解析工具负责。其中比较特别的一个是输入文件格式的错误。无法读取文件或无法将文件转换成字符串的错误应有参数解析工具抛出。对于其中内容不是源代码的问题，由词法分析器抛出（例如unexpected token）。

可能抛出异常的地方：

1. 词法分析器、语法分析器、语义分析器

理论上不应该抛出异常的地方

1. 中间语言生成器、LLVM IR翻译器

**什么情况下需要报错？**

1. 编译某一阶段出error，停止编译，向解释器或命令行输出错误信息。
2. 编译某一阶段出现warning，继续编译，最后编译完成解释器或命令行输出警告信息。
3. 解释器解释过程中出现runtime error，停止运行，向解释器输出错误信息。

**何时输出，输出到哪里？**

由于错误可以输出到解释器或命令行，为保证代码复用性，报错系统只负责收集错误，不负责输出。当出现错误时，调用者通过报错系统的API来查看当前是否有错误，获取错误列表自行输出。

编译各个阶段都可能产生warning，但warning不影响编译继续进行，因此，报错系统需要保存每个阶段的warning。为减少内存拷贝，我们采用单例模式，整个程序只存在一个报错系统实例，不同阶段共用一个报错系统。

## 报错系统接口

```
interface ErrorCollector
	List<Error> getAllErrors()
	bool hasError()
	void addError(Error error)
```

## 参考

Python:

```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'prin' is not defined

>>> a =
  File "<stdin>", line 1
    a =
       ^
SyntaxError: invalid syntax
```

C++:

```
test.c:2:2: warning: implicit declaration of function 'print' is invalid in C99
      [-Wimplicit-function-declaration]
        print()
        ^
test.c:2:9: error: expected ';' after expression
        print()
               ^
               ;
1 warning and 1 error generated.
```

Swift:

```
error: repl.swift:1:5: error: type annotation missing in pattern
var a
    ^
error: repl.swift:8:1: error: use of unresolved identifier 'b'
b
^
error: repl.swift:3:10: error: cannot convert value of type 'Int' to expected argument type 'Bool'
var a = !09
         ^~
```

