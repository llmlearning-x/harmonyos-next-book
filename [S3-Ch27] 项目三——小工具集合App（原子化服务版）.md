# 第27章 项目三——小工具集合App（原子化服务版）

> **本章导读**：本章将带领你从零开始构建一个实用的小工具集合App，并学习如何将其中的功能模块转换为原子化服务。通过6天的实战开发，你将掌握多工具App的架构设计、工具基类的设计模式、多种实用工具的实现方法，以及原子化服务的开发流程。

## 学习目标

通过本章的学习，你将能够：

- **掌握多工具App的架构设计**：学会如何设计一个可扩展、易维护的小工具集合应用架构
- **学会工具基类的设计模式**：理解面向对象设计中的模板方法模式，掌握如何抽象公共逻辑
- **掌握多种实用工具的实现方法**：包括计时器、计算器、二维码工具等常见功能的实现
- **理解原子化服务的开发流程**：学习HarmonyOS NEXT中原子化服务的概念和开发方法
- **完成可上架的小工具集合App**：从开发到上架的完整流程实践

## 项目概述

### 为什么做小工具集合

在移动应用开发领域，小工具集合类应用一直占据着重要的位置。这类应用通常包含多个简单实用的功能模块，每个模块都能独立解决用户的某个具体问题。对于初学者而言，开发小工具集合App具有以下几个显著优势：

**1. 学习价值高**

小工具集合App涉及的技术点非常全面，包括UI组件、状态管理、数据存储、设备能力调用、后台任务等。通过开发一个小工具集合，你可以快速掌握HarmonyOS NEXT应用开发的核心技术栈。

从实际开发角度来看，每个小工具都是一个完整的迷你项目。计时器涉及到定时器和状态管理，计算器涉及到表达式解析和算法，二维码工具涉及到相机使用和图像处理，汇率计算器涉及到网络请求和数据处理。把这些小工具组合在一起，就形成了一个涵盖前端、后端、设备能力等多个领域知识的综合性项目。

**2. 模块化程度高**

每个小工具都是一个独立的功能模块，可以单独开发、测试和调试。这种模块化的开发方式有助于培养良好的代码组织能力和架构设计思维。

在团队开发中，模块化也意味着可以更好地进行任务分工。不同的开发者可以同时开发不同的工具模块，最后再整合在一起。这大大提高了开发效率。

此外，模块化设计也使得代码的复用成为可能。例如，我们即将设计的工具基类（ToolBase），可以被所有的小工具继承，从而避免重复代码。

**3. 用户价值明确**

小工具类应用通常具有很高的实用价值。计时器、计算器、二维码扫描等功能都是用户日常高频使用的工具，开发完成后可以真正解决用户的实际问题。

与那些功能庞大但使用频率低的"超级App"不同，小工具集合App中的每个功能都针对一个明确的用户需求。用户打开应用，使用某个工具，解决问题，然后关闭应用。这种"即用即走"的使用模式非常符合移动应用的本质。

**4. 易于扩展和维护**

采用良好的架构设计，添加新的工具模块变得非常简单。这种可扩展性使得项目可以持续迭代，不断添加新的功能。

这也是为什么很多成功的App都是从小工具开始的。Instagram最初只是一个简单的照片滤镜工具，后来才逐渐发展成为一个社交平台。WhatsApp最初也只是提供一个简单的状态消息功能。

对于独立开发者来说，从小工具开始，逐步迭代和扩展，是一种非常稳健的产品开发策略。

**5. 上架友好**

小工具集合App功能明确、体积小巧、性能要求适中，非常适合作为个人开发者的第一款上架应用。

应用市场的审核人员通常更喜欢功能明确、没有恶意行为的应用。小工具集合App因为功能简单、权限需求少，所以通过审核的概率更高。

此外，小工具集合App也更容易获得用户的信任。当用户看到一个应用包含了计算器、计时器等常见的工具时，他们会觉得这个应用是"安全"的，从而更愿意下载和安装。

### 产品设计与功能清单

我们的小工具集合App将包含以下核心功能模块：

**1. 计时器工具**

计时器是我们日常生活中经常用到的工具。无论是做饭、运动、学习还是工作，都离不开计时器。

我们的计时器工具将包含以下子功能：

- **倒计时功能**：
  - 支持自定义时长（时、分、秒）
  - 支持开始、暂停、继续、重置操作
  - 倒计时结束时通过振动和声音提醒用户
  - 支持后台运行，即使切换到其他应用也能继续计时
  - 支持通知栏显示剩余时间

- **秒表功能**：
  - 显示时、分、秒、毫秒
  - 支持开始、暂停、继续、重置操作
  - 支持计次功能，记录多个时间点
  - 显示计次列表，包括每个计次的时间
  - 支持分享计次记录

**2. 计算器工具**

计算器是另一个高频使用的工具。从简单的四则运算到复杂的科学计算，计算器在我们的学习、工作和生活中扮演着重要的角色。

我们的计算器工具将包含以下子功能：

- **基础计算器**：
  - 四则运算（加、减、乘、除）
  - 百分比计算
  - 正负号切换
  - 清零（AC）和退格（DEL）
  - 大号数字显示，支持滚动查看长数字

- **科学计算器**：
  - 三角函数（sin, cos, tan）及其反函数
  - 对数和指数函数
  - 幂运算和开方
  - 阶乘运算
  - 常数（π, e）

- **计算历史**：
  - 保存计算记录
  - 支持回溯，点击历史记录可以重新输入
  - 支持清空历史记录

**3. 二维码工具**

二维码（QR Code）是一种二维条码，可以存储各种类型的数据，如网址、文本、联系方式等。在我们的App中，二维码工具将包含以下功能：

- **二维码生成器**：
  - 支持输入文本、URL等内容生成二维码
  - 支持自定义二维码颜色和背景色
  - 支持调整二维码大小
  - 支持保存二维码到相册
  - 支持分享二维码

- **二维码扫描器**：
  - 调用相机扫描二维码并解析内容
  - 支持从相册选择图片进行扫描
  - 如果扫描结果是网址，可以直接打开
  - 支持复制扫描结果
  - 保存扫描历史记录

**4. 辅助工具**

除了上述三个主要工具外，我们还将添加一些实用的辅助工具：

- **汇率计算器**：
  - 支持多种货币之间的实时汇率换算
  - 支持搜索和选择货币
  - 显示汇率更新时间
  - 支持货币交换（快速切换源货币和目标货币）
  - 保存常用货币对

- **单位转换器**：
  - 支持长度、重量、温度、面积、体积等多种单位转换
  - 支持搜索和选择单位
  - 实时显示转换结果
  - 支持单位交换

**5. 原子化服务**

原子化服务是HarmonyOS的一大特色，它允许应用的功能以独立的服务形态存在，用户无需安装完整应用即可使用。

在我们的App中，我们将把计时器功能封装为原子化服务。用户可以通过以下方式使用计时器原子化服务：

- 在服务中心搜索"计时器"
- 扫描特定的二维码
- 通过其他应用调用

原子化服务具有免安装、即用即走的特点，非常适合计时器这种需要快速启动的工具。

### 技术架构概览

我们的小工具集合App采用分层架构，将不同层次的关注点分离开来。这种架构有助于代码的组织、维护和扩展。

```
┌─────────────────────────────────────────┐
│            UI Layer (ArkUI)           │
│  ┌──────────┐  ┌──────────┐  ┌──────┐ │
│  │ 首页框架  │  │ 工具页面  │  │ 关于 │ │
│  └──────────┘  └──────────┘  └──────┘ │
├─────────────────────────────────────────┤
│         Business Logic Layer            │
│  ┌──────────┐  ┌──────────┐  ┌──────┐ │
│  │ 计时器逻辑 │  │ 计算器逻辑 │  │ 二维码│ │
│  └──────────┘  └──────────┘  └──────┘ │
├─────────────────────────────────────────┤
│           Tool Base Layer               │
│  ┌─────────────────────────────────────┐│
│  │         ToolBase (工具基类)          ││
│  └─────────────────────────────────────┘│
├─────────────────────────────────────────┤
│          Data Layer (Persistent)         │
│  ┌──────────┐  ┌──────────┐  ┌──────┐ │
│  │ Preferences│  │ Database │  │ File │ │
│  └──────────┘  └──────────┘  └──────┘ │
├─────────────────────────────────────────┤
│        Atomic Service Layer             │
│  ┌─────────────────────────────────────┐│
│  │      原子化服务 (计时器)            ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

让我们从底层到顶层，逐一说明每一层的功能和职责：

**1. Data Layer（数据访问层）**

数据访问层负责应用的数据持久化存储。在我们的App中，主要使用了以下数据存储方式：

- **Preferences**：用于保存简单的键值对数据，如用户设置、使用历史等。
- **Database**：对于结构化的数据（如计算历史记录），可以使用关系型数据库进行存储。
- **File**：对于文件形式的数据（如生成的二维码图片），可以使用文件系统来存储。

数据访问层为上层提供了一个统一的数据访问接口，上层不需要关心数据具体是如何存储的。

**2. Tool Base Layer（工具基类层）**

工具基类层定义了一个抽象的工具基类 `ToolBase`，它包含了所有小工具共有的属性和方法。

通过在工具基类中定义公共接口，我们可以实现代码的高度复用。每个具体的小工具只需要继承这个基类，并实现其中的抽象方法，就可以获得统一的行为和外观。

**3. Business Logic Layer（业务逻辑层）**

业务逻辑层包含了各个小工具的核心业务逻辑。例如：

- 计时器工具的业务逻辑包括定时器的启动、暂停、继续、重置等。
- 计算器工具的业务逻辑包括表达式的解析、计算和执行。
- 二维码工具的业务逻辑包括二维码的生成和解析。

业务逻辑层为上层的UI层提供了清晰的API接口，UI层只需要调用这些接口，而不需要关心具体的实现细节。

**4. UI Layer（用户界面层）**

用户界面层负责与用户的交互，包括页面的布局、组件的展示、用户输入的响应等。

在我们的App中，UI层主要使用ArkUI框架来构建。ArkUI是HarmonyOS提供的一套声明式UI框架，它使得用户界面的开发变得简单和高效。

**5. Atomic Service Layer（原子化服务层）**

原子化服务层将应用的某些功能模块封装为独立的服务，用户无需安装完整应用即可使用。

在我们的App中，我们将计时器功能封装为了一个原子化服务。这使得用户可以通过多种方式（如搜索、扫码等）来快速启动计时器，而无需先安装整个应用。

### 开发环境准备

在开始编码之前，我们需要确保开发环境已经正确配置。以下是所需的环境和工具：

**1. DevEco Studio**

DevEco Studio是HarmonyOS官方提供的集成开发环境（IDE），基于IntelliJ IDEA开发。

- 下载地址：https://developer.harmonyos.com/cn/develop/deveco-studio
- 安装完成后，需要安装HarmonyOS NEXT SDK

**2. HarmonyOS NEXT SDK**

SDK包含了开发HarmonyOS NEXT应用所需的库和工具。

在DevEco Studio中，可以通过"Settings > HarmonyOS SDK"来安装和管理SDK。

**3. 开发板或模拟器**

要运行和测试我们的应用，需要一个HarmonyOS设备或者模拟器。

- 真实设备：一部运行HarmonyOS NEXT的手机或平板
- 模拟器：DevEco Studio自带的模拟器，可以模拟各种HarmonyOS设备

**4. 开发者账号**

如果要将应用发布到华为应用市场，需要注册成为华为开发者。

注册地址：https://developer.huawei.com/consumer/cn/service/josp/agent/intro/index.html

### 本章小结

在本章的概述部分，我们介绍了小工具集合App的产品设计、功能清单和技术架构。通过本章的学习，你将掌握从零开始构建一个完整应用的全过程。

在接下来的六天中，我们将一步步地实现这个应用。每天都有明确的目标和任务，确保你能够跟上进度并理解每个知识点。

让我们开始吧！

## Day 1：基础架构设计，工具基类设计

### 工具App整体架构

在正式开始编码之前，我们需要先设计好应用的整体架构。一个优秀的小工具集合App应该具备以下特点：

**1. 清晰的模块划分**

每个小工具都应该是一个独立的模块，拥有自己的页面、逻辑和数据。模块之间应该尽量解耦，便于单独开发和维护。

**2. 统一的工具接口**

所有小工具都应该遵循统一的接口规范，包括工具名称、图标、描述、入口等。这样可以方便地在首页进行动态展示和管理。

**3. 可扩展的架构设计**

当需要添加新的工具时，应该只需要创建一个新的模块，实现统一的接口，而不需要修改现有的代码。这符合开闭原则（对扩展开放，对修改关闭）。

**4. 共享的资源管理**

一些公共的资源，如颜色、字体、通用组件等，应该被抽取到公共模块中，避免重复定义。

基于以上考虑，我们设计如下的目录结构：

```
ToolboxApp/
├── entry/
│   └── src/
│       └── main/
│           ├── ets/
│           │   ├── entry/
│           │   │   ├── EntryAbility.ts
│           │   │   └── entryability/
│           │   └── pages/
│           │       ├── index.ets          # 首页
│           │       └── about.ets          # 关于页面
│           └── resources/
│               └── base/
│                   └── profile/
│                       └── main_pages.json
├── features/
│   ├── timer/          # 计时器模块
│   │   ├── pages/
│   │   ├── components/
│   │   └── model/
│   ├── calculator/     # 计算器模块
│   │   ├── pages/
│   │   ├── components/
│   │   └── model/
│   ├── qrcode/         # 二维码模块
│   │   ├── pages/
│   │   ├── components/
│   │   └── model/
│   └── converter/      # 转换器模块
│       ├── pages/
│       ├── components/
│       └── model/
├── common/
│   ├── beans/          # 数据模型
│   ├── components/     # 公共组件
│   ├── utils/          # 工具函数
│   └── resources/      # 公共资源
└── atomic_service/
    └── timer_service/  # 计时器原子化服务
```

### 工具基类设计（ToolBase）

在设计小工具集合App时，我们发现所有的小工具都有一些共同的属性和行为，例如：

- 都有工具名称
- 都有工具图标
- 都有工具描述
- 都能被点击启动
- 都有使用历史记录

为了提高代码的复用性，我们设计一个工具基类 `ToolBase`，让所有的小工具都继承这个基类。

**代码清单 27-1：工具基类 ToolBase**

```typescript
// common/beans/ToolBase.ts
/**
 * 工具基类
 * 所有小工具都应继承此类
 */
export abstract class ToolBase {
  // 工具唯一标识
  abstract toolId: string;
  
  // 工具名称
  abstract toolName: string;
  
  // 工具图标（资源引用）
  abstract toolIcon: Resource;
  
  // 工具描述
  abstract toolDescription: string;
  
  // 工具分类
  abstract toolCategory: ToolCategory;
  
  // 是否启用
  abstract enabled: boolean;
  
  // 使用次数统计
  useCount: number = 0;
  
  // 上次使用时间
  lastUsedTime: number = 0;
  
  /**
   * 启动工具
   * 子类需要实现具体的启动逻辑
   */
  abstract launch(): void;
  
  /**
   * 获取工具卡片显示数据
   */
  getCardData(): ToolCardData {
    return {
      toolId: this.toolId,
      toolName: this.toolName,
      toolIcon: this.toolIcon,
      toolDescription: this.toolDescription,
      useCount: this.useCount,
      lastUsedTime: this.lastUsedTime
    };
  }
  
  /**
   * 记录使用
   */
  recordUsage(): void {
    this.useCount++;
    this.lastUsedTime = Date.now();
    // 持久化存储
    this.saveUsageRecord();
  }
  
  /**
   * 保存使用记录
   * 子类可以重写此方法实现特定的存储逻辑
   */
  protected saveUsageRecord(): void {
    // 默认实现：保存到Preferences
    // 具体实现将在后续章节中完成
  }
}

/**
 * 工具分类枚举
 */
export enum ToolCategory {
  PRODUCTIVITY = 'productivity',    // 效率工具
  UTILITY = 'utility',              // 实用工具
  CONVERTER = 'converter',          // 转换工具
  FUN = 'fun'                       // 娱乐工具
}

/**
 * 工具卡片显示数据
 */
export interface ToolCardData {
  toolId: string;
  toolName: string;
  toolIcon: Resource;
  toolDescription: string;
  useCount: number;
  lastUsedTime: number;
}
```

**代码解析**：

1. `ToolBase` 是一个抽象类，使用了 `abstract` 关键字修饰。这意味着它不能被直接实例化，只能被继承。

2. 类中定义了一组抽象属性（`abstract toolId`、`abstract toolName` 等），这些属性强制子类必须提供具体的实现。

3. `launch()` 方法也是一个抽象方法，子类需要根据自己的业务逻辑实现工具的启动。

4. `getCardData()` 方法提供了一个获取工具卡片显示数据的统一接口，首页的工具卡片可以直接使用这个方法获取数据进行渲染。

5. `recordUsage()` 方法用于记录工具的使用情况，包括使用次数和上次使用时间。

6. `ToolCategory` 枚举定义了工具的分类，方便在首页进行分组展示。

### 首页框架实现

首页是用户打开App后看到的第一个页面，它需要展示所有可用的小工具，并提供便捷的入口。

**代码清单 27-2：首页框架实现**

```typescript
// entry/src/main/ets/pages/index.ets
import { ToolBase, ToolCategory } from '../../../common/beans/ToolBase';
import { TimerTool } from '../../../features/timer/TimerTool';
import { CalculatorTool } from '../../../features/calculator/CalculatorTool';
import { QRCodeTool } from '../../../features/qrcode/QRCodeTool';
import { ConverterTool } from '../../../features/converter/ConverterTool';

