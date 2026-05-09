# 第30章 申请大模型API（手把手实操）

> **学习目标**：完成API申请，拿到调用凭证，能够在代码中成功调用AI能力。

---

上一章我们学习了AI大模型的基础知识，理解了它能做什么、适合什么场景。从这一章开始，我们进入**实战环节**。

你有没有想过，ChatGPT、文心一言这些产品背后的AI能力，其实可以像"点外卖"一样，通过简单的API调用，直接嵌入到你的应用里？

这一章，我就手把手教你**申请三个主流AI平台的API**：阿里云百炼、百度智能云、智谱GLM。跟着做，你就能拿到属于自己的AI"通行证"。

---

## 30.1 API是什么：用订外卖来类比

### 从"做饭"到"点外卖"

在正式申请之前，我们需要先理解一个核心概念——**API**。

**API的全程是Application Programming Interface**，翻译过来就是"应用程序编程接口"。听起来很技术化，但它的原理其实和生活中很多事情是相通的。

让我用一个最贴近生活的例子来解释——**订外卖**。

### 订外卖的流程

回想一下你平时是怎么订外卖的：

**第一步**：打开外卖App（美团、饿了么等）

**第二步**：浏览餐厅列表，选择你想吃的店

**第三步**：浏览菜单，选择你想吃的菜品

**第四步**：把菜品加入购物车，点击下单

**第五步**：填写配送地址和联系方式

**第六步**：付款，等待骑手送餐

**第七步**：收到外卖，享受美食

### API的对应关系

如果我们把这个流程和API调用对应起来，会发现一个有趣的映射：

| 订外卖 | API调用 | 说明 |
|--------|---------|------|
| 外卖App | AI平台（如百炼） | 提供服务的平台 |
| 餐厅列表 | API文档 | 告诉你有哪些能力可用 |
| 菜单 | 接口列表 | 具体的API端点 |
| 点菜下单 | 发送请求 | 调用API的过程 |
| 菜品 | 参数（Prompt） | 你输入的内容 |
| 外卖 | 响应（Response） | AI返回的结果 |
| 配送费 | API费用 | 按调用量计费 |

### 什么是"HTTP请求"

API调用的本质是通过**HTTP协议**发送网络请求。HTTP（HyperText Transfer Protocol）是互联网数据传输的基础协议，就像快递公司使用的运输网络。

一次API调用通常包含以下几个部分：

```
请求结构：
┌─────────────────────────────────────────┐
│  方法：POST                              │  ← 告诉服务器要做什么
├─────────────────────────────────────────┤
│  地址：https://api.example.com/chat     │  ← 要访问的接口
├─────────────────────────────────────────┤
│  头部：                                  │  ← 附加信息（如认证）
│    Authorization: Bearer your-api-key   │
│    Content-Type: application/json       │
├─────────────────────────────────────────┤
│  请求体：                                │  ← 具体内容
│    {                                    │
│      "prompt": "你好，请介绍一下自己",   │
│      "max_tokens": 1000                 │
│    }                                    │
└─────────────────────────────────────────┘

响应结构：
┌─────────────────────────────────────────┐
│  状态码：200 OK                         │  ← 请求是否成功
├─────────────────────────────────────────┤
│  响应体：                               │
│    {                                    │
│      "text": "你好！我是XX AI...",      │
│      "usage": {                         │
│        "tokens": 150                    │
│      }                                 │
│    }                                    │
└─────────────────────────────────────────┘
```

### 状态码的含义

HTTP状态码是服务器对请求结果的反馈：

| 状态码 | 含义 | 说明 |
|--------|------|------|
| 200 | 成功 | 请求正常处理并返回结果 |
| 400 | 请求错误 | 输入参数有问题 |
| 401 | 未授权 | API Key无效或缺失 |
| 403 | 禁止访问 | 没有权限访问该API |
| 429 | 请求过多 | 调用频率超限，需降频 |
| 500 | 服务器错误 | 服务端出了问题 |
| 503 | 服务不可用 | 服务暂时维护中 |

### cURL：命令行下的API测试工具

在学习申请API之前，先介绍一个非常实用的工具——**cURL**。

cURL是一个通过URL传输数据的命令行工具，几乎所有操作系统都自带。你可以用它来快速测试API是否正常工作。

**cURL的基本语法**：

```bash
curl -X POST "API地址" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"prompt": "你好"}'
```

- `-X POST`：指定请求方法为POST
- `-H`：添加请求头
- `-d`：添加请求体数据

