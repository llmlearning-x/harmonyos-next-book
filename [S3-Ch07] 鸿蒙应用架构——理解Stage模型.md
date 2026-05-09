# 第7章 鸿蒙应用架构——理解Stage模型

> 本章学习目标：深入理解HarmonyOS的核心架构设计——Stage模型。学完本章后，你能理解应用的完整生命周期，掌握Ability的设计理念，知道如何管理应用状态和窗口。

## 7.1 为什么需要理解架构

### 7.1.1 从盖房子理解架构

想象你要盖一栋摩天大楼。如果不提前规划，直接垒砖头，会发生什么？

答案是：楼会塌。

软件开发也是一样。**架构**就是大楼的钢筋骨架，它决定了：
- 各个部分怎么组合
- 数据怎么流动
- 用户请求怎么处理

没有好的架构，就像没有骨架的高楼——代码堆在一起，看似能用，但：
- 难以维护（改一处，影响另一处）
- 难以扩展（加功能要从零开始）
- 难以测试（模块之间耦合太紧）

### 7.1.2 HarmonyOS的架构演进

HarmonyOS 3.1之前，使用的是**FA模型**（Feature Ability）：

```
FA模型
    │
    ├── Feature Ability（FA）
    │   └── 有界面，能和用户交互
    │
    └── Particle Ability（PA）
        └── 无界面，后台服务
```

**FA模型的局限**：

1. **Ability之间平等**：所有Ability都是平等的，资源管理混乱
2. **生命周期简单**：难以管理复杂场景
3. **窗口管理粗糙**：多窗口支持不好

为了解决这些问题，华为在HarmonyOS 3.1引入了**Stage模型**。

### 7.1.3 Stage模型的诞生

**Stage模型**的设计理念来自**舞台（Stage）**这个概念：

```
想象一个剧院：
    │
    ├── 舞台管理器（Stage Manager）
    │   └── 协调整个剧院的运作
    │
    ├── 窗口（WindowStage）
    │   └── 每个演出都有自己的窗口
    │
    └── 演员（Ability）
        └── 具体执行任务的Ability
```

Stage模型的核心改进：
- **Stage**：应用的主管理者，协调所有资源
- **WindowStage**：管理每个窗口的显示
- **Ability**：具体的执行单元，但不再"平等"，而是有层级关系

## 7.2 Stage模型核心概念

### 7.2.1 三个核心角色

Stage模型中有三个核心角色：

| 角色 | 作用 | 类比 |
|------|------|------|
| **Stage** | 应用的主管理器，管理所有窗口和Ability | 剧院的总经理 |
| **WindowStage** | 管理单个窗口的内容显示 | 舞台上的灯光控制 |
| **Ability** | 具体的页面或服务 | 舞台上的演员 |

**三者关系**：

```
应用启动
    │
    └── Stage被创建
            │
            ├── 管理应用的配置和资源
            │
            └── 创建WindowStage
                    │
                    └── 加载Ability
                            │
                            └── 显示具体的页面
```

### 7.2.2 Ability的两种类型

在Stage模型中，Ability分为两种：

| 类型 | 全称 | 特点 | 适用场景 |
|------|------|------|----------|
| **UIAbility** | User Ability | 有界面 | 页面应用 |
| **ExtensionAbility** | 扩展Ability | 无界面 | 后台服务、共享能力 |

**UIAbility** 又有两种启动模式：

| 模式 | 说明 | 使用场景 |
|------|------|----------|
| **singleton** | 单例，整个应用只有一个实例 | 大部分场景 |
| **multiton** | 多实例，每次启动创建新实例 | 需要多任务场景 |
| **specified** | 指定模式 | 需要精确控制实例 |

### 7.2.3 生命周期概述

每个UIAbility都有自己的生命周期：

