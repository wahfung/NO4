# 3D圣诞树 - 手势交互应用

一个基于 Three.js 和 MediaPipe 的高性能 3D 粒子圣诞树 Web 应用，支持手势识别交互控制。

## 🛠 技术栈

- **Frontend**: 原生 JavaScript + Three.js + WebGL
- **手势识别**: MediaPipe Hands
- **容器化**: Docker + Nginx
- **样式**: 原生 CSS (现代 CSS 变量 + Flexbox/Grid)

## ✨ 核心功能

| 手势        | 功能       | 描述                                         |
| ----------- | ---------- | -------------------------------------------- |
| 👊 握拳     | 圣诞树形态 | 粒子重构为圣诞树轮廓，底部到顶部密度自然递减 |
| 🖐 张开手掌 | 星云形态   | 粒子平滑过渡为星云分布，支持手部移动控制旋转 |
| 👉 指向右侧 | 照片展示   | 平滑放大过渡动画展示照片 (0.8-1.2秒)         |
| 👌 OK手势   | 告白信     | 打字机效果展示预设告白文本                   |
| ✌️ 剪刀手   | 切换主题   | 循环切换4种颜色主题，0.5秒平滑过渡           |

### 🔮 魔法发光球体

当手在镜头前移动时，场景中会跟随手部坐标出现一个**魔法发光球体**：

- **跟随手部**: 发光球体实时跟随手部位置移动
- **拖尾效果**: 球体移动时产生15帧的渐隐拖尾轨迹
- **动态光照**: 点光源照亮半径2.5范围内的粒子，产生动态光影交互
- **脉冲发光**: 外层光晕带有呼吸脉冲动画效果
- **主题同步**: 发光颜色跟随当前主题色变化

## 🎨 颜色主题

1. **经典红绿** - 传统圣诞配色
2. **金色华丽** - 金橙暖色调
3. **冰蓝梦幻** - 蓝色冷色调
4. **紫色魔法** - 紫粉梦幻色

## 🚀 启动指南 (How to Run)

### Docker 方式（推荐）

1. 确保 Docker Desktop 已启动
2. 在项目根目录执行：

```bash
docker compose up -d --build
```

3. 等待容器启动完成...

### 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 🔗 服务地址 (Services)

- **Frontend**: http://localhost:3000

## 📱 设备要求

- 现代浏览器 (Chrome 80+, Safari 14+, Firefox 78+)
- 摄像头权限 (用于手势识别)
- 支持 WebGL 2.0

## ⚡ 性能优化

- **粒子实例化渲染**: 使用 `THREE.Points` 减少绘制调用
- **自定义着色器**: 优化的顶点/片元着色器，减少 GPU 计算开销
- **深度分层渲染**: 通过 Z 轴坐标区分层次，动态调整透明度和大小
- **手势识别优化**: 使用 MediaPipe Lite 模型，识别延迟 < 200ms
- **响应式像素比**: 限制 `devicePixelRatio` 最大为 2，平衡画质与性能
- **资源预加载**: 确保手势触发效果即时响应

## 📂 项目结构

```
344/
├── index.html          # 主页面
├── styles.css          # 样式文件
├── app.js              # 主应用逻辑
├── Dockerfile          # Docker 构建配置
├── docker-compose.yml  # Docker Compose 编排
├── nginx.conf          # Nginx 配置
├── package.json        # 项目配置
├── assets/             # 资源文件夹
│   └── .gitkeep
├── .dockerignore       # Docker 忽略文件
├── .gitignore          # Git 忽略文件
└── README.md           # 项目文档
```

## 🔧 自定义配置

### 更换照片

将照片放入 `assets/` 文件夹，然后修改 `app.js` 中的 `demoPhotoUrl` 变量。

### 修改告白文本

编辑 `app.js` 中的 `loveLetterContent` 变量。

### 添加颜色主题

在 `app.js` 的 `colorThemes` 数组中添加新的主题对象。

## 📄 License

MIT License
