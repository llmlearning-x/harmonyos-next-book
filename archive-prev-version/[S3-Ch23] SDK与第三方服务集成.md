# 第二十三章：HarmonyOS SDK 与第三方服务集成

> **本章导读**：一款优秀的 App 很少从零开发所有功能——地图、推送、支付、统计等能力，往往需要借助第三方服务。HarmonyOS NEXT 提供了丰富的 SDK 支持，让你能轻松集成这些服务。本章我们将学习如何将第三方服务集成到你的应用中，实现"站在巨人肩膀上"的快速开发。

---

## 23.1 SDK 集成概述

### 23.1.1 什么是 SDK？

**SDK**（Software Development Kit）是一套开发工具包，包含代码库、文档、示例和工具，帮助开发者快速实现特定功能：

```
SDK 集成示意图

┌──────────────────────────────────────────────────────────────────┐
│                      你的 App                                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    业务逻辑层                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │  │
│  │  │  地图    │  │  推送    │  │  支付    │  │  统计    │  │  │
│  │  │  功能    │  │  功能    │  │  功能    │  │  功能    │  │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  │  │
│  └───────┼─────────────┼─────────────┼─────────────┼──────────┘  │
│          │             │             │             │             │
│  ┌───────▼─────────────▼─────────────▼─────────────▼──────────┐  │
│  │                    SDK 层（第三方）                          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │  │
│  │  │ 地图 SDK │  │ 推送 SDK │  │ 支付 SDK │  │ 统计 SDK │  │  │
│  │  │ (高德/百度)│  │ (华为/极光)│  │ (支付宝/微信)│  │ (友盟/Flurry)│  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    基础能力层                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │  │
│  │  │ 网络请求 │  │  存储    │  │  安全    │              │  │
│  │  └──────────┘  └──────────┘  └──────────┘              │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.1.2 SDK 集成流程

```
SDK 集成标准流程

1. 注册账号
   └── 在第三方平台注册开发者账号
   └── 申请应用，获取 AppKey/AppID

2. 添加依赖
   └── 在 build.gradle 中添加 SDK 依赖
   └── 配置 Maven 仓库（如需要）

3. 配置权限
   └── 在 module.json5 中声明所需权限
   └── 部分 SDK 需要在开发者平台配置

4. 初始化 SDK
   └── 在 EntryAbility 中初始化
   └── 配置 AppID/AppKey 等参数

5. 调用 SDK API
   └── 按文档调用相应功能
   └── 处理回调结果

6. 测试与发布
   └── 调试模式验证功能
   └── 发布前检查配置
```

### 23.1.3 常见 SDK 类型

| SDK 类型 | 常见服务 | 用途 |
|----------|----------|------|
| **地图定位** | 高德地图、百度地图 | 地图展示、定位、导航 |
| **推送服务** | 华为推送、极光推送 | 消息推送、通知 |
| **支付服务** | 支付宝、微信支付 | 应用内支付 |
| **统计分析** | 友盟统计、Flurry | 用户行为分析 |
| **广告服务** | 穿山甲、优量汇 | 应用变现 |
| **即时通讯** | 环信、腾讯 IM | 聊天功能 |
| **短信服务** | 阿里云短信、腾讯云短信 | 验证码发送 |
| **人脸识别** | 旷视、商汤 | 身份认证 |

---

## 23.2 地图与定位服务

### 23.2.1 地图 SDK 概述

地图是很多应用的核心功能，HarmonyOS NEXT 支持集成多家地图服务：

```
主流地图服务对比

┌─────────────┬─────────────────────────────────────────────────────┐
│   地图服务   │                    特点                            │
├─────────────┼─────────────────────────────────────────────────────┤
│             │                                                     │
│   高德地图   │  • 国内数据精准                                      │
│   (AMap)    │  • SDK 完善，支持 HarmonyOS                         │
│             │  • 有免费配额                                        │
│             │                                                     │
│   百度地图   │  • 国内地图数据全面                                  │
│   (BaiduMap)│  • 适合需要本地化特色的场景                          │
│             │  • SDK 稍复杂                                       │
│             │                                                     │
│   华为地图   │  • 华为设备原生支持                                  │
│   (HMS Map) │  • 性能优秀                                         │
│             │  • 与 HMS 生态深度集成                              │
│             │                                                     │
└─────────────┴─────────────────────────────────────────────────────┘
```

### 23.2.2 高德地图集成

**步骤一：注册高德开放平台账号**

1. 访问 [高德开放平台](https://lbs.amap.com/)
2. 注册并登录开发者账号
3. 创建应用，获取 **Web API Key** 和 **Android Key**

**步骤二：添加依赖**

```groovy
// entry/build.gradle
dependencies {
    // 高德地图 SDK
    implementation 'com.amap.api:location:6.9.0'
    implementation 'com.amap.api:maps:3.3.0'
    
    // 或者使用 Maven 仓库
    // implementation 'com.amap.api:map2d:6.5.0'
}
```

**步骤三：配置权限**

```json5
{
  "module": {
    "requestPermissions": [
      // 位置权限
      {
        "name": "ohos.permission.LOCATION",
        "reason": "$string:location_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "inuse"
        }
      },
      // 网络权限
      {
        "name": "ohos.permission.INTERNET"
      },
      // 读取存储权限（用于缓存地图瓦片）
      {
        "name": "ohos.permission.READ_MEDIA_LOCATION"
      }
    ]
  }
}
```

**步骤四：初始化地图**

```typescript
// 地图服务管理器
import AMapLocation from '@ohos.AMapLocation'

class MapServiceManager {
  private aMapLocationClient: AMapLocation.LocationClient | null = null
  private mapController: mapv2.MapComponentController | null = null

  // 初始化定位服务
  async initLocationService(context: Context): Promise<void> {
    // 创建定位客户端
    const locationOption = new AMapLocation.LocationOption()
    locationOption.locationType = AMapLocation.LocationType.BDGSYS  // 使用高德定位
    locationOption.isNeedAddress = true  // 需要地址信息
    locationOption.interval = 2000  // 定位间隔（毫秒）

    this.aMapLocationClient = new AMapLocation.LocationClient(context)
    this.aMapLocationClient.setLocationOption(locationOption)

    // 设置定位回调
    this.aMapLocationClient.on('locationChange', (location) => {
      if (location.code === AMapLocation.AMapExceptionCode.LOCATION_SUCCESS) {
        console.log(`定位成功: ${location.longitude}, ${location.latitude}`)
        console.log(`地址: ${location.province}${location.city}${location.district}`)

        // 更新地图中心
        if (this.mapController) {
          const position = new mapv2.LatLng(location.latitude, location.longitude)
          this.mapController.setCenter(position)
        }
      } else {
        console.error(`定位失败: ${location.code}`)
      }
    })
  }

  // 开始定位
  startLocation(): void {
    this.aMapLocationClient?.start()
  }

  // 停止定位
  stopLocation(): void {
    this.aMapLocationClient?.stop()
  }

  // 销毁定位服务
  destroy(): void {
    this.aMapLocationClient?.destroy()
  }
}
```

### 23.2.3 地图组件使用

```typescript
// 地图页面组件
import mapv2 from '@ohos.map'

@Entry
@Component
struct MapPage {
  private mapController: mapv2.MapComponentController | null = null
  private mapService = new MapServiceManager()
  
  @State currentLocation: string = '正在获取位置...'
  @State markers: MarkerData[] = []

  aboutToAppear() {
    // 初始化定位服务
    this.mapService.initLocationService(getContext(this))
  }