```
┌─────────────────────────────────────────────────────────────┐
│                         生命周期状态                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   onCreate()    创建                                        │
│       │                                                      │
│       ▼                                                      │
│   onWindowStageCreate()  窗口创建                           │
│       │                                                      │
│       ▼                                                      │
│   ────────────────────────────────────  应用在前台          │
│                                                             │
│   onForeground()    进入前台                                 │
│       │                                                      │
│       ▼                                                      │
│   onBackground()    进入后台（可再次进入前台）               │
│       │                                                      │
│       ▼                                                      │
│   ────────────────────────────────────  应用在后台          │
│                                                             │
│   onWindowStageDestroy()  窗口销毁                           │
│       │                                                      │
│       ▼                                                      │
│   onDestroy()      销毁                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 7.3 应用生命周期详解

### 7.3.1 onCreate - 应用首次启动

**触发时机**：Ability首次被创建时调用

**用途**：
- 初始化应用所需的数据
- 申请系统资源
- 注册广播监听
- 加载配置文件

**示例代码**：

```typescript
// EntryAbility.ets

import UIAbility from '@ohos.app.ability.UIAbility';
import window from '@ohos.window';

export default class EntryAbility extends UIAbility {
  onCreate(want, launchParam) {
    console.info('Ability onCreate');
    
    // 1. 初始化应用数据
    this.initAppData();
    
    // 2. 申请系统资源
    this.requestSystemResource();
    
    // 3. 注册广播监听
    this.registerBroadcastReceiver();
    
    // 4. 加载配置
    this.loadConfiguration();
  }
  
  initAppData() {
    // 初始化用户数据
    console.info('初始化应用数据');
  }
  
  requestSystemResource() {
    // 申请需要的权限或资源
    console.info('申请系统资源');
  }
  
  registerBroadcastReceiver() {
    // 注册监听系统广播
    console.info('注册广播监听');
  }
  
  loadConfiguration() {
    // 加载配置文件
    console.info('加载配置');
  }
}
```

### 7.3.2 onWindowStageCreate - 窗口创建

**触发时机**：WindowStage创建时调用（每次Ability获得焦点时）

**用途**：
- 加载UI界面
- 设置页面内容
- 配置窗口属性

**示例代码**：

```typescript
import UIAbility from '@ohos.app.ability.UIAbility';
import window from '@ohos.window';

export default class EntryAbility extends UIAbility {
  onWindowStageCreate(windowStage: window.WindowStage) {
    console.info('Ability onWindowStageCreate');
    
    // 1. 设置页面内容
    windowStage.setUIContent('pages/Index', (err, data) => {
      if (err.code) {
        console.error('Failed to load content: ' + JSON.stringify(err));
        return;
      }
      console.info('Succeeded in loading content.');
    });
    
    // 2. 设置窗口属性
    this.setWindowProperties(windowStage);
    
    // 3. 监听窗口事件
    this.listenWindowEvents(windowStage);
  }
  
  setWindowProperties(windowStage: window.WindowStage) {
    // 获取窗口对象
    let windowObj = windowStage.getMainWindowSync();
    
    // 设置窗口属性
    windowObj.setWindowLayoutFullScreen(true);  // 全屏
    windowObj.setWindowKeepScreenOn(true);       // 保持亮屏
  }
  
  listenWindowEvents(windowStage: window.WindowStage) {
    // 监听窗口可见性变化
    windowStage.on('windowVisible', () => {
      console.info('Window is visible');
    });
    
    windowStage.on('windowInvisible', () => {
      console.info('Window is invisible');
    });
  }
}
```

### 7.3.3 onForeground - 进入前台

**触发时机**：Ability从后台切换到前台时

**用途**：
- 刷新页面数据
- 恢复被暂停的操作
- 更新UI状态

**示例代码**：

```typescript
onForeground(want, launchParam) {
  console.info('Ability onForeground');
  
  // 1. 刷新页面数据
  this.refreshPageData();
  
  // 2. 恢复被暂停的操作
  this.resumeOperations();
  
  // 3. 更新UI状态
  this.updateUIState();
}

refreshPageData() {
  // 从服务器获取最新数据
  console.info('刷新页面数据');
  // 实际项目中：fetchDataFromServer()
}

resumeOperations() {
  // 恢复定时器、音乐播放等
  console.info('恢复操作');
}

updateUIState() {
  // 更新界面显示状态
  console.info('更新UI状态');
}
```

### 7.3.4 onBackground - 进入后台

**触发时机**：Ability从前台切换到后台时

**用途**：
- 保存当前状态
- 暂停耗时操作
- 释放不必要的资源

**示例代码**：

```typescript
onBackground(want, launchParam) {
  console.info('Ability onBackground');
  
  // 1. 保存当前状态
  this.saveCurrentState();
  
  // 2. 暂停耗时操作
  this.pauseTimeConsumingOperations();
  
  // 3. 释放不必要的资源
  this.releaseUnnecessaryResources();
}

