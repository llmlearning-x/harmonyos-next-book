# 第二章 JavaScript基础——你的第一门编程语言

> **本章目标**：读完后，你会写出人生中第一段 JavaScript 代码，并在浏览器里看到它真正运行起来。你会理解什么是"变量"、"数据类型"、"条件判断"和"循环"——这些概念在所有编程语言里都是相通的。
>
> **特别说明**：本章讲的是 JavaScript，而不是直接讲 ArkTS。这是因为 JavaScript 是所有 Web 编程的基础，理解了 JS，再学 ArkTS 会轻松很多。它们长得很像，但 JS 更简单、更直观，适合作为入门的第一门语言。

---

## 2.1 什么是 JavaScript？

在第一章里，我说"编程语言就像你和计算机之间的法语"。

JavaScript，就是那门最流行的"法语"之一。

它的应用范围极其广泛：

- 你在网页上看到的任何**交互效果**——点击按钮弹出对话框、页面滚动时动画、输入框自动补全——几乎都是 JavaScript 写的
- 微信小程序、支付宝小程序、抖音小程序，底层都是 JavaScript
- 鸿蒙的 ArkTS，也是基于 TypeScript，而 TypeScript 又是 JavaScript 的扩展

换句话说：**学 JavaScript，等于同时打开了网页开发、小程序开发、和鸿蒙开发这三扇门。**

这就是为什么，这本书不从 ArkTS 开始，而是从 JavaScript 开始——**先把地基打牢，再盖高楼**。

---

### 2.1.1 JavaScript 能做什么？

用一句话概括：**JavaScript 让网页/应用"活"起来。**

具体说来，它可以做到这些事情：

**1. 响应用户操作**

用户点击按钮 → JavaScript 收到"点击事件" → 执行一段代码 → 改变页面内容

举例：你在网页上点"提交"按钮，页面提示"提交成功"——这个提示，就是 JavaScript 控制页面显示出来的。

**2. 操作页面内容**

JavaScript 可以读取页面上任何一个元素（文字、图片、按钮），也可以修改它们。

举例：用户输入用户名，JavaScript 读取这个输入，生成一句"你好，张三！"——这个动态生成的内容，也是 JavaScript 的功劳。

**3. 和服务器通信**

JavaScript 可以发送网络请求，获取新数据，刷新页面某一部分，而不需要刷新整个页面。

举例：微博的"下拉刷新"、微信朋友圈的"上滑加载更多"——这些不需要刷新页面的数据加载，都是 JavaScript 在背后默默工作。

**4. 实现动画和视觉效果**

淡入淡出、滑入滑出、跟着鼠标转——这些动效，都是 JavaScript 配合 CSS 实现的。

**5. 游戏开发**

你可能听说过一些网页小游戏，比如"2048"、"神庙逃亡"的网页版——这些游戏的核心逻辑，也是 JavaScript。

---

### 2.1.2 JavaScript 运行环境：浏览器就是你的"编译器"

在其他编程语言里，你要先安装一个"编译器"或"解释器"，才能运行代码。

但在 JavaScript 这里，你不需要额外安装任何东西——**你的浏览器（Chrome、Edge、Safari）本身就是 JavaScript 的运行环境**。

这意味着：

- 只要有一台电脑，有一个浏览器，你就能立刻开始写 JavaScript
- 不需要配置任何开发环境
- 不需要购买任何服务器
- 代码写完，按一个键就能看到效果

这也是为什么很多编程入门课，都选择从 JavaScript 开始——**门槛最低，立刻有反馈**。

---

### 2.1.3 小王的第一行代码

回到小王的故事。

小王在第一章末尾，决定学编程。他打开电脑，下载了 Chrome 浏览器，准备开始。

但他不知道从哪里下手——"代码到底写在哪里？运行按钮在哪里？"

我来告诉他，也告诉你：

