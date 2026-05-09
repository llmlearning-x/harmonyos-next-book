# 第33章 设备端AI与轻量化模型

> **学习目标**：了解端侧AI，让App离线也能智能运行。

---

前面的章节中，我们学会了如何调用云端AI能力——图像理解、语音识别、文本生成等功能都依赖网络连接。但你有没有想过：**如果网络不好、甚至没有网络的时候，你的App还能智能吗？**

这一章，我们要探索另一个重要方向：**设备端AI（Edge AI）**——把AI能力直接部署到手机本地，让App即使在离线状态下也能提供智能服务。

---

## 33.1 端侧AI vs 云端AI：各有什么优劣

### 什么是端侧AI

**端侧AI**（Edge AI）指的是在用户设备本地（如手机、平板、智能手表）上运行的人工智能模型和技术。与传统的云端AI不同，端侧AI不需要将数据传输到远程服务器，所有计算都在本地完成。

```
┌─────────────────────────────────────────────────────────────┐
│                    AI 部署位置对比                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   云端 AI                          端侧 AI                   │
│   ┌─────────┐                      ┌─────────┐             │
│   │  用户设备 │                      │  用户设备 │             │
│   │  手机 📱  │                      │  手机 📱  │             │
│   └────┬────┘                      └────┬────┘             │
│        │                                  │                  │
│        │ 网络请求                          │ 本地计算          │
│        ↓                                  ↓                  │
│   ┌─────────┐                      ┌─────────┐             │
│   │ 云服务器 │                      │ 本地模型 │             │
│   │ 🖥️ 数据中心 │                      │ 💾 模型文件 │             │
│   └─────────┘                      └─────────┘             │
│                                                             │
│   数据传输 ──────────────────────→ 零数据传输               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 核心差异对比

| 对比维度 | 云端AI | 端侧AI |
|---------|--------|--------|
| **计算位置** | 远程云服务器 | 用户设备本地 |
| **网络依赖** | 必须有网络 | 可完全离线 |
| **响应速度** | 取决于网络延迟（100-500ms） | 极低延迟（<50ms） |
| **数据隐私** | 数据上传到服务器 | 数据留在本地 |
| **模型大小** | 可用超大模型（万亿参数） | 受限于设备资源（亿级参数） |
| **更新维护** | 服务端更新，即时生效 | 需要下载更新包 |
| **成本** | 按调用量付费 | 一次性部署成本 |
| **可靠性** | 服务可能宕机 | 始终可用 |

### 云端AI的优势

**1. 强大的模型能力**

云端服务器可以运行超大规模的AI模型：
- GPT-4：约1.8万亿参数
- Claude 3：支持20万token上下文
- 文心一言4.0：中文理解能力极强

这些"大块头"模型在端侧根本无法运行，因为：
- 手机内存通常只有8-16GB
- 手机存储空间有限
- 手机算力远不及服务器

**2. 持续学习和更新**

云端AI的优势在于可以不断学习新数据、迭代升级：
- 今天修复的bug，明天就能生效
- 新功能上线，用户无需更新App
- 模型可以基于海量数据进行训练

**3. 跨设备同步**

云端可以保存用户的偏好设置、历史记录：
- 换一个设备也能继续使用
- 多设备同时使用，数据一致
- 方便进行大数据分析

### 端侧AI的优势

**1. 零网络延迟**

想象一下这些场景：
- 在地铁里网络不稳定，语音助手却依然响应
- 在飞机上没有网络，翻译机还能用
- 在地下室信号不好，OCR扫描依然精准

云端AI的最快响应也要100ms以上，而端侧AI可以做到10-30ms，几乎是"瞬时"响应。

**2. 隐私安全**

你的数据你做主：
- 照片不需要上传云端就能识别
- 语音输入不会经过第三方服务器
- 健康数据始终存储在本地

这对于：
- 企业用户：保护商业机密
- 医疗应用：符合HIPAA等法规
- 儿童应用：保护未成年人隐私

**3. 离线可用**

无网环境的刚需：
- 跨境旅行时实时翻译
- 偏远地区使用智能应用
- 网络高峰期不卡顿

**4. 零运营成本**

虽然端侧部署有前期成本，但长期来看：
- 没有按调用量付费
- 没有API限流问题
- 没有服务器运维成本

### 典型场景选择

```
┌─────────────────────────────────────────────────────────────┐
│                    场景适配指南                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ 适合端侧AI的场景：                                       │
│     • 实时性要求高（<100ms响应）                             │
│     • 隐私敏感（照片、语音、医疗数据）                        │
│     • 离线使用（地下室、飞机、偏远地区）                      │
│     • 高频调用（日均万次以上）                                │
│     • 简单任务（语音唤醒、OCR、翻译）                         │
│                                                             │
│  ✅ 适合云端AI的场景：                                       │
│     • 复杂推理（深度分析、长文本理解）                        │
│     • 知识密集（需要实时信息的回答）                          │
│     • 创新功能（最新模型能力）                                │
│     • 低频调用（月均百次以内）                               │
│     • 资源密集（图生视频、长音频处理）                        │
│                                                             │
│  ✅ 端云协同（最佳方案）：                                    │
│     • 简单任务端侧处理，复杂任务云端处理                       │
│     • 离线端侧兜底，在线云端增强                              │
│     • 隐私数据本地处理，非敏感数据云端分析                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 业界趋势

**"AI everywhere"正在到来**

随着芯片技术发展，端侧AI能力正在爆发式增长：

| 年份 | 旗舰手机AI算力 | 能跑的模型规模 |
|------|--------------|--------------|
| 2018 | 5 TOPS | 轻量级模型（<100M参数） |
| 2020 | 15 TOPS | 小型模型（<1B参数） |
| 2022 | 30 TOPS | 中型模型（<7B参数） |
| 2024 | 45+ TOPS | 大型模型（<70B参数） |

> **TOPS**：Trillion Operations Per Second，每秒万亿次操作

这意味着曾经只能在云端运行的模型，正在一步步"下沉"到你的手机里。

---

## 33.2 HarmonyOS AI框架介绍

### 华为HiAI Foundation

HiAI Foundation是华为面向开发者提供的AI计算平台，它在HarmonyOS系统中扮演着"AI加速器"的角色。

**核心能力**

