# 第10章 ArkTS声明式UI核心——用代码"画"出界面

> 本章学习目标：深入理解ArkTS声明式UI的开发范式，掌握组件、状态管理、渲染机制等核心概念。学完本章后，你能理解声明式UI的工作原理，并能够设计响应式UI结构。

## 10.1 声明式UI的革命

### 10.1.1 从命令式到声明式

在正式学习之前，我们先理解声明式UI为什么重要。

**打个比方：点菜 vs 炒菜**

想象你要做一盘番茄炒蛋：

**命令式编程（传统方式）**：
> "去冰箱拿出番茄，洗干净，切成小块。拿两个鸡蛋，打散。热锅倒油，先炒鸡蛋，再加番茄，翻炒两分钟，加盐，出锅装盘。"

**声明式编程（ArkTS方式）**：
> "给我一盘番茄炒蛋。"——然后厨师去做。

在命令式编程中，你需要描述"怎么做"（how）；在声明式编程中，你只需描述"要什么"（what）。

**再打个比方：装修房子**

- **命令式**：你告诉工人"先刷墙，再铺地板，最后装灯"，每一步都要指挥。
- **声明式**：你拿出一张设计图，说"我要这样的效果"，工人自己安排怎么做。

```
传统UI开发（命令式）：
    状态变化 → 手动查找UI元素 → 手动更新UI
    │
    ├── 问题：代码散落各处
    ├── 问题：状态和UI容易不同步
    ├── 问题：复杂界面维护困难
    └── 问题：团队协作时容易冲突

声明式UI（ArkTS）：
    状态变化 → 自动更新UI
    │
    ├── 优势：UI是状态的函数
    ├── 优势：状态即真相来源
    ├── 优势：代码高度内聚
    └── 优势：易于维护和调试
```

### 10.1.2 声明式UI的工作原理

在ArkTS中，UI是状态的函数：

```
┌─────────────────────────────────────────────────────────┐
│                    声明式UI公式                           │
│                                                         │
│                    UI = f(State)                       │
│                                                         │
│         UI由状态决定，状态变 → UI自动更新                  │
└─────────────────────────────────────────────────────────┘
```

**生活化理解**：

把UI想象成一块**广告牌**，状态想象成**LED灯珠的颜色**。当灯珠颜色变化时，广告牌自动显示新的内容。你不需要去"画"新内容，只需要改变灯珠的颜色。

**更技术化的解释**：

在声明式UI中，框架会维护一棵**UI树**（也叫虚拟DOM）。当状态变化时：

1. **检测变化**：框架检测到@State等装饰的变量发生了变化
2. **计算差异**：框架比较新旧两棵UI树的差异（Diff算法）
3. **最小化更新**：只更新发生变化的部分（不是整个界面重绘）

```
状态变化流程：

    状态改变
       ↓
  ┌───────────┐
  │  框架检测到变化  │
  └───────────┘
       ↓
  重新执行build()
       ↓
  ┌───────────┐
  │  计算UI差异(Diff) │
  └───────────┘
       ↓
  只更新变化的部分
       ↓
   用户界面刷新
```

### 10.1.3 声明式UI vs 传统UI

| 维度 | 命令式UI（Android View / iOS UIKit） | 声明式UI（ArkTS / Flutter / SwiftUI） |
|------|-------------------------------------|---------------------------------------|
| **编程方式** | 描述"如何做" | 描述"做什么" |
| **状态管理** | 分散在各处 | 集中管理 |
| **UI更新** | 手动调用更新方法 | 自动响应状态变化 |
| **代码量** | 较多 | 较少 |
| **调试难度** | 较难 | 较易 |
| **学习曲线** | 平缓 | 陡峭但值得 |
| **性能** | 可控性强 | 依赖框架优化 |
| **跨平台** | 难 | 易 |

### 10.1.4 ArkUI框架简介

ArkUI是HarmonyOS的官方UI框架，采用ArkTS语言编写。

```
ArkUI框架架构：

    ┌─────────────────────────────────┐
    │         应用层（你的代码）         │
    │    @Component, @State, build()  │
    └─────────────────────────────────┘
                   ↓
    ┌─────────────────────────────────┐
    │        ArkUI框架层                │
    │   状态管理 / 渲染引擎 / 动画系统  │
    └─────────────────────────────────┘
                   ↓
    ┌─────────────────────────────────┐
    │       渲染引擎层                  │
    │   Skia / OpenGL / Vulkan       │
    └─────────────────────────────────┘
                   ↓
    ┌─────────────────────────────────┐
    │         硬件层                    │
    │       屏幕、GPU                  │
    └─────────────────────────────────┘
```

## 10.2 组件：UI的积木

### 10.2.1 什么是组件

组件（Component）是ArkTS中最基本的UI单元。你可以把它想象成一块**乐高积木**——每块积木有自己的形状和功能，多块积木组合在一起就能搭出复杂的建筑。

```
┌─────────────┐
│   按钮组件   │
│   Button    │
└─────────────┘
       ↓
┌─────────────────────────────┐
│      组合成一个界面           │
│  ┌─────┐  ┌─────┐  ┌─────┐ │
│  │组件A│  │组件B│  │组件C│ │
│  └─────┘  └─────┘  └─────┘ │
│  ┌───────────────────────┐  │
│  │      组件D（列表）     │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

**组件的核心特点**：

| 特点 | 说明 |
|------|------|
| **可复用** | 一次定义，多处使用 |
| **可组合** | 小组件组合成大组件 |
| **独立** | 组件内部状态不影响外部 |
| **可测试** | 单独测试每个组件 |

### 10.2.2 系统组件 vs 自定义组件

ArkTS提供两类组件：

| 类型 | 说明 | 示例 |
|------|------|------|
| **系统组件** | 平台内置的UI组件 | Text、Button、Image、List |
| **自定义组件** | 开发者自己封装的组件 | UserCard、ProductItem |

**系统组件示例**：

```typescript
// 最简单的系统组件使用
Column() {
  Text('Hello HarmonyOS')
  Button('点击我')
  Image($r('app.media.logo'))
}
```

### 10.2.3 @Component装饰器

在ArkTS中，自定义组件使用`@Component`装饰器标记：

```typescript
@Component
struct MyComponent {
  // 组件的内部状态
  @State count: number = 0

  build() {
    // 在build()方法中描述UI结构
    Column() {
      Text(`计数: ${this.count}`)
      Button('增加')
        .onClick(() => {
          this.count++
        })
    }
  }
}
```

**@Component的关键规则**：

| 规则 | 说明 |
|------|------|
| build()必须返回UI | build()是组件的"画布" |
| 只能有一个根节点 | build()返回的必须是一个组件 |
| 状态在build外声明 | 响应式状态要用装饰器标记 |

### 10.2.4 组件的内部结构

一个完整的组件结构如下：

```
┌─────────────────────────────────────────────┐
│              @Component                      │
│  ┌─────────────────────────────────────────┐ │
│  │         状态变量区（数据层）              │ │
│  │  @State count: number = 0               │ │
│  │  @Prop title: string                    │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │         build()方法（视图层）            │ │
│  │  return Column() {                      │ │
│  │    Text(...)                            │ │
│  │    Button(...)                          │ │
│  │  }                                      │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │         其他方法（逻辑层）               │ │
│  │  aboutToAppear() { ... }                │ │
│  │  aboutToDisappear() { ... }             │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

### 10.2.5 @Entry装饰器

`@Entry`标记一个组件是**页面入口**。一个页面必须有且仅有一个`@Entry`组件。

```typescript
@Entry  // 标记这是页面入口
@Component
struct IndexPage {
  @State message: string = 'Hello'

  build() {
    Column() {
      Text(this.message)
    }
  }
}
```

**@Entry vs @Component**：

| 装饰器 | 作用 | 数量限制 |
|--------|------|----------|
| @Component | 标记这是一个组件 | 一个文件可以有多个 |
| @Entry | 标记这是页面入口 | 一个文件只能有一个 |

### 10.2.6 struct关键字

在ArkTS中，组件使用`struct`定义（而不是`class`）：

```typescript
// ✅ 正确：使用struct
@Component
struct MyComponent {
  build() {
    // ...
  }
}

// ❌ 错误：不能使用class
@Component
class MyComponent {  // 编译错误！
  build() {
    // ...
  }
}
```

**为什么用struct而不是class？**

`struct`是值类型（类似C语言的结构体），`class`是引用类型。使用`struct`可以：
1. 避免不必要的引用共享
2. 提高渲染性能
3. 让状态管理更可预测

## 10.3 状态管理：数据的响应式

### 10.3.1 为什么需要状态管理

状态管理是声明式UI的核心。想象一个购物车应用：

- 用户点击"加入购物车" → 购物车数量+1
- 如果状态没有正确更新 → UI显示的数量还是旧的
- 用户会困惑："我明明加了，为什么没变？"

**状态管理解决的问题**：
1. **数据从哪里来** — 状态的来源和初始化
2. **数据如何传递** — 父子组件间如何共享数据
3. **数据变化了怎么办** — 状态变化时如何触发UI更新

### 10.3.2 @State：组件内部状态

`@State`是最基本的状态装饰器，用于组件**内部**的状态管理。

**使用场景**：组件自己使用、自己修改的数据。

```typescript
@Component
struct Counter {
  // @State标记：count是响应式状态
  // 当count变化时，UI会自动重新渲染
  @State count: number = 0

  build() {
    Column() {
      // UI显示count的值
      Text(`当前计数: ${this.count}`)
        .fontSize(24)
        .margin({ bottom: 20 })

      Row({ space: 20 }) {
        Button('-')
          .onClick(() => {
            this.count--  // 修改状态，UI自动更新
          })

        Button('+')
          .onClick(() => {
            this.count++
          })
      }
    }
  }
}
```

**@State的注意事项**：

| 注意事项 | 说明 |
|---------|------|
| 必须初始化 | @State变量必须有初始值 |
| 只能在组件内使用 | @State不能用于普通类 |
| 变化才会触发更新 | 如果新值等于旧值，不会触发更新 |

**生活化理解**：`@State`就像你的**私人钱包**，只有你自己能用，钱包里的钱变了你自然知道。

### 10.3.3 @Prop：父到子的单向传递

`@Prop`用于从父组件接收数据，特点是**单向传递**（父→子），子组件**不能直接修改**。

```typescript
// 父组件
@Component
struct ParentComponent {
  @State parentName: string = '张三'

  build() {
    Column() {
      Text(`父组件: ${this.parentName}`)

      // 传递给子组件
      ChildComponent({ name: this.parentName })
    }
  }
}

// 子组件
@Component
struct ChildComponent {
  // @Prop：接收父组件传递的数据
  @Prop name: string

  build() {
    Text(`子组件收到: ${this.name}`)
  }
}
```

**特点**：
- 数据从父组件流向子组件
- 子组件只能"看"不能"改"
- 如果父组件的数据变了，子组件会自动更新

### 10.3.4 @Link：双向数据绑定

`@Link`用于父子组件之间的**双向绑定**，子组件可以修改数据，并且这个修改会反映到父组件。

```typescript
// 父组件
@Component
struct ParentComponent {
  @State parentScore: number = 0

  build() {
    Column() {
      Text(`父组件分数: ${this.parentScore}`)

      // 使用$传递引用（不是复制值）
      ChildComponent({ score: $parentScore })
    }
  }
}

// 子组件
@Component
struct ChildComponent {
  // @Link：双向数据绑定
  @Link score: number

  build() {
    Column() {
      Text(`子组件分数: ${this.score}`)

      Button('加分')
        .onClick(() => {
          this.score++  // 修改Link，会同时修改父组件的值
        })
    }
  }
}
```

**重要提示**：使用@Link时，父组件传递参数要用`$`前缀，表示传递**引用**而不是**值**。