> **Step 1**：打开 Chrome 浏览器
>
> **Step 2**：在任意页面，按键盘上的 **F12**（或者 Mac 上按 **Command + Option + I**）
>
> **Step 3**：在弹出的开发者工具里，点击顶部的 **Console**（控制台）标签
>
> **Step 4**：在底部的输入框里，输入：`alert("Hello, World!")`
>
> **Step 5**：按回车键

你看到了什么？

一个弹窗，对不对？"Hello, World!"。

**恭喜你——你已经写出了人生中第一行 JavaScript 代码。**

这句话看起来简单，但它背后发生的事情，和你做一个完整的 App，本质上是一样的：**你输入了一段代码，计算机理解并执行了它，然后给了你一个结果。**

这就是编程的全部逻辑。

---

## 2.2 变量——给数据起名字

好，现在我们正式开始学 JavaScript。

第一个要学的概念，是**变量**。

---

### 2.2.1 什么是变量？

在第一章里，我打过一个比方：**变量就像一个有名字的盒子。**

现在把这个比喻说得更具体一点：

```javascript
// 这行代码的意思是："创建一个叫 age 的盒子，往里面放数字 18"
let age = 18;
```

解释一下：

- `let` 是 JavaScript 的关键字，意思是"声明一个变量"（就像告诉计算机"我要起一个名字了"）
- `age` 是这个变量的名字（盒子上的标签）
- `=` 是赋值符号，意思是"把右边的值放进左边的变量里"
- `18` 是具体的数值（盒子里的东西）
- `;` 是语句结束符，每一行代码写完都要加

整行连起来读，就是：**"声明一个变量，名字叫 age，把 18 放进去"**

---

### 2.2.2 变量能存什么？——数据类型

一个"盒子"（变量），可以存放不同类型的"东西"。

JavaScript 里最常用的数据类型，有这么几种：

| 数据类型 | 说明 | 示例 |
|---------|------|------|
| **数字（Number）** | 整数和小数 | `18`、`3.14`、`-5` |
| **字符串（String）** | 一段文字，用引号包起来 | `"Hello"`、`'你好'` |
| **布尔值（Boolean）** | 表示"真"或"假" | `true`、`false` |
| **数组（Array）** | 一组数据的列表 | `[1, 2, 3]` |
| **对象（Object）** | 一组有名字的数据 | `{name: "小王", age: 22}` |

逐个来认识：

**数字**

```javascript
let score = 95;        // 整数
let price = 19.9;      // 小数
let temperature = -5;  // 负数
```

在 Console 里试一下：

```javascript
> let score = 95;
> score + 5
100
```

**字符串**

字符串就是一段文字，必须用引号包起来（单引号或双引号都行）。

```javascript
let name = "小王";
let greeting = '你好！';
let motto = "学编程，不难！";
```

字符串可以用 `+` 号拼接：

```javascript
> "你好，" + "小王"
"你好，小王"
```

**布尔值**

布尔值只有两个：`true`（真）和 `false`（假）。

```javascript
let isStudent = true;
let isLoggedIn = false;
```

布尔值通常用于**条件判断**（下一节会详细讲）。

**数组**

数组，就是一组数据的"列表"。用方括号 `[]` 表示，成员之间用逗号分隔。

```javascript
let fruits = ["苹果", "香蕉", "橙子"];
let numbers = [1, 2, 3, 4, 5];
```

访问数组中的某个成员，用"索引"（从 0 开始数）：

```javascript
> fruits[0]
"苹果"
> fruits[1]
"香蕉"
> fruits[2]
"橙子"
```

> 小贴士：为什么从 0 开始数？因为这是计算机的惯例。第一台计算机诞生的时候，工程师们决定从 0 开始数——这个传统延续了 70 年。

**对象**

对象，是一组**有名字的数据**。用花括号 `{}` 表示，每个成员是一个"键值对"（key-value）。

```javascript
let student = {
    name: "小王",
    age: 22,
    major: "计算机",
    isPassed: true
};
```

访问对象的某个属性，用点号 `.` 或者方括号 `[]`：

```javascript
> student.name
"小王"
> student["age"]
22
```

---

### 2.2.3 let vs const vs var——三种声明方式

