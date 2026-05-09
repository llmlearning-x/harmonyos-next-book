# 第3章 TypeScript入门——更安全的JavaScript

> 本章学习目标：理解TypeScript为什么重要，为学习ArkTS打下坚实基础。学完本章后，你能看懂ArkTS代码中的类型系统，知道为什么要"给JavaScript加保险"。

## 3.1 JavaScript的"自由"带来的烦恼

上一章我们学会了JavaScript的基础语法，能够写出很多有趣的程序。但如果你真正做过大型项目，可能会遇到过一些让人头疼的问题。

**小王的故事**

小王学完JavaScript后，兴奋地开始写一个待办事项App。他写了这样一个函数：

```javascript
function addTask(tasks, newTask) {
    tasks.push(newTask);
    return tasks;
}
```

这个函数看起来很简单：接收任务列表，添加一个新任务，返回更新后的列表。

一周后，小王要给任务加上优先级。他修改了函数：

```javascript
function addTask(tasks, newTask) {
    newTask.priority = 'normal';  // 添加默认优先级
    tasks.push(newTask);
    return tasks;
}
```

又过了一周，他发现原来的代码出了问题——旧代码没有正确处理priority字段。这是因为他没有及时更新所有调用这个函数的地方。

**这就是JavaScript的"自由"带来的问题**：
- 变量可以随时被赋予任何类型的值
- 函数参数和返回值没有明确约束
- 拼写错误不会被提醒
- 代码重构时很难发现潜在问题

你可能在团队协作或维护自己几个月前的代码时，深切体会到这种"自由"带来的痛苦。

**真实案例：线上事故的教训**

让我们看一个真实的场景。某电商App的购物车模块使用了这样的JavaScript代码：

```javascript
function calculateTotal(cart) {
    let total = 0;
    for (let item of cart) {
        total += item.price * item.quantity;
    }
    return total;
}

// 调用
const cart = [
    { name: "iPhone", price: 6999, quantity: 1 },
    { name: "AirPods", price: 1299, quantity: 2 }
];

console.log(calculateTotal(cart));  // 输出: 9597
```

看起来一切正常。但某天运营搞促销活动，API返回的数据格式变了：

```javascript
// 新API返回的数据（price变成了字符串）
const cart = [
    { name: "iPhone", price: "6999", quantity: 1 },  // 字符串！
    { name: "AirPods", price: "1299", quantity: 2 }
];

console.log(calculateTotal(cart));  // 输出: "699112992" （字符串拼接！）
```

这就是JavaScript类型混乱导致的经典Bug——`"6999" + "1299"` 变成了字符串拼接而不是数学加法。如果用TypeScript，这种问题在写代码时就会被发现。

**更多常见JavaScript类型陷阱**

| 陷阱 | JavaScript表现 | TypeScript如何解决 |
|------|---------------|-------------------|
| 类型自动转换 | `"5" + 2 = "52"` | 编译时报错 |
| undefined访问属性 | `undefined.name` | 类型检查拦截 |
| null方法调用 | `null.method()` | 编译器警告 |
| 数组包含任意类型 | `[1, "a", true]` | 声明数组类型 |
| 函数返回值不确定 | 随意返回任何值 | 明确返回类型 |

## 3.2 TypeScript：给JavaScript加上"保险"

### 3.2.1 什么是TypeScript

**TypeScript**（简称TS）是JavaScript的超集，由微软公司开发。它在JavaScript的基础上增加了**类型系统**，让你在写代码时就能发现错误，而不是等到运行时。

打个比方：
- **JavaScript**就像一辆没有安全带的汽车，你能开，但风险较高
- **TypeScript**就像加装了安全带、安全气囊的车，多了一层保护

TypeScript代码最终会被**编译**成普通的JavaScript代码，所以任何能运行JavaScript的环境都能运行TypeScript。

### 3.2.2 TypeScript能解决什么问题

让我们用TypeScript重写刚才小王的addTask函数：

```typescript
// 定义任务的类型
interface Task {
    title: string;      // 任务标题
    completed: boolean; // 是否完成
    priority?: string;   // 优先级（可选）
}

// 带类型注解的函数
function addTask(tasks: Task[], newTask: Task): Task[] {
    tasks.push(newTask);
    return tasks;
}
```

