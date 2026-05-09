# 第9章 ArkTS语法基础——HarmonyOS的编程语言

> 本章学习目标：系统掌握ArkTS语言的基础语法。学完本章后，你能熟练使用ArkTS声明变量、编写函数、实现条件判断和循环，并能运用ArkTS完成一个计算器的完整逻辑实现。

## 9.1 ArkTS是什么

### 9.1.1 从TypeScript到ArkTS

在学习ArkTS之前，我们需要先理解它和TypeScript的关系。

**ArkTS = TypeScript的扩展 + HarmonyOS特有能力**

```
编程语言演进图
    │
    ├── JavaScript（JS）
    │       ├── 网页脚本语言
    │       └── 类型松散，容易出错
    │
    ├── TypeScript（TS）
    │       ├── JavaScript的超集
    │       ├── 添加了类型系统
    │       └── 更安全，更易维护
    │
    └── ArkTS
            ├── TypeScript的扩展
            ├── HarmonyOS应用开发语言
            ├── 支持声明式UI语法
            └── 只能在HarmonyOS生态使用
```

### 9.1.2 为什么要学ArkTS

**ArkTS的三大优势**：

| 优势 | 说明 | 对开发者的好处 |
|------|------|----------------|
| **类型安全** | 编译时检查类型错误 | 减少运行时bug |
| **声明式UI** | UI即代码，所见即所得 | 开发效率高 |
| **生态统一** | 一次学习，多端使用 | 学习成本低 |

**ArkTS vs 其他语言**：

| 特性 | ArkTS | Java/Kotlin | Swift/Objective-C |
|------|-------|--------------|-------------------|
| 学习曲线 | 低 | 中 | 中 |
| 开发效率 | 高 | 中 | 中 |
| 跨平台 | HarmonyOS全场景 | Android | iOS |
| 类型系统 | 静态类型 | 静态类型 | 静态类型 |
| 声明式UI | 原生支持 | 需学Compose/SwiftUI | 需学SwiftUI |

### 9.1.3 ArkTS的"Hello World"

让我们从最简单的例子开始：

```typescript
// HelloWorld.ets
@Entry
@Component
struct HelloWorld {
  @State message: string = 'Hello, HarmonyOS!'

  build() {
    Column() {
      Text(this.message)
        .fontSize(30)
        .fontColor(Color.Blue)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}
```

**代码解析**：

- `@Entry`：标记这是页面入口
- `@Component`：声明这是一个组件
- `struct HelloWorld`：定义名为HelloWorld的组件
- `@State message`：声明一个响应式状态变量
- `build()`：定义组件的UI结构（这是ArkTS的灵魂）

## 9.2 变量与数据类型

### 9.2.1 变量声明

ArkTS使用`let`和`const`声明变量：

**基本语法**：

```typescript
// 使用let声明变量（可重新赋值）
let name: string = '张三'
name = '李四'  // ✅ 正确

// 使用const声明常量（不可重新赋值）
const PI: number = 3.14159
PI = 3.14     // ❌ 错误！常量不能重新赋值
```

**变量命名规则**：

| 规则 | 正确示例 | 错误示例 |
|------|----------|----------|
| 以字母或下划线开头 | `name`, `_private` | `1stPlace` |
| 不能使用保留字 | `myClass` | `class`, `function` |
| 区分大小写 | `Name` ≠ `name` | - |
| 建议使用驼峰命名 | `userName`, `isActive` | `user_name` |

**类型注解**：

```typescript
// 显式类型注解
let age: number = 25           // 数字类型
let name: string = 'Alice'     // 字符串类型
let isStudent: boolean = true // 布尔类型

// 类型推断（编译器自动判断）
let score = 95    // 自动推断为number
let title = 'MVP' // 自动推断为string
```

### 9.2.2 基础数据类型

ArkTS的基础数据类型包括：

**数字类型（number）**：

```typescript
// 整数
let intNumber: number = 42
let hexNumber: number = 0xFF     // 十六进制：255
let binaryNumber: number = 0b1010 // 二进制：10

// 浮点数
let floatNumber: number = 3.14
let scientificNumber: number = 1.5e8 // 科学计数法：150000000

// 特殊值
let infinity: number = Infinity    // 正无穷
let negInfinity: number = -Infinity // 负无穷
let notANumber: number = NaN       // 非数字
```

**字符串类型（string）**：

```typescript
// 基本用法
let greeting: string = '你好'
let name: string = "小明"
let template: string = `欢迎 ${name}！` // 模板字符串

// 字符串操作
let str: string = 'Hello'
console.log(str.length)       // 5 - 长度
console.log(str.toUpperCase()) // HELLO - 转大写
console.log(str.toLowerCase()) // hello - 转小写
console.log(str.substring(0, 2)) // He - 截取
console.log(str.indexOf('e'))   // 1 - 查找位置

// 字符串模板
let user = '小明'
let age = 18
let bio = `我叫${user}，今年${age}岁`
console.log(bio) // 我叫小明，今年18岁
```

**布尔类型（boolean）**：

```typescript
let isActive: boolean = true
let isFinished: boolean = false

// 常见用法
let hasPermission: boolean = user.role === 'admin'
let isValid: boolean = input.length > 0 && input.includes('@')
```

**Undefined和Null**：

```typescript
// undefined：变量声明但未赋值
let uninitialized: string | undefined
console.log(uninitialized) // undefined

// null：明确表示"无值"
let emptyValue: string | null = null

// 联合类型
let data: string | null = fetchData()
if (data !== null) {
  console.log(data.length) // 安全访问
}
```

### 9.2.3 高级数据类型

**数组类型（Array）**：

```typescript
// 声明方式一：Array<类型>
let numbers: Array<number> = [1, 2, 3, 4, 5]

// 声明方式二：类型[]
let names: string[] = ['Alice', 'Bob', 'Charlie']

// 声明方式三：空数组需要指定类型
let emptyArray: number[] = []

// 数组操作
let arr: number[] = [1, 2, 3]

// 添加元素
arr.push(4)           // [1, 2, 3, 4]
arr.unshift(0)        // [0, 1, 2, 3, 4]

// 删除元素
arr.pop()             // 删除最后一个：[0, 1, 2, 3]
arr.shift()           // 删除第一个：[1, 2, 3]

// 遍历数组
arr.forEach((item, index) => {
  console.log(`索引${index}: ${item}`)
})

// 查找元素
let found = arr.find(item => item > 2)  // 3
let index = arr.indexOf(2)               // 1

// 筛选和映射
let filtered = arr.filter(item => item > 1) // [2, 3]
let doubled = arr.map(item => item * 2)     // [2, 4, 6]
```