JavaScript 里声明变量，有三种方式：`let`、`const`、`var`。

| 关键字 | 特点 | 什么时候用 |
|-------|------|-----------|
| `let` | 可以重新赋值 | 当变量的值会变化时 |
| `const` | 不能重新赋值（常量） | 当变量的值确定不变时 |
| `var` | 旧语法，已不推荐 | 不要用 |

**什么时候用 let？**

```javascript
let count = 0;
count = count + 1;  // count 现在是 1
count = count + 1;  // count 现在是 2
// let 允许修改，所以用 let
```

**什么时候用 const？**

```javascript
const PI = 3.14159;       // 圆周率不会变，用 const
const SITE_NAME = "鸿蒙学院";  // 网站名字不会变，用 const
```

> **建议**：养成习惯，**优先用 `const`**；只有当你确定这个变量的值需要变化时，才用 `let`。这样做的好处是：代码更容易理解——当你看到 `const`，就知道这个值不会变，不需要追踪它在哪里被修改。

---

### 2.2.4 张姐的服装店——用变量做一个简单的计算

把变量的概念，放到一个真实的场景里理解。

张姐的服装店，这个月进了两批货：

- 第一批：进了 50 件衣服，进价每件 80 元
- 第二批：进了 30 件衣服，进价每件 120 元

张姐想知道：两批货总共花了多少钱？

用 JavaScript 来算：

```javascript
// 第一批货
const batch1Count = 50;
const batch1Price = 80;

// 第二批货
const batch2Count = 30;
const batch2Price = 120;

// 计算总花费
const totalCost = batch1Count * batch1Price + batch2Count * batch2Price;

// 输出结果
console.log("总花费：" + totalCost + " 元");
```

运行结果：

```
总花费：7600 元
```

> **console.log** 是什么？它是 JavaScript 里最常用的"输出语句"——把内容打印到控制台上，方便查看。Chrome 的 Console 面板里，你能看到这段输出。

这就是变量最基础的用途：**存储数据，然后对数据做计算。**

---

## 2.3 运算符——让数据运算起来

学会了声明变量，接下来要学的是：**怎么对变量做运算？**

---

### 2.3.1 算术运算符

JavaScript 的算术运算符，和数学里的一模一样：

| 运算符 | 含义 | 示例 |
|-------|------|------|
| `+` | 加 | `5 + 3` → `8` |
| `-` | 减 | `10 - 4` → `6` |
| `*` | 乘 | `3 * 6` → `18` |
| `/` | 除 | `15 / 3` → `5` |
| `%` | 取余（除法后的余数） | `17 % 5` → `2` |
| `**` | 幂（乘方） | `2 ** 3` → `8` |

注意：`*` 是乘号，`/` 是除号，不要和数学里的 × 和 ÷ 混淆。

**进阶用法——复合赋值**

```javascript
let count = 10;
count = count + 5;  // count 现在是 15
count += 5;         // 和上面等价，简写形式
count -= 3;         // count = count - 3，现在 count 是 12
count *= 2;         // count = count * 2，现在 count 是 24
```

**自增/自减**

```javascript
let n = 5;
n++;     // n = n + 1，n 现在是 6
n--;     // n = n - 1，n 现在是 5
```

---

### 2.3.2 比较运算符——判断大小和相等

比较运算符，用于比较两个值，返回一个布尔值（`true` 或 `false`）。

| 运算符 | 含义 | 示例 | 结果 |
|-------|------|------|------|
| `===` | 严格相等 | `5 === 5` | `true` |
| `!==` | 严格不相等 | `5 !== 3` | `true` |
| `>` | 大于 | `8 > 5` | `true` |
| `<` | 小于 | `3 < 7` | `true` |
| `>=` | 大于等于 | `5 >= 5` | `true` |
| `<=` | 小于等于 | `4 <= 9` | `true` |

> **重要提醒**：JavaScript 里表示"相等"，要用 `===`（三个等号），而不是 `=`（一个等号）。`=` 是赋值，`===` 才是比较是否相等。这是初学者最容易犯的错误之一。