```
┌─────────────────────────────────────────────────────────────┐
│                  HiAI Foundation 架构                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    开发者应用层                        │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │ │
│  │  │ 视觉应用  │ │ 语音应用  │ │ 自然语言 │ │  推荐应用 │ │ │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ │ │
│  └───────┼───────────┼───────────┼───────────┼───────────┘ │
│          │           │           │           │             │
│  ┌───────┴───────────┴───────────┴───────────┴───────────┐ │
│  │                    HiAI Foundation API                │ │
│  │  ┌─────────────────────────────────────────────────────┐│ │
│  │  │ Model Zoo │ 模型管理 │ 量化优化 │ 推理引擎 │ 调度器  ││ │
│  │  └─────────────────────────────────────────────────────┘│ │
│  └──────────────────────────┬──────────────────────────────┘ │
│                              │                                │
│  ┌──────────────────────────┴──────────────────────────────┐ │
│  │                    硬件加速层                           │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │ │
│  │  │  NPU    │ │   GPU    │ │   CPU   │ │  DSP    │    │ │
│  │  │ 神经网络 │ │ 通用计算  │ │ 通用计算  │ │  数字信号 │    │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**NPU：神经网络专用处理器**

华为麒麟芯片内置NPU（Neural Processing Unit），专门用于加速AI计算：
- 比CPU快20-100倍
- 比GPU更节能
- 专为神经网络设计

**支持的AI能力**

| 能力类别 | 具体功能 |
|---------|---------|
| **视觉感知** | 人脸检测与识别、物体检测、图像分割、场景识别 |
| **语音处理** | 语音识别、语音合成、声纹识别 |
| **自然语言** | 文本分类、情感分析、实体识别 |
| **推荐系统** | 个性化推荐、协同过滤 |

### 在ArkTS中使用HiAI

```typescript
// HiAIVisionService.ets
// 基于HiAI的端侧视觉服务

import hiAI from '@kit.HuaweiHiAIKit';
import image from '@ohos.multimedia.image';

/**
 * 人脸检测结果
 */
interface FaceDetectionResult {
  faceCount: number;
  faces: {
    rect: { x: number; y: number; width: number; height: number };
    landmarks: {
      leftEye?: { x: number; y: number };
      rightEye?: { x: number; y: number };
      nose?: { x: number; y: number };
      leftMouth?: { x: number; y: number };
      rightMouth?: { x: number; y: number };
    };
    rotation?: number;
    confidence: number;
  }[];
}

/**
 * 物体识别结果
 */
interface ObjectDetectionResult {
  objects: {
    label: string;
    confidence: number;
    rect: { x: number; y: number; width: number; height: number };
  }[];
}

/**
 * HiAI视觉服务
 */
export class HiAIVisionService {
  /**
   * 人脸检测
   */
  async detectFaces(imageBuffer: ArrayBuffer): Promise<FaceDetectionResult> {
    try {
      const result = await hiAI.vision.detectFace({
        data: imageBuffer,
        mode: 'NORMAL'  // 普通模式，还有FAST（快速）模式
      });

      return {
        faceCount: result.faces?.length || 0,
        faces: (result.faces || []).map((face: any) => ({
          rect: face.rect,
          landmarks: {
            leftEye: face.landmarks?.leftEye,
            rightEye: face.landmarks?.rightEye,
            nose: face.landmarks?.nose,
            leftMouth: face.landmarks?.leftMouth,
            rightMouth: face.landmarks?.rightMouth
          },
          rotation: face.rotation,
          confidence: face.confidence
        }))
      };
    } catch (error) {
      console.error('Face detection failed:', error);
      throw error;
    }
  }

  /**
   * 物体识别
   */
  async recognizeObjects(imageBuffer: ArrayBuffer): Promise<ObjectDetectionResult> {
    try {
      const result = await hiAI.vision.detectObject({
        data: imageBuffer,
        type: 'GENERAL'  // GENERAL: 通用物体检测
      });

      return {
        objects: (result.objects || []).map((obj: any) => ({
          label: obj.label,
          confidence: obj.confidence,
          rect: obj.rect
        }))
      };
    } catch (error) {
      console.error('Object detection failed:', error);
      throw error;
    }
  }

  /**
   * 图像分类
   */
  async classifyImage(imageBuffer: ArrayBuffer): Promise<{ labels: { name: string; confidence: number }[] }> {
    try {
      const result = await hiAI.vision.classifyImage({
        data: imageBuffer,
        topK: 5  // 返回前5个分类结果
      });

      return {
        labels: (result.labels || []).map((label: any) => ({
          name: label.name,
          confidence: label.confidence
        }))
      };
    } catch (error) {
      console.error('Image classification failed:', error);
      throw error;
    }
  }

  /**
   * 手势识别
   */
  async recognizeGesture(imageBuffer: ArrayBuffer): Promise<{ gesture: string; confidence: number }> {
    try {
      const result = await hiAI.vision.recognizeGesture({
        data: imageBuffer,
        gestureTypes: ['OK', 'THUMBS_UP', 'PEACE', 'PUNCH']  // 支持的手势类型
      });

      return {
        gesture: result.gesture || 'UNKNOWN',
        confidence: result.confidence || 0
      };
    } catch (error) {
      console.error('Gesture recognition failed:', error);
      throw error;
    }
  }
}
```

### MindSpore Lite

MindSpore Lite是华为自研的AI框架，其端侧版本专门为移动设备优化。

**为什么选择MindSpore Lite**

- **高性能**：针对ARM架构深度优化
- **低内存**：内存占用比TensorFlow Lite少30%
- **易迁移**：支持从PyTorch/TensorFlow模型转换
- **全场景**：覆盖手机、耳机手表、智慧屏等设备

**模型转换流程**

```
┌─────────────────────────────────────────────────────────────┐
│                    模型转换流程                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PyTorch/TensorFlow                          MindSpore Lite  │
│       模型                                      模型          │
│    ┌─────────┐                              ┌─────────┐      │
│    │ .pt    │    ────────→ 转换工具 ───────→ │ .ms    │      │
│    │ .h5    │         (model_transform)      │ .mindir │      │
│    │ .pb    │                              └─────────┘      │
│    └─────────┘                                     │         │
│                                                   ↓         │
│                                          ┌─────────────┐     │
│                                          │ 部署到设备   │     │
│                                          └─────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**转换命令示例**

```bash
# 安装转换工具
pip install mindspore lite

# PyTorch模型转换
ms_lite convert \
  --modelFile=resnet50.pth \
  --outputFile=resnet50.ms \
  --framework=3  # 3=PyTorch

# TensorFlow模型转换
ms_lite convert \
  --modelFile=resnet50.pb \
  --outputFile=resnet50.ms \
  --framework=1  # 1=TensorFlow
```

**在ArkTS中加载模型**