**在HarmonyOS中使用fetch调用API**：

```typescript
// 简化示例
async function callAI(prompt: string): Promise<string> {
  const response = await fetch("https://api.example.com/chat", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      prompt: prompt,
      max_tokens: 1000
    })
  });
  
  const data = await response.json();
  return data.text;
}
```

### 为什么选择这三个平台

国内做AI API服务的平台有很多，我选择教你这三个：

| 平台 | 特点 | 推荐理由 |
|------|------|---------|
| **阿里云百炼** | 阿里系产品 | 生态完善、性能稳定、新用户优惠大 |
| **百度智能云** | 文心一言系列 | 中文能力强、企业级服务成熟 |
| **智谱GLM** | 学术背景出身 | 开源友好、清华大学技术支持 |

三选一或三者都用都可以，根据你的需求来决定。

### 本节小结

API就像一个"智能外卖系统"：你发送请求（点菜），AI处理并返回结果（送餐）。理解了这个对应关系，你就理解了API调用的本质。

---

## 30.2 如何申请阿里云百炼API（详细步骤）

### 阿里云百炼是什么

**阿里云百炼**（原阿里云灵积）是阿里云推出的大模型服务平台，整合了通义千问等多种大模型能力。它提供了稳定、可靠的API服务，特别适合国内开发者使用。

**百炼的特点**：
- 整合多个模型，统一接口调用
- 按Token计费，透明度高
- 新用户有免费额度
- 与阿里云其他服务集成方便

### 申请前的准备

在开始申请之前，你需要准备好：

1. **阿里云账号**：如果没有，需要先注册
2. **实名认证**：国内API服务必须完成实名
3. **信用卡/支付宝**：用于支付API费用（也可使用阿里云积分）

### 详细申请步骤

#### 第一步：访问百炼平台

打开浏览器，访问百炼平台地址：

```
https://bailian.console.aliyun.com/
```

登录你的阿里云账号后，你会看到百炼平台的主界面。

#### 第二步：完成实名认证

如果你的账号还没有完成实名认证，系统会引导你完成。根据阿里云的要求，个人用户和企业用户需要提交不同的认证材料：

**个人认证**：
- 身份证正反面照片
- 人脸核验

**企业认证**：
- 企业营业执照
- 法人身份证
- 对公账户验证

#### 第三步：充值或领取免费额度

百炼平台为新用户提供免费试用额度。点击左侧菜单的**"费用"**，查看你的账户余额和免费额度：

```
免费额度说明：
- 新用户首月赠送：100元代金券
- 每月固定额度：部分模型有免费调用量
- 免费额度用完后：按量付费
```

**充值方式**：
- 支付宝
- 信用卡/借记卡
- 阿里云账户余额

> 💡 **小贴士**：建议先使用免费额度测试，熟悉后再决定充值金额。

#### 第四步：创建API Key

这是最关键的一步！

1. 点击左侧菜单的**"API-KEY管理"**

2. 点击**"创建API-KEY"**按钮

3. 在弹出窗口中填写：
   - API-KEY名称：如"我的HarmonyOS应用"
   - 描述（可选）：这个Key的用途

4. 点击**"确认"**

5. **重要**：系统会显示你的API Key，**它只会显示这一次**！

```
⚠️ 安全提示：
复制并妥善保存你的API Key！
关闭页面后将无法再次查看，只能重新创建新的。
```

#### 第五步：获取模型调用地址

不同模型的API地址不同。百炼平台提供了统一的入口地址：

```
基础URL：https://dashscope.aliyuncs.com/api/v1
```

常用的几个接口：

| 模型 | 接口地址 | 说明 |
|------|---------|------|
| 通义千问Turbo | /services/aigc/text-generation/generation | 文本生成 |
| 通义千问Plus | /services/aigc/text-generation/generation | 增强版 |
| 通义万相（图像） | /services/aigc/image-generation/text2image | 文生图 |

### 代码示例：调用百炼API

下面是一个调用百炼API的完整示例代码（以HarmonyOS/ArkTS为例）：