一个常见的 bug：

```javascript
// ❌ 错误：把 == 写成了 =
if (score = 60) {
    console.log("及格了！");
}
// 上面的代码永远不会报错，因为 = 的意思是"赋值"而不是"判断"，
// 所以 score 被赋值为 60，然后 if 判断 60 是真值，永远执行括号里的代码。

// ✅ 正确：用 === 或 ==
if (score === 60) {
    console.log("及格了！");
}
```

---

### 2.3.3 逻辑运算符——组合多个条件

逻辑运算符，用于组合多个条件判断。

| 运算符 | 含义 | 说明 |
|-------|------|------|
| `&&` | 并且（AND） | 两个条件都为 true，结果才为 true |
| `||` | 或者（OR） | 任一条件为 true，结果就为 true |
| `!` | 取反（NOT） | true 变 false，false 变 true |

**&& 并且**

```javascript
const age = 20;
const hasTicket = true;

// AND：两个条件都要满足
if (age >= 18 && hasTicket) {
    console.log("可以入场");
} else {
    console.log("不符合入场条件");
}
```

**|| 或者**

```javascript
const isVIP = false;
const isMember = true;

// OR：任一条件满足就行
if (isVIP || isMember) {
    console.log("享受折扣");
} else {
    console.log("原价购买");
}
```

**! 取反**

```javascript
const isLoggedIn = false;

if (!isLoggedIn) {
    console.log("请先登录");
}
```

---

## 2.4 条件判断——让程序做选择

变量和运算符，是编程的"材料"；条件判断，是编程的"岔路口"——**让程序在不同情况下，走不同的路**。

---

### 2.4.1 if 语句——最基础的条件判断

`if` 语句的结构是：如果……那么……

```javascript
if (条件) {
    // 条件为 true 时，执行这里的代码
}
```

举例：张姐想知道，如果一批货卖了 100 件，每件 150 元，能不能赚钱。

```javascript
const cost = 80;    // 进价
const price = 150;  // 售价
const sold = 100;   // 卖了 100 件

const revenue = sold * price;    // 收入
const expense = sold * cost;    // 成本
const profit = revenue - expense;  // 利润

if (profit > 0) {
    console.log("赚钱了！利润是 " + profit + " 元");
}
```

运行结果：`赚钱了！利润是 7000 元`

---

### 2.4.2 if-else——两条路

有时候，你希望"如果条件满足，走这条路；不满足，走另一条路"。

这时用 `if-else`：

```javascript
if (条件) {
    // 条件为 true 时执行
} else {
    // 条件为 false 时执行
}
```

举例：张姐想知道，这笔生意是赚钱还是亏本。

```javascript
const profit = -500;  // 假设亏了 500 元

if (profit > 0) {
    console.log("赚钱了！");
} else {
    console.log("亏本了……");
}
```

运行结果：`亏本了……`

---

### 2.4.3 if-else if-else——多条路

如果情况不止两种，有三种、四种甚至更多——用 `else if`：

```javascript
if (条件1) {
    // 条件1 为 true 时执行
} else if (条件2) {
    // 条件1 为 false，但条件2 为 true 时执行
} else if (条件3) {
    // 条件1、2 都为 false，但条件3 为 true 时执行
} else {
    // 所有条件都不满足时执行
}
```

举例：根据利润的多少，给出不同的评价：

```javascript
const profit = 3000;

if (profit > 10000) {
    console.log("生意兴隆！");
} else if (profit > 5000) {
    console.log("不错的业绩！");
} else if (profit > 0) {
    console.log("小赚一笔，继续加油！");
} else {
    console.log("亏损了，分析一下原因吧。");
}
```

运行结果：`小赚一笔，继续加油！`

---

### 2.4.4 三元运算符——简短的 if-else

如果 if-else 的两个分支都很简单，可以用**三元运算符**来简化：

```javascript
// 语法：条件 ? 值1 : 值2
// 意思是：如果条件为 true，取值1；否则取值2

const score = 75;
const result = score >= 60 ? "及格" : "不及格";
console.log(result);
```