saveCurrentState() {
  // 保存表单数据、用户输入等
  console.info('保存当前状态');
}

pauseTimeConsumingOperations() {
  // 暂停动画、倒计时、音乐等
  console.info('暂停耗时操作');
}

releaseUnnecessaryResources() {
  // 释放不再需要的资源
  console.info('释放不必要的资源');
}
```

### 7.3.5 onWindowStageDestroy - 窗口销毁

**触发时机**：WindowStage销毁时（窗口关闭时）

**用途**：
- 保存UI状态
- 释放UI相关资源
- 停止UI更新

**示例代码**：

```typescript
onWindowStageDestroy(windowStage: window.WindowStage) {
  console.info('Ability onWindowStageDestroy');
  
  // 1. 保存UI状态
  this.saveUIState();
  
  // 2. 释放UI资源
  this.releaseUIResources();
  
  // 3. 停止监听
  this.stopListening();
}

saveUIState() {
  // 保存滚动位置、表单内容等
  console.info('保存UI状态');
}

releaseUIResources() {
  // 释放图片缓存、字体等
  console.info('释放UI资源');
}

stopListening() {
  // 停止事件监听
  console.info('停止监听');
}
```

### 7.3.6 onDestroy - 应用销毁

**触发时机**：Ability被销毁时

**用途**：
- 清理所有资源
- 取消所有监听
- 保存最终数据

**示例代码**：

```typescript
onDestroy(want, launchParam) {
  console.info('Ability onDestroy');
  
  // 1. 清理定时器
  this.clearTimers();
  
  // 2. 取消网络请求
  this.cancelNetworkRequests();
  
  // 3. 取消广播监听
  this.unregisterBroadcastReceiver();
  
  // 4. 保存最终数据
  this.saveFinalData();
  
  // 5. 释放所有资源
  this.releaseAllResources();
}

clearTimers() {
  // 清理所有setTimeout和setInterval
  console.info('清理定时器');
}

cancelNetworkRequests() {
  // 取消所有进行中的网络请求
  console.info('取消网络请求');
}

unregisterBroadcastReceiver() {
  // 取消注册的广播监听
  console.info('取消广播监听');
}

saveFinalData() {
  // 保存用户数据的最终状态
  console.info('保存最终数据');
}

releaseAllResources() {
  // 释放所有占用的资源
  console.info('释放所有资源');
}
```

## 7.4 实战：完整的Ability生命周期演示

### 7.4.1 场景设计

让我们开发一个"生命周期演示"应用，展示每个生命周期方法何时被调用：

```
┌─────────────────────────────┐
│    生命周期演示 App         │
├─────────────────────────────┤
│                             │
│   当前状态：                 │
│   ┌─────────────────────┐  │
│   │ 应用状态：运行中      │  │
│   │ 窗口状态：可见        │  │
│   │ 生命周期：Foreground │  │
│   └─────────────────────┘  │
│                             │
│   ┌─────────────────────┐  │
│   │     查看日志        │  │
│   └─────────────────────┘  │
│                             │
│   ┌─────────────────────┐  │
│   │     切换到后台       │  │
│   └─────────────────────┘  │
│                             │
│   ┌─────────────────────┐  │
│   │     模拟销毁        │  │
│   └─────────────────────┘  │
│                             │
└─────────────────────────────┘
```

### 7.4.2 EntryAbility完整代码

```typescript
// entry/src/main/ets/entryability/EntryAbility.ets

import UIAbility from '@ohos.app.ability.UIAbility';
import window from '@ohos.window';
import hilog from '@ohos.hilog';

// 日志配置
const DOMAIN = 0x0001;
const TAG = 'LifecycleDemo';

// 存储生命周期日志
let lifecycleLogs: string[] = [];

export default class EntryAbility extends UIAbility {
  storage: LocalStorage | null = null;

  // ==================== 生命周期方法 ====================

  onCreate(want, launchParam) {
    hilog.info(DOMAIN, TAG, 'onCreate called');
    this.addLog('onCreate - 应用创建');
    
    // 初始化本地存储
    this.storage = new LocalStorage();
    this.storage.setOrCreate('appState', 'Created');
  }

