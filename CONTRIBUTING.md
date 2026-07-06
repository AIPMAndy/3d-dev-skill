# Contributing to 3D Dev Skill

感谢你对这个项目的兴趣！我们欢迎所有形式的贡献。

## 🌟 贡献方式

### 1. 添加新模板

**我们特别欢迎**：
- 炫酷的视觉效果（粒子、着色器、后处理）
- 实用的交互模式（拖拽、手势、VR）
- 性能优化示例（LOD、实例化、八叉树）
- 特定领域应用（游戏、数据可视化、建筑）

**模板规范**：
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Your Template Name</title>
    <style>
        /* 内联样式，便于单文件使用 */
    </style>
</head>
<body>
    <!-- 清晰的 UI 说明（如果有交互） -->
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        // 1. 清晰的注释
        // 2. 可配置的参数（在顶部定义常量）
        // 3. 性能优化（60fps 目标）
        // 4. 响应式设计（处理 resize）
    </script>
</body>
</html>
```

**提交流程**：
1. Fork 本仓库
2. 在 `templates/` 目录下添加你的模板
3. 在 `examples/community-showcase.md` 中添加说明
4. 提交 PR，标题格式：`[Template] Your Template Name`

### 2. 改进文档

**需要帮助的领域**：
- 更多使用案例和教程
- 翻译成其他语言
- 常见问题解答
- 性能优化技巧

**提交流程**：
1. Fork 本仓库
2. 编辑 `references/` 目录下的文档
3. 提交 PR，标题格式：`[Docs] Your Change Description`

### 3. 报告问题

**好的 Issue 包含**：
- 清晰的问题描述
- 复现步骤
- 期望行为 vs 实际行为
- 环境信息（浏览器、Three.js 版本）
- 截图或代码片段

**Issue 模板**：
```markdown
## 问题描述
简短描述问题

## 复现步骤
1. 执行命令："..."
2. 观察到...

## 期望行为
应该...

## 实际行为
但是...

## 环境
- Claude Code 版本：
- 浏览器：
- Three.js 版本：
```

### 4. 功能建议

**在提交建议前**：
- 搜索现有 Issues，避免重复
- 说明使用场景和价值
- 如果可能，提供参考实现或示例

**功能建议模板**：
```markdown
## 功能描述
我想要...

## 使用场景
当我...的时候，我希望能...

## 价值
这将帮助我/其他开发者...

## 可能的实现
（可选）我认为可以通过...实现
```

### 5. 展示作品

**用这个技能创建了酷炫的东西？**

前往 [Discussions > Show and Tell](https://github.com/AIPMAndy/3d-dev-skill/discussions/categories/show-and-tell) 分享：
- 截图或 GIF
- 在线演示链接（CodePen/CodeSandbox）
- 使用的命令或提示词
- 你的感想和建议

优秀作品会被收录到项目首页的"社区展示"部分！

---

## 🎯 代码规范

### HTML/JavaScript
- 使用 2 空格缩进
- 清晰的变量命名（英文）
- 注释关键逻辑（中文或英文）
- 避免全局变量污染

### Three.js 最佳实践
```javascript
// ✅ 好的做法
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(/*...*/);
const renderer = new THREE.WebGLRenderer({ antialias: true });

// 清理资源
function dispose() {
    geometry.dispose();
    material.dispose();
    renderer.dispose();
}

// ❌ 避免的做法
// 没有 dispose，导致内存泄漏
// 过度复杂的嵌套
// 硬编码的数值（应该用常量）
```

### 性能目标
- 目标：60fps
- 多边形数：移动端 < 50k，桌面 < 500k
- 贴图尺寸：合理使用 2^n 尺寸
- Draw calls：尽量少，使用实例化和合并

---

## 🧪 测试

提交模板前，请确保：
- [ ] 在 Chrome 和 Firefox 中测试通过
- [ ] 移动端友好（响应式）
- [ ] 无控制台错误
- [ ] 性能可接受（使用 Chrome DevTools 检查 FPS）
- [ ] 代码格式化良好

---

## 📋 PR 检查清单

提交 PR 前，请确认：
- [ ] Fork 最新的 `main` 分支
- [ ] 提交信息清晰（英文或中文）
- [ ] 代码符合规范
- [ ] 添加了必要的文档或注释
- [ ] 测试通过
- [ ] 没有引入不必要的依赖

---

## 🏆 贡献者荣誉

优秀贡献者将被列入：
- README 的致谢部分
- 每月"最佳贡献者"推荐
- 社区画廊的特别展示

---

## 📧 联系方式

有问题或建议？

- 💬 GitHub Discussions：适合讨论和提问
- 🐛 GitHub Issues：适合 bug 报告和功能请求
- 🐦 Twitter：[@aipmAndy](https://twitter.com/aipmAndy)

---

## 📜 行为准则

我们致力于提供友好、包容的社区环境：
- 尊重他人观点
- 接受建设性批评
- 关注项目整体利益
- 友善对待新手

不可接受的行为：
- 骚扰、歧视、攻击性言论
- 发布他人隐私信息
- 其他不专业或不受欢迎的行为

违反者可能被暂时或永久禁止参与项目。

---

**再次感谢你的贡献！让我们一起让 3D 开发更简单、更有趣！** 🚀