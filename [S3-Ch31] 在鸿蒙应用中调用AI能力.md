# 第31章 在鸿蒙应用中调用AI能力

> **学习目标**：把AI能力集成到App中，做出智能功能。

---

上一章我们成功申请到了三个主流AI平台的API Key。这一章，我们就把这些AI能力真正"装进"你的HarmonyOS应用中。

我将通过一个记事本应用的改造升级，带你一步步实现：
- AI文本生成
- AI对话聊天
- 统一的AI服务封装
- 完善的错误处理

改造完成后，你的记事本将从普通的文字记录工具，变成一个会思考、会对话的智能助手。

---

## 31.1 网络请求封装：统一调用AI API

### 为什么要封装

在实际开发中，直接调用API有很多问题：

- **代码重复**：每个页面都要写一遍HTTP请求逻辑
- **难以维护**：API地址或参数变化时需要改很多地方
- **无法复用**：好消息是调通了一个，坏消息是只调通了一个
- **错误处理不一致**：每个开发者的错误处理方式都不一样

因此，我们需要先封装一个**统一的AI服务层**，就像给你的App建立一个"AI能力中台"。

### 设计思路

```
┌─────────────────────────────────────────────┐
│              HarmonyOS 应用                  │
├─────────────────────────────────────────────┤
│  页面组件层                                  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ 记事本  │ │ 聊天页  │ │ 设置页  │       │
│  └────┬────┘ └────┬────┘ └────┬────┘       │
│       │          │          │              │
├───────┴──────────┴──────────┴───────────────┤
│              AI 服务层                       │
│  ┌─────────────────────────────────────────┐│
│  │           AIService (统一入口)           ││
│  └─────────────────┬───────────────────────┘│
│                    │                         │
│  ┌─────────────────┼───────────────────────┐│
│  │                 │                        ││
│  ▼                 ▼                        ▼│
│ BailianService  BaiduService  ZhipuService   │
├─────────────────────────────────────────────┤
│              网络层                          │
│           http.createHttp()                  │
└─────────────────────────────────────────────┘
```

### 创建AI服务基础类

首先，创建一个基础的AI服务类，定义统一的接口：

```typescript
// AIServiceBase.ets
// AI服务基础类，定义统一接口

/**
 * AI消息结构
 */
export interface AIMessage {
  role: 'user' | 'assistant' | 'system';
  content: string;
}

/**
 * AI响应结构
 */
export interface AIResponse {
  text: string;
  usage?: {
    inputTokens: number;
    outputTokens: number;
    totalTokens: number;
  };
  error?: string;
}

/**
 * AI服务配置
 */
export interface AIServiceConfig {
  apiKey: string;
  baseUrl: string;
  model: string;
}

/**
 * AI服务错误类型
 */
export enum AIErrorType {
  NETWORK_ERROR = 'NETWORK_ERROR',       // 网络错误
  AUTH_ERROR = 'AUTH_ERROR',             // 认证错误
  RATE_LIMIT = 'RATE_LIMIT',            // 频率限制
  SERVER_ERROR = 'SERVER_ERROR',          // 服务器错误
  PARSE_ERROR = 'PARSE_ERROR',           // 解析错误
  TIMEOUT = 'TIMEOUT',                   // 超时
  UNKNOWN = 'UNKNOWN'                     // 未知错误
}

/**
 * AI服务异常
 */
export class AIServiceException extends Error {
  constructor(
    public type: AIErrorType,
    message: string,
    public originalError?: Error
  ) {
    super(message);
    this.name = 'AIServiceException';
  }
}

/**
 * AI服务基类
 */
export abstract class AIServiceBase {
  protected config: AIServiceConfig;
  protected timeout: number = 30000; // 默认30秒超时

  constructor(config: AIServiceConfig) {
    this.config = config;
  }

  /**
   * 发送聊天请求（子类实现）
   */
  abstract chat(messages: AIMessage[]): Promise<AIResponse>;

  /**
   * 发送文本生成请求（子类实现）
   */
  abstract generate(prompt: string, options?: Record<string, any>): Promise<AIResponse>;

  /**
   * 创建HTTP请求（通用方法）
   */
  protected async request<T>(
    url: string,
    options: {
      method: string;
      headers?: Record<string, string>;
      body?: Record<string, any>;
    }
  ): Promise<T> {
    let httpRequest = http.createHttp();

    try {
      const response = await httpRequest.request(url, {
        method: options.method as http.RequestMethod,
        header: options.headers || {},
        extraData: options.body ? JSON.stringify(options.body) : undefined,
        expectDataType: http.HttpDataType.STRING,
        connectTimeout: this.timeout,
        readTimeout: this.timeout
      });

      if (response.responseCode >= 200 && response.responseCode < 300) {
        return JSON.parse(response.result as string);
      } else {
        throw this.handleHttpError(response.responseCode, response.result as string);
      }
    } finally {
      httpRequest.destroy();
    }
  }

  /**
   * 处理HTTP错误
   */
  protected handleHttpError(code: number, response: string): AIServiceException {
    switch (code) {
      case 401:
      case 403:
        return new AIServiceException(
          AIErrorType.AUTH_ERROR,
          'API认证失败，请检查API Key是否正确'
        );
      case 429:
        return new AIServiceException(
          AIErrorType.RATE_LIMIT,
          '请求过于频繁，请稍后再试'
        );
      case 500:
      case 502:
      case 503:
        return new AIServiceException(
          AIErrorType.SERVER_ERROR,
          'AI服务暂时不可用，请稍后再试'
        );
      default:
        return new AIServiceException(
          AIErrorType.UNKNOWN,
          `请求失败: HTTP ${code}`,
          new Error(response)
        );
    }
  }
}
```

### 实现阿里云百炼服务