**@State vs @Prop vs @Link 对比**：

| 装饰器 | 方向 | 子组件能修改吗 | 使用场景 |
|--------|------|---------------|----------|
| @State | 组件私有 | ✅ 能 | 组件自己的数据 |
| @Prop | 父→子 | ❌ 不能 | 显示父组件传来的数据 |
| @Link | 双向绑定 | ✅ 能 | 父子组件共享数据 |

### 10.3.5 @Provide和@Consume：跨层级数据共享

当组件嵌套较深时，一层层传递数据会很麻烦。`@Provide`和`@Consume`提供了一种**跨层级**的数据共享方式。

```
层级结构：
    App
      └── Page
            └── Content
                  └── DeepChild  ← 需要访问App的数据

传统方式：Page → Content → DeepChild（一层层传）
@Provide/@Consume：App直接提供，DeepChild直接消费
```

**使用示例**：

```typescript
// 祖先组件
@Component
struct GrandParent {
  // @Provide：提供数据给后代组件
  @Provide theme: string = 'dark'

  build() {
    Column() {
      Text(`当前主题: ${this.theme}`)

      ParentComponent()
    }
  }
}

// 中间组件（不需要用，但必须包含子组件）
@Component
struct ParentComponent {
  build() {
    // ParentComponent不关心theme
    // 它只是一个"容器"
    ChildComponent()
  }
}

// 后代组件
@Component
struct ChildComponent {
  // @Consume：消费祖先组件提供的数据
  @Consume theme: string

  build() {
    Column() {
      Text(`子组件使用主题: ${this.theme}`)

      Button('切换主题')
        .onClick(() => {
          this.theme = this.theme === 'dark' ? 'light' : 'dark'
        })
    }
  }
}
```

### 10.3.6 @Observed和@ObjectLink：对象状态监听

当状态是一个**对象或数组**时，需要使用`@Observed`和`@ObjectLink`来监听对象内部的变化。

```typescript
// 定义一个被观察的类
@Observed
class UserInfo {
  name: string
  age: number

  constructor(name: string, age: number) {
    this.name = name
    this.age = age
  }
}

// 父组件
@Component
struct ParentComponent {
  @State userInfo: UserInfo = new UserInfo('张三', 25)

  build() {
    Column() {
      // 传递对象给子组件
      ChildComponent({ user: this.userInfo })

      Button('改名字')
        .onClick(() => {
          this.userInfo.name = '李四'  // 对象内部变化
        })
    }
  }
}

// 子组件
@Component
struct ChildComponent {
  // @ObjectLink：监听对象内部的变化
  @ObjectLink user: UserInfo

  build() {
    Column() {
      Text(`姓名: ${this.user.name}`)
      Text(`年龄: ${this.user.age}`)
    }
  }
}
```

### 10.3.7 @StorageLink和@StorageProp：应用级状态管理

`@StorageLink`和`@StorageProp`用于**应用级**的状态管理，数据会持久化到本地存储（PersistentStorage）。

**使用场景**：需要跨页面、跨组件持久化的数据，比如用户设置、登录状态等。

```typescript
// 首先，在应用入口处定义持久化数据
// 在EntryAbility.ts中：
// PersistentStorage.persistProp('theme', 'light')

@Entry
@Component
struct SettingsPage {
  // @StorageLink：双向同步到应用存储
  @StorageLink('theme') theme: string = 'light'

  // @StorageProp：单向同步到应用存储
  @StorageProp('version') version: string = '1.0.0'

  build() {
    Column() {
      Text(`当前主题: ${this.theme}`)
      Text(`应用版本: ${this.version}`)

      Button('切换主题')
        .onClick(() => {
          this.theme = this.theme === 'light' ? 'dark' : 'light'
          // 会自动保存到本地存储，应用重启后依然有效
        })
    }
  }
}
```

**@StorageLink vs @StorageProp**：

| 装饰器 | 同步方向 | 可修改 | 使用场景 |
|--------|---------|--------|----------|
| @StorageLink | 双向 | ✅ 能 | 需要修改的持久化数据 |
| @StorageProp | 单向（存储→内存） | ❌ 不能 | 只读的持久化数据 |

### 10.3.8 所有状态装饰器对比

| 装饰器 | 作用范围 | 持久化 | 使用场景 |
|--------|---------|--------|----------|
| @State | 组件内 | ❌ | 组件私有状态 |
| @Prop | 父子组件 | ❌ | 父→子单向传递 |
| @Link | 父子组件 | ❌ | 父子双向绑定 |
| @Provide/@Consume | 跨层级 | ❌ | 跨组件共享 |
| @Observed/@ObjectLink | 对象/数组 | ❌ | 监听对象变化 |
| @StorageLink | 应用级 | ✅ | 需要持久化的状态 |
| @StorageProp | 应用级 | ✅ | 只读的持久化状态 |

## 10.4 构建器：高效构建UI

### 10.4.1 @Builder基本用法

`@Builder`是一种**封装UI代码**的方式，类似于其他语言中的"宏"或"模板"。

**使用场景**：当某段UI代码需要重复使用时，用@Builder封装。

```typescript
@Component
struct CardBuilder {
  @Builder
  Card(title: string, content: string) {
    Column() {
      Text(title)
        .fontSize(20)
        .fontWeight(FontWeight.Bold)

      Text(content)
        .fontSize(14)
        .fontColor('#666666')
    }
    .padding(16)
    .backgroundColor('#F5F5F5')
    .borderRadius(8)
  }

  build() {
    Column({ space: 12 }) {
      // 多次调用@Builder
      this.Card('标题1', '内容1')
      this.Card('标题2', '内容2')
      this.Card('标题3', '内容3')
    }
    .width('100%')
    .padding(16)
  }
}
```

### 10.4.2 @Builder参数传递

@Builder支持**值传递**和**引用传递**：

```typescript
@Component
struct BuilderDemo {
  @State message: string = 'Hello'

  @Builder
  // 普通参数：值传递（子组件修改不影响父组件）
  SimpleBuilder(param: string) {
    Text(param)
  }

  @Builder
  // $修饰：引用传递（可以双向同步）
  LinkBuilder($param: string) {
    Column() {
      Text($param)
      Button('修改')
        .onClick(() => {
          $param = '被修改了'  // 可以修改引用
        })
    }
  }

  build() {
    Column() {
      this.SimpleBuilder('普通参数')
      this.LinkBuilder(this.message)  // 需要父组件传递$xxx
    }
  }
}
```

### 10.4.3 @BuilderParam：插槽机制

`@BuilderParam`类似于Vue中的**插槽**（slot），允许在组件中预留"占位符"，让父组件决定内部内容。

```typescript
// 定义一个卡片组件，留出插槽
@Component
struct Card {
  @BuilderParam content: () => void  // 插槽

  build() {
    Column() {
      // 卡片头部
      Text('卡片标题')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)

      Divider()

      // 插槽位置：父组件决定这里放什么
      this.content()
    }
    .padding(16)
    .borderWidth(1)
    .borderColor('#E0E0E0')
    .borderRadius(8)
  }
}

// 父组件使用插槽
@Component
struct Parent {
  build() {
    Column() {
      // 使用Card，传入插槽内容
      Card() {
        Text('这是插槽内的内容')
      }

      Card() {
        Column() {
          Text('可以放复杂内容')
          Image($r('app.media.example'))
        }
      }
    }
  }
}
```

## 10.5 渲染控制：条件与循环

### 10.5.1 条件渲染

ArkTS使用`if/else`语法进行条件渲染：

```typescript
@Component
struct ConditionalDemo {
  @State isLoggedIn: boolean = false
  @State userName: string = ''

  build() {
    Column() {
      if (this.isLoggedIn) {
        // 已登录状态
        this.LoggedInView()
      } else {
        // 未登录状态
        this.NotLoggedInView()
      }
    }
  }

  @Builder
  LoggedInView() {
    Column() {
      Text(`欢迎回来, ${this.userName}`)
        .fontSize(20)

      Button('退出登录')
        .onClick(() => {
          this.isLoggedIn = false
        })
    }
  }

  @Builder
  NotLoggedInView() {
    Column() {
      Text('请先登录')
        .fontSize(20)

      TextInput({ placeholder: '输入用户名' })
        .onChange((value: string) => {
          this.userName = value
        })

      Button('登录')
        .onClick(() => {
          this.isLoggedIn = true
        })
    }
  }
}
```

### 10.5.2 列表渲染

使用`ForEach`渲染列表：

```typescript
@Component
struct ListDemo {
  @State fruits: string[] = ['苹果', '香蕉', '橙子', '葡萄']

  build() {
    Column() {
      Text('水果列表')
        .fontSize(24)
        .fontWeight(FontWeight.Bold)

      List() {
        // ForEach：遍历数组，渲染每个元素
        ForEach(this.fruits, (fruit: string, index: number) => {
          ListItem() {
            Row() {
              Text(`${index + 1}.`)
                .width(40)

              Text(fruit)
                .layoutWeight(1)

              Button('删除')
                .onClick(() => {
                  // 删除对应项
                  this.fruits.splice(index, 1)
                })
            }
            .padding(12)
            .borderWidth({ bottom: 1 })
            .borderColor('#EEEEEE')
          }
        })
      }
      .width('100%')
      .height('70%')
    }
    .width('100%')
    .height('100%')
    .padding(16)
  }
}
```

**ForEach的参数说明**：

```typescript
ForEach(
  arr,              // 第一个参数：数据源（数组）
  itemGenerator,    // 第二个参数：每个元素的UI生成函数
  keyGenerator      // 第三个参数（可选）：唯一key生成函数
)
```

**为什么需要key？**

key用于帮助框架识别哪些元素发生了变化。使用唯一的key可以提高渲染性能，并避免状态错乱。

```typescript
// ✅ 正确：使用唯一ID作为key
ForEach(this.list, (item) => {
  ListItem() {
    Text(item.name)
  }
}, (item) => item.id.toString())  // 使用唯一ID

// ❌ 错误：使用index作为key（删除元素时会出错）
ForEach(this.list, (item, index) => {
  ListItem() {
    Text(item.name)
  }
}, (item, index) => index.toString())  // 不要用index！
```

### 10.5.3 懒加载列表

当列表数据很多时，使用`LazyForEach`进行**懒加载**，只渲染屏幕上可见的项：

```typescript
// 数据源类（需要实现IDataSource接口）
class BasicDataSource implements IDataSource {
  private dataArray: string[] = []
  private listeners: DataChangeListener[] = []

  totalCount(): number {
    return this.dataArray.length
  }

  getData(index: number): string {
    return this.dataArray[index]
  }

  addData(index: number, data: string): void {
    this.dataArray.splice(index, 0, data)
    this.notifyAdd(index)
  }

  registerDataChangeListener(listener: DataChangeListener): void {
    if (this.listeners.indexOf(listener) < 0) {
      this.listeners.push(listener)
    }
  }

  unregisterDataChangeListener(listener: DataChangeListener): void {
    const pos = this.listeners.indexOf(listener)
    if (pos >= 0) {
      this.listeners.splice(pos, 1)
    }
  }

  notifyAdd(index: number): void {
    this.listeners.forEach(listener => {
      listener.onDataAdd(index)
    })
  }
}

// 使用懒加载
@Component
struct LazyListDemo {
  private dataSource: BasicDataSource = new BasicDataSource()

  aboutToAppear() {
    // 模拟加载1000条数据
    for (let i = 0; i < 1000; i++) {
      this.dataSource.addData(i, `水果 ${i + 1}`)
    }
  }

  build() {
    List() {
      // LazyForEach：懒加载，性能更好
      LazyForEach(this.dataSource, (item: string) => {
        ListItem() {
          Text(item)
            .padding(16)
        }
      }, (item: string) => item)  // 第三个参数：唯一标识
    }
  }
}
```

