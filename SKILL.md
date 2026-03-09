---
name: open-file-location
description: 打开 Mac 本地文件或文件夹在 Finder 中的位置。支持打开单个或多个文件位置、直接打开文件夹、打开工作区根目录。当用户提到"打开文件位置"、"在 Finder 中显示"、"查看文件位置"、"reveal in Finder"、"打开所在文件夹"、"在访达中显示"时使用。
---

# 打开文件位置

在 Mac 的 Finder 中打开文件或文件夹位置。

## 快速使用

### 打开单个文件位置

在 Finder 中显示文件并选中：

```bash
open -R "/path/to/file.txt"
```

### 打开多个文件位置

批量打开多个文件的位置：

```bash
open -R "/path/to/file1.txt" "/path/to/file2.js" "/path/to/file3.md"
```

### 直接打开文件夹

在 Finder 中打开文件夹：

```bash
open "/path/to/folder"
```

### 打开工作区根目录

```bash
open "$WORKSPACE_PATH"
```

或使用当前目录：

```bash
open .
```

## 使用场景

### 场景 1：用户提供了文件路径

```bash
# 用户说："打开 src/index.js 的文件位置"
open -R "$WORKSPACE_PATH/src/index.js"
```

### 场景 2：用户提供了相对路径

```bash
# 用户说："在 Finder 中显示 package.json"
open -R "$WORKSPACE_PATH/package.json"
```

### 场景 3：用户想打开某个文件夹

```bash
# 用户说："打开 src 文件夹"
open "$WORKSPACE_PATH/src"
```

### 场景 4：用户想打开项目根目录

```bash
# 用户说："打开项目文件夹" 或 "在 Finder 中打开工作区"
open "$WORKSPACE_PATH"
```

### 场景 5：批量打开多个文件

```bash
# 用户说："打开这些文件的位置：a.js, b.js, c.js"
open -R "$WORKSPACE_PATH/a.js" "$WORKSPACE_PATH/b.js" "$WORKSPACE_PATH/c.js"
```

## 路径处理规则

1. **绝对路径**：直接使用
   ```bash
   open -R "/Users/username/Documents/file.txt"
   ```

2. **相对路径**：拼接工作区路径
   ```bash
   open -R "$WORKSPACE_PATH/relative/path/file.txt"
   ```

3. **用户目录**：展开 `~`
   ```bash
   open -R ~/Documents/file.txt
   ```

4. **路径含空格**：自动添加引号
   ```bash
   open -R "/path/with spaces/file.txt"
   ```

## 命令对比

| 命令 | 用途 | 效果 |
|------|------|------|
| `open -R <file>` | 在 Finder 中显示文件 | 打开所在文件夹并选中文件 |
| `open <folder>` | 打开文件夹 | 在 Finder 中打开文件夹 |
| `open .` | 打开当前目录 | 在 Finder 中打开当前工作目录 |

## 错误处理

### 文件不存在

执行前先检查文件是否存在：

```bash
if [ -e "/path/to/file" ]; then
    open -R "/path/to/file"
else
    echo "错误：文件不存在"
fi
```

### 权限问题

如果遇到权限问题，告知用户检查文件权限。

## 工作流程

当用户请求打开文件位置时：

1. **识别类型**：判断用户想打开文件还是文件夹
2. **处理路径**：
   - 如果是相对路径，拼接 `$WORKSPACE_PATH`
   - 如果是绝对路径，直接使用
   - 如果路径包含空格，确保添加引号
3. **选择命令**：
   - 打开文件位置 → `open -R`
   - 打开文件夹 → `open`
4. **执行命令**：使用 Shell 工具执行
5. **确认结果**：告知用户操作已完成

## 示例对话

**用户**："打开 package.json 的文件位置"

**助手**：
```bash
open -R "$WORKSPACE_PATH/package.json"
```
已在 Finder 中打开并选中 `package.json` 文件。

---

**用户**："在访达中显示 src/components/Button.tsx"

**助手**：
```bash
open -R "$WORKSPACE_PATH/src/components/Button.tsx"
```
已在 Finder 中打开并选中该文件。

---

**用户**："打开项目文件夹"

**助手**：
```bash
open "$WORKSPACE_PATH"
```
已在 Finder 中打开项目根目录。

## 注意事项

- ✅ 使用 `open -R` 会选中文件，比只打开文件夹更精确
- ✅ 支持一次打开多个文件位置
- ✅ 路径包含空格时自动处理引号
- ✅ 使用 `$WORKSPACE_PATH` 环境变量获取工作区路径
- ⚠️ 此功能仅适用于 macOS 系统
- ⚠️ 文件必须存在才能打开其位置