现在，这个函数：
- 明确知道tasks是一个Task数组
- 明确知道newTask必须是一个Task对象
- 如果你传入错误类型的数据，编辑器会**立即报错**
- 如果你漏掉了必填字段，编辑器会**提醒你**

这就是TypeScript的核心价值：**把错误从"运行时"提前到"编译时"**。

### 3.2.3 TypeScript与ArkTS的关系

ArkTS是HarmonyOS基于TypeScript扩展的编程语言。你在鸿蒙开发中写的`.ets`文件，实际上就是在用TypeScript语法。

这意味着：
- 你现在学的TypeScript知识，直接可以用在ArkTS中
- ArkTS在TypeScript基础上增加了一些鸿蒙特有的API和装饰器
- 掌握TypeScript，就等于掌握了ArkTS的半壁江山

## 3.3 类型注解：给变量上"户口"

### 3.3.0 TypeScript开发环境准备

**在浏览器中体验TypeScript**

虽然TypeScript需要编译，但你可以用在线工具先体验：

1. 打开 [TypeScript Playground](https://www.typescriptlang.org/play/)
2. 在左侧写TypeScript代码
3. 右侧自动显示编译后的JavaScript

**VS Code中的TypeScript**

VS Code内置了对TypeScript的支持：
- 打开一个 `.ts` 文件，VS Code会自动识别类型
- 鼠标悬停在变量上，可以看到推断的类型
- 错误会用红色波浪线标注

**Node.js中运行TypeScript**

如果想在Node.js中运行TypeScript：

```bash
# 安装TypeScript
npm install -g typescript

# 编译单个文件
tsc hello.ts

# 运行编译后的JavaScript
node hello.js
```

### 3.3.1 基本类型注解

TypeScript使用`:类型`的语法给变量添加类型约束：

```typescript
// 字符串
let userName: string = "张三";

// 数字
let age: number = 25;
let price: number = 99.9;

// 布尔值
let isLoggedIn: boolean = true;

// 数组
let scores: number[] = [90, 85, 92];
let names: Array<string> = ["小王", "小李", "小张"];

// 元组：固定长度和类型的数组
let person: [string, number] = ["张三", 25];
// person = [25, "张三"];  // ✗ 错误！顺序和类型必须匹配

// 枚举：定义一组命名常量
enum Status {
    Pending,    // 默认从0开始
    Active = 1, // 可以指定起始值
    Completed
}

let currentStatus: Status = Status.Active;
console.log(currentStatus);  // 1

// null 和 undefined
let empty: null = null;
let notDefined: undefined = undefined;

// never：永远不会返回的函数
function error(message: string): never {
    throw new Error(message);
}

// void：没有返回值
function logMessage(message: string): void {
    console.log(message);
}
```

### 3.3.2 类型别名与类型守卫

```typescript
// 类型别名：给复杂类型起个简短名字
type ID = string | number;
type Callback = (data: string) => void;

let userId: ID = "user_123";
userId = 456;  // ✓ 两种都可以

// 类型守卫：在条件判断中缩小类型范围
function processValue(value: string | number) {
    if (typeof value === "string") {
        // 在这个分支中，TypeScript知道value是string
        console.log(value.toUpperCase());
    } else {
        // 在这个分支中，TypeScript知道value是number
        console.log(value.toFixed(2));
    }
}

// instanceof 类型守卫
class Dog {
    bark() { console.log("汪汪"); }
}

class Cat {
    meow() { console.log("喵喵"); }
}

function makeSound(animal: Dog | Cat) {
    if (animal instanceof Dog) {
        animal.bark();
    } else {
        animal.meow();
    }
}

// in 操作符
interface Car {
    drive(): void;
}

interface Boat {
    sail(): void;
}

function move(vehicle: Car | Boat) {
    if ("drive" in vehicle) {
        vehicle.drive();
    } else {
        vehicle.sail();
    }
}
```

### 3.3.3 实用类型（Utility Types）

TypeScript内置了很多实用类型，可以快速生成新的类型：

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    age: number;
}

// Partial：所有属性变为可选
type PartialUser = Partial<User>;

// Required：所有属性变为必填
type RequiredUser = Required<User>;

// Pick：选择部分属性
type UserPreview = Pick<User, "id" | "name">;

// Omit：排除部分属性
type UserWithoutEmail = Omit<User, "email">;

