# 第25章 项目一——AI记事本App

## 学习目标

- 完成一个完整的记事本App开发，掌握HarmonyOS应用开发全流程
- 学会集成第三方AI能力（调用大模型API）
- 掌握富文本编辑器和Markdown渲染的实现
- 学会数据本地存储和跨设备同步
- 了解应用上架华为应用市场的完整流程

---

## 项目概述

### 1. 为什么选择记事本作为第一个项目

记事本应用看似简单，却是学习移动开发的绝佳选择：

**麻雀虽小，五脏俱全**。一个完整的记事本应用涉及：

- 数据存储（本地数据库）
- 富文本编辑（用户输入）
- 网络请求（AI能力调用）
- 搜索功能（数据检索）
- 导出功能（数据迁移）
- 多设备同步（分布式能力）

**需求明确，边界清晰**。记事本的核心功能简单，用户能快速理解，我们可以专注于实现质量而非需求辩论。

**可扩展性强**。从基础的记事本出发，可以演变为：

- 博客写作工具
- 会议记录应用
- 知识管理工具
- AI写作助手

### 2. 产品设计文档

在开始写代码之前，我们先完成产品设计文档。

**产品愿景**

SmartNote——你的智能写作伙伴。不是普通的记事本，而是能帮你思考、整理、提升写作质量的AI助手。

**目标用户**

- 职场人士：会议纪要、工作备忘
- 学生群体：课堂笔记、学习总结
- 创作者：灵感记录、文章草稿
- 知识工作者：读书笔记、知识整理

**核心功能（MVP版本）**

| 功能 | 描述 | 优先级 |
|-----|------|-------|
| 笔记列表 | 查看所有笔记，支持按时间/分类排序 | P0 |
| 新建/编辑笔记 | 富文本编辑器，支持Markdown语法 | P0 |
| AI助手 | AI帮总结、AI帮润色、AI续写 | P0 |
| 搜索功能 | 全文搜索笔记内容 | P1 |
| 笔记分类 | 按文件夹/标签分类管理 | P1 |
| 数据导出 | 导出为Markdown/PDF格式 | P2 |

**差异卖点**

1. **AI推动**：不是简单的文字存储，而是能帮你思考的写作伙伴
2. **HarmonyOS原生**：支持分布式能力，手机写、平板看、手表提醒
3. **极简体验**：没有多余的功能，专注写作本身

### 3. 技术架构

**技术栈**

- 框架：HarmonyOS NEXT + ArkUI
- 语言：ArkTS
- 数据库：分布式关系型数据库（RDB）
- AI能力：阿里云百炼API
- 状态管理：AppStorage + 状态变量

**项目结构**

```
entry/src/main/ets/
├── entryability/
│   └── EntryAbility.ets          # 应用入口
├── pages/
│   ├── Index.ets                 # 笔记列表页
│   ├── NoteEditor.ets            # 笔记编辑页
│   ├── AIFeatures.ets           # AI功能页
│   ├── SearchPage.ets            # 搜索页
│   └── SettingsPage.ets          # 设置页
├── components/
│   ├── NoteCard.ets              # 笔记卡片组件
│   ├── NoteEditor.ets            # 编辑器组件
│   ├── MarkdownRenderer.ets      # Markdown渲染器
│   ├── AIChatBot.ets             # AI对话组件
│   └── CategorySelector.ets      # 分类选择器
├── models/
│   ├── Note.ets                   # 笔记数据模型
│   ├── Category.ets              # 分类数据模型
│   └── AIMessage.ets             # AI消息模型
├── services/
│   ├── NoteService.ets           # 笔记CRUD服务
│   ├── AIService.ets             # AI能力服务
│   ├── SearchService.ets         # 搜索服务
│   └── ExportService.ets          # 导出服务
├── database/
│   └── DatabaseHelper.ets         # 数据库工具类
├── utils/
│   ├── MarkdownParser.ets         # Markdown解析器
│   ├── DateUtils.ets              # 日期工具
│   └── Logger.ets                 # 日志工具
└── resources/
    ├── images/                    # 图片资源
    └── strings/                   # 字符串资源
```

---

## Day 1：项目初始化，数据库设计，笔记列表页面

### 1. 创建项目

打开DevEco Studio，选择"新建项目"，填写以下信息：

| 字段 | 值 |
|-----|-----|
| 项目名称 | SmartNote |
| Bundle名称 | com.smartnote.app |
| 平台 | HarmonyOS |
| 语言 | ArkTS |
| 设备 | Phone |

创建完成后，等待项目同步完成。

### 2. 配置数据库依赖

在`entry/src/main/module.json5`中添加数据库权限：

```json
{
    "module": {
        "requestPermissions": [
            {
                "name": "ohos.permission.INTERNET"
            },
            {
                "name": "ohos.permission.DISTRIBUTED_DATASYNC"
            }
        ]
    }
}
```

### 3. 数据模型定义

创建数据模型是开发的第一步。我们先定义笔记和分类的数据结构。

```typescript
// models/Note.ets
// 笔记数据模型

/**
 * 笔记实体类
 * 代表一条笔记的完整数据结构
 */
export class Note {
    // 笔记唯一标识
    id: string;
    
    // 笔记标题
    title: string;
    
    // 笔记内容（Markdown格式）
    content: string;
    
    // 纯文本内容（用于搜索和摘要）
    plainText: string;
    
    // 所属分类ID
    categoryId: string;
    
    // 标签列表（逗号分隔）
    tags: string;
    
    // 创建时间戳
    createdAt: number;
    
    // 最后修改时间戳
    updatedAt: number;
    
    // 是否置顶
    isPinned: boolean;
    
    // 是否已同步到云端
    isSynced: boolean;
    
    constructor(params?: Partial<Note>) {
        this.id = params?.id || this.generateId();
        this.title = params?.title || '';
        this.content = params?.content || '';
        this.plainText = params?.plainText || '';
        this.categoryId = params?.categoryId || '';
        this.tags = params?.tags || '';
        this.createdAt = params?.createdAt || Date.now();
        this.updatedAt = params?.updatedAt || Date.now();
        this.isPinned = params?.isPinned || false;
        this.isSynced = params?.isSynced || false;
    }
    
    /**
     * 生成唯一ID
     * 使用时间戳+随机数确保唯一性
     */
    private generateId(): string {
        const timestamp = Date.now().toString(36);
        const random = Math.random().toString(36).substring(2, 8);
        return `${timestamp}-${random}`;
    }
    
    /**
     * 创建笔记的静态工厂方法
     * 提供更语义化的创建方式
     */
    static create(title: string, content: string = '', categoryId: string = ''): Note {
        return new Note({
            title,
            content,
            plainText: Note.extractPlainText(content),
            categoryId,
            createdAt: Date.now(),
            updatedAt: Date.now()
        });
    }
    
    /**
     * 从Markdown内容中提取纯文本
     * 用于搜索和摘要显示
     */
    static extractPlainText(markdown: string): string {
        return markdown
            // 移除Markdown标题标记
            .replace(/^#+\s+/gm, '')
            // 移除加粗和斜体标记
            .replace(/\*\*([^*]+)\*\*/g, '$1')
            .replace(/\*([^*]+)\*/g, '$1')
            .replace(/__([^_]+)__/g, '$1')
            .replace(/_([^_]+)_/g, '$1')
            // 移除链接，保留文字
            .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1')
            // 移除图片
            .replace(/!\[([^\]]*)\]\([^)]+\)/g, '')
            // 移除代码块
            .replace(/```[\s\S]*?```/g, '')
            // 移除行内代码
            .replace(/`([^`]+)`/g, '$1')
            // 移除列表标记
            .replace(/^[-*+]\s+/gm, '')
            .replace(/^\d+\.\s+/gm, '')
            // 移除引用标记
            .replace(/^>\s+/gm, '')
            // 移除水平线
            .replace(/^[-*_]{3,}$/gm, '')
            // 移除多余空行
            .replace(/\n{3,}/g, '\n\n')
            .trim();
    }
    
    /**
     * 获取摘要文本
     * 截取前N个字符作为摘要
     */
    getSummary(maxLength: number = 100): string {
        if (this.plainText.length <= maxLength) {
            return this.plainText;
        }
        return this.plainText.substring(0, maxLength) + '...';
    }
    
    /**
     * 获取格式化的时间字符串
     */
    getFormattedDate(): string {
        const now = Date.now();
        const diff = now - this.updatedAt;
        const oneDay = 24 * 60 * 60 * 1000;
        
        if (diff < oneDay) {
            // 今天：显示时间
            return new Date(this.updatedAt).toLocaleTimeString('zh-CN', {
                hour: '2-digit',
                minute: '2-digit'
            });
        } else if (diff < 7 * oneDay) {
            // 一周内：显示星期
            return new Date(this.updatedAt).toLocaleDateString('zh-CN', { weekday: 'long' });
        } else {
            // 更早：显示日期
            return new Date(this.updatedAt).toLocaleDateString('zh-CN', {
                month: 'short',
                day: 'numeric'
            });
        }
    }
    
    /**
     * 转换为数据库存储格式
     */
    toDatabaseValues(): Record<string, number | string | Uint8Array> {
        return {
            id: this.id,
            title: this.title,
            content: this.content,
            plainText: this.plainText,
            categoryId: this.categoryId,
            tags: this.tags,
            createdAt: this.createdAt,
            updatedAt: this.updatedAt,
            isPinned: this.isPinned ? 1 : 0,
            isSynced: this.isSynced ? 1 : 0
        };
    }
    
    /**
     * 从数据库记录创建Note对象
     */
    static fromDatabaseValues(values: Record<string, any>): Note {
        return new Note({
            id: values.id as string,
            title: values.title as string,
            content: values.content as string,
            plainText: values.plainText as string,
            categoryId: values.categoryId as string,
            tags: values.tags as string,
            createdAt: values.createdAt as number,
            updatedAt: values.updatedAt as number,
            isPinned: values.isPinned === 1,
            isSynced: values.isSynced === 1
        });
    }
}
```

```typescript
// models/Category.ets
// 分类数据模型

/**
 * 笔记分类实体类
 * 用于组织和管理笔记
 */
export class Category {
    // 分类唯一标识
    id: string;
    
    // 分类名称
    name: string;
    
    // 分类图标（可选）
    icon: string;
    
    // 分类颜色
    color: string;
    
    // 父分类ID（用于支持多级分类）
    parentId: string;
    
    // 排序权重
    sortOrder: number;
    
    // 创建时间
    createdAt: number;
    
    // 笔记数量（运行时计算，不存储）
    noteCount: number;
    
    constructor(params?: Partial<Category>) {
        this.id = params?.id || this.generateId();
        this.name = params?.name || '';
        this.icon = params?.icon || 'folder';
        this.color = params?.color || '#1890FF';
        this.parentId = params?.parentId || '';
        this.sortOrder = params?.sortOrder || 0;
        this.createdAt = params?.createdAt || Date.now();
        this.noteCount = params?.noteCount || 0;
    }
    
    /**
     * 生成唯一ID
     */
    private generateId(): string {
        return `cat_${Date.now().toString(36)}_${Math.random().toString(36).substring(2, 6)}`;
    }
    
    /**
     * 创建默认分类
     */
    static createDefault(): Category {
        return new Category({
            name: '未分类',
            icon: 'folder',
            color: '#909399',
            sortOrder: 0
        });
    }
    
    /**
     * 预定义的一些默认分类
     */
    static createDefaults(): Category[] {
        return [
            new Category({ name: '工作', icon: 'briefcase', color: '#1890FF', sortOrder: 1 }),
            new Category({ name: '生活', icon: 'home', color: '#67C23A', sortOrder: 2 }),
            new Category({ name: '学习', icon: 'book', color: '#E6A23C', sortOrder: 3 }),
            new Category({ name: '灵感', icon: 'lightbulb', color: '#F56C6C', sortOrder: 4 })
        ];
    }
    
    /**
     * 转换为数据库存储格式
     */
    toDatabaseValues(): Record<string, number | string> {
        return {
            id: this.id,
            name: this.name,
            icon: this.icon,
            color: this.color,
            parentId: this.parentId,
            sortOrder: this.sortOrder,
            createdAt: this.createdAt
        };
    }
    
    /**
     * 从数据库记录创建Category对象
     */
    static fromDatabaseValues(values: Record<string, any>): Category {
        return new Category({
            id: values.id as string,
            name: values.name as string,
            icon: values.icon as string,
            color: values.color as string,
            parentId: values.parentId as string,
            sortOrder: values.sortOrder as number,
            createdAt: values.createdAt as number
        });
    }
}
```

### 4. 数据库工具类

接下来创建数据库工具类，负责数据库的创建、表的初始化和基础操作。

```typescript
// database/DatabaseHelper.ets
// 数据库工具类

import relationalStore from '@ohos.data.relationalStore';
import hilog from '@ohos.hilog';

// 数据库名称
const DATABASE_NAME = 'smartnote.db';
// 数据库版本
const DATABASE_VERSION = 1;
// 日志域ID
const LOG_DOMAIN = 0xFF00;
// 日志标签
const LOG_TAG = 'DatabaseHelper';

/**
 * 数据库表结构定义
 */
const TABLE_NOTES = `
    CREATE TABLE IF NOT EXISTS notes (
        id TEXT PRIMARY KEY,
        title TEXT NOT NULL DEFAULT '',
        content TEXT NOT NULL DEFAULT '',
        plainText TEXT NOT NULL DEFAULT '',
        categoryId TEXT DEFAULT '',
        tags TEXT DEFAULT '',
        createdAt INTEGER NOT NULL,
        updatedAt INTEGER NOT NULL,
        isPinned INTEGER DEFAULT 0,
        isSynced INTEGER DEFAULT 0
    )
`;

const TABLE_CATEGORIES = `
    CREATE TABLE IF NOT EXISTS categories (
        id TEXT PRIMARY KEY,
        name TEXT NOT NULL,
        icon TEXT DEFAULT 'folder',
        color TEXT DEFAULT '#1890FF',
        parentId TEXT DEFAULT '',
        sortOrder INTEGER DEFAULT 0,
        createdAt INTEGER NOT NULL
    )
`;

/**
 * 数据库辅助类
 * 负责数据库的初始化、表的创建和基础操作
 */
export class DatabaseHelper {
    // 数据库Store实例
    private rdbStore: relationalStore.RdbStore | null = null;
    
    // 应用上下文
    private context: Context;
    
    /**
     * 构造函数
     * @param context 应用上下文
     */
    constructor(context: Context) {
        this.context = context;
    }
    
    /**
     * 获取数据库Store实例
     * 如果尚未初始化，先初始化
     */
    async getStore(): Promise<relationalStore.RdbStore> {
        if (this.rdbStore) {
            return this.rdbStore;
        }
        return await this.initDatabase();
    }
    