```typescript
// MindSporeLiteService.ets
// 使用MindSpore Lite进行推理

import mslite from '@kit.MindSporeLiteKit';

/**
 * MindSpore Lite推理服务
 */
export class MindSporeLiteService {
  private session: mslite.Session | null = null;
  private model: mslite.Model | null = null;

  /**
   * 加载模型
   */
  async loadModel(modelPath: string): Promise<void> {
    // 创建会话
    this.session = await mslite.createSession(modelPath, {
      device: 'NPU',  // 指定使用NPU加速
      precision: 'FP16'  // 使用半精度浮点，降低内存占用
    });

    this.model = await mslite.loadModelFromFile(modelPath);
  }

  /**
   * 推理预测
   */
  async predict(inputData: Float32Array): Promise<Float32Array> {
    if (!this.session) {
      throw new Error('Model not loaded');
    }

    // 准备输入张量
    const inputTensor = new mslite.Tensor({
      shape: [1, 3, 224, 224],  // NCHW格式
      dataType: mslite.DataType.FLOAT32,
      data: inputData
    });

    // 运行推理
    const outputs = await this.session.run({
      'input': inputTensor
    });

    // 获取输出
    const outputTensor = outputs['output'];
    return new Float32Array(outputTensor.data.buffer);
  }

  /**
   * 图像分类示例
   */
  async classifyImage(imageData: Uint8Array): Promise<{ label: string; confidence: number }[]> {
    // 1. 预处理图像（缩放到224x224，归一化）
    const preprocessedData = this.preprocessImage(imageData);

    // 2. 执行推理
    const logits = await this.predict(preprocessedData);

    // 3. 后处理（Softmax得到概率）
    const probabilities = this.softmax(logits);

    // 4. 取Top-K结果
    const topK = this.getTopK(probabilities, 5);

    // 5. 返回标签和概率
    return topK.map(([index, prob]) => ({
      label: this.labels[index] || `Class ${index}`,
      confidence: prob
    }));
  }

  /**
   * 图像预处理
   */
  private preprocessImage(imageData: Uint8Array): Float32Array {
    const width = 224;
    const height = 224;
    const floatData = new Float32Array(3 * width * height);

    // 简化版预处理：直接归一化到[0,1]
    for (let i = 0; i < imageData.length && i < floatData.length; i++) {
      floatData[i] = imageData[i] / 255.0;
    }

    return floatData;
  }

  /**
   * Softmax函数
   */
  private softmax(logits: Float32Array): Float32Array {
    const maxLogit = Math.max(...logits);
    let sum = 0;

    const expLogits = new Float32Array(logits.length);
    for (let i = 0; i < logits.length; i++) {
      expLogits[i] = Math.exp(logits[i] - maxLogit);
      sum += expLogits[i];
    }

    for (let i = 0; i < expLogits.length; i++) {
      expLogits[i] /= sum;
    }

    return expLogits;
  }

  /**
   * 获取Top-K结果
   */
  private getTopK(probabilities: Float32Array, k: number): [number, number][] {
    const indexed = probabilities.map((prob, index) => [index, prob] as [number, number]);
    indexed.sort((a, b) => b[1] - a[1]);
    return indexed.slice(0, k);
  }

  // ImageNet 1000类标签（简化版）
  private labels = [
    'background', 'person', 'car', 'dog', 'cat',
    // ... 实际项目需要完整的1000个标签
  ];

  /**
   * 释放资源
   */
  destroy() {
    this.session?.destroy();
    this.model?.destroy();
    this.session = null;
    this.model = null;
  }
}
```

### HMS ML Kit（华为机器学习服务）

HMS ML Kit是华为提供的机器学习服务SDK，它将复杂的AI能力封装成简单的API，让开发者无需深入了解底层技术也能使用。

```typescript
// MLKitService.ets
// HMS ML Kit端侧能力封装

import ml from '@kit.MLKit';

/**
 * ML Kit 服务封装
 */
export class MLKitService {
  /**
   * 文本识别（OCR）
   */
  async recognizeText(imageBuffer: ArrayBuffer): Promise<string> {
    const analyzer = await ml.createTextAnalyzer({
      ocrType: 'DOCUMENT'  // DOCUMENT: 文档模式，还有SCENE:场景模式
    });

    const result = await analyzer.analyze(imageBuffer);
    return result.text;
  }

  /**
   * 实时语音识别
   */
  async startASR(onResult: (text: string) => void, onError: (error: string) => void): Promise<void> {
    const asr = await ml.createASREngine({
      language: 'zh-CN',
      punctuationEnabled: true,
      wordsEnabled: true
    });

    asr.on('result', (event) => {
      if (event.isFinal) {
        onResult(event.text);
      }
    });

    asr.on('error', (error) => {
      onError(error.message);
    });

    await asr.start();
  }

  /**
   * 图像分割
   */
  async segmentImage(imageBuffer: ArrayBuffer): Promise<Uint8Array> {
    const segmenter = await ml.createImageSegmenter({
      mode: 'ACCURATE'  // ACCURATE: 精确模式，FAST: 快速模式
    });

    const result = await segmenter.analyze(imageBuffer);

    // result.mask 是分割掩码，Uint8Array格式
    // 可以用来创建抠图效果
    return result.mask;
  }

  /**
   * 皮肤检测
   */
  async detectSkin(imageBuffer: ArrayBuffer): Promise<{ score: number; regions: any[] }> {
    const detector = await ml.createSkinDetector();

    const result = await detector.analyze(imageBuffer);

    return {
      score: result.score,
      regions: result.regions  // 皮肤区域
    };
  }

  /**
   * 翻译（端侧）
   */
  async translate(text: string, from: string, to: string): Promise<string> {
    const translator = await ml.createTranslator({
      sourceLanguage: from,
      targetLanguage: to,
      mode: 'OFFLINE'  // 使用离线模型
    });

    const result = await translator.translate(text);
    return result;
  }
}
```

### 框架选择建议

| 场景 | 推荐框架 | 理由 |
|------|---------|------|
| 人脸识别、物体检测 | HiAI Foundation | 原生优化，性能最佳 |
| 自定义模型推理 | MindSpore Lite | 灵活性高，支持模型转换 |
| 快速集成标准能力 | HMS ML Kit | API简单，开箱即用 |
| 需要跨平台 | 第三方框架（如TensorFlow Lite） | 兼容性更好 |

---

## 33.3 端侧模型部署的最佳实践

### 模型选择：够用就好

端侧模型的核心理念是：**选择能够满足需求的最小模型**。

**模型规模与设备匹配**

| 模型规模 | 参数量 | 模型大小 | 适用设备 | 典型任务 |
|---------|-------|---------|---------|---------|
| 微型 | <10M | <50MB | 所有手机 | 语音唤醒、简单分类 |
| 轻型 | 10-100M | 50-500MB | 中高端手机 | 图像分类、目标检测 |
| 中型 | 100M-1B | 500MB-4GB | 旗舰手机 | OCR、语义分割 |
| 大型 | 1B-7B | 4-28GB | 高端旗舰 | 翻译、对话（需量化） |

**常用端侧模型推荐**

**视觉类**
- **YOLOv8**：实时目标检测，支持人、车、物体检测
- **MobileNetV3**：轻量级图像分类
- **DeepLabV3**：图像语义分割
- **PP-TinyPose**：人体关键点检测（姿态识别）

**语言类**
- **Qwen-1.8B/7B**：阿里开源，支持中文对话
- **ChatGLM2-6B**：智谱开源，中文能力强
- **Phi-2**：微软小模型，2.7B参数效果出色

**语音类**
- **WeNet**：端到端语音识别
- **CosyVoice**：语音合成

### 模型量化：瘦身秘籍

**什么是量化**

量化（Quantization）是将模型参数从高精度（如32位浮点FP32）转换为低精度（如8位整数INT8）的技术。