// Record：创建键值对类型
type UserMap = Record<string, User>;
const users: UserMap = {
    "user1": { id: 1, name: "张三", email: "z1@example.com", age: 25 },
    "user2": { id: 2, name: "李四", email: "l2@example.com", age: 30 }
};

// Exclude：排除联合类型中的某些类型
type Status = "pending" | "active" | "completed" | "deleted";
type ActiveStatus = Exclude<Status, "pending" | "deleted">;  // "active" | "completed"

// Extract：提取联合类型中的某些类型
type ProcessingStatus = Extract<Status, "pending" | "active">;  // "pending" | "active"

// NonNullable：排除null和undefined
type NonNullName = NonNullable<string | null | undefined>;  // string
```

// 任意类型（慎用）
let anything: any = "可以是任何东西";
anything = 123;
anything = true;
```

### 3.3.2 类型推断：TS的"智能猜测"

有时候你不需要显式标注类型，TypeScript会自动推断：

```typescript
let message = "Hello";     // TS推断为 string 类型
message = "World";         // ✓ 正常
message = 123;             // ✗ 报错！TypeScript知道这是字符串

let count = 0;             // TS推断为 number 类型
count = 100;               // ✓ 正常
```

类型推断让代码既安全又简洁。

### 3.3.3 函数类型注解

函数的参数和返回值都可以添加类型：

```typescript
// 普通函数
function greet(name: string): string {
    return "你好，" + name + "！";
}

// 无返回值函数
function logMessage(message: string): void {
    console.log(message);
}

// 箭头函数
const double = (num: number): number => num * 2;

// 带回调函数
function processData(data: string[], callback: (item: string) => void): void {
    data.forEach(item => callback(item));
}
```

### 3.3.4 联合类型：一个变量多种可能

有时候一个值可以是多种类型之一，使用`|`连接：

```typescript
// 联合类型：可以是字符串或数字
let id: string | number;
id = "user123";    // ✓
id = 456;          // ✓

// 函数参数使用联合类型
function printId(id: string | number): void {
    if (typeof id === "string") {
        console.log("字符串ID:", id);
    } else {
        console.log("数字ID:", id);
    }
}

// 字面量类型：只能是特定的值
type Status = "pending" | "approved" | "rejected";
let orderStatus: Status;
orderStatus = "pending";    // ✓
orderStatus = "processing"; // ✗ 只能是三种之一
```

## 3.4 接口：定义对象的"形状"

### 3.4.1 接口基础

接口用来定义对象的结构，就像给对象画一张"蓝图"：

```typescript
// 定义User接口
interface User {
    id: number;
    name: string;
    email: string;
    age?: number;           // 可选属性
    readonly createdAt: Date; // 只读属性
}

// 使用接口
const user: User = {
    id: 1,
    name: "张三",
    email: "zhangsan@example.com",
    createdAt: new Date()
};

user.name = "李四";     // ✓ 可以修改
user.id = 2;            // ✓ 可以修改
user.createdAt = new Date(); // ✗ 错误！只读属性不能修改
```

### 3.4.2 接口继承

接口可以继承其他接口，复用公共属性：

```typescript
// 基础接口
interface Person {
    name: string;
    age: number;
}

// 继承Person，添加特有属性
interface Student extends Person {
    studentId: string;
    grade: string;
}

const student: Student = {
    name: "小明",
    age: 18,
    studentId: "S2024001",
    grade: "高三"
};
```

### 3.4.3 接口描述函数

接口也可以描述函数的形状：

```typescript
interface MathOperation {
    (a: number, b: number): number;
}

const add: MathOperation = (x, y) => x + y;
const multiply: MathOperation = (x, y) => x * y;

console.log(add(3, 5));       // 8
console.log(multiply(3, 5));  // 15
```

### 3.4.4 实战：用接口定义任务对象

回到小王的待办事项App，用TypeScript重新设计：