**ForEach vs LazyForEach**：

| 特性 | ForEach | LazyForEach |
|------|---------|-------------|
| 渲染方式 | 全量渲染 | 懒加载（只渲染可见项） |
| 性能 | 数据少时好 | 数据多时好 |
| 使用难度 | 简单 | 较复杂（需要数据源类） |
| 适用场景 | 短列表（<100项） | 长列表（>100项） |

## 10.6 组件生命周期

### 10.6.1 组件生命周期钩子

ArkTS组件有完整的生命周期：

```
组件生命周期图：

    aboutToAppear()
         ↓
       创建完成
         ↓
    onPageShow() ← 页面显示时
         ↓
    ┌─────────────────┐
    │   用户交互中     │ ← onPageHide() 页面隐藏时
    └─────────────────┘
         ↓
    aboutToDisappear()
         ↓
       销毁完成
```

| 生命周期方法 | 调用时机 | 使用场景 |
|-------------|---------|----------|
| `aboutToAppear()` | 组件创建后、build()之前 | 初始化数据、请求网络 |
| `aboutToDisappear()` | 组件销毁前 | 清理资源、取消订阅 |
| `onPageShow()` | 页面每次显示时 | 刷新数据、恢复状态 |
| `onPageHide()` | 页面每次隐藏时 | 保存状态、暂停任务 |

### 10.6.2 生命周期使用示例

```typescript
@Component
struct LifecycleDemo {
  @State data: string = '加载中...'

  // 组件即将显示
  aboutToAppear() {
    console.info('组件即将显示')
    // 通常在这里请求数据
    this.fetchData()
  }

  // 组件即将销毁
  aboutToDisappear() {
    console.info('组件即将销毁')
    // 清理定时器、网络请求等
    this.clearResources()
  }

  // 页面显示
  onPageShow() {
    console.info('页面已显示')
    // 可以在这里刷新数据
  }

  // 页面隐藏
  onPageHide() {
    console.info('页面已隐藏')
    // 可以在这里保存状态
  }

  fetchData() {
    // 模拟网络请求
    setTimeout(() => {
      this.data = '数据加载完成'
    }, 1000)
  }

  clearResources() {
    // 清理工作
    console.info('资源已清理')
  }

  build() {
    Column() {
      Text(this.data)
        .fontSize(20)
    }
  }
}
```

### 10.6.3 自定义组件的生命周期顺序

当多个组件嵌套时，生命周期的调用顺序如下：

```
父组件 aboutToAppear()
    ↓
子组件 aboutToAppear()
    ↓
子组件 build()
    ↓
父组件 build()
    ↓
（用户交互中...）
    ↓
子组件 aboutToDisappear()
    ↓
父组件 aboutToDisappear()
```

## 10.7 样式与属性链

### 10.7.1 链式调用设置样式

在ArkTS中，组件的样式通过**链式调用**设置：

```typescript
Text('Hello HarmonyOS')
  .fontSize(24)           // 设置字体大小
  .fontWeight(FontWeight.Bold)  // 设置字体粗细
  .fontColor('#FF5500')    // 设置字体颜色
  .textAlign(TextAlign.Center)  // 设置文本对齐
  .margin({ top: 10 })     // 设置外边距
```

### 10.7.2 通用属性

所有组件都支持以下通用属性：

| 属性 | 说明 | 示例 |
|------|------|------|
| `width()` | 宽度 | `.width('100%')` / `.width(200)` |
| `height()` | 高度 | `.height('50')` / `.height('100%')` |
| `padding()` | 内边距 | `.padding(16)` / `.padding({ left: 10 })` |
| `margin()` | 外边距 | `.margin({ top: 10, bottom: 20 })` |
| `backgroundColor()` | 背景色 | `.backgroundColor('#F5F5F5')` |
| `border()` | 边框 | `.border({ width: 1, color: '#CCC' })` |
| `borderRadius()` | 圆角 | `.borderRadius(8)` |
| `opacity()` | 透明度 | `.opacity(0.8)` |
| `visibility()` | 可见性 | `.visibility(Visibility.Hidden)` |

### 10.7.3 尺寸单位

在ArkTS中，尺寸有几种单位：

| 单位 | 说明 | 示例 |
|------|------|------|
| 无单位（数字） | vp（虚拟像素） | `width(100)` = 100vp |
| `%` | 百分比 | `width('100%')` |
| `px` | 物理像素 | `width('100px')` |
| `vp` | 虚拟像素 | `width('100vp')` |
| `fp` | 字体像素 | `fontSize('16fp')` |

**vp vs px vs fp**：

- **vp**（Virtual Pixel）：虚拟像素，会根据屏幕密度自动缩放，推荐用于布局
- **px**（Physical Pixel）：物理像素，固定大小，不推荐用于布局
- **fp**（Font Pixel）：字体像素，会根据系统字体大小设置缩放，推荐用于字体

### 10.7.4 通用事件

所有组件都支持以下通用事件：

| 事件 | 触发时机 | 示例 |
|------|---------|------|
| `onClick()` | 点击 | `.onClick(() => {})` |
| `onTouch()` | 触摸 | `.onTouch((event) => {})` |
| `onHover()` | 鼠标悬停 | `.onHover((isHover) => {})` |
| `onFocus()` | 获取焦点 | `.onFocus(() => {})` |
| `onBlur()` | 失去焦点 | `.onBlur(() => {})` |

## 10.8 实战案例：待办事项列表

### 10.8.1 需求分析

我们来实现一个待办事项列表应用，包含以下功能：

| 功能 | 说明 |
|------|------|
| 添加待办 | 输入文本，点击添加 |
| 展示列表 | 显示所有待办事项 |
| 标记完成 | 点击切换完成状态 |
| 删除待办 | 删除不需要的项 |
| 统计显示 | 显示完成进度 |

### 10.8.2 完整代码实现

```typescript
// TodoItem.ets - 单个待办项的数据模型
@Observed
class TodoItem {
  id: number
  content: string
  isCompleted: boolean

  constructor(id: number, content: string) {
    this.id = id
    this.content = content
    this.isCompleted = false
  }
}

// TodoItemComponent.ets - 单个待办项的UI组件
@Component
struct TodoItemComponent {
  @ObjectLink item: TodoItem
  onDelete: (id: number) => void
  onToggle: (id: number) => void

  build() {
    Row() {
      // 复选框：标记完成状态
      Checkbox()
        .select(this.item.isCompleted)
        .onChange((isSelected: boolean) => {
          this.onToggle(this.item.id)
        })

      // 待办内容
      Text(this.item.content)
        .fontSize(16)
        .fontColor(this.item.isCompleted ? '#999999' : '#000000')
        .decoration({
          type: this.item.isCompleted ? TextDecorationType.LineThrough : TextDecorationType.None
        })
        .layoutWeight(1)
        .margin({ left: 12 })

      // 删除按钮
      Button('删除')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor('#FF3B30')
        .borderRadius(4)
        .onClick(() => {
          this.onDelete(this.item.id)
        })
    }
    .width('100%')
    .padding({ top: 12, bottom: 12, left: 16, right: 16 })
    .backgroundColor('#FFFFFF')
  }
}

// TodoListApp.ets - 主页面
@Entry
@Component
struct TodoListApp {
  @State inputText: string = ''
  @State todoList: TodoItem[] = []
  @State nextId: number = 1

  // 添加待办
  addTodo() {
    if (this.inputText.trim() === '') {
      return
    }
    this.todoList.push(new TodoItem(this.nextId++, this.inputText.trim()))
    this.inputText = ''
  }

  // 删除待办
  deleteTodo(id: number) {
    const index = this.todoList.findIndex(item => item.id === id)
    if (index !== -1) {
      this.todoList.splice(index, 1)
    }
  }

  // 切换完成状态
  toggleTodo(id: number) {
    const item = this.todoList.find(item => item.id === id)
    if (item) {
      item.isCompleted = !item.isCompleted
    }
  }

  // 计算完成进度
  getCompletedCount(): number {
    return this.todoList.filter(item => item.isCompleted).length
  }

  // 计算进度百分比
  getProgress(): number {
    if (this.todoList.length === 0) {
      return 0
    }
    return Math.round((this.getCompletedCount() / this.todoList.length) * 100)
  }

  build() {
    Column() {
      // 标题区域
      Text('待办事项')
        .fontSize(28)
        .fontWeight(FontWeight.Bold)
        .width('100%')
        .textAlign(TextAlign.Center)
        .padding({ top: 20, bottom: 16 })

      // 输入区域
      Row({ space: 12 }) {
        TextInput({ placeholder: '输入新的待办事项', text: this.inputText })
          .layoutWeight(1)
          .height(44)
          .onChange((value: string) => {
            this.inputText = value
          })
          .onSubmit(() => {
            this.addTodo()
          })

        Button('添加')
          .height(44)
          .onClick(() => {
            this.addTodo()
          })
      }
      .width('100%')
      .padding({ left: 16, right: 16, bottom: 16 })

      // 统计信息
      Row() {
        Text(`总计: ${this.todoList.length}`)
          .fontSize(14)
          .fontColor('#666666')

        Text(`已完成: ${this.getCompletedCount()}`)
          .fontSize(14)
          .fontColor('#34C759')
          .margin({ left: 20 })

        Text(`进度: ${this.getProgress()}%`)
          .fontSize(14)
          .fontColor('#007AFF')
          .margin({ left: 20 })
      }
      .width('100%')
      .padding({ left: 16, bottom: 12 })

      // 进度条
      Progress({ value: this.getProgress(), total: 100, type: ProgressType.Linear })
        .width('90%')
        .margin({ left: 16, right: 16, bottom: 16 })
        .color('#34C759')

      // 待办列表
      if (this.todoList.length === 0) {
        Column() {
          Text('暂无待办事项')
            .fontSize(16)
            .fontColor('#999999')
            .padding({ top: 40 })
        }
        .width('100%')
      } else {
        List() {
          ForEach(this.todoList, (item: TodoItem) => {
            ListItem() {
              TodoItemComponent({
                item: item,
                onDelete: (id: number) => this.deleteTodo(id),
                onToggle: (id: number) => this.toggleTodo(id)
              })
            }
          }, (item: TodoItem) => item.id.toString())
        }
        .width('100%')
        .layoutWeight(1)
        .divider({ strokeWidth: 1, color: '#EEEEEE' })
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
}
```

### 10.8.3 代码结构解析

```
TodoListApp（主组件）
│
├── 状态
│   ├── inputText: 输入框文本
│   ├── todoList: 待办事项数组
│   └── nextId: 下一个ID
│
├── 方法
│   ├── addTodo(): 添加待办
│   ├── deleteTodo(): 删除待办
│   ├── toggleTodo(): 切换完成状态
│   ├── getCompletedCount(): 统计完成数
│   └── getProgress(): 计算进度百分比
│
└── UI结构
    ├── 标题
    ├── 输入区域（TextInput + Button）
    ├── 统计信息
    ├── 进度条（Progress）
    └── 列表（TodoItemComponent × n）

TodoItemComponent（待办项组件）
│
├── 属性
│   └── @ObjectLink item: TodoItem
│
├── 回调
│   ├── onDelete: 删除回调
│   └── onToggle: 切换回调
│
└── UI结构
    ├── Checkbox（复选框）
    ├── Text（内容）
    └── Button（删除按钮）
```

### 10.8.4 运行效果说明

这个待办事项应用包含以下交互：

1. **添加待办**：在输入框中输入文本，点击"添加"按钮或按回车键
2. **标记完成**：点击复选框，文字会显示删除线，颜色变灰
3. **删除待办**：点击"删除"按钮，该项会从列表中移除
4. **进度跟踪**：顶部会显示总计、已完成数量和进度百分比，还有可视化进度条

## 10.9 常见问题与解决方案

