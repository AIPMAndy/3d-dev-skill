# Demo GIF 录制指南

## 目标

录制 3 个高质量 GIF，用于社交媒体推广：
1. **particle-system.html** - 最震撼（10,000 粒子动画）
2. **physics-demo.html** - 最互动（点击发射小球）
3. **shader-effects.html** - 最炫酷（鼠标水波纹）

---

## 工具推荐

### macOS
- **LICEcap** (免费) - https://www.cockos.com/licecap/
- **Kap** (免费，开源) - https://getkap.co/
- **CleanShot X** (付费，专业) - https://cleanshot.com/

### Windows
- **ScreenToGif** (免费) - https://www.screentogif.com/
- **LICEcap** (免费)

### 在线工具
- **Gifox** (macOS App Store)
- **GIPHY Capture** (简单易用)

---

## 录制参数

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| 分辨率 | 1280x720 | 适合 Twitter/Reddit |
| 帧率 | 30 FPS | 流畅但文件不过大 |
| 时长 | 5-8 秒 | Twitter 限制 15 秒 |
| 文件大小 | < 10 MB | 多数平台限制 |
| 格式 | GIF 或 MP4 | GIF 通用，MP4 更小 |

---

## 录制脚本

### GIF 1: Particle System (粒子系统)

**文件**: `docs/particle-system.html`

**录制步骤**:
1. 打开页面，等待加载完成
2. 等待 2 秒让粒子稳定运动
3. 开始录制
4. 缓慢拖动鼠标旋转视角（左 → 右 → 上）
5. 停留在最佳角度 1 秒
6. 停止录制

**关键展示**:
- ✨ 10,000 个粒子同时运动
- 🎨 颜色渐变效果
- 📊 FPS 计数器（证明性能）
- 🔄 平滑的旋转动画

**预期效果**: 震撼的视觉冲击，证明技术实力

---

### GIF 2: Physics Demo (物理引擎)

**文件**: `docs/physics-demo.html`

**录制步骤**:
1. 打开页面，等待物理引擎初始化
2. 开始录制
3. 连续点击 4-5 次发射小球
4. 等待小球撞击塔并散落（约 3 秒）
5. 停止录制

**关键展示**:
- 🎯 鼠标点击交互
- ⚛️ 真实物理碰撞
- 🧱 塔的倒塌效果
- 📈 实时统计信息

**预期效果**: 展示交互性和物理引擎集成能力

---

### GIF 3: Shader Effects (自定义着色器)

**文件**: `docs/shader-effects.html`

**录制步骤**:
1. 打开页面
2. 开始录制
3. 在画面中心点击一次（产生大波纹）
4. 等待 1 秒
5. 在不同位置快速点击 3 次（多个波纹叠加）
6. 移动鼠标画圈（产生连续波纹）
7. 停止录制

**关键展示**:
- 🌊 水波纹效果
- 🖱️ 鼠标交互
- ✨ 多波纹叠加
- 🎨 颜色变化

**预期效果**: 展示自定义 GLSL 着色器能力

---

## 录制技巧

### 1. 准备工作
```bash
# 打开 demo 页面
open https://aipmAndy.github.io/3d-dev-skill/particle-system.html
open https://aipmAndy.github.io/3d-dev-skill/physics-demo.html
open https://aipmAndy.github.io/3d-dev-skill/shader-effects.html

# 或本地打开
open /tmp/3d-dev-skill/docs/particle-system.html
open /tmp/3d-dev-skill/docs/physics-demo.html
open /tmp/3d-dev-skill/docs/shader-effects.html
```

### 2. 浏览器设置
- 全屏模式（F11 或 Cmd+Shift+F）
- 隐藏书签栏和工具栏
- 使用 Chrome 或 Firefox（最佳 WebGL 性能）
- 关闭其他标签页（避免卡顿）

