本次迭代继续完善编译器框架，主要完善**语法**分析器框架的设计。

## 时长

- **2020-3-16 周一**: 开始
- **2020-3-22 周日**: 结束

## 工作内容

**语法分析器**

- [x] 格式化输出
- [x] 记录位置

**总体**

- [x] 支持更多语法，为后续语义分析提供支持。

**Token util**

- [ ] tokennames长list进行换行
- [x] 处理空白行
- [ ] 支持注释
- [ ] 支持配置包名
- [ ] 自动检测是否有修改
- [x] 支持keywords
- [x] 支持symbol name和description name

**优化:**

- [ ] 优化命令行帮助长度（现在是80，改成自适应）
- [ ] 优化报错: 现在token type没有转换成string，expect xxx after后面的字符串也不对。
- [ ] 改进现在的LL1 Recursive descent Parser。

> The formal designation for a top-down parser that uses a single lookahead token is LL(1). The ﬁrst L means “read the input from left to right.” The second L means “descend into parse tree children from left to right.”

**重构**

- [ ] Language类接口优化
- [ ] Picocli改成使用Programmatic API  ❓
- [ ] ContentAligner 优化 -> More generic's one (TextTable)
- [x] Yan-Lang 文件结构调整

**新功能**

- [ ] 中间结果支持序列化

**Bug**

- [ ] idea run terminal输入括号的时候输出不太对。

**文档**

- [x] 主站更新介绍文档
- [x] 新建一个YCC网站
- [x] 整理YCC，主站，Doc站
- [x] 给YCC添加评论系统

**发布**

- [ ] 发布一个支持Lexer和parser的beta版