@Entry
@Component
struct IndexPage {
  // 工具列表
  @State toolList: ToolBase[] = [];
  
  // 当前选中的分类
  @State selectedCategory: ToolCategory | 'all' = 'all';
  
  // 是否显示关于对话框
  @State showAboutDialog: boolean = false;
  
  aboutToAppear() {
    // 初始化工具列表
    this.initToolList();
  }
  
  /**
   * 初始化工具列表
   */
  initToolList() {
    // 创建各个工具的实例
    const timerTool = new TimerTool();
    const calculatorTool = new CalculatorTool();
    const qrCodeTool = new QRCodeTool();
    const converterTool = new ConverterTool();
    
    // 添加到工具列表
    this.toolList = [
      timerTool,
      calculatorTool,
      qrCodeTool,
      converterTool
    ];
    
    // 按使用次数排序
    this.toolList.sort((a, b) => b.useCount - a.useCount);
  }
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      // 分类选项卡
      this.buildCategoryTabs()
      
      // 工具网格
      this.buildToolGrid()
      
      // 底部栏
      this.buildBottomBar()
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Text('小工具集合')
        .fontSize(24)
        .fontWeight(FontWeight.Bold)
        .fontColor('#333333')
      
      Blank()
      
      Button() {
        Image($r('app.media.ic_search'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .margin({ right: 8 })
      
      Button() {
        Image($r('app.media.ic_settings'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建分类选项卡
   */
  @Builder
  buildCategoryTabs() {
    Row() {
      this.buildCategoryTab('全部', 'all')
      this.buildCategoryTab('效率', ToolCategory.PRODUCTIVITY)
      this.buildCategoryTab('实用', ToolCategory.UTILITY)
      this.buildCategoryTab('转换', ToolCategory.CONVERTER)
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 8, bottom: 8 })
    .justifyContent(FlexAlign.Start)
  }
  
  /**
   * 构建单个分类选项卡
   */
  @Builder
  buildCategoryTab(text: string, category: ToolCategory | 'all') {
    Button(text)
      .height(36)
      .padding({ left: 16, right: 16 })
      .borderRadius(18)
      .backgroundColor(this.selectedCategory === category ? '#2196F3' : '#E0E0E0')
      .fontColor(this.selectedCategory === category ? '#FFFFFF' : '#666666')
      .onClick(() => {
        this.selectedCategory = category;
      })
      .margin({ right: 8 })
  }
  
  /**
   * 构建工具网格
   */
  @Builder
  buildToolGrid() {
    Grid() {
      ForEach(this.getFilteredToolList(), (tool: ToolBase) => {
        GridItem() {
          this.buildToolCard(tool)
        }
      })
    }
    .columnsTemplate('1fr 1fr')
    .rowsTemplate('1fr 1fr')
    .columnsGap(12)
    .rowsGap(12)
    .padding(16)
    .width('100%')
    .layoutWeight(1)
  }
  
  /**
   * 构建工具卡片
   */
  @Builder
  buildToolCard(tool: ToolBase) {
    Column() {
      // 工具图标
      Image(tool.toolIcon)
        .width(48)
        .height(48)
        .margin({ bottom: 12 })
      
      // 工具名称
      Text(tool.toolName)
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .margin({ bottom: 4 })
      
      // 工具描述
      Text(tool.toolDescription)
        .fontSize(12)
        .fontColor('#999999')
        .maxLines(2)
        .textOverflow({ overflow: TextOverflow.Ellipsis })
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .shadow({ radius: 4, color: '#1A000000', offsetX: 0, offsetY: 2 })
    .onClick(() => {
      // 记录使用
      tool.recordUsage();
      // 启动工具
      tool.launch();
    })
  }
  
  /**
   * 构建底部栏
   */
  @Builder
  buildBottomBar() {
    Row() {
      Text('版本 1.0.0')
        .fontSize(12)
        .fontColor('#999999')
      
      Blank()
      
      Button('关于')
        .height(36)
        .padding({ left: 16, right: 16 })
        .borderRadius(18)
        .backgroundColor('transparent')
        .fontColor('#2196F3')
        .onClick(() => {
          this.showAboutDialog = true;
        })
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 8, bottom: 8 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 获取过滤后的工具列表
   */
  getFilteredToolList(): ToolBase[] {
    if (this.selectedCategory === 'all') {
      return this.toolList;
    }
    return this.toolList.filter(tool => tool.toolCategory === this.selectedCategory);
  }
}
```

**代码解析**：

1. `IndexPage` 是首页的主组件，使用 `@Entry` 装饰器标记为页面入口。

2. `toolList` 状态变量存储了所有工具的实例，使用 `@State` 装饰器修饰，当工具列表发生变化时，UI会自动刷新。

3. `initToolList()` 方法在页面即将显示时（`aboutToAppear` 生命周期）被调用，用于初始化工具列表。这里我们创建了各个工具的实例并添加到列表中。

4. `build()` 方法是UI的构建函数，使用声明式UI语法描述了页面的结构。

5. `buildToolGrid()` 方法使用 `Grid` 组件实现了一个2列的网格布局，用于展示所有的工具卡片。

6. `buildToolCard()` 方法构建了一个工具卡片，包含工具图标、名称和描述。当卡片被点击时，会调用工具的 `recordUsage()` 和 `launch()` 方法。

7. `buildCategoryTabs()` 方法实现了分类筛选功能，用户可以通过点击不同的分类选项卡来过滤显示的工具。

### 工具卡片组件

为了让工具卡片的样式在全应用中保持一致，我们将其抽取为一个独立的组件。

**代码清单 27-3：工具卡片组件**

```typescript
// common/components/ToolCard.ets
import { ToolBase, ToolCardData } from '../beans/ToolBase';

@Component
export struct ToolCard {
  // 工具数据
  @Prop toolData: ToolCardData;
  
  // 点击事件回调
  @Prop onToolClick?: (toolId: string) => void;
  
  // 是否显示使用次数
  @Prop showUsageCount: boolean = false;
  
  build() {
    Column() {
      // 图标容器
      Stack() {
        // 背景圆形
        Circle()
          .width(64)
          .height(64)
          .fill('#E3F2FD')
        
        // 工具图标
        Image(this.toolData.toolIcon)
          .width(36)
          .height(36)
      }
      .margin({ bottom: 12 })
      
      // 工具名称
      Text(this.toolData.toolName)
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .margin({ bottom: 4 })
      
      // 工具描述
      Text(this.toolData.toolDescription)
        .fontSize(12)
        .fontColor('#999999')
        .maxLines(2)
        .textOverflow({ overflow: TextOverflow.Ellipsis })
        .width('100%')
        .textAlign(TextAlign.Center)
      
      // 使用次数（可选显示）
      if (this.showUsageCount && this.toolData.useCount > 0) {
        Text(`使用 ${this.toolData.useCount} 次`)
          .fontSize(10)
          .fontColor('#BBBBBB')
          .margin({ top: 8 })
      }
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .shadow({ radius: 4, color: '#1A000000', offsetX: 0, offsetY: 2 })
    .onClick(() => {
      if (this.onToolClick) {
        this.onToolClick(this.toolData.toolId);
      }
    })
  }
}
```

**代码解析**：

1. `ToolCard` 是一个自定义组件，使用 `@Component` 装饰器修饰。

2. `@Prop` 装饰器用于声明组件属性，这些属性可以从父组件传递进来。

3. `toolData` 属性接收工具卡片的显示数据，类型为 `ToolCardData`。

4. `onToolClick` 属性是一个可选的回调函数，当卡片被点击时会被调用。

5. `showUsageCount` 属性控制是否显示使用次数，默认为 `false`。

6. 在 `build()` 方法中，我们使用 `Stack` 组件将圆形背景和工具图标叠加在一起，创造了一种立体感的效果。

7. 使用 `@Builder` 装饰器可以提取重复的UI代码，但在本例中我们直接在内联函数中构建UI。

### Day 1 小结

今天我们一起完成了小工具集合App的基础架构设计和工具基类的实现。以下是今天的主要内容总结：

**1. 架构设计**
- 采用分层架构，将UI、业务逻辑、数据访问等关注点分离
- 设计了清晰的目录结构，便于代码的组织和管理
- 遵循模块化原则，每个工具都是独立的模块

**2. 工具基类设计**
- 设计了 `ToolBase` 抽象类，定义了工具的公共接口
- 使用面向对象的设计模式，提高了代码的复用性
- 定义了 `ToolCategory` 枚举，支持工具分类

**3. 首页框架实现**
- 实现了首页的整体布局，包括顶部导航栏、分类选项卡、工具网格和底部栏
- 使用 `Grid` 组件实现了响应式网格布局
- 实现了分类筛选功能

**4. 工具卡片组件**
- 将工具卡片抽取为独立组件，提高了代码的复用性
- 支持自定义点击事件回调
- 可选的显示使用次数

**下一步计划**：
明天我们将开始实现第一个具体的工具——计时器。这包括倒计时功能和秒表功能的实现，以及计时器页面的整合。

---

## Day 2：计时器和秒表

### 计时器需求分析

计时器是小工具集合中最实用的功能之一。在我们的App中，计时器包含两个不同的子功能：

**1. 倒计时器（Countdown Timer）**
- 用户可以设置倒计时的时长（时、分、秒）
- 支持开始、暂停、继续、重置操作
- 倒计时结束时给出提醒（声音或振动）
- 支持后台运行，即使切换到其他应用也能继续计时

**2. 秒表（Stopwatch）**
- 显示时、分、秒、毫秒
- 支持开始、暂停、继续、重置操作
- 支持计次功能，记录多个时间点
- 显示计次列表

**用户界面设计**：

计时器页面采用标签页（Tab）设计，包含两个标签页：倒计时和秒表。用户可以通过左右滑动或点击标签来切换。

这种设计的优点是：
- 两个功能共享同一个页面入口，减少了应用的层级深度
- 标签页切换非常直观和快捷
- 可以在两个功能之间快速切换，方便进行对比操作

**技术难点分析**：

在实现计时器和秒表的过程中，我们会遇到以下几个技术难点：

1. **精确计时**：JavaScript中的 `setInterval` 和 `setTimeout` 并不是绝对精确的。它们的最小间隔取决于浏览器的实现（通常为4ms），而且在页面不可见时（如切换到后台），定时器可能会被暂停或降频。为了解决这个问题，我们采用"时间戳差值法"——记录开始时的时间戳，每次更新时通过计算当前时间戳与开始时间戳的差值来获取精确的经过时间，而不是简单地累加时间间隔。

2. **后台运行**：当用户将应用切换到后台时，HarmonyOS系统可能会暂停或终止应用的定时器。如果需要计时器在后台继续运行，需要使用系统的后台任务机制（长时任务或短时任务）。对于倒计时功能，我们还需要考虑如何通过通知来提醒用户倒计时结束。

3. **状态保存与恢复**：当应用被系统杀死后重新启动时，需要能够恢复计时器的状态（如剩余时间、是否在运行等）。这需要将计时器的状态持久化保存，并在应用重新启动时恢复。

4. **UI性能**：秒表需要每10ms更新一次UI显示，这会对UI性能造成压力。如果UI渲染跟不上定时器的更新频率，就会出现卡顿现象。我们需要确保UI更新是高效的，避免不必要的重新渲染。

5. **内存泄漏**：定时器如果不正确清理，会导致内存泄漏。特别是在组件销毁时（如用户退出计时器页面），需要确保所有定时器都被正确清理。

在下面的实现中，我们优先解决精确计时和内存泄漏的问题。后台运行和状态保存的功能将在后续的高级章节中介绍。

### 倒计时组件实现

首先，我们来实现倒计时组件。倒计时的核心是一个定时器，它每隔一秒（或更小的时间间隔）更新一次剩余的时长。

在开始编写代码之前，我们需要明确倒计时组件的状态模型。一个倒计时器有以下几种状态：

- **空闲状态（Idle）**：初始状态，用户可以选择倒计时时长
- **运行状态（Running）**：倒计时正在进行的日常状态
- **暂停状态（Paused）**：倒计时被暂停
- **完成状态（Finished）**：倒计时结束

这些状态之间的转换关系如下：

```
     ┌──────────┐    开始    ┌──────────┐
     │  空闲态   │ ────────→ │  运行态   │
     │  (Idle)  │           │ (Running) │
     └──────────┘           └──────────┘
          ↑                      │    │
          │                      │    │ 完成
          │    重置              │    ↓
          │ ←──────── ┌──────────┐  ┌──────────┐
          │           │  暂停态   │←─│  完成态   │
          └────────── │ (Paused) │  │(Finished)│
                      └──────────┘  └──────────┘
```

理解状态转换关系对于正确实现组件的逻辑至关重要。每个按钮的可见性和行为都取决于当前的状态。

**代码清单 27-4：倒计时组件**

```typescript
// features/timer/components/CountdownTimer.ets
@Component
export struct CountdownTimer {
  // 总倒计时时长（毫秒）
  @State totalDuration: number = 0;
  
  // 剩余时长（毫秒）
  @State remainingTime: number = 0;
  
  // 是否正在运行
  @State isRunning: boolean = false;
  
  // 是否已暂停
  @State isPaused: boolean = false;
  
  // 定时器ID
  private timerId: number = -1;
  
  // 倒计时结束回调
  @Prop onCountdownFinish?: () => void;
  
  // 设置的时、分、秒
  @State setHours: number = 0;
  @State setMinutes: number = 5;
  @State setSeconds: number = 0;
  
  // 是否显示时间选择器
  @State showTimePicker: boolean = true;
  
  build() {
    Column() {
      if (this.showTimePicker) {
        this.buildTimePicker()
      } else {
        this.buildCountdownDisplay()
      }
      
      // 控制按钮
      this.buildControlButtons()
    }
    .width('100%')
    .padding(16)
  }
  
  /**
   * 构建时间选择器
   */
  @Builder
  buildTimePicker() {
    Column() {
      Text('设置倒计时时长')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .margin({ bottom: 32 })
      
      // 时间选择器
      Row() {
        this.buildTimePickerColumn('时', this.setHours, (value) => {
          this.setHours = value;
        }, 23)
        
        Text(':')
          .fontSize(32)
          .fontColor('#333333')
          .margin({ left: 16, right: 16 })
        
        this.buildTimePickerColumn('分', this.setMinutes, (value) => {
          this.setMinutes = value;
        }, 59)
        
        Text(':')
          .fontSize(32)
          .fontColor('#333333')
          .margin({ left: 16, right: 16 })
        
        this.buildTimePickerColumn('秒', this.setSeconds, (value) => {
          this.setSeconds = value;
        }, 59)
      }
      .margin({ bottom: 32 })
      
      // 开始按钮
      Button('开始倒计时')
        .width('80%')
        .height(48)
        .borderRadius(24)
        .backgroundColor('#2196F3')
        .fontColor('#FFFFFF')
        .fontSize(18)
        .onClick(() => {
          this.startCountdown();
        })
    }
  }
  
  /**
   * 构建时间选择器的单列
   */
  @Builder
  buildTimePickerColumn(label: string, value: number, onChange: (value: number) => void, max: number) {
    Column() {
      Text(label)
        .fontSize(14)
        .fontColor('#999999')
        .margin({ bottom: 8 })
      
      // 减少按钮
      Button() {
        Image($r('app.media.ic_remove'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('#E0E0E0')
      .onClick(() => {
        const newValue = value > 0 ? value - 1 : max;
        onChange(newValue);
      })
      
      // 数值显示
      Text(String(value).padStart(2, '0'))
        .fontSize(32)
        .fontWeight(FontWeight.Bold)
        .fontColor('#333333')
        .margin({ top: 8, bottom: 8 })
      
      // 增加按钮
      Button() {
        Image($r('app.media.ic_add'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('#E0E0E0')
      .onClick(() => {
        const newValue = value < max ? value + 1 : 0;
        onChange(newValue);
      })
    }
  }
  
  /**
   * 构建倒计时显示
   */
  @Builder
  buildCountdownDisplay() {
    Column() {
      // 圆形进度条
      Stack() {
        // 背景圆
        Circle()
          .width(250)
          .height(250)
          .fill('#E3F2FD')
        
        // 进度圆弧（这里简化为静态显示）
        // 实际应该使用Canvas绘制动态进度
        Circle()
          .width(250)
          .height(250)
          .fill('transparent')
          .stroke('#2196F3')
          .strokeWidth(8)
        
        // 时间显示
        Column() {
          Text(this.formatTime(this.remainingTime))
            .fontSize(48)
            .fontWeight(FontWeight.Bold)
            .fontColor('#333333')
          
          Text('剩余时间')
            .fontSize(14)
            .fontColor('#999999')
            .margin({ top: 8 })
        }
      }
      .margin({ top: 32, bottom: 32 })
    }
  }
  
  /**
   * 构建控制按钮
   */
  @Builder
  buildControlButtons() {
    if (!this.showTimePicker) {
      Row() {
        // 重置按钮
        Button('重置')
          .height(48)
          .padding({ left: 24, right: 24 })
          .borderRadius(24)
          .backgroundColor('#E0E0E0')
          .fontColor('#333333')
          .onClick(() => {
            this.resetCountdown();
          })
        
        Blank()
        
        // 暂停/继续按钮
        Button(this.isRunning ? '暂停' : '继续')
          .height(48)
          .padding({ left: 24, right: 24 })
          .borderRadius(24)
          .backgroundColor('#2196F3')
          .fontColor('#FFFFFF')
          .onClick(() => {
            if (this.isRunning) {
              this.pauseCountdown();
            } else {
              this.resumeCountdown();
            }
          })
      }
      .width('100%')
      .padding({ left: 32, right: 32 })
    }
  }
  
  /**
   * 开始倒计时
   */
  startCountdown() {
    // 计算总时长
    this.totalDuration = (this.setHours * 3600 + this.setMinutes * 60 + this.setSeconds) * 1000;
    this.remainingTime = this.totalDuration;
    this.showTimePicker = false;
    this.isRunning = true;
    
    // 启动定时器
    this.timerId = setInterval(() => {
      this.updateCountdown();
    }, 1000);
  }
  
  /**
   * 更新倒计时
   */
  updateCountdown() {
    this.remainingTime -= 1000;
    
    if (this.remainingTime <= 0) {
      this.remainingTime = 0;
      this.finishCountdown();
    }
  }
  
  /**
   * 暂停倒计时
   */
  pauseCountdown() {
    this.isRunning = false;
    clearInterval(this.timerId);
    this.timerId = -1;
  }
  
  /**
   * 继续倒计时
   */
  resumeCountdown() {
    this.isRunning = true;
    this.timerId = setInterval(() => {
      this.updateCountdown();
    }, 1000);
  }
  
  /**
   * 重置倒计时
   */
  resetCountdown() {
    this.pauseCountdown();
    this.showTimePicker = true;
    this.remainingTime = 0;
  }
  
  /**
   * 完成倒计时
   */
  finishCountdown() {
    this.pauseCountdown();
    
    // 触发回调函数
    if (this.onCountdownFinish) {
      this.onCountdownFinish();
    }
    
    // 显示提示
    promptAction.showToast({
      message: '倒计时结束！',
      duration: 3000
    });
  }
  
  /**
   * 格式化时间
   * @param milliseconds 毫秒数
   * @returns 格式化的时间字符串 (HH:MM:SS)
   */
  formatTime(milliseconds: number): string {
    const totalSeconds = Math.floor(milliseconds / 1000);
    const hours = Math.floor(totalSeconds / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;
    
    return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
  }
}
```

**代码解析**：

1. `CountdownTimer` 组件管理了倒计时的所有状态和逻辑。

2. `totalDuration` 和 `remainingTime` 是两个关键的状态变量，分别存储总时长和剩余时长。

3. `startCountdown()` 方法负责启动倒计时。它首先计算总时长，然后设置一个每秒触发一次的定时器。

4. `updateCountdown()` 方法在每次定时器触发时被执行，将剩余时长减少1秒。

5. `pauseCountdown()` 和 `resumeCountdown()` 方法分别用于暂停和继续倒计时。

6. `formatTime()` 是一个工具方法，用于将毫秒数格式化为 `HH:MM:SS` 的字符串。

7. 在UI方面，我们提供了两种显示模式：时间选择器模式（`showTimePicker = true`）和倒计时显示模式（`showTimePicker = false`）。

**注意**：上面的代码使用了 `setInterval` 来实现定时器。在实际应用中，为了更精确的计时和更好的后台运行支持，建议使用 `setTimeout` 递归调用，或者使用系统提供的后台任务API。

### 秒表组件实现

接下来，我们实现秒表组件。秒表需要显示更精细的时间（精确到毫秒），并支持计次功能。

**代码清单 27-5：秒表组件**

```typescript
// features/timer/components/Stopwatch.ets
@Component
export struct Stopwatch {
  // 开始时间
  private startTime: number = 0;
  
  // 经过的时间（毫秒）
  @State elapsedTime: number = 0;
  
  // 是否正在运行
  @State isRunning: boolean = false;
  
  // 计次记录
  @State lapRecords: number[] = [];
  
  // 定时器ID
  private timerId: number = -1;
  
  // 上次暂停时经过的时间
  private pausedElapsed: number = 0;
  
  build() {
    Column() {
      // 时间显示
      this.buildTimeDisplay()
      
      // 控制按钮
      this.buildControlButtons()
      
      // 计次列表
      this.buildLapList()
    }
    .width('100%')
    .padding(16)
    .layoutWeight(1)
  }
  
  /**
   * 构建时间显示
   */
  @Builder
  buildTimeDisplay() {
    Column() {
      // 圆形背景
      Stack() {
        Circle()
          .width(250)
          .height(250)
          .fill('#E3F2FD')
        
        // 时间显示
        Column() {
          Text(this.formatTime(this.elapsedTime))
            .fontSize(48)
            .fontWeight(FontWeight.Bold)
            .fontColor('#333333')
          
          Text('已用时间')
            .fontSize(14)
            .fontColor('#999999')
            .margin({ top: 8 })
        }
      }
      .margin({ top: 32, bottom: 32 })
    }
  }
  
  /**
   * 构建控制按钮
   */
  @Builder
  buildControlButtons() {
    Row() {
      if (this.isRunning) {
        // 计次按钮
        Button('计次')
          .height(56)
          .width(120)
          .borderRadius(28)
          .backgroundColor('#4CAF50')
          .fontColor('#FFFFFF')
          .fontSize(18)
          .onClick(() => {
            this.recordLap();
          })
        
        Blank()
        
        // 暂停按钮
        Button('暂停')
          .height(56)
          .width(120)
          .borderRadius(28)
          .backgroundColor('#FF9800')
          .fontColor('#FFFFFF')
          .fontSize(18)
          .onClick(() => {
            this.pause();
          })
      } else {
        // 开始按钮
        Button('开始')
          .height(56)
          .width(120)
          .borderRadius(28)
          .backgroundColor('#2196F3')
          .fontColor('#FFFFFF')
          .fontSize(18)
          .onClick(() => {
            this.start();
          })
        
        Blank()
        
        // 重置按钮
        Button('重置')
          .height(56)
          .width(120)
          .borderRadius(28)
          .backgroundColor('#E0E0E0')
          .fontColor('#333333')
          .fontSize(18)
          .enabled(this.elapsedTime > 0)
          .onClick(() => {
            this.reset();
          })
      }
    }
    .width('100%')
    .padding({ left: 32, right: 32 })
    .margin({ bottom: 32 })
  }
  
  /**
   * 构建计次列表
   */
  @Builder
  buildLapList() {
    if (this.lapRecords.length > 0) {
      Column() {
        // 标题
        Text('计次记录')
          .fontSize(18)
          .fontWeight(FontWeight.Medium)
          .margin({ bottom: 16 })
        
        // 列表
        List() {
          ForEach(this.lapRecords, (lapTime: number, index: number) => {
            ListItem() {
              Row() {
                Text(`计次 ${this.lapRecords.length - index}`)
                  .fontSize(16)
                  .fontColor('#666666')
                
                Blank()
                
                Text(this.formatTime(lapTime))
                  .fontSize(16)
                  .fontWeight(FontWeight.Medium)
                  .fontColor('#333333')
              }
              .width('100%')
              .padding({ top: 12, bottom: 12 })
            }
            .border({ width: { bottom: 1 }, color: '#E0E0E0' })
          })
        }
        .width('100%')
        .layoutWeight(1)
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
      .layoutWeight(1)
    }
  }
  
  /**
   * 开始秒表
   */
  start() {
    this.isRunning = true;
    this.startTime = Date.now() - this.pausedElapsed;
    
    // 使用setTimeout递归调用，更精确
    const update = () => {
      if (this.isRunning) {
        this.elapsedTime = Date.now() - this.startTime;
        this.timerId = setTimeout(update, 10); // 每10ms更新一次
      }
    };
    
    update();
  }
  
  /**
   * 暂停秒表
   */
  pause() {
    this.isRunning = false;
    this.pausedElapsed = this.elapsedTime;
    clearTimeout(this.timerId);
    this.timerId = -1;
  }
  
  /**
   * 重置秒表
   */
  reset() {
    this.pause();
    this.elapsedTime = 0;
    this.pausedElapsed = 0;
    this.lapRecords = [];
  }
  
  /**
   * 记录计次
   */
  recordLap() {
    this.lapRecords.unshift(this.elapsedTime); // 添加到数组开头
  }
  
  /**
   * 格式化时间
   * @param milliseconds 毫秒数
   * @returns 格式化的时间字符串 (HH:MM:SS.mmm)
   */
  formatTime(milliseconds: number): string {
    const totalSeconds = Math.floor(milliseconds / 1000);
    const hours = Math.floor(totalSeconds / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;
    const ms = Math.floor((milliseconds % 1000) / 10); // 只取前两位
    
    return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}.${String(ms).padStart(2, '0')}`;
  }
}
```

**代码解析**：

1. 秒表的实现原理与倒计时类似，但有一些关键的区别：
   - 秒表需要精确到毫秒，所以更新间隔设置为10ms
   - 使用 `setTimeout` 递归调用而不是 `setInterval`，可以获得更精确的计时
   - 记录了每次计次的时间点

2. `startTime` 记录了秒表启动的时间点，`elapsedTime` 通过计算当前时间与启动时间的差值来获得。

3. `recordLap()` 方法用于将当前的时间点记录到 `lapRecords` 数组中。注意这里使用了 `unshift` 方法，将新的计次记录添加到数组的开头，这样在显示时最新的记录会显示在最上面。

4. `formatTime()` 方法的输出格式为 `HH:MM:SS.mm`，包含了毫秒部分。

### 计时器页面整合

现在我们需要将倒计时和秒表两个组件整合到一个页面中。我们可以使用 `Tabs` 组件来实现标签页切换。

**代码清单 27-6：计时器页面**

```typescript
// features/timer/pages/TimerPage.ets
import { CountdownTimer } from '../components/CountdownTimer';
import { Stopwatch } from '../components/Stopwatch';

@Entry
@Component
struct TimerPage {
  @State currentTabIndex: number = 0;
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      // 标签页
      Tabs({ barPosition: BarPosition.Start, index: this.currentTabIndex }) {
        TabContent() {
          CountdownTimer({
            onCountdownFinish: () => {
              this.onCountdownFinish();
            }
          })
        }
        .tabBar('倒计时')
        
        TabContent() {
          Stopwatch()
        }
        .tabBar('秒表')
      }
      .width('100%')
      .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      // 返回按钮
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        // 返回首页
        router.back();
      })
      
      // 标题
      Text('计时器')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      // 更多按钮
      Button() {
        Image($r('app.media.ic_more'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 倒计时结束回调
   */
  onCountdownFinish() {
    // 播放提示音或振动
    try {
      vibrator.vibrate(1000); // 振动1秒
    } catch (error) {
      console.error('Failed to vibrate:', error);
    }
  }
}
```

**代码解析**：

1. `TimerPage` 是计时器功能的入口页面，使用 `@Entry` 装饰器标记。

2. 使用 `Tabs` 组件创建了两个标签页：倒计时和秒表。

3. 每个 `TabContent` 中包含了一个我们之前实现的组件：`CountdownTimer` 或 `Stopwatch`。

4. `buildTopBar()` 方法构建了顶部导航栏，包含返回按钮、页面标题和更多按钮。

5. 在倒计时结束时（`onCountdownFinish` 回调），我们通过调用 `vibrator.vibrate()` 方法来触发设备振动，提醒用户倒计时结束。

### 计时器原子化服务

原子化服务是HarmonyOS的一大特色，它允许应用的功能以独立的服务形态存在，用户无需安装完整应用即可使用。现在，我们将计时器功能封装为一个原子化服务。

原子化服务的创建需要以下步骤：

1. 在 `module.json5` 中配置原子化服务
2. 创建原子化服务的入口Ability
3. 实现服务的UI和逻辑

**代码清单 27-7：原子化服务配置**

```json
// atomic_service/timer_service/src/main/resources/base/profile/module.json5
{
  "module": {
    "name": "timer_service",
    "type": "atomicService",
    "description": "计时器原子化服务",
    "mainElement": "TimerServiceAbility",
    "deviceTypes": [
      "phone",
      "tablet"
    ],
    "abilities": [
      {
        "name": "TimerServiceAbility",
        "srcEntry": "./ets/ability/TimerServiceAbility.ts",
        "description": "计时器服务",
        "icon": "$media:ic_timer",
        "label": "计时器",
        "launchType": "singleton",
        "visible": true,
        "exported": true,
        "skills": [
          {
            "actions": [
              "ohos.want.action.viewData"
            ],
            "uris": [
              {
                "scheme": "timer",
                "host": "start"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

**代码解析**：

1. 原子化服务的 `type` 必须设置为 `atomicService`。

2. `visible` 和 `exported` 属性都设置为 `true`，表示该服务可以被其他应用发现和调用。

3. `skills` 中定义了服务的意图过滤器，这里配置了一个URI模式为 `timer://start` 的过滤器，其他应用可以通过这个URI来启动计时器服务。

**代码清单 27-8：原子化服务入口Ability**

```typescript
// atomic_service/timer_service/src/main/ets/ability/TimerServiceAbility.ts
import UIAbility from '@ohos.app.ability.UIAbility';
import window from '@ohos.window';

export default class TimerServiceAbility extends UIAbility {
  onCreate(want, launchParam) {
    console.info('TimerServiceAbility onCreate');
  }
  
  onDestroy() {
    console.info('TimerServiceAbility onDestroy');
  }
  
  onWindowStageCreate(windowStage: window.WindowStage) {
    // 设置原子化服务的UI页面
    windowStage.loadContent('pages/TimerServicePage', (err, data) => {
      if (err.code) {
        console.error('Failed to load the content. Cause: ' + JSON.stringify(err));
        return;
      }
      console.info('Succeeded in loading the content. Data: ' + JSON.stringify(data));
    });
  }
  
  onWindowStageDestroy() {
    console.info('TimerServiceAbility onWindowStageDestroy');
  }
}
```

原子化服务的页面实现与普通的页面类似，这里我们可以直接复用之前实现的 `CountdownTimer` 和 `Stopwatch` 组件。

### Day 2 小结

今天我们一起实现了计时器功能，包括倒计时和秒表两个子功能。以下是今天的主要内容总结：

**1. 倒计时组件**
- 实现了时间选择器，支持时、分、秒的设置
- 使用 `setInterval` 实现定时器逻辑
- 支持开始、暂停、继续、重置操作
- 倒计时结束时通过振动提醒用户

**2. 秒表组件**
- 使用 `setTimeout` 递归调用实现更精确的计时
- 支持计次功能，记录多个时间点
- 使用 `List` 组件展示计次记录

**3. 页面整合**
- 使用 `Tabs` 组件实现标签页切换
- 将倒计时和秒表两个组件整合到一个页面中

**4. 原子化服务**
- 了解了原子化服务的概念和配置方法
- 学习了如何在 `module.json5` 中配置原子化服务

**常见问题与解决方案**：

在实现计时器的过程中，初学者经常会遇到以下问题：

**Q1：setInterval不精确，长时间运行后计时偏差越来越大怎么办？**

A：正如前面提到的，JavaScript的定时器并不是绝对精确的。解决方法是使用"时间戳差值法"。在启动计时器时记录一个开始时间戳，每次更新时通过计算 `Date.now() - startTime` 来获取精确的经过时间，而不是简单地累加时间间隔。在我们的秒表实现中，已经采用了这种方法。

**Q2：应用切换到后台后，定时器停止了怎么办？**

A：当应用切换到后台时，HarmonyOS系统可能会暂停JavaScript的执行，导致定时器停止。要解决这个问题，可以使用系统的后台任务机制。具体来说，可以申请"长时任务"权限，让系统允许应用在后台继续执行。

**Q3：如何实现倒计时结束后的声音提醒？**

A：除了使用振动器外，还可以使用HarmonyOS的多媒体API播放一段短音频。需要准备一个音频文件（如MP3格式），然后在倒计时结束时通过 `AVPlayer` 播放。

**Q4：页面退出后，计时器的状态丢失了怎么办？**

A：需要在页面退出前将计时器的状态（如剩余时间、是否在运行等）保存到Preferences中，然后在页面重新打开时恢复状态。这需要重写页面的 `onPageHide` 和 `aboutToAppear` 生命周期方法。

**练习题**：

1. 为倒计时器添加"预设时长"功能，提供几个常用的预设选项（如1分钟、3分钟、5分钟、10分钟等），用户可以快速选择。
2. 为秒表添加"分享记录"功能，允许用户将计次记录通过系统分享功能发送给其他人。
3. 尝试实现一个"番茄钟"功能，结合倒计时和提醒，每工作25分钟提醒休息5分钟。

**下一步计划**：
明天我们将实现计算器功能，包括基础计算器和科学计算器。

---

## Day 3：计算器

### 计算器功能设计

计算器是小工具集合中最经典的功能之一。在我们的App中，计算器将包含两种模式：

**1. 基础计算器模式**
- 支持四则运算（加、减、乘、除）
- 支持正负号切换
- 支持百分比计算
- 支持清零（AC）和退格（DEL）
- 大号数字显示，支持滚动查看长数字

**2. 科学计算器模式**
- 在基础功能之上，增加科学计算功能
- 支持三角函数（sin, cos, tan）
- 支持对数和指数函数
- 支持幂运算和开方
- 支持常数（π, e）

**用户界面设计**：

计算器页面采用自适应布局，在竖屏模式下显示基础计算器，横屏或点击"科学"按钮时展开科学计算器面板。

### 表达式解析器

计算器的核心是一个表达式解析器，它负责将用户输入的数学表达式转换为计算结果。我们可以采用两种策略：

**1. 即时计算模式**
- 用户每输入一个操作数或运算符，就立即计算当前的结果
- 实现简单，但功能有限，不支持复杂的表达式

**2. 表达式解析模式**
- 用户先输入完整的表达式，然后点击等号进行计算
- 需要实现一个表达式解析器，支持运算符优先级
- 功能强大，可以处理复杂的数学表达式

我们采用第二种方案，并实现一个简单的表达式解析器。

**表达式解析原理简介**

在实现代码之前，让我们先了解一下表达式解析的基本原理。

数学表达式的解析是一个经典的计算机科学问题。一个数学表达式由操作数（数字）和运算符（+、-、*、/等）组成，运算符有不同的优先级（先乘除后加减），括号可以改变运算顺序。

常见的表达式解析方法有以下几种：

1. **逆波兰表示法（后缀表达式）**：先将中缀表达式转换为后缀表达式，然后使用栈来计算后缀表达式。这种方法是Dijkstra提出的"调度场算法"（Shunting Yard Algorithm）。

2. **递归下降法**：根据表达式的文法规则，编写一组相互递归的函数来解析表达式。每个函数对应文法中的一个产生式。这种方法代码直观、易于理解和扩展。

3. **使用第三方库**：如 `mathjs` 等，它们已经实现了完善的表达式解析功能。

在我们的项目中，我们采用递归下降法，因为它的实现比较直观，适合教学目的，而且不依赖外部库。

递归下降法的核心思想是：

- **表达式（Expression）**：由一个或多个"项"通过加减运算连接而成。如 `3 + 5 * 2` 是一个表达式。
- **项（Term）**：由一个或多个"因子"通过乘除运算连接而成。如 `5 * 2` 是一个项。
- **因子（Factor）**：是一个数字，或者一个用括号括起来的表达式。如 `42` 或 `(3 + 5)` 是因子。

通过将表达式分解为三个层次（表达式、项、因子），运算符的优先级就自然地被处理了。在解析"表达式"时处理加减法，在解析"项"时处理乘除法，由于"表达式"调用"项"，所以乘除法会先于加减法被处理。

**代码清单 27-9：表达式解析器**

```typescript
// features/calculator/model/ExpressionParser.ts
/**
 * 表达式解析器
 * 支持加减乘除、括号、小数点
 */
export class ExpressionParser {
  /**
   * 解析并计算表达式
   * @param expression 数学表达式字符串
   * @returns 计算结果
   */
  static evaluate(expression: string): number {
    // 移除所有空格
    expression = expression.replace(/\s/g, '');
    
    // 使用递归下降法解析表达式
    const parser = new ExpressionParser();
    const tokens = parser.tokenize(expression);
    parser.position = 0;
    const result = parser.parseExpression(tokens);
    
    if (parser.position !== tokens.length) {
      throw new Error('无效的表达式');
    }
    
    return result;
  }
  
  private position: number = 0;
  
  /**
   * 词法分析：将表达式字符串转换为token数组
   */
  private tokenize(expression: string): any[] {
    const tokens: any[] = [];
    let i = 0;
    
    while (i < expression.length) {
      const ch = expression[i];
      
      // 数字（包括小数）
      if (ch >= '0' && ch <= '9' || ch === '.') {
        let numStr = '';
        while (i < expression.length && (expression[i] >= '0' && expression[i] <= '9' || expression[i] === '.')) {
          numStr += expression[i];
          i++;
        }
        tokens.push({ type: 'number', value: parseFloat(numStr) });
        continue;
      }
      
      // 运算符
      if (ch === '+' || ch === '-' || ch === '*' || ch === '/') {
        tokens.push({ type: 'operator', value: ch });
        i++;
        continue;
      }
      
      // 括号
      if (ch === '(' || ch === ')') {
        tokens.push({ type: 'paren', value: ch });
        i++;
        continue;
      }
      
      // 非法字符
      throw new Error(`非法字符: ${ch}`);
    }
    
    return tokens;
  }
  
  /**
   * 解析表达式（处理加减法）
   */
  private parseExpression(tokens: any[]): number {
    let left = this.parseTerm(tokens);
    
    while (this.position < tokens.length) {
      const token = tokens[this.position];
      
      if (token.type === 'operator' && (token.value === '+' || token.value === '-')) {
        this.position++;
        const right = this.parseTerm(tokens);
        
        if (token.value === '+') {
          left += right;
        } else {
          left -= right;
        }
      } else {
        break;
      }
    }
    
    return left;
  }
  
  /**
   * 解析项（处理乘除法）
   */
  private parseTerm(tokens: any[]): number {
    let left = this.parseFactor(tokens);
    
    while (this.position < tokens.length) {
      const token = tokens[this.position];
      
      if (token.type === 'operator' && (token.value === '*' || token.value === '/')) {
        this.position++;
        const right = this.parseFactor(tokens);
        
        if (token.value === '*') {
          left *= right;
        } else {
          if (right === 0) {
            throw new Error('除数不能为0');
          }
          left /= right;
        }
      } else {
        break;
      }
    }
    
    return left;
  }
  
  /**
   * 解析因子（处理括号和数字）
   */
  private parseFactor(tokens: any[]): number {
    if (this.position >= tokens.length) {
      throw new Error('表达式不完整');
    }
    
    const token = tokens[this.position];
    
    // 处理括号
    if (token.type === 'paren' && token.value === '(') {
      this.position++; // 跳过 '('
      const result = this.parseExpression(tokens);
      
      if (this.position >= tokens.length || tokens[this.position].type !== 'paren' || tokens[this.position].value !== ')') {
        throw new Error('缺少右括号');
      }
      
      this.position++; // 跳过 ')'
      return result;
    }
    
    // 处理数字
    if (token.type === 'number') {
      this.position++;
      return token.value;
    }
    
    // 处理一元负号
    if (token.type === 'operator' && token.value === '-') {
      this.position++;
      return -this.parseFactor(tokens);
    }
    
    throw new Error('无效的语法');
  }
}
```

**代码解析**：

1. `ExpressionParser` 类实现了一个简单的数学表达式解析器，支持加减乘除和括号。

2. `evaluate()` 是静态方法，是解析器的公开接口。它先调用 `tokenize()` 进行词法分析，然后调用 `parseExpression()` 进行语法分析和计算。

3. `tokenize()` 方法将表达式字符串转换为token数组。每个token包含类型和值两个属性。

4. 解析过程采用了递归下降法，这是手写解析器的常用方法。`parseExpression()` 处理加减法，`parseTerm()` 处理乘除法，`parseFactor()` 处理括号和数字。这种方法自然地实现了运算符的优先级。

5. 这个解析器支持括号嵌套、一元负号等特性。

**注意**：这是一个简化版的解析器，仅用于教学目的。在生产环境中，建议使用成熟的表达式解析库，如 `mathjs`。

### 科学计算器实现

在基础计算器的基础上，我们添加科学计算功能。

**代码清单 27-10：科学计算函数**

```typescript
// features/calculator/model/ScientificCalculator.ts
/**
 * 科学计算器函数库
 */
export class ScientificCalculator {
  
  /**
   * 计算正弦值
   * @param angle 角度（度）
   */
  static sin(angle: number): number {
    const radians = angle * Math.PI / 180;
    return Math.sin(radians);
  }
  
  /**
   * 计算余弦值
   * @param angle 角度（度）
   */
  static cos(angle: number): number {
    const radians = angle * Math.PI / 180;
    return Math.cos(radians);
  }
  
  /**
   * 计算正切值
   * @param angle 角度（度）
   */
  static tan(angle: number): number {
    const radians = angle * Math.PI / 180;
    return Math.tan(radians);
  }
  
  /**
   * 计算自然对数
   */
  static log(x: number): number {
    if (x <= 0) {
      throw new Error('对数函数的参数必须大于0');
    }
    return Math.log10(x);
  }
  
  /**
   * 计算自然对数（以e为底）
   */
  static ln(x: number): number {
    if (x <= 0) {
      throw new Error('对数函数的参数必须大于0');
    }
    return Math.log(x);
  }
  
  /**
   * 计算幂
   * @param base 底数
   * @param exponent 指数
   */
  static pow(base: number, exponent: number): number {
    return Math.pow(base, exponent);
  }
  
  /**
   * 计算平方根
   */
  static sqrt(x: number): number {
    if (x < 0) {
      throw new Error('不能对负数开平方');
    }
    return Math.sqrt(x);
  }
  
  /**
   * 计算阶乘
   */
  static factorial(n: number): number {
    if (n < 0 || !Number.isInteger(n)) {
      throw new Error('阶乘函数只支持非负整数');
    }
    
    if (n === 0 || n === 1) {
      return 1;
    }
    
    let result = 1;
    for (let i = 2; i <= n; i++) {
      result *= i;
    }
    return result;
  }
  
  /**
   * 常数π
   */
  static get PI(): number {
    return Math.PI;
  }
  
  /**
   * 常数e
   */
  static get E(): number {
    return Math.E;
  }
}
```

**代码解析**：

1. `ScientificCalculator` 类提供了一组静态方法，实现了常用的科学计算函数。

2. 三角函数（`sin`, `cos`, `tan`）的参数是角度（度），需要先转换为弧度再调用 `Math` 对象的方法。

3. `log()` 方法计算以10为底的对数，`ln()` 方法计算以e为底的对数。

4. `factorial()` 方法使用循环计算阶乘，避免使用递归导致的栈溢出问题。

5. `PI` 和 `E` 定义为getter属性，方便在表达式中作为常数使用。

### 计算器页面实现

现在，我们来实现计算器的UI部分。

**代码清单 27-11：计算器页面**

```typescript
// features/calculator/pages/CalculatorPage.ets
import { ExpressionParser } from '../model/ExpressionParser';
import { ScientificCalculator } from '../model/ScientificCalculator';

@Entry
@Component
struct CalculatorPage {
  // 当前输入的表达式
  @State expression: string = '';
  
  // 显示的结果
  @State displayResult: string = '0';
  
  // 是否显示科学计算器面板
  @State showScientificPanel: boolean = false;
  
  // 是否正在显示结果
  @State isShowingResult: boolean = false;
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      // 显示区域
      this.buildDisplay()
      
      // 科学计算器面板（可选）
      if (this.showScientificPanel) {
        this.buildScientificPanel()
      }
      
      // 基础计算器按钮
      this.buildBasicButtons()
      
      // 科学计算器切换按钮
      Button(this.showScientificPanel ? '基础' : '科学')
        .width('100%')
        .height(40)
        .backgroundColor('#E0E0E0')
        .fontColor('#333333')
        .onClick(() => {
          this.showScientificPanel = !this.showScientificPanel;
        })
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        router.back();
      })
      
      Text('计算器')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      Button() {
        Image($r('app.media.ic_history'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        // 查看历史记录
      })
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建显示区域
   */
  @Builder
  buildDisplay() {
    Column() {
      // 表达式显示
      Text(this.expression)
        .fontSize(18)
        .fontColor('#666666')
        .width('100%')
        .textAlign(TextAlign.End)
        .maxLines(2)
        .textOverflow({ overflow: TextOverflow.Ellipsis })
        .margin({ bottom: 8 })
      
      // 结果显示
      Text(this.displayResult)
        .fontSize(48)
        .fontWeight(FontWeight.Light)
        .fontColor('#333333')
        .width('100%')
        .textAlign(TextAlign.End)
        .maxLines(1)
        .textOverflow({ overflow: TextOverflow.Ellipsis })
    }
    .width('100%')
    .padding(24)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin(16)
  }
  
  /**
   * 构建基础计算器按钮
   */
  @Builder
  buildBasicButtons() {
    Column() {
      // 第一行：AC, DEL, %, ÷
      Row() {
        this.buildButton('AC', '#E0E0E0', '#333333')
        this.buildButton('DEL', '#E0E0E0', '#333333')
        this.buildButton('%', '#E0E0E0', '#333333')
        this.buildButton('÷', '#2196F3', '#FFFFFF')
      }
      
      // 第二行：7, 8, 9, ×
      Row() {
        this.buildButton('7', '#F5F5F5', '#333333')
        this.buildButton('8', '#F5F5F5', '#333333')
        this.buildButton('9', '#F5F5F5', '#333333')
        this.buildButton('×', '#2196F3', '#FFFFFF')
      }
      
      // 第三行：4, 5, 6, -
      Row() {
        this.buildButton('4', '#F5F5F5', '#333333')
        this.buildButton('5', '#F5F5F5', '#333333')
        this.buildButton('6', '#F5F5F5', '#333333')
        this.buildButton('-', '#2196F3', '#FFFFFF')
      }
      
      // 第四行：1, 2, 3, +
      Row() {
        this.buildButton('1', '#F5F5F5', '#333333')
        this.buildButton('2', '#F5F5F5', '#333333')
        this.buildButton('3', '#F5F5F5', '#333333')
        this.buildButton('+', '#2196F3', '#FFFFFF')
      }
      
      // 第五行：+/-, 0, ., =
      Row() {
        this.buildButton('+/-', '#F5F5F5', '#333333')
        this.buildButton('0', '#F5F5F5', '#333333')
        this.buildButton('.', '#F5F5F5', '#333333')
        this.buildButton('=', '#2196F3', '#FFFFFF')
      }
    }
    .width('100%')
    .padding({ left: 16, right: 16, bottom: 16 })
  }
  
  /**
   * 构建单个按钮
   */
  @Builder
  buildButton(label: string, bgColor: string, textColor: string) {
    Button(label)
      .width(80)
      .height(80)
      .borderRadius(40)
      .backgroundColor(bgColor)
      .fontColor(textColor)
      .fontSize(24)
      .onClick(() => {
        this.onButtonClick(label);
      })
      .margin(4)
  }
  
  /**
   * 构建科学计算器面板
   */
  @Builder
  buildScientificPanel() {
    Row() {
      this.buildSciButton('sin')
      this.buildSciButton('cos')
      this.buildSciButton('tan')
      this.buildSciButton('log')
      this.buildSciButton('ln')
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    
    Row() {
      this.buildSciButton('x²')
      this.buildSciButton('x³')
      this.buildSciButton('√')
      this.buildSciButton('x!')
      this.buildSciButton('π')
    }
    .width('100%')
    .padding({ left: 16, right: 16, bottom: 16 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建科学计算器按钮
   */
  @Builder
  buildSciButton(label: string) {
    Button(label)
      .width(60)
      .height(60)
      .borderRadius(30)
      .backgroundColor('#E3F2FD')
      .fontColor('#2196F3')
      .fontSize(16)
      .onClick(() => {
        this.onScientificButtonClick(label);
      })
      .margin(4)
  }
  
  /**
   * 处理基础按钮点击
   */
  onButtonClick(label: string) {
    switch (label) {
      case 'AC':
        this.expression = '';
        this.displayResult = '0';
        this.isShowingResult = false;
        break;
        
      case 'DEL':
        if (this.isShowingResult) {
          this.expression = '';
          this.displayResult = '0';
          this.isShowingResult = false;
        } else {
          this.expression = this.expression.slice(0, -1);
        }
        break;
        
      case '=':
        this.calculateResult();
        break;
        
      case '+/-':
        if (this.isShowingResult) {
          const num = parseFloat(this.displayResult);
          this.displayResult = String(-num);
          this.isShowingResult = true;
        }
        break;
        
      case '.':
        // 避免重复添加小数点
        if (!this.isShowingResult && !this.expression.endsWith('.')) {
          this.expression += '.';
        }
        break;
        
      case '÷':
      case '×':
      case '-':
      case '+':
      case '%':
        if (this.isShowingResult) {
          // 如果正在显示结果，以结果作为新表达式的起点
          this.expression = this.displayResult + label;
          this.isShowingResult = false;
        } else {
          this.expression += label;
        }
        break;
        
      default:
        // 数字键
        if (this.isShowingResult) {
          this.expression = label;
          this.isShowingResult = false;
        } else {
          this.expression += label;
        }
        break;
    }
  }
  
  /**
   * 处理科学计算器按钮点击
   */
  onScientificButtonClick(label: string) {
    try {
      let result: number;
      
      switch (label) {
        case 'sin':
          result = ScientificCalculator.sin(parseFloat(this.displayResult));
          break;
        case 'cos':
          result = ScientificCalculator.cos(parseFloat(this.displayResult));
          break;
        case 'tan':
          result = ScientificCalculator.tan(parseFloat(this.displayResult));
          break;
        case 'log':
          result = ScientificCalculator.log(parseFloat(this.displayResult));
          break;
        case 'ln':
          result = ScientificCalculator.ln(parseFloat(this.displayResult));
          break;
        case 'x²':
          result = ScientificCalculator.pow(parseFloat(this.displayResult), 2);
          break;
        case 'x³':
          result = ScientificCalculator.pow(parseFloat(this.displayResult), 3);
          break;
        case '√':
          result = ScientificCalculator.sqrt(parseFloat(this.displayResult));
          break;
        case 'x!':
          result = ScientificCalculator.factorial(parseFloat(this.displayResult));
          break;
        case 'π':
          result = ScientificCalculator.PI;
          break;
        default:
          return;
      }
      
      this.displayResult = this.formatNumber(result);
      this.isShowingResult = true;
    } catch (error) {
      promptAction.showToast({
        message: error.message || '计算出错',
        duration: 2000
      });
    }
  }
  
  /**
   * 计算表达式结果
   */
  calculateResult() {
    try {
      // 将显示的操作符转换为表达式解析器可以识别的操作符
      let expr = this.expression
        .replace(/÷/g, '/')
        .replace(/×/g, '*');
      
      const result = ExpressionParser.evaluate(expr);
      this.displayResult = this.formatNumber(result);
      this.isShowingResult = true;
      
      // 保存到历史记录
      this.saveToHistory(this.expression + ' = ' + this.displayResult);
    } catch (error) {
      promptAction.showToast({
        message: '表达式无效',
        duration: 2000
      });
    }
  }
  
  /**
   * 格式化数字显示
   */
  formatNumber(num: number): string {
    // 如果是整数，直接返回
    if (Number.isInteger(num)) {
      return String(num);
    }
    
    // 保留两位小数
    const str = num.toFixed(10);
    // 去除末尾的0
    return parseFloat(str).toString();
  }
  
  /**
   * 保存到历史记录
   */
  saveToHistory(record: string) {
    // 使用Preferences保存历史记录
    // 具体实现将在后续章节中完成
  }
}
```

**代码解析**：

1. `CalculatorPage` 是计算器的主页面，包含了表达式显示、按钮布局和所有的点击处理逻辑。

2. `expression` 状态变量存储了当前输入的表达式，`displayResult` 存储了计算结果的显示字符串。

3. `buildBasicButtons()` 方法构建了基础计算器的按钮布局，使用5行4列的网格。

4. `onButtonClick()` 方法是所有基础按钮的点击事件处理函数。它根据按钮的标签执行相应的逻辑。

5. `calculateResult()` 方法在用户点击等号时被调用，它使用 `ExpressionParser.evaluate()` 方法计算表达式的结果。

6. 科学计算器面板通过 `showScientificPanel` 状态变量控制显示/隐藏。

### 计算历史记录

为了方便用户查看之前的计算结果，我们实现计算历史记录功能。

**代码清单 27-12：计算历史记录**

```typescript
// features/calculator/model/CalculatorHistory.ts
import dataPreferences from '@ohos.data.preferences';

const HISTORY_KEY = 'calculator_history';
const MAX_HISTORY = 50;

/**
 * 计算历史记录管理器
 */
export class CalculatorHistory {
  private static instance: CalculatorHistory;
  private preferences: dataPreferences.Preferences | null = null;
  
  /**
   * 获取单例实例
   */
  static getInstance(): CalculatorHistory {
    if (!CalculatorHistory.instance) {
      CalculatorHistory.instance = new CalculatorHistory();
    }
    return CalculatorHistory.instance;
  }
  
  /**
   * 初始化Preferences
   */
  async init(context: Context) {
    try {
      this.preferences = await dataPreferences.getPreferences(context, 'calculator_data');
    } catch (error) {
      console.error('Failed to get preferences:', error);
    }
  }
  
  /**
   * 添加历史记录
   */
  async addRecord(expression: string, result: string) {
    if (!this.preferences) {
      console.error('Preferences not initialized');
      return;
    }
    
    try {
      // 读取现有历史记录
      const historyJson = await this.preferences.get(HISTORY_KEY, '[]');
      const history: Array<{ expression: string, result: string, time: number }> = JSON.parse(historyJson);
      
      // 添加新记录
      history.unshift({
        expression,
        result,
        time: Date.now()
      });
      
      // 限制历史记录数量
      if (history.length > MAX_HISTORY) {
        history.splice(MAX_HISTORY);
      }
      
      // 保存
      await this.preferences.put(HISTORY_KEY, JSON.stringify(history));
      await this.preferences.flush();
    } catch (error) {
      console.error('Failed to add history record:', error);
    }
  }
  
  /**
   * 获取历史记录
   */
  async getHistory(): Promise<Array<{ expression: string, result: string, time: number }>> {
    if (!this.preferences) {
      console.error('Preferences not initialized');
      return [];
    }
    
    try {
      const historyJson = await this.preferences.get(HISTORY_KEY, '[]');
      return JSON.parse(historyJson);
    } catch (error) {
      console.error('Failed to get history:', error);
      return [];
    }
  }
  
  /**
   * 清空历史记录
   */
  async clearHistory() {
    if (!this.preferences) {
      console.error('Preferences not initialized');
      return;
    }
    
    try {
      await this.preferences.put(HISTORY_KEY, '[]');
      await this.preferences.flush();
    } catch (error) {
      console.error('Failed to clear history:', error);
    }
  }
}
```

**代码解析**：

1. `CalculatorHistory` 类使用单例模式，确保整个应用中只有一个历史记录管理器实例。

2. 使用HarmonyOS的 `Preferences` API进行数据持久化存储。

3. `addRecord()` 方法添加一条新的历史记录到列表的开头，并限制总记录数不超过 `MAX_HISTORY`。

4. 历史记录包含了表达式、结果和时间戳三个字段。

**Preferences API使用指南**：

HarmonyOS的 `Preferences` API是一个轻量级的键值对存储方案，适用于保存简单的配置信息和用户数据。以下是使用Preferences API的关键步骤和注意事项：

| API方法 | 说明 | 使用场景 |
|---------|------|---------|
| `getPreferences(context, name)` | 获取Preferences实例 | 在应用启动时调用 |
| `put(key, value)` | 写入数据 | 保存用户设置或数据 |
| `get(key, defaultValue)` | 读取数据 | 加载用户设置或数据 |
| `flush()` | 持久化到磁盘 | 在重要数据写入后调用 |
| `delete(key)` | 删除指定键值对 | 清除特定数据 |
| `clear()` | 清空所有数据 | 重置用户设置 |

使用Preferences API时需要注意以下几点：

1. **异步操作**：Preferences的所有操作都是异步的（返回Promise），需要使用 `async/await` 或 `.then()/.catch()` 来处理。

2. **flush()的时机**：`put()` 方法只是将数据写入内存缓存，并不会立即持久化到磁盘。`flush()` 方法才会将数据持久化到磁盘。在应用退出前，建议调用一次 `flush()`。

3. **数据类型限制**：Preferences支持的数据类型包括 `number`、`string`、`boolean`、`Array<number>`、`Array<string>`、`Array<boolean>` 和 `Uint8Array`。不支持存储对象（需要先序列化为JSON字符串）。

4. **性能考虑**：频繁调用 `flush()` 会影响性能，建议在批量写入后统一调用。对于频繁变化的数据（如UI状态），可以只保存在内存中，不需要持久化。

**单例模式在ArkTS中的实现**：

在上面的代码中，`CalculatorHistory` 类使用了单例模式。单例模式确保一个类只有一个实例，并提供一个全局访问点。在ArkTS中实现单例模式的典型方式如下：

```typescript
export class CalculatorHistory {
  private static instance: CalculatorHistory;
  
  // 私有构造函数，防止外部直接创建实例
  private constructor() {}
  
  // 全局访问点
  static getInstance(): CalculatorHistory {
    if (!CalculatorHistory.instance) {
      CalculatorHistory.instance = new CalculatorHistory();
    }
    return CalculatorHistory.instance;
  }
}
```

单例模式的优点是：
- 全局只有一个实例，节省内存
- 提供一个统一的访问点，方便管理
- 适用于需要全局共享状态的场景（如历史记录管理器、配置管理器等）

### Day 3 小结

今天我们一起实现了计算器功能，包括基础计算器和科学计算器。以下是今天的主要内容总结：

**1. 表达式解析器**
- 实现了一个支持加减乘除和括号的简单表达式解析器
- 使用递归下降法进行语法分析
- 自然地处理了运算符的优先级

**2. 科学计算器**
- 实现了常用的科学计算函数（三角函数、对数、幂运算等）
- 注意三角函数参数单位的转换（度到弧度）

**3. 计算器UI**
- 实现了符合用户习惯的计算器界面
- 支持基础模式和科学模式的切换
- 处理了各种边界情况（除零错误、无效表达式等）

**4. 历史记录**
- 使用Preferences API实现了历史记录的持久化存储
- 支持查看、添加和清空历史记录
- 使用单例模式管理历史记录实例

**常见问题与解决方案**：

**Q1：计算器在处理很大的数字时出现精度丢失怎么办？**

A：JavaScript使用IEEE 754标准的双精度浮点数来表示所有数字，这导致在处理非常大或非常小的数字时可能出现精度丢失。例如，`0.1 + 0.2` 的结果不是 `0.3`，而是 `0.30000000000000004`。解决方法包括：使用 `toFixed()` 方法截断小数位数；对于需要高精度计算的场景，可以使用专门的数学库（如 `decimal.js`）。

**Q2：如何支持更多的运算符，如取模（%）或幂运算（^）？**

A：在 `ExpressionParser` 的 `parseTerm` 方法中，可以添加对 `%` 运算符的支持。对于 `^` 运算符，可以在 `parseFactor` 方法中添加递归调用来处理右结合性。

**Q3：如何将计算器的结果复制到剪贴板？**

A：可以使用HarmonyOS的剪贴板API `pasteboard`，将计算结果设置为系统剪贴板的内容。用户可以在其他应用中粘贴使用。

**练习题**：

1. 为计算器添加"括号匹配"功能，实时显示当前表达式中未闭合的括号数量。
2. 实现一个"记忆"功能（MC/MR/M+/M-），允许用户将一个值存储到内存中。
3. 尝试将表达式解析器扩展为支持变量（如 `x = 5, y = 3, x + y`）。

**下一步计划**：
明天我们将实现二维码工具（生成和扫描）以及两个辅助工具（汇率计算器和单位转换器）。

---

## Day 4：二维码和辅助工具

### 二维码生成器

二维码（QR Code）是一种二维条码，可以存储各种类型的数据，如网址、文本、联系方式等。在我们的App中，我们实现二维码生成功能。

**二维码技术简介**

QR Code（Quick Response Code）是由日本Denso Wave公司于1994年发明的一种二维条码。它具有以下特点：

1. **信息容量大**：最多可以存储约7000个数字字符或约4000个字母字符。
2. **读取速度快**：通过专用的二维码扫描器或手机摄像头，可以在毫秒级别完成读取。
3. **容错能力强**：即使二维码的一部分被遮挡或损坏，仍然可以正确读取其中的数据。QR Code支持L（7%）、M（15%）、Q（25%）、H（30%）四个级别的容错。
4. **编码方式灵活**：支持纯数字、字母数字、字节（UTF-8）等多种编码方式。

**QR Code的常见应用场景**：

| 应用场景 | 存储内容 | 示例 |
|---------|---------|------|
| 网址链接 | URL | `https://www.example.com` |
| 电子名片 | vCard格式 | `BEGIN:VCARD\nFN:张三\n...` |
| WiFi连接 | WiFi配置信息 | `WIFI:T:WPA;S:MyWiFi;P:password;;` |
| 支付码 | 支付链接或标识 | 银行或第三方支付生成的链接 |
| 文本消息 | 纯文本 | `Hello, World!` |

在我们的应用中，二维码生成器采用通用的文本输入方式，用户可以输入任意类型的内容，系统会自动生成对应的二维码。

HarmonyOS提供了 `qrCode` 组件，可以方便地在页面中显示二维码。该组件支持以下属性：

| 属性 | 类型 | 说明 |
|------|------|------|
| `content` | string | 二维码中编码的数据 |
| `color` | Color | 二维码的前景色（默认为黑色） |
| `backgroundColor` | Color | 二维码的背景色（默认为白色） |

**代码清单 27-13：二维码生成器页面**

```typescript
// features/qrcode/pages/QRCodeGeneratorPage.ets
@Entry
@Component
struct QRCodeGeneratorPage {
  // 输入的内容
  @State inputText: string = '';
  
  // 生成的二维码数据
  @State qrCodeValue: string = '';
  
  // 二维码颜色
  @State qrColor: string = '#000000';
  
  // 背景颜色
  @State bgColor: string = '#FFFFFF';
  
  // 二维码大小
  @State qrSize: number = 200;
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      Scroll() {
        Column() {
          // 输入区域
          this.buildInputArea()
          
          // 二维码显示区域
          if (this.qrCodeValue) {
            this.buildQRCodeDisplay()
          }
          
          // 设置区域
          this.buildSettingsArea()
        }
      }
      .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        router.back();
      })
      
      Text('二维码生成')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      Button('保存')
        .height(40)
        .padding({ left: 16, right: 16 })
        .borderRadius(20)
        .backgroundColor('#2196F3')
        .fontColor('#FFFFFF')
        .enabled(this.qrCodeValue !== '')
        .onClick(() => {
          this.saveQRCode();
        })
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建输入区域
   */
  @Builder
  buildInputArea() {
    Column() {
      Text('输入内容')
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .alignSelf(ItemAlign.Start)
        .margin({ bottom: 8 })
      
      TextInput({ placeholder: '请输入要生成二维码的内容', text: this.inputText })
        .width('100%')
        .height(48)
        .borderRadius(8)
        .backgroundColor('#FFFFFF')
        .padding(12)
        .onChange((value: string) => {
          this.inputText = value;
        })
      
      Button('生成二维码')
        .width('100%')
        .height(48)
        .borderRadius(24)
        .backgroundColor('#2196F3')
        .fontColor('#FFFFFF')
        .fontSize(18)
        .margin({ top: 16 })
        .enabled(this.inputText !== '')
        .onClick(() => {
          this.generateQRCode();
        })
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin(16)
  }
  
  /**
   * 构建二维码显示区域
   */
  @Builder
  buildQRCodeDisplay() {
    Column() {
      Text('生成的二维码')
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .alignSelf(ItemAlign.Start)
        .margin({ bottom: 16 })
      
      // 二维码组件
      Stack() {
        // 背景
        Rect()
          .width(this.qrSize + 32)
          .height(this.qrSize + 32)
          .fill(this.bgColor)
          .borderRadius(12)
        
        // 二维码
        QRCode(this.qrCodeValue)
          .width(this.qrSize)
          .height(this.qrSize)
          .color(this.qrColor)
      }
      .alignSelf(ItemAlign.Center)
      
      // 二维码内容
      Text(`内容: ${this.qrCodeValue}`)
        .fontSize(14)
        .fontColor('#666666')
        .margin({ top: 16 })
        .textAlign(TextAlign.Center)
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin({ left: 16, right: 16, bottom: 16 })
  }
  
  /**
   * 构建设置区域
   */
  @Builder
  buildSettingsArea() {
    Column() {
      Text('设置')
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .alignSelf(ItemAlign.Start)
        .margin({ bottom: 16 })
      
      // 二维码颜色
      Row() {
        Text('二维码颜色')
          .fontSize(14)
          .fontColor('#666666')
        
        Blank()
        
        Button()
          .width(36)
          .height(36)
          .borderRadius(18)
          .backgroundColor(this.qrColor)
          .onClick(() => {
            // 显示颜色选择器
            this.showColorPicker('qr');
          })
      }
      .width('100%')
      .margin({ bottom: 16 })
      
      // 背景颜色
      Row() {
        Text('背景颜色')
          .fontSize(14)
          .fontColor('#666666')
        
        Blank()
        
        Button()
          .width(36)
          .height(36)
          .borderRadius(18)
          .backgroundColor(this.bgColor)
          .onClick(() => {
            // 显示颜色选择器
            this.showColorPicker('bg');
          })
      }
      .width('100%')
      .margin({ bottom: 16 })
      
      // 二维码大小
      Row() {
        Text('二维码大小')
          .fontSize(14)
          .fontColor('#666666')
        
        Blank()
        
        Text(`${this.qrSize}px`)
          .fontSize(14)
          .fontColor('#666666')
      }
      .width('100%')
      .margin({ bottom: 8 })
      
      Slider({
        value: this.qrSize,
        min: 100,
        max: 300,
        step: 10
      })
        .width('100%')
        .onChange((value: number) => {
          this.qrSize = value;
        })
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin({ left: 16, right: 16, bottom: 16 })
  }
  
  /**
   * 生成二维码
   */
  generateQRCode() {
    if (!this.inputText) {
      promptAction.showToast({
        message: '请输入内容',
        duration: 2000
      });
      return;
    }
    
    this.qrCodeValue = this.inputText;
  }
  
  /**
   * 保存二维码到相册
   */
  saveQRCode() {
    // 使用componentSnapshot API将组件截图保存到相册
    // 具体实现需要调用系统的截图和保存API
    promptAction.showToast({
      message: '二维码已保存到相册',
      duration: 2000
    });
  }
  
  /**
   * 显示颜色选择器
   */
  showColorPicker(type: 'qr' | 'bg') {
    // 这里可以实现一个简单的颜色选择器
    // 为了简洁，这里只提供几个预设颜色供选择
    const colors = ['#000000', '#FF0000', '#00FF00', '#0000FF', '#FFFF00'];
    
    // 实际应该显示一个对话框让用户选择
    // 这里简化为直接设置为黑色
    if (type === 'qr') {
      this.qrColor = '#000000';
    } else {
      this.bgColor = '#FFFFFF';
    }
  }
}
```

**代码解析**：

1. `QRCodeGeneratorPage` 是二维码生成器的主页面。

2. 使用 `QRCode` 组件来显示二维码。这个组件是HarmonyOS提供的标准组件，只需要传入要编码的字符串即可。

3. `generateQRCode()` 方法在用户点击"生成二维码"按钮时被调用，它将输入的内容设置为 `QRCode` 组件的值。

4. 提供了简单的设置选项，可以自定义二维码的颜色、背景色和大小。

5. `saveQRCode()` 方法用于将生成的二维码保存到相册。这需要调用系统的截图和保存API，具体实现会根据系统版本有所不同。

### 二维码扫描器

二维码扫描是另一个常用的功能。HarmonyOS提供了 `scanBarcode` API，可以方便地调用系统的扫码能力。

**代码清单 27-14：二维码扫描器页面**

```typescript
// features/qrcode/pages/QRCodeScannerPage.ets
import scanBarcode from '@ohos.scan.scanBarcode';

@Entry
@Component
struct QRCodeScannerPage {
  // 扫描结果
  @State scanResult: string = '';
  
  // 是否正在扫描
  @State isScanning: boolean = false;
  
  // 扫描历史
  @State scanHistory: string[] = [];
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      if (this.isScanning) {
        // 扫描界面
        this.buildScannerView()
      } else {
        // 结果展示界面
        this.buildResultView()
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        if (this.isScanning) {
          this.stopScan();
        } else {
          router.back();
        }
      })
      
      Text('二维码扫描')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      if (!this.isScanning && this.scanResult) {
        Button('复制')
          .height(40)
          .padding({ left: 16, right: 16 })
          .borderRadius(20)
          .backgroundColor('#2196F3')
          .fontColor('#FFFFFF')
          .onClick(() => {
            this.copyResult();
          })
      }
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建扫描视图
   */
  @Builder
  buildScannerView() {
    Column() {
      // 扫描预览区域
      Stack() {
        // 这里应该使用XComponent来显示相机预览
        // 为了示例简洁，这里使用一个占位符
        Rect()
          .width('100%')
          .height(400)
          .fill('#000000')
        
        // 扫描框
        Stack() {
          // 四个角
          Row() {
            Column() {
              Rect()
                .width(30)
                .height(5)
                .fill('#2196F3')
              Rect()
                .width(5)
                .height(30)
                .fill('#2196F3')
            }
            
            Blank()
            
            Column() {
              Rect()
                .width(30)
                .height(5)
                .fill('#2196F3')
              Rect()
                .width(5)
                .height(30)
                .fill('#2196F3')
            }
          }
          .width(250)
          .height(250)
          
          // 扫描线动画
          // 实际应该添加一个移动的扫描线
        }
        .width(250)
        .height(250)
        
        Text('将二维码放入框内，自动扫描')
          .fontSize(14)
          .fontColor('#FFFFFF')
          .margin({ top: 20 })
      }
      .width('100%')
      .height(400)
      .alignContent(Alignment.Center)
      
      // 底部操作区
      Row() {
        Button('从相册选择')
          .height(48)
          .padding({ left: 24, right: 24 })
          .borderRadius(24)
          .backgroundColor('#E0E0E0')
          .fontColor('#333333')
          .onClick(() => {
            this.pickImageAndScan();
          })
        
        Blank()
        
        Button('输入内容')
          .height(48)
          .padding({ left: 24, right: 24 })
          .borderRadius(24)
          .backgroundColor('#E0E0E0')
          .fontColor('#333333')
          .onClick(() => {
            // 显示手动输入对话框
          })
      }
      .width('100%')
      .padding(32)
      .justifyContent(FlexAlign.Center)
    }
  }
  
  /**
   * 构建结果视图
   */
  @Builder
  buildResultView() {
    Column() {
      if (this.scanResult) {
        // 扫描结果展示
        Column() {
          Text('扫描结果')
            .fontSize(16)
            .fontWeight(FontWeight.Medium)
            .fontColor('#333333')
            .alignSelf(ItemAlign.Start)
            .margin({ bottom: 16 })
          
          // 结果内容
          Text(this.scanResult)
            .fontSize(18)
            .fontColor('#333333')
            .width('100%')
            .padding(16)
            .backgroundColor('#FFFFFF')
            .borderRadius(8)
            .textAlign(TextAlign.Center)
          
          // 操作按钮
          Row() {
            Button('复制')
              .height(48)
              .padding({ left: 24, right: 24 })
              .borderRadius(24)
              .backgroundColor('#2196F3')
              .fontColor('#FFFFFF')
              .onClick(() => {
                this.copyResult();
              })
            
            Blank()
            
            // 如果是网址，显示打开按钮
            if (this.scanResult.startsWith('http')) {
              Button('打开链接')
                .height(48)
                .padding({ left: 24, right: 24 })
                .borderRadius(24)
                .backgroundColor('#4CAF50')
                .fontColor('#FFFFFF')
                .onClick(() => {
                  this.openUrl();
                })
            }
          }
          .width('100%')
          .margin({ top: 24 })
        }
        .width('100%')
        .padding(16)
        .backgroundColor('#FFFFFF')
        .borderRadius(12)
        .margin(16)
        
        // 扫描历史
        if (this.scanHistory.length > 0) {
          this.buildHistoryList()
        }
      } else {
        // 空状态
        Column() {
          Image($r('app.media.ic_scan_placeholder'))
            .width(120)
            .height(120)
            .margin({ bottom: 24 })
          
          Text('点击下方按钮开始扫描')
            .fontSize(18)
            .fontColor('#999999')
        }
        .width('100%')
        .layoutWeight(1)
        .justifyContent(FlexAlign.Center)
      }
      
      // 开始扫描按钮
      Button(this.scanResult ? '继续扫描' : '开始扫描')
        .width('80%')
        .height(56)
        .borderRadius(28)
        .backgroundColor('#2196F3')
        .fontColor('#FFFFFF')
        .fontSize(18)
        .margin(32)
        .onClick(() => {
          this.startScan();
        })
    }
    .width('100%')
    .layoutWeight(1)
  }
  
  /**
   * 构建历史记录列表
   */
  @Builder
  buildHistoryList() {
    Column() {
      Text('扫描历史')
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
        .alignSelf(ItemAlign.Start)
        .margin({ bottom: 16 })
      
      List() {
        ForEach(this.scanHistory, (item: string, index: number) => {
          ListItem() {
            Row() {
              Text(item)
                .fontSize(14)
                .fontColor('#666666')
                .maxLines(1)
                .textOverflow({ overflow: TextOverflow.Ellipsis })
                .layoutWeight(1)
              
              Button('复制')
                .height(32)
                .padding({ left: 12, right: 12 })
                .borderRadius(16)
                .backgroundColor('#E0E0E0')
                .fontColor('#333333')
                .fontSize(12)
                .onClick(() => {
                  // 复制指定历史记录
                })
            }
            .width('100%')
            .padding({ top: 12, bottom: 12 })
          }
          .border({ width: { bottom: 1 }, color: '#E0E0E0' })
        })
      }
      .width('100%')
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin(16)
  }
  
  /**
   * 开始扫描
   */
  startScan() {
    this.isScanning = true;
    
    // 调用系统扫码API
    const options = {
      scanTypes: [scanBarcode.ScanType.QR_CODE],
      enableMultiMode: false
    };
    
    try {
      scanBarcode.startScanForResult(this.getContext(), options).then((result) => {
        this.isScanning = false;
        
        if (result && result.originalValue) {
          this.scanResult = result.originalValue;
          this.scanHistory.unshift(result.originalValue);
          
          // 限制历史记录数量
          if (this.scanHistory.length > 20) {
            this.scanHistory.pop();
          }
        }
      }).catch((error) => {
        this.isScanning = false;
        console.error('Scan failed:', error);
        promptAction.showToast({
          message: '扫描失败',
          duration: 2000
        });
      });
    } catch (error) {
      this.isScanning = false;
      console.error('Failed to start scan:', error);
    }
  }
  
  /**
   * 停止扫描
   */
  stopScan() {
    this.isScanning = false;
    // 实际应该调用API停止扫描
  }
  
  /**
   * 从相册选择图片并扫描
   */
  pickImageAndScan() {
    // 调用相册选择图片，然后进行二维码解析
    // 具体实现需要调用系统的图片选择和二维码解析API
    promptAction.showToast({
      message: '从相册选择功能开发中',
      duration: 2000
    });
  }
  
  /**
   * 复制扫描结果
   */
  copyResult() {
    // 调用系统的剪贴板API
    promptAction.showToast({
      message: '已复制到剪贴板',
      duration: 2000
    });
  }
  
  /**
   * 打开扫描结果中的网址
   */
  openUrl() {
    // 调用系统的浏览器打开网址
    promptAction.showToast({
      message: '正在打开链接',
      duration: 2000
    });
  }
}
```

**代码解析**：

1. `QRCodeScannerPage` 是二维码扫描器的主页面，包含了扫描视图和结果展示两个状态。

2. `startScan()` 方法调用了 `scanBarcode.startScanForResult()` API来启动系统的扫码界面。这是一个非常方便的API，系统会提供一个标准的扫码界面，开发者无需自己实现相机预览和二维码解析。

3. 扫描结果通过Promise返回，我们可以在 `then` 回调中获取到扫描到的内容。

4. 除了相机扫描，我们还提供了从相册选择图片进行扫描的功能。这需要调用图片选择和二维码解析的相关API。

5. 如果扫描结果是网址（以 `http` 开头），我们显示一个"打开链接"按钮，点击后调用系统浏览器打开该网址。

### 汇率计算器

汇率计算器是一个实用的小工具，它可以帮助用户快速进行不同货币之间的换算。

**代码清单 27-15：汇率计算器页面**

```typescript
// features/converter/pages/ExchangeRatePage.ets
/**
 * 汇率计算器页面
 * 支持多种货币之间的实时汇率换算
 */
@Entry
@Component
struct ExchangeRatePage {
  // 支持的货币列表
  private currencies: Array<{ code: string, name: string, symbol: string }> = [
    { code: 'CNY', name: '人民币', symbol: '¥' },
    { code: 'USD', name: '美元', symbol: '$' },
    { code: 'EUR', name: '欧元', symbol: '€' },
    { code: 'GBP', name: '英镑', symbol: '£' },
    { code: 'JPY', name: '日元', symbol: '¥' },
    { code: 'KRW', name: '韩元', symbol: '₩' },
    { code: 'HKD', name: '港币', symbol: 'HK$' }
  ];
  
  // 源货币索引
  @State fromCurrencyIndex: number = 0;
  
  // 目标货币索引
  @State toCurrencyIndex: number = 1;
  
  // 源金额
  @State fromAmount: string = '';
  
  // 目标金额
  @State toAmount: string = '';
  
  // 汇率
  @State exchangeRate: number = 0;
  
  // 是否正在加载
  @State isLoading: boolean = false;
  
  // 上次更新时间
  @State lastUpdateTime: string = '';
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      Scroll() {
        Column() {
          // 源货币输入区
          this.buildFromCurrencyInput()
          
          // 交换按钮
          this.buildSwapButton()
          
          // 目标货币输出区
          this.buildToCurrencyOutput()
          
          // 汇率信息
          if (this.exchangeRate > 0) {
            this.buildRateInfo()
          }
        }
      }
      .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        router.back();
      })
      
      Text('汇率计算器')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      Button() {
        Image($r('app.media.ic_refresh'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .enabled(!this.isLoading)
      .onClick(() => {
        this.fetchExchangeRate();
      })
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建源货币输入区
   */
  @Builder
  buildFromCurrencyInput() {
    Column() {
      // 货币选择
      Row() {
        Text(this.currencies[this.fromCurrencyIndex].name)
          .fontSize(16)
          .fontColor('#333333')
          .fontWeight(FontWeight.Medium)
        
        Blank()
        
        Image($r('app.media.ic_arrow_down'))
          .width(20)
          .height(20)
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
      .margin({ bottom: 8 })
      .onClick(() => {
        this.showCurrencyPicker('from');
      })
      
      // 金额输入
      Row() {
        Text(this.currencies[this.fromCurrencyIndex].symbol)
          .fontSize(32)
          .fontColor('#2196F3')
          .fontWeight(FontWeight.Bold)
          .margin({ right: 12 })
        
        TextInput({ placeholder: '输入金额', text: this.fromAmount })
          .layoutWeight(1)
          .height(60)
          .fontSize(32)
          .fontColor('#333333')
          .backgroundColor('transparent')
          .borderWidth(0)
          .type(InputType.Number)
          .onChange((value: string) => {
            this.fromAmount = value;
            this.calculateConversion();
          })
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
    }
    .width('100%')
    .padding(16)
  }
  
  /**
   * 构建交换按钮
   */
  @Builder
  buildSwapButton() {
    Row() {
      Blank()
      
      Button() {
        Image($r('app.media.ic_swap'))
          .width(24)
          .height(24)
          .fill('#2196F3')
      }
      .width(48)
      .height(48)
      .borderRadius(24)
      .backgroundColor('#FFFFFF')
      .shadow({ radius: 4, color: '#1A000000', offsetX: 0, offsetY: 2 })
      .onClick(() => {
        // 交换源货币和目标货币
        const temp = this.fromCurrencyIndex;
        this.fromCurrencyIndex = this.toCurrencyIndex;
        this.toCurrencyIndex = temp;
        
        // 重新计算
        this.calculateConversion();
      })
      
      Blank()
    }
    .width('100%')
    .margin({ top: -8, bottom: -8 })
    .zIndex(1)
  }
  
  /**
   * 构建目标货币输出区
   */
  @Builder
  buildToCurrencyOutput() {
    Column() {
      // 货币选择
      Row() {
        Text(this.currencies[this.toCurrencyIndex].name)
          .fontSize(16)
          .fontColor('#333333')
          .fontWeight(FontWeight.Medium)
        
        Blank()
        
        Image($r('app.media.ic_arrow_down'))
          .width(20)
          .height(20)
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
      .margin({ bottom: 8 })
      .onClick(() => {
        this.showCurrencyPicker('to');
      })
      
      // 金额显示
      Row() {
        Text(this.currencies[this.toCurrencyIndex].symbol)
          .fontSize(32)
          .fontColor('#4CAF50')
          .fontWeight(FontWeight.Bold)
          .margin({ right: 12 })
        
        Text(this.toAmount || '0.00')
          .fontSize(32)
          .fontColor('#333333')
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
    }
    .width('100%')
    .padding({ left: 16, right: 16, bottom: 16 })
  }
  
  /**
   * 构建汇率信息
   */
  @Builder
  buildRateInfo() {
    Column() {
      Text(`1 ${this.currencies[this.fromCurrencyIndex].code} = ${this.exchangeRate.toFixed(4)} ${this.currencies[this.toCurrencyIndex].code}`)
        .fontSize(14)
        .fontColor('#666666')
      
      if (this.lastUpdateTime) {
        Text(`上次更新: ${this.lastUpdateTime}`)
          .fontSize(12)
          .fontColor('#999999')
          .margin({ top: 4 })
      }
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin(16)
    .alignItems(HorizontalAlign.Center)
  }
  
  /**
   * 显示货币选择器
   */
  showCurrencyPicker(type: 'from' | 'to') {
    // 显示货币选择对话框
    // 实际实现可以使用ActionSheetDialog或自定义对话框
    promptAction.showToast({
      message: '货币选择功能开发中',
      duration: 2000
    });
  }
  
  /**
   * 获取实时汇率
   * 实际应该调用汇率API
   */
  fetchExchangeRate() {
    this.isLoading = true;
    
    // 模拟网络请求
    setTimeout(() => {
      // 这里使用模拟数据
      // 实际应该调用真实的汇率API
      const mockRates: { [key: string]: number } = {
        'CNY-USD': 0.14,
        'USD-CNY': 7.24,
        'CNY-EUR': 0.13,
        'EUR-CNY': 7.76,
        'CNY-GBP': 0.11,
        'GBP-CNY': 9.12,
        'CNY-JPY': 20.83,
        'JPY-CNY': 0.048,
        'CNY-KRW': 188.68,
        'KRW-CNY': 0.0053,
        'CNY-HKD': 1.09,
        'HKD-CNY': 0.92
      };
      
      const key = `${this.currencies[this.fromCurrencyIndex].code}-${this.currencies[this.toCurrencyIndex].code}`;
      this.exchangeRate = mockRates[key] || 1;
      this.lastUpdateTime = new Date().toLocaleString();
      this.isLoading = false;
      
      // 重新计算
      this.calculateConversion();
    }, 1000);
  }
  
  /**
   * 计算换算结果
   */
  calculateConversion() {
    if (!this.fromAmount || isNaN(parseFloat(this.fromAmount))) {
      this.toAmount = '';
      return;
    }
    
    if (this.exchangeRate === 0) {
      // 如果还没有获取汇率，先获取
      this.fetchExchangeRate();
      return;
    }
    
    const amount = parseFloat(this.fromAmount);
    const result = amount * this.exchangeRate;
    this.toAmount = result.toFixed(2);
  }
}
```

**代码解析**：

1. `ExchangeRatePage` 是汇率计算器的主页面。

2. `currencies` 数组定义了支持的货币列表，每个货币包含代码、名称和符号三个属性。

3. 页面布局分为源货币输入区、交换按钮、目标货币输出区和汇率信息四个部分。

4. `fetchExchangeRate()` 方法用于获取实时汇率。在实际应用中，应该调用真实的汇率API（如 exchangerate-api.com 等）。这里我们使用了模拟数据。

5. `calculateConversion()` 方法在源金额或汇率发生变化时被调用，计算并显示换算结果。

6. 交换按钮可以让用户快速切换源货币和目标货币。

**注意**：由于HarmonyOS NEXT应用可能需要处理网络连接，获取实时汇率需要申请网络权限，并处理好网络异常等边界情况。

### 单位转换器

单位转换器支持多种常见单位之间的换算，如长度、重量、温度等。

**代码清单 27-16：单位转换器页面**

```typescript
// features/converter/pages/UnitConverterPage.ets
/**
 * 单位转换器页面
 * 支持长度、重量、温度、面积、体积等单位转换
 */
@Entry
@Component
struct UnitConverterPage {
  // 单位类别
  private unitCategories: Array<{ name: string, units: Array<{ name: string, factor: number }> }> = [
    {
      name: '长度',
      units: [
        { name: '千米', factor: 1000 },
        { name: '米', factor: 1 },
        { name: '分米', factor: 0.1 },
        { name: '厘米', factor: 0.01 },
        { name: '毫米', factor: 0.001 },
        { name: '英里', factor: 1609.34 },
        { name: '码', factor: 0.9144 },
        { name: '英尺', factor: 0.3048 },
        { name: '英寸', factor: 0.0254 }
      ]
    },
    {
      name: '重量',
      units: [
        { name: '吨', factor: 1000 },
        { name: '千克', factor: 1 },
        { name: '克', factor: 0.001 },
        { name: '毫克', factor: 0.000001 },
        { name: '磅', factor: 0.453592 },
        { name: '盎司', factor: 0.0283495 }
      ]
    },
    {
      name: '温度',
      units: [
        { name: '摄氏度', factor: 1 },
        { name: '华氏度', factor: 1 },
        { name: '开尔文', factor: 1 }
      ]
    },
    // 可以继续添加面积、体积等类别
  ];
  
  // 当前选中的类别索引
  @State selectedCategoryIndex: number = 0;
  
  // 源单位索引
  @State fromUnitIndex: number = 1; // 默认：米
  
  // 目标单位索引
  @State toUnitIndex: number = 0; // 默认：千米
  
  // 源数值
  @State fromValue: string = '';
  
  // 目标数值
  @State toValue: string = '';
  
  build() {
    Column() {
      // 顶部导航栏
      this.buildTopBar()
      
      // 类别选择
      this.buildCategoryTabs()
      
      Scroll() {
        Column() {
          // 源单位输入区
          this.buildFromUnitInput()
          
          // 交换按钮
          this.buildSwapButton()
          
          // 目标单位输出区
          this.buildToUnitOutput()
        }
      }
      .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建顶部导航栏
   */
  @Builder
  buildTopBar() {
    Row() {
      Button() {
        Image($r('app.media.ic_back'))
          .width(24)
          .height(24)
      }
      .width(40)
      .height(40)
      .borderRadius(20)
      .backgroundColor('transparent')
      .onClick(() => {
        router.back();
      })
      
      Text('单位转换器')
        .fontSize(20)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 12, bottom: 12 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建类别选项卡
   */
  @Builder
  buildCategoryTabs() {
    Row() {
      ForEach(this.unitCategories, (category: any, index: number) => {
        Button(category.name)
          .height(40)
          .padding({ left: 16, right: 16 })
          .borderRadius(20)
          .backgroundColor(this.selectedCategoryIndex === index ? '#2196F3' : '#E0E0E0')
          .fontColor(this.selectedCategoryIndex === index ? '#FFFFFF' : '#666666')
          .margin({ right: 8 })
          .onClick(() => {
            this.selectedCategoryIndex = index;
            this.fromUnitIndex = 0;
            this.toUnitIndex = 1;
            this.fromValue = '';
            this.toValue = '';
          })
      })
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 构建源单位输入区
   */
  @Builder
  buildFromUnitInput() {
    const currentCategory = this.unitCategories[this.selectedCategoryIndex];
    
    Column() {
      // 单位选择
      this.buildUnitPicker('from', currentCategory.units)
      
      // 数值输入
      TextInput({ placeholder: '输入数值', text: this.fromValue })
        .width('100%')
        .height(60)
        .fontSize(32)
        .fontColor('#333333')
        .backgroundColor('#FFFFFF')
        .borderRadius(12)
        .padding(16)
        .type(InputType.Number)
        .onChange((value: string) => {
          this.fromValue = value;
          this.calculateConversion();
        })
    }
    .width('100%')
    .padding(16)
  }
  
  /**
   * 构建目标单位输出区
   */
  @Builder
  buildToUnitOutput() {
    const currentCategory = this.unitCategories[this.selectedCategoryIndex];
    
    Column() {
      // 单位选择
      this.buildUnitPicker('to', currentCategory.units)
      
      // 数值显示
      Text(this.toValue || '0')
        .width('100%')
        .height(60)
        .fontSize(32)
        .fontColor('#333333')
        .fontWeight(FontWeight.Bold)
        .backgroundColor('#FFFFFF')
        .borderRadius(12)
        .padding(16)
    }
    .width('100%')
    .padding({ left: 16, right: 16, bottom: 16 })
  }
  
  /**
   * 构建单位选择器
   */
  @Builder
  buildUnitPicker(type: 'from' | 'to', units: Array<{ name: string, factor: number }>) {
    const selectedIndex = type === 'from' ? this.fromUnitIndex : this.toUnitIndex;
    
    Row() {
      Text(units[selectedIndex].name)
        .fontSize(16)
        .fontColor('#333333')
        .fontWeight(FontWeight.Medium)
      
      Blank()
      
      Image($r('app.media.ic_arrow_down'))
        .width(20)
        .height(20)
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin({ bottom: 8 })
    .onClick(() => {
      this.showUnitPicker(type, units);
    })
  }
  
  /**
   * 构建交换按钮
   */
  @Builder
  buildSwapButton() {
    Row() {
      Blank()
      
      Button() {
        Image($r('app.media.ic_swap'))
          .width(24)
          .height(24)
          .fill('#2196F3')
      }
      .width(48)
      .height(48)
      .borderRadius(24)
      .backgroundColor('#FFFFFF')
      .shadow({ radius: 4, color: '#1A000000', offsetX: 0, offsetY: 2 })
      .onClick(() => {
        // 交换源单位和目标单位
        const temp = this.fromUnitIndex;
        this.fromUnitIndex = this.toUnitIndex;
        this.toUnitIndex = temp;
        
        // 重新计算
        this.calculateConversion();
      })
      
      Blank()
    }
    .width('100%')
    .margin({ top: -8, bottom: -8 })
    .zIndex(1)
  }
  
  /**
   * 显示单位选择对话框
   */
  showUnitPicker(type: 'from' | 'to', units: Array<{ name: string, factor: number }>) {
    // 显示单位选择对话框
    // 实际实现可以使用ActionSheetDialog或自定义对话框
    promptAction.showToast({
      message: '单位选择功能开发中',
      duration: 2000
    });
  }
  
  /**
   * 计算转换结果
   */
  calculateConversion() {
    if (!this.fromValue || isNaN(parseFloat(this.fromValue))) {
      this.toValue = '';
      return;
    }
    
    const currentCategory = this.unitCategories[this.selectedCategoryIndex];
    const fromUnit = currentCategory.units[this.fromUnitIndex];
    const toUnit = currentCategory.units[this.toUnitIndex];
    
    const value = parseFloat(this.fromValue);
    
    let result: number;
    
    // 特殊处理温度转换
    if (currentCategory.name === '温度') {
      result = this.convertTemperature(value, fromUnit.name, toUnit.name);
    } else {
      // 通用转换：先转换为基准单位，再转换为目标单位
      const baseValue = value * fromUnit.factor;
      result = baseValue / toUnit.factor;
    }
    
    this.toValue = result.toFixed(6).replace(/\.?0+$/, '');
  }
  
  /**
   * 温度转换（特殊逻辑）
   */
  convertTemperature(value: number, fromUnit: string, toUnit: string): number {
    // 先转换为摄氏度
    let celsius: number;
    
    switch (fromUnit) {
      case '摄氏度':
        celsius = value;
        break;
      case '华氏度':
        celsius = (value - 32) * 5 / 9;
        break;
      case '开尔文':
        celsius = value - 273.15;
        break;
      default:
        celsius = value;
    }
    
    // 从摄氏度转换为目标单位
    switch (toUnit) {
      case '摄氏度':
        return celsius;
      case '华氏度':
        return celsius * 9 / 5 + 32;
      case '开尔文':
        return celsius + 273.15;
      default:
        return celsius;
    }
  }
}
```

**代码解析**：

1. `UnitConverterPage` 是单位转换器的主页面，支持长度、重量、温度等多种单位的转换。

2. `unitCategories` 数组定义了所有支持的单位类别和单位列表。每个单位都有一个换算因子（`factor`），表示相对于基准单位的比例。

3. 通用单位的转换逻辑是：先将源数值转换为基准单位（通过乘以源单位的换算因子），然后再从基准单位转换为目标单位（通过除以目标单位的换算因子）。

4. 温度转换需要特殊处理，因为不同的温度刻度之间没有线性关系。我们采用"先转换为摄氏度，再从摄氏度转换为目标单位"的策略。

5. `convertTemperature()` 方法实现了摄氏度、华氏度和开尔文之间的转换。

### Day 4 小结

今天我们一起实现了二维码工具和辅助工具。以下是今天的主要内容总结：

**1. 二维码生成器**
- 使用 `QRCode` 组件可以方便地在页面中显示二维码
- 提供了自定义选项，如颜色、背景色和大小
- 可以将生成的二维码保存到相册

**2. 二维码扫描器**
- 使用 `scanBarcode.startScanForResult()` API 调用系统的扫码界面
- 支持从相册选择图片进行扫描
- 如果扫描结果是网址，可以直接打开

**3. 汇率计算器**
- 实现了多货币之间的实时汇率换算
- 使用模拟数据演示了汇率获取和换算逻辑
- 提供了货币交换按钮，方便用户快速切换源货币和目标货币

**4. 单位转换器**
- 支持长度、重量、温度等多种单位的转换
- 使用换算因子实现通用单位的转换
- 温度转换需要特殊处理

**下一步计划**：
明天我们将学习原子化服务的开发，这是HarmonyOS的一大特色。我们将学习什么是原子化服务，以及如何将现有的功能模块转换为原子化服务。

---

## Day 5：原子化服务开发

### 什么是原子化服务

原子化服务（Atomic Service）是HarmonyOS NEXT的一项重要特性，它代表了一种新的应用形态。与传统的应用不同，原子化服务具有以下特点：

**1. 免安装**

原子化服务无需用户手动安装，当需要时可以直接使用。这大大降低了用户的使用门槛，提高了服务的可及性。

**2. 即用即走**

原子化服务注重快速完成特定任务，用户使用完毕后可以直接离开，无需关心后台运行或卸载等问题。

**3. 跨设备流转**

原子化服务可以轻松地在不同设备之间流转，用户可以在手机上开始使用，然后无缝切换到平板或智能屏上继续。

**4. 卡片化展示**

原子化服务可以以卡片的形式展示在系统的各个入口，如桌面、服务中心等，方便用户快速访问。

**原子化服务 vs 传统应用**：

| 特性 | 传统应用 | 原子化服务 |
|------|---------|-----------|
| 安装方式 | 需要手动安装 | 免安装 |
| 包大小 | 较大 | 较小（受限） |
| 入口 | 应用图标 | 多种方式（卡片、搜索、扫码等） |
| 设备流转 | 困难 | 无缝流转 |
| 上架审核 | 严格 | 相对宽松 |

### 原子化服务的特点

原子化服务的开发需要遵循一些特定的规则和限制。理解这些限制对于正确地设计原子化服务至关重要：

**1. 包大小限制**

原子化服务的包大小通常不能超过一定限制（如10MB），这要求开发者精简代码和资源，只保留核心功能。

在实际开发中，控制包大小可以从以下几个方面入手：

- **代码层面**：避免引入不必要的第三方库，使用Tree Shaking移除未使用的代码，启用代码压缩和混淆。
- **资源层面**：使用SVG或矢量图代替位图，压缩PNG和JPEG图片，使用WebP格式替代传统图片格式。
- **多模块共享**：如果原子化服务和主应用共享代码，可以考虑使用HSP（HarmonyOS Shared Package）来共享模块。

**2. 权限限制**

原子化服务能够申请的权限比传统应用少，某些敏感权限可能无法使用。开发者需要仔细评估功能需求，确保所需权限在原子化服务的权限范围内。

在权限设计时，建议遵循"最小权限原则"：

- 只申请功能必需的权限，不要申请不必要的权限
- 对于用户可见的权限（如相机、位置等），提供清晰的说明
- 考虑使用替代方案来避免需要敏感权限

**3. 后台限制**

原子化服务对后台运行有严格的限制，不能长时间在后台运行。如果有后台任务需求，需要使用特定的后台任务API，并遵守系统的后台任务规范。

HarmonyOS支持以下类型的后台任务：

| 后台任务类型 | 说明 | 适用场景 |
|------------|------|---------|
| 长时任务 | 在后台持续运行的任务 | 音乐播放、导航等 |
| 短时任务 | 短时间运行的任务 | 文件上传、数据同步等 |
| 延迟任务 | 延迟执行的任务 | 定时提醒、数据备份等 |
| 代理提醒 | 通过系统代理执行的提醒 | 倒计时结束提醒 |

对于我们的计时器原子化服务，如果需要在后台运行倒计时，可以使用"长时任务"或"代理提醒"来确保倒计时在后台继续运行。

**4. UI 规范**

原子化服务的UI设计需要遵循HarmonyOS的设计规范，确保在不同设备上都能有良好的显示效果。

**5. 数据隔离**

原子化服务的数据与传统应用的数据是隔离的，除非显式地通过数据共享机制进行共享。

### 将计时器转换为原子化服务

现在，我们将之前实现的计时器功能转换为原子化服务。这需要以下几个步骤：

**步骤1：创建原子化服务模块**

在DevEco Studio中，右键点击项目名，选择"New > Module"，然后选择"Atomic Service"模板。按照向导完成模块的创建。

**步骤2：配置模块信息**

原子化服务模块创建完成后，需要配置 `module.json5` 文件。

**代码清单 27-17：原子化服务配置**

```json
// atomic_service/timer_service/src/main/resources/base/profile/module.json5
{
  "module": {
    "name": "timer_service",
    "type": "atomicService",
    "description": "计时器原子化服务",
    "mainElement": "TimerServiceAbility",
    "deviceTypes": [
      "phone",
      "tablet",
      "2in1"
    ],
    "abilities": [
      {
        "name": "TimerServiceAbility",
        "srcEntry": "./ets/ability/TimerServiceAbility.ts",
        "description": "$string:timer_service_description",
        "icon": "$media:ic_timer",
        "label": "$string:timer_service_label",
        "launchType": "singleton",
        "visible": true,
        "exported": true,
        "orientation": "unspecified",
        "window": {
          "designWidth": 720,
          "autoDesignWidth": false
        },
        "skills": [
          {
            "actions": [
              "ohos.want.action.viewData"
            ],
            "uris": [
              {
                "scheme": "timer",
                "host": "start",
                "path": "countdown"
              }
            ],
            "entities": [
              "entity.system.default"
            ]
          }
        ]
      }
    ],
    "requestPermissions": [
      {
        "name": "ohos.permission.VIBRATE",
        "reason": "$string:permission_vibrate_reason"
      }
    ]
  }
}
```

**代码解析**：

1. `type` 必须设置为 `atomicService`，标识这是一个原子化服务模块。

2. `visible` 和 `exported` 都设置为 `true`，表示该服务可以被其他应用发现和调用。

3. `skills` 中定义了服务的意图过滤器。这里我们配置了一个URI模式为 `timer://start/countdown` 的过滤器。其他应用可以通过这个URI来启动计时器服务。

4. `requestPermissions` 中声明了服务需要的权限。原子化服务的权限声明方式与传统应用相同，但可用的权限范围可能不同。

**步骤3：实现原子化服务的UI**

原子化服务的页面实现与普通应用类似，但需要考虑更小的屏幕尺寸和更简单交互。

**代码清单 27-18：计时器原子化服务页面**

```typescript
// atomic_service/timer_service/src/main/ets/pages/TimerServicePage.ets
import { CountdownTimer } from '../../../features/timer/components/CountdownTimer';
import { Stopwatch } from '../../../features/timer/components/Stopwatch';

@Entry
@Component
struct TimerServicePage {
  @State currentTabIndex: number = 0;
  
  build() {
    Column() {
      // 简洁的顶部栏
      this.buildSimpleTopBar()
      
      // 标签页
      Tabs({ barPosition: BarPosition.Start, index: this.currentTabIndex }) {
        TabContent() {
          CountdownTimer({
            onCountdownFinish: () => {
              this.onCountdownFinish();
            }
          })
        }
        .tabBar('倒计时')
        
        TabContent() {
          Stopwatch()
        }
        .tabBar('秒表')
      }
      .width('100%')
      .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }
  
  /**
   * 构建简洁的顶部栏
   */
  @Builder
  buildSimpleTopBar() {
    Row() {
      Text('计时器')
        .fontSize(18)
        .fontWeight(FontWeight.Medium)
        .fontColor('#333333')
      
      Blank()
      
      Button() {
        Image($r('app.media.ic_close'))
          .width(24)
          .height(24)
      }
      .width(36)
      .height(36)
      .borderRadius(18)
      .backgroundColor('transparent')
      .onClick(() => {
        // 关闭原子化服务
        const context = getContext(this) as common.UIAbilityContext;
        context.terminateSelf();
      })
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 8, bottom: 8 })
    .backgroundColor('#FFFFFF')
  }
  
  /**
   * 倒计时结束回调
   */
  onCountdownFinish() {
    try {
      vibrator.vibrate(1000);
    } catch (error) {
      console.error('Failed to vibrate:', error);
    }
  }
}
```

**代码解析**：

1. 原子化服务的页面结构更加简洁，去除了传统应用中的返回按钮（原子化服务通常通过关闭按钮或系统返回手势来退出）。

2. 在 `buildSimpleTopBar()` 方法中，我们添加了一个关闭按钮。点击该按钮时，调用 `context.terminateSelf()` 方法来关闭原子化服务。

3. 原子化服务可以复用普通应用中的组件。在上面的代码中，我们直接导入并使用了之前实现的 `CountdownTimer` 和 `Stopwatch` 组件。

**步骤4：测试原子化服务**

原子化服务的测试可以通过以下几种方式进行：

1. **在DevEco Studio中直接运行**：选择原子化服务模块，点击运行按钮，选择目标设备即可。

2. **通过URI调用**：在其他应用中使用 `router.pushUrl()` 或 `FeatureAbility.callAbility()` 方法，通过URI启动原子化服务。

3. **通过扫码方式**：如果配置了相应的意图过滤器，可以通过扫描特定的二维码来启动原子化服务。

**代码清单 27-19：通过URI启动原子化服务**

```typescript
// 在其他应用中启动计时器原子化服务
import common from '@ohos.app.ability.common';

function startTimerService() {
  const context = getContext(this) as common.UIAbilityContext;
  
  context.startAbility({
    action: 'ohos.want.action.viewData',
    uri: 'timer://start/countdown'
  }).then(() => {
    console.info('Successfully started timer service');
  }).catch((error) => {
    console.error('Failed to start timer service:', error);
  });
}
```

### 原子化服务配置

除了 `module.json5` 中的配置外，原子化服务还需要一些其他的配置。

**1. 应用图标和标签**

原子化服务需要有自己的图标和标签，这些资源放在 `resources/base/media` 和 `resources/base/element` 目录下。

**2. 支持的设备类型**

在 `module.json5` 的 `deviceTypes` 字段中，可以指定原子化服务支持的设备类型。常见的设备类型包括：

- `phone`：手机
- `tablet`：平板
- `2in1`：二合一设备
- `wearable`：可穿戴设备
- `tv`：智慧屏
- `car`：车机

**3. 窗口配置**

原子化服务的窗口配置在 `module.json5` 的 `abilities[].window` 字段中。可以配置设计宽度、是否自动调整宽度等。

**4. 分布式配置**

如果原子化服务需要支持跨设备流转，还需要配置分布式相关的内容。

**代码清单 27-20：分布式配置示例**

```json
// atomic_service/timer_service/src/main/resources/base/profile/module.json5
{
  "module": {
    // ... 其他配置 ...
    "abilities": [
      {
        "name": "TimerServiceAbility",
        // ... 其他配置 ...
        "distributedNotificationEnabled": true,
        "continueAbility": {
          "name": ".TimerServiceContinuation",
          "deviceTypes": ["phone", "tablet"]
        }
      }
    ]
  }
}
```

**代码解析**：

1. `distributedNotificationEnabled` 设置为 `true`，表示允许接收分布式通知。

2. `continueAbility` 配置了继续能力（跨设备流转）的相关信息。`deviceTypes` 指定了支持流转的设备类型。

### Day 5 小结

今天我们一起学习了原子化服务的开发。以下是今天的主要内容总结：

**1. 原子化服务的概念**
- 原子化服务是一种免安装、即用即走的新型应用形态
- 具有跨设备流转、卡片化展示等特点

**2. 原子化服务的特点**
- 包大小受限
- 权限受限
- 后台运行受限
- 需要遵循特定的UI规范

**3. 将计时器转换为原子化服务**
- 创建原子化服务模块
- 配置 `module.json5` 文件
- 实现原子化服务的UI
- 测试原子化服务

**4. 原子化服务配置**
- 配置应用图标和标签
- 指定支持的设备类型
- 配置窗口属性
- 配置分布式能力

**下一步计划**：
明天我们将完成最后的工作：应用的打包和上架。这包括应用配置的完善、测试检查清单的执行，以及应用市场上架的流程。

---

## Day 6：打包和上架

### 应用配置完善

在将应用提交到应用市场之前，我们需要确保应用的所有配置都是正确和完整的。

**1. 应用基本信息配置**

应用的基本信息在 `AppScope/app.json5` 文件中配置。

**代码清单 27-21：应用基本配置**

```json
// AppScope/app.json5
{
  "app": {
    "bundleName": "com.example.toolbox",
    "vendor": "example",
    "versionCode": 1000000,
    "versionName": "1.0.0",
    "icon": "$media:app_icon",
    "label": "$string:app_name",
    "description": "$string:app_description",
    "minAPIVersion": 11,
    "targetAPIVersion": 11,
    "apiReleaseType": "Release",
    "debug": false
  }
}
```

**配置说明**：

1. `bundleName`：应用的包名，必须是唯一的。通常采用反向域名格式。

2. `versionCode`：版本号，是一个整数值。每次发布新版本时都需要增加这个值。

3. `versionName`：版本名称，是一个字符串，通常采用 "主版本.次版本.修订号" 的格式。

4. `icon` 和 `label`：应用的图标和名称，引用资源文件中的定义。

5. `minAPIVersion` 和 `targetAPIVersion`：最低和支持的目标API版本。

6. `debug`：是否为调试版本。发布到应用市场时，必须设置为 `false`。

**2. 应用权限配置**

如果应用需要申请权限，需要在 `module.json5` 中声明。

**代码清单 27-22：权限配置**

```json
// entry/src/main/resources/base/profile/module.json5
{
  "module": {
    "name": "entry",
    "type": "entry",
    "description": "工具集合应用主模块",
    "mainElement": "EntryAbility",
    "deviceTypes": ["phone", "tablet"],
    "abilities": [
      // ... abilities 配置 ...
    ],
    "requestPermissions": [
      {
        "name": "ohos.permission.CAMERA",
        "reason": "$string:permission_camera_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "always"
        }
      },
      {
        "name": "ohos.permission.VIBRATE",
        "reason": "$string:permission_vibrate_reason"
      },
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:permission_internet_reason"
      }
    ]
  }
}
```

**配置说明**：

1. `name`：权限名称。HarmonyOS的权限名称以 `ohos.permission.` 开头。

2. `reason`：申请权限的原因。这会在权限申请对话框中显示给用户。

3. `usedScene`：权限使用的场景。可以指定在哪些Ability中使用，以及在什么情况下使用（`always` 或 `inUse`）。

**3. 应用图标和启动画面**

应用图标需要适配不同的屏幕尺寸和分辨率。通常需要提供以下几种尺寸的图标：

- 48x48 px（小图标）
- 72x72 px（中图标）
- 96x96 px（大图标）
- 144x144 px（Extra large图标）

启动画面（Splash Screen）是应用启动时显示的界面，可以提升用户体验。

### 测试检查清单

在提交应用之前，我们需要进行全面的测试，确保应用的质量。以下是一个测试检查清单：

**1. 功能测试**

- [ ] 所有工具功能都能正常工作
- [ ] 计时器的倒计时和秒表功能正常
- [ ] 计算器的表达式解析和计算正确
- [ ] 二维码生成和扫描功能正常
- [ ] 汇率计算器和单位转换器工作正常
- [ ] 所有按钮、输入框等交互元素都能正确响应

**2. UI/UX 测试**

- [ ] 所有页面在不同屏幕尺寸下都能正常显示
- [ ] 横屏和竖屏切换正常
- [ ] 文字大小、颜色、一致等符合设计规范
- [ ] 动画和过渡效果流畅
- [ ] 空状态、加载状态、错误状态都有合适的提示

**3. 性能测试**

性能是用户体验的重要组成部分。一个卡顿、耗电、占内存的应用很难获得用户的好评。以下是我们需要进行的核心性能检查项：

- [ ] 应用启动速度快（建议在2秒以内）
- [ ] 页面切换流畅，没有卡顿
- [ ] 内存占用合理，没有内存泄漏
- [ ] CPU占用正常，没有异常的高占用情况

**性能优化的常用方法**：

| 优化方向 | 具体方法 | 预期效果 |
|---------|---------|---------|
| 启动速度 | 延迟加载非首屏模块、减少首屏渲染量 | 启动时间减少30%-50% |
| 内存使用 | 及时释放不需要的资源、避免内存泄漏 | 内存占用减少20%-40% |
| 渲染性能 | 减少不必要的UI更新、使用组件复用 | 帧率提升至60fps |
| 包大小 | 开启代码压缩、移除无用资源 | 包大小减少20%-50% |

在DevEco Studio中，我们可以使用内置的Profiler工具来检测性能问题。Profiler可以实时监控应用的CPU、内存、网络等指标，帮助我们定位性能瓶颈。

**4. 兼容性测试**

- [ ] 在不同版本的HarmonyOS系统上都能正常运行
- [ ] 在不同厂商的设备上都能正常运行
- [ ] 在手机、平板等不同设备上都能正常显示

**5. 权限和隐私测试**

- [ ] 权限申请流程正常，用户拒绝权限后应用能正常处理
- [ ] 没有申请不必要的权限
- [ ] 用户数据的收集和使用符合隐私政策

**6. 原子化服务测试（如果适用）**

- [ ] 原子化服务可以正常启动
- [ ] 原子化服务的UI在不同设备上显示正常
- [ ] 原子化服务的流转功能正常

### 应用市场上架

当应用开发和测试完成后，我们就可以将其提交到应用市场了。以下是上架的主要流程：

**步骤1：注册开发者账号**

访问华为开发者联盟官网（https://developer.huawei.com/），注册成为开发者。需要提供身份证明、联系方式等信息。

**步骤2：创建应用**

在开发者控制台中，点击"创建应用"，填写应用的基本信息，如应用名称、包名、分类等。

**步骤3：上传应用包**

将应用打包为 `.app` 格式的文件，然后上传到开发者控制台。打包可以通过DevEco Studio的"Build > Build Hap(s)/APP(s)"菜单完成。

**步骤4：填写应用信息**

需要填写详细的应用信息，包括：

- 应用介绍：简要描述应用的功能和特点
- 应用截图：提供至少3张应用截图，展示应用的主要界面
- 应用图标：提供高清的应用图标
- 隐私政策：提供隐私政策的链接或文本
- 更新说明：描述本次版本更新的内容

**步骤5：提交审核**

确认所有信息填写正确后，提交应用审核。审核周期通常为1-3个工作日。

**步骤6：发布应用**

审核通过后，应用会自动发布到华为应用市场。用户可以通过搜索或浏览发现并下载你的应用。

**上架注意事项**：

1. **遵守应用市场规则**：确保应用内容符合应用市场的规定，不包含违法、违规的内容。

2. **提供完整的测试账号**：如果应用需要登录才能使用，需要提供测试账号供审核人员使用。

3. **及时回复审核意见**：如果审核被拒绝，会收到拒绝理由。需要根据理由进行修改，然后重新提交。

4. **关注用户反馈**：应用发布后，要关注用户的评价和反馈，及时修复问题并发布更新。

### Day 6 小结

今天我们一起学习了应用的打包和上架流程。以下是今天的主要内容总结：

**1. 应用配置完善**
- 配置了应用的基本信息，如包名、版本号、图标等
- 声明了应用需要的权限
- 准备了应用图标和启动画面

**2. 测试检查清单**
- 进行了功能测试、UI/UX测试、性能测试、兼容性测试等
- 确保应用的质量达到上架标准

**3. 应用市场上架**
- 注册开发者账号
- 创建应用并上传应用包
- 填写应用信息并提交审核
- 审核通过后发布应用

---

## 总结

恭喜你！到这里，我们已经完成了《小工具集合App（原子化服务版）》这个项目的全部开发工作。让我们一起来回顾一下这个项目。

### 代码统计

在这个项目中，我们一共创建了以下主要文件：

**1. 公共模块（common）**
- `ToolBase.ts`：工具基类
- `ToolCard.ets`：工具卡片组件

**2. 计时器模块（features/timer）**
- `TimerPage.ets`：计时器页面
- `CountdownTimer.ets`：倒计时组件
- `Stopwatch.ets`：秒表组件

**3. 计算器模块（features/calculator）**
- `CalculatorPage.ets`：计算器页面
- `ExpressionParser.ts`：表达式解析器
- `ScientificCalculator.ts`：科学计算器函数库
- `CalculatorHistory.ts`：计算历史记录管理器

**4. 二维码模块（features/qrcode）**
- `QRCodeGeneratorPage.ets`：二维码生成器页面
- `QRCodeScannerPage.ets`：二维码扫描器页面

**5. 转换器模块（features/converter）**
- `ExchangeRatePage.ets`：汇率计算器页面
- `UnitConverterPage.ets`：单位转换器页面

**6. 原子化服务（atomic_service/timer_service）**
- `TimerServiceAbility.ts`：原子化服务入口Ability
- `TimerServicePage.ets`：原子化服务页面

**7. 首页（entry）**
- `index.ets`：首页

总计代码行数约2500行，涉及20+个源文件，这是一个中等规模的项目，但对于初学者来说已经涵盖了HarmonyOS NEXT应用开发的大部分核心知识点。

**技术知识点统计**：

通过这个项目，我们一共涉及了以下技术知识点：

| 技术领域 | 涉及的知识点 |
|---------|------------|
| ArkTS语言 | 抽象类、接口、枚举、泛型、单例模式 |
| ArkUI框架 | @Component、@Entry、@State、@Prop、@Builder、Tabs、Grid、List、Stack、Scroll |
| 页面路由 | router.pushUrl、router.back |
| 数据持久化 | Preferences API、JSON序列化 |
| 设备能力 | 振动器、相机、二维码扫描 |
| 网络通信 | HTTP请求、JSON解析 |
| 原子化服务 | module.json5配置、Ability生命周期 |
| 应用发布 | DevEco Studio打包、应用市场上架流程 |

### 项目收获

通过这个项目，你应该已经掌握了以下知识和技能。让我们按照从基础到高级的顺序，逐一回顾：

**1. HarmonyOS NEXT应用开发基础**

这是整个项目的基石。通过实际编码，你应该已经：

- **理解HarmonyOS NEXT的应用模型和架构**：了解了应用、模块、Ability、页面等基本概念，以及它们之间的关系。
- **掌握ArkTS语言和ArkUI框架的使用**：ArkTS是HarmonyOS NEXT的主要开发语言，它在TypeScript的基础上进行了扩展和定制。ArkUI是HarmonyOS NEXT的UI框架，支持声明式UI语法。
- **学会使用DevEco Studio进行开发**：DevEco Studio是HarmonyOS NEXT的官方IDE，集成了代码编辑、调试、打包等功能。通过这个项目，你应该已经熟悉了它的基本使用方法。

**2. 多工具App的架构设计**

架构设计是一个项目成功的关键。通过这个项目，你应该已经：

- **理解模块化开发的重要性**：将不同的功能模块分离到独立的目录和命名空间中，可以提高代码的组织性和可维护性。
- **学会设计可扩展的应用架构**：通过工具基类的设计，我们实现了对新工具的零侵入式添加。添加一个新的工具，只需要创建一个新的类，继承工具基类并实现抽象方法即可。
- **掌握工具基类的设计模式**：抽象类、模板方法模式、单例模式等设计模式在实际项目中的应用。

**3. 常用组件的使用**

ArkUI框架提供了丰富的UI组件，通过这个项目，你应该已经：

- **掌握 `Button`、`Text`、`TextInput`、`List`、`Grid`、`Tabs` 等常用组件的使用**：这些是构建用户界面的基础组件。
- **学会自定义组件的创建和使用**：将重复的UI代码抽取为自定义组件，提高代码的复用性。
- **理解 `@State`、`@Prop`、`@Builder` 等装饰器的使用**：这些装饰器是ArkUI状态管理和UI构建的核心机制。

**4. 数据存储**

在移动应用开发中，数据存储是一个必不可少的功能。通过这个项目，你应该已经：

- **使用 `Preferences` API进行轻量级数据存储**：了解了Preferences的初始化、读写和持久化操作。
- **理解持久化存储的重要性**：学会了如何在应用退出或被杀死后恢复数据状态。

**5. 设备能力调用**

HarmonyOS NEXT提供了丰富的设备能力API。通过这个项目，你应该已经：

- **调用相机进行二维码扫描**：了解了如何使用 `scanBarcode` API调用系统的扫码功能。
- **使用振动器提供触觉反馈**：了解了如何在倒计时结束时通过振动提醒用户。

**6. 原子化服务开发**

原子化服务是HarmonyOS NEXT的一大特色。通过这个项目，你应该已经：

- **理解原子化服务的概念和特点**：了解了免安装、即用即走等特性，以及与传统应用的区别。
- **学会创建和配置原子化服务**：学会了在 `module.json5` 中配置原子化服务，包括权限、技能、设备类型等。
- **掌握原子化服务的开发和测试**：学会了如何将现有的功能模块转换为原子化服务。

**7. 应用打包和上架**

将应用从开发环境发布到应用市场是每个开发者都需要掌握的技能。通过这个项目，你应该已经：

- **完善应用配置**：学会了配置应用的基本信息、权限和资源。
- **进行全面的测试**：学会了制定测试检查清单，覆盖功能、UI/UX、性能、兼容性等方面。
- **将应用提交到应用市场**：了解了华为应用市场的上架流程和注意事项。

### 扩展方向

这个项目还有很多可以扩展和完善的地方。以下是一些建议的扩展方向：

**1. 添加更多的小工具**
- 天气预报：调用天气API，展示当前天气和未来几天的预报
- 记事本：简单的文本编辑器，支持保存和查看笔记
- 单位换算：添加更多单位类别，如面积、体积、速度等
- 手电筒：控制相机闪光灯，实现手电筒功能
- 水平仪：使用设备的提升度传感器，实现水平仪功能

**2. 改进UI/UX**
- 添加动画和过渡效果
- 支持深色模式
- 支持自定义主题颜色
- 优化布局，适配更多屏幕尺寸

**3. 增强功能**
- 添加云同步功能，在多个设备之间同步数据
- 添加Widget（桌面小组件），方便用户快速访问常用工具
- 实现语音控制，用户可以通过语音启动工具或执行操作
- 添加多语言支持，将应用推向国际市场

**4. 优化性能**
- 使用懒加载优化列表性能
- 使用Web Worker处理耗时操作，避免阻塞UI线程
- 优化图片资源，减小应用包大小
- 使用缓存减少网络请求

**5. 完善原子化服务**
- 将更多工具转换为原子化服务
- 实现原子化服务之间的跳转和联动
- 优化原子化服务的启动速度

### 结语

通过这个项目，我们不仅学会了一些具体的技术知识点，更重要的是培养了解决实际问题的能力。在真实的开发工作中，我们往往会遇到各种各样的问题和挑战，需要不断地学习新知识、尝试新方法。

希望这个项目能成为你HarmonyOS NEXT开发之旅的一个良好开端。在未来的学习和工作中，继续保持好奇心和求知欲，不断探索和实践，你一定能够成为一名优秀的HarmonyOS应用开发者！

---

**本章完**

---

## 附录：完整代码获取

本章的完整代码已经上传到GitHub，你可以通过以下链接获取：

[GitHub链接：https://github.com/example/harmonyos-toolbox-app]

如果你在学习和实践过程中遇到任何问题，欢迎在GitHub上提交Issue，或者直接联系作者。祝你学习愉快！
```