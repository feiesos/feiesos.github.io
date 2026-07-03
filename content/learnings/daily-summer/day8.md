
---
title: "Day 8"
date: 2026-05-22T12:57:36+08:00
draft: false
tags: ["Daily", "Java", "Algorithm", "Development"]
categories: ["learning"]
---

# 学习打卡

---

## ALGORITHM
**Current Focus**: Arrays/Lists
### NEW
- [ ] [No. Title - Platform]
    - Details

### REVIEW
- [ ] [No. Title - Platform]
    - Details

---

## JAVA & Embedded Linux & CS BASICS
### C语言程序编译过程
1. 预处理
通过使用`gcc -E test.c -o test.i`命令预处理test.c文件，发现：
- 头文件内容被直接加入
- 注释被去掉了
- 使用宏定义的语句被直接替换
- 条件编译语句消失，其内语句被执行（如果符合编译条件）
2. 编译
`gcc -S test.i -o test.s`将产生汇编文件test.s(.asm)  
编译阶段的任务是**将预处理后的C源代码，经过一系列分析、优化，最终翻译成等价的汇编代码**，简单来说就是：
- 期间进行词法、语法和语义分析
- 可能优化代码
- 把预处理后的代码编译成汇编
3. 汇编
`gcc -c test.s -o test.o`命令将test.c汇编代码逐条翻译成二进制机器指令，并生成可重定位目标文件test.o(.obj)
4. 链接
链接分为**静态链接**和**动态链接**，  
静态链接直接了当，把库文件和test.o直接拼在一起，生成文件体积较大，但具有独立性；  
动态链接只记录需要哪些共享库，运行时再由系统加载，生成文件体积小  
`gcc test.o -o test`命令将test.o文件与库文件链接后生成的test可直接执行  
gcc默认不采用静态链接，可以加`-static`参数使用静态链接

---

## DEVELOPMENT
- [ ] [Job]
    - Details

---

## SUMMARY
- **Stats**: Algorithm [0/0] | Dev [0]h | CS [0]h
- **Notes**: 
---