  build() {
    Stack() {
      // 地图组件
      MapView({
        mapOptions: {
          // 地图中心点（北京天安门）
          center: new mapv2.LatLng(39.908823, 116.397470),
          zoom: 15,
          tilt: 0,
          bearing: 0
        },
        onMapReady: (controller) => {
          // 地图加载完成
          this.mapController = controller
          console.log('地图加载完成')
          
          // 添加默认标记
          this.addDefaultMarkers()
        }
      })
      .width('100%')
      .height('100%')

      // 顶部信息栏
      Column() {
        Text(this.currentLocation)
          .fontSize(14)
          .fontColor('#333333')
          .padding(12)
          .backgroundColor('#FFFFFF')
          .borderRadius(8)
      }
      .width('90%')
      .position({ x: '5%', y: 60 })
      .alignItems(HorizontalAlign.Start)

      // 底部操作栏
      Column() {
        Row() {
          Button('定位')
            .type(ButtonType.Normal)
            .width(100)
            .height(40)
            .borderRadius(20)
            .backgroundColor('#4A90D9')
            .onClick(() => {
              this.mapService.startLocation()
            })

          Button('标记')
            .type(ButtonType.Normal)
            .width(100)
            .height(40)
            .borderRadius(20)
            .backgroundColor('#67C23A')
            .margin({ left: 20 })
            .onClick(() => {
              this.addCurrentMarker()
            })
        }
      }
      .width('90%')
      .padding(20)
      .position({ x: '5%', y: '85%' })
    }
  }

  // 添加默认标记
  addDefaultMarkers() {
    if (!this.mapController) return

    // 标记点数据
    const points = [
      { name: '天安门', lat: 39.908823, lng: 116.397470 },
      { name: '故宫', lat: 39.916327, lng: 116.397154 },
      { name: '王府井', lat: 39.914269, lng: 116.410102 }
    ]

    points.forEach((point) => {
      this.addMarker(point.name, point.lat, point.lng)
    })
  }

  // 添加标记
  addMarker(name: string, lat: number, lng: number) {
    if (!this.mapController) return

    const marker: mapv2.MapMarker = {
      position: new mapv2.LatLng(lat, lng),
      title: name,
      snippet: '点击查看详情',
      icon: 'marker.png',  // 自定义图标（需要放在 resources 下）
      clickable: true
    }

    this.mapController.addMarker(marker)
    console.log(`已添加标记: ${name}`)
  }

  // 添加当前位置标记
  async addCurrentMarker() {
    // 获取当前位置（简化实现）
    const location = await this.getCurrentLocation()

    if (location) {
      this.addMarker('当前位置', location.latitude, location.longitude)
      promptAction.showToast({ message: '已添加位置标记' })
    }
  }

  // 获取当前位置
  async getCurrentLocation(): Promise<{ latitude: number; longitude: number } | null> {
    return new Promise((resolve) => {
      this.mapService.startLocation()
      // 实际应该等待定位完成
      setTimeout(() => {
        resolve({ latitude: 39.908823, longitude: 116.397470 })
      }, 2000)
    })
  }
}

// 标记点接口
interface MarkerData {
  name: string
  latitude: number
  longitude: number
  description?: string
}
```

### 23.2.4 地图实战：附近商家

```typescript
// 附近商家地图页面
import geoLocationManager from '@ohos.geoLocationManager'

@Entry
@Component
struct NearbyShopsPage {
  @State shops: Shop[] = []
  @State currentLocation: { lat: number; lng: number } = { lat: 39.908823, lng: 116.397470 }
  @State selectedShop: Shop | null = null

  aboutToAppear() {
    this.getCurrentLocation()
  }

  // 获取当前位置
  async getCurrentLocation() {
    try {
      // 请求位置权限
      const locationRequest: geoLocationManager.LocationRequest = {
        priority: geoLocationManager.LocationPriority.LOCATION_PRIORITY_ACCURACY,
        scenario: geoLocationManager.LocationScenario.UNSET,
        timeInterval: 0,
        distanceInterval: 0,
        maxAccuracy: 0
      }

      const result = await geoLocationManager.getCurrentLocation(locationRequest)
      this.currentLocation = {
        lat: result.latitude,
        lng: result.longitude
      }

      // 加载附近商家
      await this.loadNearbyShops()
    } catch (err) {
      console.error('获取位置失败:', err)
    }
  }

  // 加载附近商家
  async loadNearbyShops() {
    // 模拟商家数据（实际应该调用 API）
    this.shops = [
      { id: '1', name: '星巴克咖啡', type: '咖啡厅', rating: 4.5, distance: 0.3, lat: 39.909, lng: 116.398 },
      { id: '2', name: '麦当劳', type: '快餐', rating: 4.2, distance: 0.5, lat: 39.907, lng: 116.396 },
      { id: '3', name: '711便利店', type: '便利店', rating: 4.0, distance: 0.2, lat: 39.909, lng: 116.399 },
      { id: '4', name: '工商银行', type: '银行', rating: 4.3, distance: 0.4, lat: 39.906, lng: 116.397 },
      { id: '5', name: '屈臣氏', type: '超市', rating: 4.1, distance: 0.6, lat: 39.910, lng: 116.395 }
    ]
  }

  // 计算距离
  calculateDistance(lat1: number, lng1: number, lat2: number, lng2: number): string {
    // 简化计算，实际应该使用 Haversine 公式
    const dx = (lng2 - lng1) * 111000 * Math.cos((lat1 + lat2) / 2 * Math.PI / 180)
    const dy = (lat2 - lat1) * 111000
    const distance = Math.sqrt(dx * dx + dy * dy)
    return distance < 1000 ? `${Math.round(distance)}m` : `${(distance / 1000).toFixed(1)}km`
  }

  build() {
    Stack() {
      // 地图
      this.MapView()

      // 商家列表
      Column() {
        Text('附近商家')
          .fontSize(18)
          .fontWeight(FontWeight.Bold)
          .width('100%')
          .padding(16)

        List() {
          ForEach(this.shops, (shop) => {
            ListItem() {
              ShopCard({
                shop: shop,
                isSelected: this.selectedShop?.id === shop.id,
                onSelect: () => {
                  this.selectedShop = shop
                  // 移动地图到选中商家
                  this.panToShop(shop)
                }
              })
            }
            .padding({ bottom: 10 })
          })
        }
        .width('100%')
        .layoutWeight(1)
      }
      .width('100%')
      .height('40%')
      .backgroundColor('#FFFFFF')
      .borderRadius({ topLeft: 20, topRight: 20 })
      .position({ x: 0, y: '60%' })
    }
  }

  @Builder
  MapView() {
    Column() {
      // 地图组件
      MapView({
        mapOptions: {
          center: new mapv2.LatLng(this.currentLocation.lat, this.currentLocation.lng),
          zoom: 15
        }
      })
      .width('100%')
      .height('100%')

      // 当前位置按钮
      Button()
        .width(48)
        .height(48)
        .borderRadius(24)
        .backgroundColor('#FFFFFF')
        .position({ x: '85%', y: '70%' })
        .onClick(() => {
          this.getCurrentLocation()
        })
    }
  }

  // 移动地图到商家位置
  panToShop(shop: Shop) {
    console.log(`移动地图到: ${shop.name}`)
    // 调用地图控制器的 panTo 方法
  }
}

// 商家卡片组件
@Component
struct ShopCard {
  @ObjectLink shop: Shop
  @Prop isSelected: boolean
  onSelect: () => void