```
┌─────────────────────────────────────────────────────────────┐
│                    模型量化示意                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  FP32 (32位浮点)              INT8 (8位整数)                │
│  ┌─────────────────┐          ┌─────────────────┐          │
│  │ 3.14159265      │ 量化 →    │ 127             │          │
│  │ 0.00000314      │          │ 0               │          │
│  │ -2.71828182     │          │ -128            │          │
│  └─────────────────┘          └─────────────────┘          │
│                                                             │
│  模型大小：4倍压缩         计算速度：2-4倍提升                 │
│  内存占用：4倍减少         功耗：显著降低                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**量化方法对比**

| 量化方法 | 精度损失 | 压缩率 | 速度提升 | 适用场景 |
|---------|---------|--------|---------|---------|
| FP16（半精度） | 极小 | 2x | 1.5-2x | 通用场景 |
| INT8（动态） | 较小 | 4x | 2-3x | 批量推理 |
| INT8（量化感知） | 最小 | 4x | 2-4x | 追求精度 |
| INT4 | 较大 | 8x | 3-5x | 极致压缩 |

**MindSpore量化示例**

```typescript
// ModelQuantizer.ets
// 模型量化工具

import mslite from '@kit.MindSporeLiteKit';

/**
 * 量化配置
 */
interface QuantConfig {
  method: 'FP16' | 'INT8_DYNAMIC' | 'INT8_AWARE';
  calibrationData?: Uint8Array[];  // 量化感知训练需要校准数据
}

/**
 * 模型量化器
 */
export class ModelQuantizer {
  /**
   * 动态量化（无需校准数据）
   */
  async dynamicQuantize(modelPath: string, outputPath: string): Promise<void> {
    const model = await mslite.loadModelFromFile(modelPath);

    // 应用动态量化
    const quantizedModel = await mslite.quantize(model, {
      method: 'INT8_DYNAMIC'
    });

    // 保存量化后的模型
    await mslite.saveModel(quantizedModel, outputPath);
  }

  /**
   * 量化感知训练（需要校准数据）
   */
  async quantizeAware(
    modelPath: string,
    calibrationData: Uint8Array[],
    outputPath: string
  ): Promise<void> {
    const model = await mslite.loadModelFromFile(modelPath);

    // 1. 添加量化节点
    const preparedModel = await mslite.prepareQuantization(model);

    // 2. 收集激活值范围（校准）
    for (const data of calibrationData) {
      await preparedModel.runInference(data);
    }

    // 3. 计算量化参数
    await preparedModel.calculateQuantParams();

    // 4. 生成量化模型
    const quantizedModel = await preparedModel.generateQuantModel();

    // 5. 保存
    await mslite.saveModel(quantizedModel, outputPath);
  }

  /**
   * 验证量化效果
   */
  async benchmark(originalPath: string, quantizedPath: string, testData: Uint8Array[]): Promise<void> {
    const originalSession = await mslite.createSession(originalPath);
    const quantizedSession = await mslite.createSession(quantizedPath);

    console.log('=== 模型性能对比 ===');
    console.log('');

    // 测试原始模型
    let originalTime = 0;
    for (const data of testData) {
      const start = Date.now();
      await originalSession.run({ input: data });
      originalTime += Date.now() - start;
    }

    // 测试量化模型
    let quantizedTime = 0;
    for (const data of testData) {
      const start = Date.now();
      await quantizedSession.run({ input: data });
      quantizedTime += Date.now() - start;
    }

    console.log(`原始模型 - 平均推理时间: ${(originalTime / testData.length).toFixed(2)}ms`);
    console.log(`量化模型 - 平均推理时间: ${(quantizedTime / testData.length).toFixed(2)}ms`);
    console.log(`速度提升: ${(originalTime / quantizedTime).toFixed(2)}x`);

    originalSession.destroy();
    quantizedSession.destroy();
  }
}
```

### 模型打包与分发

**模型文件管理策略**

```
┌─────────────────────────────────────────────────────────────┐
│                    模型管理策略                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  App安装包                         运行时下载               │
│  ┌──────────────┐                  ┌──────────────┐          │
│  │  小型基础模型 │                  │  大型扩展模型 │          │
│  │  (必须能力)  │                  │  (可选功能)   │          │
│  │  < 20MB     │                  │  50-500MB   │          │
│  └──────────────┘                  └──────────────┘          │
│         │                                  │                │
│         ↓                                  ↓                │
│  ┌──────────────┐                  ┌──────────────┐         │
│  │ 首次启动即用  │                  │ 按需下载      │         │
│  │ 无额外等待   │                  │ 后台更新      │         │
│  └──────────────┘                  └──────────────┘         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**ArkTS模型管理示例**

```typescript
// ModelManager.ets
// 模型管理器

import installer from '@ohos.bundle.installer';
import fileIo from '@ohos.fileio';

/**
 * 模型信息
 */
interface ModelInfo {
  id: string;
  name: string;
  version: string;
  size: number;
  url: string;
  required: boolean;  // 是否必须
  localPath: string;
}

/**
 * 模型管理器
 */
export class ModelManager {
  private models: Map<string, ModelInfo> = new Map();
  private baseDir: string = '';

  constructor() {
    this.baseDir = getContext().filesDir + '/models';
    this.ensureDir(this.baseDir);
  }

  /**
   * 注册模型
   */
  registerModel(model: ModelInfo): void {
    this.models.set(model.id, model);
  }

  /**
   * 检查并下载所需模型
   */
  async ensureModelsReady(): Promise<void> {
    const missingModels: ModelInfo[] = [];

    for (const model of this.models.values()) {
      if (model.required && !await this.isModelDownloaded(model)) {
        missingModels.push(model);
      }
    }

    if (missingModels.length > 0) {
      // 批量下载缺失的必需模型
      await this.downloadModels(missingModels);
    }
  }

  /**
   * 下载单个模型
   */
  async downloadModel(model: ModelInfo): Promise<void> {
    console.info(`Downloading model: ${model.name}`);

    const httpRequest = http.createHttp();

    try {
      const response = await httpRequest.request(model.url, {
        method: 'GET',
        expectDataType: http.HttpDataType.ARRAY_BUFFER,
        connectTimeout: 60000,
        readTimeout: 300000  // 模型文件大，增加超时时间
      });

      // 保存到本地
      const localPath = `${this.baseDir}/${model.id}.ms`;
      await this.writeFile(localPath, new Uint8Array(response.result as ArrayBuffer));

      console.info(`Model saved: ${localPath}`);
    } catch (error) {
      console.error(`Download failed: ${model.name}`, error);
      throw error;
    } finally {
      httpRequest.destroy();
    }
  }

  /**
   * 批量下载模型（带进度）
   */
  async downloadModels(
    models: ModelInfo[],
    onProgress?: (modelId: string, progress: number) => void
  ): Promise<void> {
    for (const model of models) {
      await this.downloadModelWithProgress(model, onProgress);
    }
  }

  /**
   * 带进度的模型下载
   */
  private async downloadModelWithProgress(
    model: ModelInfo,
    onProgress?: (modelId: string, progress: number) => void
  ): Promise<void> {
    const httpRequest = http.createHttp();

    try {
      const response = await httpRequest.request(model.url, {
        method: 'GET',
        expectDataType: http.HttpDataType.ARRAY_BUFFER,
        connectTimeout: 60000,
        readTimeout: 300000
      });

      // 写入文件
      const localPath = `${this.baseDir}/${model.id}.ms`;
      await this.writeFile(localPath, new Uint8Array(response.result as ArrayBuffer));

      onProgress?.(model.id, 100);
    } finally {
      httpRequest.destroy();
    }
  }

  /**
   * 检查模型是否已下载
   */
  async isModelDownloaded(model: ModelInfo): Promise<boolean> {
    const localPath = `${this.baseDir}/${model.id}.ms`;

    try {
      const stat = fileIo.statSync(localPath);
      return stat.size === model.size;
    } catch {
      return false;
    }
  }

  /**
   * 获取模型路径
   */
  getModelPath(modelId: string): string | null {
    const model = this.models.get(modelId);
    if (!model) return null;

    const localPath = `${this.baseDir}/${modelId}.ms`;
    return fileIo.accessSync(localPath) ? localPath : null;
  }

  /**
   * 删除模型（清理缓存）
   */
  async deleteModel(modelId: string): Promise<void> {
    const localPath = `${this.baseDir}/${modelId}.ms`;

    try {
      fileIo.unlinkSync(localPath);
      console.info(`Model deleted: ${modelId}`);
    } catch (error) {
      console.warn(`Delete failed: ${modelId}`, error);
    }
  }

  /**
   * 获取已用存储空间
   */
  async getUsedStorage(): Promise<number> {
    let totalSize = 0;

    for (const model of this.models.values()) {
      const localPath = `${this.baseDir}/${model.id}.ms`;
      try {
        const stat = fileIo.statSync(localPath);
        totalSize += stat.size;
      } catch {
        // 文件不存在，跳过
      }
    }

    return totalSize;
  }

  /**
   * 确保目录存在
   */
  private async ensureDir(path: string): Promise<void> {
    try {
      fileIo.mkdirSync(path);
    } catch (error) {
      // 目录可能已存在，忽略
    }
  }

  /**
   * 写入文件
   */
  private async writeFile(path: string, data: Uint8Array): Promise<void> {
    const file = fileIo.openSync(path, fileIo.OpenMode.CREATE | fileIo.OpenMode.WRITE_ONLY);
    fileIo.writeSync(file.fd, data);
    fileIo.closeSync(file);
  }
}
```