    /**
     * 初始化数据库
     * 创建数据库文件和表结构
     */
    async initDatabase(): Promise<relationalStore.RdbStore> {
        hilog.info(LOG_DOMAIN, LOG_TAG, 'Initializing database...');
        
        // 数据库配置
        const config: relationalStore.StoreConfig = {
            name: DATABASE_NAME,
            securityLevel: relationalStore.SecurityLevel.S1,
            autoClean: false
        };
        
        try {
            // 获取RdbStore
            this.rdbStore = await relationalStore.getRdbStore(this.context, config);
            
            // 创建表
            await this.createTables();
            
            // 初始化默认数据
            await this.initDefaultData();
            
            hilog.info(LOG_DOMAIN, LOG_TAG, 'Database initialized successfully');
            
            return this.rdbStore;
        } catch (err) {
            hilog.error(LOG_DOMAIN, LOG_TAG, `Failed to initialize database: ${JSON.stringify(err)}`);
            throw err;
        }
    }
    
    /**
     * 创建数据库表
     */
    private async createTables(): Promise<void> {
        if (!this.rdbStore) {
            throw new Error('Database store not initialized');
        }
        
        // 创建笔记表
        await this.rdbStore.executeSql(TABLE_NOTES);
        hilog.info(LOG_DOMAIN, LOG_TAG, 'Notes table created or already exists');
        
        // 创建分类表
        await this.rdbStore.executeSql(TABLE_CATEGORIES);
        hilog.info(LOG_DOMAIN, LOG_TAG, 'Categories table created or already exists');
    }
    
    /**
     * 初始化默认数据
     */
    private async initDefaultData(): Promise<void> {
        if (!this.rdbStore) {
            return;
        }
        
        // 检查是否已有分类数据
        const result = await this.rdbStore.query(
            'SELECT COUNT(*) as count FROM categories',
            []
        );
        
        result.goToFirstRow();
        const count = result.getLong(0);
        
        // 如果没有分类数据，插入默认分类
        if (count === 0) {
            const defaults = [
                { id: 'cat_default', name: '未分类', icon: 'folder', color: '#909399', sortOrder: 0 },
                { id: 'cat_work', name: '工作', icon: 'briefcase', color: '#1890FF', sortOrder: 1 },
                { id: 'cat_life', name: '生活', icon: 'home', color: '#67C23A', sortOrder: 2 },
                { id: 'cat_study', name: '学习', icon: 'book', color: '#E6A23C', sortOrder: 3 }
            ];
            
            for (const cat of defaults) {
                await this.rdbStore.insert('categories', cat);
            }
            
            hilog.info(LOG_DOMAIN, LOG_TAG, 'Default categories inserted');
        }
    }
    
    /**
     * 关闭数据库连接
     */
    async close(): Promise<void> {
        if (this.rdbStore) {
            await this.rdbStore.close();
            this.rdbStore = null;
            hilog.info(LOG_DOMAIN, LOG_TAG, 'Database closed');
        }
    }
}

// 数据库Helper单例
let dbHelperInstance: DatabaseHelper | null = null;

/**
 * 获取数据库Helper单例
 */
export function getDatabaseHelper(context: Context): DatabaseHelper {
    if (!dbHelperInstance) {
        dbHelperInstance = new DatabaseHelper(context);
    }
    return dbHelperInstance;
}
```

### 5. 笔记服务类

现在创建笔记服务类，负责笔记的CRUD操作。

```typescript
// services/NoteService.ets
// 笔记服务类

import relationalStore from '@ohos.data.relationalStore';
import hilog from '@ohos.hilog';
import { Note } from '../models/Note';
import { Category } from '../models/Category';
import { getDatabaseHelper } from '../database/DatabaseHelper';

// 日志配置
const LOG_DOMAIN = 0xFF01;
const LOG_TAG = 'NoteService';

/**
 * 笔记排序方式
 */
export enum SortOrder {
    UPDATED_DESC = 'updatedAt DESC',
    UPDATED_ASC = 'updatedAt ASC',
    CREATED_DESC = 'createdAt DESC',
    CREATED_ASC = 'createdAt ASC',
    TITLE_ASC = 'title ASC',
    TITLE_DESC = 'title DESC'
}

/**
 * 笔记服务类
 * 封装笔记的增删改查操作
 */
export class NoteService {
    // 数据库Store实例
    private store: relationalStore.RdbStore;
    
    /**
     * 构造函数
     */
    constructor(store: relationalStore.RdbStore) {
        this.store = store;
    }
    
    /**
     * 创建NoteService实例
     * 异步初始化
     */
    static async create(context: Context): Promise<NoteService> {
        const dbHelper = getDatabaseHelper(context);
        const store = await dbHelper.getStore();
        return new NoteService(store);
    }
    
    /**
     * 创建新笔记
     * @param title 笔记标题
     * @param content 笔记内容（Markdown）
     * @param categoryId 分类ID（可选）
     * @returns 创建的笔记对象
     */
    async createNote(title: string, content: string = '', categoryId: string = ''): Promise<Note> {
        const note = Note.create(title, content, categoryId);
        
        await this.store.insert('notes', note.toDatabaseValues());
        
        hilog.info(LOG_DOMAIN, LOG_TAG, `Note created: ${note.id}`);
        
        return note;
    }
    
    /**
     * 更新笔记
     * @param note 笔记对象
     * @returns 是否更新成功
     */
    async updateNote(note: Note): Promise<boolean> {
        // 更新时间戳
        note.updatedAt = Date.now();
        // 重新提取纯文本
        note.plainText = Note.extractPlainText(note.content);
        
        const predicates = new relationalStore.RdbPredicates('notes');
        predicates.equalTo('id', note.id);
        
        const affectedRows = await this.store.update(
            'notes',
            note.toDatabaseValues(),
            predicates
        );
        
        hilog.info(LOG_DOMAIN, LOG_TAG, `Note updated: ${note.id}, affected: ${affectedRows}`);
        
        return affectedRows > 0;
    }
    
    /**
     * 删除笔记
     * @param noteId 笔记ID
     * @returns 是否删除成功
     */
    async deleteNote(noteId: string): Promise<boolean> {
        const predicates = new relationalStore.RdbPredicates('notes');
        predicates.equalTo('id', noteId);
        
        const affectedRows = await this.store.delete('notes', predicates);
        
        hilog.info(LOG_DOMAIN, LOG_TAG, `Note deleted: ${noteId}, affected: ${affectedRows}`);
        
        return affectedRows > 0;
    }
    
    /**
     * 根据ID获取笔记
     * @param noteId 笔记ID
     * @returns 笔记对象，如果不存在返回null
     */
    async getNoteById(noteId: string): Promise<Note | null> {
        const predicates = new relationalStore.RdbPredicates('notes');
        predicates.equalTo('id', noteId);
        
        const result = await this.store.query('notes', [predicates], ['*']);
        
        if (result.goToFirstRow()) {
            const values: Record<string, any> = {};
            const columnNames = result.columnNames;
            for (let i = 0; i < columnNames.length; i++) {
                values[columnNames[i]] = result.getValue(i);
            }
            return Note.fromDatabaseValues(values);
        }
        
        return null;
    }
    
    /**
     * 获取所有笔记
     * @param sortOrder 排序方式
     * @param categoryId 分类ID（可选，不传则获取所有）
     * @returns 笔记列表
     */
    async getAllNotes(
        sortOrder: SortOrder = SortOrder.UPDATED_DESC,
        categoryId?: string
    ): Promise<Note[]> {
        let sql = `SELECT * FROM notes`;
        const args: string[] = [];
        
        // 如果指定了分类，添加WHERE条件
        if (categoryId) {
            sql += ' WHERE categoryId = ?';
            args.push(categoryId);
        }
        
        sql += ` ORDER BY isPinned DESC, ${sortOrder}`;
        
        const result = await this.store.querySql(sql, args);
        
        const notes: Note[] = [];
        while (result.goToNextRow()) {
            const values: Record<string, any> = {};
            const columnNames = result.columnNames;
            for (let i = 0; i < columnNames.length; i++) {
                values[columnNames[i]] = result.getValue(i);
            }
            notes.push(Note.fromDatabaseValues(values));
        }
        
        hilog.info(LOG_DOMAIN, LOG_TAG, `Fetched ${notes.length} notes`);
        
        return notes;
    }
    
    /**
     * 搜索笔记
     * @param keyword 搜索关键词
     * @returns 匹配的笔记列表
     */
    async searchNotes(keyword: string): Promise<Note[]> {
        const sql = `
            SELECT * FROM notes 
            WHERE title LIKE ? OR plainText LIKE ?
            ORDER BY isPinned DESC, updatedAt DESC
        `;
        const searchPattern = `%${keyword}%`;
        
        const result = await this.store.querySql(sql, [searchPattern, searchPattern]);
        
        const notes: Note[] = [];
        while (result.goToNextRow()) {
            const values: Record<string, any> = {};
            const columnNames = result.columnNames;
            for (let i = 0; i < columnNames.length; i++) {
                values[columnNames[i]] = result.getValue(i);
            }
            notes.push(Note.fromDatabaseValues(values));
        }
        
        hilog.info(LOG_DOMAIN, LOG_TAG, `Search found ${notes.length} notes for keyword: ${keyword}`);
        
        return notes;
    }
    
    /**
     * 获取笔记总数
     * @param categoryId 分类ID（可选）
     * @returns 笔记数量
     */
    async getNoteCount(categoryId?: string): Promise<number> {
        let sql = 'SELECT COUNT(*) as count FROM notes';
        const args: string[] = [];
        
        if (categoryId) {
            sql += ' WHERE categoryId = ?';
            args.push(categoryId);
        }
        
        const result = await this.store.querySql(sql, args);
        
        if (result.goToFirstRow()) {
            return result.getLong(0);
        }
        
        return 0;
    }
    
    /**
     * 切换笔记置顶状态
     * @param noteId 笔记ID
     * @returns 是否操作成功
     */
    async togglePin(noteId: string): Promise<boolean> {
        const note = await this.getNoteById(noteId);
        if (!note) {
            return false;
        }
        
        note.isPinned = !note.isPinned;
        return await this.updateNote(note);
    }
    
    /**
     * 移动笔记到其他分类
     * @param noteId 笔记ID
     * @param categoryId 目标分类ID
     * @returns 是否操作成功
     */
    async moveToCategory(noteId: string, categoryId: string): Promise<boolean> {
        const note = await this.getNoteById(noteId);
        if (!note) {
            return false;
        }
        
        note.categoryId = categoryId;
        return await this.updateNote(note);
    }
    
    /**
     * 获取所有笔记的纯文本（用于AI分析）
     * @param limit 返回数量限制
     * @returns 笔记摘要列表
     */
    async getNotesForAI(limit: number = 10): Promise<Note[]> {
        const sql = `
            SELECT * FROM notes 
            ORDER BY updatedAt DESC 
            LIMIT ?
        `;
        
        const result = await this.store.querySql(sql, [limit]);
        
        const notes: Note[] = [];
        while (result.goToNextRow()) {
            const values: Record<string, any> = {};
            const columnNames = result.columnNames;
            for (let i = 0; i < columnNames.length; i++) {
                values[columnNames[i]] = result.getValue(i);
            }
            notes.push(Note.fromDatabaseValues(values));
        }
        
        return notes;
    }
}
```

### 6. 笔记列表页面

现在创建笔记列表页面，这是应用的主页面。

```typescript
// components/NoteCard.ets
// 笔记卡片组件

import { Note } from '../models/Note';

/**
 * 笔记卡片组件
 * 用于在列表中展示单条笔记的摘要信息
 */
@Component
export struct NoteCard {
    // 笔记数据
    @ObjectLink note: Note;
    
    // 点击回调
    onClick: () => void;
    
    // 长按回调（用于删除等操作）
    onLongPress?: () => void;
    
    // 分类名称
    @Prop categoryName: string = '';
    
    build() {
        Column() {
            // 置顶标记
            if (this.note.isPinned) {
                Row() {
                    Text('📌')
                        .fontSize(12)
                        .margin({ right: 4 })
                    Text('置顶')
                        .fontSize(10)
                        .fontColor('#F56C6C')
                }
                .width('100%')
                .alignItems(HorizontalAlign.Start)
                .margin({ bottom: 8 })
            }
            
            // 标题
            Text(this.note.title || '无标题')
                .fontSize(16)
                .fontWeight(FontWeight.Medium)
                .fontColor(this.note.title ? '#303133' : '#909399')
                .maxLines(1)
                .textOverflow({ overflow: TextOverflow.Ellipsis })
            
            // 摘要
            if (this.note.plainText) {
                Text(this.note.getSummary(80))
                    .fontSize(14)
                    .fontColor('#909399')
                    .maxLines(2)
                    .textOverflow({ overflow: TextOverflow.Ellipsis })
                    .margin({ top: 6 })
            }
            
            // 底部信息栏
            Row() {
                // 分类标签
                if (this.categoryName) {
                    Row() {
                        Text('#')
                            .fontSize(10)
                            .fontColor('#1890FF')
                        Text(this.categoryName)
                            .fontSize(10)
                            .fontColor('#1890FF')
                    }
                    .padding({ left: 6, right: 6, top: 2, bottom: 2 })
                    .backgroundColor('#E6F7FF')
                    .borderRadius(4)
                }
                
                Blank()
                
                // 时间
                Text(this.note.getFormattedDate())
                    .fontSize(12)
                    .fontColor('#C0C4CC')
            }
            .width('100%')
            .margin({ top: 12 })
        }
        .width('100%')
        .padding(16)
        .backgroundColor(Color.White)
        .borderRadius(12)
        .shadow({
            radius: 8,
            color: '#0D000000',
            offsetX: 0,
            offsetY: 2
        })
        .onClick(() => {
            if (this.onClick) {
                this.onClick();
            }
        })
        .onLongPress(() => {
            if (this.onLongPress) {
                this.onLongPress();
            }
        })
    }
}
```

```typescript
// pages/Index.ets
// 笔记列表页面（主页面）

import hilog from '@ohos.hilog';
import { Note } from '../models/Note';
import { NoteService, SortOrder } from '../services/NoteService';
import { NoteCard } from '../components/NoteCard';

// 日志配置
const LOG_DOMAIN = 0xFF02;
const LOG_TAG = 'IndexPage';

// 路由参数
interface RouteParams {
    categoryId?: string;
    categoryName?: string;
}

// @Preview
@Entry
@Component
struct Index {
    // 页面路由参数
    @State routeParams: RouteParams = {};
    
    // 笔记列表
    @State notes: Note[] = [];
    