```typescript
// 任务优先级枚举
type Priority = "low" | "normal" | "high" | "urgent";

// 任务接口
interface Task {
    id: string;
    title: string;
    description?: string;
    priority: Priority;
    completed: boolean;
    createdAt: Date;
    dueDate?: Date;
    tags: string[];
    assignee?: string;  // 可选的负责人
}

// 创建任务的工厂函数
function createTask(
    title: string,
    priority: Priority = "normal",
    options?: { description?: string; dueDate?: Date }
): Task {
    return {
        id: crypto.randomUUID(),
        title,
        priority,
        completed: false,
        createdAt: new Date(),
        tags: [],
        ...options
    };
}

// 添加任务（类型安全）
function addTask(tasks: Task[], title: string, priority: Priority = "normal"): Task[] {
    const newTask = createTask(title, priority);
    return [...tasks, newTask];
}

// 完成任务
function completeTask(tasks: Task[], taskId: string): Task[] {
    return tasks.map(task =>
        task.id === taskId ? { ...task, completed: true } : task
    );
}

// 按优先级筛选
function filterByPriority(tasks: Task[], priority: Priority): Task[] {
    return tasks.filter(task => task.priority === priority);
}

// 获取未完成的高优先级任务
function getUrgentTasks(tasks: Task[]): Task[] {
    return tasks.filter(task =>
        !task.completed && (task.priority === "high" || task.priority === "urgent")
    );
}

// 使用示例
let myTasks: Task[] = [];

myTasks = addTask(myTasks, "完成作业", "high");
myTasks = addTask(myTasks, "整理房间", "normal");
myTasks = addTask(myTasks, "紧急提交代码", "urgent", {
    description: "必须在今天下班前提交"
});

console.log("所有任务:", myTasks.length);
console.log("紧急任务:", getUrgentTasks(myTasks).length);
```

### 3.4.5 接口的高级用法

**接口合并（Declaration Merging）**

同一接口多次定义会合并属性：

```typescript
interface Animal {
    name: string;
}

interface Animal {
    age: number;
}

// 相当于：
// interface Animal {
//     name: string;
//     age: number;
// }

const animal: Animal = {
    name: "小狗",
    age: 3
};
```

**接口vs类型别名的选择**

| 场景 | 推荐使用 |
|------|----------|
| 定义对象结构 | `interface` |
| 定义联合类型 | `type` |
| 定义元组 | `type` |
| 需要被类实现 | `interface` |
| 定义原始类型别名 | `type` |
| 需要合并声明 | `interface` |

```typescript
// 最佳实践示例
// 用interface定义对象
interface User {
    id: number;
    name: string;
}

// 用type定义联合类型和复杂类型
type UserRole = "admin" | "editor" | "viewer";

type UserWithRole = User & { role: UserRole };

// 用interface定义可扩展的API响应
interface ApiResponse {
    code: number;
    message: string;
}

// 扩展响应类型
interface UserResponse extends ApiResponse {
    data: User;
}
```

现在这段代码有完整的类型保护，任何使用错误都会在编写时被IDE发现。

## 3.5 类：把数据和功能打包

### 3.5.1 类的基本结构

TypeScript的class语法与JavaScript ES6相同，但增加了类型支持：

```typescript
class User {
    // 属性
    name: string;
    email: string;
    private age: number;  // 私有属性，外部不能访问
    protected token: string; // 受保护属性，子类可以访问

    // 构造函数
    constructor(name: string, email: string, age: number) {
        this.name = name;
        this.email = email;
        this.age = age;
        this.token = this.generateToken();
    }

    // 方法
    greet(): string {
        return `你好，我是${this.name}！`;
    }

    // 私有方法
    private generateToken(): string {
        return Math.random().toString(36).substring(2);
    }

    // Getter
    getAge(): number {
        return this.age;
    }
}

// 创建实例
const user = new User("张三", "zhang@example.com", 25);
console.log(user.greet());    // "你好，我是张三！"
console.log(user.name);        // "张三"
// user.age;                   // ✗ 错误！私有属性不能直接访问
```

### 3.5.2 访问修饰符

TypeScript提供三种访问修饰符：

| 修饰符 | 访问范围 |
|--------|----------|
| `public` | 所有人可访问（默认） |
| `private` | 仅本类可访问 |
| `protected` | 本类及子类可访问 |

### 3.5.3 类的继承