```typescript
import http from '@ohos.net.http';

// 百炼API配置
const DASHSCOPE_BASE_URL = 'https://dashscope.aliyuncs.com/api/v1';
const API_KEY = 'your-api-key-here'; // 替换为你的API Key

// 调用通义千问
async function callQWen(prompt: string): Promise<string> {
  // 创建HTTP请求
  let httpRequest = http.createHttp();
  
  // 请求地址
  const url = `${DASHSCOPE_BASE_URL}/services/aigc/text-generation/generation`;
  
  // 请求选项
  const options: http.HttpRequestOptions = {
    method: http.RequestMethod.POST,
    header: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    extraData: JSON.stringify({
      model: 'qwen-turbo',  // 或 'qwen-plus'
      input: {
        messages: [
          {
            role: 'user',
            content: prompt
          }
        ]
      },
      parameters: {
        max_tokens: 1000,
        temperature: 0.7,
        result_format: 'message'
      }
    })
  };
  
  try {
    // 发送请求
    const response = await httpRequest.request(url, options);
    
    // 解析响应
    if (response.responseCode === 200) {
      const result = JSON.parse(response.result as string);
      // 返回AI的回复
      return result.output.choices[0].message.content;
    } else {
      // 处理错误
      console.error(`请求失败: ${response.responseCode}`);
      console.error(`错误信息: ${response.result}`);
      return '抱歉，AI服务暂时不可用。';
    }
  } catch (error) {
    console.error(`请求异常: ${JSON.stringify(error)}`);
    return '抱歉，AI服务暂时不可用。';
  } finally {
    // 关闭请求
    httpRequest.destroy();
  }
}
```

### 费用说明

百炼平台的计费方式非常透明。以下是部分模型的价格（仅供参考，以官网最新价格为准）：

| 模型 | 输入价格 | 输出价格 | 单位 |
|------|---------|---------|------|
| 通义千问Turbo | ¥0.002 | ¥0.006 | 千Token |
| 通义千问Plus | ¥0.02 | ¥0.06 | 千Token |
| 通义千问Max | ¥0.1 | ¥0.3 | 千Token |

> 💡 **成本估算**：调用一次通义千问Turbo处理一段1000字的中文文本，大约花费 ¥0.01（1分钱）。

### 本节小结

申请阿里云百炼API的步骤：
1. 访问百炼平台并登录
2. 完成实名认证
3. 查看免费额度或充值
4. 创建API Key（**记得保存！**）
5. 了解模型和接口地址

---

## 30.3 如何申请百度智能云API

### 百度智能云是什么

**百度智能云**是百度推出的云服务平台，其中最知名的AI能力就是**文心一言**（ERNIE Bot）系列模型。文心一言在中文理解方面表现尤为出色，特别适合面向国内用户的产品。

**文心一言的特点**：
- 中文理解能力强
- 接入简单，文档详尽
- 企业级服务成熟
- 多个模型版本可选

### 申请前的准备

1. **百度账号**：用于登录百度智能云
2. **实名认证**：必须完成才能使用付费服务

### 详细申请步骤

#### 第一步：访问百度智能云

打开浏览器，访问：

```
https://console.bce.baidu.com/
```

登录后，点击顶部导航的**"产品"**，在搜索框中输入**"文心一言"**或**"千帆"**，选择**"千帆大模型平台"**。

#### 第二步：进入千帆控制台

千帆大模型平台是百度的大模型一站式服务平台。点击进入后，你会看到：

```
千帆大模型平台功能：
- 模型广场：浏览和试用各种模型
- API服务：获取API调用凭证
- 工作流：可视化编排AI流程
- 成本中心：查看费用明细
```

#### 第三步：领取免费资源

新用户可以领取免费资源包：

1. 点击左侧菜单**"费用"** → **"资源包管理"**

2. 查看是否有可领取的免费资源：
   - 文心一言ERNIE-4.0：部分免费调用量
   - ERNIE-3.5-8K：免费额度较大
   - ERNIE-Speed：免费使用

3. 点击**"领取"**或**"试用"**按钮

#### 第四步：创建应用获取AppID

要调用百度的AI API，需要先创建一个"应用"：

1. 点击左侧菜单**"应用接入"**

2. 点击**"创建应用"**

3. 填写应用信息：
   - 应用名称：如"我的鸿蒙App"
   - 应用类型：选择"通用应用"
   - 描述：简要说明应用用途

4. 点击**"确认创建"**

5. 创建成功后，你会看到：
   ```
   AppID: 123456789
   API Key: xxxx-xxxx-xxxx-xxxx
   Secret Key: xxxx-xxxx-xxxx-xxxx
   ```

> ⚠️ **重要**：API Key和Secret Key都需要妥善保存！

#### 第五步：获取Access Token

