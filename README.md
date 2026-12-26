# PixelPainting · 像素绘画课堂

面向美术课堂的**多用户实时生成艺术平台**。学生用相机拍摄自己手绘的笔触素材，教师端把这些素材实时渲染成一面由真实笔触拼成的大马赛克。

这不是一块普通的协同白板，而是一套刻意设计的**不对称课堂架构**：学生端只做素材采集与上传，教师端才是那台沉重的渲染主机。

## 项目简介

课堂活动被设计为一个 10 级明度对照实验。

学生在纸上用铅笔、蓝色圆珠笔等工具画出 10 个方块笔触，构成从最暗（1）到最亮（10）的明度梯度。每个人拍摄这 10 个笔触、裁切成 100×100 的方形素材包提交。**采集端不做任何去色或灰度处理** —— 原始 RGB 颜色必须被完整保留，因为颜色本身是作品的一部分。

教师端选择一张参考图或开启摄像头实时取景，把画面缩放到长边 1500 像素，划分为 10×10 的像素块，逐块计算平均明度并映射为 1–10 的整数。当教师点击某位学生的素材包，渲染引擎用自定义 GLSL 着色器完成合成：参考图作为基础纹理传入，片元着色器逐块计算明度得到 1–10 的索引，再从该学生的纹理图集（1000×100 Texture Atlas）中采样对应的那一条切片，输出**原始彩色笔触**。

最终画面是一面由几十个学生手绘笔触拼成的、色彩丰富的大马赛克。

## 为什么渲染层必须走 WebGL

一个素材包要替换 15000 个 10×10 色块，对应的是 150 兆像素的画布 —— 常规 DOM 或 Canvas2D 必然崩溃。

因此渲染层强制使用 WebGL：Three.js + `@react-three/fiber`，配合自定义 ShaderMaterial 与纹理图集技术，把 10 张学生素材编译进一张图集，由片元着色器完成索引与采样，维持 60fps 的实时渲染。渲染引擎被刻意设计为**可替换的模块**（`MosaicRenderer` / `useMosaicRenderer`），未来可接入 p5.js 等其他实现。

## 核心功能

### 学生端：素材采集器

- 10 级明度参考方块引导，逐一对应亮度 1–10
- 相机拍摄 + 客户端裁切为 100×100 方块
- 槽位预览，不满意可任意重拍
- 提交前保留原始 RGB，不施加任何滤镜
- 素材包随学生 ID 一并提交，接收最终结果的广播

### 教师端：主渲染器

- 参考图 / 摄像头实时取景两种输入源（`DataSourcePanel`）
- 10×10 明度分级与实时分析（`gridUtils`）
- 学生素材包实时到达队列
- 自定义着色器渲染 60fps 马赛克（`TeacherCanvas3D`、`TeacherParticleCanvas`、`RenderOutput`）
- 笔刷库与笔刷编辑器（`BrushLibrary`、`BrushEditorModal`、`BrushLayerGrid`、`BrushLibraryPanel`）
- 图像调整与同步显示（`ImageAdjustments`、`SyncDisplayCanvases`、`SyncSourceDisplay`）
- 学生个人「数字素材库」，可保存作品供后续复用

### 角色与权限

| 角色 | 权限 |
|---|---|
| 超级管理员 | 全局管理 |
| 教师（教室所有者） | 创建教室、生成入口码、管理素材队列、驱动主画布渲染、保存个人素材库 |
| 学生 | 采集并提交素材包，接收最终结果图像 |

## 技术栈

| 领域 | 选型 |
|---|---|
| 前端框架 | Next.js 16（App Router）+ React 19 + TypeScript |
| 样式 | Tailwind CSS 4 |
| 渲染引擎 | Three.js + `@react-three/fiber` / `@react-three/drei` |
| 着色器 | `mosaicShader` / `brushMosaicShader` / `particleBrushShader`（自定义 GLSL） |
| 相机与图像 | MediaDevices API + Canvas API（客户端裁切） |
| 后端与数据库 | Supabase（PostgreSQL + Auth + Storage + Realtime） |
| 其他 | jszip（作品打包导出） |

## 快速开始

```bash
npm install
```

在项目根目录创建 `.env.local`，填入 Supabase 连接信息：

```bash
NEXT_PUBLIC_SUPABASE_URL=<你的 Supabase URL>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<你的 anon key>
```

启动开发服务器：

```bash
npm run dev
```

访问 http://localhost:3000

| 角色 | 入口 |
|---|---|
| 学生 | `/login` → `/student` |
| 教师 | `/login` → `/teacher` → `/teacher/studio` |

构建与自检：

```bash
npm run build
npm run lint
```

### 部署

生产环境采用**完全内网**的自托管 Supabase 架构（阿里云服务器 + Docker Compose），不依赖外部网络。完整步骤见 [DEPLOY.md](./DEPLOY.md)，部署检查清单见 [deploy/CHECKLIST.md](./deploy/CHECKLIST.md)。

## 目录结构

```
src/
├── app/                        # App Router 路由
│   ├── login/                  # 登录
│   ├── student/                # 学生端：素材采集与提交
│   │   └── [roomId]/
│   └── teacher/                # 教师端
│       ├── [roomId]/
│       └── studio/             # 教师工作台
├── components/
│   ├── shaders/                # GLSL 着色器：马赛克 / 笔刷 / 粒子
│   ├── student/                # StudentStudio
│   ├── teacher/                # 画布、笔刷库、渲染输出、工具栏
│   └── three/                  # MosaicRenderer、TeacherCanvas
├── hooks/                      # useTeacherBrushes
├── lib/                        # db、笔刷库、Supabase 客户端
└── proxy.ts

supabase/migrations/             # 001–00x 数据库迁移脚本
deploy/                         # nginx 配置与部署检查清单
```

## 相关文档

| 文档 | 内容 |
|---|---|
| [00.MD](./00.MD) | 项目愿景与架构宪法（项目开发的权威依据） |
| [PROJECT_KNOWLEDGE.md](./PROJECT_KNOWLEDGE.md) | 领域知识与决策记录 |
| [PROJECT_STATE_FOR_NEW_SESSION.md](./PROJECT_STATE_FOR_NEW_SESSION.md) | 供新会话接续的上下文快照 |
| [DEPLOY.md](./DEPLOY.md) | 自托管 Supabase 部署手册 |
| [AGENTS.md](./AGENTS.md) / [CLAUDE.md](./CLAUDE.md) | 协作开发约定 |

## 许可

MIT License，见 [LICENSE](./LICENSE)。

本项目为教学实验系统，学生提交的笔触素材版权归各自创作者所有。