**元组类型（Tuple）**：

```typescript
// 元组：固定长度、固定类型的数组
let person: [string, number, boolean] = ['张三', 25, true]

// 访问元素
console.log(person[0]) // 张三
console.log(person[1]) // 25
console.log(person[2]) // true

// 解构赋值
let [name, age, isStudent] = person
console.log(name) // 张三

// 可选元素
let optionalTuple: [string, number?]
optionalTuple = ['测试']
optionalTuple = ['测试', 123]
```

**枚举类型（enum）**：

```typescript
// 数字枚举
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right  // 3
}
console.log(Direction.Up)   // 0
console.log(Direction[0])   // "Up"

// 字符串枚举
enum Status {
  Pending = 'PENDING',
  Active = 'ACTIVE',
  Completed = 'COMPLETED'
}
console.log(Status.Pending) // "PENDING"

// 常量枚举
const enum Colors {
  Red = '#FF0000',
  Green = '#00FF00',
  Blue = '#0000FF'
}
```

**对象类型（Object）**：

```typescript
// 声明对象类型
interface User {
  name: string
  age: number
  email?: string  // 可选属性
  readonly id: number // 只读属性
}

// 创建对象
let user: User = {
  name: '张三',
  age: 25,
  id: 1
}

// 访问属性
console.log(user.name)  // 张三
console.log(user.email) // undefined（未定义）

// 只读属性不能修改
user.id = 2  // ❌ 错误！
```

**联合类型（Union Type）**：

```typescript
// 多个类型之一
let id: string | number
id = '123'   // ✅
id = 123     // ✅

// 类型守卫
function processId(id: string | number) {
  if (typeof id === 'string') {
    // 在这里id是string类型
    console.log(id.toUpperCase())
  } else {
    // 在这里id是number类型
    console.log(id.toFixed(2))
  }
}
```

**类型别名（Type Alias）**：

```typescript
// 给复杂类型起别名
type ID = string | number
type Point = { x: number, y: number }
type Callback = (data: string) => void

// 使用别名
let userId: ID = 'abc123'
let origin: Point = { x: 0, y: 0 }
let handler: Callback = (data) => console.log(data)
```

## 9.3 函数

### 9.3.1 函数基础

函数是组织代码的基本单元：

**函数声明**：

```typescript
// 基本语法
function greet(name: string): string {
  return `你好，${name}！`
}
console.log(greet('小明')) // 你好，小明！

// 无返回值函数
function logMessage(message: string): void {
  console.log(message)
}

// 无参数函数
function getCurrentTime(): string {
  return new Date().toLocaleTimeString()
}
```

**函数表达式**：

```typescript
// 函数表达式
const add = function(a: number, b: number): number {
  return a + b
}
console.log(add(1, 2)) // 3

// 箭头函数（更简洁）
const multiply = (a: number, b: number): number => a * b
console.log(multiply(3, 4)) // 12

// 无参数箭头函数
const getRandom = (): number => Math.random()

// 单个参数的箭头函数（可省略括号）
const double = (x: number): number => x * 2
```

### 9.3.2 函数参数详解

**默认参数**：

```typescript
// 参数默认值
function greet(name: string = '游客', greeting: string = '你好'): string {
  return `${greeting}，${name}！`
}

console.log(greet())              // 你好，游客！
console.log(greet('小明'))        // 你好，小明！
console.log(greet('小红', '早上好')) // 早上好，小红！
```

**可选参数**：

```typescript
// 可选参数（必须放在必需参数后面）
function createUser(name: string, age?: number, city?: string): string {
  let info = `姓名：${name}`
  if (age !== undefined) {
    info += `，年龄：${age}`
  }
  if (city !== undefined) {
    info += `，城市：${city}`
  }
  return info
}

console.log(createUser('张三'))                    // 姓名：张三
console.log(createUser('李四', 25))               // 姓名：李四，年龄：25
console.log(createUser('王五', 30, '北京'))        // 姓名：王五，年龄：30，城市：北京
```

**剩余参数**：

```typescript
// 剩余参数（收集多余参数为数组）
function sum(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0)
}

console.log(sum(1, 2, 3))          // 6
console.log(sum(1, 2, 3, 4, 5))    // 15

// 与固定参数组合
function greetAll(greeting: string, ...names: string[]): string {
  return `${greeting}，${names.join('和')}！`
}

console.log(greetAll('早上好', '小明', '小红', '小华'))
// 早上好，小明和小红和小华！
```

### 9.3.3 函数类型

**作为参数传递**：

```typescript
// 定义一个函数类型
type Operation = (a: number, b: number) => number

// 使用函数类型
function calculate(a: number, b: number, op: Operation): number {
  return op(a, b)
}

// 传入具体函数
const add = (x: number, y: number) => x + y
const multiply = (x: number, y: number) => x * y

console.log(calculate(10, 5, add))      // 15
console.log(calculate(10, 5, multiply)) // 50

// 直接传入箭头函数
console.log(calculate(10, 5, (x, y) => x - y)) // 5
console.log(calculate(10, 5, (x, y) => x / y)) // 2
```

**作为返回值**：

```typescript
// 返回函数的函数
function createMultiplier(factor: number): (x: number) => number {
  return (x: number): number => x * factor
}

const double = createMultiplier(2)
const triple = createMultiplier(3)

console.log(double(5))  // 10
console.log(triple(5))  // 15
console.log(createMultiplier(4)(5)) // 20
```

### 9.3.4 泛型函数

泛型让函数可以处理多种类型：

**基本泛型**：

```typescript
// 泛型函数
function identity<T>(arg: T): T {
  return arg
}

console.log(identity<string>('hello')) // hello
console.log(identity<number>(42))      // 42
console.log(identity(true))            // true（类型推断）

// 泛型约束
interface HasLength {
  length: number
}

function logLength<T extends HasLength>(arg: T): number {
  return arg.length
}

console.log(logLength('hello'))    // 5
console.log(logLength([1, 2, 3]))  // 3
console.log(logLength({length: 10, value: 'test'})) // 10
// logLength(123)  // ❌ 错误！数字没有length属性
```