  onWindowStageCreate(windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'onWindowStageCreate called');
    this.addLog('onWindowStageCreate - 窗口创建');
    
    // 更新状态
    if (this.storage) {
      this.storage.setOrCreate('windowState', 'Created');
      this.storage.setOrCreate('appState', 'Window Created');
    }
    
    // 设置页面内容
    windowStage.setUIContent('pages/LifecycleDemo', (err) => {
      if (err.code) {
        hilog.error(DOMAIN, TAG, 'Failed to set UIContent: ' + JSON.stringify(err));
        return;
      }
      hilog.info(DOMAIN, TAG, 'Succeeded in setting UIContent.');
    });
    
    // 设置全屏
    try {
      let windowObj = windowStage.getMainWindowSync();
      windowObj.setWindowLayoutFullScreen(true);
    } catch (exception) {
      hilog.error(DOMAIN, TAG, 'Failed to set full screen: ' + JSON.stringify(exception));
    }
  }

  onForeground(want, launchParam) {
    hilog.info(DOMAIN, TAG, 'onForeground called');
    this.addLog('onForeground - 进入前台');
    
    if (this.storage) {
      this.storage.setOrCreate('windowState', 'Visible');
      this.storage.setOrCreate('appState', 'Foreground');
    }
  }

  onBackground(want, launchParam) {
    hilog.info(DOMAIN, TAG, 'onBackground called');
    this.addLog('onBackground - 进入后台');
    
    if (this.storage) {
      this.storage.setOrCreate('windowState', 'Invisible');
      this.storage.setOrCreate('appState', 'Background');
    }
  }

  onWindowStageDestroy(windowStage: window.WindowStage) {
    hilog.info(DOMAIN, TAG, 'onWindowStageDestroy called');
    this.addLog('onWindowStageDestroy - 窗口销毁');
    
    if (this.storage) {
      this.storage.setOrCreate('windowState', 'Destroyed');
      this.storage.setOrCreate('appState', 'Window Destroyed');
    }
  }

  onDestroy(want, launchParam) {
    hilog.info(DOMAIN, TAG, 'onDestroy called');
    this.addLog('onDestroy - 应用销毁');
    
    // 清理资源
    this.clearResources();
  }

  // ==================== 辅助方法 ====================

  addLog(message: string) {
    // 添加带时间戳的日志
    const now = new Date();
    const timestamp = `${now.getHours()}:${now.getMinutes()}:${now.getSeconds()}`;
    const log = `[${timestamp}] ${message}`;
    
    lifecycleLogs.unshift(log);  // 最新日志在前面
    
    // 只保留最近20条
    if (lifecycleLogs.length > 20) {
      lifecycleLogs.pop();
    }
    
    hilog.info(DOMAIN, TAG, log);
    console.info(log);
  }

  clearResources() {
    // 清理定时器
    // 取消网络请求
    // 释放资源
    lifecycleLogs = [];
  }

  // ==================== 静态方法（供页面调用） ====================

  static getLifecycleLogs(): string[] {
    return lifecycleLogs;
  }

  static clearLogs(): void {
    lifecycleLogs = [];
  }
}
```

### 7.4.3 页面代码

```typescript
// entry/src/main/ets/pages/LifecycleDemo.ets

import hilog from '@ohos.hilog';
import AbilityConstant from '@ohos.app.ability.AbilityConstant';

const DOMAIN = 0x0001;
const TAG = 'LifecycleDemo';

@Entry
@Component
struct LifecycleDemo {
  @State logs: string[] = [];
  @State appState: string = '未知';
  @State windowState: string = '未知';
  
  // 定时器，用于刷新日志显示
  private timerId: number = -1;

  aboutToAppear() {
    hilog.info(DOMAIN, TAG, 'Page aboutToAppear');
    
    // 启动定时器，每秒刷新日志
    this.timerId = setInterval(() => {
      this.refreshLogs();
    }, 1000);
    
    this.refreshLogs();
  }

  aboutToDisappear() {
    hilog.info(DOMAIN, TAG, 'Page aboutToDisappear');
    
    // 停止定时器
    if (this.timerId !== -1) {
      clearInterval(this.timerId);
      this.timerId = -1;
    }
  }