```typescript
// BailianService.ets
// 阿里云百炼服务实现

import { http } from '@kit.NetworkKit';
import {
  AIServiceBase,
  AIServiceConfig,
  AIMessage,
  AIResponse,
  AIServiceException,
  AIErrorType
} from './AIServiceBase';

/**
 * 百炼服务配置扩展
 */
export interface BailianConfig extends AIServiceConfig {
  apiKey: string;
  model: 'qwen-turbo' | 'qwen-plus' | 'qwen-max';
}

export class BailianService extends AIServiceBase {
  private baseUrl = 'https://dashscope.aliyuncs.com/api/v1';

  constructor(config: BailianConfig) {
    super(config);
  }

  /**
   * 聊天对话
   */
  async chat(messages: AIMessage[]): Promise<AIResponse> {
    try {
      const response = await this.request<any>(
        `${this.baseUrl}/services/aigc/text-generation/generation`,
        {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.config.apiKey}`
          },
          body: {
            model: this.config.model,
            input: {
              messages: messages.map(msg => ({
                role: msg.role,
                content: msg.content
              }))
            },
            parameters: {
              result_format: 'message',
              max_tokens: 2000,
              temperature: 0.7
            }
          }
        }
      );

      return {
        text: response.output.choices[0].message.content,
        usage: {
          inputTokens: response.usage.input_tokens,
          outputTokens: response.usage.output_tokens,
          totalTokens: response.usage.total_tokens
        }
      };
    } catch (error) {
      if (error instanceof AIServiceException) {
        throw error;
      }
      throw new AIServiceException(
        AIErrorType.UNKNOWN,
        '百炼服务调用失败',
        error as Error
      );
    }
  }

  /**
   * 文本生成
   */
  async generate(prompt: string, options?: Record<string, any>): Promise<AIResponse> {
    return this.chat([
      { role: 'user', content: prompt }
    ]);
  }
}
```

### 实现智谱GLM服务

```typescript
// ZhipuService.ets
// 智谱GLM服务实现

import { http } from '@kit.NetworkKit';
import {
  AIServiceBase,
  AIServiceConfig,
  AIMessage,
  AIResponse,
  AIServiceException,
  AIErrorType
} from './AIServiceBase';

export interface ZhipuConfig extends AIServiceConfig {
  apiKey: string;
  model: 'glm-4' | 'glm-4-plus' | 'glm-3-turbo';
}

export class ZhipuService extends AIServiceBase {
  private baseUrl = 'https://open.bigmodel.cn/api/paas/v4';

  constructor(config: ZhipuConfig) {
    super(config);
  }