**多个类型参数**：

```typescript
// 多个泛型参数
function pair<K, V>(key: K, value: V): [K, V] {
  return [key, value]
}

const pair1 = pair('name', '张三')
const pair2 = pair('age', 25)
const pair3 = pair(true, [1, 2, 3])

// 类型推断
console.log(pair1[0]) // name（string）
console.log(pair1[1]) // 张三（string）
```

**泛型与数组**：

```typescript
// 泛型处理数组
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0]
}

function lastElement<T>(arr: T[]): T | undefined {
  return arr[arr.length - 1]
}

function reverseArray<T>(arr: T[]): T[] {
  return [...arr].reverse()
}

const nums = [1, 2, 3, 4, 5]
const strs = ['a', 'b', 'c']

console.log(firstElement(nums))      // 1
console.log(lastElement(strs))       // c
console.log(reverseArray(nums))      // [5, 4, 3, 2, 1]
```

## 9.4 条件判断

### 9.4.1 if-else语句

**基本语法**：

```typescript
let score = 85

if (score >= 90) {
  console.log('优秀')
} else if (score >= 70) {
  console.log('良好')
} else if (score >= 60) {
  console.log('及格')
} else {
  console.log('不及格')
}
```

**三元运算符**：

```typescript
// 语法：条件 ? 值1 : 值2
let grade = score >= 60 ? '及格' : '不及格'

// 嵌套三元运算符（谨慎使用）
let level = score >= 90 ? 'A' : score >= 80 ? 'B' : score >= 60 ? 'C' : 'D'

// 实际应用
let statusText = isOnline ? '在线' : '离线'
let buttonText = isLoading ? '加载中...' : '点击提交'
let welcomeMessage = isLoggedIn ? `欢迎，${userName}` : '请登录'
```

### 9.4.2 switch语句

**基本语法**：

```typescript
let day = new Date().getDay()

switch (day) {
  case 0:
    console.log('星期日')
    break
  case 1:
    console.log('星期一')
    break
  case 2:
    console.log('星期二')
    break
  case 3:
    console.log('星期三')
    break
  case 4:
    console.log('星期四')
    break
  case 5:
    console.log('星期五')
    break
  case 6:
    console.log('星期六')
    break
  default:
    console.log('未知')
}
```

**合并多个case**：

```typescript
let fruit = '苹果'

switch (fruit) {
  case '苹果':
  case '香蕉':
  case '橙子':
    console.log('这是水果')
    break
  case '白菜':
  case '萝卜':
    console.log('这是蔬菜')
    break
  default:
    console.log('未知类型')
}
```

### 9.4.3 逻辑运算符

**与、或、非**：

```typescript
let age = 25
let hasTicket = true

// && 逻辑与（两者都为true才为true）
if (age >= 18 && hasTicket) {
  console.log('允许入场')
}

// || 逻辑或（至少一个为true就为true）
if (age < 18 || !hasTicket) {
  console.log('不允许入场')
}

// ! 逻辑非
if (!hasTicket) {
  console.log('需要购票')
}
```

**短路求值**：

```typescript
// && 短路：左边为false时，右边不执行
let isValid = false
let result = isValid && someFunction() // someFunction不会执行

// || 短路：左边为true时，右边不执行
let isOnline = true
let status = isOnline || getOfflineData() // getOfflineData不会执行

// 实际应用：安全访问嵌套属性
let user = { profile: { name: '张三' } }
let displayName = user && user.profile && user.profile.name || '匿名用户'
```

## 9.5 循环

### 9.5.1 for循环

**基本for循环**：

```typescript
// 传统for循环
for (let i = 0; i < 5; i++) {
  console.log(`循环第 ${i + 1} 次`)
}

// 遍历数组
let fruits = ['苹果', '香蕉', '橙子']
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i])
}
```

**for...of循环（遍历数组元素）**：

```typescript
let fruits = ['苹果', '香蕉', '橙子']

// 遍历元素
for (let fruit of fruits) {
  console.log(fruit)
}

// 获取索引
for (let [index, fruit] of fruits.entries()) {
  console.log(`${index + 1}. ${fruit}`)
}

// 带条件遍历
for (let fruit of fruits) {
  if (fruit === '香蕉') continue // 跳过香蕉
  console.log(fruit)
}
```

**for...in循环（遍历对象属性）**：

```typescript
let user = {
  name: '张三',
  age: 25,
  city: '北京'
}

// 遍历键
for (let key in user) {
  console.log(`${key}: ${user[key]}`)
}

// 只遍历自有属性
for (let key in user) {
  if (user.hasOwnProperty(key)) {
    console.log(`${key}: ${user[key]}`)
  }
}
```

### 9.5.2 while循环

**while循环**：

```typescript
// 基本while循环
let count = 0
while (count < 5) {
  console.log(count)
  count++
}

// 无限循环（配合break使用）
while (true) {
  let random = Math.random()
  if (random > 0.9) {
    console.log('抽中大奖！')
    break
  }
}
```

**do...while循环**：

```typescript
// do...while：至少执行一次
let input: string | null = null
let attempts = 0

do {
  attempts++
  input = prompt('请输入密码：') // 假设这是用户输入
} while (input !== 'secret' && attempts < 3)

if (attempts >= 3) {
  console.log('尝试次数过多，账户已锁定')
}
```

### 9.5.3 循环控制

**break和continue**：

```typescript
// break：完全跳出循环
for (let i = 1; i <= 10; i++) {
  if (i === 5) {
    console.log('遇到5，退出循环')
    break
  }
  console.log(i) // 输出：1, 2, 3, 4
}

// continue：跳过当前迭代
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    console.log('跳过3')
    continue
  }
  console.log(i) // 输出：1, 2, 4, 5
}
```

**循环嵌套**：

```typescript
// 打印九九乘法表
for (let i = 1; i <= 9; i++) {
  let row = ''
  for (let j = 1; j <= i; j++) {
    row += `${j}×${i}=${i*j}\t`
  }
  console.log(row)
}

// 查找二维数组中的元素
let matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
]

let found = false
outerLoop: for (let i = 0; i < matrix.length; i++) {
  for (let j = 0; j < matrix[i].length; j++) {
    if (matrix[i][j] === 5) {
      console.log(`找到5，位置：[${i}][${j}]`)
      found = true
      break outerLoop // 同时跳出两层循环
    }
  }
}
```