百度的API调用需要使用Access Token，而Access Token是通过API Key和Secret Key换取的。这个过程叫做**"鉴权"**。

**获取Access Token的方法**：

1. 使用API Key和Secret Key发送请求
2. 换取Access Token（有效期30天）
3. 使用Access Token调用AI接口

```typescript
// 百度Access Token获取（示例）
async function getBaiduAccessToken(): Promise<string> {
  const apiKey = 'your-api-key';
  const secretKey = 'your-secret-key';
  
  // 发送请求获取Token
  const response = await fetch(
    `https://aip.baidubce.com/oauth/2.0/token?grant_type=client_credentials&client_id=${apiKey}&client_secret=${secretKey}`
  );
  
  const data = await response.json();
  return data.access_token;
}
```

### 代码示例：调用文心一言API

```typescript
import http from '@ohos.net.http';

// 百度AI配置
let accessToken: string = '';

// 初始化：获取Access Token
async function initBaiduAI(): Promise<void> {
  const apiKey = 'your-api-key';
  const secretKey = 'your-secret-key';
  
  const url = `https://aip.baidubce.com/oauth/2.0/token?grant_type=client_credentials&client_id=${apiKey}&client_secret=${secretKey}`;
  
  let httpRequest = http.createHttp();
  const response = await httpRequest.request(url, {
    method: http.RequestMethod.GET
  });
  
  const data = JSON.parse(response.result as string);
  accessToken = data.access_token;
  
  httpRequest.destroy();
}

// 调用文心一言
async function callERNIE(prompt: string): Promise<string> {
  // 确保Token已初始化
  if (!accessToken) {
    await initBaiduAI();
  }
  
  const url = `https://aip.baidubce.com/rpc/2.0/ai_custom/v1/wenxinworkshop/chat/completions?access_token=${accessToken}`;
  
  let httpRequest = http.createHttp();
  
  const options: http.HttpRequestOptions = {
    method: http.RequestMethod.POST,
    header: {
      'Content-Type': 'application/json'
    },
    extraData: JSON.stringify({
      messages: [
        {
          role: 'user',
          content: prompt
        }
      ]
    })
  };
  
  try {
    const response = await httpRequest.request(url, options);
    
    if (response.responseCode === 200) {
      const result = JSON.parse(response.result as string);
      return result.result;
    } else {
      console.error(`请求失败: ${response.responseCode}`);
      return '抱歉，AI服务暂时不可用。';
    }
  } catch (error) {
    console.error(`请求异常: ${JSON.stringify(error)}`);
    return '抱歉，AI服务暂时不可用。';
  } finally {
    httpRequest.destroy();
  }
}
```

### 费用说明

百度文心一言的定价（仅供参考）：

| 模型 | 定价 | 说明 |
|------|------|------|
| ERNIE-4.0 | ¥0.12/千Token | 最强模型 |
| ERNIE-3.5-8K | ¥0.012/千Token | 性价比之选 |
| ERNIE-Speed | ¥0.004/千Token | 高速响应 |

### 本节小结

申请百度智能云API的步骤：
1. 访问百度智能云，进入千帆平台
2. 完成实名认证
3. 领取免费资源包
4. 创建应用，获取API Key和Secret Key
5. 通过鉴权获取Access Token
6. 使用Token调用AI接口

---

## 30.4 如何申请智谱GLM API

### 智谱GLM是什么

**智谱GLM**（General Language Model）是由智谱AI开发的大语言模型，对标OpenAI的GPT系列。智谱AI源自清华大学技术支持，在学术圈有很高的认可度。

**GLM的特点**：
- 开源友好，有多个开源版本
- 中文场景优化较好
- 学术背景深厚
- 提供ChatGLM系列开源模型

### 申请前的准备

1. **智谱AI账号**：访问 https://open.bigmodel.cn 注册
2. **实名认证**：国内服务需要实名

### 详细申请步骤

#### 第一步：访问智谱开放平台

打开浏览器，访问：

```
https://open.bigmodel.cn/
```

点击右上角的**"登录/注册"**按钮，完成账号创建和登录。

#### 第二步：完成实名认证

点击头像 → **"个人中心"** → **"认证中心"**

按提示完成实名认证，个人开发者通常只需要身份证认证。

#### 第三步：查看免费额度

智谱为新用户提供免费试用额度：

1. 登录后，点击左侧菜单**"用量"**

2. 查看**"赠送额度"**：
   - GLM-4：免费额度
   - GLM-4V（多模态）：免费额度
   - ChatGLM3-6B：完全免费

3. 免费额度用完后需要充值

#### 第四步：创建API Key

1. 点击左侧菜单**"API Keys"**

2. 点击**"创建API Key"**

3. 填写名称：
   - Key名称：如"HarmonyOS开发"
   - 描述（可选）

4. 点击**"确认"**

5. 系统会显示API Key，**同样只会显示一次**！

```
⚠️ 安全提示：
请立即复制并保存你的API Key！
它不会再次显示，忘记后只能重新创建。
```

#### 第五步：了解API接口

智谱的API接口简洁清晰：

| 模型 | 模型名称 | 适用场景 |
|------|---------|---------|
| GLM-4 | glm-4 | 最强能力 |
| GLM-4V | glm-4v | 图文理解 |
| GLM-3-Turbo | glm-3-turbo | 性价比 |

**API基础地址**：

```
https://open.bigmodel.cn/api/paas/v4/
```

### 代码示例：调用GLM API

```typescript
import http from '@ohos.net.http';