```typescript
// 基类
class Animal {
    name: string;
    constructor(name: string) {
        this.name = name;
    }
    speak(): void {
        console.log(`${this.name}发出声音`);
    }
}

// 继承类
class Dog extends Animal {
    breed: string;

    constructor(name: string, breed: string) {
        super(name);  // 调用父类构造函数
        this.breed = breed;
    }

    // 重写父类方法
    override speak(): void {
        console.log(`${this.name}汪汪叫`);
    }

    // 新增方法
    fetch(): void {
        console.log(`${this.name}去捡球`);
    }
}

const dog = new Dog("旺财", "金毛");
dog.speak();   // "旺财汪汪叫"
dog.fetch();   // "旺财去捡球"
```

### 3.5.4 接口实现类

类可以实现一个或多个接口：

```typescript
// 定义接口
interface Printable {
    print(): void;
}

interface Exportable {
    export(): string;
}

// 实现多个接口
class Report implements Printable, Exportable {
    title: string;
    content: string;

    constructor(title: string, content: string) {
        this.title = title;
        this.content = content;
    }

    print(): void {
        console.log(`打印报告: ${this.title}`);
    }

    export(): string {
        return JSON.stringify({ title: this.title, content: this.content });
    }
}
```

### 3.5.5 抽象类

抽象类不能直接实例化，只能被继承：

```typescript
abstract class Shape {
    abstract calculateArea(): number;  // 抽象方法，子类必须实现

    describe(): void {
        console.log(`这是一个${this.constructor.name}`);
    }

    // 抽象类可以有具体方法
    getInfo(): string {
        return `面积: ${this.calculateArea()}`;
    }
}

class Circle extends Shape {
    radius: number;

    constructor(radius: number) {
        super();
        this.radius = radius;
    }

    calculateArea(): number {
        return Math.PI * this.radius * this.radius;
    }
}

class Rectangle extends Shape {
    width: number;
    height: number;

    constructor(width: number, height: number) {
        super();
        this.width = width;
        this.height = height;
    }

    calculateArea(): number {
        return this.width * this.height;
    }
}

const circle = new Circle(5);
const rect = new Rectangle(4, 6);

console.log(circle.calculateArea());  // 78.54
console.log(rect.calculateArea());    // 24
circle.describe();                    // "这是一个Circle"
```

### 3.5.6 类的实用技巧

**只读属性初始化**

```typescript
class User {
    readonly id: string;
    readonly createdAt: Date;

    constructor(name: string) {
        this.id = crypto.randomUUID();
        this.createdAt = new Date();
        // this.createdAt = new Date("2024-01-01"); // ✗ 错误！只读属性不能再次赋值
    }
}

const user = new User("张三");
console.log(user.id);        // ✓ 可以读取
// user.id = "new-id";       // ✗ 错误！只读属性不能修改
```

**参数属性（Parameter Properties）**

用更少的代码定义属性：

```typescript
// 传统写法
class User {
    name: string;
    age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
}

// 参数属性写法（更简洁）
class User2 {
    constructor(
        public name: string,
        public age: number,
        private password: string  // private也能用参数属性
    ) {}
}

const user = new User2("张三", 25, "secret");
console.log(user.name);      // "张三"
console.log(user.age);       // 25
// console.log(user.password); // ✗ 错误！private属性不能访问
```

**静态属性和方法**

不创建实例就能访问的成员：

```typescript
class MathHelper {
    static PI = 3.14159;

    static calculateCircleArea(radius: number): number {
        return this.PI * radius * radius;
    }

    static max(a: number, b: number): number {
        return a > b ? a : b;
    }
}

// 直接通过类名访问
console.log(MathHelper.PI);                    // 3.14159
console.log(MathHelper.calculateCircleArea(5)); // 78.54
console.log(MathHelper.max(3, 7));             // 7
```

**getter和setter**

控制属性的访问和修改：

```typescript
class User {
    private _name: string = "";
    private _age: number = 0;

    get name(): string {
        return this._name;
    }

    set name(value: string) {
        if (value.length < 2) {
            throw new Error("名字长度至少2个字符");
        }
        this._name = value;
    }

    get age(): number {
        return this._age;
    }

    set age(value: number) {
        if (value < 0 || value > 150) {
            throw new Error("年龄必须在0-150之间");
        }
        this._age = value;
    }
}

const user = new User();
user.name = "张三";  // 调用setter
console.log(user.name); // "张三"  调用getter

user.age = 25;
user.age = -5;  // 抛出错误：年龄必须在0-150之间
```

## 3.6 泛型：让代码更灵活

### 3.6.1 为什么需要泛型