## 9.6 面向对象基础

### 9.6.1 接口与类

**接口（Interface）**：

```typescript
// 定义接口
interface User {
  name: string
  age: number
  email?: string
  readonly id: number
}

// 实现接口
class Student implements User {
  id: number
  name: string
  age: number
  email?: string
  grade: number

  constructor(name: string, age: number, grade: number) {
    this.name = name
    this.age = age
    this.grade = grade
    this.id = Math.random()
  }

  introduce(): string {
    return `我是${this.name}，今年${this.age}岁，${this.grade}年级`
  }
}

let student = new Student('张三', 15, 8)
console.log(student.introduce())
```

### 9.6.2 类的成员

**属性和方法**：

```typescript
class Circle {
  // 实例属性
  radius: number

  // 静态属性（类级别）
  static pi: number = 3.14159

  // 构造函数
  constructor(radius: number) {
    this.radius = radius
  }

  // 实例方法
  getArea(): number {
    return Circle.pi * this.radius * this.radius
  }

  // 静态方法
  static createDefault(): Circle {
    return new Circle(1)
  }
}

let circle = new Circle(5)
console.log(circle.getArea())        // 78.53975
console.log(Circle.pi)               // 3.14159
let defaultCircle = Circle.createDefault()
```

**访问修饰符**：

```typescript
class BankAccount {
  // public（默认）：公开访问
  public accountNumber: string

  // private：仅类内部可访问
  private balance: number

  // protected：类及其子类可访问
  protected owner: string

  constructor(owner: string, initialBalance: number) {
    this.owner = owner
    this.balance = initialBalance
    this.accountNumber = this.generateAccountNumber()
  }

  // 公开的存款方法
  deposit(amount: number): void {
    if (amount > 0) {
      this.balance += amount
      console.log(`存入${amount}元，余额：${this.balance}元`)
    }
  }

  // 公开的取款方法
  withdraw(amount: number): boolean {
    if (amount <= this.balance) {
      this.balance -= amount
      console.log(`取出${amount}元，余额：${this.balance}元`)
      return true
    }
    console.log('余额不足')
    return false
  }

  // 获取余额（只读访问）
  getBalance(): number {
    return this.balance
  }

  private generateAccountNumber(): string {
    return 'ACC' + Math.random().toString().slice(2, 10)
  }
}

let account = new BankAccount('张三', 1000)
// console.log(account.balance)  // ❌ 错误！私有属性
console.log(account.getBalance()) // 1000
account.deposit(500)              // 存入500元
```

### 9.6.3 继承与多态

**类的继承**：

```typescript
// 基类
class Animal {
  name: string
  constructor(name: string) {
    this.name = name
  }

  speak(): void {
    console.log(`${this.name}发出声音`)
  }
}

// 派生类
class Dog extends Animal {
  breed: string

  constructor(name: string, breed: string) {
    super(name) // 调用父类构造函数
    this.breed = breed
  }

  // 重写父类方法
  speak(): void {
    console.log(`${this.name}汪汪叫`)
  }

  // 子类特有方法
  fetch(): void {
    console.log(`${this.name}去捡球`)
  }
}

let dog = new Dog('旺财', '金毛')
dog.speak()  // 旺财汪汪叫
dog.fetch()  // 旺财去捡球
```

**多态**：

```typescript
// 父类引用指向子类对象
let animals: Animal[] = [
  new Dog('旺财', '金毛'),
  new Cat('咪咪'),
  new Bird('鹦鹉')
]

for (let animal of animals) {
  animal.speak() // 每个动物发出自己的声音
}

// 形状类示例
abstract class Shape {
  abstract getArea(): number
}

class Rectangle extends Shape {
  width: number
  height: number

  constructor(width: number, height: number) {
    super()
    this.width = width
    this.height = height
  }

  getArea(): number {
    return this.width * this.height
  }
}

class Circle extends Shape {
  radius: number

  constructor(radius: number) {
    super()
    this.radius = radius
  }

  getArea(): number {
    return Math.PI * this.radius * this.radius
  }
}

function printArea(shape: Shape): void {
  console.log(`面积：${shape.getArea()}`)
}

printArea(new Rectangle(5, 3)) // 面积：15
printArea(new Circle(2))       // 面积：12.566
```

## 9.7 实战：计算器应用

### 9.7.1 计算器需求分析

让我们用ArkTS实现一个计算器：

**功能需求**：

| 功能 | 描述 |
|------|------|
| 四则运算 | 加、减、乘、除 |
| 清除 | 清空当前输入 |
| 删除 | 删除最后一位数字 |
| 小数点 | 支持小数运算 |
| 结果计算 | 按等号得出结果 |
| 错误处理 | 除零错误、溢出处理 |

### 9.7.2 计算器核心逻辑