等价于：

```javascript
const score = 75;
let result;
if (score >= 60) {
    result = "及格";
} else {
    result = "不及格";
}
console.log(result);
```

---

### 2.4.5 switch 语句——多分支的另一种写法

如果你的条件是对同一个变量做多个值的比较，可以用 `switch` 语句让代码更清晰：

```javascript
const day = "星期一";

switch (day) {
    case "星期一":
        console.log("新的一周开始了！");
        break;
    case "星期五":
        console.log("快周末了！");
        break;
    case "星期六":
    case "星期日":
        console.log("休息日，好好放松！");
        break;
    default:
        console.log("普通的工作日");
}
```

运行结果：`新的一周开始了！`

> **注意**：`break` 语句很重要！如果忘记写 `break`，代码会"穿透"到下一个 `case`，可能产生意外的结果。

---

## 2.5 循环——让程序重复做事情

条件判断让程序有了"选择"的能力，循环则让程序有了"重复"的能力。

**循环**，就是让程序一遍又一遍地执行同一段代码，直到满足某个条件才停下来。

---

### 2.5.1 for 循环——知道要循环多少次

当你知道需要循环多少次的时候，用 `for` 循环。

语法：

```javascript
for (初始值; 条件; 每次循环后做什么) {
    // 循环体：每次循环都会执行这里的代码
}
```

用一个具体的例子来理解：

**场景**：小王要背 10 个单词，他想打印出"单词 1"、"单词 2"……"单词 10"。

```javascript
for (let i = 1; i <= 10; i++) {
    console.log("单词 " + i);
}
```

输出：

```
单词 1
单词 2
单词 3
单词 4
单词 5
单词 6
单词 7
单词 8
单词 9
单词 10
```

逐行解释：

- `let i = 1`：初始化一个计数器 `i`，从 1 开始
- `i <= 10`：只要 `i` 小于等于 10，就继续循环
- `i++`：每次循环结束后，把 `i` 加 1（等价于 `i = i + 1`）
- 循环体里的代码 `console.log("单词 " + i)`：打印当前是第几个单词

---

### 2.5.2 while 循环——不知道要循环多少次

有时候，你不知道要循环多少次——只要条件满足，就一直循环下去。

语法：

```javascript
while (条件) {
    // 循环体
}
```

举例：张姐想知道：每天卖 5 件衣服，100 件库存能卖多少天？

```javascript
let stock = 100;
let day = 0;

while (stock > 0) {
    stock = stock - 5;  // 每天卖 5 件
    day++;              // 天数加 1
}

console.log("能卖 " + day + " 天");
```

输出：`能卖 20 天`

> **重要警告**：`while` 循环一定要确保条件**最终会变成 false**，否则会陷入"死循环"——程序永远停不下来。

避免死循环的检查清单：

1. 循环体里有没有**改变条件判断的变量**？
2. 这个变量是不是**最终会**让条件变为 false？

如果循环体里没有任何改变条件变量的代码，就要小心了。

---

### 2.5.3 for...of 循环——遍历数组

如果你有一个数组，想把里面的每个元素都访问一遍，可以用 `for...of` 循环：

```javascript
const fruits = ["苹果", "香蕉", "橙子", "葡萄"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

输出：

```
苹果
香蕉
橙子
葡萄
```

这个循环的意思是：**对于 fruits 数组里的每一个水果（fruit），执行一次循环体。**

相比传统的 `for` 循环（`for (let i = 0; i < fruits.length; i++)`），`for...of` 更简洁、更不容易出错。

---

### 2.5.4 break 和 continue——控制循环的走向

有两个关键字，可以更精细地控制循环的行为：

| 关键字 | 作用 |
|-------|------|
| `break` | 立即跳出整个循环 |
| `continue` | 跳过本次循环，进入下一次循环 |

**break 的例子**：找第一个及格的分数，找到就停止

```javascript
const scores = [45, 78, 92, 60, 55];