  refreshLogs() {
    // 实际项目中从Ability获取日志
    // 这里简化处理
    this.logs = [];
    hilog.info(DOMAIN, TAG, 'Refreshing logs...');
  }

  onPageShow() {
    hilog.info(DOMAIN, TAG, 'Page onPageShow');
    this.refreshLogs();
  }

  onPageHide() {
    hilog.info(DOMAIN, TAG, 'Page onPageHide');
  }

  build() {
    Column() {
      // 标题
      Text('生命周期演示 App')
        .fontSize(24)
        .fontWeight(FontWeight.Bold)
        .margin({ top: 20, bottom: 20 })

      // 状态显示卡片
      Column() {
        Text('当前状态')
          .fontSize(16)
          .fontColor('#666666')
          .margin({ bottom: 10 })

        Row() {
          Column() {
            Text('应用状态')
              .fontSize(12)
              .fontColor('#999999')
            Text(this.appState)
              .fontSize(14)
              .fontWeight(FontWeight.Medium)
          }
          .layoutWeight(1)

          Column() {
            Text('窗口状态')
              .fontSize(12)
              .fontColor('#999999')
            Text(this.windowState)
              .fontSize(14)
              .fontWeight(FontWeight.Medium)
          }
          .layoutWeight(1)
        }
        .width('100%')
      }
      .width('90%')
      .padding(15)
      .backgroundColor('#F5F5F5')
      .borderRadius(10)
      .margin({ bottom: 20 })

      // 日志区域
      Column() {
        Row() {
          Text('生命周期日志')
            .fontSize(16)
            .fontWeight(FontWeight.Medium)
          
          Blank()
          
          Button('清空')
            .fontSize(12)
            .height(28)
            .onClick(() => {
              this.logs = [];
            })
        }
        .width('90%')
        .margin({ bottom: 10 })

        Scroll() {
          Column() {
            ForEach(this.logs, (log: string) => {
              Text(log)
                .fontSize(12)
                .fontFamily('monospace')
                .width('100%')
                .padding({ top: 5, bottom: 5 })
            })
          }
          .width('100%')
        }
        .width('90%')
        .height(150)
        .backgroundColor('#1A1A1A')
        .borderRadius(8)
      }
      .width('90%')
      .margin({ bottom: 20 })

      // 操作按钮
      Column({ space: 10 }) {
        Button('查看日志')
          .width('80%')
          .height(45)
          .onClick(() => {
            hilog.info(DOMAIN, TAG, '查看日志按钮点击');
          })

        Button('切换到后台')
          .width('80%')
          .height(45)
          .backgroundColor('#007AFF')
          .onClick(() => {
            hilog.info(DOMAIN, TAG, '模拟切换到后台');
            // 实际使用terminateSelf()会关闭应用
            // 这里仅做演示
          })

        Button('模拟销毁')
          .width('80%')
          .height(45)
          .backgroundColor('#FF3B30')
          .onClick(() => {
            hilog.info(DOMAIN, TAG, '模拟销毁应用');
            // 实际使用context.terminateSelf()会关闭应用
          })
      }
      .width('100%')
    }
    .width('100%')
    .height('100%')
    .padding(10)
  }
}
```

## 7.5 WindowStage窗口管理

### 7.5.1 WindowStage是什么

**WindowStage**是HarmonyOS中的窗口管理器。每个UIAbility都有一个WindowStage来管理它的窗口。

**WindowStage的核心职责**：

| 职责 | 说明 |
|------|------|
| 设置内容 | 加载并显示UI页面 |
| 窗口属性 | 设置窗口大小、全屏、方向等 |
| 窗口事件 | 监听窗口显示/隐藏、获得/失去焦点等 |
| 子窗口 | 创建子窗口（如弹窗、悬浮窗） |

### 7.5.2 常用窗口操作

**设置全屏模式**：

```typescript
onWindowStageCreate(windowStage: window.WindowStage) {
  // 获取主窗口
  let windowObj = await window.getLastMainWindow(this.context);
  
  // 设置全屏
  await windowObj.setWindowLayoutFullScreen(true);
  
  // 设置状态栏可见性
  await windowObj.setWindowSystemBarEnable(['status', 'navigation']);
}
```

**设置窗口方向**：

```typescript
// 锁定为竖屏
await windowObj.setPreferredOrientation(window.Orientation.PORTRAIT);