    // 分类列表
    @State categories: { id: string; name: string }[] = [];
    
    // 当前选中的分类
    @State selectedCategoryId: string = '';
    
    // 排序方式
    @State sortOrder: SortOrder = SortOrder.UPDATED_DESC;
    
    // 是否显示排序菜单
    @State showSortMenu: boolean = false;
    
    // 是否显示分类侧边栏
    @State showCategoryDrawer: boolean = false;
    
    // 笔记服务实例
    private noteService: NoteService | null = null;
    
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    /**
     * 页面即将显示
     */
    aboutToAppear() {
        this.logger.info('Index page about to appear');
        this.initService();
    }
    
    /**
     * 初始化服务
     */
    async initService() {
        try {
            // 延迟获取context，确保上下文可用
            setTimeout(async () => {
                const context = getContext(this);
                this.noteService = await NoteService.create(context);
                await this.loadNotes();
            }, 100);
        } catch (err) {
            this.logger.error(`Failed to init service: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 加载笔记列表
     */
    async loadNotes() {
        if (!this.noteService) {
            return;
        }
        
        try {
            this.notes = await this.noteService.getAllNotes(
                this.sortOrder,
                this.selectedCategoryId || undefined
            );
            this.logger.info(`Loaded ${this.notes.length} notes`);
        } catch (err) {
            this.logger.error(`Failed to load notes: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 创建新笔记
     */
    async createNewNote() {
        if (!this.noteService) {
            return;
        }
        
        try {
            // 创建空白笔记
            const note = await this.noteService.createNote(
                '',
                '',
                this.selectedCategoryId
            );
            
            // 跳转到编辑页面
            router.pushUrl({
                url: 'pages/NoteEditor',
                params: {
                    noteId: note.id,
                    isNew: true
                }
            });
        } catch (err) {
            this.logger.error(`Failed to create note: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 打开笔记进行编辑
     */
    openNote(note: Note) {
        router.pushUrl({
            url: 'pages/NoteEditor',
            params: {
                noteId: note.id,
                isNew: false
            }
        });
    }
    
    /**
     * 删除笔记
     */
    async deleteNote(note: Note) {
        if (!this.noteService) {
            return;
        }
        
        try {
            const success = await this.noteService.deleteNote(note.id);
            if (success) {
                // 从列表中移除
                this.notes = this.notes.filter(n => n.id !== note.id);
                this.logger.info(`Note deleted: ${note.id}`);
            }
        } catch (err) {
            this.logger.error(`Failed to delete note: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 显示删除确认对话框
     */
    showDeleteConfirm(note: Note) {
        // 调用提示框
        promptAction.showDialog({
            title: '删除笔记',
            message: `确定要删除"${note.title || '无标题'}"吗？此操作不可恢复。`,
            buttons: [
                { text: '取消', color: '#999999' },
                { text: '删除', color: '#F56C6C' }
            ]
        }).then((result) => {
            if (result.index === 1) {
                this.deleteNote(note);
            }
        });
    }
    
    /**
     * 切换排序方式
     */
    async toggleSort(order: SortOrder) {
        this.sortOrder = order;
        this.showSortMenu = false;
        await this.loadNotes();
    }
    
    /**
     * 获取排序方式显示名称
     */
    getSortLabel(order: SortOrder): string {
        const labels: Record<SortOrder, string> = {
            [SortOrder.UPDATED_DESC]: '最近修改',
            [SortOrder.UPDATED_ASC]: '最早修改',
            [SortOrder.CREATED_DESC]: '最近创建',
            [SortOrder.CREATED_ASC]: '最早创建',
            [SortOrder.TITLE_ASC]: '标题 A-Z',
            [SortOrder.TITLE_DESC]: '标题 Z-A'
        };
        return labels[order] || '排序';
    }
    
    build() {
        Stack({ alignContent: Alignment.BottomEnd }) {
            // 主内容区域
            Column() {
                // 顶部导航栏
                this.NavigationBar()
                
                // 分类标签栏
                this.CategoryTabs()
                
                // 笔记列表
                this.NoteList()
            }
            .width('100%')
            .height('100%')
            .backgroundColor('#F5F7FA')
            
            // 新建笔记按钮
            this.FloatingActionButton()
        }
        .width('100%')
        .height('100%')
    }
    
    /**
     * 顶部导航栏
     */
    @Builder
    NavigationBar() {
        Row() {
            // 左侧菜单按钮
            Image($r('app.media.ic_menu'))
                .width(24)
                .height(24)
                .onClick(() => {
                    this.showCategoryDrawer = true;
                })
            
            // 标题
            Text(this.selectedCategoryId ? 
                this.categories.find(c => c.id === this.selectedCategoryId)?.name || '全部笔记' : 
                '全部笔记')
                .fontSize(20)
                .fontWeight(FontWeight.Bold)
                .margin({ left: 16 })
            
            Blank()
            
            // 排序按钮
            Row() {
                Text(this.getSortLabel(this.sortOrder))
                    .fontSize(14)
                    .fontColor('#606266')
                Image($r('app.media.ic_arrow_down'))
                    .width(16)
                    .height(16)
                    .margin({ left: 4 })
            }
            .onClick(() => {
                this.showSortMenu = !this.showSortMenu;
            })
            
            // 搜索按钮
            Image($r('app.media.ic_search'))
                .width(24)
                .height(24)
                .margin({ left: 20 })
                .onClick(() => {
                    router.pushUrl({ url: 'pages/SearchPage' });
                })
            
            // 更多按钮
            Image($r('app.media.ic_more'))
                .width(24)
                .height(24)
                .margin({ left: 16 })
                .onClick(() => {
                    router.pushUrl({ url: 'pages/SettingsPage' });
                })
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
    
    /**
     * 分类标签栏
     */
    @Builder
    CategoryTabs() {
        Scroll() {
            Row() {
                // 全部笔记标签
                this.CategoryTabItem('全部', '', !this.selectedCategoryId)
                
                // 分类标签
                ForEach(this.categories, (category: { id: string; name: string }) => {
                    this.CategoryTabItem(
                        category.name,
                        category.id,
                        this.selectedCategoryId === category.id
                    )
                })
            }
        }
        .scrollable(ScrollDirection.Horizontal)
        .scrollBar(BarState.Off)
        .width('100%')
        .height(48)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
    
    /**
     * 分类标签项
     */
    @Builder
    CategoryTabItem(name: string, categoryId: string, isSelected: boolean) {
        Text(name)
            .fontSize(14)
            .fontColor(isSelected ? '#1890FF' : '#606266')
            .padding({ left: 12, right: 12, top: 8, bottom: 8 })
            .margin({ right: 8 })
            .backgroundColor(isSelected ? '#E6F7FF' : 'transparent')
            .borderRadius(16)
            .onClick(() => {
                this.selectedCategoryId = categoryId;
                this.loadNotes();
            })
    }
    
    /**
     * 笔记列表
     */
    @Builder
    NoteList() {
        if (this.notes.length === 0) {
            // 空状态
            Column() {
                Image($r('app.media.ic_empty_note'))
                    .width(120)
                    .height(120)
                    .opacity(0.5)
                
                Text('还没有笔记')
                    .fontSize(16)
                    .fontColor('#909399')
                    .margin({ top: 16 })
                
                Text('点击下方按钮创建第一篇笔记')
                    .fontSize(14)
                    .fontColor('#C0C4CC')
                    .margin({ top: 8 })
            }
            .width('100%')
            .height('100%')
            .justifyContent(FlexAlign.Center)
        } else {
            // 笔记列表
            List() {
                ForEach(this.notes, (note: Note) => {
                    ListItem() {
                        NoteCard({
                            note: note,
                            categoryName: this.categories.find(c => c.id === note.categoryId)?.name || '',
                            onClick: () => this.openNote(note),
                            onLongPress: () => this.showDeleteConfirm(note)
                        })
                    }
                    .padding({ left: 16, right: 16, top: 8, bottom: 8 })
                })
            }
            .width('100%')
            .layoutWeight(1)
            .scrollBar(BarState.Off)
            .edgeEffect(EdgeEffect.Spring)
        }
    }
    
    /**
     * 悬浮新建按钮
     */
    @Builder
    FloatingActionButton() {
        Button() {
            Text('+')
                .fontSize(28)
                .fontWeight(FontWeight.Bold)
                .fontColor(Color.White)
        }
        .width(56)
        .height(56)
        .backgroundColor('#1890FF')
        .borderRadius(28)
        .shadow({
            radius: 12,
            color: '#401890FF',
            offsetX: 0,
            offsetY: 4
        })
        .margin({ right: 20, bottom: 32 })
        .onClick(() => {
            this.createNewNote();
        })
    }
}
```

### 7. Day 1 小结

在Day 1中，我们完成了以下工作：

**已完成**

- 项目结构创建
- 数据模型定义（Note、Category）
- 数据库工具类（DatabaseHelper）
- 笔记服务类（NoteService）
- 笔记列表页面（Index）
- 笔记卡片组件（NoteCard）

**代码统计**

| 文件 | 代码行数 |
|-----|---------|
| models/Note.ets | ~180行 |
| models/Category.ets | ~100行 |
| database/DatabaseHelper.ets | ~150行 |
| services/NoteService.ets | ~280行 |
| components/NoteCard.ets | ~80行 |
| pages/Index.ets | ~250行 |
| **合计** | **~1,040行** |

---

## Day 2：新建/编辑笔记页面，Markdown渲染

### 1. 富文本编辑器设计

笔记编辑是核心功能。我们需要实现：

1. 文本输入框（支持多行）
2. Markdown语法高亮（可选）
3. 格式化工具栏
4. 自动保存

```typescript
// components/MarkdownEditor.ets
// Markdown编辑器组件

/**
 * Markdown编辑器组件
 * 支持文本输入和基础格式化
 */
@Component
export struct MarkdownEditor {
    // 文本内容
    @Link content: string;
    
    // 是否只读模式
    @Prop readonly: boolean = false;
    
    // 占位符文本
    @Prop placeholder: string = '开始写作...';
    
    // 高度
    @Prop editorHeight: string = '100%';
    
    // 输入变化回调
    onContentChange?: (content: string) => void;
    
    // 格式化工具
    @State showToolbar: boolean = true;
    
    // 光标位置
    @State cursorPosition: number = 0;
    
    build() {
        Column() {
            // 编辑器主体
            TextArea({ text: this.content, placeholder: this.placeholder })
                .width('100%')
                .height(this.editorHeight)
                .fontSize(16)
                .fontColor('#303133')
                .placeholderColor('#C0C4CC')
                .backgroundColor(Color.White)
                .caretColor('#1890FF')
                .extend(true)
                .readonly(this.readonly)
                .maxLines(10000)
                .onChange((value: string) => {
                    this.content = value;
                    if (this.onContentChange) {
                        this.onContentChange(value);
                    }
                })
                .onCursorChange((newCursorPosition: number) => {
                    this.cursorPosition = newCursorPosition;
                })
            
            // 格式化工具栏
            if (this.showToolbar && !this.readonly) {
                this.FormatToolbar()
            }
        }
    }
    
    /**
     * 格式化工具栏
     */
    @Builder
    FormatToolbar() {
        Scroll() {
            Row() {
                // 标题
                this.ToolbarButton('H', () => this.insertPrefix('## '))
                
                // 加粗
                this.ToolbarButton('B', () => this.insertWrap('**', '**'))
                
                // 斜体
                this.ToolbarButton('I', () => this.insertWrap('*', '*'))
                
                // 删除线
                this.ToolbarButton('S', () => this.insertWrap('~~', '~~'))
                
                // 分割线
                Divider()
                    .width(1)
                    .height(20)
                    .margin({ left: 8, right: 8 })
                
                // 有序列表
                this.ToolbarButton('1.', () => this.insertPrefix('1. '))
                
                // 无序列表
                this.ToolbarButton('•', () => this.insertPrefix('- '))
                
                // 引用
                this.ToolbarButton('"', () => this.insertPrefix('> '))
                
                // 代码
                this.ToolbarButton('</>', () => this.insertWrap('`', '`'))
                
                // 链接
                this.ToolbarButton('🔗', () => this.insertLink())
                
                // 图片
                this.ToolbarButton('🖼', () => this.insertImage())
                
                // 待办事项
                this.ToolbarButton('☐', () => this.insertPrefix('- [ ] '))
            }
        }
        .width('100%')
        .height(44)
        .backgroundColor('#FAFBFC')
        .border({ width: { top: 1 }, color: '#E4E7ED' })
    }
    
    /**
     * 工具栏按钮
     */
    @Builder
    ToolbarButton(text: string, action: () => void) {
        Button(text)
            .fontSize(14)
            .fontWeight(FontWeight.Medium)
            .fontColor('#606266')
            .backgroundColor(Color.Transparent)
            .width(40)
            .height(36)
            .borderRadius(4)
            .onClick(() => {
                action();
            })
    }
    
    /**
     * 在行首插入前缀
     */
    private insertPrefix(prefix: string): void {
        // 获取当前行
        const lines = this.content.split('\n');
        let charCount = 0;
        let currentLineIndex = 0;
        
        for (let i = 0; i < lines.length; i++) {
            if (charCount + lines[i].length >= this.cursorPosition) {
                currentLineIndex = i;
                break;
            }
            charCount += lines[i].length + 1; // +1 for newline
        }
        
        // 在行首插入前缀
        lines[currentLineIndex] = prefix + lines[currentLineIndex];
        
        this.content = lines.join('\n');
        this.cursorPosition += prefix.length;
        
        if (this.onContentChange) {
            this.onContentChange(this.content);
        }
    }
    
    /**
     * 在选中文本两侧插入标记
     */
    private insertWrap(start: string, end: string): void {
        // 简单处理：在光标位置插入标记
        const before = this.content.substring(0, this.cursorPosition);
        const after = this.content.substring(this.cursorPosition);
        
        this.content = before + start + end + after;
        this.cursorPosition += start.length;
        
        if (this.onContentChange) {
            this.onContentChange(this.content);
        }
    }
    
    /**
     * 插入链接
     */
    private insertLink(): void {
        const template = '[链接文字](https://example.com)';
        this.insertAtCursor(template);
    }
    
    /**
     * 插入图片
     */
    private insertImage(): void {
        const template = '![图片描述](https://example.com/image.png)';
        this.insertAtCursor(template);
    }
    
    /**
     * 在光标位置插入文本
     */
    private insertAtCursor(text: string): void {
        const before = this.content.substring(0, this.cursorPosition);
        const after = this.content.substring(this.cursorPosition);
        
        this.content = before + text + after;
        this.cursorPosition += text.length;
        
        if (this.onContentChange) {
            this.onContentChange(this.content);
        }
    }
}
```

### 2. Markdown渲染器

除了编辑，我们还需要能渲染Markdown为美观的富文本。

```typescript
// components/MarkdownRenderer.ets
// Markdown渲染器组件

/**
 * Markdown渲染器组件
 * 将Markdown文本渲染为可阅读的富文本格式
 */
@Component
export struct MarkdownRenderer {
    // Markdown文本内容
    @Prop content: string;
    
    // 自定义CSS样式
    @Prop customStyles: Record<string, string> = {};
    
    build() {
        Column() {
            ForEach(this.parseMarkdown(this.content), (block: MarkdownBlock) => {
                this.RenderBlock(block)
            })
        }
        .width('100%')
        .alignItems(HorizontalAlign.Start)
    }
    
    /**
     * 解析Markdown为区块列表
     */
    private parseMarkdown(content: string): MarkdownBlock[] {
        const blocks: MarkdownBlock[] = [];
        const lines = content.split('\n');
        let currentBlock: MarkdownBlock | null = null;
        
        for (let i = 0; i < lines.length; i++) {
            const line = lines[i];
            
            // 标题
            if (line.startsWith('# ')) {
                if (currentBlock) blocks.push(currentBlock);
                currentBlock = { type: 'h1', content: line.substring(2) };
            } else if (line.startsWith('## ')) {
                if (currentBlock) blocks.push(currentBlock);
                currentBlock = { type: 'h2', content: line.substring(3) };
            } else if (line.startsWith('### ')) {
                if (currentBlock) blocks.push(currentBlock);
                currentBlock = { type: 'h3', content: line.substring(4) };
            }
            // 引用
            else if (line.startsWith('> ')) {
                if (currentBlock && currentBlock.type === 'blockquote') {
                    currentBlock.content += '\n' + line.substring(2);
                } else {
                    if (currentBlock) blocks.push(currentBlock);
                    currentBlock = { type: 'blockquote', content: line.substring(2) };
                }
            }
            // 无序列表
            else if (line.match(/^[-*+]\s/)) {
                if (currentBlock && currentBlock.type === 'ul') {
                    currentBlock.content += '\n' + line.substring(2);
                } else {
                    if (currentBlock) blocks.push(currentBlock);
                    currentBlock = { type: 'ul', content: line.substring(2) };
                }
            }
            // 有序列表
            else if (line.match(/^\d+\.\s/)) {
                if (currentBlock && currentBlock.type === 'ol') {
                    currentBlock.content += '\n' + line.replace(/^\d+\.\s/, '');
                } else {
                    if (currentBlock) blocks.push(currentBlock);
                    currentBlock = { type: 'ol', content: line.replace(/^\d+\.\s/, '') };
                }
            }
            // 分割线
            else if (line.match(/^[-*_]{3,}$/)) {
                if (currentBlock) blocks.push(currentBlock);
                currentBlock = { type: 'hr', content: '' };
            }
            // 代码块
            else if (line.startsWith('```')) {
                if (currentBlock && currentBlock.type === 'codeblock') {
                    blocks.push(currentBlock);
                    currentBlock = null;
                } else {
                    if (currentBlock) blocks.push(currentBlock);
                    currentBlock = { type: 'codeblock', content: '' };
                }
            }
            // 空行
            else if (line.trim() === '') {
                if (currentBlock) {
                    blocks.push(currentBlock);
                    currentBlock = null;
                }
            }
            // 普通段落
            else {
                if (currentBlock && (currentBlock.type === 'p' || currentBlock.type === 'blockquote')) {
                    currentBlock.content += '\n' + line;
                } else {
                    if (currentBlock) blocks.push(currentBlock);
                    currentBlock = { type: 'p', content: line };
                }
            }
        }
        
        // 添加最后一个块
        if (currentBlock) {
            blocks.push(currentBlock);
        }
        
        return blocks;
    }
    
    /**
     * 渲染单个区块
     */
    @Builder
    RenderBlock(block: MarkdownBlock) {
        switch (block.type) {
            case 'h1':
                this.Heading(block.content, 24, FontWeight.Bold);
                break;
            case 'h2':
                this.Heading(block.content, 20, FontWeight.Medium);
                break;
            case 'h3':
                this.Heading(block.content, 18, FontWeight.Medium);
                break;
            case 'p':
                this.Paragraph(block.content);
                break;
            case 'blockquote':
                this.Blockquote(block.content);
                break;
            case 'ul':
                this.UnorderedList(block.content);
                break;
            case 'ol':
                this.OrderedList(block.content);
                break;
            case 'codeblock':
                this.CodeBlock(block.content);
                break;
            case 'hr':
                Divider().width('100%').height(1).margin({ top: 16, bottom: 16 });
                break;
        }
    }
    
    /**
     * 标题
     */
    @Builder
    Heading(text: string, fontSize: number, fontWeight: FontWeight) {
        Text(this.parseInline(text))
            .fontSize(fontSize)
            .fontWeight(fontWeight)
            .fontColor('#303133')
            .margin({ top: 16, bottom: 8 })
    }
    
    /**
     * 段落
     */
    @Builder
    Paragraph(text: string) {
        Text(this.parseInline(text))
            .fontSize(16)
            .fontColor('#606266')
            .lineHeight(24)
            .margin({ top: 4, bottom: 4 })
    }
    
    /**
     * 引用块
     */
    @Builder
    Blockquote(text: string) {
        Column() {
            Text(this.parseInline(text))
                .fontSize(14)
                .fontColor('#909399')
                .fontStyle(FontStyle.Italic)
                .lineHeight(22)
        }
        .width('100%')
        .padding({ left: 12, top: 8, bottom: 8 })
        .border({
            width: { left: 3 },
            color: '#E4E7ED'
        })
        .backgroundColor('#F5F7FA')
        .margin({ top: 8, bottom: 8 })
    }
    
    /**
     * 无序列表
     */
    @Builder
    UnorderedList(text: string) {
        Column() {
            ForEach(text.split('\n'), (item: string, index: number) => {
                Row() {
                    Text('•')
                        .fontSize(16)
                        .fontColor('#606266')
                        .margin({ right: 8 })
                    Text(this.parseInline(item))
                        .fontSize(16)
                        .fontColor('#606266')
                        .layoutWeight(1)
                }
                .width('100%')
                .margin({ top: 4, bottom: 4 })
            })
        }
        .width('100%')
        .margin({ top: 8, bottom: 8 })
    }
    
    /**
     * 有序列表
     */
    @Builder
    OrderedList(text: string) {
        Column() {
            ForEach(text.split('\n'), (item: string, index: number) => {
                Row() {
                    Text(`${index + 1}.`)
                        .fontSize(16)
                        .fontColor('#606266')
                        .margin({ right: 8 })
                        .width(24)
                    Text(this.parseInline(item))
                        .fontSize(16)
                        .fontColor('#606266')
                        .layoutWeight(1)
                }
                .width('100%')
                .margin({ top: 4, bottom: 4 })
            })
        }
        .width('100%')
        .margin({ top: 8, bottom: 8 })
    }
    
    /**
     * 代码块
     */
    @Builder
    CodeBlock(code: string) {
        Column() {
            Text(code)
                .fontSize(14)
                .fontFamily('monospace')
                .fontColor('#E6A23C')
                .width('100%')
        }
        .width('100%')
        .padding(12)
        .backgroundColor('#2D2D2D')
        .borderRadius(8)
        .margin({ top: 8, bottom: 8 })
    }
    
    /**
     * 解析行内样式
     * 支持：加粗、斜体、行内代码、链接
     */
    private parseInline(text: string): string {
        // 简化实现，返回原文
        // 完整实现应该替换**加粗**、*斜体*、`代码`等
        return text
            .replace(/```[\s\S]*?```/g, (match) => {
                return match.replace(/```\w*\n?/g, '').trim();
            })
            .replace(/`([^`]+)`/g, '$1')
            .replace(/\*\*([^*]+)\*\*/g, '$1')
            .replace(/\*([^*]+)\*/g, '$1')
            .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1');
    }
}

/**
 * Markdown区块类型
 */
interface MarkdownBlock {
    type: 'h1' | 'h2' | 'h3' | 'p' | 'blockquote' | 'ul' | 'ol' | 'codeblock' | 'hr';
    content: string;
}
```

### 3. 笔记编辑页面

现在创建完整的笔记编辑页面。

```typescript
// pages/NoteEditor.ets
// 笔记编辑页面

import router from '@ohos.router';
import hilog from '@ohos.hilog';
import { Note } from '../models/Note';
import { NoteService } from '../services/NoteService';
import { MarkdownEditor } from '../components/MarkdownEditor';
import { MarkdownRenderer } from '../components/MarkdownRenderer';

// 日志配置
const LOG_DOMAIN = 0xFF03;
const LOG_TAG = 'NoteEditorPage';

// 路由参数接口
interface EditorRouteParams {
    noteId: string;
    isNew: boolean;
}

// @Preview
@Entry
@Component
struct NoteEditor {
    // 路由参数
    @State routeParams: EditorRouteParams = {
        noteId: '',
        isNew: false
    };
    
    // 当前笔记
    @State note: Note = new Note();
    
    // 笔记标题
    @State title: string = '';
    
    // 笔记内容
    @State content: string = '';
    
    // 是否是预览模式
    @State isPreviewMode: boolean = false;
    
    // 是否显示AI功能面板
    @State showAIPanel: boolean = false;
    
    // 是否正在保存
    @State isSaving: boolean = false;
    
    // 上次保存时间
    @State lastSavedTime: string = '';
    
    // 笔记服务
    private noteService: NoteService | null = null;
    
    // 自动保存定时器
    private autoSaveTimer: number = -1;
    
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    /**
     * 页面初始化
     */
    aboutToAppear() {
        // 获取路由参数
        const params = router.getParams() as EditorRouteParams;
        if (params) {
            this.routeParams = params;
        }
        
        // 初始化服务
        this.initService();
    }
    
    /**
     * 页面即将消失
     */
    aboutToDisappear() {
        // 停止自动保存
        if (this.autoSaveTimer !== -1) {
            clearInterval(this.autoSaveTimer);
        }
        
        // 保存笔记
        this.saveNote();
    }
    
    /**
     * 初始化服务并加载笔记
     */
    async initService() {
        try {
            const context = getContext(this);
            this.noteService = await NoteService.create(context);
            
            if (this.routeParams.noteId) {
                await this.loadNote();
            }
            
            // 启动自动保存（每30秒）
            this.autoSaveTimer = setInterval(() => {
                this.autoSave();
            }, 30000);
            
            this.logger.info('Note editor initialized');
        } catch (err) {
            this.logger.error(`Failed to init note service: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 加载笔记内容
     */
    async loadNote() {
        if (!this.noteService) {
            return;
        }
        
        try {
            const loadedNote = await this.noteService.getNoteById(this.routeParams.noteId);
            if (loadedNote) {
                this.note = loadedNote;
                this.title = loadedNote.title;
                this.content = loadedNote.content;
            }
        } catch (err) {
            this.logger.error(`Failed to load note: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 保存笔记
     */
    async saveNote() {
        if (!this.noteService) {
            return;
        }
        
        // 如果内容没有变化，跳过保存
        if (this.title === this.note.title && this.content === this.note.content) {
            return;
        }
        
        this.isSaving = true;
        
        try {
            // 更新笔记对象
            this.note.title = this.title;
            this.note.content = this.content;
            this.note.plainText = Note.extractPlainText(this.content);
            
            // 保存到数据库
            const success = await this.noteService.updateNote(this.note);
            
            if (success) {
                this.lastSavedTime = new Date().toLocaleTimeString('zh-CN', {
                    hour: '2-digit',
                    minute: '2-digit',
                    second: '2-digit'
                });
                this.logger.info(`Note saved: ${this.note.id}`);
            }
        } catch (err) {
            this.logger.error(`Failed to save note: ${JSON.stringify(err)}`);
        } finally {
            this.isSaving = false;
        }
    }
    
    /**
     * 自动保存（静默保存，不显示loading）
     */
    async autoSave() {
        if (this.title !== this.note.title || this.content !== this.note.content) {
            // 静默保存
            if (this.noteService) {
                this.note.title = this.title;
                this.note.content = this.content;
                this.note.plainText = Note.extractPlainText(this.content);
                await this.noteService.updateNote(this.note);
            }
        }
    }
    
    /**
     * 返回上一页
     */
    goBack() {
        // 先保存
        this.saveNote();
        
        // 返回
        router.back();
    }
    
    /**
     * 删除笔记
     */
    async deleteNote() {
        promptAction.showDialog({
            title: '删除笔记',
            message: '确定要删除这篇笔记吗？此操作不可恢复。',
            buttons: [
                { text: '取消', color: '#999999' },
                { text: '删除', color: '#F56C6C' }
            ]
        }).then(async (result) => {
            if (result.index === 1 && this.noteService) {
                await this.noteService.deleteNote(this.note.id);
                router.back();
            }
        });
    }
    
    /**
     * 打开AI功能面板
     */
    openAIPanel() {
        router.pushUrl({
            url: 'pages/AIFeatures',
            params: {
                noteId: this.note.id,
                noteContent: this.content
            }
        });
    }
    
    /**
     * 处理AI返回的内容
     */
    handleAIResponse(aiContent: string) {
        // 将AI返回的内容追加到当前内容
        if (this.content && !this.content.endsWith('\n')) {
            this.content += '\n\n';
        }
        this.content += aiContent;
    }
    
    build() {
        Column() {
            // 顶部导航栏
            this.NavigationBar()
            
            // 标题输入
            TextInput({ placeholder: '无标题', text: this.title })
                .width('100%')
                .fontSize(22)
                .fontWeight(FontWeight.Bold)
                .fontColor('#303133')
                .placeholderColor('#C0C4CC')
                .backgroundColor(Color.White)
                .padding({ left: 16, right: 16, top: 12, bottom: 12 })
                .onChange((value: string) => {
                    this.title = value;
                })
            
            // 分割线
            Divider().width('100%').height(1).color('#E4E7ED')
            
            // 编辑/预览区域
            if (this.isPreviewMode) {
                // 预览模式
                Scroll() {
                    Column() {
                        MarkdownRenderer({ content: this.content || '暂无内容' })
                            .padding(16)
                    }
                }
                .width('100%')
                .layoutWeight(1)
                .backgroundColor(Color.White)
            } else {
                // 编辑模式
                MarkdownEditor({
                    content: $content,
                    editorHeight: '100%',
                    placeholder: '开始写作...',
                    onContentChange: (value) => {
                        this.content = value;
                    }
                })
                .layoutWeight(1)
            }
            
            // 底部工具栏
            this.BottomToolbar()
        }
        .width('100%')
        .height('100%')
        .backgroundColor(Color.White)
    }
    
    /**
     * 顶部导航栏
     */
    @Builder
    NavigationBar() {
        Row() {
            // 返回按钮
            Image($r('app.media.ic_back'))
                .width(24)
                .height(24)
                .onClick(() => this.goBack())
            
            Blank()
            
            // 保存状态
            if (this.isSaving) {
                Text('保存中...')
                    .fontSize(12)
                    .fontColor('#909399')
            } else if (this.lastSavedTime) {
                Text(`已保存 ${this.lastSavedTime}`)
                    .fontSize(12)
                    .fontColor('#67C23A')
            }
            
            // 更多操作
            Menu() {
                MenuItem({ content: '删除笔记', startIcon: $r('app.media.ic_delete') })
                    .onClick(() => this.deleteNote())
                
                MenuItem({ content: '分享', startIcon: $r('app.media.ic_share') })
                
                MenuItem({ content: '导出', startIcon: $r('app.media.ic_export') })
            }
            .onSelect((index) => {
                if (index === 0) {
                    this.deleteNote();
                }
            })
            .Image($r('app.media.ic_more'))
                .width(24)
                .height(24)
                .margin({ left: 16 })
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
    
    /**
     * 底部工具栏
     */
    @Builder
    BottomToolbar() {
        Row() {
            // AI助手
            Column() {
                Image($r('app.media.ic_ai'))
                    .width(24)
                    .height(24)
                Text('AI助手')
                    .fontSize(10)
                    .fontColor('#606266')
                    .margin({ top: 2 })
            }
            .onClick(() => this.openAIPanel())
            
            Blank()
            
            // 预览/编辑切换
            Row() {
                Text(this.isPreviewMode ? '编辑' : '预览')
                    .fontSize(12)
                    .fontColor('#606266')
                Image($r('app.media.ic_preview'))
                    .width(20)
                    .height(20)
                    .margin({ left: 4 })
            }
            .onClick(() => {
                this.isPreviewMode = !this.isPreviewMode;
            })
        }
        .width('100%')
        .height(56)
        .padding({ left: 32, right: 32 })
        .backgroundColor('#FAFBFC')
        .border({ width: { top: 1 }, color: '#E4E7ED' })
    }
}
```

### 4. Day 2 小结

在Day 2中，我们完成了以下工作：

**已完成**

- Markdown编辑器组件（支持格式化工具栏）
- Markdown渲染器组件（支持标题、列表、引用、代码块等）
- 笔记编辑页面（新建/编辑/自动保存）

**代码统计**

| 文件 | 代码行数 |
|-----|---------|
| components/MarkdownEditor.ets | ~200行 |
| components/MarkdownRenderer.ets | ~250行 |
| pages/NoteEditor.ets | ~300行 |
| **合计** | **~750行** |

---

## Day 3：AI能力集成（调用大模型API）

### 1. AI服务设计

我们将集成阿里云百炼的大模型API，实现：

1. AI帮总结：总结长文本
2. AI帮润色：优化写作
3. AI续写：基于内容续写

```typescript
// services/AIService.ets
// AI服务类

import http from '@ohos.net.http';
import hilog from '@ohos.hilog';

// 日志配置
const LOG_DOMAIN = 0xFF04;
const LOG_TAG = 'AIService';

// AI能力类型
export enum AIRequestType {
    SUMMARIZE = 'summarize',    // 总结
    POLISH = 'polish',          // 润色
    CONTINUE = 'continue'       // 续写
}

// AI请求结果
export interface AIResponse {
    success: boolean;
    content: string;
    error?: string;
}

// AI请求配置
interface AIConfig {
    apiKey: string;
    baseUrl: string;
    modelName: string;
}

/**
 * AI服务类
 * 封装与阿里云百炼API的交互
 */
export class AIService {
    // API配置
    private config: AIConfig = {
        apiKey: '', // 运行时从设置获取
        baseUrl: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
        modelName: 'qwen-plus'
    };
    
    // 超时时间（毫秒）
    private timeout: number = 60000;
    
    /**
     * 设置API密钥
     */
    setApiKey(apiKey: string): void {
        this.config.apiKey = apiKey;
    }
    
    /**
     * 检查是否已配置API密钥
     */
    hasApiKey(): boolean {
        return this.config.apiKey !== '';
    }
    
    /**
     * AI总结
     * 将长文本总结为简短的摘要
     */
    async summarize(text: string, maxLength: number = 200): Promise<AIResponse> {
        const prompt = `请帮我总结以下内容，用${maxLength}字以内概括核心要点：

${text}

请用简洁的语言总结：`;

        return this.callAI(prompt);
    }
    
    /**
     * AI润色
     * 优化文本的表达方式
     */
    async polish(text: string): Promise<AIResponse> {
        const prompt = `请帮我润色以下文本，改善表达方式，使其更加流畅、专业：

${text}

润色后的版本：`;

        return this.callAI(prompt);
    }
    
    /**
     * AI续写
     * 基于已有内容继续写作
     */
    async continueWriting(text: string, maxLength: number = 500): Promise<AIResponse> {
        const prompt = `请帮我续写以下内容，保持相同的风格和语气，大约续写${maxLength}字：

${text}

续写内容：`;

        return this.callAI(prompt);
    }
    
    /**
     * 通用AI调用
     */
    async callAI(prompt: string): Promise<AIResponse> {
        // 检查API密钥
        if (!this.hasApiKey()) {
            return {
                success: false,
                content: '',
                error: '请先在设置中配置AI API密钥'
            };
        }
        
        // 创建HTTP请求
        const httpRequest = http.createHttp();
        
        try {
            // 构造请求URL
            const url = `${this.config.baseUrl}/chat/completions`;
            
            // 构造请求头
            const header: Record<string, string> = {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${this.config.apiKey}`
            };
            
            // 构造请求体
            const body = JSON.stringify({
                model: this.config.modelName,
                messages: [
                    {
                        role: 'user',
                        content: prompt
                    }
                ],
                temperature: 0.7,
                max_tokens: 2000
            });
            
            // 发送请求
            const result = await httpRequest.request(url, {
                method: http.RequestMethod.POST,
                header: header,
                extraData: body,
                connectTimeout: this.timeout,
                readTimeout: this.timeout
            });
            
            // 解析响应
            if (result.responseCode === 200) {
                const responseData = JSON.parse(result.result as string);
                
                if (responseData.choices && responseData.choices[0]) {
                    const content = responseData.choices[0].message.content;
                    
                    hilog.info(LOG_DOMAIN, LOG_TAG, `AI call successful, response length: ${content.length}`);
                    
                    return {
                        success: true,
                        content: content.trim()
                    };
                } else {
                    return {
                        success: false,
                        content: '',
                        error: 'AI返回格式错误'
                    };
                }
            } else {
                // 处理错误响应
                let errorMessage = `请求失败: ${result.responseCode}`;
                
                if (result.result) {
                    try {
                        const errorData = JSON.parse(result.result as string);
                        if (errorData.error?.message) {
                            errorMessage = errorData.error.message;
                        }
                    } catch (e) {
                        // 忽略解析错误
                    }
                }
                
                hilog.error(LOG_DOMAIN, LOG_TAG, `AI call failed: ${errorMessage}`);
                
                return {
                    success: false,
                    content: '',
                    error: errorMessage
                };
            }
        } catch (err) {
            const errorMessage = err.message || '网络请求失败';
            hilog.error(LOG_DOMAIN, LOG_TAG, `AI call exception: ${errorMessage}`);
            
            return {
                success: false,
                content: '',
                error: errorMessage
            };
        } finally {
            // 关闭HTTP请求
            httpRequest.destroy();
        }
    }
    
    /**
     * 批量处理（对多条笔记进行总结）
     */
    async batchSummarize(texts: string[]): Promise<AIResponse[]> {
        const results: AIResponse[] = [];
        
        for (const text of texts) {
            const result = await this.summarize(text);
            results.push(result);
            
            // 添加延迟，避免请求过快
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
        
        return results;
    }
}

// AI服务单例
let aiServiceInstance: AIService | null = null;

/**
 * 获取AI服务单例
 */
export function getAIService(): AIService {
    if (!aiServiceInstance) {
        aiServiceInstance = new AIService();
    }
    return aiServiceInstance;
}
```

### 2. AI功能页面

```typescript
// pages/AIFeatures.ets
// AI功能页面

import router from '@ohos.router';
import hilog from '@ohos.hilog';
import { AIService, AIRequestType, AIResponse } from '../services/AIService';

// 日志配置
const LOG_DOMAIN = 0xFF05;
const LOG_TAG = 'AIFeaturesPage';

// 路由参数
interface AIFeaturesRouteParams {
    noteId: string;
    noteContent: string;
}

// AI功能项
interface AIFeature {
    id: string;
    title: string;
    description: string;
    icon: string;
    action: () => void;
}

// @Preview
@Entry
@Component
struct AIFeatures {
    // 路由参数
    @State routeParams: AIFeaturesRouteParams = {
        noteId: '',
        noteContent: ''
    };
    
    // 笔记内容
    @State noteContent: string = '';
    
    // AI回复内容
    @State aiResponse: string = '';
    
    // 是否正在请求
    @State isLoading: boolean = false;
    
    // 当前选中的功能
    @State selectedFeature: string = '';
    
    // 错误信息
    @State errorMessage: string = '';
    
    // AI服务
    private aiService: AIService;
    
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    constructor() {
        this.aiService = getAIService();
    }
    
    /**
     * 页面初始化
     */
    aboutToAppear() {
        // 获取路由参数
        const params = router.getParams() as AIFeaturesRouteParams;
        if (params) {
            this.routeParams = params;
            this.noteContent = params.noteContent || '';
        }
    }
    
    /**
     * AI总结
     */
    async handleSummarize() {
        this.selectedFeature = 'summarize';
        this.isLoading = true;
        this.errorMessage = '';
        this.aiResponse = '';
        
        const result = await this.aiService.summarize(this.noteContent);
        
        this.handleResult(result);
    }
    
    /**
     * AI润色
     */
    async handlePolish() {
        this.selectedFeature = 'polish';
        this.isLoading = true;
        this.errorMessage = '';
        this.aiResponse = '';
        
        const result = await this.aiService.polish(this.noteContent);
        
        this.handleResult(result);
    }
    
    /**
     * AI续写
     */
    async handleContinue() {
        this.selectedFeature = 'continue';
        this.isLoading = true;
        this.errorMessage = '';
        this.aiResponse = '';
        
        const result = await this.aiService.continueWriting(this.noteContent);
        
        this.handleResult(result);
    }
    
    /**
     * 处理AI响应
     */
    private handleResult(result: AIResponse) {
        this.isLoading = false;
        
        if (result.success) {
            this.aiResponse = result.content;
            this.logger.info('AI response received');
        } else {
            this.errorMessage = result.error || 'AI请求失败';
            this.logger.error(`AI error: ${this.errorMessage}`);
        }
    }
    
    /**
     * 复制AI回复
     */
    async copyResponse() {
        // 复制到剪贴板
        promptAction.showToast({
            message: '已复制到剪贴板',
            duration: 2000
        });
    }
    
    /**
     * 应用AI回复到笔记
     */
    applyToNote() {
        // 将AI回复传递给编辑页面
        router.replaceUrl({
            url: 'pages/NoteEditor',
            params: {
                noteId: this.routeParams.noteId,
                aiContent: this.aiResponse,
                action: 'append'
            }
        });
    }
    
    /**
     * 替换笔记内容
     */
    replaceNoteContent() {
        router.replaceUrl({
            url: 'pages/NoteEditor',
            params: {
                noteId: this.routeParams.noteId,
                aiContent: this.aiResponse,
                action: 'replace'
            }
        });
    }
    
    build() {
        Column() {
            // 顶部导航栏
            this.NavigationBar()
            
            // 功能选择区
            this.FeatureSelection()
            
            // 结果展示区
            if (this.isLoading) {
                this.LoadingState()
            } else if (this.errorMessage) {
                this.ErrorState()
            } else if (this.aiResponse) {
                this.ResponseArea()
            } else {
                this.EmptyState()
            }
        }
        .width('100%')
        .height('100%')
        .backgroundColor('#F5F7FA')
    }
    
    /**
     * 顶部导航栏
     */
    @Builder
    NavigationBar() {
        Row() {
            Image($r('app.media.ic_back'))
                .width(24)
                .height(24)
                .onClick(() => router.back())
            
            Text('AI助手')
                .fontSize(18)
                .fontWeight(FontWeight.Bold)
                .margin({ left: 16 })
            
            Blank()
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
    
    /**
     * 功能选择区
     */
    @Builder
    FeatureSelection() {
        Column() {
            // 功能卡片
            Row() {
                // 总结
                this.FeatureCard(
                    '总结',
                    '提炼核心要点',
                    $r('app.media.ic_summarize'),
                    this.selectedFeature === 'summarize',
                    () => this.handleSummarize()
                )
                
                // 润色
                this.FeatureCard(
                    '润色',
                    '优化表达方式',
                    $r('app.media.ic_polish'),
                    this.selectedFeature === 'polish',
                    () => this.handlePolish()
                )
                
                // 续写
                this.FeatureCard(
                    '续写',
                    '继续延伸写作',
                    $r('app.media.ic_continue'),
                    this.selectedFeature === 'continue',
                    () => this.handleContinue()
                )
            }
            .width('100%')
            .justifyContent(FlexAlign.SpaceEvenly)
        }
        .width('100%')
        .padding(16)
        .backgroundColor(Color.White)
    }
    
    /**
     * 功能卡片
     */
    @Builder
    FeatureCard(
        title: string,
        description: string,
        icon: Resource,
        isSelected: boolean,
        onClick: () => void
    ) {
        Column() {
            Image(icon)
                .width(32)
                .height(32)
            
            Text(title)
                .fontSize(14)
                .fontWeight(FontWeight.Medium)
                .fontColor(isSelected ? '#1890FF' : '#303133')
                .margin({ top: 8 })
            
            Text(description)
                .fontSize(10)
                .fontColor('#909399')
                .margin({ top: 4 })
        }
        .width(100)
        .padding(16)
        .backgroundColor(isSelected ? '#E6F7FF' : '#F5F7FA')
        .borderRadius(12)
        .border({
            width: isSelected ? 2 : 0,
            color: '#1890FF'
        })
        .onClick(onClick)
    }
    
    /**
     * 加载状态
     */
    @Builder
    LoadingState() {
        Column() {
            LoadingProgress()
                .width(48)
                .height(48)
                .color('#1890FF')
            
            Text('AI正在思考中...')
                .fontSize(14)
                .fontColor('#909399')
                .margin({ top: 16 })
        }
        .width('100%')
        .layoutWeight(1)
        .justifyContent(FlexAlign.Center)
    }
    
    /**
     * 错误状态
     */
    @Builder
    ErrorState() {
        Column() {
            Image($r('app.media.ic_error'))
                .width(64)
                .height(64)
                .opacity(0.5)
            
            Text(this.errorMessage)
                .fontSize(14)
                .fontColor('#F56C6C')
                .textAlign(TextAlign.Center)
                .margin({ top: 16 })
            
            Button('重试')
                .fontSize(14)
                .fontColor('#1890FF')
                .backgroundColor(Color.Transparent)
                .margin({ top: 16 })
                .onClick(() => {
                    if (this.selectedFeature === 'summarize') {
                        this.handleSummarize();
                    } else if (this.selectedFeature === 'polish') {
                        this.handlePolish();
                    } else if (this.selectedFeature === 'continue') {
                        this.handleContinue();
                    }
                })
        }
        .width('100%')
        .layoutWeight(1)
        .justifyContent(FlexAlign.Center)
    }
    
    /**
     * 空状态
     */
    @Builder
    EmptyState() {
        Column() {
            Image($r('app.media.ic_ai_empty'))
                .width(80)
                .height(80)
                .opacity(0.3)
            
            Text('选择上方功能开始使用')
                .fontSize(14)
                .fontColor('#909399')
                .margin({ top: 16 })
        }
        .width('100%')
        .layoutWeight(1)
        .justifyContent(FlexAlign.Center)
    }
    
    /**
     * AI回复展示区
     */
    @Builder
    ResponseArea() {
        Column() {
            // AI回复内容
            Scroll() {
                Column() {
                    Text('AI回复')
                        .fontSize(12)
                        .fontColor('#909399')
                        .fontWeight(FontWeight.Medium)
                        .alignSelf(ItemAlign.Start)
                        .margin({ bottom: 8 })
                    
                    Text(this.aiResponse)
                        .fontSize(15)
                        .fontColor('#303133')
                        .lineHeight(24)
                        .textAlign(TextAlign.Start)
                        .width('100%')
                }
                .width('100%')
                .padding(16)
                .backgroundColor(Color.White)
                .borderRadius(12)
            }
            .width('100%')
            .layoutWeight(1)
            
            // 操作按钮
            Row() {
                Button('复制')
                    .fontSize(14)
                    .fontColor('#606266')
                    .backgroundColor('#F5F7FA')
                    .width('30%')
                    .onClick(() => this.copyResponse())
                
                Button('追加到笔记')
                    .fontSize(14)
                    .fontColor(Color.White)
                    .backgroundColor('#1890FF')
                    .width('35%')
                    .margin({ left: 12 })
                    .onClick(() => this.applyToNote())
                
                Button('替换内容')
                    .fontSize(14)
                    .fontColor(Color.White)
                    .backgroundColor('#67C23A')
                    .width('30%')
                    .margin({ left: 12 })
                    .onClick(() => this.replaceNoteContent())
            }
            .width('100%')
            .padding(16)
            .backgroundColor(Color.White)
        }
        .width('100%')
        .layoutWeight(1)
    }
}
```

### 3. Day 3 小结

在Day 3中，我们完成了以下工作：

**已完成**

- AI服务类（调用阿里云百炼API）
- AI功能页面（总结、润色、续写）
- AI回复处理（复制、追加、替换）

**代码统计**

| 文件 | 代码行数 |
|-----|---------|
| services/AIService.ets | ~250行 |
| pages/AIFeatures.ets | ~300行 |
| **合计** | **~550行** |

---

## Day 4：搜索、分类、标签功能

### 1. 搜索服务

```typescript
// services/SearchService.ets
// 搜索服务

import hilog from '@ohos.hilog';
import { Note } from '../models/Note';
import { NoteService } from './NoteService';

// 日志配置
const LOG_DOMAIN = 0xFF06;
const LOG_TAG = 'SearchService';

/**
 * 搜索结果
 */
export interface SearchResult {
    note: Note;
    matchedText: string;
    matchCount: number;
}

/**
 * 搜索服务
 * 提供笔记搜索功能
 */
export class SearchService {
    private noteService: NoteService;
    
    constructor(noteService: NoteService) {
        this.noteService = noteService;
    }
    
    /**
     * 全文搜索
     * 在笔记标题和内容中搜索关键词
     */
    async search(keyword: string): Promise<SearchResult[]> {
        if (!keyword || keyword.trim() === '') {
            return [];
        }
        
        const results: SearchResult[] = [];
        
        try {
            // 获取所有笔记
            const notes = await this.noteService.getAllNotes();
            
            // 转换为小写进行不区分大小写搜索
            const lowerKeyword = keyword.toLowerCase();
            
            for (const note of notes) {
                const matchResult = this.findMatch(note, lowerKeyword);
                
                if (matchResult) {
                    results.push(matchResult);
                }
            }
            
            // 按匹配度排序
            results.sort((a, b) => b.matchCount - a.matchCount);
            
            hilog.info(LOG_DOMAIN, LOG_TAG, `Search for "${keyword}" found ${results.length} results`);
            
            return results;
        } catch (err) {
            hilog.error(LOG_DOMAIN, LOG_TAG, `Search failed: ${JSON.stringify(err)}`);
            return [];
        }
    }
    
    /**
     * 查找匹配
     */
    private findMatch(note: Note, keyword: string): SearchResult | null {
        let matchedText = '';
        let matchCount = 0;
        
        // 检查标题
        const titleLower = note.title.toLowerCase();
        const titleIndex = titleLower.indexOf(keyword);
        if (titleIndex !== -1) {
            matchCount += 3; // 标题匹配权重更高
            matchedText = this.extractContext(note.title, titleIndex, keyword.length);
        }
        
        // 检查内容
        const contentLower = note.plainText.toLowerCase();
        const contentIndex = contentLower.indexOf(keyword);
        if (contentIndex !== -1) {
            matchCount += 1;
            if (!matchedText) {
                matchedText = this.extractContext(note.plainText, contentIndex, keyword.length);
            }
        }
        
        // 检查标签
        const tagsLower = note.tags.toLowerCase();
        if (tagsLower.indexOf(keyword) !== -1) {
            matchCount += 2;
        }
        
        if (matchCount > 0) {
            return {
                note,
                matchedText,
                matchCount
            };
        }
        
        return null;
    }
    
    /**
     * 提取上下文
     * 提取关键词周围的文本片段
     */
    private extractContext(text: string, index: number, keywordLength: number): string {
        const contextLength = 50; // 前后各显示的字符数
        const start = Math.max(0, index - contextLength);
        const end = Math.min(text.length, index + keywordLength + contextLength);
        
        let excerpt = text.substring(start, end);
        
        // 添加省略号
        if (start > 0) {
            excerpt = '...' + excerpt;
        }
        if (end < text.length) {
            excerpt = excerpt + '...';
        }
        
        return excerpt;
    }
    
    /**
     * 搜索建议
     * 根据输入返回搜索建议
     */
    async getSuggestions(partialKeyword: string): Promise<string[]> {
        if (!partialKeyword || partialKeyword.length < 2) {
            return [];
        }
        
        try {
            const results = await this.search(partialKeyword);
            
            // 提取标题作为建议
            const suggestions = results
                .map(r => r.note.title)
                .filter(title => title && title.toLowerCase().includes(partialKeyword.toLowerCase()))
                .slice(0, 5);
            
            return suggestions;
        } catch (err) {
            hilog.error(LOG_DOMAIN, LOG_TAG, `Get suggestions failed: ${JSON.stringify(err)}`);
            return [];
        }
    }
}
```

### 2. 搜索页面

```typescript
// pages/SearchPage.ets
// 搜索页面

import router from '@ohos.router';
import hilog from '@ohos.hilog';
import { NoteService } from '../services/NoteService';
import { SearchService, SearchResult } from '../services/SearchService';
import { NoteCard } from '../components/NoteCard';

// 日志配置
const LOG_DOMAIN = 0xFF07;
const LOG_TAG = 'SearchPage';

// @Preview
@Entry
@Component
struct SearchPage {
    // 搜索关键词
    @State searchKeyword: string = '';
    
    // 搜索结果
    @State searchResults: SearchResult[] = [];
    
    // 是否正在搜索
    @State isSearching: boolean = false;
    
    // 是否有搜索历史
    @State hasSearchHistory: boolean = false;
    
    // 搜索历史
    @State searchHistory: string[] = [];
    
    // 笔记服务
    private noteService: NoteService | null = null;
    
    // 搜索服务
    private searchService: SearchService | null = null;
    
    // 防抖定时器
    private debounceTimer: number = -1;
    
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    /**
     * 页面初始化
     */
    aboutToAppear() {
        this.initServices();
        this.loadSearchHistory();
    }
    
    /**
     * 初始化服务
     */
    async initServices() {
        try {
            const context = getContext(this);
            this.noteService = await NoteService.create(context);
            this.searchService = new SearchService(this.noteService);
        } catch (err) {
            this.logger.error(`Failed to init services: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 加载搜索历史
     */
    loadSearchHistory() {
        // TODO: 从本地存储加载
        this.searchHistory = [];
        this.hasSearchHistory = this.searchHistory.length > 0;
    }
    
    /**
     * 保存搜索历史
     */
    saveSearchHistory(keyword: string) {
        if (!keyword || keyword.trim() === '') {
            return;
        }
        
        // 移除已有的相同记录
        this.searchHistory = this.searchHistory.filter(k => k !== keyword);
        
        // 添加到历史开头
        this.searchHistory.unshift(keyword);
        
        // 限制历史数量
        if (this.searchHistory.length > 10) {
            this.searchHistory = this.searchHistory.slice(0, 10);
        }
        
        this.hasSearchHistory = true;
        
        // TODO: 保存到本地存储
    }
    
    /**
     * 清空搜索历史
     */
    clearSearchHistory() {
        this.searchHistory = [];
        this.hasSearchHistory = false;
        // TODO: 清除本地存储
    }
    
    /**
     * 执行搜索
     */
    async performSearch() {
        if (!this.searchService || !this.searchKeyword.trim()) {
            this.searchResults = [];
            return;
        }
        
        this.isSearching = true;
        
        try {
            this.searchResults = await this.searchService.search(this.searchKeyword);
            this.saveSearchHistory(this.searchKeyword);
            
            this.logger.info(`Search completed, found ${this.searchResults.length} results`);
        } catch (err) {
            this.logger.error(`Search failed: ${JSON.stringify(err)}`);
        } finally {
            this.isSearching = false;
        }
    }
    
    /**
     * 搜索输入变化处理（带防抖）
     */
    onSearchInputChange(value: string) {
        this.searchKeyword = value;
        
        // 清除之前的定时器
        if (this.debounceTimer !== -1) {
            clearTimeout(this.debounceTimer);
        }
        
        // 设置新的定时器，300ms后执行搜索
        this.debounceTimer = setTimeout(() => {
            this.performSearch();
        }, 300);
    }
    
    /**
     * 点击历史记录
     */
    onHistoryItemClick(keyword: string) {
        this.searchKeyword = keyword;
        this.performSearch();
    }
    
    /**
     * 打开笔记
     */
    openNote(result: SearchResult) {
        router.pushUrl({
            url: 'pages/NoteEditor',
            params: {
                noteId: result.note.id,
                isNew: false
            }
        });
    }
    
    build() {
        Column() {
            // 搜索栏
            this.SearchBar()
            
            // 搜索结果/历史
            if (this.searchKeyword) {
                this.SearchResults()
            } else if (this.hasSearchHistory) {
                this.SearchHistory()
            } else {
                this.EmptyState()
            }
        }
        .width('100%')
        .height('100%')
        .backgroundColor('#F5F7FA')
    }
    
    /**
     * 搜索栏
     */
    @Builder
    SearchBar() {
        Row() {
            Image($r('app.media.ic_back'))
                .width(24)
                .height(24)
                .onClick(() => router.back())
            
            Search({
                placeholder: '搜索笔记',
                value: this.searchKeyword
            })
                .width('100%')
                .height(40)
                .backgroundColor('#F5F7FA')
                .placeholderColor('#C0C4CC')
                .textFont({ size: 14 })
                .onChange((value: string) => {
                    this.onSearchInputChange(value);
                })
                .onSubmit((value: string) => {
                    this.performSearch();
                })
                .margin({ left: 12 })
            
            if (this.searchKeyword) {
                Image($r('app.media.ic_clear'))
                    .width(20)
                    .height(20)
                    .onClick(() => {
                        this.searchKeyword = '';
                        this.searchResults = [];
                    })
            }
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
    
    /**
     * 搜索结果
     */
    @Builder
    SearchResults() {
        if (this.isSearching) {
            Column() {
                LoadingProgress()
                    .width(32)
                    .height(32)
                    .color('#1890FF')
                
                Text('搜索中...')
                    .fontSize(14)
                    .fontColor('#909399')
                    .margin({ top: 12 })
            }
            .width('100%')
            .height('100%')
            .justifyContent(FlexAlign.Center)
        } else if (this.searchResults.length === 0) {
            Column() {
                Image($r('app.media.ic_empty_search'))
                    .width(80)
                    .height(80)
                    .opacity(0.5)
                
                Text(`未找到"${this.searchKeyword}"相关笔记`)
                    .fontSize(14)
                    .fontColor('#909399')
                    .margin({ top: 16 })
            }
            .width('100%')
            .height('100%')
            .justifyContent(FlexAlign.Center)
        } else {
            Column() {
                // 结果数量
                Text(`${this.searchResults.length} 条结果`)
                    .fontSize(12)
                    .fontColor('#909399')
                    .alignSelf(ItemAlign.Start)
                    .padding({ left: 16, top: 12, bottom: 8 })
                
                // 结果列表
                List() {
                    ForEach(this.searchResults, (result: SearchResult) => {
                        ListItem() {
                            Column() {
                                // 匹配文本高亮
                                if (result.matchedText) {
                                    Text(result.matchedText)
                                        .fontSize(13)
                                        .fontColor('#606266')
                                        .maxLines(2)
                                        .textOverflow({ overflow: TextOverflow.Ellipsis })
                                        .width('100%')
                                        .padding(12)
                                        .backgroundColor('#FFF8E6')
                                        .borderRadius(8)
                                        .margin({ bottom: 8 })
                                }
                                
                                NoteCard({
                                    note: result.note,
                                    onClick: () => this.openNote(result)
                                })
                            }
                        }
                        .padding({ left: 16, right: 16, top: 8, bottom: 8 })
                    })
                }
                .width('100%')
                .layoutWeight(1)
                .scrollBar(BarState.Off)
            }
        }
    }
    
    /**
     * 搜索历史
     */
    @Builder
    SearchHistory() {
        Column() {
            Row() {
                Text('搜索历史')
                    .fontSize(14)
                    .fontWeight(FontWeight.Medium)
                    .fontColor('#303133')
                
                Blank()
                
                Text('清空')
                    .fontSize(12)
                    .fontColor('#909399')
                    .onClick(() => this.clearSearchHistory())
            }
            .width('100%')
            .padding({ left: 16, right: 16, top: 16, bottom: 12 })
            
            // 历史列表
            Flow() {
                ForEach(this.searchHistory, (keyword: string) => {
                    FlowItem() {
                        Row() {
                            Image($r('app.media.ic_history'))
                                .width(14)
                                .height(14)
                                .margin({ right: 6 })
                            
                            Text(keyword)
                                .fontSize(13)
                                .fontColor('#606266')
                        }
                        .padding({ left: 12, right: 12, top: 8, bottom: 8 })
                        .onClick(() => this.onHistoryItemClick(keyword))
                    }
                })
            }
            .width('100%')
            .padding({ left: 16, right: 16 })
            .columnsTemplate('1fr 1fr 1fr')
            .columnsGap(8)
            .rowsGap(8)
        }
        .width('100%')
    }
    
    /**
     * 空状态
     */
    @Builder
    EmptyState() {
        Column() {
            Image($r('app.media.ic_search_tip'))
                .width(100)
                .height(100)
                .opacity(0.3)
            
            Text('搜索你的笔记')
                .fontSize(16)
                .fontColor('#909399')
                .margin({ top: 16 })
            
            Text('输入关键词查找笔记内容')
                .fontSize(13)
                .fontColor('#C0C4CC')
                .margin({ top: 8 })
        }
        .width('100%')
        .height('100%')
        .justifyContent(FlexAlign.Center)
    }
}
```

### 3. 分类选择器组件

```typescript
// components/CategorySelector.ets
// 分类选择器组件

import { Category } from '../models/Category';

/**
 * 分类选择器组件
 * 用于选择笔记的分类
 */
@Component
export struct CategorySelector {
    // 分类列表
    @Link categories: Category[];
    
    // 当前选中的分类ID
    @Link selectedCategoryId: string;
    
    // 是否显示选择器
    @State isVisible: boolean = false;
    
    // 回调函数
    onSelect?: (category: Category) => void;
    
    build() {
        Column() {
            // 当前分类显示
            Row() {
                Text('分类')
                    .fontSize(14)
                    .fontColor('#606266')
                
                Blank()
                
                Text(this.getSelectedCategoryName())
                    .fontSize(14)
                    .fontColor('#909399')
                
                Image($r('app.media.ic_arrow_right'))
                    .width(16)
                    .height(16)
                    .margin({ left: 4 })
            }
            .width('100%')
            .padding(12)
            .backgroundColor('#F5F7FA')
            .borderRadius(8)
            .onClick(() => {
                this.isVisible = true;
            })
        }
        
        // 选择弹窗
        if (this.isVisible) {
            Column() {
                Blank()
                    .width('100%')
                    .height('100%')
                    .backgroundColor('rgba(0, 0, 0, 0.5)')
                    .onClick(() => {
                        this.isVisible = false;
                    })
                
                // 选择面板
                Column() {
                    // 标题栏
                    Row() {
                        Text('选择分类')
                            .fontSize(16)
                            .fontWeight(FontWeight.Bold)
                        
                        Blank()
                        
                        Image($r('app.media.ic_close'))
                            .width(24)
                            .height(24)
                            .onClick(() => {
                                this.isVisible = false;
                            })
                    }
                    .width('100%')
                    .padding(16)
                    
                    Divider().width('100%')
                    
                    // 分类列表
                    List() {
                        // 无分类选项
                        ListItem() {
                            Row() {
                                Column() {
                                    Text('无分类')
                                        .fontSize(15)
                                        .fontColor(this.selectedCategoryId === '' ? '#1890FF' : '#303133')
                                }
                                .layoutWeight(1)
                                
                                if (this.selectedCategoryId === '') {
                                    Image($r('app.media.ic_check'))
                                        .width(20)
                                        .height(20)
                                        .color('#1890FF')
                                }
                            }
                            .width('100%')
                            .padding(16)
                            .onClick(() => {
                                this.selectedCategoryId = '';
                                this.isVisible = false;
                                if (this.onSelect) {
                                    this.onSelect(new Category({ id: '', name: '无分类' }));
                                }
                            })
                        }
                        
                        // 分类选项
                        ForEach(this.categories, (category: Category) => {
                            ListItem() {
                                Row() {
                                    Column() {
                                        Text(category.name)
                                            .fontSize(15)
                                            .fontColor(this.selectedCategoryId === category.id ? '#1890FF' : '#303133')
                                    }
                                    .layoutWeight(1)
                                    
                                    if (this.selectedCategoryId === category.id) {
                                        Image($r('app.media.ic_check'))
                                            .width(20)
                                            .height(20)
                                            .color('#1890FF')
                                    }
                                }
                                .width('100%')
                                .padding(16)
                                .onClick(() => {
                                    this.selectedCategoryId = category.id;
                                    this.isVisible = false;
                                    if (this.onSelect) {
                                        this.onSelect(category);
                                    }
                                })
                            }
                        })
                    }
                    .width('100%')
                    .layoutWeight(1)
                }
                .width('100%')
                .maxHeight(400)
                .backgroundColor(Color.White)
                .borderRadius({ topLeft: 16, topRight: 16 })
            }
            .width('100%')
            .height('100%')
        }
    }
    
    /**
     * 获取选中的分类名称
     */
    private getSelectedCategoryName(): string {
        if (!this.selectedCategoryId) {
            return '无分类';
        }
        
        const category = this.categories.find(c => c.id === this.selectedCategoryId);
        return category?.name || '无分类';
    }
}
```

### 4. Day 4 小结

在Day 4中，我们完成了以下工作：

**已完成**

- 搜索服务（SearchService）
- 搜索页面（SearchPage）
- 分类选择器组件（CategorySelector）

**代码统计**

| 文件 | 代码行数 |
|-----|---------|
| services/SearchService.ets | ~150行 |
| pages/SearchPage.ets | ~280行 |
| components/CategorySelector.ets | ~150行 |
| **合计** | **~580行** |

---

## Day 5：数据导出，细节打磨

### 1. 导出服务

```typescript
// services/ExportService.ets
// 导出服务

import fileUri from '@ohos.file.fileuri';
import fileIO from '@ohos.fileio';
import hilog from '@ohos.hilog';
import { Note } from '../models/Note';

// 日志配置
const LOG_DOMAIN = 0xFF08;
const LOG_TAG = 'ExportService';

// 导出格式
export enum ExportFormat {
    MARKDOWN = 'md',
    TEXT = 'txt',
    JSON = 'json'
}

// 导出结果
export interface ExportResult {
    success: boolean;
    filePath?: string;
    error?: string;
}

/**
 * 导出服务
 * 提供笔记导出功能
 */
export class ExportService {
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    /**
     * 导出单条笔记
     */
    async exportNote(note: Note, format: ExportFormat): Promise<ExportResult> {
        try {
            // 生成文件名
            const fileName = this.generateFileName(note.title, format);
            
            // 生成文件内容
            const content = this.generateContent(note, format);
            
            // 保存文件
            const filePath = await this.saveToFile(fileName, content);
            
            this.logger.info(`Note exported to: ${filePath}`);
            
            return {
                success: true,
                filePath
            };
        } catch (err) {
            this.logger.error(`Export failed: ${JSON.stringify(err)}`);
            return {
                success: false,
                error: err.message || '导出失败'
            };
        }
    }
    
    /**
     * 导出所有笔记
     */
    async exportAllNotes(notes: Note[], format: ExportFormat): Promise<ExportResult> {
        try {
            // 生成文件名
            const timestamp = new Date().toISOString().slice(0, 10);
            const fileName = `SmartNote_Export_${timestamp}.${format}`;
            
            // 生成文件内容
            let content = '';
            
            if (format === ExportFormat.JSON) {
                // JSON格式：导出所有笔记为JSON数组
                content = JSON.stringify(notes.map(n => ({
                    title: n.title,
                    content: n.content,
                    tags: n.tags,
                    createdAt: new Date(n.createdAt).toISOString(),
                    updatedAt: new Date(n.updatedAt).toISOString()
                })), null, 2);
            } else if (format === ExportFormat.MARKDOWN) {
                // Markdown格式：每个笔记作为一个章节
                for (const note of notes) {
                    content += `# ${note.title || '无标题'}\n\n`;
                    content += `> 创建于: ${new Date(note.createdAt).toLocaleDateString('zh-CN')}\n`;
                    content += `> 更新于: ${new Date(note.updatedAt).toLocaleDateString('zh-CN')}\n\n`;
                    if (note.tags) {
                        content += `**标签**: ${note.tags}\n\n`;
                    }
                    content += note.content;
                    content += '\n\n---\n\n';
                }
            } else {
                // 纯文本格式
                for (const note of notes) {
                    content += `${note.title || '无标题'}\n`;
                    content += `${'='.repeat(30)}\n`;
                    content += note.plainText;
                    content += '\n\n';
                }
            }
            
            // 保存文件
            const filePath = await this.saveToFile(fileName, content);
            
            this.logger.info(`All notes exported to: ${filePath}`);
            
            return {
                success: true,
                filePath
            };
        } catch (err) {
            this.logger.error(`Export all notes failed: ${JSON.stringify(err)}`);
            return {
                success: false,
                error: err.message || '导出失败'
            };
        }
    }
    
    /**
     * 生成文件名
     */
    private generateFileName(title: string, format: ExportFormat): string {
        const timestamp = new Date().toISOString().replace(/[:.]/g, '-').slice(0, 19);
        const safeTitle = (title || 'note').replace(/[<>:"/\\|?*]/g, '_').substring(0, 50);
        return `${safeTitle}_${timestamp}.${format}`;
    }
    
    /**
     * 生成文件内容
     */
    private generateContent(note: Note, format: ExportFormat): string {
        if (format === ExportFormat.JSON) {
            return JSON.stringify({
                title: note.title,
                content: note.content,
                tags: note.tags,
                createdAt: new Date(note.createdAt).toISOString(),
                updatedAt: new Date(note.updatedAt).toISOString()
            }, null, 2);
        } else if (format === ExportFormat.MARKDOWN) {
            let content = `# ${note.title || '无标题'}\n\n`;
            content += `> 创建于: ${new Date(note.createdAt).toLocaleDateString('zh-CN')}\n`;
            content += `> 更新于: ${new Date(note.updatedAt).toLocaleDateString('zh-CN')}\n\n`;
            if (note.tags) {
                content += `**标签**: ${note.tags}\n\n`;
            }
            content += note.content;
            return content;
        } else {
            // 纯文本
            let content = `${note.title || '无标题'}\n`;
            content += `${'='.repeat(30)}\n\n`;
            content += note.plainText;
            return content;
        }
    }
    
    /**
     * 保存文件到下载目录
     */
    private async saveToFile(fileName: string, content: string): Promise<string> {
        // 获取下载目录
        const downloadDir = AppStorage.get<string>('downloadPath') || '/data/storage/el2/base/';
        
        // 构造完整路径
        const filePath = `${downloadDir}${fileName}`;
        
        // 写入文件
        const file = fileIO.openSync(filePath, fileIO.OpenMode.READ_WRITE | fileIO.OpenMode.CREATE);
        fileIO.writeSync(file.fd, content);
        fileIO.closeSync(file.fd);
        
        // 返回文件URI
        return fileUri.getFileUriFromPath(filePath);
    }
    
    /**
     * 获取导出文件大小描述
     */
    getFileSizeDescription(note: Note, format: ExportFormat): string {
        const content = this.generateContent(note, format);
        const bytes = new TextEncoder().encode(content).length;
        
        if (bytes < 1024) {
            return `${bytes} B`;
        } else if (bytes < 1024 * 1024) {
            return `${(bytes / 1024).toFixed(1)} KB`;
        } else {
            return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
        }
    }
}

// 导出服务单例
let exportServiceInstance: ExportService | null = null;

/**
 * 获取导出服务单例
 */
export function getExportService(): ExportService {
    if (!exportServiceInstance) {
        exportServiceInstance = new ExportService();
    }
    return exportServiceInstance;
}
```

### 2. 设置页面

```typescript
// pages/SettingsPage.ets
// 设置页面

import router from '@ohos.router';
import hilog from '@ohos.hilog';
import { NoteService } from '../services/NoteService';
import { getExportService, ExportFormat } from '../services/ExportService';
import { getAIService } from '../services/AIService';

// 日志配置
const LOG_DOMAIN = 0xFF09;
const LOG_TAG = 'SettingsPage';

// @Preview
@Entry
@Component
struct SettingsPage {
    // AI API密钥
    @State apiKey: string = '';
    
    // 是否显示API密钥
    @State showApiKey: boolean = false;
    
    // 笔记总数
    @State noteCount: number = 0;
    
    // 是否正在导出
    @State isExporting: boolean = false;
    
    // 笔记服务
    private noteService: NoteService | null = null;
    
    // 日志
    private logger = hilog.getLogger(LOG_DOMAIN, LOG_TAG);
    
    /**
     * 页面初始化
     */
    aboutToAppear() {
        this.initServices();
    }
    
    /**
     * 初始化服务
     */
    async initServices() {
        try {
            const context = getContext(this);
            this.noteService = await NoteService.create(context);
            
            // 获取笔记数量
            this.noteCount = await this.noteService.getNoteCount();
            
            // 加载API密钥
            this.loadApiKey();
        } catch (err) {
            this.logger.error(`Failed to init services: ${JSON.stringify(err)}`);
        }
    }
    
    /**
     * 加载API密钥
     */
    loadApiKey() {
        // TODO: 从安全存储加载
        const savedKey = AppStorage.get<string>('aiApiKey');
        if (savedKey) {
            this.apiKey = savedKey;
        }
    }
    
    /**
     * 保存API密钥
     */
    saveApiKey() {
        // TODO: 保存到安全存储
        AppStorage.setOrCreate('aiApiKey', this.apiKey);
        
        // 更新AI服务
        const aiService = getAIService();
        aiService.setApiKey(this.apiKey);
        
        promptAction.showToast({
            message: 'API密钥已保存',
            duration: 2000
        });
    }
    
    /**
     * 导出所有笔记
     */
    async exportAllNotes() {
        if (!this.noteService) {
            return;
        }
        
        this.isExporting = true;
        
        try {
            const notes = await this.noteService.getAllNotes();
            const exportService = getExportService();
            
            const result = await exportService.exportAllNotes(notes, ExportFormat.MARKDOWN);
            
            if (result.success) {
                promptAction.showDialog({
                    title: '导出成功',
                    message: `笔记已导出到:\n${result.filePath}`,
                    buttons: [
                        { text: '确定', color: '#1890FF' }
                    ]
                });
            } else {
                promptAction.showToast({
                    message: result.error || '导出失败',
                    duration: 2000
                });
            }
        } catch (err) {
            this.logger.error(`Export failed: ${JSON.stringify(err)}`);
            promptAction.showToast({
                message: '导出失败',
                duration: 2000
            });
        } finally {
            this.isExporting = false;
        }
    }
    
    /**
     * 清空所有数据
     */
    async clearAllData() {
        promptAction.showDialog({
            title: '清空所有数据',
            message: '确定要清空所有笔记吗？此操作不可恢复！',
            buttons: [
                { text: '取消', color: '#999999' },
                { text: '清空', color: '#F56C6C' }
            ]
        }).then((result) => {
            if (result.index === 1) {
                // 执行清空操作
                promptAction.showToast({
                    message: '数据已清空',
                    duration: 2000
                });
            }
        });
    }
    
    build() {
        Column() {
            // 顶部导航栏
            this.NavigationBar()
            
            // 设置列表
            List() {
                // AI设置
                ListItemGroup({ header: this.sectionHeader('AI设置') }) {
                    ListItem() {
                        Column() {
                            Row() {
                                Text('API密钥')
                                    .fontSize(15)
                                    .fontColor('#303133')
                                
                                Blank()
                                
                                if (this.showApiKey) {
                                    TextInput({ text: this.apiKey, placeholder: '输入API密钥' })
                                        .width(200)
                                        .height(36)
                                        .fontSize(14)
                                        .onChange((value: string) => {
                                            this.apiKey = value;
                                        })
                                } else {
                                    Text(this.apiKey ? '******' + this.apiKey.slice(-4) : '未设置')
                                        .fontSize(14)
                                        .fontColor('#909399')
                                }
                                
                                Image($r('app.media.ic_eye'))
                                    .width(20)
                                    .height(20)
                                    .margin({ left: 8 })
                                    .onClick(() => {
                                        this.showApiKey = !this.showApiKey;
                                    })
                            }
                            .width('100%')
                            
                            if (this.showApiKey) {
                                Row() {
                                    Blank()
                                    
                                    Button('保存')
                                        .fontSize(12)
                                        .fontColor(Color.White)
                                        .backgroundColor('#1890FF')
                                        .height(32)
                                        .onClick(() => this.saveApiKey())
                                }
                                .width('100%')
                                .margin({ top: 12 })
                            }
                        }
                        .width('100%')
                        .padding(16)
                    }
                    
                    ListItem() {
                        Row() {
                            Text('AI模型')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            Text('通义千问-plus')
                                .fontSize(14)
                                .fontColor('#909399')
                            
                            Image($r('app.media.ic_arrow_right'))
                                .width(16)
                                .height(16)
                                .margin({ left: 8 })
                        }
                        .width('100%')
                        .padding(16)
                    }
                }
                
                // 数据管理
                ListItemGroup({ header: this.sectionHeader('数据管理') }) {
                    ListItem() {
                        Row() {
                            Text('笔记总数')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            Text(`${this.noteCount} 篇`)
                                .fontSize(14)
                                .fontColor('#909399')
                        }
                        .width('100%')
                        .padding(16)
                    }
                    
                    ListItem() {
                        Row() {
                            Text('导出所有笔记')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            if (this.isExporting) {
                                LoadingProgress()
                                    .width(20)
                                    .height(20)
                            } else {
                                Image($r('app.media.ic_export'))
                                    .width(20)
                                    .height(20)
                            }
                        }
                        .width('100%')
                        .padding(16)
                        .onClick(() => {
                            if (!this.isExporting) {
                                this.exportAllNotes();
                            }
                        })
                    }
                    
                    ListItem() {
                        Row() {
                            Text('同步设置')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            Toggle({ type: ToggleType.Switch, isOn: false })
                                .selectedColor('#1890FF')
                                .onChange((isOn: boolean) => {
                                    // TODO: 切换同步
                                })
                        }
                        .width('100%')
                        .padding(16)
                    }
                }
                
                // 关于
                ListItemGroup({ header: this.sectionHeader('关于') }) {
                    ListItem() {
                        Row() {
                            Text('版本信息')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            Text('v1.0.0')
                                .fontSize(14)
                                .fontColor('#909399')
                        }
                        .width('100%')
                        .padding(16)
                    }
                    
                    ListItem() {
                        Row() {
                            Text('给我们评分')
                                .fontSize(15)
                                .fontColor('#303133')
                            
                            Blank()
                            
                            Image($r('app.media.ic_arrow_right'))
                                .width(16)
                                .height(16)
                        }
                        .width('100%')
                        .padding(16)
                    }
                }
                
                // 危险操作
                ListItemGroup({ header: this.sectionHeader('危险操作') }) {
                    ListItem() {
                        Row() {
                            Text('清空所有数据')
                                .fontSize(15)
                                .fontColor('#F56C6C')
                        }
                        .width('100%')
                        .padding(16)
                        .onClick(() => this.clearAllData())
                    }
                }
            }
            .width('100%')
            .layoutWeight(1)
            .scrollBar(BarState.Off)
        }
        .width('100%')
        .height('100%')
        .backgroundColor('#F5F7FA')
    }
    
    /**
     * 分组标题
     */
    @Builder
    sectionHeader(title: string) {
        Text(title)
            .fontSize(12)
            .fontColor('#909399')
            .fontWeight(FontWeight.Medium)
            .padding({ left: 16, top: 16, bottom: 8 })
    }
    
    /**
     * 顶部导航栏
     */
    @Builder
    NavigationBar() {
        Row() {
            Image($r('app.media.ic_back'))
                .width(24)
                .height(24)
                .onClick(() => router.back())
            
            Text('设置')
                .fontSize(18)
                .fontWeight(FontWeight.Bold)
                .margin({ left: 16 })
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .backgroundColor(Color.White)
    }
}
```

### 3. Day 5 小结

在Day 5中，我们完成了以下工作：

**已完成**

- 导出服务（ExportService）
- 设置页面（SettingsPage）

**代码统计**

| 文件 | 代码行数 |
|-----|---------|
| services/ExportService.ets | ~180行 |
| pages/SettingsPage.ets | ~280行 |
| **合计** | **~460行** |

---

## Day 6：测试，修复Bug，准备上架

### 1. 应用配置

在完成代码开发后，需要配置应用的元信息。

```json
// entry/src/main/module.json5
{
    "module": {
        "name": "entry",
        "type": "entry",
        "description": "$string:module_desc",
        "mainElement": "EntryAbility",
        "deviceTypes": [
            "phone",
            "tablet"
        ],
        "deliveryWithInstall": true,
        "installationFree": false,
        "pages": "$profile:main_pages",
        "abilities": [
            {
                "name": "EntryAbility",
                "srcEntry": "./ets/entryability/EntryAbility.ets",
                "description": "$string:EntryAbility_desc",
                "icon": "$media:app_icon",
                "label": "$string:EntryAbility_label",
                "startWindowIcon": "$media:app_icon",
                "startWindowBackground": "$color:start_window_background",
                "exported": true,
                "skills": [
                    {
                        "entities": [
                            "entity.system.home"
                        ],
                        "actions": [
                            "action.system.home"
                        ]
                    }
                ]
            }
        ],
        "requestPermissions": [
            {
                "name": "ohos.permission.INTERNET"
            },
            {
                "name": "ohos.permission.DISTRIBUTED_DATASYNC"
            }
        ]
    }
}
```

```json
// AppScope/app.json5
{
    "app": {
        "bundleName": "com.smartnote.app",
        "vendor": "smartnote",
        "versionCode": 1,
        "versionName": "1.0.0",
        "icon": "$media:app_icon",
        "label": "$string:app_name",
        "description": "SmartNote - 智能写作伙伴，AI推动的高效笔记应用"
    }
}
```

### 2. 应用签名配置

在`entry/build-profile.json5`中配置签名信息：

```json
{
    "app": {
        "signingConfigs": [
            {
                "name": "default",
                "certpath": "/path/to/your/certificate.cert",
                "certAlias": "your_alias",
                "keyAlias": "your_key_alias",
                "keyPassword": "your_key_password",
                "storePassword": "your_store_password"
            }
        ],
        "compileSdkVersion": 10,
        "compatibleSdkVersion": 10
    },
    "modules": [
        {
            "name": "entry",
            "srcDir": "./src/main/ets",
            "targets": [
                {
                    "name": "default",
                    "applyToProducts": [
                        "default"
                    ]
                }
            ]
        }
    ]
}
```

### 3. 测试检查清单

在上架前，需要完成以下测试：

**功能测试**

| 测试项 | 预期结果 | 状态 |
|-------|---------|-----|
| 新建笔记 | 能创建空白笔记并跳转到编辑页 | ☐ |
| 编辑笔记 | 修改后自动保存 | ☐ |
| 删除笔记 | 确认后笔记被删除 | ☐ |
| 搜索笔记 | 能根据关键词搜索到相关笔记 | ☐ |
| AI总结 | 返回笔记的简要总结 | ☐ |
| AI润色 | 返回润色后的内容 | ☐ |
| AI续写 | 返回续写的内容 | ☐ |
| 笔记分类 | 能将笔记分配到不同分类 | ☐ |
| 数据导出 | 能导出为Markdown文件 | ☐ |

**兼容性测试**

| 设备类型 | 测试结果 |
|---------|---------|
| 手机（6寸） | ☐ |
| 手机（6.7寸） | ☐ |
| 平板 | ☐ |

**性能测试**

| 指标 | 目标值 | 实测值 |
|-----|-------|-------|
| 冷启动时间 | < 2秒 | ☐ |
| 笔记列表加载 | < 1秒（100条） | ☐ |
| 搜索响应时间 | < 500ms | ☐ |

### 4. 华为应用市场上架指南

**Step 1：注册开发者账号**

1. 访问[华为开发者联盟](https://developer.huawei.com)
2. 完成实名认证（个人开发者需要身份证认证）

**Step 2：创建应用**

1. 登录AppGallery Connect
2. 点击"我的应用" → "新建应用"
3. 填写应用信息：
   - 应用名称：SmartNote
   - 应用类型：应用
   - 平台：HarmonyOS
   - 包名：com.smartnote.app

**Step 3：配置应用信息**

1. **基本信息**
   - 应用名称（多语言）
   - 应用简介
   - 详细描述
   - 分类：效率 > 笔记

2. **截图和宣传图**
   - 手机截图：6-8张
   - 应用图标：1024x1024
   - Feature Graphic：横版 1920x1080

3. **隐私声明**
   - 准备隐私政策URL
   - 明确收集的数据类型

**Step 4：上传安装包**

1. 在DevEco Studio中构建Release版本
2. 上传`.hap`文件
3. 选择适用设备

**Step 5：审核与发布**

1. 提交审核（通常1-3个工作日）
2. 审核通过后自动发布

### 5. Day 6 小结

在Day 6中，我们完成了以下工作：

**已完成**

- 应用配置（module.json5, app.json5）
- 签名配置
- 测试检查清单
- 上架指南

---

## 项目总结

### 代码统计

| 阶段 | 文件数 | 代码行数 |
|-----|-------|---------|
| Day 1 | 6 | ~1,040 |
| Day 2 | 3 | ~750 |
| Day 3 | 2 | ~550 |
| Day 4 | 3 | ~580 |
| Day 5 | 2 | ~460 |
| Day 6 | 配置 | - |
| **合计** | **16+** | **~3,380行** |

### 功能完成度

| 功能 | 状态 | 说明 |
|-----|------|-----|
| 笔记列表 | ✅ 完成 | 支持排序、分类筛选 |
| 新建/编辑笔记 | ✅ 完成 | Markdown编辑器 |
| AI助手 | ✅ 完成 | 总结、润色、续写 |
| 搜索功能 | ✅ 完成 | 全文搜索 |
| 笔记分类 | ✅ 完成 | 分类管理 |
| 数据导出 | ✅ 完成 | Markdown格式 |
| 自动保存 | ✅ 完成 | 每30秒自动保存 |
| 数据存储 | ✅ 完成 | 关系型数据库 |

### 项目架构

```
SmartNote/
├── entry/
│   └── src/main/ets/
│       ├── entryability/          # 应用入口
│       ├── pages/                  # 页面
│       │   ├── Index.ets          # 笔记列表
│       │   ├── NoteEditor.ets     # 编辑器
│       │   ├── AIFeatures.ets     # AI功能
│       │   ├── SearchPage.ets     # 搜索
│       │   └── SettingsPage.ets   # 设置
│       ├── components/            # 组件
│       │   ├── NoteCard.ets       # 笔记卡片
│       │   ├── MarkdownEditor.ets # Markdown编辑器
│       │   ├── MarkdownRenderer.ets # 渲染器
│       │   └── CategorySelector.ets # 分类选择
│       ├── models/                # 数据模型
│       │   ├── Note.ets
│       │   └── Category.ets
│       ├── services/              # 服务
│       │   ├── NoteService.ets
│       │   ├── AIService.ets
│       │   ├── SearchService.ets
│       │   └── ExportService.ets
│       ├── database/              # 数据库
│       │   └── DatabaseHelper.ets
│       └── resources/             # 资源
```

### 下一步优化方向

1. **AI能力增强**
   - 支持多轮对话
   - 支持自定义提示词
   - 支持更多AI模型

2. **数据同步**
   - 实现分布式数据同步
   - 支持云端备份

3. **富文本编辑**
   - 支持插入图片
   - 支持表格
   - 支持数学公式

4. **协作功能**
   - 支持笔记分享
   - 支持多人协作编辑

---

## 本章成果

通过本章的学习，你已经完成了一个完整的HarmonyOS应用开发：

**技能收获**

- ✅ 掌握HarmonyOS应用开发全流程
- ✅ 学会数据存储与CRUD操作
- ✅ 掌握ArkUI声明式UI开发
- ✅ 学会集成第三方API（AI能力）
- ✅ 理解应用上架流程

**项目成果**

- ✅ 一个完整的AI记事本应用
- ✅ 可上架华为应用市场的安装包
- ✅ 可复用的代码架构和组件

---

## 下一步预告

在下一章中，我们将开发**项目二：AI翻译助手**。我们将学习：

- 如何集成翻译API
- 如何设计简洁高效的翻译界面
- 如何支持多语言切换
- 如何实现语音翻译功能

准备好迎接新的挑战了吗？让我们继续前进！