for (let score of scores) {
    if (score >= 60) {
        console.log("找到了第一个及格的分数：" + score);
        break;  // 停止循环，不再继续找
    }
}
```

输出：`找到了第一个及格的分数：78`

**continue 的例子**：打印 1 到 10，但跳过偶数

```javascript
for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
        continue;  // 跳过偶数，继续下一次循环
    }
    console.log(i);
}
```

输出：1, 3, 5, 7, 9（所有奇数）

---

## 2.6 函数——把代码打包成可复用的块

写代码的时候，经常会遇到这样的情况：

> 有一段代码，我要用很多次，但每次只是数据不同，逻辑是一样的。

比如，打印"你好，张三"、"你好，李四"、"你好，王五"——逻辑完全一样，只是名字不同。

这时候，你需要**函数**。

---

### 2.6.1 什么是函数？

**函数**，就是一段**有名字的、可以反复调用**的代码。

你定义一次函数，然后可以在任何地方反复调用它——就像一台豆浆机：你把黄豆和水放进去，按下按钮，它就给你豆浆；你不需要每次都重新组装一台机器。

---

### 2.6.2 函数的定义和调用

**定义函数**（在 JavaScript 里，也叫"声明函数"）：

```javascript
function sayHello(name) {
    console.log("你好，" + name + "！");
}
```

解释：

- `function`：关键字，表示"我要定义一个函数了"
- `sayHello`：函数的名字（你可以随便起，但要符合命名规范）
- `(name)`：圆括号里的 `name`，叫**参数**——这是函数的"输入"
- `{ console.log("你好，" + name + "！"); }`：函数体，里面是函数的具体逻辑

**调用函数**（把函数用起来）：

```javascript
sayHello("张三");
sayHello("李四");
sayHello("王五");
```

输出：

```
你好，张三！
你好，李四！
你好，王五！
```

---

### 2.6.3 带返回值的函数

上面的 `sayHello` 函数，只是"做了一件事"（打印一句话）。

但有时候，你希望函数"返回一个结果"，让调用者继续用这个结果做其他事情。

这时用 `return` 语句：

```javascript
function add(a, b) {
    return a + b;
}

const result = add(3, 5);
console.log("3 + 5 = " + result);
```

输出：`3 + 5 = 8`

解释：

- `function add(a, b)`：定义一个叫 `add` 的函数，有两个参数 `a` 和 `b`
- `return a + b`：把 `a + b` 的结果**返回**给调用者
- `const result = add(3, 5)`：调用 `add` 函数，把返回值存进 `result` 变量

---

### 2.6.4 小美的时间计算器——用函数做一个实用工具

小美（产品经理，上班族）想知道：她在公司工作了多久？

```javascript
// 定义一个函数：计算工作了多少个月
function calcWorkMonths(hireYear, hireMonth, currentYear, currentMonth) {
    const totalMonths = (currentYear - hireYear) * 12 + (currentMonth - hireMonth);
    return totalMonths;
}

// 假设小美 2022 年 3 月入职，现在是 2026 年 5 月
const months = calcWorkMonths(2022, 3, 2026, 5);
console.log("小美已经工作了 " + months + " 个月");
```

输出：`小美已经工作了 50 个月`

如果小美想知道折算成多少年：

```javascript
function calcWorkYears(hireYear, hireMonth, currentYear, currentMonth) {
    const totalMonths = (currentYear - hireYear) * 12 + (currentMonth - hireMonth);
    const years = totalMonths / 12;
    return years.toFixed(1);  // 保留一位小数
}

const years = calcWorkYears(2022, 3, 2026, 5);
console.log("约 " + years + " 年");
```

输出：`约 4.2 年`

---

### 2.6.5 函数表达式——把函数赋值给变量

除了用 `function` 关键字声明函数，JavaScript 还允许你把函数赋值给一个变量：

```javascript
const multiply = function(a, b) {
    return a * b;
};

console.log(multiply(3, 7));
```

输出：`21`

这种写法叫**函数表达式**——把一个函数（匿名函数）赋值给一个变量。

---

### 2.6.6 箭头函数——更简洁的函数写法

ES6（JavaScript 的一次重要更新）引入了**箭头函数**，让函数的写法更简洁：

```javascript
// 传统写法
const add = function(a, b) {
    return a + b;
};