### 10.9.1 状态更新了但UI没变化

**问题原因**：
- 直接修改了对象的属性但没用@Observed/@ObjectLink
- 数组使用了push但组件没有@State

**解决方案**：

```typescript
// ❌ 错误：直接push不会触发更新
this.items.push(newItem)

// ✅ 正确：创建新数组
this.items = [...this.items, newItem]

// 或者使用@Observed装饰器
@Observed
class MyItem {
  value: string
}
```

### 10.9.2 ForEach的key值问题

**问题**：ForEach渲染错乱

**解决方案**：确保key值唯一且稳定

```typescript
// ❌ 错误：使用index作为key，删除时会出错
ForEach(this.list, (item, index) => {
  ListItem() { ... }
}, (item, index) => index)

// ✅ 正确：使用唯一ID作为key
ForEach(this.list, (item) => {
  ListItem() { ... }
}, (item) => item.id.toString())
```

### 10.9.3 父子组件通信混乱

**问题**：不知道该用@Prop还是@Link

**判断方法**：

| 场景 | 用什么 | 原因 |
|------|--------|------|
| 子组件只是"看"父组件的数据 | @Prop | 数据只读 |
| 子组件需要修改数据并同步到父组件 | @Link | 需要双向同步 |
| 多个层级都要访问同一份数据 | @Provide/@Consume | 避免层层传递 |

### 10.9.4 @Builder中不能使用@State

**问题**：在@Builder中直接使用@State变量会报错

**解决方案**：通过参数传递

```typescript
// ❌ 错误：@Builder中不能直接访问@State
@Builder
MyBuilder() {
  Text(this.message)  // 可能报错
}

// ✅ 正确：通过参数传递
@Builder
MyBuilder(message: string) {
  Text(message)
}

// 调用时传入
this.MyBuilder(this.message)
```

## 10.10 性能优化技巧

### 10.10.1 合理使用ForEach和LazyForEach

| 列表长度 | 推荐方案 |
|---------|---------|
| < 50项 | ForEach |
| 50-200项 | ForEach（需优化） |
| > 200项 | LazyForEach |

### 10.10.2 减少不必要的状态

只把需要响应式的变量标记为@State：

```typescript
@Component
struct MyComponent {
  @State count: number = 0  // ✅ 需要响应式
  private name: string = 'test'  // ✅ 不需要响应式，不用@State
}
```

### 10.10.3 使用memo避免不必要的重新渲染

```typescript
@Entry
@Component
struct Parent {
  @State count: number = 0

  build() {
    Column() {
      // Child1会在count变化时重新渲染
      Child1({ name: '组件1' })

      // Child2使用了@Memo，只有props变化时才会重新渲染
      Child2({ name: '组件2' })
    }
  }
}

@Component
struct Child1 {
  @Prop name: string
  build() { /* ... */ }
}

@Component
@Memo  // 使用@Memo装饰器
struct Child2 {
  @Prop name: string
  build() { /* ... */ }
}
```

## 10.11 本章小结

本章我们深入学习了ArkTS声明式UI的核心概念：

| 核心概念 | 作用 | 关键词 |
|----------|------|--------|
| **声明式UI** | UI编程范式 | UI = f(State) |
| **组件（@Component）** | UI的基本单元 | build()、struct |
| **状态管理** | 管理UI依赖的数据 | @State、@Prop、@Link |
| **构建器（@Builder）** | 封装可复用的UI代码 | 模板、插槽 |
| **条件与循环** | 控制UI的显示逻辑 | if、ForEach |
| **生命周期** | 管理组件的创建和销毁 | aboutToAppear |
| **样式系统** | 美化UI的呈现效果 | 链式调用 |

**核心公式**：

```
声明式UI = UI(状态)
状态变化 → UI自动更新
```

**下一章预告**：

在下一章中，我们将学习**ArkTS高级语法**，包括：
- 泛型的使用
- 接口与类型别名
- 模块化开发
- 装饰器的深入理解
- 性能优化技巧

---

> 📚 **思考题**：
>
> 1. 为什么说"UI是状态的函数"是声明式UI的核心思想？
> 2. @State和@Link都能修改数据，它们有什么区别？分别在什么场景使用？
> 3. 如果有一个嵌套3层的组件需要共享同一个数据，有哪些方案？各有什么优缺点？
> 4. 为什么ForEach需要key值？使用index作为key会有什么问题？
> 5. @Builder和自定义组件有什么区别？分别在什么场景使用？

## 10.12 状态装饰器深入解析

### 10.12.1 @State的内部机制

理解@State的内部机制对于编写高效的ArkTS应用至关重要。

**@State的工作原理**：

```
┌─────────────────────────────────────────────────────┐
│                    @State 工作流程                    │
├─────────────────────────────────────────────────────┤
│                                                      │
│  1. 组件初始化                                        │
│     @State count: number = 0                          │
│     ↓                                                │
│     框架创建一个Proxy对象，包装原始值                   │
│     ↓                                                │
│  2. 组件渲染                                          │
│     build() 执行，读取 count                           │
│     框架记录 "count 被读取了"                          │
│     ↓                                                │
│  3. 用户交互触发更新                                   │
│     this.count++  // Proxy 检测到变化                   │
│     ↓                                                │
│     4. 框架标记组件需要重新渲染                          │
│     标记 build() 需要重新执行                          │
│     ↓                                                │
│     5. 框架执行 Diff 算法                              │
│     比较新旧UI树的差异                                 │
│     ↓                                                │
│     6. 只更新变化的部分                                │
│     用户看到界面更新                                   │
└─────────────────────────────────────────────────────┘
```

### 10.12.2 @Prop的单向数据流

@Prop遵循React中的单向数据流原则，这是声明式UI的核心设计模式。

**单向数据流的好处**：

1. **可追踪性**：数据变化总是有迹可循
2. **可预测性**：组件不会意外改变传入的props
3. **易于调试**：问题总能找到数据来源

```typescript
// 父组件
@Component
struct Parent {
  @State items: string[] = ['A', 'B', 'C']

  build() {
    Column() {
      // ✅ 正确：父组件负责修改数据
      Button('修改数据')
        .onClick(() => {
          this.items = [...this.items, 'D']
        })

      // 传递给子组件（只读）
      ListComponent({ items: this.items })
    }
  }
}

// 子组件
@Component
struct ListComponent {
  // @Prop：接收数据，不能直接修改
  @Prop items: string[]

  build() {
    Column() {
      ForEach(this.items, (item: string) => {
        Text(item)
      })
    }
  }
}
```

### 10.12.3 @Link的实现原理

@Link实际上是@State的语法糖，它在父组件创建一个@State，在子组件创建一个反向的@State。

```typescript
// 使用@Link时的等效代码

// @Link简化写法
@Component
struct Child {
  @Link value: number
}

// 实际上的等效代码
@Component
struct Child {
  @Prop $value: number  // $前缀表示引用
}

// 父组件
@Component
struct Parent {
  @State value: number = 0  // 创建实际的状态

  build() {
    Child({ $value: this.value })  // $表示传递引用
  }
}
```

### 10.12.4 @Provide/@Consume的实现细节

@Provide和@Consume通过组件树的上下文来共享数据，而不需要通过props层层传递。

```
组件树中的数据流动：

    GrandParent (@Provide theme='dark')
         │
         ├── ProvideContext { theme: 'dark' }  // 存入上下文
         │
         ├── Parent (@Provide count=5)
         │    │
         │    ├── ProvideContext { theme: 'dark', count: 5 }
         │    │
         │    └── Child (@Consume count)
         │         └── 从上下文中获取 count=5
         │
         └── OtherComponent (@Consume theme)
              └── 从上下文中获取 theme='dark'
```

### 10.12.5 @Observed/@ObjectLink的深入理解

@Observed和@ObjectLink是ArkTS中处理复杂对象的专门机制。

**为什么要用@Observed？**

普通的JavaScript对象没有"变化通知"机制。当你修改对象的属性时，框架无法感知变化。

```typescript
// ❌ 普通对象：修改属性不会触发UI更新
@Component
struct BadExample {
  @State user: { name: string } = { name: '张三' }

  build() {
    Column() {
      Text(this.user.name)

      Button('改名字')
        .onClick(() => {
          this.user.name = '李四'  // ❌ 不会触发UI更新！
        })
    }
  }
}

// ✅ @Observed对象：修改属性会触发UI更新
@Observed
class User {
  name: string
  constructor(name: string) {
    this.name = name
  }
}

@Component
struct GoodExample {
  @State user: User = new User('张三')

  build() {
    Column() {
      Text(this.user.name)

      Button('改名字')
        .onClick(() => {
          this.user.name = '李四'  // ✅ 会触发UI更新
        })
    }
  }
}
```

## 10.13 @Builder进阶技巧

### 10.13.1 @Builder vs @Component：如何选择

虽然@Builder和@Component都可以创建可复用的UI片段，但它们有不同的适用场景。

**@Builder适用场景**：

| 场景 | 说明 |
|------|------|
| 简单的UI模板 | 只需要渲染固定结构 |
| 局部UI复用 | 在同一个组件内的复用 |
| 轻量级封装 | 不需要维护自己的状态 |

**@Component适用场景**：

| 场景 | 说明 |
|------|------|
| 复杂的状态管理 | 需要自己的@State、@Link等 |
| 完整的业务逻辑 | 包含数据处理、生命周期等 |
| 跨组件复用 | 需要在多个文件中复用 |

### 10.13.2 @BuilderParam的高级用法

@BuilderParam可以有默认值，这在定义通用组件时非常有用。

```typescript
@Component
struct Card {
  // @BuilderParam 可以有默认值
  @BuilderParam header?: () => void
  @BuilderParam content: () => void = () => { Text('默认内容') }
  @BuilderParam footer?: () => void

  build() {
    Column() {
      // 使用可选链，只在提供时才渲染
      if (this.header) {
        this.header()
      }

      Divider()

      this.content()

      if (this.footer) {
        Divider()
        this.footer()
      }
    }
    .padding(16)
    .borderWidth(1)
    .borderColor('#E0E0E0')
    .borderRadius(8)
  }
}

// 使用
@Component
struct Parent {
  build() {
    Column() {
      // 只提供 content 和 footer
      Card({
        content: () => {
          Text('这是内容区域')
        },
        footer: () => {
          Text('这是底部区域')
        }
      })
    }
  }
}
```

### 10.13.3 多个@BuilderParam

一个组件可以有多个@BuilderParam，实现更灵活的组合。

```typescript
@Component
struct Tabs {
  @BuilderParam tab1: () => void
  @BuilderParam tab2: () => void
  @BuilderParam tab3: () => void

  @State activeTab: number = 1

  build() {
    Column() {
      // Tab头部
      Row() {
        Button('Tab1')
          .onClick(() => { this.activeTab = 1 })

        Button('Tab2')
          .onClick(() => { this.activeTab = 2 })

        Button('Tab3')
          .onClick(() => { this.activeTab = 3 })
      }

      // Tab内容区
      if (this.activeTab === 1) {
        this.tab1()
      } else if (this.activeTab === 2) {
        this.tab2()
      } else {
        this.tab3()
      }
    }
  }
}

// 使用
@Component
struct Parent {
  build() {
    Tabs({
      tab1: () => {
        Text('Tab1的内容')
      },
      tab2: () => {
        Text('Tab2的内容')
      },
      tab3: () => {
        Text('Tab3的内容')
      }
    })
  }
}
```

## 10.14 ForEach和LazyForEach深度对比

### 10.14.1 ForEach的渲染流程

```
ForEach 渲染流程：

    数据数组
       │
       ├── 第一次渲染：
       │    遍历数组 → 为每个元素创建UI → 全部渲染
       │
       ├── 数据变化时：
       │    遍历数组 → Diff算法比较 → 只更新变化的部分
       │
       └── 性能问题：
            数据量大时，即使只修改一个元素，也要遍历全部
```