### 3. 录制区域
- 只录制 canvas 区域（不要录制浏览器边框）
- 保持 16:9 比例（1280x720 或 1920x1080）
- 如果录制全屏，确保背景干净

### 4. 性能优化
- 关闭屏保和通知
- 关闭其他应用（保证 CPU/GPU 资源）
- 确保 FPS 稳定在 60（录制时会降到 30）

### 5. 后期处理
```bash
# 压缩 GIF（如果文件过大）
# 使用 ImageMagick
convert input.gif -fuzz 10% -layers Optimize output.gif

# 或使用在线工具
# https://ezgif.com/optimize
```

---

## 文件命名

```
particle-system-demo.gif    (或 .mp4)
physics-demo.gif
shader-effects-demo.gif
```

---

## 上传位置

### GitHub 仓库
```bash
cd /tmp/3d-dev-skill
mkdir -p media
cp ~/Downloads/particle-system-demo.gif media/
cp ~/Downloads/physics-demo.gif media/
cp ~/Downloads/shader-effects-demo.gif media/

git add media/
git commit -m "📹 Add demo GIFs for social media promotion"
git push origin main
```

### 在 README 中引用
```markdown
## 🎬 Live Demos

<div align="center">

### Particle System
![Particle System Demo](media/particle-system-demo.gif)

### Physics Engine
![Physics Demo](media/physics-demo.gif)

### Custom Shaders
![Shader Effects Demo](media/shader-effects-demo.gif)

</div>
```

---

## 社交媒体使用

### Twitter/X
- 直接上传 GIF 或 MP4
- 推荐：particle-system（最震撼）

### Reddit
- 使用 Reddit 的视频/GIF 上传功能
- 或先上传到 Imgur，然后分享链接

### 掘金/知乎
- 上传到 GitHub（media/ 目录）
- 使用图床 URL 引用

### Product Hunt
- 上传所有 3 个 GIF 作为产品截图
- 制作一个封面图（可以用 particle-system 的静态截图）

---

## 可选：录制完整工作流视频

如果想展示完整的使用流程：

**时长**: 30-60 秒

**脚本**:
1. 打开 Claude Code
2. 输入："创建一个粒子系统，10000 个粒子"
3. AI 生成代码（加速播放）
4. 保存为 HTML 文件
5. 在浏览器中打开
6. 展示运行效果

**工具**:
- **macOS**: QuickTime (Cmd+Shift+5) + iMovie 剪辑
- **Windows**: OBS Studio + DaVinci Resolve
- **跨平台**: Loom (在线录屏)

**上传到**:
- YouTube（作为产品演示）
- Twitter（获取更多曝光）
- 哔哩哔哩（中文用户）

---

## 检查清单

完成以下任务后，即可开始推广：

- [ ] 录制 particle-system-demo.gif
- [ ] 录制 physics-demo.gif
- [ ] 录制 shader-effects-demo.gif
- [ ] 压缩 GIF（确保 < 10 MB）
- [ ] 上传到 GitHub media/ 目录
- [ ] 更新 README 引用 GIF
- [ ] 准备好社交媒体文案（见 SOCIAL_MEDIA_POSTS.md）

---

## 故障排除

**Q: 录制时 FPS 很低**
- 降低录制分辨率（720p → 480p）
- 降低录制帧率（30 FPS → 20 FPS）
- 关闭其他应用

**Q: GIF 文件太大**
- 使用 MP4 代替（Twitter 支持）
- 缩短录制时长（8 秒 → 5 秒）
- 使用在线压缩工具：https://ezgif.com/optimize

**Q: 录制画面不清晰**
- 提高录制分辨率（720p → 1080p）
- 使用无损格式（ProRes），然后转换为 GIF
- 调整 GIF 优化参数

**Q: 浏览器性能不佳**
- 使用 Chrome（最佳 WebGL 性能）
- 启用硬件加速（chrome://settings → 系统）
- 更新显卡驱动