// 智谱AI配置
const ZHIPU_API_URL = 'https://open.bigmodel.cn/api/paas/v4/chat/completions';
const API_KEY = 'your-api-key-here'; // 替换为你的API Key

// 调用GLM
async function callGLM(prompt: string): Promise<string> {
  let httpRequest = http.createHttp();
  
  const options: http.HttpRequestOptions = {
    method: http.RequestMethod.POST,
    header: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    extraData: JSON.stringify({
      model: 'glm-4',
      messages: [
        {
          role: 'user',
          content: prompt
        }
      ],
      max_tokens: 1000,
      temperature: 0.7
    })
  };
  
  try {
    const response = await httpRequest.request(ZHIPU_API_URL, options);
    
    if (response.responseCode === 200) {
      const result = JSON.parse(response.result as string);
      return result.choices[0].message.content;
    } else {
      console.error(`请求失败: ${response.responseCode}`);
      return '抱歉，AI服务暂时不可用。';
    }
  } catch (error) {
    console.error(`请求异常: ${JSON.stringify(error)}`);
    return '抱歉，AI服务暂时不可用。';
  } finally {
    httpRequest.destroy();
  }
}
```

### 费用说明

智谱GLM的定价（仅供参考）：

| 模型 | 输入价格 | 输出价格 | 单位 |
|------|---------|---------|------|
| GLM-4 | ¥0.1 | ¥0.1 | 千Token |
| GLM-3-Turbo | ¥0.001 | ¥0.001 | 千Token |

### 三平台对比总结

| 平台 | 申请难度 | 中文能力 | 费用 | 开源支持 |
|------|---------|---------|------|---------|
| 阿里云百炼 | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 部分 |
| 百度智能云 | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | 部分 |
| 智谱GLM | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 丰富 |

> ⭐越多表示该项越好

### 本节小结

申请智谱GLM API的步骤：
1. 访问智谱开放平台并注册
2. 完成实名认证
3. 查看免费额度
4. 创建API Key（**记得保存！**）
5. 使用API Key直接调用

---

## 30.5 API Key的安全管理

### 为什么API Key如此重要

API Key就像是打开AI能力的**钥匙**。拥有你的API Key，就等于拥有使用你账户资源的权限。因此，API Key的安全管理至关重要。

### 常见的安全风险

#### 风险一：Key泄露

如果API Key被泄露，可能导致：

- **费用损失**：他人使用你的Key调用API，消耗你的额度
- **数据泄露**：某些API调用可能涉及隐私数据
- **账户风险**：可能被用于非法用途

#### 风险二：Key滥用

即使Key没有泄露，不当使用也可能带来问题：

- **请求过于频繁**：触发API服务的频率限制
- **费用失控**：缺乏监控导致费用暴增
- **服务中断**：被平台封禁

### 安全最佳实践

#### 实践一：绝对不要硬编码

**❌ 错误的做法**：

```typescript
// 绝对不要这样做！
const API_KEY = 'sk-xxxxxxxxxxxxxxxxxxxxxxxx';
```

**✅ 正确的做法**：

```typescript
// 从环境变量读取
const API_KEY = AppStorage.get<string>('api_key');
```

在HarmonyOS中，可以使用以下方式管理敏感信息：

```typescript
// 方式1：使用AppStorage
AppStorage.setOrCreate('api_key', 'your-key-here');

