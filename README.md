# Go 并发编程

**Concurrency in Go**

中文译注 · Katherine Cox-Buday · O'Reilly Media, 2017 · 第一版

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/Concurrency-in-Go-Chinese/) · [完整目录](https://juanniaoxx-books.github.io/Concurrency-in-Go-Chinese/contents/) · [术语表](https://juanniaoxx-books.github.io/Concurrency-in-Go-Chinese/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/Concurrency-in-Go-Chinese)

> 从竞争条件、通道与并发模式，到 context、限流与工作窃取调度。

## 导读

《Concurrency in Go》把并发当成一门需要建模的工程：先解释竞争条件、原子性与死锁，再以 CSP 的视角比较共享内存和消息传递，随后用 goroutine、sync 包、channel 与 select 搭建基础构件。

后半本从约束、流水线、扇出扇入、context 等模式进入生产问题：错误传播、超时取消、心跳、请求副本、限流与 goroutine 自愈；最后钻进 Go 运行时，解释 M:N 调度与工作窃取。

**适合读者**：已经会写 Go、希望把并发写对写清楚的开发者；准备系统设计或 Go 方向面试的读者。

**阅读建议**

- 第 1–2 章先建立问题意识：并发与并行的区别、CSP 与 Go 的取舍。
- 第 3–4 章是工具与模式手册：sync、channel、select、流水线、扇出扇入、context。
- 第 5–6 章进入规模与运行时：错误、超时、心跳、限流、自愈、工作窃取。

## 内容概览

正文 6 章，分为 3 卷；省略原书前言、附录 A、索引与版权页。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第一卷 | 概念与建模 | 第 1–2 章 | 2 |
| 第二卷 | 原语与模式 | 第 3–4 章 | 2 |
| 第三卷 | 规模与运行时 | 第 5–6 章 | 2 |

<details>
<summary>展开完整章目（6 篇）</summary>

**第一卷　概念与建模**

- 第 1 章　并发导论
- 第 2 章　为代码建模：通信顺序进程

**第二卷　原语与模式**

- 第 3 章　Go 的并发基础构件
- 第 4 章　Go 并发模式

**第三卷　规模与运行时**

- 第 5 章　大规模并发
- 第 6 章　goroutine 与 Go 运行时

</details>

## 译本特色

- 三卷各两章：概念与建模、原语与模式、规模与运行时。
- 原书 20 幅正文示意图全部保留并重新裁切；代码、示例输出与表格按原位置整理。
- PDF 中的无编号示意图与代码圈号均显式还原，脚注与引文完整保留。
- 原书印刷页码引用改为章节名，适合网页连续阅读。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/Concurrency-in-Go-Chinese/glossary/)收录 153 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | [操作系统：三个简单部分](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · [Linux/UNIX 系统编程接口](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · [C++ 模板：完整指南](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · [C++ 并发编程实战](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| Go 语言与并发 | **Go 并发编程** · [Go 语言圣经](https://juanniaoxx-books.github.io/Go-Programming-Language-Chinese/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · [破解编程面试：189 道编程题与解答](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |
| 编译与语言 | [编译器设计](https://juanniaoxx-books.github.io/Engineering-a-Compiler-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 Katherine Cox-Buday 与 O'Reilly Media, 2017 所有，请勿用于商业用途。