// 锁定为横屏
await windowObj.setPreferredOrientation(window.Orientation.LANDSCAPE);

// 跟随系统
await windowObj.setPreferredOrientation(window.Orientation.AUTO);
```

**获取安全区域**：

```typescript
// 获取安全区域（避开刘海屏等）
let avoidArea = await windowObj.getWindowAvoidArea(window.AvoidAreaType.TYPE_SYSTEM);

// 顶部安全区高度
let topHeight = avoidArea.topRect.height;

// 底部安全区高度
let bottomHeight = avoidArea.bottomRect.height;
```

### 7.5.3 子窗口管理

子窗口用于创建弹窗、悬浮窗等：

```typescript
// 创建子窗口
async createSubWindow(windowStage: window.WindowStage) {
  // 创建子窗口
  let subWindow = await windowStage.createSubWindow('mySubWindow');
  
  // 设置子窗口内容
  await subWindow.setUIContent('pages/SubWindowPage');
  
  // 设置子窗口大小
  await subWindow.resize(300, 400);
  
  // 设置子窗口位置
  await subWindow.setWindowLocation(100, 200);
  
  // 显示子窗口
  await subWindow.showWindow();
  
  // 关闭子窗口
  // await subWindow.destroyWindow();
}
```

## 7.6 Ability之间的跳转与传参

### 7.6.1 启动另一个Ability

使用**want**对象来启动另一个Ability：

```typescript
// 启动同应用内的另一个Ability
startAbility() {
  let context = this.getContext();
  
  // 1. 定义启动参数
  let want = {
    deviceId: '',  // 空字符串表示本设备
    bundleName: 'com.example.myapp',
    abilityName: 'TargetAbility',  // 目标Ability名称
    parameters: {  // 传递给目标的数据
      message: 'Hello from source!'
    }
  };
  
  // 2. 启动Ability
  context.startAbility(want)
    .then(() => {
      console.info('启动成功');
    })
    .catch((err) => {
      console.error('启动失败: ' + JSON.stringify(err));
    });
}
```

### 7.6.2 接收传入的参数

在目标Ability中接收参数：

```typescript
// 目标Ability - TargetAbility.ets

import UIAbility from '@ohos.app.ability.UIAbility';

export default class TargetAbility extends UIAbility {
  onCreate(want, launchParam) {
    // 获取传入的参数
    let message = want.parameters?.message;
    console.info('收到的消息: ' + message);
    
    // 保存参数供后续使用
    this.saveIncomingData(message);
  }
  
  onWindowStageCreate(windowStage: window.WindowStage) {
    // 可以将参数传递给页面
    const storage = new LocalStorage();
    storage.setOrCreate('incomingMessage', want.parameters?.message);
    
    windowStage.setUIContent('pages/TargetPage', storage);
  }
  
  saveIncomingData(message: string) {
    // 处理接收到的数据
  }
}
```

### 7.6.3 带返回值的跳转

如果需要从目标Ability获取返回值：

```typescript
// 源Ability - SourceAbility.ets

import ability from '@ohos.app.ability.UIAbility';
import StartOptions from '@ohos.app.ability.StartOptions';

// 启动并获取结果
async startAbilityForResult() {
  let context = this.getContext();
  
  let want = {
    deviceId: '',
    bundleName: 'com.example.myapp',
    abilityName: 'PickerAbility'
  };
  
  let options: StartOptions = {
    // 可以传递请求码，用于区分不同的返回
  };
  
  // 启动并等待结果
  try {
    let result = await context.startAbilityForResult(want, options);
    
    if (result.resultCode === 0) {
      // 成功返回
      let returnData = result.want?.parameters?.selectedItem;
      console.info('选择的结果: ' + returnData);
    } else {
      // 用户取消或其他错误
      console.info('选择被取消');
    }
  } catch (err) {
    console.error('启动失败: ' + JSON.stringify(err));
  }
}
```

在目标Ability中返回结果：

```typescript
// 目标Ability - PickerAbility.ets

import UIAbility from '@ohos.app.ability.UIAbility';
import common from '@ohos.app.ability.common';

