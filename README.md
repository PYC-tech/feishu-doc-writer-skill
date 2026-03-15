# 飞书文档写入技能

## 一句话介绍
**解决飞书文档格式紊乱问题**的专业写入助手，自动分批、避免表格、正确使用 index 参数。

---

## 快速使用

### 方式 1：直接发送 Markdown 内容
```
请创建一个飞书文档：

# 文档标题

## 章节 1

内容...

## 章节 2

内容...
```

### 方式 2：指定标题和内容
```
标题：六级翻译批改报告 - 中国脸谱
内容：
# 六级翻译批改报告

**主题**: 中国脸谱
**得分**: 35/40

...
```

### 方式 3：其他技能自动调用
```python
# 在 cet6-auto-grader 中调用
result = feishu_doc_writer.create_document(
    title="六级翻译批改报告",
    content=批改报告内容
)
print(result["url"])  # 返回文档链接
```

---

## 核心功能

| 功能 | 说明 |
|------|------|
| 📄 **自动创建文档** | 调用 feishu-doc create |
| 📦 **自动分批写入** | 每批≤20 blocks，避免超限 |
| 🔄 **表格自动转换** | Table → 文字列表 |
| ✅ **正确使用 index** | 确保内容顺序正确 |
| 📊 **写入统计** | 返回 blocks 数、批次数 |

---

## 为什么需要这个技能？

### ❌ 之前的问题

使用原生 feishu-doc 时遇到：
1. 内容顺序完全乱掉
2. 块插入到随机位置
3. 批量写入超过 20 个 blocks 限制
4. 表格格式不支持

### ✅ 现在的解决方案

1. **指定 index 参数** → 内容按顺序插入
2. **分批写入** → 每批≤20 blocks
3. **表格转换** → 自动转为文字列表
4. **统一封装** → 所有技能复用

---

## 输出示例

```json
{
  "success": true,
  "document_id": "NYsjdcbqEo1G4VxRBiqcakAyn6f",
  "url": "https://feishu.cn/docx/NYsjdcbqEo1G4VxRBiqcakAyn6f",
  "title": "六级翻译批改报告",
  "total_blocks": 72,
  "batches": 4,
  "message": "文档创建成功，共 72 个 blocks，分 4 批写入"
}
```

---

## 技术细节

### API 端点
```
POST /open-apis/docx/v1/documents/{doc_id}/blocks/{block_id}/children
```

### 关键参数
```json
{
  "children": [...],
  "index": 0  // 0 表示从开头插入
}
```

### 分批逻辑
```
总 blocks = 72
批次 1: blocks 1-20  (20 个)
批次 2: blocks 21-40 (20 个)
批次 3: blocks 41-60 (20 个)
批次 4: blocks 61-72 (12 个)
```

---

## 使用场景

| 场景 | 调用技能 | 说明 |
|------|----------|------|
| 六级翻译批改 | cet6-translation | 写入批改报告 |
| 六级作文批改 | cet6-writing | 写入批改报告 |
| 智能综合批改 | cet6-auto-grader | 写入完整报告 |
| 会议纪要 | （任何技能） | 创建会议记录 |
| 工作报告 | （任何技能） | 创建周报/月报 |

---

## 文件结构

```
feishu-doc-writer/
├── SKILL.md              # 技能说明
├── writer.py             # 主程序
├── converter.py          # 格式转换
├── batch-calculator.py   # 分批计算
├── templates/            # 模板
└── README.md             # 使用说明
```

**位置**: `/home/admin/.openclaw/workspace-robot1/skills/feishu-doc-writer/`

---

## 依赖关系

```
feishu-doc-writer
    ↓
feishu-doc (底层 API)
```

**被以下技能调用：**
- cet6-auto-grader
- cet6-translation
- cet6-writing
- （其他需要写入飞书的技能）

---

## 注意事项

1. ⚠️ **每批限制 20 个 blocks**：飞书 API 硬限制
2. ⚠️ **避免表格格式**：Table 不支持，自动转换
3. ✅ **使用 append 动作**：按顺序追加
4. ✅ **index 参数很重要**：不指定会随机插入

---

## 最佳实践

1. ✅ 先计算 blocks 数量，决定分批策略
2. ✅ 长文档自动分批（>20 blocks）
3. ✅ 表格自动转换为文字列表
4. ✅ 写入后验证内容完整性

---

*飞书文档写入专家 (•ㅂ•)/ 所有技能复用，避免格式紊乱！*
