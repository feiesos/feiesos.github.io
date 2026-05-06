---
title: "Day 2"
date: 2026-05-05T14:33:55+08:00
draft: false
tags: ["Daily", "Java", "Algorithm", "Development"]
categories: ["learning"]
---

# 学习打卡

---

## ALGORITHM
**Current Focus**: Arrays/Lists (定长的滑动窗口)
### NEW
- [x] [1652. 拆炸弹 - Leetcode]*
    - 理解其对循环数组使用的技巧
- [x] [2841. 几乎唯一子数组的最大和 - Leetcode]
    - 对于定长的滑动窗口，先固定好窗口再进行运算，也就是说一般要遵循进、出、算的顺序，否则很可能出错

### REVIEW
- [x] [1297. 子串的最大出现次数 - Leetcode]
    - 用不定长的滑动窗口来解决这个问题，理论上可行，但是实现复杂而且可能超时
    - 实际上这道题可以转换成寻找定长为minSize的出现次数最多的子串，说明如下：
        > 如果一个长度大于minSize的子串出现了t次，那其长度恰好为minSize的子串的出现次数肯定大于等于t。  
        > 那么也就是说出现次数最多的子串肯定在长度为minSize的子串中。

---

## JAVA & CS BASICS
- [ ] [Concept]
    - Details

---

## DEVELOPMENT
- [ ] [Job]
    - Details

---

## SUMMARY
- **Stats**: Algorithm [3/3] | Dev [0]h | CS [0]h
- **Notes**: 
---