### 10.14.2 LazyForEach的懒加载机制

```
LazyForEach 懒加载流程：

    数据数组
       │
       ├── 第一次渲染：
       │    只渲染可见区域的元素（如屏幕上的10个）
       │    注册数据监听器
       │
       ├── 滚动时：
       │    计算可见区域 → 只渲染新出现的元素
       │    回收不可见的元素（释放内存）
       │
       └── 性能优势：
            即使有10000条数据，内存中只有几十个UI元素
```

### 10.14.3 性能对比数据

| 指标 | ForEach | LazyForEach |
|------|---------|-------------|
| 初始渲染时间（1000项） | ~200ms | ~20ms |
| 内存占用（1000项） | ~50MB | ~5MB |
| 滚动流畅度 | 随数据量下降 | 始终流畅 |
| 实现复杂度 | 简单 | 需要数据源类 |

### 10.14.4 何时使用LazyForEach

**推荐使用LazyForEach的场景**：

- 列表项超过50个
- 列表项包含图片或复杂组件
- 需要在低端设备上保持流畅
- 数据会频繁更新

**可以使用ForEach的场景**：

- 列表项少于20个
- 列表项非常简单（只有文本）
- 性能不是关键问题

## 10.15 组件样式系统详解

### 10.15.1 尺寸单位的深入理解

ArkTS中的尺寸单位对于创建响应式布局至关重要。

```
尺寸单位对比：

    数值（默认vp）     百分比（%）         物理像素（px）
         │                 │                 │
         ↓                 ↓                 ↓
    ┌─────────┐      ┌─────────┐      ┌─────────┐
    │  屏幕   │      │  父容器 │      │  固定   │
    │  密度   │      │  尺寸   │      │  像素   │
    │  适配   │      │  适配   │      │  不适配 │
    └─────────┘      └─────────┘      └─────────┘

推荐使用场景：
- width(100)     → 通用布局
- width('50%')   → 相对于父容器的响应式布局
- width('100vp') → 明确指定虚拟像素
- width('100px') → ❌ 不推荐，可能在不同设备上显示不一致
```

### 10.15.2 颜色系统

ArkTS支持多种颜色格式：

```typescript
// 十六进制颜色
Text('颜色1').fontColor('#FF5500')

// 带透明度的十六进制颜色
Text('颜色2').fontColor('#FF550080')  // 50%透明度

// RGB 颜色
Text('颜色3').fontColor('rgb(255, 85, 0)')

// RGBA 颜色
Text('颜色4').fontColor('rgba(255, 85, 0, 0.5)')

// 预定义颜色
Text('颜色5').fontColor(Color.Orange)

// 资源引用
Text('颜色6').fontColor($r('app.color.primary'))
```

### 10.15.3 字体系统

```typescript
// 字体大小
Text('字体').fontSize(16)

// 字体粗细
Text('粗体').fontWeight(FontWeight.Bold)  // 可选: Normal, Medium, Bold, Bolder

// 字体颜色
Text('红色').fontColor('#FF0000')

// 字体族
Text('宋体').fontFamily('Songti')

// 多重属性组合
Text('完整样式')
  .fontSize(20)
  .fontWeight(FontWeight.Medium)
  .fontColor('#333333')
  .fontFamily('PingFang')
```

### 10.15.4 边框和圆角

```typescript
Column() {
  Text('带边框的组件')
}
.width(200)
.height(100)
.border({
  width: 2,           // 边框宽度
  color: '#FF0000',   // 边框颜色
  style: BorderStyle.Solid  // 边框样式: Solid, Dashed
})
.borderRadius(16)  // 圆角

// 单独设置各边
.border({
  width: { left: 2, right: 4, top: 6, bottom: 8 },
  color: '#FF0000'
})
```

### 10.15.5 阴影效果

```typescript
Column() {
  Text('带阴影的卡片')
}
.width(200)
.height(100)
.shadow({
  radius: 10,         // 阴影模糊半径
  color: '#40000000',  // 阴影颜色（40%透明度黑色）
  offsetX: 0,         // X轴偏移
  offsetY: 4          // Y轴偏移
})
```

## 10.16 事件系统详解

### 10.16.1 触摸事件

```typescript
Column() {
  Text('触摸区域')
}
.width(200)
.height(200)
.backgroundColor('#FF0000')
.onTouch((event: TouchEvent) => {
  switch (event.type) {
    case TouchType.Down:    // 按下
      console.info('手指按下')
      break
    case TouchType.Up:      // 抬起
      console.info('手指抬起')
      break
    case TouchType.Move:    // 移动
      console.info(`移动到: (${event.touches[0].x}, ${event.touches[0].y})`)
      break
    case TouchType.Cancel:  // 取消
      console.info('触摸取消')
      break
  }
})
```

### 10.16.2 焦点事件

```typescript
Column() {
  TextInput({ placeholder: '输入框' })
    .onFocus(() => {
      console.info('获取焦点')
    })
    .onBlur(() => {
      console.info('失去焦点')
    })

  Button('按钮')
    .onFocus(() => {
      console.info('按钮获取焦点')
    })
    .onBlur(() => {
      console.info('按钮失去焦点')
    })
}
```

### 10.16.3 滑动手势

```typescript
Column() {
  Text('左滑删除')
}
.width('100%')
.height(60)
.gesture(
  // 绑定手势
  PanGesture()
    .onAction((event: GestureEvent) => {
      // 手指滑动的距离
      if (event.translationX < -50) {
        // 左滑超过50px，显示删除按钮
      }
    })
)
```

## 10.17 布局组件详解

### 10.17.1 线性布局

ArkTS中的Column和Row是最基本的布局组件。

```
Column（垂直布局）：

    ┌───────────────────┐
    │       子组件1       │
    ├───────────────────┤
    │       子组件2       │
    ├───────────────────┤
    │       子组件3       │
    └───────────────────┘

Row（水平布局）：

    ┌───┬───┬───┬───┬───┐
    │ 1 │ 2 │ 3 │ 4 │ 5 │
    └───┴───┴───┴───┴───┘
```

### 10.17.2 弹性布局（Flex）

Flex提供了更强大的布局能力：

```typescript
// 水平排列，换行
Flex({ direction: FlexDirection.Row, wrap: FlexWrap.Wrap }) {
  ForEach(this.items, (item: string) => {
    Text(item)
      .width('30%')  // 每个占30%，会自动换行
  })
}

// 垂直居中排列
Flex({
  direction: FlexDirection.Column,
  justifyContent: FlexAlign.Center,
  alignItems: ItemAlign.Center
}) {
  Text('居中内容')
}

// space属性：自动分配间距
Flex({ direction: FlexDirection.Row, space: { main: 10 } }) {
  Text('组件1')
  Text('组件2')
  Text('组件3')
}
```

### 10.17.3 层叠布局（Stack）

Stack用于实现层叠效果：

```typescript
Stack() {
  // 最底层
  Image($r('app.media.background'))
    .width('100%')
    .height('100%')

  // 中间层
  Column() {
    Text('内容覆盖在图片上')
  }
  .width('80%')
  .padding(20)
  .backgroundColor('#80FFFFFF')  // 半透明背景

  // 最顶层
  Button('按钮')
    .position({ x: 20, y: 20 })
}
.width('100%')
.height(300)
```

### 10.17.4 相对定位（RelativeContainer）

RelativeContainer允许组件相对于父容器或兄弟组件定位：

```typescript
RelativeContainer() {
  // 相对于父容器顶部居中
  Text('顶部')
    .alignRules({
      top: { anchor: '__container__', align: VerticalAlign.Top },
      centerX: { anchor: '__container__', align: HorizontalAlign.Center }
    })

  // 相对于另一个组件定位
  Text('在组件1下方')
    .alignRules({
      top: { anchor: 'component1', align: VerticalAlign.Bottom },
      left: { anchor: 'component1', align: HorizontalAlign.Start }
    })
    .id('component2')
}
.width('100%')
.height(300)
```

## 10.18 响应式布局

### 10.18.1 使用百分比实现响应式

```typescript
@Entry
@Component
struct ResponsiveDemo {
  build() {
    Column() {
      // 宽度始终是屏幕宽度的80%
      Text('响应式文本')
        .fontSize('5%')  // 字体大小也响应式
        .width('80%')
        .padding('5%')   // 内边距响应式
    }
    .width('100%')
    .height('100%')
  }
}
```

### 10.18.2 使用媒体查询

ArkTS支持基于屏幕尺寸的条件渲染：

```typescript
@Entry
@Component
struct MediaQueryDemo {
  @State deviceType: string = ''

  aboutToAppear() {
    // 获取设备类型
    this.deviceType = this.getDeviceType()

    // 监听屏幕变化
    mediaquery.on('orientation', (event) => {
      if (event.orientation === Orientation.LANDSCAPE) {
        // 横屏模式
      } else {
        // 竖屏模式
      }
    })
  }

  getDeviceType(): string {
    // 可以通过屏幕宽度判断设备类型
    // 手机: < 600vp
    // 平板: >= 600vp
    return 'phone'
  }

  build() {
    Column() {
      if (this.deviceType === 'phone') {
        // 手机布局
        PhoneLayout()
      } else {
        // 平板布局
        TabletLayout()
      }
    }
  }
}
```

### 10.18.3 自适应字体大小

```typescript
Text('自适应字体')
  .fontSize('6%')  // 使用视口宽度的百分比作为字体大小
  .width('100%')
```

## 10.19 最佳实践总结

### 10.19.1 组件设计原则

**单一职责原则**：每个组件只做一件事

```typescript
// ❌ 违反单一职责：组件既显示列表，又处理网络请求
@Component
struct BadList {
  @State items: Item[] = []
  @State isLoading: boolean = false

  aboutToAppear() {
    this.fetchData()  // 网络请求不应该在这里
  }

  build() {
    // 显示列表
  }
}

// ✅ 遵循单一职责：组件只负责显示
@Component
struct GoodList {
  @Prop items: Item[]
  @Prop isLoading: boolean

  build() {
    if (this.isLoading) {
      LoadingView()
    } else {
      ListContent({ items: this.items })
    }
  }
}
```

### 10.19.2 状态管理原则

**状态应该在哪里？**

```typescript
// 原则：状态应该放在最近公共祖先组件中
//
// 组件层级：
//   App
//     └── Page
//           └── CardList (@State items) ← 状态放在这里
//                 ├── CardItem (@Prop item) ← 只读取
//                 └── CardItem (@Prop item)
//                       └── CardContent
```

### 10.19.3 性能优化原则

| 原则 | 说明 | 示例 |
|------|------|------|
| 避免不必要的重渲染 | 只在必要时触发状态变化 | 使用@Memo |
| 使用懒加载 | 大列表使用LazyForEach | 100+项列表 |
| 减少嵌套层级 | 扁平化组件结构 | < 10层 |
| 避免匿名函数 | 在render外定义函数 | onClick={this.handleClick} |

### 10.19.4 代码组织原则

```
项目结构建议：

    entry/
    └── src/
        └── main/
            ├── ets/
            │   ├── pages/
            │   │   ├── Index.ets       // 页面入口
            │   │   ├── Home.ets        // 页面
            │   │   └── Detail.ets
            │   │
            │   ├── components/
            │   │   ├── Header.ets      // 通用组件
            │   │   ├── Card.ets
            │   │   └── Button.ets
            │   │
            │   └── utils/
            │       ├── constants.ets   // 常量
            │       └── helpers.ets      // 工具函数
            │
            └── module.json5
```

## 10.20 本章小结（完整版）

本章我们全面学习了ArkTS声明式UI的核心概念和实践技巧。

### 核心概念回顾

