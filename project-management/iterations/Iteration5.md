本次迭代整合框架与评测系统，发布一个测试版。

## 时长

- **2020-3-23 周一**: 开始
- **2020-3-30 周日**: 结束

## 工作内容

- [x] 完善ycc文档

**文档**

- [ ] 改进Columns shortcode在手机上的体验（自动换行）
- [ ] 代码块支持复制（暂时放弃）
- [ ] hugo制作更多shortcodes

**发布**

- [x] 发布一个支持Lexer和parser的beta版(0.1.2)

**优化:**

- [ ] 优化命令行帮助长度（现在是80，改成自适应）
- [ ] 优化报错: 现在token type没有转换成string，expect xxx after后面的字符串也不对。
- [ ] 改进现在的LL1 Recursive descent Parser。

> The formal designation for a top-down parser that uses a single lookahead token is LL(1). The ﬁrst L means “read the input from left to right.” The second L means “descend into parse tree children from left to right.”