### 推理性能优化

**1. 预热（Warm-up）**

首次推理较慢，后续会加速：

```typescript
// 预热模型
async warmUp(session: mslite.Session, warmUpRuns: number = 5): Promise<void> {
  const dummyInput = new Float32Array(3 * 224 * 224);

  for (let i = 0; i < warmUpRuns; i++) {
    await session.run({ input: dummyInput });
  }

  console.info('Model warmed up');
}
```

**2. 批量处理**

多个输入合并推理，效率更高：

```typescript
// 批量推理
async batchPredict(
  session: mslite.Session,
  inputs: Float32Array[]
): Promise<Float32Array[]> {
  // MindSpore Lite支持批处理
  const batchInput = new Float32Array(inputs.length * inputs[0].length);

  for (let i = 0; i < inputs.length; i++) {
    batchInput.set(inputs[i], i * inputs[0].length);
  }

  const batchOutput = await session.run({
    input: batchInput,
    batchSize: inputs.length
  });

  // 拆分输出
  const outputs: Float32Array[] = [];
  const outputSize = batchOutput.length / inputs.length;

  for (let i = 0; i < inputs.length; i++) {
    outputs.push(batchOutput.slice(i * outputSize, (i + 1) * outputSize));
  }

  return outputs;
}
```

**3. NPU调度优化**

```typescript
// 创建优化的推理会话
async createOptimizedSession(modelPath: string): Promise<mslite.Session> {
  return await mslite.createSession(modelPath, {
    // 优先使用NPU
    device: 'NPU',

    // 精度设置
    precision: 'FP16',

    // 启用算子融合
    enableFusion: true,

    // 内存池优化
    memoryOptimization: true,

    // 线程数设置（根据设备）
    threadNum: 4
  });
}
```

---

## 33.4 隐私保护：数据不出设备

### 为什么端侧AI更安全

**传统云端AI的数据流程**

```
┌─────────────────────────────────────────────────────────────┐
│                    云端AI数据流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  用户设备                        云服务器                   │
│  ┌────────────┐                  ┌────────────┐            │
│  │ 📷 拍照    │ ──原始图片──→    │ AI处理      │            │
│  │            │                  │             │            │
│  │ 敏感信息   │                  │ 数据存储     │            │
│  │ 面部特征   │                  │ 服务器日志   │            │
│  │ 位置信息   │ ←──返回结果───   │ 可能出售数据  │            │
│  └────────────┘                  └────────────┘            │
│                                          │                  │
│                                          ↓                  │
│                                   ┌────────────┐            │
│                                   │ 第三方共享  │            │
│                                   │ 广告追踪   │            │
│                                   │ 数据泄露   │            │
│                                   └────────────┘            │
│                                                             │
│  ⚠️ 你的数据不再只属于你                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**端侧AI的数据流程**

```
┌─────────────────────────────────────────────────────────────┐
│                    端侧AI数据流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  用户设备                                                  │
│  ┌────────────┐                                           │
│  │ 📷 拍照    │                                           │
│  │            │                                           │
│  │ ┌────────┐ │                                           │
│  │ │本地AI  │ │                                           │
│  │ │处理    │ │                                           │
│  │ └────────┘ │                                           │
│  │            │                                           │
│  │ 📱 结果显示 │                                           │
│  └────────────┘                                           │
│         🔒                                                   │
│  数据从未离开设备                                            │
│  没有网络传输                                               │
│  没有服务器存储                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 隐私保护实践

**1. 数据最小化**

只收集完成任务必需的数据：

```typescript
// 隐私友好的设计示例

/**
 * ❌ 不推荐：上传完整照片
 */
async function badPractice(imageBuffer: ArrayBuffer): Promise<string> {
  // 完整照片上传到服务器
  const result = await cloudAPI.analyze(imageBuffer);
  return result;
}

/**
 * ✅ 推荐：端侧预处理，只上传必要信息
 */
async function goodPractice(imageBuffer: ArrayBuffer): Promise<string> {
  // 端侧先提取人脸特征（不保存照片）
  const faceFeatures = await localFaceExtractor.extract(imageBuffer);

  // 只上传特征向量（无法还原原始照片）
  const result = await cloudAPI.analyzeFeatures(faceFeatures);

  return result;
}
```

**2. 本地存储加密**

敏感数据必须加密存储：

```typescript
// SecureStorage.ets
// 安全存储工具

import crypto from '@ohos.security.crypto';

/**
 * 安全存储服务
 */
export class SecureStorage {
  private encryptionKey: crypto.KeyBlob;

  constructor() {
    // 从安全区域获取密钥
    this.encryptionKey = this.getOrCreateKey();
  }

  /**
   * 保存加密数据
   */
  async save(key: string, data: Uint8Array): Promise<void> {
    // 生成随机IV
    const iv = crypto.generateRandom(12);

    // 加密数据（AES-GCM）
    const encrypted = await crypto.encrypt(data, this.encryptionKey, iv);

    // 保存（IV + 密文）
    const combined = new Uint8Array(iv.length + encrypted.length);
    combined.set(iv);
    combined.set(encrypted, iv.length);

    // 写入文件
    await fileIo.write(`${getContext().filesDir}/${key}.enc`, combined);
  }

  /**
   * 读取加密数据
   */
  async load(key: string): Promise<Uint8Array | null> {
    try {
      const combined = await fileIo.read(`${getContext().filesDir}/${key}.enc`);

      // 分离IV和密文
      const iv = combined.slice(0, 12);
      const encrypted = combined.slice(12);

      // 解密
      const decrypted = await crypto.decrypt(encrypted, this.encryptionKey, iv);

      return decrypted;
    } catch {
      return null;
    }
  }

  /**
   * 安全删除（覆写）
   */
  async secureDelete(key: string): Promise<void> {
    const path = `${getContext().filesDir}/${key}.enc`;

    try {
      const stat = fileIo.statSync(path);
      const size = stat.size;

      // 覆写随机数据3次
      for (let i = 0; i < 3; i++) {
        const randomData = crypto.generateRandom(size);
        await fileIo.write(path, randomData);
      }

      // 最后删除
      fileIo.unlinkSync(path);
    } catch {
      // 文件不存在，忽略
    }
  }
}
```