| 概念 | 核心要点 |
|------|---------|
| **声明式UI** | UI = f(State)，状态决定UI，状态变化自动更新 |
| **组件** | @Component定义，build()返回UI，struct声明 |
| **@State** | 组件内部状态，变化触发重新渲染 |
| **@Prop** | 父→子单向传递，子组件只读 |
| **@Link** | 父子双向绑定，子组件可修改 |
| **@Provide/@Consume** | 跨层级数据共享 |
| **@Observed/@ObjectLink** | 监听对象内部变化 |
| **@StorageLink/@StorageProp** | 应用级持久化状态 |
| **@Builder** | 封装可复用UI代码 |
| **@BuilderParam** | 插槽机制，内容分发 |
| **ForEach/LazyForEach** | 列表渲染，懒加载优化 |

### 关键对比表

| 对比项 | @State | @Prop | @Link |
|--------|--------|-------|-------|
| 方向 | 私有 | 父→子 | 双向 |
| 子组件修改 | ✅ | ❌ | ✅ |
| 触发重渲染 | 是 | 是 | 是 |

| 对比项 | ForEach | LazyForEach |
|--------|---------|-------------|
| 数据量 | <100项 | >100项 |
| 渲染方式 | 全量 | 懒加载 |
| 内存占用 | 高 | 低 |

### 学习路径建议

1. **入门**：理解声明式UI的概念，掌握@Component和@State
2. **进阶**：学会父子组件通信，选择@Prop或@Link
3. **熟练**：掌握@Builder和@BuilderParam，提高代码复用
4. **精通**：理解生命周期，进行性能优化

### 下一章预告

下一章我们将学习**ArkTS高级语法**，包括：
- 泛型的深入使用
- 接口与类型别名的高级特性
- 模块化开发和代码组织
- 装饰器的高级用法
- 性能优化的进阶技巧

---

> 📚 **本章思考题答案提示**：
>
> 1. "UI是状态的函数"意味着UI完全由状态决定，当状态变化时UI自动更新，不需要手动操作DOM。
> 2. @State和@Link都能修改数据，但@State是组件私有的，@Link用于父子组件共享。
> 3. 跨层级共享数据的方案包括：层层传递（繁琐）、@Provide/@Consume（推荐）、@StorageLink（持久化）。
> 4. ForEach需要key来识别每个元素，使用index作为key在删除元素时会出错。
> 5. @Builder适合简单的UI模板，@Component适合需要状态管理和复杂逻辑的组件。

## 10.21 实战进阶：用户资料页面

### 10.21.1 需求分析

本节我们来实现一个用户资料编辑页面，综合运用本章学到的知识。

**功能需求**：

| 功能 | 说明 |
|------|------|
| 头像显示 | 展示用户头像，支持点击更换 |
| 基本信息 | 显示和编辑用户名、邮箱、手机号 |
| 个人简介 | 多行文本输入 |
| 性别选择 | 单选按钮组 |
| 兴趣标签 | 多选标签组 |
| 保存功能 | 保存修改到本地存储 |

### 10.21.2 数据模型设计

```typescript
// UserProfile.ets - 用户资料数据模型
@Observed
class UserProfile {
  id: number
  avatar: string  // 头像URL
  username: string
  email: string
  phone: string
  bio: string
  gender: 'male' | 'female' | 'secret'
  interests: string[]

  constructor() {
    this.id = 1
    this.avatar = ''
    this.username = ''
    this.email = ''
    this.phone = ''
    this.bio = ''
    this.gender = 'secret'
    this.interests = []
  }

  // 从JSON恢复
  static fromJSON(json: string): UserProfile {
    const data = JSON.parse(json)
    const profile = new UserProfile()
    profile.id = data.id ?? 1
    profile.avatar = data.avatar ?? ''
    profile.username = data.username ?? ''
    profile.email = data.email ?? ''
    profile.phone = data.phone ?? ''
    profile.bio = data.bio ?? ''
    profile.gender = data.gender ?? 'secret'
    profile.interests = data.interests ?? []
    return profile
  }
}

// 兴趣标签选项
const INTEREST_OPTIONS = [
  '编程', '设计', '音乐', '运动', '阅读',
  '旅行', '美食', '电影', '游戏', '摄影'
]

// 性别选项
const GENDER_OPTIONS = [
  { label: '男', value: 'male' as const },
  { label: '女', value: 'female' as const },
  { label: '保密', value: 'secret' as const }
]
```

### 10.21.3 头像选择器组件

```typescript
// AvatarPicker.ets - 头像选择器组件
@Component
struct AvatarPicker {
  @Prop avatar: string
  onAvatarChange: (url: string) => void

  @State showPicker: boolean = false

  // 预设头像列表
  private presetAvatars: string[] = [
    'avatar_1', 'avatar_2', 'avatar_3', 'avatar_4',
    'avatar_5', 'avatar_6', 'avatar_7', 'avatar_8'
  ]

  build() {
    Column() {
      // 头像显示
      if (this.avatar) {
        Image($r(`app.media.${this.avatar}`))
          .width(80)
          .height(80)
          .borderRadius(40)
          .border({ width: 2, color: '#E0E0E0' })
      } else {
        Column() {
          Text('+')
            .fontSize(30)
            .fontColor('#999999')
        }
        .width(80)
        .height(80)
        .borderRadius(40)
        .backgroundColor('#F5F5F5')
        .border({ width: 2, color: '#E0E0E0', style: BorderStyle.Dashed })
      }

      // 更换按钮
      Text('点击更换头像')
        .fontSize(12)
        .fontColor('#007AFF')
        .margin({ top: 8 })
    }
    .onClick(() => {
      this.showPicker = true
    })
    .bindSheet(this.showPicker, this.AvatarSheet(), {
      showClose: true,
      height: 300
    })
  }

  @Builder
  AvatarSheet() {
    Column() {
      Text('选择头像')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .margin({ top: 16, bottom: 16 })

      // 头像网格
      Grid() {
        ForEach(this.presetAvatars, (avatar: string) => {
          GridItem() {
            Image($r(`app.media.${avatar}`))
              .width(60)
              .height(60)
              .borderRadius(30)
              .onClick(() => {
                this.onAvatarChange(avatar)
                this.showPicker = false
              })
          }
        })
      }
      .columnsTemplate('4fr 4fr 4fr 4fr')
      .rowsTemplate('2fr 2fr')
      .width('100%')
      .height(200)
      .padding(16)
    }
    .width('100%')
  }
}
```

### 10.21.4 兴趣标签组件

```typescript
// InterestTags.ets - 兴趣标签组件
@Component
struct InterestTags {
  @Link selectedInterests: string[]
  availableOptions: string[]

  build() {
    Flex({ wrap: FlexWrap.Wrap, space: { main: 10, cross: 10 } }) {
      ForEach(this.availableOptions, (option: string) => {
        TagItem({
          label: option,
          isSelected: this.selectedInterests.includes(option),
          onToggle: () => {
            this.toggleInterest(option)
          }
        })
      })
    }
  }

  toggleInterest(interest: string) {
    const index = this.selectedInterests.indexOf(interest)
    if (index >= 0) {
      // 已选中，取消选择
      this.selectedInterests.splice(index, 1)
      this.selectedInterests = [...this.selectedInterests]
    } else {
      // 未选中，添加选择
      this.selectedInterests = [...this.selectedInterests, interest]
    }
  }
}

@Component
struct TagItem {
  label: string
  isSelected: boolean
  onToggle: () => void

  build() {
    Text(this.label)
      .fontSize(14)
      .padding({ left: 12, right: 12, top: 6, bottom: 6 })
      .borderRadius(16)
      .backgroundColor(this.isSelected ? '#007AFF' : '#F5F5F5')
      .fontColor(this.isSelected ? '#FFFFFF' : '#333333')
      .border({
        width: 1,
        color: this.isSelected ? '#007AFF' : '#E0E0E0'
      })
      .onClick(() => {
        this.onToggle()
      })
  }
}
```

### 10.21.5 完整页面实现

```typescript
// ProfileEditPage.ets - 用户资料编辑页面
import { UserProfile, INTEREST_OPTIONS, GENDER_OPTIONS } from './UserProfile'
import { AvatarPicker } from './AvatarPicker'
import { InterestTags } from './InterestTags'

@Entry
@Component
struct ProfileEditPage {
  // 用户资料状态
  @State profile: UserProfile = new UserProfile()

  // 加载状态
  @State isLoading: boolean = true

  // 是否已修改
  @State isDirty: boolean = false

  // 验证错误
  @State errors: { [key: string]: string } = {}

  aboutToAppear() {
    // 从存储加载用户资料
    this.loadProfile()
  }

  loadProfile() {
    // 模拟从存储加载
    const savedData = AppStorage.get<string>('userProfile')
    if (savedData) {
      this.profile = UserProfile.fromJSON(savedData)
    }
    this.isLoading = false
  }

  saveProfile() {
    // 验证数据
    if (!this.validate()) {
      return
    }

    // 保存到存储
    AppStorage.setOrCreate('userProfile', JSON.stringify(this.profile))
    this.isDirty = false

    // 显示保存成功提示
    promptAction.showToast({
      message: '保存成功',
      duration: 2000
    })
  }

  validate(): boolean {
    this.errors = {}

    // 验证用户名
    if (!this.profile.username.trim()) {
      this.errors['username'] = '用户名不能为空'
    } else if (this.profile.username.length < 2) {
      this.errors['username'] = '用户名至少2个字符'
    }

    // 验证邮箱
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailRegex.test(this.profile.email)) {
      this.errors['email'] = '请输入有效的邮箱地址'
    }

    // 验证手机号
    const phoneRegex = /^1[3-9]\d{9}$/
    if (!phoneRegex.test(this.profile.phone)) {
      this.errors['phone'] = '请输入有效的手机号'
    }

    return Object.keys(this.errors).length === 0
  }

  markDirty() {
    this.isDirty = true
  }

  build() {
    if (this.isLoading) {
      LoadingProgress()
        .width(50)
        .height(50)
    } else {
      Column() {
        // 顶部导航栏
        Row() {
          Text('取消')
            .fontColor('#007AFF')
            .onClick(() => {
              // 取消编辑
              router.back()
            })

          Text('编辑资料')
            .fontSize(18)
            .fontWeight(FontWeight.Bold)
            .layoutWeight(1)
            .textAlign(TextAlign.Center)

          Text('保存')
            .fontColor(this.isDirty ? '#007AFF' : '#999999')
            .fontWeight(FontWeight.Bold)
            .onClick(() => {
              if (this.isDirty) {
                this.saveProfile()
              }
            })
        }
        .width('100%')
        .padding({ left: 16, right: 16, top: 12, bottom: 12 })

        Scroll() {
          Column() {
            // 头像区域
            Column() {
              AvatarPicker({
                avatar: this.profile.avatar,
                onAvatarChange: (url: string) => {
                  this.profile.avatar = url
                  this.markDirty()
                }
              })
            }
            .width('100%')
            .padding({ top: 20, bottom: 30 })
            .backgroundColor('#FFFFFF')

            // 表单区域
            Column({ space: 16 }) {
              // 用户名
              FormItem({
                label: '用户名',
                required: true,
                error: this.errors['username']
              }) {
                TextInput({ text: this.profile.username })
                  .width('100%')
                  .onChange((value: string) => {
                    this.profile.username = value
                    this.markDirty()
                    // 清除错误
                    if (this.errors['username']) {
                      delete this.errors['username']
                    }
                  })
              }

              // 邮箱
              FormItem({
                label: '邮箱',
                required: true,
                error: this.errors['email']
              }) {
                TextInput({ text: this.profile.email })
                  .width('100%')
                  .type(InputType.Email)
                  .onChange((value: string) => {
                    this.profile.email = value
                    this.markDirty()
                  })
              }

              // 手机号
              FormItem({
                label: '手机号',
                required: true,
                error: this.errors['phone']
              }) {
                TextInput({ text: this.profile.phone })
                  .width('100%')
                  .type(InputType.PhoneNumber)
                  .onChange((value: string) => {
                    this.profile.phone = value
                    this.markDirty()
                  })
              }

              // 个人简介
              FormItem({
                label: '个人简介'
              }) {
                TextArea({ text: this.profile.bio, placeholder: '介绍一下自己吧...' })
                  .width('100%')
                  .height(100)
                  .onChange((value: string) => {
                    this.profile.bio = value
                    this.markDirty()
                  })
              }

              // 性别
              FormItem({
                label: '性别'
              }) {
                Row({ space: 20 }) {
                  ForEach(GENDER_OPTIONS, (option: { label: string, value: string }) => {
                    Row() {
                      Radio({ value: option.value, group: 'gender' })
                        .checked(this.profile.gender === option.value)
                        .onChange((isChecked: boolean) => {
                          if (isChecked) {
                            this.profile.gender = option.value as 'male' | 'female' | 'secret'
                            this.markDirty()
                          }
                        })

                      Text(option.label)
                        .margin({ left: 8 })
                    }
                  })
                }
              }

              // 兴趣标签
              FormItem({
                label: '兴趣标签'
              }) {
                InterestTags({
                  selectedInterests: this.profile.interests,
                  availableOptions: INTEREST_OPTIONS
                })
              }
            }
            .width('100%')
            .padding(16)
          }
        }
        .width('100%')
        .layoutWeight(1)
        .backgroundColor('#F5F5F5')
      }
      .width('100%')
      .height('100%')
    }
  }
}

// 表单项组件
@Component
struct FormItem {
  label: string
  required: boolean = false
  error: string = ''

  @BuilderParam content: () => void

  build() {
    Column() {
      Row() {
        Text(this.label)
          .fontSize(14)
          .fontColor('#666666')

        if (this.required) {
          Text('*')
            .fontSize(14)
            .fontColor('#FF3B30')
            .margin({ left: 4 })
        }
      }
      .width('100%')
      .margin({ bottom: 8 })

      this.content()

      if (this.error) {
        Text(this.error)
          .fontSize(12)
          .fontColor('#FF3B30')
          .margin({ top: 4 })
      }
    }
    .width('100%')
    .padding(12)
    .backgroundColor('#FFFFFF')
    .borderRadius(8)
  }
}
```

