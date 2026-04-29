# TypeScript 学习路线与资料汇总

> 从 JavaScript 基础到 TypeScript 进阶的完整学习路径，包含 GitHub 高星开源教程（中英文）。

---

## 目录

- [阶段一：JavaScript ES6+ 基础](#阶段一javascript-es6-基础)
- [阶段二：TypeScript 入门](#阶段二typescript-入门)
- [阶段三：实战巩固](#阶段三实战巩固)
- [阶段四：进阶提升](#阶段四进阶提升)
- [推荐学习顺序](#推荐学习顺序)

---

## 阶段一：JavaScript ES6+ 基础

> 学 TypeScript 之前不需要精通 JS 的所有内容，重点掌握 ES6 核心语法：
> 箭头函数、解构赋值、模板字符串、Promise/async-await、模块系统（import/export）。

### 中文资源

| 仓库 | Stars | 说明 |
|------|-------|------|
| [ruanyf/es6tutorial](https://github.com/ruanyf/es6tutorial) | ~22k | 阮一峰《ECMAScript 6 入门》，中文 ES6 教程的事实标准，内容全面权威 |
| [BaffinLee/javascript-tutorial-cn](https://github.com/BaffinLee/javascript-tutorial-cn) | - | 《现代 JavaScript 教程》中文翻译，从基础到高级循序渐进 |
| [ten-ltw/JavaScript-The-Definitive-Guide-7th-zh](https://github.com/ten-ltw/JavaScript-The-Definitive-Guide-7th-zh) | - | 《JavaScript 权威指南》第七版中英对照，适合查阅参考 |

### 英文资源

| 仓库 | Stars | 说明 |
|------|-------|------|
| [Asabeneh/30-Days-Of-JavaScript](https://github.com/Asabeneh/30-Days-Of-JavaScript) | ~43k | 30 天 JS 挑战，每天一个主题，结构清晰，适合自学打卡 |
| [jonasschmedtmann/complete-javascript-course](https://github.com/jonasschmedtmann/complete-javascript-course) | ~17k | Udemy 最热门 JS 课程配套代码与项目 |
| [ericdouglas/ES6-Learning](https://github.com/ericdouglas/ES6-Learning) | ~4.6k | ES6 学习资源聚合列表，文章、视频、书籍一站式索引 |
| [micromata/awesome-javascript-learning](https://github.com/micromata/awesome-javascript-learning) | ~5k | 精选 JS 学习资源，质量优先而非数量 |
| [wesbos/es6.io](https://github.com/wesbos/es6.io) | ~2k | Wes Bos 的 ES6 for Everyone 课程配套文件 |

### 重点学习章节（阮一峰 ES6 入门）

不需要全读，优先掌握以下章节即可启动 TypeScript 学习：

1. **let 和 const** — 块级作用域变量声明
2. **解构赋值** — 数组与对象的解构
3. **箭头函数** — 简洁语法与 this 绑定
4. **模板字符串** — 反引号与插值表达式
5. **Promise** — 异步编程基础
6. **async/await** — 更优雅的异步写法
7. **Module** — import/export 模块化

---

## 阶段二：TypeScript 入门

> 核心目标：理解类型系统的基本概念，能在项目中使用 TS 编写日常代码。

### 中文资源

| 仓库 | Stars | 说明 |
|------|-------|------|
| [xcatliu/typescript-tutorial](https://github.com/xcatliu/typescript-tutorial) | ~10k | 《TypeScript 入门教程》，从 JS 程序员角度出发，循序渐进，**强烈推荐第一本** |
| [zhongsp/TypeScript](https://github.com/zhongsp/TypeScript) | ~4k | TypeScript 官方手册中文翻译，紧跟官方更新 |
| [jkchao/typescript-book-chinese](https://github.com/jkchao/typescript-book-chinese) | ~6.5k | 《TypeScript Deep Dive》中文翻译版 |
| [gibbok/typescript-book（中文版）](https://github.com/gibbok/typescript-book/blob/main/README-zh_CN.md) | ~8k | 《简洁的 TypeScript 之书》，有完整中文 README |
| [oyyd/typescript-handbook-zh](https://github.com/oyyd/typescript-handbook-zh) | ~94 | TypeScript 官方手册中文版，GitBook 格式 |

### 英文资源

| 仓库 | Stars | 说明 |
|------|-------|------|
| [total-typescript/beginners-typescript-tutorial](https://github.com/total-typescript/beginners-typescript-tutorial) | ~8k | Matt Pocock 交互式入门教程，clone 到本地边做边学 |
| [basarat/typescript-book](https://github.com/basarat/typescript-book) | ~20k | 《TypeScript Deep Dive》原版，社区公认最佳免费 TS 书 |
| [gibbok/typescript-book](https://github.com/gibbok/typescript-book) | ~8k | 《The Concise TypeScript Book》，简洁高效 |
| [TypeStrong/learn-typescript](https://github.com/TypeStrong/learn-typescript) | ~700 | 完整的 TypeScript 入门工作坊，适合动手练习 |
| [panaverse/learn-typescript](https://github.com/panaverse/learn-typescript) | - | 循序渐进学 TS，从基础到高级逐步深入 |

### 入门阶段学习要点

按顺序掌握以下概念：

1. **基础类型** — `string`, `number`, `boolean`, `array`, `object`
2. **接口与类型别名** — `interface` vs `type` 的区别与使用场景
3. **函数类型** — 参数类型、返回值类型、可选参数、默认参数
4. **联合类型与字面量类型** — `string | number`, `"success" | "error"`
5. **类型收窄** — `typeof`, `in`, 类型守卫
6. **泛型基础** — `Array<T>`, 自定义泛型函数与接口

---
## 阶段三：实战巩固

> 用 TypeScript 写一个真实项目，在实践中遇到问题、解决问题，是最高效的学习方式。

### 推荐练手项目

| 方向 | 项目建议 | 技术栈 |
|------|---------|--------|
| CLI 工具 | 文件批量重命名工具 / Todo 命令行应用 | Node.js + TypeScript |
| REST API | 博客后端 / 用户管理系统 | Express/Fastify + TypeScript |
| 前端应用 | Todo App / 天气查询应用 | React/Vue + TypeScript |
| 全栈项目 | 记账本 / 短链接服务 | Next.js / Nuxt + TypeScript |

### 实战参考仓库

| 仓库 | Stars | 说明 |
|------|-------|------|
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | ~100k | 官方仓库，遇到语言问题的终极参考 |
| [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) | ~49k | 学习如何为 JS 库编写类型定义 |
| [CodelyTV/awesome-typescript-examples](https://github.com/CodelyTV/awesome-typescript-examples) | - | 实战示例集，展示 TS 语言特性的最佳实践 |
| [brookshi/awesome-typescript-projects](https://github.com/brookshi/awesome-typescript-projects) | - | TS 开源项目合集（IDE、框架、库、工具） |

### 实战阶段学习要点

- `tsconfig.json` 配置与常用选项
- 第三方库的类型声明（`@types/*`）
- 模块解析与路径别名
- 类型断言与类型守卫的实际应用
- 错误处理中的类型设计

---

## 阶段四：进阶提升

> 当基础用法熟练后，深入类型系统的高级特性，提升类型编程能力。

### 进阶资源

| 仓库 | Stars | 说明 |
|------|-------|------|
| [type-challenges/type-challenges](https://github.com/type-challenges/type-challenges) | ~45k | 类型体操挑战集，从 easy 到 extreme 分级，**进阶必刷** |
| [total-typescript/advanced-patterns-workshop](https://github.com/orgs/total-typescript/repositories) | - | Total TypeScript 进阶模式工作坊 |
| [lauris/awesome-typescript](https://github.com/lauris/awesome-typescript) | ~4k | 社区驱动的 TS 资源精选列表，持续更新 |

### 进阶学习要点

1. **高级泛型** — 条件类型（`T extends U ? X : Y`）、映射类型、`infer` 关键字
2. **工具类型** — `Partial`, `Required`, `Pick`, `Omit`, `Record` 等内置工具类型
3. **模板字面量类型** — 字符串级别的类型操作
4. **声明文件编写** — 为无类型的 JS 库编写 `.d.ts`
5. **工程化实践** — 严格模式、monorepo 类型共享、类型测试

---

## 推荐学习顺序

```
阶段一（2 周）
  阮一峰 ES6 入门 → 重点章节速读
  30-Days-Of-JavaScript → 选做巩固练习
        ↓
阶段二（2-3 周）
  xcatliu TypeScript 入门教程 → 系统学习，中文友好
  total-typescript beginners tutorial → clone 到本地动手练
  basarat TypeScript Deep Dive → 遇到疑问时深入查阅
        ↓
阶段三（3-4 周）
  选一个练手项目 → 用 TS 从零搭建
  遇到问题查官方手册 + DefinitelyTyped
        ↓
阶段四（持续）
  type-challenges → 从 easy 开始刷题
  Total TypeScript 进阶课程 → 高级模式与技巧
```

---

## 学习建议

1. **不要试图一次学完所有类型特性**。TS 的类型系统是图灵完备的，深度几乎无限，但日常开发只需要一个子集。
2. **遇到类型报错时**，先读错误信息最后一行（通常是最具体的），再往上看上下文。
3. **`any` 不是敌人**，学习初期适当使用没问题，后续再逐步收紧类型约束。
4. **边做项目边学**比纯看教程效率高得多，建议阶段二结束后尽快进入实战。
5. **type-challenges 先别急着刷**，等阶段二结束后从 easy 开始，否则容易劝退。

---

> 最后更新：2026-04-29