```typescript
// 计算器状态管理
class Calculator {
  // 当前显示值
  private display: string = '0'

  // 第一个操作数
  private firstOperand: number | null = null

  // 当前运算符
  private operator: string | null = null

  // 是否输入了运算符
  private waitingForSecondOperand: boolean = false

  // 获取显示值
  getDisplay(): string {
    return this.display
  }

  // 输入数字
  inputDigit(digit: string): void {
    if (this.waitingForSecondOperand) {
      this.display = digit
      this.waitingForSecondOperand = false
    } else {
      // 避免多个前导零
      if (this.display === '0' && digit !== '.') {
        this.display = digit
      } else {
        this.display += digit
      }
    }
  }

  // 输入小数点
  inputDecimal(): void {
    if (this.waitingForSecondOperand) {
      this.display = '0.'
      this.waitingForSecondOperand = false
      return
    }

    // 如果已经有小数点，不再添加
    if (!this.display.includes('.')) {
      this.display += '.'
    }
  }

  // 输入运算符
  inputOperator(nextOperator: string): void {
    const inputValue = parseFloat(this.display)

    if (this.firstOperand === null) {
      this.firstOperand = inputValue
    } else if (this.operator) {
      const result = this.calculate(this.firstOperand, inputValue, this.operator)

      if (result === null) {
        this.display = '错误'
        this.reset()
        return
      }

      this.display = String(result)
      this.firstOperand = result
    }

    this.waitingForSecondOperand = true
    this.operator = nextOperator
  }

  // 计算
  private calculate(a: number, b: number, op: string): number | null {
    switch (op) {
      case '+':
        return a + b
      case '-':
        return a - b
      case '×':
        return a * b
      case '÷':
        if (b === 0) {
          return null // 除零错误
        }
        return a / b
      default:
        return null
    }
  }

  // 计算结果
  equals(): void {
    if (this.operator === null || this.firstOperand === null) {
      return
    }

    const secondOperand = parseFloat(this.display)
    const result = this.calculate(this.firstOperand, secondOperand, this.operator)

    if (result === null) {
      this.display = '错误'
      this.reset()
      return
    }

    // 处理结果格式
    if (!isFinite(result)) {
      this.display = '溢出'
      this.reset()
      return
    }

    // 保留合理精度
    this.display = result % 1 === 0
      ? String(result)
      : result.toFixed(8).replace(/\.?0+$/, '')

    this.firstOperand = null
    this.operator = null
    this.waitingForSecondOperand = false
  }

  // 清除所有
  clear(): void {
    this.display = '0'
    this.firstOperand = null
    this.operator = null
    this.waitingForSecondOperand = false
  }

  // 删除最后一位
  backspace(): void {
    if (this.waitingForSecondOperand) {
      return
    }

    if (this.display.length === 1 || (this.display.length === 2 && this.display.startsWith('-'))) {
      this.display = '0'
    } else {
      this.display = this.display.slice(0, -1)
    }
  }

  // 正负切换
  toggleSign(): void {
    if (this.display === '0') {
      return
    }

    if (this.display.startsWith('-')) {
      this.display = this.display.slice(1)
    } else {
      this.display = '-' + this.display
    }
  }

  // 百分比
  percentage(): void {
    const value = parseFloat(this.display) / 100
    this.display = value.toString()
  }

  // 重置计算器
  private reset(): void {
    this.firstOperand = null
    this.operator = null
    this.waitingForSecondOperand = false
  }
}

// 导出计算器类
export default Calculator
```

### 9.7.3 完整UI实现

```typescript
// CalculatorApp.ets
import Calculator from './Calculator'

@Entry
@Component
struct CalculatorApp {
  private calculator: Calculator = new Calculator()
  @State displayValue: string = '0'

  // 更新显示
  updateDisplay(): void {
    this.displayValue = this.calculator.getDisplay()
  }

  // 按钮点击处理器
  handleDigit(digit: string): void {
    this.calculator.inputDigit(digit)
    this.updateDisplay()
  }

  handleOperator(op: string): void {
    this.calculator.inputOperator(op)
    this.updateDisplay()
  }

  handleEquals(): void {
    this.calculator.equals()
    this.updateDisplay()
  }

  handleDecimal(): void {
    this.calculator.inputDecimal()
    this.updateDisplay()
  }

  handleClear(): void {
    this.calculator.clear()
    this.updateDisplay()
  }

  handleBackspace(): void {
    this.calculator.backspace()
    this.updateDisplay()
  }

  // 构建按钮
  @Builder
  ButtonBuilder(text: string, bgColor: string, textColor: string,
                width: number, action: () => void) {
    Button(text)
      .fontSize(32)
      .fontWeight(FontWeight.Medium)
      .fontColor(textColor)
      .backgroundColor(bgColor)
      .width(width)
      .height(60)
      .borderRadius(30)
      .onClick(() => action())
  }

  build() {
    Column() {
      // 显示器
      Column() {
        Text(this.displayValue)
          .fontSize(56)
          .fontWeight(FontWeight.Light)
          .fontColor(Color.White)
          .maxLines(1)
          .textOverflow({ overflow: TextOverflow.Ellipsis })
          .width('90%')
          .textAlign(TextAlign.End)
      }
      .width('100%')
      .height('25%')
      .justifyContent(FlexAlign.End)
      .alignItems(HorizontalAlign.End)
      .padding({ right: 20, bottom: 20 })

      // 按钮区
      Column({ space: 15 }) {
        // 第一行：AC, +/-, %, ÷
        Row({ space: 15 }) {
          this.ButtonBuilder('AC', '#A5A5A5', '#000000', '23%', () => this.handleClear())
          this.ButtonBuilder('+/-', '#A5A5A5', '#000000', '23%', () => this.calculator.toggleSign())
          this.ButtonBuilder('%', '#A5A5A5', '#000000', '23%', () => this.calculator.percentage())
          this.ButtonBuilder('÷', '#FF9500', '#FFFFFF', '23%', () => this.handleOperator('÷'))
        }
        .width('100%')

        // 第二行：7, 8, 9, ×
        Row({ space: 15 }) {
          this.ButtonBuilder('7', '#333333', '#FFFFFF', '23%', () => this.handleDigit('7'))
          this.ButtonBuilder('8', '#333333', '#FFFFFF', '23%', () => this.handleDigit('8'))
          this.ButtonBuilder('9', '#333333', '#FFFFFF', '23%', () => this.handleDigit('9'))
          this.ButtonBuilder('×', '#FF9500', '#FFFFFF', '23%', () => this.handleOperator('×'))
        }
        .width('100%')

        // 第三行：4, 5, 6, -
        Row({ space: 15 }) {
          this.ButtonBuilder('4', '#333333', '#FFFFFF', '23%', () => this.handleDigit('4'))
          this.ButtonBuilder('5', '#333333', '#FFFFFF', '23%', () => this.handleDigit('5'))
          this.ButtonBuilder('6', '#333333', '#FFFFFF', '23%', () => this.handleDigit('6'))
          this.ButtonBuilder('-', '#FF9500', '#FFFFFF', '23%', () => this.handleOperator('-'))
        }
        .width('100%')

        // 第四行：1, 2, 3, +
        Row({ space: 15 }) {
          this.ButtonBuilder('1', '#333333', '#FFFFFF', '23%', () => this.handleDigit('1'))
          this.ButtonBuilder('2', '#333333', '#FFFFFF', '23%', () => this.handleDigit('2'))
          this.ButtonBuilder('3', '#333333', '#FFFFFF', '23%', () => this.handleDigit('3'))
          this.ButtonBuilder('+', '#FF9500', '#FFFFFF', '23%', () => this.handleOperator('+'))
        }
        .width('100%')

        // 第五行：0, ., =
        Row({ space: 15 }) {
          this.ButtonBuilder('0', '#333333', '#FFFFFF', '48%', () => this.handleDigit('0'))
          this.ButtonBuilder('.', '#333333', '#FFFFFF', '23%', () => this.handleDecimal())
          this.ButtonBuilder('=', '#FF9500', '#FFFFFF', '23%', () => this.handleEquals())
        }
        .width('100%')
      }
      .width('100%')
      .height('70%')
      .padding(15)
    }
    .width('100%')
    .height('100%')
    .backgroundColor(Color.Black)
  }
}
```

