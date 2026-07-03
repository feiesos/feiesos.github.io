{{ $dayMatch := findRE "[0-9]+" .File.ContentBaseName -}}
{{ $dayNum := 0 -}}
{{ if gt (len $dayMatch) 0 -}}
    {{ $dayNum = index $dayMatch 0 -}}
{{ end }}
---
title: "Day {{ replaceRE `.*?([0-9]+).*` `$1` .Name }}"
date: {{ .Date }}
draft: false
tags: ["Daily", "Java", "Algorithm", "Development"]
categories: ["learning"]
---

# 学习打卡

---

## ALGORITHM
**Current Focus**: {{ if lt (cast.ToInt $dayNum) 15 }}Arrays/Lists{{ else }}DP/Graphs{{ end }}
### NEW
- [ ] [No. Title - Platform]
    - Details

### REVIEW
- [ ] [No. Title - Platform]
    - Details

---

## JAVA & Embedded Linux & CS BASICS
- [ ] [Concept]
    - Details

---

## DEVELOPMENT
- [ ] [Job]
    - Details

---

## SUMMARY
- **Stats**: Algorithm [0/0] | Dev [0]h | CS [0]h
- **Notes**: 
---