# Obsidian 图片自动上传方案

完全免费的 Markdown 图片多端同步解决方案：PicGo + GitHub 图床 + Obsidian 自动上传插件。

## 🎯 方案特点

- ✅ **完全免费** - 使用 GitHub 作为图床
- ✅ **多端同步** - 图片在线存储，任何设备都能访问
- ✅ **自动上传** - 粘贴/拖拽图片自动上传并替换链接
- ✅ **稳定可靠** - GitHub CDN 加速，访问速度快
- ✅ **批量转换** - 支持将本地已有的图片批量转为在线链接

## 📦 组件

1. **PicGo** - 图片上传工具
2. **GitHub** - 图床存储
3. **Obsidian Image Auto Upload Plugin** - 自动上传插件

## 🚀 快速开始

### 1. 安装 PicGo

```bash
brew install picgo --cask
```

### 2. 创建 GitHub 图床仓库

1. 访问 https://github.com/new
2. 创建 Public 仓库（建议名：`obsidian-images`）
3. 访问 https://github.com/settings/tokens/new
4. 创建 Token 并勾选 `repo` 权限

### 3. 配置 PicGo

打开 PicGo.app，配置 GitHub 图床：

| 配置项 | 值 |
|--------|-----|
| 仓库名 | `your-username/obsidian-images` |
| 分支名 | `main` |
| Token | 你的 GitHub Token |
| 存储路径 | `obsidian/`（可选） |
| 自定义域名 | 留空 |

### 4. 安装 Obsidian 插件

1. 打开 Obsidian 设置 → 第三方插件
2. 关闭「安全模式」
3. 浏览插件市场，搜索 "Image auto upload"
4. 安装并启用

### 5. 配置自动上传

在插件设置中：

| 配置项 | 值 |
|--------|-----|
| Uploader | PicGo |
| PicGo 路径 | `/Applications/PicGo.app` |
| 粘贴时上传 | ✅ |
| 拖拽时上传 | ✅ |

## 📸 使用方法

### 新图片
- 直接复制粘贴图片到 Obsidian，自动上传并替换为在线链接
- 拖拽图片到 Obsidian，同样自动处理

### 本地图片批量转换

使用脚本扫描并转换：

```bash
# 即将提供批量转换脚本
python convert_images.py
```

## 🔧 配置文件

项目包含详细的配置说明和脚本，查看：

- `INSTALL.md` - 详细安装指南
- `TROUBLESHOOTING.md` - 故障排查

## 📝 许可

MIT License