### 9.7.4 代码运行效果

运行效果如下：

```
┌─────────────────────────────┐
│                         256 │
│                             │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐│
│  │  AC │ │ +/- │ │  %  │ │  ÷  ││
│  └─────┘ └─────┘ └─────┘ └─────┘│
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐│
│  │  7  │ │  8  │ │  9  │ │  ×  ││
│  └─────┘ └─────┘ └─────┘ └─────┘│
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐│
│  │  4  │ │  5  │ │  6  │ │  -  ││
│  └─────┘ └─────┘ └─────┘ └─────┘│
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐│
│  │  1  │ │  2  │ │  3  │ │  +  ││
│  └─────┘ └─────┘ └─────┘ └─────┘│
│  ┌─────────┐ ┌─────┐ ┌─────┐ ┌─────┐│
│  │    0    │ │  .  │ │  =  ││
│  └─────────┘ └─────┘ └─────┘ └─────┘│
└─────────────────────────────┘
```

## 9.9 错误处理

### 9.9.1 try-catch-finally

错误处理让程序在遇到问题时不会崩溃：

```typescript
// 基本语法
try {
  // 可能出错的代码
  let result = riskyOperation()
  console.log('操作成功:', result)
} catch (error) {
  // 处理错误
  console.error('出错了:', error)
} finally {
  // 无论成功还是失败都会执行
  console.log('清理资源')
}

// 实际示例
function divide(a: number, b: number): number | string {
  try {
    if (b === 0) {
      throw new Error('除数不能为零')
    }
    return a / b
  } catch (e) {
    return `错误：${(e as Error).message}`
  } finally {
    console.log('除法运算结束')
  }
}

console.log(divide(10, 2))   // 5
console.log(divide(10, 0))   // 错误：除数不能为零
```

### 9.9.2 自定义错误类

```typescript
// 定义自定义错误
class ValidationError extends Error {
  constructor(message: string) {
    super(message)
    this.name = 'ValidationError'
  }
}

class NetworkError extends Error {
  constructor(message: string, public statusCode: number) {
    super(message)
    this.name = 'NetworkError'
  }
}

// 使用自定义错误
function validateAge(age: number): void {
  if (age < 0) {
    throw new ValidationError('年龄不能为负数')
  }
  if (age > 150) {
    throw new ValidationError('年龄超出合理范围')
  }
  console.log('年龄验证通过')
}

try {
  validateAge(-5)
} catch (e) {
  if (e instanceof ValidationError) {
    console.log(`验证错误: ${e.message}`)
  }
}
```

### 9.9.3 错误处理最佳实践

```typescript
// 使用Result模式处理错误
type Result<T, E = Error> =
  | { success: true; value: T }
  | { success: false; error: E }

function safeDivide(a: number, b: number): Result<number> {
  if (b === 0) {
    return { success: false, error: new Error('除数不能为零') }
  }
  return { success: true, value: a / b }
}

// 使用结果
const result = safeDivide(10, 0)
if (result.success) {
  console.log(`结果: ${result.value}`)
} else {
  console.log(`错误: ${result.error.message}`)
}
```

## 9.10 异步编程入门

### 9.10.1 Promise基础

Promise用于处理异步操作：

```typescript
// 创建Promise
function fetchData(): Promise<string> {
  return new Promise((resolve, reject) => {
    // 模拟异步操作
    setTimeout(() => {
      const success = true
      if (success) {
        resolve('数据获取成功')
      } else {
        reject(new Error('获取失败'))
      }
    }, 1000)
  })
}

// 使用Promise
fetchData()
  .then(data => console.log(data))
  .catch(error => console.error(error))
  .finally(() => console.log('请求完成'))
```

### 9.10.2 async/await

async/await让异步代码更像同步代码：

```typescript
// async函数
async function getUserData(): Promise<string> {
  // await等待Promise完成
  const data = await fetchData()
  return `用户数据: ${data}`
}

// 错误处理
async function safeFetch(): Promise<void> {
  try {
    const data = await fetchData()
    console.log('成功:', data)
  } catch (error) {
    console.error('失败:', (error as Error).message)
  }
}

// 并行执行
async function fetchAll() {
  const [users, posts, comments] = await Promise.all([
    fetchUser(),
    fetchPost(),
    fetchComment()
  ])
  console.log('全部获取完成')
}
```

### 9.10.3 定时器

```typescript
// setTimeout - 延迟执行
setTimeout(() => {
  console.log('2秒后执行')
}, 2000)

// setInterval - 定时重复
let count = 0
const intervalId = setInterval(() => {
  count++
  console.log(`计数: ${count}`)
  if (count >= 5) {
    clearInterval(intervalId) // 停止定时器
  }
}, 1000)

// 取消定时器
const timeoutId = setTimeout(() => {
  console.log('这条消息不会显示')
}, 5000)
clearTimeout(timeoutId)
```

## 9.11 常用工具函数

### 9.11.1 字符串处理

```typescript
// 字符串常用方法
let str = '  Hello, HarmonyOS!  '

// 去除首尾空格
console.log(str.trim()) // 'Hello, HarmonyOS!'

// 字符串分割
console.log('a,b,c'.split(',')) // ['a', 'b', 'c']

// 字符串替换
console.log('hello world'.replace('world', 'ArkTS')) // 'hello ArkTS'

// 检查包含
console.log('Hello'.includes('ell')) // true
console.log('Hello'.startsWith('Hel')) // true
console.log('Hello'.endsWith('llo')) // true

// 重复和填充
console.log('ha'.repeat(3)) // 'hahaha'
console.log('5'.padStart(4, '0')) // '0005'
console.log('5'.padEnd(4, '0')) // '5000'

// 大小写转换
console.log('Hello'.toUpperCase()) // 'HELLO'
console.log('Hello'.toLowerCase()) // 'hello'
```

