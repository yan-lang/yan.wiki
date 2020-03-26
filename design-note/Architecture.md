## Phase

编译器可能包含多个Phase，每个Phase都是把一种表示转换成另一种表示。

- `Phase<In, Out>`

- 例如，Lexer就是`Phase<String, List<Tokens>>`，比较特别的是最后一个阶段 - 生成二进制文件, 

对每个Phase

1. 要有名字, 一个name, 一个shortName(或者说缩写 abbreviation)
2. 可能有配置 - Config
3. 都有可能出错
4. 输入是否可以序列化？-> inputSerializer 
5. 输出是否可以序列化？



Language，每个language的核心是一个Phase集合，

- 

```
Language
- 
```

