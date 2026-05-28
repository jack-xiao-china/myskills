---
name: update-release-notes
description: Use when completing new features, bug fixes, or significant changes - MUST update release_notes.md before claiming task complete
---

# Release Notes 更新规则

**强制执行**：每次完成新功能添加、修复或重要变更后，必须更新 `release_notes.md`。

## 操作步骤

1. **读取现有 release_notes.md**
   若文件不存在，则按模板新建。

2. **解析当前版本号**
   - 从文档顶部或最新条目获取版本（如 `0.1.0`、`1.2.3`）
   - 版本号格式保持与已有一致（如 `x.y.z` 或 `v1.0.0`）

3. **递增最后一位**
   - `0.1.0` → `0.1.1`
   - `1.2.3` → `1.2.4`
   - `v2.0` → `v2.1`

4. **追加新条目**（放在文档最上方、旧版本之前）：
   ```markdown
   ## v0.1.1 | 2025-03-19
   - 新增/修复：[具体变更描述]
   ```

5. **修改日期**
   使用 `YYYY-MM-DD`，取当前完成日。

## 文档结构模板

```markdown
# Release Notes

## v0.1.1 | 2025-03-19
- [本次变更描述]

## v0.1.0 | 2025-03-01
- 初始版本
```

## 变更描述规范

| 变更类型 | 格式 |
|---------|------|
| 新增功能 | `新增 [模块/功能名]：[简要说明]` |
| Bug 修复 | `修复 [问题]：[简要说明]` |
| 优化/重构 | `优化 [范围]：[简要说明]` |

## 强制执行

**Red Flags - 必须先更新 Release Notes：**

- 完成新功能实现
- 修复 Bug
- 重要代码变更
- 架构调整

**不更新 Release Notes = 任务未完成**

## No Exceptions

- 不能说"这只是小改动"
- 不能说"用户没要求"
- 不能说"文档不重要"
- 完成变更 = 必须更新 Release Notes