// 箭头函数写法
const add = (a, b) => {
    return a + b;
};

// 箭头函数+简写：如果函数体只有一行 return，可以省略 {} 和 return
const add = (a, b) => a + b;
```

这三种写法，效果完全一样。第三种最简洁，本书后续章节会经常用到。

---

### 2.6.7 函数的默认参数

给函数参数设置默认值，让调用更灵活：

```javascript
function greet(name = "朋友") {
    console.log("你好，" + name + "！");
}

greet("张三");  // 输出：你好，张三！
greet();        // 输出：你好，朋友！
```

---

## 2.7 动手实践——做一个简单的交互页面

学完上面的内容，你已经掌握了 JavaScript 最核心的概念：

- ✅ 变量和数据类型
- ✅ 运算符
- ✅ 条件判断
- ✅ 循环
- ✅ 函数

现在，我们把这些知识串起来，**用 JavaScript + HTML + CSS 做一个真正能在浏览器里运行的交互页面**。

---

### 2.7.1 什么是 HTML 和 CSS？

在动手之前，先花一分钟了解两个"帮手"：

- **HTML**：描述页面的结构——有哪些标题、哪些段落、哪些按钮
- **CSS**：控制页面的外观——字体大小、颜色、背景、布局

JavaScript 负责**行为**——用户点击按钮后发生什么。

三者分工：

| 技术 | 负责什么 |
|------|---------|
| HTML | "页面有什么"——标题、段落、按钮、图片 |
| CSS | "长什么样"——颜色、字体、大小、布局 |
| JavaScript | "做什么"——点击、输入、计算、改变内容 |

---

### 2.7.2 任务：小美的"今日心情"记录器

小美想在每天下班前，记录一下今天的心情是好、一般、还是不好。

她想要一个简单的网页：三个按钮（😊好、😐一般、😢不好），点哪个，就在下面显示"今天心情：好/一般/不好"。

**Step 1：创建 HTML 文件**

打开任意文件夹，新建一个文件，命名为 `mood.html`，写入以下内容：

```html
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <title>今日心情记录器</title>
    <style>
        body {
            font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
            text-align: center;
            padding-top: 100px;
            background-color: #f5f5f5;
        }
        h1 {
            color: #333;
        }
        .buttons {
            margin-top: 30px;
        }
        button {
            padding: 15px 30px;
            font-size: 18px;
            margin: 0 10px;
            cursor: pointer;
            border: none;
            border-radius: 8px;
            transition: transform 0.2s;
        }
        button:hover {
            transform: scale(1.05);
        }
        .good { background-color: #4CAF50; color: white; }
        .normal { background-color: #FFC107; color: #333; }
        .bad { background-color: #F44336; color: white; }
        #result {
            margin-top: 40px;
            font-size: 24px;
            color: #555;
            min-height: 40px;
        }
    </style>
</head>
<body>
    <h1>今日心情记录器</h1>
    <div class="buttons">
        <button class="good" onclick="recordMood('好 😊')">好 😊</button>
        <button class="normal" onclick="recordMood('一般 😐')">一般 😐</button>
        <button class="bad" onclick="recordMood('不好 😢')">不好 😢</button>
    </div>
    <div id="result"></div>

    <script>
        // 这个函数负责记录心情并显示
        function recordMood(mood) {
            // 把心情显示在页面上
            document.getElementById("result").innerText = "今天心情：" + mood;
        }
    </script>
</body>
</html>
```

**Step 2：用浏览器打开**

双击 `mood.html`，用 Chrome 或任何浏览器打开它。

你会看到一个页面：三个按钮，分别写着"好 😊"、"一般 😐"、"不好 😢"。

**Step 3：点击按钮**

点任何一个按钮，下面的区域就会显示"今天心情：好 😊"（或相应的表情）。

**成功了！**

你刚刚完成了一个完整的"HTML + CSS + JavaScript"小项目。

---

### 2.7.3 代码解析——每一步发生了什么？

解析 `mood.html` 里最重要的部分：

**HTML 部分（结构）**

```html
<button class="good" onclick="recordMood('好 😊')">好 😊</button>
<div id="result"></div>
```

- `<button>` 定义了一个按钮
- `onclick="recordMood('好 😊')"` 意思是：**当用户点击这个按钮时，执行 `recordMood` 函数，并把 `'好 😊'` 作为参数传进去**
- `<div id="result">` 是一个空白的容器，`id="result"` 是它的"名字"，JavaScript 可以通过这个名字找到它

**JavaScript 部分（行为）**

```javascript
function recordMood(mood) {
    document.getElementById("result").innerText = "今天心情：" + mood;
}
```

逐行解析：

1. `document.getElementById("result")`：找到页面上 `id="result"` 的那个元素（就是那个空白区域）
2. `.innerText = ...`：把找到的元素里的文字，改成等号右边的内容
3. `"今天心情：" + mood`：把"今天心情："和传入的心情拼在一起

---

### 2.7.4 升级挑战

学有余力的话，可以尝试以下升级：

**升级 1：显示当前日期**

在记录心情的同时，显示"今天是 2026年5月8日"。

提示：用 `new Date().toLocaleDateString()` 可以获取当前日期。

**升级 2：记录历史**

点击按钮后，不要覆盖之前的结果，而是把结果添加到列表里（显示"今天心情：好 😊"、"昨天心情：一般 😐"……）。

提示：用数组存储多个记录，用 `for` 循环展示。

**升级 3：不同的按钮样式**

当用户点击"好 😊"按钮时，把整个页面的背景色变成淡绿色；点"不好 😢"时变成淡红色。

提示：修改 `document.body.style.backgroundColor`。

---

## 2.8 本章成果

第二章结束了。回顾一下，这一章你学到了什么：

### 核心知识点

| 概念 | 你现在能做什么 |
|------|----------------|
| **变量** | 声明变量，存储数字、字符串、数组、对象 |
| **数据类型** | 区分数字、字符串、布尔值、数组、对象 |
| **运算符** | 做算术运算、比较大小、组合多个条件 |
| **条件判断** | 用 if/else/switch，让程序在不同情况下走不同的路 |
| **循环** | 用 for/while，让程序重复执行一段代码 |
| **函数** | 把代码打包成可复用的块，带参数和返回值 |
| **DOM 操作** | 用 JavaScript 修改页面内容 |

### 动手成果

- ✅ 在 Chrome Console 里运行了第一行 JavaScript 代码
- ✅ 用变量、运算符、条件判断做了一个服装店利润计算器
- ✅ 用循环做了一个背单词工具
- ✅ 用函数封装了一个"工作时间计算器"
- ✅ **亲手做了一个"今日心情记录器"网页应用**

---

### 能赚钱吗？

**当然能。**

这一章学的知识，是所有前端开发（包括小程序、网页、App界面）的基础。

具体来说：

1. **数据存储和计算能力** → 任何工具类 App（计算器、记账、BMI计算）都需要
2. **用户交互** → 任何需要用户输入和反馈的 App 都需要
3. **函数封装能力** → 代码质量的体现，让你的代码更易维护、更易扩展

更重要的是：**你已经有了一个可以展示的作品**——心情记录器网页。

把它放到 GitHub Pages 上，你就拥有了一个可以发给任何人的链接，证明"我会写代码了"。

---

### 下一章预告

第三章「TypeScript入门——更安全的JavaScript」，我们会学习 TypeScript——JavaScript 的"升级版"，它增加了类型检查，让代码更不容易出错，也更符合大型项目的工程规范。

准备好了吗？

---

> **小贴士**：如果你在学习过程中遇到了任何问题，不要犹豫，把错误信息复制到搜索引擎里。Stack Overflow、CSDN、掘金——这些社区有海量的问答，你遇到的绝大多数问题，都已经有人问过、有人回答过了。

---

*第2章完*