// 方式2：从配置文件读取（配置文件不提交到代码仓库）
import Configuration from '@ohos.app.ability.ConfigurationConstant';

let context = getContext(this);
let apiKey = context.abilityInfo.bundleName; // 从安全位置获取
```

#### 实践二：使用密钥管理服务

对于企业级应用，建议使用专门的密钥管理服务：

| 服务 | 平台 | 说明 |
|------|------|------|
| 阿里云KMS | 阿里云 | 与百炼无缝集成 |
| 百度BCC | 百度云 | 企业级密钥管理 |
| 智谱 | 自带 | 基础密钥管理 |

**示例：使用阿里云KMS**

```typescript
// 伪代码示例
import kms from '@aliyun/kms';

async function getSecureApiKey(): Promise<string> {
  // 从KMS获取解密后的Key
  const decrypted = await kms.decrypt('your-encrypted-key-name');
  return decrypted.plaintext;
}
```

#### 实践三：设置调用限制

在API网关或应用层面设置调用频率限制：

```typescript
// 请求频率限制示例
class RateLimiter {
  private maxRequests: number = 60; // 每分钟最多60次
  private windowMs: number = 60000; // 时间窗口60秒
  private requests: number[] = [];
  
  canMakeRequest(): boolean {
    const now = Date.now();
    // 清理过期的请求记录
    this.requests = this.requests.filter(time => now - time < this.windowMs);
    
    if (this.requests.length >= this.maxRequests) {
      return false;
    }
    
    this.requests.push(now);
    return true;
  }
}

const limiter = new RateLimiter();

// 在调用API前检查
async function safeCallAI(prompt: string): Promise<string> {
  if (!limiter.canMakeRequest()) {
    return '请求过于频繁，请稍后再试。';
  }
  return callAI(prompt);
}
```

#### 实践四：监控和告警

建立费用监控和异常告警机制：

```typescript
// 简单的使用量监控
class UsageMonitor {
  private dailyBudget: number = 10; // 每日预算10元
  private dailyUsage: number = 0;
  private lastReset: Date = new Date();
  
  async recordUsage(inputTokens: number, outputTokens: number): Promise<void> {
    // 重置每日计数
    const today = new Date();
    if (today.getDate() !== this.lastReset.getDate()) {
      this.dailyUsage = 0;
      this.lastReset = today;
    }
    
    // 计算费用（假设价格）
    const cost = (inputTokens + outputTokens) * 0.00001; // 简化计算
    this.dailyUsage += cost;
    
    // 检查是否超预算
    if (this.dailyUsage > this.dailyBudget) {
      await this.sendAlert('每日预算即将超支！');
    }
  }
  
  private async sendAlert(message: string): Promise<void> {
    // 发送告警通知
    console.warn(`[告警] ${message}`);
    // 可以接入短信、邮件、企业微信等通知渠道
  }
}
```

#### 实践五：定期轮换Key

定期更换API Key可以降低泄露风险：

```
建议的轮换周期：
- 开发环境：每月轮换
- 生产环境：每季度轮换，或发现异常时立即轮换
```

### Git提交安全检查

在使用Git管理代码时，添加安全检查防止Key泄露：

**安装pre-commit钩子**：

```bash
# 在项目根目录创建.pre-commit-config.yaml
# 添加以下内容
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: detect-secrets
```

**手动检查**：

```bash
# 在提交前运行
grep -r "api_key\|API_KEY\|secret" --include="*.ts" --include="*.js" .
```

### 本节小结

API Key安全管理的要点：

1. **绝不硬编码**：使用环境变量或密钥管理服务
2. **设置限制**：频率限制和费用预算
3. **监控告警**：及时发现异常
4. **定期轮换**：降低泄露风险
5. **Git检查**：防止意外提交Key

---

## 30.6 测试API是否正常工作

### 为什么需要测试

申请到API Key后，不要急于集成到应用中。先用简单的测试验证Key是否有效、服务是否正常，可以避免后续排查很多不必要的麻烦。

### 测试方法一：使用cURL命令行

最简单直接的方法是用cURL测试：

#### 测试阿里云百炼

```bash
curl -X POST https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "qwen-turbo",
    "input": {
      "messages": [
        {
          "role": "user",
          "content": "请用一句话介绍自己"
        }
      ]
    },
    "parameters": {
      "result_format": "message"
    }
  }'