## 10.22 性能优化实战

### 10.22.1 组件重渲染优化

不必要的重渲染会导致性能问题。以下是一些优化技巧：

**问题场景**：父组件状态变化导致所有子组件重渲染

```typescript
// ❌ 问题代码：每次count变化，所有子组件都会重渲染
@Entry
@Component
struct BadParent {
  @State count: number = 0
  @State title: string = '标题'

  build() {
    Column() {
      Text(this.title)  // 无关组件也被重渲染

      // 所有这些组件都会被重渲染
      ExpensiveComponent1()
      ExpensiveComponent2()
      ExpensiveComponent3()

      Button('增加')
        .onClick(() => { this.count++ })
    }
  }
}

// ✅ 优化：使用@Memo避免不必要的重渲染
@Entry
@Component
struct GoodParent {
  @State count: number = 0
  @State title: string = '标题'

  build() {
    Column() {
      Text(this.title)

      // 使用@Memo，只有props变化时才重渲染
      MemoComponent1()
      MemoComponent2()
      MemoComponent3()

      Button('增加')
        .onClick(() => { this.count++ })
    }
  }
}
```

### 10.22.2 大列表优化实战

```typescript
// 优化后的大列表组件
@Component
struct OptimizedList {
  private dataSource: NewsDataSource = new NewsDataSource()

  aboutToAppear() {
    // 分批加载数据
    this.loadInitialData()
  }

  loadInitialData() {
    // 初始加载20条
    for (let i = 0; i < 20; i++) {
      this.dataSource.addData(i, this.createItem(i))
    }
  }

  loadMore() {
    // 加载更多
    const currentCount = this.dataSource.totalCount()
    for (let i = 0; i < 10; i++) {
      this.dataSource.addData(currentCount + i, this.createItem(currentCount + i))
    }
  }

  createItem(index: number): NewsItem {
    return {
      id: index,
      title: `新闻标题 ${index}`,
      content: `新闻内容 ${index}...`,
      timestamp: Date.now(),
      imageUrl: `news_${index % 10}.jpg`
    }
  }

  build() {
    List() {
      LazyForEach(this.dataSource, (item: NewsItem) => {
        ListItem() {
          NewsCard({ item: item })
        }
        .onAppear(() => {
          // 滚动到底部时加载更多
          if (item.id === this.dataSource.totalCount() - 1) {
            this.loadMore()
          }
        })
      }, (item: NewsItem) => item.id.toString())
    }
    .sticky(StickyStyle.Header)  // 吸顶效果
    .divider({ strokeWidth: 1, color: '#EEEEEE' })
  }
}

@Component
struct NewsCard {
  @ObjectLink item: NewsItem

  build() {
    Row() {
      // 新闻图片（使用占位图优化加载）
      Image(this.item.imageUrl)
        .width(80)
        .height(60)
        .borderRadius(4)
        .alt($r('app.media.placeholder'))  // 占位图

      // 新闻内容
      Column() {
        Text(this.item.title)
          .fontSize(16)
          .fontWeight(FontWeight.Medium)
          .maxLines(2)
          .textOverflow({ overflow: TextOverflow.Ellipsis })

        Text(this.item.content)
          .fontSize(12)
          .fontColor('#666666')
          .maxLines(1)
          .textOverflow({ overflow: TextOverflow.Ellipsis })
          .margin({ top: 4 })

        Text(this.formatTime(this.item.timestamp))
          .fontSize(10)
          .fontColor('#999999')
          .margin({ top: 4 })
      }
      .layoutWeight(1)
      .margin({ left: 12 })
    }
    .padding(12)
  }

  formatTime(timestamp: number): string {
    const date = new Date(timestamp)
    return `${date.getFullYear()}-${date.getMonth() + 1}-${date.getDate()}`
  }
}
```

### 10.22.3 减少layout层级

```typescript
// ❌ 过多嵌套层级
Column() {
  Column() {
    Column() {
      Text('内容')
    }
  }
}

// ✅ 扁平化结构
Column() {
  Text('内容')
}
```

### 10.22.4 使用常量避免重复计算

```typescript
// ❌ 每次渲染都重新计算
build() {
  Column() {
    ForEach(this.items, (item) => {
      Text(item.name.toUpperCase())  // 重复计算
    })
  }
}

// ✅ 使用计算属性缓存
get upperItems(): string[] {
  return this.items.map(item => item.name.toUpperCase())
}

build() {
  Column() {
    ForEach(this.upperItems, (name) => {  // 直接使用缓存
      Text(name)
    })
  }
}
```

## 10.23 调试技巧

### 10.23.1 使用console日志调试

```typescript
@Component
struct DebugDemo {
  @State value: number = 0

  build() {
    Column() {
      Text(`值: ${this.value}`)
    }
    .onClick(() => {
      // 添加日志
      console.info(`点击前 value = ${this.value}`)
      this.value++
      console.info(`点击后 value = ${this.value}`)
    })
  }
}
```

### 10.23.2 使用DevEco Studio的调试工具

1. **组件检查器**：查看组件树结构
2. **状态查看器**：查看当前状态值
3. **性能分析器**：分析渲染性能

### 10.23.3 常见错误排查

| 错误现象 | 可能原因 | 解决方案 |
|---------|---------|---------|
| UI不更新 | 状态变化没触发 | 检查是否使用了正确的装饰器 |
| 页面空白 | build()返回null | 确保build()返回有效UI |
| 样式无效 | 链式调用顺序 | 属性要在组件后调用 |
| 事件不触发 | 事件被其他组件遮挡 | 检查组件层级和位置 |

## 10.24 本章总结与展望

### 10.24.1 核心要点回顾

本章我们系统学习了ArkTS声明式UI的核心知识：

**声明式UI基础**：
- UI是状态的函数：UI = f(State)
- 状态变化自动触发UI更新
- 组件是UI的基本单元

**状态管理装饰器**：
- @State：组件内部状态
- @Prop/@Link：父子组件通信
- @Provide/@Consume：跨层级数据共享
- @Observed/@ObjectLink：监听对象变化
- @StorageLink/@StorageProp：持久化状态

**UI构建技术**：
- @Builder/@BuilderParam：UI代码封装
- ForEach/LazyForEach：列表渲染
- 条件渲染：if/else

**布局与样式**：
- 布局组件：Column、Row、Flex、Stack
- 样式系统：链式调用
- 响应式布局：百分比、媒体查询

### 10.24.2 学习建议

1. **多实践**：每个知识点都要动手写代码
2. **读源码**：学习优秀开源项目的实现方式
3. **做项目**：通过完整项目串联知识点
4. **勤总结**：形成自己的知识体系

### 10.24.3 下一章预告

下一章我们将学习**ArkTS高级语法**，包括：

- 泛型编程
- 接口与类型别名
- 模块化开发
- 装饰器进阶
- 工程化最佳实践

---

> 📚 **思考题**：
>
> 1. 在实际项目中，你会如何选择使用@Prop还是@Link？请举例说明。
> 2. 什么时候应该使用LazyForEach而不是ForEach？
> 3. 如何设计一个可复用的表单组件？请描述你的设计思路。
> 4. 在性能优化方面，你认为最重要的是什么？
> 5. 如何在ArkTS中实现一个主题切换功能？请描述实现方案。

## 10.25 动画系统详解

### 10.25.1 动画基础

ArkTS提供了强大的动画能力，可以让界面更加生动。

**动画的基本概念**：

| 概念 | 说明 |
|------|------|
| 属性动画 | 改变组件属性值实现的动画 |
| 显式动画 | 使用animateTo包裹的动画 |
| 过渡动画 | 组件出现/消失时的动画 |
| 路径动画 | 沿路径移动的动画 |

### 10.25.2 属性动画

最简单的动画方式是使用`.animation()`方法：

```typescript
@Component
struct AnimationDemo {
  @State scale: number = 1

  build() {
    Column() {
      Text('点击我放大')
        .fontSize(20)
        .scale({ x: this.scale, y: this.scale })
        .animation({
          duration: 300,      // 动画时长（毫秒）
          curve: Curve.EaseOut  // 缓动曲线
        })
        .onClick(() => {
          // 切换缩放状态
          this.scale = this.scale === 1 ? 1.5 : 1
        })
    }
  }
}
```

### 10.25.3 animateTo显式动画

使用animateTo可以更精确地控制动画：

```typescript
@Component
struct AnimateToDemo {
  @State width: number = 100
  @State height: number = 100
  @State color: Color = Color.Blue

  build() {
    Column() {
      Column()
        .width(this.width)
        .height(this.height)
        .backgroundColor(this.color)
        .borderRadius(20)
        .onClick(() => {
          // 使用animateTo包裹状态变化
          animateTo({
            duration: 500,         // 动画时长
            curve: Curve.EaseInOut, // 缓动曲线
            iterations: 1,        // 重复次数
            playMode: PlayMode.Alternate // 播放模式
          }, () => {
            // 状态变化会触发动画
            this.width = this.width === 100 ? 200 : 100
            this.height = this.height === 100 ? 200 : 100
            this.color = this.color === Color.Blue ? Color.Red : Color.Blue
          })
        })

      Button('播放动画')
        .margin({ top: 20 })
        .onClick(() => {
          animateTo({
            duration: 1000,
            curve: Curve.EaseOut
          }, () => {
            this.width = 300
            this.height = 300
          })
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}
```

### 10.25.4 过渡动画

组件出现和消失时的动画：

