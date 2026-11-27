# 🎨 3D Dev Skill for Claude Code

<div align="center">

![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)
![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-purple)
![Three.js](https://img.shields.io/badge/Three.js-Ready-green)

**生成一个 Three.js 场景需要 200 行代码？用自然语言，1 句话搞定。**

[快速开始](#-30-秒快速开始) • [示例展示](#-示例展示) • [为什么选择](#-为什么选择这个技能) • [贡献](#-贡献)

</div>

<!-- andy-geo:start -->
## 一句话简介

**A lightweight 3D development assistant skill for Claude Code - generate Three.js scenes, process 3D assets, and provide best practices**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/3d-dev-skill)
- 联系：微信 `AIPMAndy`（备注「3d-dev-skill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**3D Dev Skill for Claude Code：A lightweight 3D development assistant skill for Claude Code - generate Three.js scenes, process 3D assets, and provide best practices

**包含什么？**主要模块：这个技能解决什么问题？、30 秒快速开始、核心功能、示例展示、为什么选择这个技能？、支持的功能矩阵。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

---

## 🎯 这个技能解决什么问题？

作为 3D 开发者，你是否遇到过：
- ❌ 每次都要写几百行 Three.js 样板代码
- ❌ 查文档、调参数，一个简单场景要花 2 小时
- ❌ 模型转换要记住各种命令行工具
- ❌ 最佳实践散落各处，不知道如何优化性能

**现在，用自然语言和 AI，30 秒搞定。**

---

## ⚡ 30 秒快速开始

```bash
# 1. 安装技能
git clone https://github.com/AIPMAndy/3d-dev-skill.git ~/.claude/skills/3d-dev-skill

# 2. 在 Claude Code 中说一句话
"创建一个旋转的地球，带大气层效果"

# 3. 完成！打开生成的 HTML 看效果
```

就这么简单。

---

## ✨ 核心功能

### 🚀 自然语言生成场景
```
你说："创建一个粒子爆炸效果，有 5000 个粒子"
AI 生：完整的 HTML + Three.js 代码，可直接运行
```

### 🎨 多种预设模板
- **基础场景**：光照、相机、几何体
- **动画效果**：旋转、缩放、路径动画
- **交互系统**：鼠标控制、拖拽、点击
- **粒子系统**：烟雾、火焰、星空
- **后处理**：辉光、景深、色彩分级
- **物理引擎**：碰撞、重力、刚体

### 🔄 资源处理
```bash
"把 model.obj 转换成 GLTF 格式并优化"
# 自动调用 obj2gltf + gltf-pipeline
```

### 📚 内置最佳实践
- 性能优化建议（LOD、实例化、几何合并）
- 常见问题诊断（黑屏、闪烁、内存泄漏）
- 可复用组件库（天空盒、水面、地形）

---

## 🎬 示例展示

### 从零到炫酷场景

<table>
<tr>
<td width="33%">

**粒子星空**
```
创建一个星空背景
有 10000 个随机分布的星星
```
<sub>⏱️ 生成时间：15 秒</sub>

</td>
<td width="33%">

**物理模拟**
```
创建一个方块塔
点击鼠标发射小球击倒它们
添加重力和碰撞
```
<sub>⏱️ 生成时间：25 秒</sub>

</td>
<td width="33%">

**着色器效果**
```
创建一个水波纹效果
鼠标移动产生涟漪
```
<sub>⏱️ 生成时间：20 秒</sub>

</td>
</tr>
</table>

> **[查看可运行的 Three.js 示例](./templates/)**。仓库包含粒子、物理模拟、着色器与 GLTF 查看器的 HTML 示例。

---

## 🆚 为什么选择这个技能？

### 传统 Three.js 开发
```javascript
// 1. 引入库
import * as THREE from 'three';

// 2. 创建场景、相机、渲染器
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// 3. 创建几何体和材质
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshPhongMaterial({ color: 0x00ff00 });
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);

// 4. 添加光照
const light = new THREE.DirectionalLight(0xffffff, 1);
light.position.set(5, 5, 5);
scene.add(light);
const ambientLight = new THREE.AmbientLight(0x404040);
scene.add(ambientLight);

// 5. 设置相机位置
camera.position.z = 5;

// 6. 动画循环
function animate() {
    requestAnimationFrame(animate);
    cube.rotation.x += 0.01;
    cube.rotation.y += 0.01;
    renderer.render(scene, camera);
}
animate();

// 7. 响应式处理
window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});

// ... 还有几十行优化代码
```
**⏱️ 耗时：2-3 小时**（包括查文档、调试）

---

### 使用 3D Dev Skill
```
"创建一个旋转的绿色立方体，带光照"
```
**⏱️ 耗时：30 秒**

**效率提升：240 倍** 🚀

---

## 📦 支持的功能矩阵

| 功能分类 | 具体能力 | 命令示例 |
|---------|---------|---------|
| **几何体** | 基础图形、复杂模型、自定义几何 | "创建一个扭曲的圆环" |
| **材质** | 标准材质、物理材质、着色器材质 | "使用金属材质，粗糙度 0.3" |
| **光照** | 环境光、平行光、点光源、聚光灯 | "添加暖色调的日落光照" |
| **动画** | 关键帧、路径、骨骼、变形 | "让立方体沿着正弦波路径移动" |
| **交互** | 鼠标、触摸、键盘、VR 控制器 | "添加 OrbitControls 和点击事件" |
| **粒子** | 点云、粒子系统、实例化 | "创建 10000 个粒子组成的烟雾" |
| **后处理** | Bloom、DOF、SSAO、色彩分级 | "添加辉光效果和景深" |
| **物理** | 碰撞检测、刚体、约束 | "让方块受重力影响掉落" |
| **资源** | GLTF、OBJ、FBX 加载和转换 | "加载 model.gltf 并添加动画" |
| **优化** | LOD、合并、实例化、压缩 | "优化场景，目标 60fps" |

---

## 🛠️ 安装和使用

### 前置要求
- [Claude Code](https://claude.ai/code)（桌面版、CLI 或 Web 版）
- Node.js 16+（用于资源转换工具）

### 安装步骤

```bash
# 克隆到 Claude Code 技能目录
git clone https://github.com/AIPMAndy/3d-dev-skill.git ~/.claude/skills/3d-dev-skill

# 验证安装
ls ~/.claude/skills/3d-dev-skill
```

### 使用方式

在 Claude Code 中直接用自然语言描述你想要的 3D 场景：

```
示例 1：基础场景
"创建一个基础的 Three.js 场景，包含一个旋转的立方体"

示例 2：复杂效果
"创建一个粒子星空，有 5000 个星星随机分布，相机可以用鼠标控制"

示例 3：交互场景
"创建一个交互式场景，点击鼠标生成随机颜色的球体，球体会受重力影响下落"

示例 4：资源转换
"把 models/character.obj 转换成 GLTF 格式，并压缩纹理"

示例 5：性能优化
"分析这个场景的性能瓶颈，给出优化建议"
```

---

## 🎓 进阶用法

### 自定义模板

在 `templates/` 目录下添加你自己的模板：

```html
<!-- templates/my-template.html -->
<!DOCTYPE html>
<html>
<head>
    <title>My Custom Scene</title>
    <!-- 模板代码 -->
</head>
</html>
```

然后在对话中引用：
```
"使用 my-template 模板创建场景"
```

### 组合多个功能

```
"创建一个场景：
1. 地面是一个大平面，带网格材质
2. 中心有一个旋转的地球模型
3. 周围有 1000 个小星星环绕
4. 添加鼠标控制相机
5. 添加辉光后处理效果"
```

### 集成到项目

生成的代码可以直接集成到你的项目中：

```javascript
// 提取生成的核心逻辑
import { createScene } from './generated-scene.js';

const scene = createScene({
    containerEl: document.getElementById('canvas'),
    onReady: () => console.log('Scene loaded!')
});
```

---

## 📚 参考资源

项目内置了丰富的参考文档：

- **[最佳实践](./references/best-practices.md)** - 性能优化、内存管理
- **[组件库](./references/components-library.md)** - 可复用的代码片段
- **[资源管道](./references/asset-pipeline.md)** - 模型处理工作流
- **[故障排除](./references/troubleshooting.md)** - 常见问题解决方案
- **[Dragonir 模式](./examples/dragonir-patterns.md)** - 创意场景参考

---

## 🤝 贡献

欢迎贡献你的模板、示例和改进建议！

### 贡献方式
1. **添加新模板** - 分享你的炫酷场景
2. **报告问题** - 发现 bug 或提出改进建议
3. **完善文档** - 补充使用案例和最佳实践
4. **分享作品** - 在 [Discussions](https://github.com/AIPMAndy/3d-dev-skill/discussions) 展示你的创作

查看 [贡献指南](./CONTRIBUTING.md) 了解详情。

---

## 🌟 社区展示

用这个技能创造了酷炫的东西？我们想看到！

- 🏆 **本周最佳作品**：[即将更新]
- 🎨 **社区画廊**：[查看更多作品](https://github.com/AIPMAndy/3d-dev-skill/discussions/categories/show-and-tell)
- 💡 **灵感收集**：[获取创意](https://github.com/AIPMAndy/3d-dev-skill/discussions/categories/ideas)

---

## 🙏 致谢

灵感来源：
- [dragonir/3d](https://github.com/dragonir/3d) - 优秀的 Three.js 创意演示
- [playcanvas/supersplat](https://github.com/playcanvas/supersplat) - 3D 可视化工具
- [3DCellForge](https://github.com/example/3DCellForge) - 生物可视化项目

使用的工具：
- [Three.js](https://threejs.org/) - WebGL 3D 库
- [obj2gltf](https://github.com/CesiumGS/obj2gltf) - OBJ 转 GLTF
- [gltf-pipeline](https://github.com/CesiumGS/gltf-pipeline) - GLTF 优化
- [@gltf-transform/cli](https://gltf-transform.dev/) - 高级 GLTF 处理

---

## 📄 许可证

MIT License - 详见 [LICENSE](./LICENSE)

---

## 💬 联系和支持

- 🐛 **问题反馈**：[GitHub Issues](https://github.com/AIPMAndy/3d-dev-skill/issues)
- 💭 **功能建议**：[GitHub Discussions](https://github.com/AIPMAndy/3d-dev-skill/discussions)
- 🐦 **Twitter**：[@aipmAndy](https://twitter.com/aipmAndy)

---

<div align="center">

**如果这个项目对你有帮助，请给个 ⭐ Star！**

Made with ❤️ by [Andy](https://github.com/AIPMAndy)

</div>

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「3d-dev-skill」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->