export default class PickerAbility extends UIAbility {
  // 用户选择完成后的回调
  onUserSelected(selectedItem: string) {
    // 准备返回数据
    let result = {
      code: 0,
      data: {
        selectedItem: selectedItem
      }
    };
    
    // 终止自己并返回结果
    let context = this.context as common.UIAbilityContext;
    context.terminateSelfWithResult({
      resultCode: 0,
      want: {
        parameters: result.data
      }
    });
  }
  
  // 用户取消的回调
  onUserCancel() {
    let context = this.context as common.UIAbilityContext;
    context.terminateSelfWithResult({
      resultCode: -1
    });
  }
}
```

## 7.7 模块配置详解

### 7.7.1 module.json5配置

module.json5是模块的配置文件：

```json
{
  "module": {
    "name": "entry",
    "type": "entry",
    
    "srcDir": "./ets",
    "description": "$string:module_desc",
    
    "mainElement": "EntryAbility",
    
    "abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "description": "$string:EntryAbility_desc",
        "icon": "$media:icon",
        "label": "$string:EntryAbility_label",
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        
        "exported": true,
        "continuable": true,
        
        "window": {
          "designWidth": 720,
          "autoDesignWidth": false
        },
        
        "skills": [
          {
            "entities": ["entity.system.home"],
            "actions": ["action.system.home"]
          }
        ]
      }
    ],
    
    "distroFilter": {
      "displayName": "$string:DistroFilter_display_name",
      "networkCapable": {
        "param": "networkCapable",
        "constraint": "true"
      },
      "screenShape": {
        "param": "screenShape",
        "constraint": "circle,rect"
      },
      "screenWindow": {
        "param": "screenWindow",
        "constraint": "2k,4k,720p,1080p"
      },
      "sysCap": {
        "param": "sysCap",
        "constraint": "sysCap.huawei.permission.HARMONYOS"
      },
      "deviceType": {
        "param": "deviceType",
        "constraint": "phone,tablet"
      }
    }
  }
}
```

### 7.7.2 配置项详解

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `name` | 模块名称 | "entry" |
| `type` | 模块类型 | "entry"（入口模块） |
| `mainElement` | 主Ability | "EntryAbility" |
| `srcEntry` | 源代码入口 | "./ets/entryability/EntryAbility.ets" |
| `exported` | 是否可被其他应用调用 | true/false |
| `window.designWidth` | 设计宽度 | 720 |
| `skills` | 技能配置 | 支持的Intent等 |

### 7.7.3 app.json5配置

app.json5是应用级别的配置：

```json
{
  "app": {
    "bundleName": "com.example.myapp",
    "vendor": "example",
    "versionCode": 1000000,
    "versionName": "1.0.0",
    "icon": "$media:app_icon",
    "label": "$string:app_name",
    "description": "$string:app_description",
    
    "actions": [
      {
        "name": "entry",
        "visible": true,
        "linkType": "DeepLink"
      }
    ],
    
    "defPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:permission_internet_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "inuse"
        }
      }
    ]
  }
}
```

## 7.8 应用上下文Context

### 7.8.1 什么是Context

**Context（上下文）**是应用运行时的环境信息，提供了访问应用资源和能力的方法。

**Context的继承关系**：

```
基类 Context
    │
    ├── ApplicationContext（应用级别）
    │   └── 整个应用共享
    │
    ├── AbilityStageContext（AbilityStage级别）
    │   └── 每个AbilityStage一份
    │
    └── UIAbilityContext（Ability级别）
        └── 每个Ability一份
```

### 7.8.2 获取Context

```typescript
// 在UIAbility中获取
export default class MyAbility extends UIAbility {
  onCreate(want, launchParam) {
    // 直接使用this.context
    let abilityContext = this.context;
    
    // 获取应用上下文
    let appContext = this.context.getApplicationContext();
  }
}

// 在页面组件中获取
import common from '@ohos.app.ability.common';

@Entry
@Component
struct MyPage {
  private context = getContext(this) as common.UIAbilityContext;
  
  someMethod() {
    let abilityContext = this.context;
  }
}
```

### 7.8.3 Context常用能力

**获取应用信息**：

```typescript
// 获取应用ID
let appId = context.applicationInfo.appId;

