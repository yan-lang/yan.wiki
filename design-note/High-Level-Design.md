# 总体设计

总的来说，编译器的主要任务是从一种表示转换到另一种，即从字符代码到二进制代码。在这里，我们规定，我们编译器各个阶段的输入输出如下：

**Java模块**

1. 词法分析器：`CodeSource` ->` List<Token>`，` Code`是对String的二次封装。
2. 语法分析器：`List<Token>` -> `Tree.Program` ，`Tree.Program`为用户定义的语法树的顶层结构。
3. 语义分析器：`Tree.Program` -> `Tree.Program`
4. 中间代码生成器: `Tree.Program` -> `IRCode`
5. 优化器: `IRCode` -> `IRCode`

**C++模块**

1. LLVM IR翻译器: `String` -> `String(LLVM IR)`

## [序列化与反序列化](serialize.md)

Java模块编写的四个阶段，均应该支持序列化与反序列化。该功能用于单独评测某个模块，这种情况通常发生在学生无力编写某个模块，但是想要跳过编写下一个模块的时候。

- `IRCode`的反序列化应该同时支持`Java`和`C++`两种语言。

根据需要，序列化方式可以使用Java原生，或者自定义。例如IRCode因为要支持在C++反序列化，这是，我们只能自定义序列化方法。

**接口**

```
Serializable
	# Nothing, it is Java serializable
	
Serializer<T1, T2>
	# Custom serializable interface
	T2 to(T1 object)
	T1 from(T2 text)
```

## [可打印](formatter.md)

序列化的结果通常是二进制，但是这种格式不适合人类阅读。因此，除了序列化之外，我们还需要实现可打印接口展示中间结果。

**接口**

```
Printable
	String print()
```

## 代码源

虽说字符串`String`以及足够支持词法分析器的正常工作，但是为了更好的服务于报错系统等，封装一个新的类提供更多功能会更好。

例如，报错系统需要源代码来指示错误位置，如果只传递字符串，错误行列，起始，终止位置的话，寻找错误所在行的上下文会比较麻烦。

**接口**

```
Code
	String getSource()
	String getSourceName()
	List<String> getLines()  
	String getLine(int line)
```

## 词法分析器

词法分析器接受一个`Code`，输出是`List<Token>`。

**接口**

一个词法分析器的最基本的功能其实只有一个。

```
Lexer
	Token nextToken()

Token
  int getType()
  String getText()
	int getLine()
	int getColumn()
	int getStartIndex()
	int getStopIndex()
	Code getSource()
```

## 语法分析器

语法分析接受`List<Token>`,然后输出一个语法树。语法树中需要保留位置信息供语义分析使用。因此，这一阶段主要需要考虑的是语法树的定义，以及如何保留位置信息。

### 输出格式

XML格式

```xml
<Program>
  <Statements>
    <VarDef>
      <ID></ID>
      <InitExpr>
      </InitExpr>
    </VarDef>
  </Statements>
</Program>
```

简单格式

```
Program
	
```

## Driver

如何定义语言类？

一个语言应该要有一个词法分析器，语法分析器，多个语义分析阶段，一个中间代码翻译器，多个优化阶段。

Launcher负责解析命令行参数，根据命令行参数，选择启动解释器或编译器，编译器支持编译到特定阶段。解释器本质也是调用编译器的各个模块，同样应该支持输出中间结果。

- 

例如：以下指令编译到语法分析阶段, 输出语法树到文件中。

```
yan test.txt --s parse 
```

## Language

Language类负责抽象一个语言，通过以下方法，可以配置语言支持的模块，如词法分析，语法分析。根据支持的模块，该类自动生成一个命令行参数，用于指示编译到特定模块。

### Interpretable

一个可以解释的语言应该:

- 包含一个解释器执行外部输出的程序，并输出到指定的流中。
- 支持获取解释器的符号表。
- 支持删除符号表中的某个符号。
- 支持设置解释器解释到特定阶段。
- 支持获取支持解释到的阶段。

```java
    Object execute(String statement, PrintWriter out) throws Exception;

//    Map<String, Object> getSymbolTable();
//
//    void removeSymbol(String name);
//
//    List<String> getInterpretableTargets();
//
//    void setTarget();
//
//    String getTarget();

    default String getName() {
        return this.getClass().getSimpleName();
    }

    default String getVersion() {
        return "1.0";
    }

    default String getExtension() {
        return "txt";
    }
```