  build() {
    Row() {
      // 商家图标
      Column() {
        Text(this.getShopEmoji())
          .fontSize(32)
      }
      .width(60)
      .height(60)
      .backgroundColor('#F5F6F7')
      .borderRadius(12)
      .justifyContent(FlexAlign.Center)

      // 商家信息
      Column() {
        Text(this.shop.name)
          .fontSize(16)
          .fontWeight(FontWeight.Medium)

        Text(this.shop.type)
          .fontSize(12)
          .fontColor('#999999')
          .margin({ top: 4 })

        Row() {
          Text(`评分 ${this.shop.rating}`)
            .fontSize(12)
            .fontColor('#FF9800')

          Text(` · ${this.shop.distance}km`)
            .fontSize(12)
            .fontColor('#999999')
            .margin({ left: 8 })
        }
        .margin({ top: 4 })
      }
      .layoutWeight(1)
      .padding({ left: 12 })
      .alignItems(HorizontalAlign.Start)

      // 导航按钮
      Button('导航')
        .type(ButtonType.Normal)
        .width(60)
        .height(32)
        .borderRadius(16)
        .fontSize(12)
        .backgroundColor(this.isSelected ? '#4A90D9' : '#E8F4FD')
        .fontColor(this.isSelected ? '#FFFFFF' : '#4A90D9')
    }
    .width('90%')
    .padding(12)
    .backgroundColor(this.isSelected ? '#E8F4FD' : '#FFFFFF')
    .borderRadius(12)
    .onClick(this.onSelect)
  }

  getShopEmoji(): string {
    const emojiMap: Record<string, string> = {
      '咖啡厅': '☕',
      '快餐': '🍔',
      '便利店': '🏪',
      '银行': '🏦',
      '超市': '🛒'
    }
    return emojiMap[this.shop.type] || '🏪'
  }
}

// 商家数据接口
interface Shop {
  id: string
  name: string
  type: string
  rating: number
  distance: number
  lat: number
  lng: number
}
```

---

## 23.3 推送服务集成

### 23.3.1 推送服务概述

**消息推送**是保持用户活跃的重要手段：

```
推送服务架构

┌──────────────────────────────────────────────────────────────────┐
│                    消息推送流程                                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   服务器端                        华为推送服务                     │
│  ┌──────────────┐               ┌──────────────┐              │
│  │  业务服务器  │ ─────────────► │  推送平台    │              │
│  │              │  发送推送请求  │              │              │
│  └──────────────┘               └──────┬───────┘              │
│                                         │                        │
│                                         ▼                        │
│  ┌──────────────┐               ┌──────────────┐              │
│  │  用户 App    │ ◄───────────── │  华为推送    │              │
│  │              │   推送消息     │  服务器       │              │
│  └──────────────┘               └──────────────┘              │
│        │                                                        │
│        ▼                                                        │
│  ┌──────────────┐                                                │
│  │  消息展示    │                                                │
│  │  (通知栏)    │                                                │
│  └──────────────┘                                                │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.3.2 华为推送集成

**步骤一：配置应用**