```

**正常响应的样子**：

```json
{
  "output": {
    "choices": [
      {
        "finish_reason": "stop",
        "message": {
          "role": "assistant",
          "content": "你好！我是通义千问，由阿里云开发的大型语言模型，我可以帮助您回答问题、创作文字、提供信息等。"
        }
      }
    ],
    "request_id": "12345678-1234-1234-1234-123456789012"
  },
  "usage": {
    "input_tokens": 20,
    "output_tokens": 35,
    "total_tokens": 55
  }
}
```

#### 测试百度文心一言

```bash
# 先获取Access Token
curl -X POST 'https://aip.baidubce.com/oauth/2.0/token?grant_type=client_credentials&client_id=YOUR_API_KEY&client_secret=YOUR_SECRET_KEY'

# 使用Token调用API
curl -X POST 'https://aip.baidubce.com/rpc/2.0/ai_custom/v1/wenxinworkshop/chat/completions?access_token=YOUR_ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "messages": [
      {
        "role": "user",
        "content": "请用一句话介绍自己"
      }
    ]
  }'
```

#### 测试智谱GLM

```bash
curl -X POST https://open.bigmodel.cn/api/paas/v4/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "glm-4",
    "messages": [
      {
        "role": "user",
        "content": "请用一句话介绍自己"
      }
    ]
  }'
```

### 测试方法二：使用在线工具

如果没有安装cURL或命令行不熟练，可以使用在线API测试工具：

| 工具 | 网址 | 特点 |
|------|------|------|
| Apifox | apifox.cn | 中文界面，功能强大 |
| Postman | postman.com | 国际主流工具 |
| Hoppscotch | hoppscotch.io | 轻量级网页版 |

**使用Apifox测试的步骤**：

1. 新建一个HTTP项目
2. 创建请求：
   - 请求方法：POST
   - 请求URL：API地址
   - 请求头：添加Content-Type和Authorization
   - 请求体：JSON格式的请求参数
3. 点击"发送"查看响应

### 测试方法三：在HarmonyOS中测试

在开发HarmonyOS应用时，可以先写一个简单的测试页面：

```typescript
// TestAIAPI.ets - API测试页面
@Entry
@Component
struct TestAIAPI {
  @State responseText: string = '点击按钮开始测试';
  @State isLoading: boolean = false;
  
  // 你的API Key（仅用于测试，生产环境请从安全位置获取）
  private apiKey = 'your-api-key-here';
  
  async testAPI() {
    this.isLoading = true;
    this.responseText = '正在测试...';
    
    try {
      // 测试百炼API
      const result = await this.callBailian('请用一句话介绍自己');
      this.responseText = `测试成功！\n\n响应内容：\n${result}`;
    } catch (error) {
      this.responseText = `测试失败：\n${JSON.stringify(error)}`;
    } finally {
      this.isLoading = false;
    }
  }
  