**3. 权限最小化申请**

```json
// module.json5 - 最小权限配置

{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:internet_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "immediate"
        }
      },
      {
        "name": "ohos.permission.CAMERA",
        "reason": "$string:camera_reason",
        "usedScene": {
          "abilities": ["CameraAbility"],  // 只在拍照页面申请
          "when": "used"
        }
      }
    ]
  }
}
```

**4. 数据生命周期管理**

```typescript
// DataLifecycleManager.ets
// 数据生命周期管理

/**
 * 数据策略
 */
interface DataPolicy {
  maxAge: number;       // 最大保留时间（毫秒）
  maxSize: number;       // 最大存储大小（字节）
  encrypt: boolean;     // 是否加密
}

/**
 * 数据生命周期管理器
 */
export class DataLifecycleManager {
  private policies: Map<string, DataPolicy> = new Map();

  /**
   * 配置数据策略
   */
  configureDataPolicy(dataType: string, policy: DataPolicy): void {
    this.policies.set(dataType, policy);
  }

  /**
   * 保存数据（带生命周期管理）
   */
  async saveData(dataType: string, key: string, data: Uint8Array): Promise<void> {
    const policy = this.policies.get(dataType);

    if (policy?.encrypt) {
      // 加密存储
      await secureStorage.save(key, data);
    } else {
      // 普通存储
      await fileIo.write(`${getContext().filesDir}/${key}`, data);
    }

    // 记录元数据
    await this.saveMetadata(dataType, key, {
      createdAt: Date.now(),
      size: data.length
    });

    // 检查存储限制
    await this.checkStorageLimit(dataType);
  }

  /**
   * 读取数据（检查是否过期）
   */
  async loadData(dataType: string, key: string): Promise<Uint8Array | null> {
    const metadata = await this.getMetadata(dataType, key);
    const policy = this.policies.get(dataType);

    if (!metadata) {
      return null;
    }

    // 检查过期
    if (policy && Date.now() - metadata.createdAt > policy.maxAge) {
      await this.deleteData(dataType, key);
      return null;
    }

    if (policy?.encrypt) {
      return await secureStorage.load(key);
    } else {
      try {
        return await fileIo.read(`${getContext().filesDir}/${key}`);
      } catch {
        return null;
      }
    }
  }

  /**
   * 清理过期数据
   */
  async cleanup(dataType: string): Promise<number> {
    const policy = this.policies.get(dataType);
    if (!policy) return 0;

    const allMetadata = await this.getAllMetadata(dataType);
    let deletedCount = 0;

    for (const [key, metadata] of allMetadata) {
      if (Date.now() - metadata.createdAt > policy.maxAge) {
        await this.deleteData(dataType, key);
        deletedCount++;
      }
    }

    return deletedCount;
  }

  private async saveMetadata(dataType: string, key: string, metadata: any): Promise<void> {
    // 保存到本地数据库
  }

  private async getMetadata(dataType: string, key: string): Promise<any> {
    // 从数据库读取
  }

  private async deleteData(dataType: string, key: string): Promise<void> {
    // 删除文件
  }

  private async checkStorageLimit(dataType: string): Promise<void> {
    // 检查并清理超出限制的数据
  }
}
```

### 隐私合规检查清单

| 检查项 | 要求 | 状态 |
|-------|------|------|
| 数据收集告知 | 使用前明确告知用户收集哪些数据 | ☐ |
| 最小权限申请 | 只申请必要的系统权限 | ☐ |
| 数据本地处理 | 敏感数据优先端侧处理 | ☐ |
| 加密存储 | 敏感数据必须加密 | ☐ |
| 安全删除 | 删除时覆写数据 | ☐ |
| 隐私政策 | 提供清晰的隐私政策说明 | ☐ |
| 数据访问日志 | 记录数据访问便于审计 | ☐ |
| 第三方SDK审计 | 确保SDK不偷偷上传数据 | ☐ |

---

## 33.5 端云协同：离线优先，必要时上云

### 端云协同架构

端云协同不是简单的"二选一"，而是有机的结合：

```
┌─────────────────────────────────────────────────────────────┐
│                    端云协同架构                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                         用户请求                             │
│                            │                                │
│                            ↓                                │
│                    ┌──────────────┐                        │
│                    │  智能路由层   │                        │
│                    └──────┬───────┘                        │
│                           │                                 │
│         ┌─────────────────┼─────────────────┐               │
│         ↓                 ↓                 ↓               │
│   ┌──────────┐     ┌──────────┐     ┌──────────┐           │
│   │ 端侧处理 │     │ 端云协同 │     │ 云端处理 │           │
│   │          │     │          │     │          │           │
│   │ 简单任务 │     │ 复杂任务 │     │ 大模型   │           │
│   │ 实时响应 │     │ 增强结果 │     │ 深度推理 │           │
│   │ 隐私敏感 │     │ 平衡效率 │     │ 最新能力 │           │
│   └──────────┘     └──────────┘     └──────────┘           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 智能路由策略

```typescript
// SmartRouter.ets
// 智能路由服务

import network from '@ohos.network.connection';

/**
 * 任务类型
 */
enum TaskType {
  VOICE_WAKE = 'voice_wake',           // 语音唤醒
  FACE_DETECT = 'face_detect',          // 人脸检测
  OBJECT_DETECT = 'object_detect',      // 物体检测
  OCR = 'ocr',                          // 文字识别
  TRANSLATION = 'translation',          // 翻译
  IMAGE_GEN = 'image_gen',              // 图像生成
  DIALOGUE = 'dialogue'                 // 对话
}

/**
 * 任务配置
 */
interface TaskConfig {
  taskType: TaskType;
  preferMode: 'local' | 'cloud' | 'hybrid';  // 优先模式
  localModelSize: number;  // 端侧模型大小（MB）
  cloudCapability: string;  // 云端所需能力
}

/**
 * 智能路由服务
 */
export class SmartRouter {
  private configs: Map<TaskType, TaskConfig> = new Map();

  constructor() {
    this.initializeDefaultConfigs();
  }