假设你要写一个返回数组第一个元素的函数：

```typescript
// 用any类型（丢失类型信息）
function getFirst(arr: any[]): any {
    return arr[0];
}

const first = getFirst([1, 2, 3]);  // 返回 number，但类型是 any
// first.toUpperCase();  // ✗ 不报错，但运行时可能出问题
```

用泛型可以保持类型安全：

```typescript
// 使用泛型 T 表示任意类型
function getFirst<T>(arr: T[]): T | undefined {
    return arr[0];
}

const first = getFirst([1, 2, 3]);    // T 被推断为 number
// first.toUpperCase();  // ✓ 编译时报错！number没有toUpperCase

const firstStr = getFirst(["a", "b"]); // T 被推断为 string
firstStr.toUpperCase();                 // ✓ 正确
```

### 3.6.2 泛型函数

```typescript
// 交换两个值
function swap<T, U>(tuple: [T, U]): [U, T] {
    return [tuple[1], tuple[0]];
}

const swapped = swap([1, "hello"]);  // [string, number]
console.log(swapped);  // ["hello", 1]

// 查找数组中的元素
function find<T>(arr: T[], predicate: (item: T) => boolean): T | undefined {
    return arr.find(predicate);
}

const numbers = [1, 2, 3, 4, 5];
const even = find(numbers, n => n % 2 === 0);
console.log(even);  // 2
```

### 3.6.3 泛型接口

```typescript
// 泛型响应接口
interface ApiResponse<T> {
    code: number;
    message: string;
    data: T;
}

// 使用泛型接口
interface UserData {
    id: number;
    name: string;
}

const response: ApiResponse<UserData> = {
    code: 200,
    message: "成功",
    data: {
        id: 1,
        name: "张三"
    }
};
```

### 3.6.4 泛型约束

有时候需要对泛型类型进行约束：

```typescript
// 约束T必须有length属性
interface Lengthwise {
    length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);
    return arg;
}

logLength("hello");      // ✓ 字符串有length
logLength([1, 2, 3]);    // ✓ 数组有length
logLength({ length: 10 }); // ✓ 对象有length
// logLength(123);        // ✗ 错误！数字没有length

// 约束T必须是另一个类型的键
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const user = { name: "张三", age: 25 };
const name = getProperty(user, "name");  // string
const age = getProperty(user, "age");    // number
// getProperty(user, "email");           // ✗ 错误！user没有email属性
```

### 3.6.5 泛型类

```typescript
class Stack<T> {
    private items: T[] = [];

    push(item: T): void {
        this.items.push(item);
    }

    pop(): T | undefined {
        return this.items.pop();
    }

    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }

    isEmpty(): boolean {
        return this.items.length === 0;
    }

    size(): number {
        return this.items.length;
    }
}

// 使用泛型类
const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
numberStack.push(3);
console.log(numberStack.pop());  // 3
console.log(numberStack.size()); // 2

const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
console.log(stringStack.pop());  // "world"
```

### 3.6.6 泛型在实际开发中的应用

**Promise泛型**

```typescript
// API返回类型定义
interface ApiResponse<T> {
    code: number;
    message: string;
    data: T;
}

// 用户数据类型
interface User {
    id: number;
    name: string;
}

// 模拟API调用
async function fetchUser(id: number): Promise<ApiResponse<User>> {
    // 实际项目中这里会发送HTTP请求
    return {
        code: 200,
        message: "success",
        data: { id, name: "张三" }
    };
}

// 使用
fetchUser(1).then(response => {
    console.log(response.data.name);  // 自动知道是string类型
});
```

**Map和Set泛型**

```typescript
// Map泛型
const userMap = new Map<string, User>();
userMap.set("zhangsan", { id: 1, name: "张三" });
userMap.set("lisi", { id: 2, name: "李四" });

const zhangsan = userMap.get("zhangsan");
if (zhangsan) {
    console.log(zhangsan.name);  // 类型安全！
}

// Set泛型
const uniqueNumbers = new Set<number>();
uniqueNumbers.add(1);
uniqueNumbers.add(2);
uniqueNumbers.add(1);  // 不会添加，Set自动去重

console.log(uniqueNumbers.size);  // 2
```

## 3.7 本章成果：看懂ArkTS代码

### 3.7.1 ArkTS代码解读

