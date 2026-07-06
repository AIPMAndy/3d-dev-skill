# GitHub 手动配置指南

由于 API 连接问题，请按照以下步骤在 GitHub 网页界面手动完成配置：

## 1. 启用 GitHub Pages ⚡

1. 访问：https://github.com/AIPMAndy/3d-dev-skill/settings/pages
2. 在 "Source" 部分：
   - Branch: 选择 `main`
   - Folder: 选择 `/docs`
3. 点击 "Save"
4. 等待 1-2 分钟，页面会显示访问地址：`https://aipmAndy.github.io/3d-dev-skill/`

**验证方法**：
```bash
# 等待 2 分钟后访问
open https://aipmAndy.github.io/3d-dev-skill/
```

---

## 2. 设置仓库描述和 Topics 🏷️

### 2.1 更新描述
1. 访问：https://github.com/AIPMAndy/3d-dev-skill
2. 点击右上角齿轮图标 ⚙️ (About 旁边)
3. 填写以下内容：

**Description**:
```
🎨 AI-powered 3D development skill for Claude Code. Generate Three.js scenes from natural language in 30 seconds. 240x faster than traditional coding.
```

**Website**:
```
https://aipmAndy.github.io/3d-dev-skill
```

### 2.2 添加 Topics
在同一个弹窗中，添加以下 Topics（一个一个输入，每个按回车）：

```
claude-code
ai-assistant
threejs
3d-graphics
webgl
game-development
developer-tools
code-generation
creative-coding
```

4. 点击 "Save changes"

---

## 3. 验证配置 ✅

完成上述步骤后，检查以下内容：

### 3.1 GitHub Pages 已启用
- [ ] 访问 https://aipmAndy.github.io/3d-dev-skill/ 能看到精美的落地页
- [ ] 5 个 Demo 链接都可以正常打开

### 3.2 仓库信息已更新
- [ ] 仓库首页显示描述和网站链接
- [ ] Topics 标签显示在仓库名称下方
- [ ] README.md 显示优化后的内容（240x 效率提升等）

---

## 4. 下一步：社交媒体推广 📢

配置完成后，按照以下顺序执行推广：

1. **录制 Demo GIF**（见 `GIF_RECORDING_GUIDE.md`）
2. **Twitter/X 发帖**（见 `SOCIAL_MEDIA_POSTS.md` - Day 1）
3. **Reddit 发帖**（见 `SOCIAL_MEDIA_POSTS.md` - Day 2）
4. **掘金/知乎文章**（见 `SOCIAL_MEDIA_POSTS.md` - Day 3-4）

---

## 故障排除

**Q: GitHub Pages 显示 404**
- 等待 2-5 分钟（部署需要时间）
- 检查 Settings > Pages 是否正确配置为 `main` 分支的 `/docs` 目录
- 清除浏览器缓存后重试

**Q: Topics 无法保存**
- 确保每个 Topic 不超过 35 个字符
- 使用小写字母和连字符（不能用空格或下划线）
- 最多添加 20 个 Topics

**Q: 网站链接无法点击**
- 确保 Website 字段填写了完整的 URL（包括 `https://`）
- 保存后刷新页面验证