  async chat(messages: AIMessage[]): Promise<AIResponse> {
    try {
      const response = await this.request<any>(
        `${this.baseUrl}/chat/completions`,
        {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.config.apiKey}`
          },
          body: {
            model: this.config.model,
            messages: messages.map(msg => ({
              role: msg.role,
              content: msg.content
            })),
            max_tokens: 2000,
            temperature: 0.7
          }
        }
      );

      return {
        text: response.choices[0].message.content,
        usage: {
          inputTokens: response.usage.prompt_tokens,
          outputTokens: response.usage.completion_tokens,
          totalTokens: response.usage.total_tokens
        }
      };
    } catch (error) {
      if (error instanceof AIServiceException) {
        throw error;
      }
      throw new AIServiceException(
        AIErrorType.UNKNOWN,
        '智谱GLM服务调用失败',
        error as Error
      );
    }
  }

  async generate(prompt: string, options?: Record<string, any>): Promise<AIResponse> {
    return this.chat([
      { role: 'user', content: prompt }
    ]);
  }
}
```

### 创建统一入口

```typescript
// AIManager.ets
// AI能力统一管理

import { AIServiceBase, AIServiceConfig, AIMessage, AIResponse } from './AIServiceBase';
import { BailianService, BailianConfig } from './BailianService';
import { ZhipuService, ZhipuConfig } from './ZhipuService';

/**
 * 支持的AI服务提供商
 */
export enum AIProvider {
  BAILIAN = 'bailian',
  ZHIPU = 'zhipu'
}

/**
 * AI管理器配置
 */
export interface AIManagerConfig {
  provider: AIProvider;
  apiKey: string;
  model?: string;
}

/**
 * AI能力统一管理器
 */
export class AIManager {
  private service: AIServiceBase;

  constructor(config: AIManagerConfig) {
    this.service = this.createService(config);
  }

  /**
   * 根据配置创建服务实例
   */
  private createService(config: AIManagerConfig): AIServiceBase {
    switch (config.provider) {
      case AIProvider.BAILIAN:
        return new BailianService({
          apiKey: config.apiKey,
          model: (config.model as any) || 'qwen-turbo',
          baseUrl: ''
        });

      case AIProvider.ZHIPU:
        return new ZhipuService({
          apiKey: config.apiKey,
          model: (config.model as any) || 'glm-4',
          baseUrl: ''
        });

      default:
        throw new Error(`不支持的AI服务提供商: ${config.provider}`);
    }
  }

  /**
   * 聊天对话
   */
  async chat(messages: AIMessage[]): Promise<AIResponse> {
    return this.service.chat(messages);
  }

  /**
   * 文本生成
   */
  async generate(prompt: string): Promise<AIResponse> {
    return this.service.generate(prompt);
  }
}

// 导出便捷函数
let globalManager: AIManager | null = null;

export function initAI(provider: AIProvider, apiKey: string, model?: string): void {
  globalManager = new AIManager({
    provider,
    apiKey,
    model
  });
}

export function getAIManager(): AIManager {
  if (!globalManager) {
    throw new Error('AI服务未初始化，请先调用initAI()');
  }
  return globalManager;
}
```

### 本节小结

网络请求封装的关键点：

1. **统一接口**：定义`AIServiceBase`基类，所有服务实现统一方法
2. **配置分离**：API Key、地址等配置独立管理
3. **错误抽象**：定义`AIServiceException`，统一错误类型
4. **便捷入口**：提供`initAI()`和`getAIManager()`简化使用

---

## 31.2 文本生成：让AI帮你写内容

### 什么是文本生成

文本生成是AI最基础也是最强大的能力。顾名思义，就是让AI根据你的指令生成相应的文本内容。

**常见的文本生成场景**：
- 帮写文章、报告、邮件
- 生成营销文案
- 撰写社交媒体内容
- 创作故事、诗歌

### 在记事本中集成AI写作

现在，我们把AI写作能力集成到记事本应用中。

#### 创建AI写作组件

```typescript
// AIWritingComponent.ets
// AI写作助手组件

@Component
export struct AIWritingComponent {
  @Prop title: string = 'AI写作助手';
  @Link content: string;
  @State isGenerating: boolean = false;
  @State selectedTemplate: string = '';
  
  // 常用模板
  private templates: string[] = [
    '优化表达',
    '续写内容',
    '总结要点',
    '翻译内容',
    '润色文案',
    '自定义'
  ];
  
  // 输入的自定义指令
  @State customPrompt: string = '';

  build() {
    Column() {
      // 标题栏
      Row() {
        Text(this.title)
          .fontSize(18)
          .fontWeight(FontWeight.Bold)
        
        Blank()
        
        if (this.isGenerating) {
          LoadingProgress()
            .width(20)
            .height(20)
          Text(' 生成中...')
            .fontSize(12)
            .fontColor('#999')
        }
      }
      .width('100%')
      .margin({ bottom: 12 })
      
      // 模板选择
      Text('选择操作')
        .fontSize(14)
        .fontColor('#666')
        .width('100%')
        .margin({ bottom: 8 })
      
      Flex({ wrap: FlexWrap.Wrap }) {
        ForEach(this.templates, (template: string) => {
          Button(template)
            .fontSize(12)
            .height(32)
            .padding({ left: 12, right: 12 })
            .margin({ right: 8, bottom: 8 })
            .backgroundColor(
              this.selectedTemplate === template ? '#007AFF' : '#F0F0F0'
            )
            .fontColor(
              this.selectedTemplate === template ? '#FFF' : '#333'
            )
            .onClick(() => {
              this.selectedTemplate = template;
            })
        })
      }
      .width('100%')
      .margin({ bottom: 16 })
      
      // 自定义指令输入
      if (this.selectedTemplate === '自定义') {
        TextArea({ placeholder: '输入你的指令...' })
          .height(80)
          .fontSize(14)
          .margin({ bottom: 12 })
          .onChange((value: string) => {
            this.customPrompt = value;
          })
      }
      
      // 执行按钮
      Button('让AI帮我写')
        .width('100%')
        .height(44)
        .fontSize(16)
        .enabled(!this.isGenerating && !!this.content && !!this.selectedTemplate)
        .onClick(() => this.handleGenerate())
    }
    .width('100%')
    .padding(16)
    .backgroundColor('#FFF')
    .borderRadius(12)
    .shadow({
      radius: 8,
      color: 'rgba(0,0,0,0.1)',
      offsetX: 0,
      offsetY: 2
    })
  }

  /**
   * 处理AI生成
   */
  private async handleGenerate(): Promise<void> {
    if (this.isGenerating) return;
    
    this.isGenerating = true;
    
    try {
      const aiManager = getAIManager();
      const prompt = this.buildPrompt();
      const response = await aiManager.generate(prompt);
      
      // 将生成的内容追加到正文
      this.content += '\n\n' + response.text;
      
      promptDialog.open();
    } catch (error) {
      // 显示错误提示
      promptDialog.show();
    } finally {
      this.isGenerating = false;
    }
  }

  /**
   * 构建AI指令
   */
  private buildPrompt(): string {
    const templateMap: Record<string, string> = {
      '优化表达': `请帮我优化以下文字的表达，使其更加流畅、专业：\n\n${this.content}`,
      '续写内容': `请帮我续写以下内容，保持相同的风格和逻辑：\n\n${this.content}`,
      '总结要点': `请帮我总结以下内容的核心要点：\n\n${this.content}`,
      '翻译内容': `请将以下内容翻译成英文：\n\n${this.content}`,
      '润色文案': `请帮我润色以下文案，使其更加吸引人：\n\n${this.content}`,
      '自定义': this.customPrompt + '\n\n' + this.content
    };
    
    return templateMap[this.selectedTemplate] || this.content;
  }
}
```

#### 创建记事本页面

```typescript
// SmartNotepad.ets
// 智能记事本页面

import { initAI, AIProvider } from '../service/AIManager';

@Entry
@Component
struct SmartNotepad {
  @State title: string = '';
  @State content: string = '';
  @State showAIAssistant: boolean = false;
  @State aiConfigured: boolean = false;
  
  // 配置对话框控制器
  private configDialogController: CustomDialogController = new CustomDialogController({
    builder: AIConfigDialog,
    alignment: DialogAlignment.Center
  });

  aboutToAppear() {
    // 检查是否已配置AI
    const savedApiKey = AppStorage.get<string>('ai_api_key');
    const savedProvider = AppStorage.get<string>('ai_provider');
    
    if (savedApiKey && savedProvider) {
      initAI(
        savedProvider as AIProvider,
        savedApiKey
      );
      this.aiConfigured = true;
    }
  }

  build() {
    Column() {
      // 标题栏
      this.TitleBar()
      
      // 标题输入
      TextInput({ placeholder: '输入标题...' })
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .height(50)
        .padding({ left: 16, right: 16 })
        .backgroundColor('#FFF')
        .onChange((value: string) => {
          this.title = value;
        })
      
      Divider().color('#EEE')
      
      // 内容输入
      TextArea({ placeholder: '开始记录...' })
        .fontSize(16)
        .height('100%')
        .padding(16)
        .backgroundColor('#FFF')
        .onChange((value: string) => {
          this.content = value;
        })
      
      // AI助手面板
      if (this.showAIAssistant) {
        AIWritingComponent({ content: this.content })
          .transition({ type: TransitionType.Insert, opacity: 0 })
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }

  @Builder
  TitleBar() {
    Row() {
      // 返回按钮
      Button('返回')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor('transparent')
        .fontColor('#007AFF')
        .onClick(() => {
          router.back();
        })
      
      Blank()
      
      // AI助手按钮
      Button('AI助手')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor(this.aiConfigured ? '#007AFF' : '#999')
        .fontColor('#FFF')
        .onClick(() => {
          if (!this.aiConfigured) {
            // 提示配置AI
            this.showConfigTip();
          } else {
            this.showAIAssistant = !this.showAIAssistant;
          }
        })
      
      // 保存按钮
      Button('保存')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor('#34C759')
        .fontColor('#FFF')
        .onClick(() => {
          this.saveNote();
        })
    }
    .width('100%')
    .height(50)
    .padding({ left: 16, right: 16 })
    .backgroundColor('#FFF')
  }

  /**
   * 保存笔记
   */
  private saveNote(): void {
    // 保存逻辑
    console.info(`保存笔记: ${this.title}`);
    // TODO: 调用存储服务保存
  }

  /**
   * 显示配置提示
   */
  private showConfigTip(): void {
    // 显示配置对话框
    this.configDialogController.open();
  }
}
```

### 文本生成的效果

集成AI写作后的记事本可以实现以下功能：

| 功能 | 操作 | AI生成结果 |
|------|------|-----------|
| 优化表达 | 选中文字 → 点击优化 | 更流畅专业的表达 |
| 续写内容 | 光标定位 → 点击续写 | 风格一致的续写 |
| 总结要点 | 输入长文 → 点击总结 | 清晰的要点列表 |
| 翻译 | 输入中文 → 选择翻译 | 准确的英文翻译 |
| 润色 | 输入文案 → 点击润色 | 更吸引人的表达 |

### 本节小结

文本生成集成的要点：

1. **组件化设计**：封装`AIWritingComponent`，方便复用
2. **模板化操作**：提供常用操作模板，降低使用门槛
3. **灵活扩展**：支持自定义指令，满足个性化需求
4. **状态管理**：合理使用`@State`和`@Link`管理组件状态

---

## 31.3 AI对话：做一个聊天机器人

### 对话功能的设计

除了让AI帮你写内容，对话是最直接、最有趣的AI能力。做一个聊天机器人，听起来很复杂，其实核心逻辑很简单：

```
用户发送消息 → 追加到对话历史 → 调用AI → 获取回复 → 追加到对话历史 → 渲染显示
```

### 创建聊天消息组件

```typescript
// ChatBubble.ets
// 聊天气泡组件

@Component
export struct ChatBubble {
  @Prop message: ChatMessage;
  @Prop isMe: boolean;

  build() {
    Row() {
      if (this.isMe) {
        Blank()
      }
      
      Column() {
        // 消息内容
        Text(this.message.content)
          .fontSize(16)
          .fontColor(this.isMe ? '#FFF' : '#333')
          .padding(12)
          .backgroundColor(this.isMe ? '#007AFF' : '#F0F0F0')
          .borderRadius(16)
        
        // 时间戳
        Text(this.message.time)
          .fontSize(10)
          .fontColor('#999')
          .margin({ top: 4 })
      }
      .alignItems(this.isMe ? ItemAlign.End : ItemAlign.Start)
      .layoutWeight(1)
      
      if (!this.isMe) {
        Blank()
      }
    }
    .width('100%')
    .padding({ left: 16, right: 16, top: 8, bottom: 8 })
  }
}

/**
 * 聊天消息结构
 */
export interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  time: string;
}
```

### 创建聊天页面

```typescript
// AIChatPage.ets
// AI聊天页面

import { getAIManager, initAI, AIProvider } from '../service/AIManager';
import { AIMessage } from '../service/AIServiceBase';
import { ChatBubble, ChatMessage } from '../components/ChatBubble';

@Entry
@Component
struct AIChatPage {
  @State messages: ChatMessage[] = [];
  @State inputText: string = '';
  @State isTyping: boolean = false;
  
  // 输入框控制器
  private textController: TextInputController = new TextInputController();
  
  // 滚动控制器
  private scroller: Scroller = new Scroller();

  build() {
    Column() {
      // 标题栏
      this.TitleBar()
      
      // 消息列表
      List({ scroller: this.scroller }) {
        ForEach(this.messages, (msg: ChatMessage, index: number) => {
          ListItem() {
            ChatBubble({
              message: msg,
              isMe: msg.role === 'user'
            })
          }
        })
        
        // 加载指示器
        if (this.isTyping) {
          ListItem() {
            Row() {
              LoadingProgress()
                .width(20)
                .height(20)
              Text(' AI正在思考...')
                .fontSize(14)
                .fontColor('#999')
            }
            .padding(16)
          }
        }
      }
      .width('100%')
      .layoutWeight(1)
      .backgroundColor('#F5F5F5')
      .onAppear(() => {
        // 进入页面时滚动到底部
        this.scrollToBottom();
      })
      
      // 输入区域
      this.InputArea()
    }
    .width('100%')
    .height('100%')
  }

  @Builder
  TitleBar() {
    Row() {
      Button('返回')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor('transparent')
        .fontColor('#007AFF')
        .onClick(() => {
          router.back();
        })
      
      Blank()
      
      Text('AI助手')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
      
      Blank()
      
      Button('清空')
        .fontSize(14)
        .type(ButtonType.Normal)
        .backgroundColor('transparent')
        .fontColor('#FF3B30')
        .onClick(() => {
          this.messages = [];
        })
    }
    .width('100%')
    .height(50)
    .padding({ left: 16, right: 16 })
    .backgroundColor('#FFF')
  }

  @Builder
  InputArea() {
    Row() {
      // 输入框
      TextInput({ controller: this.textController, placeholder: '输入消息...' })
        .height(40)
        .padding({ left: 12, right: 12 })
        .backgroundColor('#F0F0F0')
        .borderRadius(20)
        .onChange((value: string) => {
          this.inputText = value;
        })
        .onSubmit(() => {
          this.sendMessage();
        })
      
      // 发送按钮
      Button('发送')
        .fontSize(14)
        .height(36)
        .padding({ left: 16, right: 16 })
        .margin({ left: 8 })
        .backgroundColor(this.inputText.trim() ? '#007AFF' : '#CCC')
        .fontColor('#FFF')
        .borderRadius(18)
        .enabled(!!this.inputText.trim() && !this.isTyping)
        .onClick(() => {
          this.sendMessage();
        })
    }
    .width('100%')
    .padding(12)
    .backgroundColor('#FFF')
  }

  /**
   * 发送消息
   */
  private async sendMessage(): Promise<void> {
    const text = this.inputText.trim();
    if (!text || this.isTyping) return;
    
    // 清空输入框
    this.inputText = '';
    
    // 添加用户消息
    const userMessage: ChatMessage = {
      id: this.generateId(),
      role: 'user',
      content: text,
      time: this.formatTime(new Date())
    };
    this.messages.push(userMessage);
    
    // 滚动到底部
    this.scrollToBottom();
    
    // 显示加载状态
    this.isTyping = true;
    
    try {
      // 调用AI
      const aiManager = getAIManager();
      const response = await aiManager.chat(this.buildAIMessages());
      
      // 添加AI回复
      const aiMessage: ChatMessage = {
        id: this.generateId(),
        role: 'assistant',
        content: response.text,
        time: this.formatTime(new Date())
      };
      this.messages.push(aiMessage);
    } catch (error) {
      // 添加错误消息
      const errorMessage: ChatMessage = {
        id: this.generateId(),
        role: 'assistant',
        content: `抱歉，发生了错误：${(error as Error).message}`,
        time: this.formatTime(new Date())
      };
      this.messages.push(errorMessage);
    } finally {
      this.isTyping = false;
      this.scrollToBottom();
    }
  }

  /**
   * 构建AI消息列表
   */
  private buildAIMessages(): AIMessage[] {
    return this.messages.map(msg => ({
      role: msg.role,
      content: msg.content
    }));
  }

  /**
   * 滚动到底部
   */
  private scrollToBottom(): void {
    setTimeout(() => {
      this.scroller.scrollEdge(Edge.Bottom);
    }, 100);
  }

  /**
   * 生成唯一ID
   */
  private generateId(): string {
    return Date.now().toString(36) + Math.random().toString(36).substr(2);
  }

  /**
   * 格式化时间
   */
  private formatTime(date: Date): string {
    const hours = date.getHours().toString().padStart(2, '0');
    const minutes = date.getMinutes().toString().padStart(2, '0');
    return `${hours}:${minutes}`;
  }
}
```

### 对话效果的优化

#### 功能增强一：流式输出

上面的代码使用的是"等待AI完全回复后再显示"的方式。如果你想让AI的回复像打字一样逐字显示，可以使用**流式输出**：

```typescript
/**
 * 流式调用AI
 */
async function* streamChat(messages: AIMessage[]): AsyncGenerator<string> {
  const aiManager = getAIManager();
  
  // 获取流式响应（具体实现取决于API）
  const stream = await aiManager.streamChat(messages);
  
  for await (const chunk of stream) {
    yield chunk; // 每次返回一个字或一个词
  }
}

// 使用示例
async function chatWithStream() {
  let fullResponse = '';
  
  for await (const text of streamChat(messages)) {
    fullResponse += text;
    // 实时更新UI
    this.updateLastMessage(fullResponse);
  }
}
```

#### 功能增强二：Markdown渲染

AI返回的内容可能包含Markdown格式，如果想更好地展示：

```typescript
/**
 * 简单的Markdown解析（简化版）
 */
function parseMarkdown(text: string): string {
  // 加粗
  text = text.replace(/\*\*(.*?)\*\*/g, '<b>$1</b>');
  
  // 斜体
  text = text.replace(/\*(.*?)\*/g, '<i>$1</i>');
  
  // 代码块
  text = text.replace(/```([\s\S]*?)```/g, '<pre>$1</pre>');
  
  // 行内代码
  text = text.replace(/`([^`]+)`/g, '<code>$1</code>');
  
  // 链接
  text = text.replace(/\[([^\]]+)\]\(([^)]+)\)/g, '<a href="$2">$1</a>');
  
  return text;
}
```

#### 功能增强三：快捷回复

提供一些常用问题，方便用户快速开始对话：

```typescript
// 快捷回复模板
const quickReplies = [
  '帮我写一段自我介绍',
  '解释一下什么是区块链',
  '推荐一部好看的电影',
  '帮我规划一个周末行程',
  '如何学习编程？'
];
```

### 本节小结

聊天机器人的核心要点：

1. **消息结构**：定义`ChatMessage`接口，统一消息格式
2. **历史管理**：维护完整的对话历史，作为AI上下文
3. **流式输出**：提升用户体验，像打字一样显示回复
4. **Markdown支持**：更好地展示格式化内容
5. **快捷回复**：降低用户使用门槛

---

## 31.4 提示词工程：如何写好给AI的指令

### 什么是提示词工程

你有没有遇到过这种情况：问AI同样的问题，有时候回答得很好，有时候却答非所问？

这很可能是因为**提示词（Prompt）**写得不够好。

**提示词工程（Prompt Engineering）**就是研究如何写好给AI的指令，让AI能够准确理解你的意图，给出你期望的回复。

### 提示词的核心原则

#### 原则一：清晰明确

❌ **不好的提示词**：
```
帮我写点东西
```

✅ **好的提示词**：
```
请帮我写一段100字的产品介绍，用于App Store。产品名称是"智能记账"，主要功能是自动记录日常支出并生成报表。
```

#### 原则二：提供上下文

❌ **不好的提示词**：
```
这个代码有什么问题？
```

✅ **好的提示词**：
```
我正在使用HarmonyOS开发一个记账应用，下面这段代码在调用AI API时返回错误。请分析问题原因并提供修复方案：
```typescript
const response = await http.request(url, options);
```
```

#### 原则三：指定输出格式

❌ **不好的提示词**：
```
介绍一下HarmonyOS
```

✅ **好的提示词**：
```
请介绍一下HarmonyOS操作系统，要求：
1. 用3-5句话概括
2. 包含主要特点
3. 使用Bullet Point列出核心优势
```

### 常用提示词模板

#### 模板一：角色扮演

```
你是一位[职业/角色]，具有[资历/背景]。
请用[语气/风格]回答以下问题。

问题：[具体问题]
```

**示例**：
```
你是一位资深HarmonyOS开发工程师，具有5年移动应用开发经验。
请用专业但易懂的语言，向初学者解释什么是Stage模型。
```

#### 模板二：逐步推理

```
问题：[你的问题]
请按以下步骤回答：
1. 首先分析问题的关键点
2. 其次说明相关的原理
3. 最后给出具体的建议或答案
```

**示例**：
```
问题：如何优化HarmonyOS应用的启动速度？
请按以下步骤回答：
1. 首先分析启动速度慢的常见原因
2. 其次说明相关的性能优化原理
3. 最后给出具体的优化建议和代码示例
```

#### 模板三：Few-shot示例

```
请按照以下示例的格式完成任务：

示例1：
输入：今天天气真好
输出：sentiment: positive

示例2：
输入：这部电影太无聊了
输出：sentiment: negative

现在请对以下输入进行分类：
输入：我对这个结果很满意
输出：
```

### 在代码中应用提示词工程

```typescript
// PromptBuilder.ets
// 提示词构建器

/**
 * 提示词构建器类
 */
export class PromptBuilder {
  private systemPrompt: string = '';
  private context: string = '';
  private examples: Array<{ input: string; output: string }> = [];
  private constraints: string[] = [];
  private outputFormat?: string;

  /**
   * 设置系统提示（角色设定）
   */
  system(prompt: string): PromptBuilder {
    this.systemPrompt = prompt;
    return this;
  }

  /**
   * 设置上下文
   */
  context(text: string): PromptBuilder {
    this.context = text;
    return this;
  }

  /**
   * 添加示例
   */
  example(input: string, output: string): PromptBuilder {
    this.examples.push({ input, output });
    return this;
  }

  /**
   * 添加约束条件
   */
  constraint(text: string): PromptBuilder {
    this.constraints.push(text);
    return this;
  }

  /**
   * 指定输出格式
   */
  format(format: string): PromptBuilder {
    this.outputFormat = format;
    return this;
  }

  /**
   * 构建最终提示词
   */
  build(userQuestion: string): AIMessage[] {
    const messages: AIMessage[] = [];

    // 添加系统提示
    if (this.systemPrompt) {
      messages.push({
        role: 'system',
        content: this.systemPrompt
      });
    }

    // 添加上下文
    if (this.context) {
      messages.push({
        role: 'system',
        content: `【背景信息】\n${this.context}`
      });
    }

    // 添加示例
    if (this.examples.length > 0) {
      let examplesText = '【示例】\n';
      this.examples.forEach((ex, index) => {
        examplesText += `示例${index + 1}：\n输入：${ex.input}\n输出：${ex.output}\n`;
      });
      messages.push({
        role: 'system',
        content: examplesText
      });
    }

    // 添加约束
    if (this.constraints.length > 0) {
      messages.push({
        role: 'system',
        content: '【要求】\n' + this.constraints.map(c => `- ${c}`).join('\n')
      });
    }

    // 添加输出格式
    if (this.outputFormat) {
      messages.push({
        role: 'system',
        content: `【输出格式】\n${this.outputFormat}`
      });
    }

    // 添加用户问题
    messages.push({
      role: 'user',
      content: userQuestion
    });

    return messages;
  }
}

// 使用示例
function exampleUsage() {
  const prompt = new PromptBuilder()
    .system('你是一位专业的HarmonyOS开发工程师')
    .context('正在开发一个智能记账应用，使用ArkTS语言')
    .example(
      '如何保存用户数据？',
      '推荐使用轻量级存储，首选preferences，次选用户首选项或键值存储'
    )
    .constraint('回答要简洁，不超过100字')
    .constraint('代码示例使用ArkTS语法')
    .format('请用以下格式回答：\n1. 简要说明\n2. 代码示例\n3. 注意事项')
    .build('如何实现用户登录功能？');

  // 调用AI
  const response = await getAIManager().chat(prompt);
  console.log(response.text);
}
```

### 常见问题解决

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| AI答非所问 | 指令不够清晰 | 使用更具体、明确的描述 |
| 回复太长/太短 | 没有指定长度 | 明确指定字数或段落数 |
| 回复格式混乱 | 没有指定格式 | 提供输出格式模板 |
| 角色不一致 | 角色设定不够强 | 加强系统提示词 |
| 创意不够 | 没有激发创意 | 明确要求多个方案或创意角度 |

### 本节小结

提示词工程的核心要点：

1. **清晰明确**：具体说明你想要什么
2. **提供上下文**：让AI理解背景
3. **指定格式**：明确输出格式要求
4. **角色扮演**：设定AI的角色身份
5. **Few-shot示例**：通过示例说明期望

---

## 31.5 错误处理：AI接口不稳定时的降级策略

### AI服务的不稳定性

调用AI API和调用普通接口不同，AI服务更容易出现各种问题：

- **网络不稳定**：AI服务器通常在云端，网络波动影响大
- **服务器负载高**：高峰期可能响应慢或超时
- **频率限制**：调用过于频繁会被限流
- **模型维护**：有时需要更新或降级

因此，完善的错误处理和降级策略至关重要。

### 错误分类与处理

```typescript
// AIErrorHandler.ets
// AI错误处理器

import { AIServiceException, AIErrorType } from '../service/AIServiceBase';

/**
 * AI错误处理策略
 */
export enum ErrorHandleStrategy {
  RETRY = 'RETRY',           // 重试
  FALLBACK = 'FALLBACK',     // 降级到备用服务
  CACHE = 'CACHE',           // 使用缓存
  GRACEFUL = 'GRACEFUL',     // 优雅降级
  FAIL = 'FAIL'              // 直接失败
}

/**
 * 错误配置
 */
export interface ErrorConfig {
  maxRetries: number;        // 最大重试次数
  retryDelay: number;         // 重试延迟(ms)
  enableFallback: boolean;    // 是否启用备用服务
  enableCache: boolean;       // 是否启用缓存
}

/**
 * AI错误处理器
 */
export class AIErrorHandler {
  private config: ErrorConfig;
  private fallbackManager?: FallbackManager;

  constructor(config: ErrorConfig = {
    maxRetries: 3,
    retryDelay: 1000,
    enableFallback: true,
    enableCache: true
  }) {
    this.config = config;
  }

  /**
   * 设置备用管理器
   */
  setFallbackManager(manager: FallbackManager): void {
    this.fallbackManager = manager;
  }

  /**
   * 处理AI调用错误
   */
  async handleAIError<T>(
    originalFn: () => Promise<T>,
    fallbackFn?: () => Promise<T>
  ): Promise<T> {
    let lastError: Error | null = null;

    // 重试逻辑
    for (let i = 0; i <= this.config.maxRetries; i++) {
      try {
        return await originalFn();
      } catch (error) {
        lastError = error as Error;

        // 判断是否是可重试的错误
        if (!this.isRetryable(error)) {
          break;
        }

        // 最后一次重试失败
        if (i === this.config.maxRetries) {
          break;
        }

        // 等待后重试
        await this.delay(this.config.retryDelay * (i + 1));
      }
    }

    // 尝试备用服务
    if (this.config.enableFallback && fallbackFn) {
      try {
        console.info('主服务失败，切换到备用服务');
        return await fallbackFn();
      } catch (fallbackError) {
        console.error(`备用服务也失败了: ${fallbackError}`);
      }
    }

    // 使用缓存
    if (this.config.enableCache) {
      const cached = this.getFromCache();
      if (cached) {
        console.info('使用缓存数据');
        return cached;
      }
    }

    // 返回降级结果
    return this.getGracefulDegradation(lastError);
  }

  /**
   * 判断错误是否可重试
   */
  private isRetryable(error: Error): boolean {
    if (error instanceof AIServiceException) {
      // 网络错误、超时、服务器错误可以重试
      // 认证错误不应该重试
      return [
        AIErrorType.NETWORK_ERROR,
        AIErrorType.TIMEOUT,
        AIErrorType.SERVER_ERROR
      ].includes(error.type);
    }
    return true;
  }

  /**
   * 获取缓存（简化实现）
   */
  private getFromCache(): T | null {
    // TODO: 实现真正的缓存逻辑
    return null;
  }

  /**
   * 优雅降级
   */
  private getGracefulDegradation(error: Error | null): T {
    // 返回一个安全的降级结果
    return {
      text: '抱歉，AI服务暂时不可用，请稍后再试。',
      error: error?.message || '未知错误'
    } as T;
  }

  /**
   * 延迟函数
   */
  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

/**
 * 备用管理器
 */
export class FallbackManager {
  private services: Array<{
    name: string;
    call: () => Promise<any>;
  }> = [];

  /**
   * 注册备用服务
   */
  register(name: string, call: () => Promise<any>): void {
    this.services.push({ name, call });
  }

  /**
   * 尝试调用下一个可用服务
   */
  async tryNext(currentIndex: number): Promise<any> {
    if (currentIndex >= this.services.length) {
      throw new Error('所有备用服务都不可用');
    }
    return this.services[currentIndex].call();
  }
}
```

### 多服务自动切换

```typescript
// MultiAIService.ets
// 多AI服务自动切换

import { getAIManager, AIProvider } from '../service/AIManager';
import { BailianService } from '../service/BailianService';
import { ZhipuService } from '../service/ZhipuService';
import { AIErrorHandler } from './AIErrorHandler';
import { AIMessage, AIResponse } from '../service/AIServiceBase';

/**
 * 多AI服务管理器
 */
export class MultiAIService {
  private primaryService: AIMessage[] = [];
  private fallbackServices: AIMessage[] = [];
  private errorHandler: AIErrorHandler;
  private currentServiceIndex: number = 0;

  constructor() {
    this.errorHandler = new AIErrorHandler({
      maxRetries: 2,
      retryDelay: 500,
      enableFallback: true,
      enableCache: false
    });
  }

  /**
   * 配置主服务
   */
  configurePrimary(provider: AIProvider, apiKey: string): void {
    this.primaryService = this.createServiceCall(provider, apiKey);
  }

  /**
   * 配置备用服务
   */
  configureFallbacks(configs: Array<{ provider: AIProvider; apiKey: string }>): void {
    this.fallbackServices = configs.map(config =>
      this.createServiceCall(config.provider, config.apiKey)
    );
  }

  /**
   * 创建服务调用函数
   */
  private createServiceCall(provider: AIProvider, apiKey: string): () => Promise<AIResponse> {
    return async (): Promise<AIResponse> => {
      // 这里简化实现，实际应该根据provider创建不同服务
      initAI(provider, apiKey);
      return getAIManager().chat([]);
    };
  }

  /**
   * 智能调用（自动处理故障转移）
   */
  async smartChat(messages: AIMessage[]): Promise<AIResponse> {
    // 按顺序尝试每个服务
    const allServices = [this.primaryService, ...this.fallbackServices];

    for (let i = this.currentServiceIndex; i < allServices.length; i++) {
      try {
        const response = await this.errorHandler.handleAIError(
          () => allServices[i](messages),
          undefined
        );
        // 成功后重置服务索引
        this.currentServiceIndex = 0;
        return response;
      } catch (error) {
        console.warn(`服务 ${i} 失败，尝试下一个: ${error}`);
        this.currentServiceIndex = i + 1;
      }
    }

    // 所有服务都失败
    return {
      text: '抱歉，所有AI服务暂时都不可用，请稍后再试。',
      error: 'All services unavailable'
    };
  }
}
```

### UI层的错误展示

```typescript
// ErrorDisplay.ets
// 错误展示组件

@Component
export struct AIErrorDisplay {
  @Prop error: string;
  @Prop onRetry: () => void;
  @Prop onFallback: () => void;

  build() {
    Column() {
      // 错误图标
      Text('⚠️')
        .fontSize(48)
        .margin({ bottom: 16 })

      // 错误标题
      Text('AI服务暂时不可用')
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .margin({ bottom: 8 })

      // 错误详情
      Text(this.error)
        .fontSize(14)
        .fontColor('#666')
        .textAlign(TextAlign.Center)
        .margin({ bottom: 24 })

      // 操作按钮
      Row() {
        // 重试按钮
        Button('重试')
          .fontSize(14)
          .height(36)
          .padding({ left: 20, right: 20 })
          .backgroundColor('#007AFF')
          .fontColor('#FFF')
          .borderRadius(18)
          .onClick(() => {
            this.onRetry();
          })

        // 降级按钮
        if (this.onFallback) {
          Button('使用缓存')
            .fontSize(14)
            .height(36)
            .padding({ left: 20, right: 20 })
            .margin({ left: 12 })
            .backgroundColor('#F0F0F0')
            .fontColor('#333')
            .borderRadius(18)
            .onClick(() => {
              this.onFallback();
            })
        }
      }
    }
    .width('100%')
    .padding(32)
    .backgroundColor('#FFF')
    .borderRadius(16)
  }
}
```

### 错误处理最佳实践

| 策略 | 适用场景 | 实现方式 |
|------|---------|---------|
| **重试** | 网络波动、偶发错误 | 指数退避重试 |
| **降级** | 服务不可用 | 切换到备用API |
| **缓存** | 重复请求 | 使用本地缓存 |
| **限流** | 频率超限 | 排队等待 |
| **优雅提示** | 无法恢复 | 友好用户提示 |

### 本节小结

错误处理的关键点：

1. **错误分类**：区分可重试和不可重试的错误
2. **重试机制**：实现指数退避的重试策略
3. **服务降级**：配置多个AI服务，自动切换
4. **缓存策略**：对重复请求使用缓存
5. **用户提示**：提供友好的错误展示

---

## 31.6 AI能力封装成通用组件

### 组件化设计理念

经过前面的学习，我们已经实现了：
- AI服务层封装
- 文本生成组件
- 对话聊天组件
- 错误处理机制

现在，让我们把这些能力封装成**通用组件**，方便在整个应用中复用。

### 创建AI组件库

```
├── ai/
│   ├── service/
│   │   ├── AIServiceBase.ets      # 服务基类
│   │   ├── BailianService.ets     # 百炼服务
│   │   ├── ZhipuService.ets       # 智谱服务
│   │   └── AIManager.ets          # 统一入口
│   ├── component/
│   │   ├── AIWritingComponent.ets # AI写作组件
│   │   ├── AIChatComponent.ets     # AI聊天组件
│   │   ├── AIErrorDisplay.ets     # 错误展示
│   │   └── AItypingIndicator.ets  # 打字指示器
│   ├── util/
│   │   ├── PromptBuilder.ets       # 提示词构建
│   │   └── AIErrorHandler.ets      # 错误处理
│   └── index.ets                   # 导出入口
```

### 创建统一的导出入口

```typescript
// ai/index.ets
// AI能力库统一导出

// 服务类
export { AIServiceBase } from './service/AIServiceBase';
export { AIServiceConfig, AIServiceException, AIErrorType } from './service/AIServiceBase';
export { BailianService } from './service/BailianService';
export { ZhipuService } from './service/ZhipuService';
export { AIManager, initAI, getAIManager, AIProvider } from './service/AIManager';

// 组件
export { AIWritingComponent } from './component/AIWritingComponent';
export { AIChatComponent } from './component/AIChatComponent';
export { AIErrorDisplay } from './component/AIErrorDisplay';
export { AItypingIndicator } from './component/AItypingIndicator';

// 工具类
export { PromptBuilder } from './util/PromptBuilder';
export { AIErrorHandler, ErrorHandleStrategy } from './util/AIErrorHandler';
```

### 使用示例

```typescript
// 在应用中使用AI能力
import {
  initAI,
  AIProvider,
  AIWritingComponent,
  AIChatComponent
} from '@/ai';

// 1. 初始化AI服务（通常在应用入口）
initAI(AIProvider.BAILIAN, 'your-api-key');

// 2. 在页面中使用AI写作组件
@Entry
@Component
struct NoteEditPage {
  @State content: string = '';

  build() {
    Column() {
      // 普通编辑区
      TextArea({ text: this.content })
        .onChange(v => this.content = v)

      // AI写作助手
      AIWritingComponent({ content: $content })
    }
  }
}

// 3. 在页面中使用AI聊天组件
@Entry
@Component
struct ChatPage {
  build() {
    AIChatComponent()
  }
}
```

### 本节小结

组件封装的核心要点：

1. **目录结构清晰**：按功能分类组织代码
2. **统一导出入口**：通过`index.ets`统一导出
3. **类型定义完整**：提供完整的TypeScript类型
4. **使用简单**：一行import即可使用

---

## 31.7 本章成果：把AI能力集成到记事本App中

### 功能回顾

经过这一章的学习，我们已经为记事本应用添加了以下AI能力：

| 功能 | 描述 | 实现章节 |
|------|------|---------|
| AI写作助手 | 优化、续写、总结、翻译、润色 | 31.2 |
| AI对话聊天 | 与AI进行自然对话 | 31.3 |
| 智能提示词 | 构建高质量的AI指令 | 31.4 |
| 错误处理 | 稳定可靠的AI调用 | 31.5 |
| 组件封装 | 可复用的AI组件库 | 31.6 |

### 完整的记事本页面代码

```typescript
// SmartNotepadPage.ets
// 智能记事本完整页面

import {
  initAI,
  AIProvider,
  AIWritingComponent,
  AIChatComponent
} from '@/ai';

@Entry
@Component
struct SmartNotepadPage {
  // 笔记数据
  @State title: string = '';
  @State content: string = '';
  
  // 状态
  @State currentTab: 'edit' | 'chat' = 'edit';
  @State isAIConfigured: boolean = false;
  
  // Tab配置
  private tabs: string[] = ['编辑', 'AI助手'];

  aboutToAppear() {
    // 检查AI配置
    const apiKey = AppStorage.get<string>('ai_api_key');
    if (apiKey) {
      initAI(AIProvider.BAILIAN, apiKey);
      this.isAIConfigured = true;
    }
  }

  build() {
    Column() {
      // 顶部导航
      this.NavigationBar()
      
      // Tab切换
      this.TabBar()
      
      // 内容区域
      if (this.currentTab === 'edit') {
        this.EditArea()
      } else {
        AIChatComponent()
      }
      
      // AI写作助手（编辑模式下显示）
      if (this.currentTab === 'edit' && this.isAIConfigured) {
        AIWritingComponent({ content: this.content })
          .transition({ type: TransitionType.Insert, opacity: 0 })
      }
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F5F5')
  }

  @Builder
  NavigationBar() {
    Row() {
      Button('返回')
        .type(ButtonType.Normal)
        .backgroundColor('transparent')
        .fontColor('#007AFF')
        .onClick(() => router.back())
      
      Blank()
      
      Text(this.title || '新建笔记')
        .fontSize(16)
        .fontWeight(FontWeight.Medium)
        .maxLines(1)
      
      Blank()
      
      Button('保存')
        .type(ButtonType.Normal)
        .backgroundColor('#34C759')
        .fontColor('#FFF')
        .onClick(() => this.saveNote())
    }
    .width('100%')
    .height(50)
    .padding({ left: 16, right: 16 })
    .backgroundColor('#FFF')
  }

  @Builder
  TabBar() {
    Row() {
      ForEach(this.tabs, (tab: string, index: number) => {
        Column() {
          Text(tab)
            .fontSize(14)
            .fontColor(this.currentTab === (index === 0 ? 'edit' : 'chat') ? '#007AFF' : '#666')
            .fontWeight(this.currentTab === (index === 0 ? 'edit' : 'chat') ? FontWeight.Bold : FontWeight.Normal)
          
          Divider()
            .width(40)
            .height(2)
            .backgroundColor('#007AFF')
            .margin({ top: 4 })
            .visibility(this.currentTab === (index === 0 ? 'edit' : 'chat') ? Visibility.Visible : Visibility.Hidden)
        }
        .width('50%')
        .onClick(() => {
          this.currentTab = index === 0 ? 'edit' : 'chat';
        })
      })
    }
    .width('100%')
    .height(44)
    .backgroundColor('#FFF')
  }

  @Builder
  EditArea() {
    Column() {
      // 标题输入
      TextInput({ placeholder: '标题' })
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .height(50)
        .padding({ left: 16, right: 16 })
        .backgroundColor('#FFF')
        .onChange((v: string) => this.title = v)
      
      Divider().color('#EEE')
      
      // 内容输入
      TextArea({ placeholder: '开始记录...' })
        .fontSize(16)
        .layoutWeight(1)
        .padding(16)
        .backgroundColor('#FFF')
        .onChange((v: string) => this.content = v)
    }
    .width('100%')
    .layoutWeight(1)
  }

  /**
   * 保存笔记
   */
  private saveNote(): void {
    // 保存逻辑
    console.info(`保存笔记: ${this.title}`);
    // TODO: 实现保存
  }
}
```

### 成果检验清单

```
✅ 完成清单

□ AI服务层封装
  □ AIServiceBase基类
  □ 百炼服务实现
  □ 智谱服务实现
  □ 统一管理器

□ 文本生成能力
  □ 优化表达
  □ 续写内容
  □ 总结要点
  □ 翻译内容
  □ 润色文案

□ 对话聊天能力
  □ 消息列表展示
  □ 实时输入
  □ 加载状态
  □ 错误处理

□ 提示词工程
  □ PromptBuilder工具
  □ 常用模板

□ 错误处理
  □ 重试机制
  □ 服务降级
  □ 优雅提示

□ 组件封装
  □ AIWritingComponent
  □ AIChatComponent
  □ AIErrorDisplay
```

### 下一章预告

这一章我们成功将AI能力集成到了记事本应用中。

下一章我们将学习**多模态能力实战**，包括：
- 图像识别与分析
- 图文生成
- 语音转文字
- 让你的App"看得见、听得懂"

准备好迎接AI的更多能力吧！

---

## 本章成果清单

通过本章学习，你已经达成以下学习目标：

- ✅ 封装统一的AI服务层，支持多平台切换
- ✅ 实现文本生成功能，优化、续写、总结、翻译、润色
- ✅ 实现AI对话聊天功能
- ✅ 掌握提示词工程的核心技巧
- ✅ 建立完善的错误处理和降级机制
- ✅ 将AI能力封装成可复用组件
- ✅ 在记事本应用中成功集成AI能力

**下一步**：继续第32章，学习多模态能力实战。

---

> **📚 延伸阅读**
>
> - HarmonyOS网络开发文档：https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/
> - 百炼API文档：https://help.aliyun.com/zh/dashscope/
> - 提示词工程指南：https://platform.openai.com/docs/guides/prompt-engineering
