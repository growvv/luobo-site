# 萝卜 · 官网

[萝卜](https://github.com/growvv) 是一个 iOS 聊天客户端，连接任意 OpenAI 兼容服务。
这个仓库只放官网静态页面，通过 GitHub Pages 发布。

## 结构

```
index.html      # 单页官网
style.css       # 样式（含深色模式）
images/         # App 图标与模拟器截图
```

无构建步骤、无第三方依赖、无统计脚本。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 更新截图

截图来自 iPhone 模拟器（`xcrun simctl io <device> screenshot`），
替换 `images/` 下的同名文件即可；提交前请确认截图里没有内网地址、密钥或个人信息。

## 部署

推送到 `main` 后，GitHub Pages 自动发布（仓库设置 → Pages → Source: Deploy from a branch → main / root）。