现在你已经掌握了TypeScript的核心知识。ArkTS是TypeScript的扩展，所以这些知识完全可以迁移过去。来看一个典型的ArkTS组件：

```typescript
// ArkTS 组件示例（现在应该能看懂了）
@Observed
class Person {
    name: string;
    age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
}

@Component
struct UserCard {
    @ObjectLink person: Person;
    @State isExpanded: boolean = false;

    build() {
        Column() {
            Text(this.person.name)
                .fontSize(20)
                .fontWeight(FontWeight.Bold)

            if (this.isExpanded) {
                Text(`年龄: ${this.person.age}`)
                    .fontSize(16)
            }
        }
        .onClick(() => {
            this.isExpanded = !this.isExpanded;
        })
    }
}
```

**你现在的理解**：
- `@Observed` 是一个装饰器（TypeScript/TS装饰器语法）
- `class Person` 是一个带类型注解的类
- `@State` 和 `@ObjectLink` 是ArkTS特有的状态管理装饰器
- `build()` 方法返回UI结构（这是ArkTS声明式UI的核心）

### 3.7.2 从TypeScript到ArkTS的知识映射

| TypeScript | ArkTS | 说明 |
|------------|-------|------|
| class | class | 类定义完全相同 |
| interface | interface | 接口定义完全相同 |
| `: type` | `: type` | 类型注解语法相同 |
| `<T>` 泛型 | `<T>` 泛型 | 泛型语法相同 |
| `@decorator` | `@decorator` | 装饰器语法相同 |
| - | `@Component` | ArkUI组件装饰器 |
| - | `@State` | 组件状态装饰器 |
| - | `@Prop` | 属性传递装饰器 |

### 3.7.3 实战：迁移一个工具函数

假设你有这样的JavaScript工具函数：

```javascript
// JavaScript 版本
function formatDate(date, format) {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');

    return format
        .replace('YYYY', year)
        .replace('MM', month)
        .replace('DD', day);
}
```

用TypeScript重写：

```typescript
// TypeScript 版本
interface DateFormatOptions {
    year?: boolean;
    month?: boolean;
    day?: boolean;
}

function formatDate(
    date: Date,
    format: string,
    options?: DateFormatOptions
): string {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');

    let result = format;
    if (options?.year !== false) {
        result = result.replace('YYYY', String(year));
    }
    if (options?.month !== false) {
        result = result.replace('MM', month);
    }
    if (options?.day !== false) {
        result = result.replace('DD', day);
    }

    return result;
}

// 使用
const now = new Date();
console.log(formatDate(now, 'YYYY-MM-DD'));
console.log(formatDate(now, 'YYYY/MM/DD'));
console.log(formatDate(now, 'DD.MM.YYYY', { year: false }));
```

这就是TypeScript的力量——类型安全、可选参数、更好的代码提示。

## 本章小结

本章我们学习了TypeScript的核心知识：

- **JavaScript的"自由"代价**：类型混乱导致难以维护
- **TypeScript的价值**：把错误提前到编译时发现
- **类型注解**：`: string`、`number`、`boolean`、`Array<T>`
- **接口**：定义对象的结构蓝图
- **类**：封装数据和方法，支持继承和访问控制
- **泛型**：让代码更灵活，同时保持类型安全
- **与ArkTS的关系**：TypeScript是ArkTS的基础

掌握了这些知识，你已经具备了阅读ArkTS代码的能力。下一章我们将学习**组件化思维**，理解现代UI开发的核心思想。

---

**思考与练习**

**第一部分：概念理解**

1. 为什么说TypeScript能让错误"提前发现"？它是如何做到的？

2. 解释以下概念的区别：
   - `interface` 和 `type`
   - `extends` 和 `implements`
   - `T[]` 和 `Array<T>`
   - `public`、`private`、`protected`

3. 什么情况下应该使用泛型？举出一个实际场景的例子。

**第二部分：代码练习**

4. 把下面JavaScript代码改成TypeScript，要求添加适当的类型注解：

```javascript
function processUser(user, isActive) {
    if (isActive) {
        return { ...user, status: 'active' };
    }
    return { ...user, status: 'inactive' };
}
```

5. 设计一个泛型函数 `groupBy`，可以将数组按某个属性分组：