  async callBailian(prompt: string): Promise<string> {
    let httpRequest = http.createHttp();
    
    try {
      const response = await httpRequest.request(
        'https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation',
        {
          method: http.RequestMethod.POST,
          header: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.apiKey}`
          },
          extraData: JSON.stringify({
            model: 'qwen-turbo',
            input: {
              messages: [{ role: 'user', content: prompt }]
            },
            parameters: {
              result_format: 'message'
            }
          })
        }
      );
      
      if (response.responseCode === 200) {
        const data = JSON.parse(response.result as string);
        return data.output.choices[0].message.content;
      } else {
        throw new Error(`HTTP ${response.responseCode}: ${response.result}`);
      }
    } finally {
      httpRequest.destroy();
    }
  }
  
  build() {
    Column() {
      Text('AI API 测试工具')
        .fontSize(24)
        .fontWeight(FontWeight.Bold)
        .margin({ bottom: 20 })
      
      Button('开始测试')
        .width('80%')
        .height(50)
        .onClick(() => this.testAPI())
        .disabled(this.isLoading)
      
      if (this.isLoading) {
        LoadingProgress()
          .width(50)
          .height(50)
          .margin({ top: 20 })
      }
      
      Text(this.responseText)
        .width('90%')
        .fontSize(16)
        .textAlign(TextAlign.Start)
        .margin({ top: 20 })
        .padding(10)
        .backgroundColor('#F5F5F5')
        .borderRadius(8)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .padding(20)
  }
}
```

### 常见错误排查

测试过程中可能遇到的错误及解决方案：

| 错误信息 | 可能原因 | 解决方案 |
|----------|---------|---------|
| 401 Unauthorized | API Key无效或过期 | 检查Key是否正确，是否被禁用 |
| 403 Forbidden | 权限不足 | 确认API Key有对应服务的权限 |
| 429 Too Many Requests | 请求频率超限 | 降低请求频率，等待后重试 |
| 500 Internal Server Error | 服务器内部错误 | 稍后重试，或联系客服 |
| Connection Timeout | 网络连接超时 | 检查网络，或使用代理 |

### 测试清单

完成API测试后，请确认以下项目：

```
□ API Key格式正确
□ Authorization头部设置正确
□ 请求体格式符合API要求
□ 能收到正常响应（非错误）
□ 响应内容符合预期
□ Token消耗在正常范围
```

### 本节小结

测试API是开发前的重要一步：

1. **命令行测试**：使用cURL快速验证
2. **在线工具**：使用Apifox等可视化工具
3. **应用内测试**：在HarmonyOS中编写测试页面
4. **错误排查**：根据错误信息定位问题

---

## 30.7 本章成果：手握3个AI API的调用能力

### 知识点回顾

经过这一章的学习，你已经掌握了：

**1. API基础概念**
- API = 应用程序编程接口
- 类比：API就像订外卖
- HTTP请求的组成：URL、请求方法、请求头、请求体

**2. 阿里云百炼API申请**
- 访问 bailian.console.aliyun.com
- 完成实名认证和充值
- 创建API Key（记得保存！）
- 使用Bearer Token认证

**3. 百度智能云API申请**
- 访问 console.bce.baidu.com → 千帆平台
- 创建应用获取API Key和Secret Key
- 通过OAuth获取Access Token
- 使用Token调用API

**4. 智谱GLM API申请**
- 访问 open.bigmodel.cn
- 实名认证并查看免费额度
- 创建API Key
- 直接使用API Key认证

**5. API Key安全管理**
- 绝对不要硬编码
- 使用环境变量或KMS
- 设置调用频率限制
- 建立监控和告警机制

**6. API测试方法**
- cURL命令行测试
- Apifox等在线工具
- 应用内测试页面
- 常见错误排查

### 成果检验

现在你应该能够：

| 技能 | 自测问题 | 完成情况 |
|------|---------|---------|
| 理解API | 能否用自己的话解释API是什么？ | ☐ |
| 申请百炼 | 能否成功调用百炼API？ | ☐ |
| 申请百度 | 能否获取Access Token？ | ☐ |
| 申请智谱 | 能否直接用API Key调用？ | ☐ |
| 安全管理 | 是否知道如何保护API Key？ | ☐ |
| 测试能力 | 能否用cURL测试API？ | ☐ |

### 你的AI"工具箱"

完成本章学习后，你已经拥有了：

```
AI能力工具箱：
┌─────────────────────────────────────────┐
│  ✅ 阿里云百炼 API Key：______________   │
│     模型：通义千问Turbo/Plus             │
│                                         │
│  ✅ 百度智能云 API Key：______________   │
│     模型：文心一言ERNIE-3.5/4.0         │
│                                         │
│  ✅ 智谱GLM API Key：______________      │
│     模型：GLM-4 / GLM-3-Turbo           │
└─────────────────────────────────────────┘
```

> 💡 **下一步建议**：选择其中一个API，在HarmonyOS应用中完成一次完整的调用测试。

### 下一章预告

拿到API Key只是第一步。下一章我们将学习**如何在HarmonyOS应用中调用这些AI能力**，包括：

- 封装统一的AI服务层
- 处理网络请求和错误
- 实现对话历史管理
- 优化性能和体验

准备好你的开发环境，我们下一章见！

---

## 本章成果清单

通过本章学习，你已经达成以下学习目标：

- ✅ 理解API和HTTP请求的基本概念
- ✅ 成功申请阿里云百炼API并获取凭证
- ✅ 成功申请百度智能云API并获取凭证
- ✅ 成功申请智谱GLM API并获取凭证
- ✅ 掌握API Key的安全管理方法
- ✅ 能够测试API是否正常工作
- ✅ 拥有调用3个主流AI平台的能力

**下一步**：继续第31章，学习在HarmonyOS应用中调用AI能力。

---

> **📚 延伸阅读**
>
> - 阿里云百炼官方文档：https://help.aliyun.com/zh/dashscope/
> - 百度千帆平台文档：https://cloud.baidu.com/doc/WENXINWORKSHOP/index.html
> - 智谱AI开放平台文档：https://open.bigmodel.cn/dev/api