1. 在 [华为开发者联盟](https://developer.huawei.com/) 注册账号
2. 创建应用，获取 **App ID** 和 **App Secret**
3. 开启推送服务

**步骤二：添加依赖**

```groovy
// build.gradle
dependencies {
    // HMS Push SDK
    implementation 'com.huawei.hms:push:6.11.0.300'
}
```

**步骤三：配置 agconnect-services.json**

将华为提供的 `agconnect-services.json` 放入 `entry/src/main/` 目录。

**步骤四：初始化推送服务**

```typescript
// 推送服务管理器
import push from '@hms.push'
import promptAction from '@ohos.promptAction'

class PushServiceManager {
  private token: string = ''

  /**
   * 初始化推送服务
   */
  async init(context: Context): Promise<void> {
    // 获取推送实例
    const pushService = push.getPushService()

    // 设置打开通知的回调
    pushService.on('pushMsg', (data) => {
      console.log('收到推送消息:', JSON.stringify(data))
      this.handlePushMessage(data)
    })

    // 获取设备 Token
    try {
      this.token = await pushService.getToken()
      console.log('获取到推送 Token:', this.token)

      // 将 Token 发送到自己的服务器
      await this.sendTokenToServer(this.token)
    } catch (err) {
      console.error('获取 Token 失败:', err)
    }
  }

  /**
   * 处理推送消息
   */
  private handlePushMessage(data: PushMessage): void {
    // 根据消息类型处理
    switch (data.type) {
      case 'notification':
        // 通知类型：显示通知栏
        this.showNotification(data.title, data.body)
        break
      case 'data':
        // 数据类型：静默处理
        this.handleDataMessage(data)
        break
      case 'reminder':
        // 提醒类型：跳转指定页面
        this.handleReminder(data)
        break
    }
  }

  /**
   * 显示通知
   */
  private showNotification(title: string, body: string): void {
    // 使用系统通知能力显示
    const notification = {
      title: title,
      text: body,
      // 可配置点击行为
      actionButton1: {
        title: '查看',
        type: 'broadcast'
      }
    }

    console.log('显示通知:', title)
  }

  /**
   * 处理数据消息
   */
  private handleDataMessage(data: PushMessage): void {
    // 解析数据
    const customData = data.customData || {}

    if (customData.type === 'update') {
      // 更新数据
      this.updateLocalData(customData)
    } else if (customData.type === 'sync') {
      // 同步请求
      this.syncData()
    }
  }

  /**
   * 处理提醒
   */
  private handleReminder(data: PushMessage): void {
    // 跳转到指定页面
    const page = data.customData?.targetPage
    if (page) {
      router.pushUrl({ url: page })
    }
  }

  /**
   * 发送 Token 到服务器
   */
  private async sendTokenToServer(token: string): Promise<void> {
    // 实际应该发送到自己的服务器
    console.log('发送 Token 到服务器:', token)
  }

  /**
   * 更新本地数据
   */
  private updateLocalData(data: Record<string, Object>): void {
    console.log('更新本地数据:', JSON.stringify(data))
  }

  /**
   * 同步数据
   */
  private async syncData(): Promise<void> {
    console.log('执行数据同步')
  }

  /**
   * 订阅主题（可选）
   * 用户订阅主题后，可以按主题发送消息
   */
  async subscribeTopic(topic: string): Promise<void> {
    const pushService = push.getPushService()
    await pushService.subscribe(topic)
    console.log(`已订阅主题: ${topic}`)
  }

  /**
   * 取消订阅主题
   */
  async unsubscribeTopic(topic: string): Promise<void> {
    const pushService = push.getPushService()
    await pushService.unsubscribe(topic)
    console.log(`已取消订阅主题: ${topic}`)
  }
}

// 推送消息接口
interface PushMessage {
  type: 'notification' | 'data' | 'reminder'
  title: string
  body: string
  customData?: Record<string, Object>
}
```

### 23.3.3 本地通知

除了远程推送，还可以使用**本地通知**：

```typescript
// 本地通知服务
import notificationManager from '@ohos.notificationManager'
import wantAgent from '@ohos.wantAgent'

class LocalNotificationService {
  private static instance: LocalNotificationService

  static getInstance(): LocalNotificationService {
    if (!LocalNotificationService.instance) {
      LocalNotificationService.instance = new LocalNotificationService()
    }
    return LocalNotificationService.instance
  }

  /**
   * 发送本地通知
   */
  async sendNotification(
    title: string,
    content: string,
    options?: NotificationOptions
  ): Promise<void> {
    // 创建 WantAgent（点击通知时触发）
    const wantAgentInfo: wantAgent.WantAgentInfo = {
      wants: [
        {
          bundleName: 'com.example.myapp',
          abilityName: 'EntryAbility',
          parameters: {
            action: 'notification.clicked'
          }
        }
      ],
      operationType: wantAgent.OperationType.START_ABILITY,
      requestCode: 0
    }

    const agent = await wantAgent.getWantAgent(wantAgentInfo)

    // 创建通知内容
    const notificationContent: notificationManager.Content = {
      contentType: notificationManager.ContentType.NOTIFICATION_CONTENT_BASIC_TEXT,
      normal: {
        title: title,
        text: content
      }
    }

    // 创建通知请求
    const notificationRequest: notificationManager.NotificationRequest = {
      content: notificationContent,
      id: options?.id || Math.floor(Math.random() * 10000),
      slotType: notificationManager.SlotType.CONTENT_INFORMATION,
      wantAgent: agent
    }

    // 发送通知
    await notificationManager.publish(notificationRequest)
    console.log('本地通知已发送:', title)
  }

  /**
   * 发送带图片的通知
   */
  async sendImageNotification(
    title: string,
    content: string,
    imagePath: string
  ): Promise<void> {
    const notificationContent: notificationManager.Content = {
      contentType: notificationManager.ContentType.NOTIFICATION_CONTENT_PICTURE,
      picture: {
        title: title,
        text: content,
        pictureResource: imagePath
      }
    }

    const request: notificationManager.NotificationRequest = {
      content: notificationContent,
      id: Math.floor(Math.random() * 10000),
      slotType: notificationManager.SlotType.CONTENT_INFORMATION
    }

    await notificationManager.publish(request)
  }

  /**
   * 发送进度通知
   */
  async sendProgressNotification(
    title: string,
    progress: number
  ): Promise<void> {
    const notificationContent: notificationManager.Content = {
      contentType: notificationManager.ContentType.NOTIFICATION_CONTENT_PROGRESS,
      progress: {
        title: title,
        progressValue: progress,
        progressMax: 100
      }
    }

    const request: notificationManager.NotificationRequest = {
      content: notificationContent,
      id: 1001,  // 固定ID，用于更新同一通知
      slotType: notificationManager.SlotType.CONTENT_INFORMATION
    }

    await notificationManager.publish(request)
  }

  /**
   * 取消通知
   */
  async cancelNotification(id: number): Promise<void> {
    await notificationManager.cancel(id)
    console.log(`已取消通知: ${id}`)
  }

  /**
   * 取消所有通知
   */
  async cancelAllNotifications(): Promise<void> {
    await notificationManager.cancelAll()
    console.log('已取消所有通知')
  }
}

// 通知选项
interface NotificationOptions {
  id?: number
  icon?: string
  sound?: string
  vibrate?: boolean
  badgeNumber?: number
}

// 使用示例
async function demoLocalNotification() {
  const notificationService = LocalNotificationService.getInstance()

  // 发送普通通知
  await notificationService.sendNotification(
    '新消息',
    '您有一条新消息，点击查看详情'
  )

  // 发送下载进度通知
  await notificationService.sendProgressNotification(
    '下载中',
    50
  )
}
```

---

## 23.4 支付服务集成

### 23.4.1 支付服务概述

移动支付是很多应用的必备功能：

```
支付流程示意图

┌──────────────────────────────────────────────────────────────────┐
│                    应用内支付流程                                 │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. 用户选择商品                                                  │
│         │                                                        │
│         ▼                                                        │
│  2. App 调用支付 SDK                                              │
│         │                                                        │
│         ▼                                                        │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    第三方支付 SDK                            │  │
│  │  ┌──────────────┐    ┌──────────────┐                      │  │
│  │  │   支付宝     │    │   微信支付    │                      │  │
│  │  └──────────────┘    └──────────────┘                      │  │
│  └────────────────────────────────────────────────────────────┘  │
│         │                                                        │
│         ▼                                                        │
│  3. 唤起支付界面                                                 │
│         │                                                        │
│         ▼                                                        │
│  4. 用户完成支付                                                  │
│         │                                                        │
│         ▼                                                        │
│  5. SDK 返回支付结果                                              │
│         │                                                        │
│         ▼                                                        │
│  6. App 验证并更新状态                                            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.4.2 支付宝支付集成

**步骤一：配置支付宝**

1. 在支付宝开放平台注册开发者账号
2. 创建应用，获取 **AppID**
3. 配置RSA2密钥
4. 下载支付宝 SDK

**步骤二：添加依赖**

```groovy
// build.gradle
dependencies {
    // 支付宝 SDK
    implementation 'com.alipay.sdk:alipaySdk:15.8.16'
}
```

**步骤三：支付服务实现**

```typescript
// 支付服务管理器
import AlliancePay from '@ohos.alliancePay'

class PaymentServiceManager {
  // 支付宝配置
  private readonly ALIPAY_APP_ID = 'your_alipay_app_id'
  private readonly PRIVATE_KEY = 'your_private_key'  // RSA2 私钥

  /**
   * 发起支付宝支付
   * @param orderInfo 订单信息
   * @returns 支付结果
   */
  async payWithAlipay(orderInfo: OrderInfo): Promise<PayResult> {
    try {
      // 1. 构建支付参数
      const payParams = this.buildAlipayParams(orderInfo)

      // 2. 调用支付宝 SDK
      const alipaySdk = AlliancePay.getInstance()

      // 3. 唤起支付
      const result = await alipaySdk.pay(
        payParams,
        {
          onComplete: (resultCode, resultStatus, memo) => {
            console.log(`支付完成: ${resultCode}, ${resultStatus}`)
          }
        }
      )

      // 4. 解析支付结果
      return this.parseAlipayResult(result)
    } catch (err) {
      console.error('支付失败:', err)
      return {
        success: false,
        errorCode: 'PAY_FAILED',
        errorMessage: err.message
      }
    }
  }

  /**
   * 构建支付宝支付参数
   */
  private buildAlipayParams(orderInfo: OrderInfo): string {
    // 构造签名参数
    const bizContent = {
      method: 'alipay.trade.app.pay',
      bizContent: {
        out_trade_no: orderInfo.orderId,    // 商户订单号
        total_amount: orderInfo.amount,       // 订单金额
        subject: orderInfo.subject,           // 订单标题
        product_code: 'QUICK_MSECURITY_PAY', // 产品码
        timeout_express: '30m'                // 支付超时
      },
      app_id: this.ALIPAY_APP_ID,
      timestamp: this.formatTimestamp(),
      sign_type: 'RSA2',
      version: '1.0'
    }

    // 实际需要对 bizContent 进行 RSA2 签名
    // 这里返回的是未签名的结构，实际使用时需要签名
    return JSON.stringify(bizContent)
  }

  /**
   * 解析支付宝支付结果
   */
  private parseAlipayResult(result: string): PayResult {
    try {
      // 解析 resultStatus
      // 9000: 支付成功
      // 8000: 支付结果确认中
      // 4000: 订单支付失败
      // 6001: 用户取消支付
      // 6002: 网络连接出错

      if (result.includes('resultStatus=9000')) {
        return {
          success: true,
          orderId: this.extractOrderId(result),
          payTime: Date.now()
        }
      } else if (result.includes('resultStatus=6001')) {
        return {
          success: false,
          errorCode: 'USER_CANCEL',
          errorMessage: '用户取消支付'
        }
      } else {
        return {
          success: false,
          errorCode: 'PAY_FAILED',
          errorMessage: '支付失败'
        }
      }
    } catch (err) {
      return {
        success: false,
        errorCode: 'PARSE_ERROR',
        errorMessage: '解析结果失败'
      }
    }
  }

  private extractOrderId(result: string): string {
    // 从结果中提取订单号
    const match = result.match(/out_trade_no=([^&]+)/)
    return match ? match[1] : ''
  }

  private formatTimestamp(): string {
    const date = new Date()
    return date.toISOString().replace('T', ' ').substring(0, 19)
  }
}

// 订单信息接口
interface OrderInfo {
  orderId: string       // 订单号
  amount: string         // 金额
  subject: string       // 订单标题
  description?: string  // 订单描述
}

// 支付结果接口
interface PayResult {
  success: boolean
  orderId?: string
  payTime?: number
  errorCode?: string
  errorMessage?: string
}
```

### 23.4.3 微信支付集成

```typescript
// 微信支付服务
import wxPay from '@ohos.wechatPay'

class WechatPaymentService {
  // 微信支付配置
  private readonly WX_APP_ID = 'your_wx_app_id'
  private readonly MCH_ID = 'your_merchant_id'  // 商户号

  /**
   * 发起微信支付
   */
  async payWithWechat(orderInfo: OrderInfo): Promise<PayResult> {
    try {
      // 1. 向服务器请求预支付订单
      const prepayData = await this.requestPrepay(orderInfo)

      // 2. 调起微信支付
      const result = await wxPay.startPay({
        appId: this.WX_APP_ID,
        partnerId: this.MCH_ID,
        prepayId: prepayData.prepayId,
        packageValue: 'Sign=WXPay',
        nonceStr: prepayData.nonceStr,
        timeStamp: prepayData.timeStamp,
        sign: prepayData.sign
      })

      // 3. 处理支付结果
      if (result.errCode === 0) {
        return {
          success: true,
          orderId: orderInfo.orderId,
          transactionId: result.transactionId,
          payTime: Date.now()
        }
      } else {
        return {
          success: false,
          errorCode: result.errCode.toString(),
          errorMessage: result.errMsg
        }
      }
    } catch (err) {
      console.error('微信支付失败:', err)
      return {
        success: false,
        errorCode: 'WX_PAY_FAILED',
        errorMessage: err.message
      }
    }
  }

  /**
   * 向服务器请求预支付订单
   * 实际应该调用自己的后端 API
   */
  private async requestPrepay(orderInfo: OrderInfo): Promise<PrepayData> {
    // 模拟服务器返回的预支付数据
    return {
      prepayId: 'wx' + Date.now(),
      nonceStr: this.generateNonceStr(),
      timeStamp: Math.floor(Date.now() / 1000).toString(),
      sign: 'mock_sign'  // 实际由服务器计算签名
    }
  }

  /**
   * 生成随机字符串
   */
  private generateNonceStr(): string {
    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789'
    let result = ''
    for (let i = 0; i < 32; i++) {
      result += chars.charAt(Math.floor(Math.random() * chars.length))
    }
    return result
  }
}

// 预支付数据接口
interface PrepayData {
  prepayId: string
  nonceStr: string
  timeStamp: string
  sign: string
}
```

### 23.4.4 支付页面示例

```typescript
// 支付页面
@Entry
@Component
struct PaymentPage {
  @State orderInfo: OrderInfo = {
    orderId: '',
    amount: '99.00',
    subject: '会员月卡',
    description: '开通后享受全部会员特权'
  }

  @State isLoading: boolean = false
  @State paymentResult: PayResult | null = null

  private paymentService = new PaymentServiceManager()
  private wechatService = new WechatPaymentService()

  aboutToAppear() {
    // 生成订单号
    this.orderInfo.orderId = 'ORDER' + Date.now()
  }

  build() {
    Column() {
      // 订单信息
      this.OrderInfoSection()

      // 支付方式
      this.PaymentMethodsSection()

      // 支付按钮
      this.PaymentButtonSection()

      // 支付结果
      if (this.paymentResult) {
        this.PaymentResultSection()
      }
    }
    .width('100%')
    .height('100%')
    .padding(20)
    .backgroundColor('#F5F6F7')
  }

  @Builder
  OrderInfoSection() {
    Column() {
      Text('订单信息')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .width('100%')

      Column() {
        Row() {
          Text('商品')
            .fontColor('#666666')
          Text(this.orderInfo.subject)
            .fontWeight(FontWeight.Medium)
        }
        .width('100%')
        .justifyContent(FlexAlign.SpaceBetween)
        .padding({ bottom: 12 })

        Row() {
          Text('订单号')
            .fontColor('#666666')
          Text(this.orderInfo.orderId)
            .fontSize(12)
        }
        .width('100%')
        .justifyContent(FlexAlign.SpaceBetween)
        .padding({ bottom: 12 })

        Row() {
          Text('金额')
            .fontColor('#666666')
          Text('¥' + this.orderInfo.amount)
            .fontSize(20)
            .fontWeight(FontWeight.Bold)
            .fontColor('#FF6B6B')
        }
        .width('100%')
        .justifyContent(FlexAlign.SpaceBetween)
      }
      .width('100%')
      .padding(16)
      .backgroundColor('#FFFFFF')
      .borderRadius(12)
      .margin({ top: 16 })
    }
  }

  @Builder
  PaymentMethodsSection() {
    Column() {
      Text('支付方式')
        .fontSize(16)
        .fontWeight(FontWeight.Bold)
        .width('100%')
        .margin({ top: 24 })

      // 支付宝
      this.PaymentMethodItem({
        icon: '💙',
        name: '支付宝',
        description: '推荐使用',
        method: 'alipay'
      })

      // 微信支付
      this.PaymentMethodItem({
        icon: '🟢',
        name: '微信支付',
        description: '安全快捷',
        method: 'wechat'
      })
    }
  }

  @Builder
  PaymentMethodItem(option: { icon: string; name: string; description: string; method: string }) {
    Row() {
      Text(option.icon)
        .fontSize(24)

      Column() {
        Text(option.name)
          .fontSize(16)
          .fontWeight(FontWeight.Medium)
        Text(option.description)
          .fontSize(12)
          .fontColor('#999999')
      }
      .layoutWeight(1)
      .padding({ left: 12 })
      .alignItems(HorizontalAlign.Start)

      Radio({ value: option.method, group: 'payment' })
        .checked(option.method === 'alipay')
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
    .margin({ top: 12 })
  }

  @Builder
  PaymentButtonSection() {
    Column() {
      Button('确认支付 ¥' + this.orderInfo.amount)
        .type(ButtonType.Normal)
        .width('100%')
        .height(50)
        .borderRadius(25)
        .backgroundColor('#4A90D9')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .enabled(!this.isLoading)
        .onClick(() => this.handlePayment())
    }
    .width('100%')
    .margin({ top: 40 })
  }

  @Builder
  PaymentResultSection() {
    Column() {
      if (this.paymentResult?.success) {
        Text('✅')
          .fontSize(48)
        Text('支付成功')
          .fontSize(20)
          .fontWeight(FontWeight.Bold)
          .margin({ top: 16 })
        Button('返回首页')
          .type(ButtonType.Normal)
          .width(200)
          .height(44)
          .borderRadius(22)
          .margin({ top: 24 })
          .onClick(() => router.back())
      } else {
        Text('❌')
          .fontSize(48)
        Text('支付失败')
          .fontSize(20)
          .fontWeight(FontWeight.Bold)
          .margin({ top: 16 })
        Text(this.paymentResult?.errorMessage || '')
          .fontSize(14)
          .fontColor('#999999')
          .margin({ top: 8 })
        Button('重新支付')
          .type(ButtonType.Normal)
          .width(200)
          .height(44)
          .borderRadius(22)
          .backgroundColor('#4A90D9')
          .margin({ top: 24 })
          .onClick(() => this.handlePayment())
      }
    }
    .width('100%')
    .padding(32)
    .backgroundColor('#FFFFFF')
    .borderRadius(16)
    .margin({ top: 24 })
    .alignItems(HorizontalAlign.Center)
  }

  // 处理支付
  async handlePayment() {
    this.isLoading = true

    try {
      // 这里应该根据选择的支付方式调用不同的 SDK
      // 简化实现，默认使用支付宝
      const result = await this.paymentService.payWithAlipay(this.orderInfo)
      this.paymentResult = result
    } catch (err) {
      this.paymentResult = {
        success: false,
        errorCode: 'UNKNOWN',
        errorMessage: '支付异常，请稍后重试'
      }
    }

    this.isLoading = false
  }
}
```

---

## 23.5 统计分析服务

### 23.5.1 统计分析概述

**统计分析**帮助开发者了解用户行为，优化产品：

```
统计分析功能

┌──────────────────────────────────────────────────────────────────┐
│                    统计分析体系                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  用户分析                                                        │
│  ├── 新增用户 / 活跃用户 / 留存率                                 │
│  ├── 用户画像（地域/设备/年龄）                                   │
│  └── 用户行为路径                                               │
│                                                                  │
│  事件分析                                                        │
│  ├── 页面访问量（PV/UV）                                         │
│  ├── 功能使用次数                                                │
│  └── 转化漏斗分析                                                │
│                                                                  │
│  性能分析                                                        │
│  ├── App 启动时间                                                │
│  ├── 页面加载时间                                                │
│  └── 崩溃率 / ANR 率                                            │
│                                                                  │
│  收入分析                                                        │
│  ├── 付费用户数                                                  │
│  ├── ARPU / ARPPU                                                │
│  └── 支付漏斗                                                    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.5.2 友盟统计集成

```typescript
// 统计分析服务
import umeng from '@ohos.umeng'

class AnalyticsService {
  private static instance: AnalyticsService

  static getInstance(): AnalyticsService {
    if (!AnalyticsService.instance) {
      AnalyticsService.instance = new AnalyticsService()
    }
    return AnalyticsService.instance
  }

  /**
   * 初始化统计服务
   */
  init(appKey: string, channel?: string): void {
    // 配置参数
    const config = {
      appKey: appKey,
      channel: channel || 'Official',
      // 是否开启页面自动统计
      autoPageTrack: true,
      // 是否开启异常捕获
      catchException: true
    }

    umeng.init(config)
    console.log('友盟统计初始化完成')
  }

  /**
   * 页面开始
   */
  onPageStart(pageName: string): void {
    umeng.onPageStart(pageName)
  }

  /**
   * 页面结束
   */
  onPageEnd(pageName: string): void {
    umeng.onPageEnd(pageName)
  }

  /**
   * 记录自定义事件
   */
  onEvent(eventId: string, params?: Record<string, string | number>): void {
    if (params) {
      umeng.onEvent(eventId, params)
    } else {
      umeng.onEvent(eventId)
    }
  }

  /**
   * 记录计数事件
   */
  onEventValue(eventId: string, value: number): void {
    umeng.onEventValue(eventId, { value: value })
  }

  /**
   * 用户登录
   */
  onUserLogin(userId: string): void {
    umeng.onUserIdentifier(userId)
  }

  /**
   * 用户登出
   */
  onUserLogout(): void {
    umeng.onProfileSignOff()
  }

  /**
   * 支付成功
   */
  onPayment(orderId: string, amount: number, currency: string): void {
    umeng.onChargeRequest({
      orderId: orderId,
      amount: amount,
      currency: currency,
      paymentType: 'Custom'
    })
  }
}

// 页面统计装饰器（简化实现）
function PageTrack(constructor: Function) {
  const originalOnPageStart = constructor.prototype.aboutToAppear
  const originalOnPageEnd = constructor.prototype.aboutToDisappear

  constructor.prototype.aboutToAppear = function() {
    const pageName = constructor.name
    AnalyticsService.getInstance().onPageStart(pageName)
    if (originalOnPageStart) {
      originalOnPageStart.call(this)
    }
  }

  constructor.prototype.aboutToDisappear = function() {
    const pageName = constructor.name
    AnalyticsService.getInstance().onPageEnd(pageName)
    if (originalOnPageEnd) {
      originalOnPageEnd.call(this)
    }
  }
}

// 使用示例
@PageTrack
@Entry
@Component
struct HomePage {
  aboutToAppear() {
    // 页面相关逻辑
  }

  build() {
    Column() {
      Text('首页')
    }
  }

  aboutToDisappear() {
    // 清理逻辑
  }
}

// 业务事件统计示例
class EventTracking {
  // 按钮点击
  static trackButtonClick(buttonId: string, page: string): void {
    AnalyticsService.getInstance().onEvent('button_click', {
      button_id: buttonId,
      page: page
    })
  }

  // 功能使用
  static trackFeatureUse(featureName: string, duration?: number): void {
    if (duration) {
      AnalyticsService.getInstance().onEventValue('feature_use', duration)
    } else {
      AnalyticsService.getInstance().onEvent('feature_use', { feature: featureName })
    }
  }

  // 分享
  static trackShare(platform: string, contentType: string): void {
    AnalyticsService.getInstance().onEvent('share', {
      platform: platform,
      content_type: contentType
    })
  }

  // 搜索
  static trackSearch(keyword: string, resultCount: number): void {
    AnalyticsService.getInstance().onEvent('search', {
      keyword: keyword,
      result_count: resultCount
    })
  }

  // 购买
  static trackPurchase(itemId: string, itemName: string, amount: number): void {
    AnalyticsService.getInstance().onEvent('purchase', {
      item_id: itemId,
      item_name: itemName,
      amount: amount
    })
  }
}
```

---

## 23.6 广告服务集成

### 23.6.1 广告服务概述

广告是很多 App 的重要变现方式：

```
广告类型

┌──────────────────────────────────────────────────────────────────┐
│                    主流广告形式                                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  开屏广告                                                        │
│  ├── App 启动时展示                                             │
│  ├── 强制观看 3-5 秒                                            │
│  └── 收益高但影响体验                                           │
│                                                                  │
│  横幅广告 (Banner)                                              │
│  ├── 固定在页面顶部或底部                                        │
│  ├── 尺寸小，持续展示                                           │
│  └── 收益较低但持续稳定                                         │
│                                                                  │
│  插屏广告 (Interstitial)                                        │
│  ├── 页面切换时弹出                                             │
│  ├── 全屏展示，强制观看                                        │
│  └── 收益中等                                                   │
│                                                                  │
│  原生广告                                                        │
│  ├── 融入页面内容的广告                                         │
│  ├── 样式可定制，用户体验好                                      │
│  └── 需要精心设计展示位置                                       │
│                                                                  │
│  激励视频广告                                                    │
│  ├── 用户主动触发（如看视频解锁内容）                             │
│  ├── 完整观看才计费                                             │
│  └── 收益高，用户接受度好                                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.6.2 穿山甲广告集成

```typescript
// 广告服务管理器
import gdtAd from '@bytedance.gdt'

class AdServiceManager {
  private static instance: AdServiceManager

  static getInstance(): AdServiceManager {
    if (!AdServiceManager.instance) {
      AdServiceManager.instance = new AdServiceManager()
    }
    return AdServiceManager.instance
  }

  // 广告位配置
  private readonly PLACEMENT_IDS = {
    splash: 'your_splash_placement_id',
    banner: 'your_banner_placement_id',
    interstitial: 'your_interstitial_placement_id',
    rewardedVideo: 'your_rewarded_video_placement_id',
    native: 'your_native_placement_id'
  }

  /**
   * 初始化广告服务
   */
  init(appId: string): void {
    gdtAd.init({
      appId: appId,
      debug: true  // 开发环境开启调试
    })
    console.log('穿山甲广告 SDK 初始化完成')
  }

  /**
   * 加载开屏广告
   */
  async loadSplashAd(): Promise<SplashAd> {
    return new Promise((resolve, reject) => {
      const splashAd = gdtAd.createSplashAd({
        placementId: this.PLACEMENT_IDS.splash,
        onLoad: () => {
          console.log('开屏广告加载成功')
          resolve(splashAd)
        },
        onError: (err) => {
          console.error('开屏广告加载失败:', err)
          reject(err)
        },
        onClose: () => {
          console.log('开屏广告已关闭')
        }
      })

      splashAd.load()
    })
  }

  /**
   * 加载插屏广告
   */
  async loadInterstitialAd(): Promise<InterstitialAd> {
    return new Promise((resolve, reject) => {
      const interstitialAd = gdtAd.createInterstitialAd({
        placementId: this.PLACEMENT_IDS.interstitial,
        onLoad: () => {
          console.log('插屏广告加载成功')
          resolve(interstitialAd)
        },
        onError: (err) => {
          console.error('插屏广告加载失败:', err)
          reject(err)
        }
      })

      interstitialAd.load()
    })
  }

  /**
   * 加载激励视频广告
   */
  async loadRewardedVideoAd(): Promise<RewardedVideoAd> {
    return new Promise((resolve, reject) => {
      const rewardedVideoAd = gdtAd.createRewardedVideoAd({
        placementId: this.PLACEMENT_IDS.rewardedVideo,
        onLoad: () => {
          console.log('激励视频广告加载成功')
          resolve(rewardedVideoAd)
        },
        onError: (err) => {
          console.error('激励视频广告加载失败:', err)
          reject(err)
        },
        // 奖励发放回调
        onReward: (reward) => {
          console.log('奖励发放:', JSON.stringify(reward))
          // 发放奖励给用户
          this.giveRewardToUser(reward)
        }
      })

      rewardedVideoAd.load()
    })
  }

  /**
   * 发放奖励
   */
  private giveRewardToUser(reward: Reward): void {
    console.log(`给用户发放奖励: ${reward.amount} ${reward.type}`)
    // 更新用户账户
    AppStorage.setOrCreate('userCoins',
      (AppStorage.get<number>('userCoins') || 0) + reward.amount
    )
  }
}

// 广告接口定义
interface SplashAd {
  show(): void
  destroy(): void
}

interface InterstitialAd {
  show(): Promise<void>
  isLoaded(): boolean
  load(): void
}

interface RewardedVideoAd {
  show(): Promise<void>
  isLoaded(): boolean
  load(): void
  onReward: (reward: Reward) => void
}

interface Reward {
  type: string
  amount: number
  name?: string
}
```

### 23.6.3 激励视频广告组件

```typescript
// 激励视频广告组件
@Component
struct RewardedVideoAdComponent {
  @State isLoaded: boolean = false
  @State isPlaying: boolean = false
  @State coins: number = 0
  @State showRewardToast: boolean = false

  private adService = AdServiceManager.getInstance()
  private rewardedAd: RewardedVideoAd | null = null

  aboutToAppear() {
    // 加载广告
    this.loadAd()
    // 读取用户金币
    this.coins = AppStorage.get<number>('userCoins') || 0
  }

  async loadAd() {
    try {
      this.rewardedAd = await this.adService.loadRewardedVideoAd()
      this.isLoaded = true
    } catch (err) {
      console.error('加载激励视频失败:', err)
      this.isLoaded = false
    }
  }

  async playAd() {
    if (!this.rewardedAd || !this.rewardedAd.isLoaded()) {
      promptAction.showToast({ message: '广告加载中，请稍后' })
      return
    }

    try {
      this.isPlaying = true
      await this.rewardedAd.show()
    } catch (err) {
      console.error('播放广告失败:', err)
    } finally {
      this.isPlaying = false
    }
  }

  build() {
    Stack() {
      // 主内容
      Column() {
        // 金币显示
        Row() {
          Text('💰')
            .fontSize(24)
          Text(this.coins.toString())
            .fontSize(20)
            .fontWeight(FontWeight.Bold)
            .margin({ left: 8 })
        }
        .padding(16)
        .backgroundColor('#FFF8E1')
        .borderRadius(20)

        // 看视频领金币按钮
        Button() {
          Row() {
            Text('📺')
              .fontSize(20)
            Text('看视频领 50 金币')
              .fontSize(16)
              .fontWeight(FontWeight.Medium)
              .margin({ left: 8 })
          }
        }
        .type(ButtonType.Normal)
        .width(200)
        .height(50)
        .borderRadius(25)
        .backgroundColor(this.isLoaded ? '#FF6B6B' : '#CCCCCC')
        .enabled(this.isLoaded)
        .onClick(() => this.playAd())
        .margin({ top: 40 })

        // 加载状态
        if (!this.isLoaded) {
          Text('广告加载中...')
            .fontSize(12)
            .fontColor('#999999')
            .margin({ top: 12 })
          LoadingProgress()
            .width(24)
            .height(24)
            .margin({ top: 8 })
        }
      }
      .width('100%')
      .padding(32)
      .alignItems(HorizontalAlign.Center)

      // 奖励提示
      if (this.showRewardToast) {
        Column() {
          Text('🎉')
            .fontSize(48)
          Text('获得 50 金币！')
            .fontSize(18)
            .fontWeight(FontWeight.Bold)
            .margin({ top: 16 })
        }
        .width(200)
        .padding(32)
        .backgroundColor('#FFFFFF')
        .borderRadius(16)
        .shadow({
          radius: 20,
          color: 'rgba(0,0,0,0.2)'
        })
        .transition({ type: TransitionType.Insert, opacity: 0, scale: { x: 0.5, y: 0.5 } })
      }
    }
  }
}
```

---

## 23.7 实战项目：外卖 App 集成

### 23.7.1 项目概述

本项目展示如何在真实应用场景中集成多个 SDK：

```
外卖 App SDK 集成

┌──────────────────────────────────────────────────────────────────┐
│                    外卖 App SDK 架构                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    地图服务                                │  │
│  │  • 餐厅位置展示                                           │  │
│  │  • 配送路径规划                                           │  │
│  │  • 骑手位置追踪                                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    定位服务                                │  │
│  │  • 用户当前位置                                            │  │
│  │  • 距离计算                                               │  │
│  │  • 智能推荐                                               │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    推送服务                                │  │
│  │  • 订单状态通知                                            │  │
│  │  • 优惠推送                                               │  │
│  │  • 骑手位置实时推送                                        │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    支付服务                                │  │
│  │  • 支付宝/微信支付                                         │  │
│  │  • 优惠券抵扣                                              │  │
│  │  • 会员积分                                               │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    统计服务                                │  │
│  │  • 用户行为分析                                            │  │
│  │  • 订单转化漏斗                                           │  │
│  │  • GMV 统计                                               │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 23.7.2 外卖 App 核心页面

```typescript
// 外卖 App 首页
import MapService from '../service/MapService'
import LocationService from '../service/LocationService'
import AnalyticsService from '../service/AnalyticsService'

@Entry
@Component
struct FoodDeliveryHomePage {
  @State address: string = '正在获取位置...'
  @State restaurants: Restaurant[] = []
  @State categories: Category[] = []
  @State searchKeyword: string = ''
  @State currentLocation: { lat: number; lng: number } = { lat: 0, lng: 0 }

  private mapService = new MapService()
  private locationService = new LocationService()
  private analytics = AnalyticsService.getInstance()

  aboutToAppear() {
    // 初始化定位
    this.initLocation()
    // 加载数据
    this.loadData()
    // 统计埋点
    this.analytics.onPageStart('首页')
  }

  async initLocation() {
    const location = await this.locationService.getCurrentLocation()
    if (location) {
      this.currentLocation = location
      this.address = await this.locationService.getAddressFromLocation(
        location.lat,
        location.lng
      )
    }
  }

  loadData() {
    // 模拟分类数据
    this.categories = [
      { id: '1', name: '美食', icon: '🍜' },
      { id: '2', name: '甜品', icon: '🍰' },
      { id: '3', name: '饮品', icon: '🥤' },
      { id: '4', name: '水果', icon: '🍎' },
      { id: '5', name: '快餐', icon: '🍔' },
      { id: '6', name: '火锅', icon: '🍲' }
    ]

    // 模拟餐厅数据
    this.restaurants = [
      {
        id: 'r1',
        name: '川香楼',
        type: '川菜',
        rating: 4.8,
        sales: 9999,
        distance: 1.2,
        deliveryTime: '25分钟',
        deliveryFee: 0,
        logo: ''
      },
      {
        id: 'r2',
        name: '麦当劳',
        type: '快餐',
        rating: 4.6,
        sales: 8888,
        distance: 0.8,
        deliveryTime: '20分钟',
        deliveryFee: 3,
        logo: ''
      },
      {
        id: 'r3',
        name: '星巴克',
        type: '咖啡',
        rating: 4.9,
        sales: 6666,
        distance: 0.5,
        deliveryTime: '30分钟',
        deliveryFee: 5,
        logo: ''
      }
    ]
  }

  build() {
    Column() {
      // 地址栏
      this.AddressBar()

      // 搜索框
      this.SearchBar()

      // 分类
      this.CategorySection()

      // 推荐餐厅
      this.RestaurantList()
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F6F7')
  }

  @Builder
  AddressBar() {
    Row() {
      Image($r('sys.media.ohos_ic_public_location'))
        .width(20)
        .height(20)
        .fillColor('#4A90D9')

      Text(this.address)
        .fontSize(14)
        .maxLines(1)
        .textOverflow({ overflow: TextOverflow.Ellipsis })
        .layoutWeight(1)
        .margin({ left: 8 })

      Text('▼')
        .fontSize(12)
        .fontColor('#666666')
    }
    .width('90%')
    .padding(12)
    .backgroundColor('#FFFFFF')
    .borderRadius(24)
    .margin({ top: 12 })
  }

  @Builder
  SearchBar() {
    Search({ placeholder: '搜索商家、美食...' })
      .width('90%')
      .height(44)
      .margin({ top: 12 })
      .onSubmit((value) => {
        this.analytics.onEvent('search', { keyword: value })
        // 执行搜索
      })
  }

  @Builder
  CategorySection() {
    Column() {
      Grid() {
        ForEach(this.categories, (category) => {
          GridItem() {
            Column() {
              Text(category.icon)
                .fontSize(32)
              Text(category.name)
                .fontSize(12)
                .margin({ top: 8 })
            }
          }
          .onClick(() => {
            this.analytics.onEvent('category_click', { category: category.name })
          })
        })
      }
      .columnsTemplate('1fr 1fr 1fr 1fr 1fr 1fr')
      .rowsTemplate('1fr')
      .width('90%')
      .height(100)
    }
    .margin({ top: 16 })
  }

  @Builder
  RestaurantList() {
    Column() {
      Text('推荐商家')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .width('90%')
        .margin({ top: 20, bottom: 12 })

      List() {
        ForEach(this.restaurants, (restaurant) => {
          ListItem() {
            RestaurantCard({
              restaurant: restaurant,
              location: this.currentLocation,
              onClick: () => {
                this.analytics.onEvent('restaurant_click', {
                  restaurant_id: restaurant.id,
                  restaurant_name: restaurant.name
                })
                router.pushUrl({
                  url: 'pages/RestaurantDetail',
                  params: { restaurantId: restaurant.id }
                })
              }
            })
          }
          .padding({ bottom: 12 })
        })
      }
      .width('100%')
      .padding({ left: '5%', right: '5%' })
    }
  }

  aboutToDisappear() {
    this.analytics.onPageEnd('首页')
  }
}

// 餐厅卡片组件
@Component
struct RestaurantCard {
  @ObjectLink restaurant: Restaurant
  @Prop location: { lat: number; lng: number }

  build() {
    Row() {
      // 餐厅图片
      Column() {
        if (this.restaurant.logo) {
          Image(this.restaurant.logo)
            .width(80)
            .height(80)
            .borderRadius(8)
        } else {
          Text('🍜')
            .fontSize(40)
            .width(80)
            .height(80)
            .backgroundColor('#F0F0F0')
            .borderRadius(8)
            .textAlign(TextAlign.Center)
        }
      }

      // 餐厅信息
      Column() {
        Row() {
          Text(this.restaurant.name)
            .fontSize(16)
            .fontWeight(FontWeight.Bold)
            .maxLines(1)
            .textOverflow({ overflow: TextOverflow.Ellipsis })

          Text(this.restaurant.type)
            .fontSize(12)
            .fontColor('#666666')
            .backgroundColor('#F5F5F5')
            .padding({ left: 6, right: 6, top: 2, bottom: 2 })
            .borderRadius(4)
            .margin({ left: 8 })
        }

        Row() {
          Text('⭐ ' + this.restaurant.rating)
            .fontSize(12)
            .fontColor('#FF9800')

          Text(' 月售' + this.restaurant.sales)
            .fontSize(12)
            .fontColor('#666666')
            .margin({ left: 8 })

          Text(this.restaurant.distance + 'km')
            .fontSize(12)
            .fontColor('#666666')
            .margin({ left: 8 })
        }
        .margin({ top: 6 })

        Row() {
          Text('🕐 ' + this.restaurant.deliveryTime)
            .fontSize(12)
            .fontColor('#666666')

          if (this.restaurant.deliveryFee === 0) {
            Text(' 免配送费')
              .fontSize(12)
              .fontColor('#4CAF50')
              .margin({ left: 8 })
          } else {
            Text(' 配送¥' + this.restaurant.deliveryFee)
              .fontSize(12)
              .fontColor('#666666')
              .margin({ left: 8 })
          }
        }
        .margin({ top: 4 })
      }
      .layoutWeight(1)
      .padding({ left: 12 })
      .alignItems(HorizontalAlign.Start)
    }
    .width('100%')
    .padding(12)
    .backgroundColor('#FFFFFF')
    .borderRadius(12)
  }
}

// 数据接口
interface Restaurant {
  id: string
  name: string
  type: string
  rating: number
  sales: number
  distance: number
  deliveryTime: string
  deliveryFee: number
  logo: string
}

interface Category {
  id: string
  name: string
  icon: string
}
```

---

## 23.8 本章小结

本章我们学习了 HarmonyOS NEXT 的 SDK 与第三方服务集成：

| 知识点 | 内容 |
|--------|------|
| **SDK 集成概述** | SDK 概念、集成流程、常见 SDK 类型 |
| **地图与定位** | 高德地图集成、定位服务、地图组件使用 |
| **推送服务** | 华为推送集成、远程推送、本地通知 |
| **支付服务** | 支付宝/微信支付集成、支付页面 |
| **统计分析** | 友盟统计集成、事件埋点、用户分析 |
| **广告服务** | 穿山甲广告集成、激励视频广告 |
| **实战项目** | 外卖 App 集成示例 |

**核心要点**：

- SDK 集成遵循"注册账号 → 添加依赖 → 配置权限 → 初始化 → 调用"的流程
- 地图服务需要申请 Key 并在开发者平台配置
- 推送服务可以远程推送消息，也可以发送本地通知
- 支付集成需要在服务端完成签名，建议使用统一支付网关
- 统计分析应该在关键位置埋点，帮助产品优化
- 广告集成需要注意用户体验，避免过度打扰用户

**下一步学习**：

掌握第三方服务集成后，你的应用将拥有更丰富的功能。接下来我们将学习 **应用发布与上架**，让你的应用能够正式上线供用户使用。

---

**本章完**