```typescript
// 期望用法
const users = [
    { name: '张三', role: 'admin' },
    { name: '李四', role: 'user' },
    { name: '王五', role: 'admin' }
];

const grouped = groupBy(users, 'role');
// 结果: { admin: [...], user: [...] }
```

6. 设计一个类 `MyArray`，包含以下方法：
   - `add(item)`：添加元素
   - `remove(index)`：删除指定位置元素
   - `get(index)`：获取指定位置元素
   - `size()`：返回数组长度

**第三部分：实战应用**

7. 为一个"笔记应用"设计完整的数据类型系统，包括：
   - 笔记（Note）
   - 笔记本（Notebook）
   - 标签（Tag）
   - 用户（User）

要求：
- 笔记必须属于一个笔记本
- 笔记可以有多个标签
- 用户可以有多个笔记本

8. 用TypeScript实现一个简易的购物车系统：
   - 添加商品到购物车
   - 从购物车移除商品
   - 计算购物车总价
   - 应用折扣码

**参考答案**

1. TypeScript在编译时会检查类型，发现类型不匹配立即报错；JavaScript只在运行时才可能出错。

2. 参考答案：
   - `interface` vs `type`：interface更适合定义对象结构，type更适合定义联合类型、原始类型别名
   - `extends` vs `implements`：extends用于类继承类或接口继承接口，implements用于类实现接口
   - `T[]` vs `Array<T>`：两者等价，但泛型形式支持更多操作
   - `public/private/protected`：分别表示公开/私有/受保护的访问级别

3. 泛型适用于需要编写可复用组件的场景，例如：数据结构（栈、队列、链表）、工具函数（数组操作）、API响应类型等。

4. 参考答案：

```typescript
interface User {
    name: string;
    email?: string;
    age?: number;
}

function processUser(user: User, isActive: boolean): User {
    return {
        ...user,
        status: isActive ? 'active' : 'inactive'
    };
}
```

5. 参考答案：

```typescript
function groupBy<T>(array: T[], key: keyof T): Record<string, T[]> {
    return array.reduce((result, item) => {
        const groupKey = String(item[key]);
        if (!result[groupKey]) {
            result[groupKey] = [];
        }
        result[groupKey].push(item);
        return result;
    }, {} as Record<string, T[]>);
}
```

6. 参考答案：

```typescript
class MyArray<T> {
    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    remove(index: number): boolean {
        if (index < 0 || index >= this.items.length) {
            return false;
        }
        this.items.splice(index, 1);
        return true;
    }

    get(index: number): T | undefined {
        return this.items[index];
    }

    size(): number {
        return this.items.length;
    }
}
```

7. 参考答案（数据结构设计）：

```typescript
interface Tag {
    id: string;
    name: string;
    color: string;
}

interface Note {
    id: string;
    title: string;
    content: string;
    notebookId: string;
    tags: Tag[];
    createdAt: Date;
    updatedAt: Date;
}

interface Notebook {
    id: string;
    name: string;
    description?: string;
    noteIds: string[];
}

interface User {
    id: string;
    name: string;
    email: string;
    notebooks: Notebook[];
}
```

8. 参考答案（购物车系统）：

```typescript
interface Product {
    id: string;
    name: string;
    price: number;
}

interface CartItem {
    product: Product;
    quantity: number;
}

class ShoppingCart {
    private items: CartItem[] = [];
    private discountCodes: Record<string, number> = {
        "SAVE10": 0.1,
        "SAVE20": 0.2
    };

    addItem(product: Product, quantity: number = 1): void {
        const existing = this.items.find(item => item.product.id === product.id);
        if (existing) {
            existing.quantity += quantity;
        } else {
            this.items.push({ product, quantity });
        }
    }

    removeItem(productId: string): boolean {
        const index = this.items.findIndex(item => item.product.id === productId);
        if (index >= 0) {
            this.items.splice(index, 1);
            return true;
        }
        return false;
    }

    getTotal(): number {
        return this.items.reduce((sum, item) => {
            return sum + item.product.price * item.quantity;
        }, 0);
    }

    applyDiscount(code: string): boolean {
        const discount = this.discountCodes[code];
        if (discount) {
            const total = this.getTotal();
            return total * (1 - discount);
        }
        return this.getTotal();
    }

    getItemCount(): number {
        return this.items.reduce((sum, item) => sum + item.quantity, 0);
    }
}
```