### 9.11.2 数值处理

```typescript
// 数值常用方法
let num = 3.14159

// 保留小数位
console.log(num.toFixed(2)) // '3.14'

// 取整
console.log(Math.floor(3.9))   // 3（向下取整）
console.log(Math.ceil(3.1))    // 4（向上取整）
console.log(Math.round(3.5))    // 4（四舍五入）
console.log(Math.trunc(3.9))   // 3（取整数部分）

// 数学常量和函数
console.log(Math.PI)        // 3.14159...
console.log(Math.E)         // 2.71828...
console.log(Math.abs(-5))    // 5（绝对值）
console.log(Math.sqrt(16))   // 4（平方根）
console.log(Math.pow(2, 3))  // 8（幂）
console.log(Math.max(1, 5, 3)) // 5
console.log(Math.min(1, 5, 3)) // 1

// 随机数
console.log(Math.random()) // 0-1之间的随机数
console.log(Math.floor(Math.random() * 10) + 1) // 1-10的随机整数
```

### 9.11.3 数组处理

```typescript
let arr = [1, 2, 3, 4, 5]

// 合并
console.log([1, 2].concat([3, 4])) // [1, 2, 3, 4]
console.log([...[1, 2], ...[3, 4]]) // [1, 2, 3, 4]

// 切片
console.log(arr.slice(1, 3)) // [2, 3]
console.log(arr.slice(-2)) // [4, 5]

// 连接
console.log(arr.join('-')) // '1-2-3-4-5'

// 排序
console.log([3, 1, 4, 1, 5].sort((a, b) => a - b)) // [1, 1, 3, 4, 5]
console.log(['banana', 'apple'].sort()) // ['apple', 'banana']

// 判断
console.log(arr.every(n => n > 0)) // true（所有元素都>0）
console.log(arr.some(n => n > 4))   // true（存在>4的元素）

// 归约
const sum = arr.reduce((total, n) => total + n, 0)
console.log(sum) // 15

// 展平
console.log([1, [2, 3], [4, [5]]].flat(2)) // [1, 2, 3, 4, 5]
```

### 9.11.4 日期处理

```typescript
// 创建日期
const now = new Date()
const date = new Date(2024, 0, 1) // 2024年1月1日
const dateStr = new Date('2024-01-01')

// 获取组件
console.log(now.getFullYear())  // 2024
console.log(now.getMonth())      // 0（0-11）
console.log(now.getDate())      // 1-31
console.log(now.getDay())       // 0-6（星期）
console.log(now.getHours())     // 0-23
console.log(now.getMinutes())   // 0-59
console.log(now.getSeconds())   // 0-59

// 格式化
function formatDate(date: Date): string {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

console.log(formatDate(new Date())) // '2024-01-15'

// 日期计算
const tomorrow = new Date()
tomorrow.setDate(tomorrow.getDate() + 1)

const lastWeek = new Date()
lastWeek.setDate(lastWeek.getDate() - 7)
```

## 9.12 常用设计模式

### 9.12.1 单例模式

确保一个类只有一个实例：

```typescript
class Database {
  private static instance: Database
  private constructor() {
    console.log('数据库连接')
  }

  static getInstance(): Database {
    if (!Database.instance) {
      Database.instance = new Database()
    }
    return Database.instance
  }

  query(sql: string): void {
    console.log(`执行SQL: ${sql}`)
  }
}

// 使用
const db1 = Database.getInstance()
const db2 = Database.getInstance()
console.log(db1 === db2) // true（同一个实例）
```

### 9.12.2 工厂模式

创建对象的一种方式：

```typescript
interface Button {
  render(): void
  onClick(): void
}

class WindowsButton implements Button {
  render(): void {
    console.log('渲染Windows风格按钮')
  }
  onClick(): void {
    console.log('点击Windows按钮')
  }
}

class MacButton implements Button {
  render(): void {
    console.log('渲染Mac风格按钮')
  }
  onClick(): void {
    console.log('点击Mac按钮')
  }
}

class ButtonFactory {
  static create(os: 'windows' | 'mac'): Button {
    switch (os) {
      case 'windows': return new WindowsButton()
      case 'mac': return new MacButton()
    }
  }
}

// 使用
const button = ButtonFactory.create('windows')
button.render()
```

### 9.12.3 观察者模式

当对象变化时自动通知依赖者：

```typescript
// 主题
class Subject {
  private observers: Observer[] = []
  private state: string = ''

  attach(observer: Observer): void {
    this.observers.push(observer)
  }

  detach(observer: Observer): void {
    this.observers = this.observers.filter(o => o !== observer)
  }

  setState(state: string): void {
    this.state = state
    this.notify()
  }

  getState(): string {
    return this.state
  }

  private notify(): void {
    this.observers.forEach(o => o.update(this))
  }
}

// 观察者接口
interface Observer {
  update(subject: Subject): void
}

// 具体观察者
class ConcreteObserver implements Observer {
  constructor(private name: string) {}

  update(subject: Subject): void {
    console.log(`${this.name}收到通知: ${subject.getState()}`)
  }
}

// 使用
const subject = new Subject()
const observer1 = new ConcreteObserver('观察者1')
const observer2 = new ConcreteObserver('观察者2')

subject.attach(observer1)
subject.attach(observer2)
subject.setState('状态变化') // 两个观察者都会收到通知
```

## 9.13 代码规范与最佳实践

### 9.13.1 命名规范

```typescript
// 变量和函数：使用驼峰命名
let userName = '张三'
let isActive = true
function getUserInfo() {}

// 常量：全大写，下划线分隔
const MAX_RETRY_COUNT = 3
const API_BASE_URL = 'https://api.example.com'

// 类名：PascalCase
class UserService {}
class HttpClient {}

// 接口名：PascalCase，可加I前缀
interface UserInfo {}
interface IUserRepository {}

// 私有属性：可加下划线前缀
class Cache {
  private _data: Map<string, any> = new Map()
}

// 文件名：kebab-case
// user-service.ts
// auth-utils.ts
// constants.ts
```