  /**
   * 初始化默认配置
   */
  private initializeDefaultConfigs(): void {
    // 语音唤醒 - 纯端侧
    this.configs.set(TaskType.VOICE_WAKE, {
      taskType: TaskType.VOICE_WAKE,
      preferMode: 'local',
      localModelSize: 5,
      cloudCapability: 'none'
    });

    // 人脸检测 - 端侧优先
    this.configs.set(TaskType.FACE_DETECT, {
      taskType: TaskType.FACE_DETECT,
      preferMode: 'local',
      localModelSize: 50,
      cloudCapability: 'face_recognition'
    });

    // 翻译 - 端云协同
    this.configs.set(TaskType.TRANSLATION, {
      taskType: TaskType.TRANSLATION,
      preferMode: 'hybrid',
      localModelSize: 100,
      cloudCapability: 'nmt_large'
    });

    // 对话 - 云端优先
    this.configs.set(TaskType.DIALOGUE, {
      taskType: TaskType.DIALOGUE,
      preferMode: 'cloud',
      localModelSize: 0,
      cloudCapability: 'llm_chat'
    });

    // 图像生成 - 云端
    this.configs.set(TaskType.IMAGE_GEN, {
      taskType: TaskType.IMAGE_GEN,
      preferMode: 'cloud',
      localModelSize: 0,
      cloudCapability: 'text_to_image'
    });
  }

  /**
   * 选择最佳执行路径
   */
  async route(taskType: TaskType, params: any): Promise<ExecutionPlan> {
    const config = this.configs.get(taskType);
    if (!config) {
      throw new Error(`Unknown task type: ${taskType}`);
    }

    // 获取网络状态
    const netState = await this.getNetworkState();

    // 获取设备状态
    const deviceState = await this.getDeviceState();

    // 综合决策
    return this.makeDecision(config, netState, deviceState, params);
  }

  /**
   * 做出执行决策
   */
  private makeDecision(
    config: TaskConfig,
    netState: NetworkState,
    deviceState: DeviceState,
    params: any
  ): ExecutionPlan {
    // 网络不可用，强制端侧
    if (!netState.isConnected) {
      return {
        mode: 'local',
        reason: 'offline_mode',
        estimatedResult: config.preferMode === 'cloud' ? 'degraded' : 'full'
      };
    }

    // 网络质量差，优先端侧
    if (netState.quality === 'poor') {
      if (config.preferMode === 'local') {
        return { mode: 'local', reason: 'poor_network_local_preferred', estimatedResult: 'full' };
      } else {
        return { mode: 'hybrid', reason: 'poor_network_hybrid', estimatedResult: 'partial' };
      }
    }

    // 设备资源紧张，优先云端
    if (deviceState.availableMemory < config.localModelSize * 1024 * 1024 * 2) {
      return { mode: 'cloud', reason: 'insufficient_memory', estimatedResult: 'full' };
    }

    // 根据偏好模式选择
    switch (config.preferMode) {
      case 'local':
        return { mode: 'local', reason: 'prefer_local', estimatedResult: 'full' };

      case 'cloud':
        return { mode: 'cloud', reason: 'prefer_cloud', estimatedResult: 'full' };

      case 'hybrid':
        // 混合模式：先端侧快速响应，再云端增强
        return {
          mode: 'hybrid',
          reason: 'hybrid_fallback',
          estimatedResult: 'full',
          localFirst: true,
          cloudEnhancement: true
        };

      default:
        return { mode: 'local', reason: 'default', estimatedResult: 'full' };
    }
  }

  /**
   * 获取网络状态
   */
  private async getNetworkState(): Promise<NetworkState> {
    return new Promise((resolve) => {
      network.getNetConnectedStatus(network.NetCap.NET_CAPABILITY_INTERNET, (err, state) => {
        if (err || !state) {
          resolve({ isConnected: false, quality: 'unknown' });
        } else {
          // 简化实现
          resolve({ isConnected: true, quality: 'good' });
        }
      });
    });
  }

  /**
   * 获取设备状态
   */
  private async getDeviceState(): Promise<DeviceState> {
    // 获取可用内存
    const memInfo = await this.getMemoryInfo();

    // 获取设备型号（判断是否为旗舰机）
    const deviceInfo = this.getDeviceInfo();

    return {
      availableMemory: memInfo.availMem,
      isHighEnd: deviceInfo.isHighEnd,
      batteryLevel: deviceInfo.batteryLevel
    };
  }

  private async getMemoryInfo(): Promise<{ availMem: number }> {
    // 简化实现
    return { availMem: 4 * 1024 * 1024 * 1024 }; // 4GB
  }

  private getDeviceInfo(): { isHighEnd: boolean; batteryLevel: number } {
    // 简化实现
    return { isHighEnd: true, batteryLevel: 80 };
  }
}

/**
 * 执行计划
 */
interface ExecutionPlan {
  mode: 'local' | 'cloud' | 'hybrid';
  reason: string;
  estimatedResult: 'full' | 'partial' | 'degraded';
  localFirst?: boolean;
  cloudEnhancement?: boolean;
}

/**
 * 网络状态
 */
interface NetworkState {
  isConnected: boolean;
  quality: 'good' | 'poor' | 'unknown';
}

/**
 * 设备状态
 */
interface DeviceState {
  availableMemory: number;
  isHighEnd: boolean;
  batteryLevel: number;
}
```

### 混合推理实现

```typescript
// HybridInferenceService.ets
// 混合推理服务

/**
 * 翻译服务 - 端云协同示例
 */
export class HybridTranslationService {
  private localTranslator: LocalTranslator | null = null;
  private cloudTranslator: CloudTranslator | null = null;

  /**
   * 初始化
   */
  async init(): Promise<void> {
    // 初始化端侧翻译模型
    const localModelPath = modelManager.getModelPath('translation_zh_en');
    if (localModelPath) {
      this.localTranslator = new LocalTranslator(localModelPath);
      await this.localTranslator.load();
    }

    // 初始化云端翻译服务
    this.cloudTranslator = new CloudTranslator({
      apiKey: AppStorage.get<string>('translation_api_key')
    });
  }

  /**
   * 翻译（智能选择）
   */
  async translate(text: string, from: string, to: string): Promise<string> {
    const plan = await smartRouter.route(TaskType.TRANSLATION, { text, from, to });

    switch (plan.mode) {
      case 'local':
        // 纯端侧
        return await this.translateLocal(text, from, to);

      case 'cloud':
        // 纯云端
        return await this.translateCloud(text, from, to);

      case 'hybrid':
        // 混合模式：先端侧快速响应，再云端增强
        return await this.translateHybrid(text, from, to);

      default:
        return await this.translateLocal(text, from, to);
    }
  }

  /**
   * 端侧翻译（快速，但质量有限）
   */
  private async translateLocal(text: string, from: string, to: string): Promise<string> {
    if (!this.localTranslator) {
      throw new Error('Local translator not available');
    }

    return await this.localTranslator.translate(text, from, to);
  }

  /**
   * 云端翻译（高质量）
   */
  private async translateCloud(text: string, from: string, to: string): Promise<string> {
    return await this.cloudTranslator.translate(text, from, to);
  }

