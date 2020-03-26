解释器 = Language Shell (Interpretable) + Repl

- Shell负责执行程序。
- Repl是Shell的命令行界面。

## Tree-Based Interpreter

**输入**：语义分析器输出的语法树。

**输出**：Object。print的时候输出是String，没有print的时候是Symbol，代表语言中的函数，表达式，变量等。

参考Swift：

```
  3> var a = 10
a: Int = 10
  4> var b = 9
b: Int = 9
 11> a+b
$R0: Int = 28
 12> a+b 
$R1: Int = 28
 16> print
$R5: (Any..., String, String) -> () =
```

### 存储结构

- 符号表: 这个是解释器的内存，存储各种符号，如定义的函数，变量，类等。
- 结果栈: 每一次解释器evaluate之后的结果都存放到这个栈中，后续可以通过特定语法引用，如`$R0`引用栈中的第0个元素。

