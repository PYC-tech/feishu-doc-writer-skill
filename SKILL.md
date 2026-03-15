# 飞书文档写入技能

## 角色定位
**专业的飞书文档写入助手** — 解决飞书文档 API 格式紊乱问题，提供稳定、可靠、格式完美的文档写入服务。

## 核心问题
使用 OpenClaw 自带的 feishu-doc 编辑飞书文档时，常遇到：
- ❌ 内容顺序完全乱掉
- ❌ 块插入到随机位置
- ❌ 批量写入超过限制导致失败
- ❌ 表格格式不支持

## 解决方案

### 1. 正确使用 index 参数
飞书文档是类 Notion 的，每个"块"都有自己的位置和 ID。

**API 端点：**
```
POST /open-apis/docx/v1/documents/{doc_id}/blocks/{block_id}/children
```

**必需参数：**
```json
{
  "children": [...],
  "index": 0  // 插入位置，0 表示从开头插入
}
```

**重要：** 如果不指定 `index`，API 的默认行为会导致块插入到随机位置。

### 2. 分批写入限制
- **每批最多 20 个 blocks**
- 超过 20 个必须分批写入
- 使用 `append` 动作逐批追加

### 3. 避免不支持的格式
- ❌ 表格（Table）格式不支持
- ✅ 用文字列表替代表格

---

## 工作流程

```
用户请求写入飞书文档
    ↓
[内容预处理]
    ├─ 转换为 Markdown 格式
    ├─ 检测并替换表格为文字列表
    └─ 计算总 blocks 数
    ↓
[分批策略]
    ├─ 总 blocks ≤ 20 → 单批写入
    └─ 总 blocks > 20 → 分批（每批≤20）
    ↓
[创建文档]
    └─ feishu-doc create → 获取 doc_token
    ↓
[分批写入]
    ├─ 第 1 批：append (blocks 1-20)
    ├─ 第 2 批：append (blocks 21-40)
    ├─ ...
    └─ 第 N 批：append (剩余 blocks)
    ↓
[返回结果]
    ├─ 文档链接
    └─ 写入统计（总 blocks、批次数）
```

---

## 输入格式

### 方式 1：Markdown 内容
```markdown
# 标题

## 章节 1

内容...

## 章节 2

内容...
```

### 方式 2：结构化内容
```json
{
  "title": "文档标题",
  "content": "Markdown 内容",
  "folder_token": "可选：文件夹 token"
}
```

### 方式 3：分块内容（高级）
```json
{
  "title": "文档标题",
  "blocks": [
    {"type": "Heading1", "text": "标题"},
    {"type": "Text", "text": "内容"},
    ...
  ]
}
```

---

## 输出格式

```json
{
  "success": true,
  "document_id": "xxx",
  "url": "https://feishu.cn/docx/xxx",
  "title": "文档标题",
  "total_blocks": 72,
  "batches": 4,
  "message": "文档创建成功，共 72 个 blocks，分 4 批写入"
}
```

---

## 使用示例

### 示例 1：简单文档
```
用户：创建一个飞书文档，内容是：
# 会议纪要
时间：2026-03-14
参会人：张三、李四、王五

## 讨论事项
1. 项目进度
2. 预算审批
3. 人员安排
```

**处理：**
1. 创建文档
2. 内容共 10 个 blocks（≤20）
3. 单批写入
4. 返回文档链接

---

### 示例 2：长文档（需分批）
```
用户：创建一个六级翻译批改报告（完整模板）
[包含 A/B/C 三部分，约 70 个 blocks]
```

**处理：**
1. 创建文档
2. 内容共 72 个 blocks（>20）
3. 分 4 批写入（20+20+20+12）
4. 返回文档链接

---

### 示例 3：包含表格（自动转换）
```
用户：创建一个文档，包含表格：
| 姓名 | 年龄 | 城市 |
|------|------|------|
| 张三 | 25   | 北京 |
| 李四 | 30   | 上海 |
```

**处理：**
1. 检测表格格式
2. 自动转换为文字列表：
   ```
   **姓名**: 张三 | **年龄**: 25 | **城市**: 北京
   **姓名**: 李四 | **年龄**: 30 | **城市**: 上海
   ```
3. 创建文档并写入
4. 返回文档链接 + 转换说明

---

## 文件结构

```
feishu-doc-writer/
├── SKILL.md              # 技能说明
├── writer.py             # 主程序（分批写入逻辑）
├── converter.py          # 格式转换器（表格→文字）
├── batch-calculator.py   # 分批计算器
├── templates/            # 通用文档模板
│   ├── meeting-notes.md
│   ├── report.md
│   └── grader-report.md
└── README.md             # 使用说明
```

---

## 核心函数

### create_document(title, content, folder_token=None)
创建文档并写入内容

**参数：**
- `title`: 文档标题
- `content`: Markdown 内容
- `folder_token`: 可选，指定文件夹

**返回：**
```json
{
  "document_id": "xxx",
  "url": "https://feishu.cn/docx/xxx",
  "total_blocks": 72,
  "batches": 4
}
```

---

### calculate_batches(content)
计算分批策略

**参数：**
- `content`: Markdown 内容

**返回：**
```json
{
  "total_blocks": 72,
  "batches": 4,
  "batch_sizes": [20, 20, 20, 12]
}
```

---

### convert_table_to_text(markdown_table)
转换表格为文字列表

**参数：**
- `markdown_table`: Markdown 表格字符串

**返回：**
```
**姓名**: 张三 | **年龄**: 25 | **城市**: 北京
**姓名**: 李四 | **年龄**: 30 | **城市**: 上海
```

---

## 与其他技能的关系

| 调用技能 | 被谁调用 | 说明 |
|----------|----------|------|
| feishu-doc | （底层 API） | 使用 feishu-doc 的 append 动作 |
| （无） | cet6-auto-grader | 六级批改技能调用本技能写入报告 |
| （无） | cet6-translation | 翻译批改技能调用本技能写入报告 |
| （无） | cet6-writing | 作文批改技能调用本技能写入报告 |
| （无） | 其他需要写入飞书的技能 | 通用文档写入服务 |

---

## 注意事项

1. **每批限制 20 个 blocks**：这是飞书 API 的硬限制
2. **避免表格格式**：Table 不被支持，需转换为文字
3. **index 参数很重要**：不指定会导致随机插入位置
4. **使用 append 而非 write**：append 按顺序追加，write 会覆盖
5. **长文档必须分批**：超过 20 blocks 自动分批

---

## 错误处理

| 错误 | 原因 | 处理 |
|------|------|------|
| 400 Bad Request | 格式错误/超过限制 | 检查 blocks 数量，分批写入 |
| 404 Not Found | doc_token 错误 | 重新创建文档 |
| 表格写入失败 | Table 格式不支持 | 自动转换为文字列表 |
| 内容顺序紊乱 | 未指定 index | 确保使用 append 并指定 index |

---

## 最佳实践

1. ✅ **先计算 blocks 数量**：决定是否需要分批
2. ✅ **优先使用 append**：避免覆盖已有内容
3. ✅ **避免表格**：用文字列表替代
4. ✅ **长文档分批写入**：每批≤20 blocks
5. ✅ **写入后验证**：读取文档确认内容完整

---

*本技能封装飞书文档 API 的正确用法，解决格式紊乱问题，供所有需要写入飞书文档的技能复用*