// 获取应用名称
let appName = context.applicationInfo.name;

// 获取版本号
let versionCode = context.applicationInfo.versionCode;
let versionName = context.applicationInfo.versionName;
```

**获取资源**：

```typescript
// 获取资源管理器
let resourceManager = context.resourceManager;

// 读取字符串
let appName = resourceManager.getStringValue($r('app.string.app_name').id);

// 读取图片
let pixelMap = resourceManager.getMediaBase64($r('app.media.icon').id);
```

**获取缓存目录**：

```typescript
// 获取临时文件目录（可被系统清理）
let tempDir = context.cacheDir;

// 获取文件目录（持久化存储）
let filesDir = context.filesDir;

// 获取数据库目录
let databaseDir = context.databaseDir;

// 获取偏好文件目录
let preferencesDir = context.preferencesDir;
```

## 7.9 分布式能力入门

### 7.9.1 什么是分布式能力

HarmonyOS的核心特色是**分布式能力**，让不同设备可以协同工作：

**分布式数据管理**：

```typescript
// 使用分布式数据对象
import distributedDataObject from '@ohos.data.distributedDataObject';

// 创建分布式对象
let student = distributedDataObject.createDistributedObject({
  name: '张三',
  age: 18,
  score: 95
});

// 同步到其他设备
student.setSessionId(sessionId);

// 监听数据变化
student.on('change', (changedData) => {
  console.info('数据变化: ' + JSON.stringify(changedData));
});
```

**分布式任务调度**：

```typescript
// 在设备A上启动设备B的应用
import wantConstant from '@ohos.want.constant';

let want = {
  deviceId: 'target_device_id',  // 目标设备ID
  bundleName: 'com.example.myapp',
  abilityName: 'TargetAbility'
};

// 启动远程Ability
context.startAbility(want)
  .then(() => {
    console.info('远程启动成功');
  })
  .catch((err) => {
    console.error('远程启动失败: ' + JSON.stringify(err));
  });
```

### 7.9.2 设备发现与选择

```typescript
// 导入设备管理模块
import deviceManager from '@ohos.distributedHardware.deviceManager';

// 获取设备管理器
let dmInstance = deviceManager.createDeviceManager('com.example.myapp');

// 获取本地设备信息
let localDeviceInfo = dmInstance.getLocalDeviceInfo();
console.info('本地设备ID: ' + localDeviceInfo.deviceId);
console.info('本地设备类型: ' + localDeviceInfo.deviceType);

// 获取同一网段内的设备列表
let deviceList = dmInstance.getTrustedDeviceList();
deviceList.forEach(device => {
  console.info('设备ID: ' + device.deviceId);
  console.info('设备名称: ' + device.deviceName);
  console.info('设备类型: ' + device.deviceType);
});
```

## 7.10 本章小结

本章我们深入理解了HarmonyOS的Stage模型架构：

**核心概念**：

| 概念 | 说明 |
|------|------|
| Stage模型 | HarmonyOS的核心应用架构，替代了旧的FA模型 |
| Stage | 应用的主管理器，协调所有资源 |
| WindowStage | 管理单个窗口的显示和交互 |
| UIAbility | 有界面的Ability，用于页面展示 |
| ExtensionAbility | 无界面的扩展Ability，用于后台服务 |

**生命周期**：

| 阶段 | 方法 | 用途 |
|------|------|------|
| 创建 | onCreate | 初始化资源、注册监听 |
| 窗口创建 | onWindowStageCreate | 加载UI、设置窗口属性 |
| 进入前台 | onForeground | 刷新数据、恢复操作 |
| 进入后台 | onBackground | 保存状态、暂停操作 |
| 窗口销毁 | onWindowStageDestroy | 保存UI状态、释放UI资源 |
| 销毁 | onDestroy | 清理所有资源 |

**关键技能**：

- Ability之间的跳转与参数传递
- module.json5和app.json5配置
- Context上下文的使用
- 分布式能力入门

**实战技能**：

- 开发了完整的生命周期演示应用
- 掌握了WindowStage窗口管理
- 学会了Ability间跳转与数据传递

下一章，我们将学习如何搭建HarmonyOS开发环境，手把手配置开发工具，确保你能顺利开始真正的开发工作。准备好了吗？