### 9.13.2 代码组织

```typescript
// 模块组织建议
// 1. 导入声明放顶部
import { Component } from './Component'
import { Helper } from './Helper'

// 2. 类型定义
interface Config {
  apiUrl: string
  timeout: number
}

// 3. 常量定义
const DEFAULT_TIMEOUT = 5000

// 4. 函数声明
function initialize(): void {}

// 5. 类定义
class App {
  constructor() {}
}

// 6. 导出
export { App, Config, initialize }
```

### 9.13.3 注释规范

```typescript
// 单行注释：解释变量或简单逻辑
let count = 0 // 当前计数

/**
 * 多行注释：用于函数、类的文档说明
 * @param name - 用户名称
 * @param age - 用户年龄
 * @returns 返回格式化后的字符串
 */
function formatUser(name: string, age: number): string {
  return `${name} (${age})`
}

// TODO注释：标记待完成事项
function todoFeature(): void {
  // TODO: 实现用户权限验证
  // TODO: 添加缓存机制
}

// FIXME注释：标记需要修复的问题
function buggyFunction(): void {
  // FIXME: 这里有边界问题，需要处理空数组
}
```

### 9.13.4 类型守卫技巧

```typescript
// typeof守卫
function process(value: string | number) {
  if (typeof value === 'string') {
    // value在这里是string
    console.log(value.toUpperCase())
  } else {
    // value在这里是number
    console.log(value.toFixed(2))
  }
}

// instanceof守卫
class Dog {
  bark(): void { console.log('汪汪') }
}

class Cat {
  meow(): void { console.log('喵喵') }
}

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark()
  } else {
    animal.meow()
  }
}

// 自定义守卫函数
function isString(value: unknown): value is string {
  return typeof value === 'string'
}

function isNonNull<T>(value: T): value is NonNullable<T> {
  return value !== null && value !== undefined
}

// 使用守卫
function processInput(input: unknown) {
  if (isString(input)) {
    console.log(input.length)
  }
  if (isNonNull(input)) {
    console.log('值不为空')
  }
}
```

## 9.14 调试技巧

### 9.14.1 console调试

```typescript
// 不同级别的日志
console.log('普通信息')
console.info('提示信息')
console.warn('警告信息')
console.error('错误信息')

// 格式化输出
console.log('用户信息：%s，年龄：%d', '张三', 25)
// 用户信息：张三，年龄：25

// 对象打印
const user = { name: '张三', age: 25 }
console.log('用户:', user)
console.table([{name: '张三'}, {name: '李四'}])

// 分组
console.group('用户操作')
console.log('登录')
console.log('查询数据')
console.log('登出')
console.groupEnd()

// 计时
console.time('耗时操作')
// ... 执行耗时操作
console.timeEnd('耗时操作')
```

### 9.14.2 断点调试进阶

```typescript
// 条件断点
// 在IDE中右键断点 → 设置条件
// 条件示例：count > 10

// 函数断点
debugger // 代码执行到这里会暂停

// 监视表达式
// 添加监视：arr.filter(item => item > 0)

// 调用栈
// Call Stack面板查看函数调用顺序

// 闭包检查
function outer() {
  let count = 0
  return function inner() {
    // 在这里可以查看count的值
    debugger
    return ++count
  }
}
```

## 9.15 本章小结

### 知识要点

```
ArkTS核心知识点
    │
    ├── 1. 变量与数据类型
    │       ├── let/const声明
    │       ├── 基础类型：number/string/boolean
    │       ├── 高级类型：Array/Tuple/enum/Object
    │       └── 类型推断与联合类型
    │
    ├── 2. 函数
    │       ├── 函数声明与表达式
    │       ├── 参数：默认/可选/剩余
    │       ├── 箭头函数
    │       └── 泛型函数
    │
    ├── 3. 条件与循环
    │       ├── if-else和三元运算符
    │       ├── switch语句
    │       ├── for/for...of/for...in
    │       └── while循环
    │
    ├── 4. 面向对象
    │       ├── 接口定义
    │       ├── 类与继承
    │       ├── 访问修饰符
    │       └── 多态
    │
    ├── 5. 错误处理
    │       ├── try-catch-finally
    │       ├── 自定义错误类
    │       └── Result模式
    │
    ├── 6. 异步编程
    │       ├── Promise基础
    │       ├── async/await
    │       └── 定时器
    │
    ├── 7. 工具函数
    │       ├── 字符串处理
    │       ├── 数值处理
    │       ├── 数组处理
    │       └── 日期处理
    │
    ├── 8. 设计模式
    │       ├── 单例模式
    │       ├── 工厂模式
    │       └── 观察者模式
    │
    └── 9. 最佳实践
            ├── 命名规范
            ├── 代码组织
            ├── 注释规范
            ├── 类型守卫
            └── 调试技巧
```

### 下一章预告

语法基础打好了，接下来该学习HarmonyOS的特色了——**声明式UI**！

**第10章：ArkTS声明式UI核心**

- 什么是声明式UI
- @Component组件定义
- @State响应式状态
- @Prop和@Link数据传递
- @Watch监听属性变化
- 生命周期与渲染控制

准备好让你的界面"活"起来了吗？

---

> **📝 练习题**
>
> 1. 用ArkTS实现一个温度转换器（摄氏度↔华氏度）
> 2. 写一个函数，判断一个数是否为质数
> 3. 用递归实现斐波那契数列
> 4. 实现一个简单的购物车类，包含添加商品、删除商品、计算总价功能
> 5. 用for循环打印一个菱形图案
> 6. 扩展计算器，添加乘方和开方功能
> 7. 实现一个待办事项列表的数据管理类
> 8. 研究ArkTS的类型守卫，尝试在实际代码中使用
> 9. 用async/await实现一个延迟执行的倒计时器
> 10. 使用单例模式实现一个全局配置管理器
>
> **加分题**：
> - 实现一个简易的打字速度测试程序
> - 编写一个正则表达式验证器
> - 使用泛型实现一个栈（Stack）数据结构
> - 实现一个事件发射器（EventEmitter）类
> - 编写一个简易的防抖（debounce）和节流（throttle）函数
