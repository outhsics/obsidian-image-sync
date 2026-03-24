# 详细安装指南

## Prerequisites

- macOS 系统
- 已安装 Obsidian
- 已安装 Homebrew

## 第一步：安装 PicGo

```bash
brew install picgo --cask
```

安装完成后，在 Applications 中找到 PicGo.app 并打开。

## 第二步：创建 GitHub 仓库

### 2.1 创建仓库

1. 访问 https://github.com/new
2. 填写仓库信息：
   - Repository name: `obsidian-images`（或自定义）
   - Description: `Obsidian markdown images storage`
   - Public ✅（重要！Private 仓库需要付费）
   - 不要勾选 "Add a README file"
3. 点击 "Create repository"

### 2.2 创建 Personal Access Token

1. 访问 https://github.com/settings/tokens/new
2. 配置 Token：
   - Note: `Obsidian PicGo`
   - Expiration: `No expiration`（推荐）
   - 勾选权限：`repo`（完整仓库控制）
3. 点击 "Generate token"
4. **立即复制 Token**（只显示一次！）

## 第三步：配置 PicGo

### 3.1 打开 PicGo 设置

启动 PicGo.app，点击图标选择 "PicGo-设置"

### 3.2 配置 GitHub 图床

在「图床设置」中选择「GitHub 图床」：

```
仓库名: your-username/obsidian-images
分支名: main
Token: ghp_xxxxxxxxxxxxxxxxxxxx
存储路径: obsidian/
自定义域名: (留空)
设定为默认图床: ✅
```

### 3.3 测试上传

1. 点击「剪贴板图片」上传测试
2. 检查 GitHub 仓库是否上传成功

## 第四步：安装 Obsidian 插件

### 4.1 允许第三方插件

1. 打开 Obsidian 设置
2. 左侧选择「第三方插件」
3. 关闭「安全模式」

### 4.2 安装 Image Auto Upload Plugin

1. 在设置中点击「浏览」
2. 搜索 "Image auto upload"
3. 点击「安装」
4. 安装后点击「启用」

## 第五步：配置自动上传

### 5.1 插件基本设置

在插件设置页面：

```
Uploader: PicGo
PicGo 路径: /Applications/PicGo.app
```

### 5.2 自动上传设置

```
After upload:
  - Delete local file: ✅（可选）
  - Replace pasted link: ✅

Event triggers:
  - On paste: ✅
  - On drop: ✅
```

### 5.3 文件重命名（可选）

```
Rename image file: ✅
Date format: YYYYMMDDHHmmss
```

## 第六步：测试

### 测试粘贴上传

1. 复制一张图片
2. 在 Obsidian 中粘贴 (Cmd+V)
3. 图片应该自动上传并替换为在线链接

### 测试拖拽上传

1. 拖拽一张图片到 Obsidian
2. 图片应该自动上传并替换为在线链接

### 验证链接格式

正确的在线链接格式：

```markdown
![image](https://raw.githubusercontent.com/username/obsidian-images/main/obsidian/20240324123456.png)
```

## 故障排查

如果遇到问题，查看 [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