```typescript
@Component
struct TransitionDemo {
  @State show: boolean = true

  build() {
    Column() {
      Button('切换')
        .onClick(() => {
          animateTo({ duration: 300 }, () => {
            this.show = !this.show
          })
        })

      if (this.show) {
        Column() {
          Text('我出现了！')
        }
        .width(200)
        .height(200)
        .backgroundColor(Color.Orange)
        .transition(TransitionEffect.OPACITY.animation({ duration: 500 }))
      }
    }
  }
}
```

### 10.25.5 动画曲线

ArkTS提供了多种预设的缓动曲线：

| 曲线 | 说明 | 适用场景 |
|------|------|---------|
| Linear | 匀速 | 进度条等 |
| Ease | 开始慢，结束快 | 弹出效果 |
| EaseIn | 开始慢 | 入场动画 |
| EaseOut | 结束慢 | 出场动画 |
| EaseInOut | 两端慢 | 通用 |
| FastOutSlowIn | Material Design曲线 | 高级动效 |
| SlowOutFastIn | 反向曲线 | 特殊效果 |

## 10.26 手势系统详解

### 10.26.1 点击手势

最基本的手势：

```typescript
Column() {
  Text('点击我')
}
.onClick(() => {
  console.info('组件被点击')
})
```

### 10.26.2 长按手势

```typescript
Column() {
  Text('长按我')
}
.gesture(
  LongPressGesture()
    .onAction(() => {
      console.info('长按触发')
    })
    .onActionEnd(() => {
      console.info('长按结束')
    })
)
```

### 10.26.3 拖动手势

```typescript
Column() {
  Text('拖动我')
    .draggable(true)
}
.gesture(
  PanGesture()
    .onActionStart((event: GestureEvent) => {
      console.info(`拖动开始: (${event.globalX}, ${event.globalY})`)
    })
    .onActionUpdate((event: GestureEvent) => {
      console.info(`拖动中: (${event.globalX}, ${event.globalY})`)
    })
    .onActionEnd((event: GestureEvent) => {
      console.info(`拖动结束: (${event.globalX}, ${event.globalY})`)
    })
)
```

### 10.26.4 捏合手势（缩放）

```typescript
@Component
struct PinchDemo {
  @State scale: number = 1

  build() {
    Image($r('app.media.picture'))
      .scale({ x: this.scale, y: this.scale })
      .gesture(
        PinchGesture()
          .onActionUpdate((event: GestureEvent) => {
            this.scale = event.scale
          })
          .onActionEnd(() => {
            // 限制缩放范围
            if (this.scale < 0.5) {
              animateTo(() => { this.scale = 0.5 })
            } else if (this.scale > 3) {
              animateTo(() => { this.scale = 3 })
            }
          })
      )
  }
}
```

### 10.26.5 旋转手势

```typescript
@Component
struct RotationDemo {
  @State angle: number = 0

  build() {
    Image($r('app.media.picture'))
      .rotate({ angle: this.angle })
      .gesture(
        RotationGesture()
          .onActionUpdate((event: GestureEvent) => {
            this.angle = event.angle
          })
          .onActionEnd(() => {
            // 吸附到整度
            animateTo(() => {
              this.angle = Math.round(this.angle / 90) * 90
            })
          })
      )
  }
}
```

### 10.26.6 手势识别组

多个手势可以组合使用：

```typescript
Column() {
  Text('组合手势')
}
.gesture(
  // 顺序手势：先识别tap，再识别pan
  GestureGroup(GestureMode.Sequence,
    TapGesture()
      .onAction(() => {
        console.info('点击')
      }),
    PanGesture()
      .onAction((event) => {
        console.info(`拖动: ${event.translationX}`)
      })
  )
)

// 平行手势：同时识别多个手势
.gesture(
  GestureGroup(GestureMode.Parallel,
    PinchGesture()
      .onActionUpdate((event) => {
        console.info(`缩放: ${event.scale}`)
      }),
    RotationGesture()
      .onActionUpdate((event) => {
        console.info(`旋转: ${event.angle}`)
      })
  )
)

// 互斥手势：只识别一个
.gesture(
  GestureGroup(GestureMode.Exclusive,
    TapGesture(),
    LongPressGesture()
  )
)
```

## 10.27 媒体查询与响应式设计

### 10.27.1 媒体查询基础

ArkTS支持基于设备特性的条件渲染：

```typescript
@Entry
@Component
struct MediaQueryDemo {
  @State portrait: boolean = true

  aboutToAppear() {
    // 监听屏幕方向变化
    mediaquery.on('orientation', (result) => {
      if (result.orientation === Orientation.LANDSCAPE) {
        this.portrait = false
      } else {
        this.portrait = true
      }
    })
  }

  aboutToDisappear() {
    // 取消监听
    mediaquery.off('orientation')
  }

  build() {
    if (this.portrait) {
      // 竖屏布局
      PortraitLayout()
    } else {
      // 横屏布局
      LandscapeLayout()
    }
  }
}
```

### 10.27.2 屏幕尺寸查询

```typescript
@Entry
@Component
struct ScreenSizeDemo {
  @State deviceType: string = 'phone'

  aboutToAppear() {
    // 获取屏幕信息
    const display = display.getDefaultDisplaySync()

    if (display.width >= 600) {
      this.deviceType = 'tablet'
    } else {
      this.deviceType = 'phone'
    }
  }

  build() {
    if (this.deviceType === 'phone') {
      PhoneLayout()
    } else {
      TabletLayout()
    }
  }
}
```

### 10.27.3 暗色模式

```typescript
@Entry
@Component
struct DarkModeDemo {
  // 从AppStorage获取主题设置
  @StorageLink('isDarkMode') isDarkMode: boolean = false

  build() {
    Column() {
      Text('当前主题')
        .fontColor(this.isDarkMode ? '#FFFFFF' : '#000000')
        .backgroundColor(this.isDarkMode ? '#000000' : '#FFFFFF')

      Button('切换主题')
        .onClick(() => {
          this.isDarkMode = !this.isDarkMode
        })
    }
    .width('100%')
    .height('100%')
  }
}
```

## 10.28 网络图片加载

### 10.28.1 基本图片加载

```typescript
@Component
struct ImageDemo {
  @State imageUrl: string = 'https://example.com/image.jpg'
  @State isLoading: boolean = true
  @State loadError: boolean = false

  build() {
    Stack() {
      if (this.isLoading) {
        LoadingProgress()
      }

      if (this.loadError) {
        Column() {
          Image($r('app.media.error'))
            .width(50)
            .height(50)
          Text('加载失败')
            .fontSize(12)
            .fontColor('#999999')
        }
      } else {
        Image(this.imageUrl)
          .width('100%')
          .height(200)
          .objectFit(ImageFit.Cover)
          .onLoad(() => {
            this.isLoading = false
            this.loadError = false
          })
          .onError(() => {
            this.isLoading = false
            this.loadError = true
          })
      }
    }
  }
}
```

### 10.28.2 图片占位符

```typescript
@Component
struct ImageWithPlaceholder {
  src: string
  placeholder: ResourceStr = $r('app.media.placeholder')

  @State imageUrl: string = ''
  @State isLoaded: boolean = false

  aboutToAppear() {
    this.imageUrl = this.src
  }

  build() {
    Stack() {
      // 占位图
      Image(this.placeholder)
        .width('100%')
        .height('100%')
        .opacity(this.isLoaded ? 0 : 1)

      // 实际图片
      Image(this.imageUrl)
        .width('100%')
        .height('100%')
        .opacity(this.isLoaded ? 1 : 0)
        .onLoad(() => {
          animateTo({ duration: 300 }, () => {
            this.isLoaded = true
          })
        })
    }
  }
}
```

## 10.29 本章最终总结

### 10.29.1 知识点全景图

```
┌─────────────────────────────────────────────────────────────┐
│                    ArkTS声明式UI知识体系                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    核心概念                           │   │
│  │  ├── UI = f(State)                                  │   │
│  │  ├── 声明式 vs 命令式                                │   │
│  │  └── 组件化思维                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   状态管理                           │   │
│  │  ├── @State / @Prop / @Link                        │   │
│  │  ├── @Provide / @Consume                           │   │
│  │  ├── @Observed / @ObjectLink                       │   │
│  │  └── @StorageLink / @StorageProp                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   UI构建                            │   │
│  │  ├── @Component / @Entry                          │   │
│  │  ├── @Builder / @BuilderParam                     │   │
│  │  ├── ForEach / LazyForEach                        │   │
│  │  └── 条件渲染（if/else）                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   布局与样式                         │   │
│  │  ├── Column / Row / Flex / Stack                  │   │
│  │  ├── 样式链式调用                                    │   │
│  │  ├── 尺寸单位（vp / % / px）                        │   │
│  │  └── 响应式布局                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   高级特性                           │   │
│  │  ├── 动画系统                                       │   │
│  │  ├── 手势系统                                       │   │
│  │  ├── 生命周期                                       │   │
│  │  └── 性能优化                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 10.29.2 装饰器速查表

| 装饰器 | 作用 | 持久化 | 适用场景 |
|--------|------|--------|----------|
| @State | 组件私有状态 | ❌ | 组件内部数据 |
| @Prop | 父→子单向传递 | ❌ | 显示传入数据 |
| @Link | 父子双向绑定 | ❌ | 共享修改 |
| @Provide | 提供数据给后代 | ❌ | 跨层级传递 |
| @Consume | 消费提供的数据 | ❌ | 接收跨层级数据 |
| @Observed | 观察类对象 | ❌ | 监听对象属性 |
| @ObjectLink | 链接被观察对象 | ❌ | 显示对象属性 |
| @StorageLink | 应用级双向存储 | ✅ | 持久化状态 |
| @StorageProp | 应用级单向存储 | ✅ | 只读持久化 |
| @Builder | 封装UI模板 | - | UI复用 |
| @BuilderParam | 插槽参数 | - | 内容分发 |

### 10.29.3 性能优化清单

**渲染优化**：
- [ ] 使用LazyForEach处理大列表
- [ ] 避免不必要的组件重渲染
- [ ] 减少组件嵌套层级
- [ ] 使用@Memo缓存计算结果

**加载优化**：
- [ ] 图片使用占位符
- [ ] 延迟加载非关键资源
- [ ] 分批加载数据
- [ ] 使用骨架屏

**代码优化**：
- [ ] 提取重复代码为组件
- [ ] 合理拆分组件粒度
- [ ] 使用常量代替硬编码
- [ ] 添加适当的注释

### 10.29.4 常见问题速查

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 状态变化但UI不更新 | 用了普通对象 | 使用@Observed |
| 子组件不响应父组件数据变化 | 用了@State而不是@Prop | 改用@Prop |
| 列表删除操作出错 | key重复 | 使用唯一ID作为key |
| 动画不流畅 | 动画太复杂 | 简化动画，使用硬件加速 |
| 图片加载失败 | URL错误或网络问题 | 添加错误处理和重试 |

### 10.29.5 下一步学习路径

学完本章后，建议按以下顺序继续学习：

1. **第11章 ArkTS高级语法**：深入学习泛型、接口、模块化
2. **第12章 常用UI组件**：学习更多系统组件
3. **第13章 布局体系**：深入学习布局组件
4. **第14章 列表与复杂交互**：掌握列表组件的高级用法
5. **第15章 动画系统**：深入学习动画

---

> 🎉 **恭喜你完成本章学习！**
>
> 本章我们系统学习了ArkTS声明式UI的核心知识。从状态管理到UI构建，从基础组件到性能优化，你应该已经对声明式UI开发有了全面的理解。
>
> 建议通过实践项目来巩固所学知识，比如实现一个完整的待办事项应用或用户资料页面。
>
> 下一章我们将学习更高级的语法特性，继续提升你的ArkTS开发能力！