  /**
   * 混合翻译（快速+高质量）
   */
  private async translateHybrid(
    text: string,
    from: string,
    to: string
  ): Promise<string> {
    // 1. 立即返回端侧结果（用户立即看到）
    let result = '翻译中...';
    if (this.localTranslator) {
      result = await this.translateLocal(text, from, to);
    }

    // 2. 后台请求云端增强
    this.translateCloud(text, from, to)
      .then(cloudResult => {
        // 如果云端结果更好，替换端侧结果
        if (cloudResult !== result) {
          this.updateResult(cloudResult);
        }
      })
      .catch(err => {
        console.warn('Cloud translation failed, keeping local result');
      });

    return result;
  }

  private updateResult(result: string): void {
    // 通知UI更新
    EventHub.emit('translation_updated', result);
  }
}
```

### 离线缓存策略

```typescript
// OfflineCacheManager.ets
// 离线缓存管理器

/**
 * 缓存策略
 */
interface CachePolicy {
  maxAge: number;        // 最大缓存时间
  maxSize: number;       // 最大缓存大小
  staleWhileRevalidate: boolean;  // 是否在后台更新
}

/**
 * 离线缓存管理器
 */
export class OfflineCacheManager {
  private cache: Map<string, CacheEntry> = new Map();

  /**
   * 获取数据（支持离线回退）
   */
  async get<T>(
    key: string,
    fetcher: () => Promise<T>,
    policy: CachePolicy
  ): Promise<T> {
    const cached = this.cache.get(key);

    // 有缓存且未过期
    if (cached && !this.isExpired(cached, policy.maxAge)) {
      return cached.data as T;
    }

    // 有缓存但已过期，启用后台刷新
    if (cached && policy.staleWhileRevalidate) {
      // 立即返回旧数据，后台更新
      this.revalidate(key, fetcher, policy);
      return cached.data as T;
    }

    // 无缓存或无网络，尝试返回过期缓存
    if (cached) {
      console.warn(`Using stale cache for: ${key}`);
      return cached.data as T;
    }

    // 真的没有缓存
    throw new Error(`No cache available for: ${key}`);
  }

  /**
   * 设置缓存
   */
  async set<T>(key: string, data: T): Promise<void> {
    // 检查缓存大小
    await this.evictIfNeeded();

    this.cache.set(key, {
      data,
      timestamp: Date.now(),
      size: this.estimateSize(data)
    });
  }

  /**
   * 后台刷新
   */
  private async revalidate<T>(
    key: string,
    fetcher: () => Promise<T>,
    policy: CachePolicy
  ): Promise<void> {
    try {
      const freshData = await fetcher();
      await this.set(key, freshData);
      EventHub.emit(`cache_updated_${key}`, freshData);
    } catch (error) {
      console.warn(`Revalidation failed for: ${key}`, error);
    }
  }

  private isExpired(entry: CacheEntry, maxAge: number): boolean {
    return Date.now() - entry.timestamp > maxAge;
  }

  private async evictIfNeeded(): Promise<void> {
    const maxCacheSize = 50 * 1024 * 1024; // 50MB
    let totalSize = 0;

    for (const entry of this.cache.values()) {
      totalSize += entry.size;
    }

    if (totalSize > maxCacheSize) {
      // 删除最老的缓存
      const sorted = [...this.cache.entries()]
        .sort((a, b) => a[1].timestamp - b[1].timestamp);

      while (totalSize > maxCacheSize * 0.7 && sorted.length > 0) {
        const [key, entry] = sorted.shift()!;
        this.cache.delete(key);
        totalSize -= entry.size;
      }
    }
  }

  private estimateSize(data: any): number {
    return JSON.stringify(data).length;
  }
}

interface CacheEntry {
  data: any;
  timestamp: number;
  size: number;
}
```

---

## 33.6 本章成果——理解端侧AI的应用场景和价值

### 知识点总结

本章我们学习了端侧AI的核心概念和实践：

**基本概念**
- 端侧AI vs 云端AI的优劣势对比
- 什么场景适合端侧，什么场景适合云端
- 端云协同是最佳解决方案

**HarmonyOS AI能力**
- HiAI Foundation：华为原生AI加速平台
- MindSpore Lite：端侧推理框架
- HMS ML Kit：开箱即用的AI服务

**模型部署最佳实践**
- 模型选择：够用就好，选择合适的规模
- 模型量化：FP16、INT8压缩加速
- 模型管理：打包、分发、更新策略
- 推理优化：预热、批量、NPU调度

**隐私保护**
- 数据最小化原则
- 本地加密存储
- 安全删除（覆写）
- 权限最小化

**端云协同**
- 智能路由：根据网络和设备状态选择最佳路径
- 混合推理：快速响应+质量增强
- 离线缓存：Stale-While-Revalidate策略

### 技能清单

完成本章学习后，你已经掌握了：

**理解能力**
- 能判断哪些AI能力适合端侧部署
- 能评估端侧模型的性能需求
- 能设计端云协同的架构方案

**实践能力**
- 能在ArkTS中使用HiAI/MindSpore Lite
- 能进行模型量化和优化
- 能实现离线缓存和智能路由

**设计能力**
- 能为App设计隐私友好的数据策略
- 能制定端云协同的功能分配
- 能权衡性能、隐私、成本三角关系

### 端侧AI应用场景速查

| 场景 | 推荐方案 | 说明 |
|------|---------|------|
| 语音唤醒 | 纯端侧 | 要求毫秒级响应，必须本地 |
| 人脸解锁 | 纯端侧 | 隐私敏感，必须本地处理 |
| 拍照优化 | 端侧+云端 | 端侧预览，云端增强 |
| 文字翻译 | 端云协同 | 端侧快速响应，云端高质量 |
| 智能助手 | 云端为主 | 需要大模型能力 |
| 图像生成 | 云端 | 需要大量算力 |
| OCR扫描 | 端侧基础+云端增强 | 离线可用，云端更准 |
| 语音输入 | 端侧+云端 | 端侧实时转写，云端纠错 |

### Part 8 收官

恭喜你完成了Part 8的全部内容！

**Part 8 成果：鸿蒙+AI大模型融合**

| 章节 | 主题 | 核心收获 |
|------|------|---------|
| ch29 | AI大模型基础 | 理解AI和大语言模型的工作原理 |
| ch30 | 申请大模型API | 掌握阿里云、百度、智谱API申请 |
| ch31 | 调用AI能力 | 在鸿蒙App中集成文本AI能力 |
| ch32 | 多模态能力实战 | 图像理解、图像生成、语音识别与合成 |
| ch33 | 设备端AI | 端侧模型部署、隐私保护、端云协同 |

现在，你的HarmonyOS应用已经拥有了完整的AI能力：
- **文本能力**：对话、写作、分析
- **视觉能力**：看图、识物、生成
- **语音能力**：听、说、翻译
- **端侧能力**：离线、隐私、高效

---

### 后续学习路径

**Part 9：应用发布与运营**
- ch34 应用测试与调试
- ch35 应用上架流程
- ch36 应用运营与商业化

**Part 10：独立开发者进阶**
- ch37 持续升级技能
- ch38 打造个人开发者品牌

---

> **小贴士**：端侧AI正在快速发展，今天只能在云端运行的模型，明天可能就能在你的手机上运行。保持关注最新的芯片技术和模型压缩技术，让你的App始终保持竞争力！
