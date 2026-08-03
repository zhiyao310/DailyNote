# DailyNote

DailyNote 是一个以“每天一张便签”为核心的 Windows 桌面 ToDo。当天任务只属于当天；本周任务按自然周（周一至周日）同步，在本周任意日期修改后，其余已创建日期会在同一个 SQLite 事务中更新。

## 下载

前往 [GitHub Releases](https://github.com/zhiyao310/DailyNote/releases/latest) 下载 Windows 安装程序：

- 推荐：`DailyNote_0.1.0_x64-setup.exe`
- 备用：`DailyNote_0.1.0_x64_en-US.msi`

## 功能

- 按日期自动创建独立便签，支持前一天、后一天和日历跳转
- 今日 ToDo：完成状态、可选时间、编辑和删除；右键一级任务可创建二级任务
- 本周 ToDo：跨同周便签同步、优先级、编辑和删除
- 单页 / 双页布局；双页时今日与本周各占一张纸片
- 8 种柔和便签颜色（在便签空白处点击右键）
- 自动保存窗口位置和大小，默认始终置顶
- 关闭窗口时隐藏到托盘；`Ctrl + Shift + D` 唤起
- SQLite 本地持久化，不需要账号或云服务

## 环境要求

- Windows 10/11
- Node.js 20 或更高版本
- Rust stable（最低 1.77.2）
- Microsoft C++ Build Tools 与 WebView2

Tauri 的 Windows 前置环境可参考其官方文档。

## 启动

```powershell
npm install
npm run tauri dev
```

仅预览前端（使用浏览器 `localStorage` 模拟数据，不会连接 SQLite）：

```powershell
npm run dev
```

生产构建：

```powershell
npm run tauri build
```

## 数据

数据库文件位于系统应用配置目录的 `com.dailynote.desktop\dailynote.db`。表结构由 `tauri-plugin-sql` migration 在启动时创建；所有 UI 业务写入均通过异步 Rust commands 完成。

周标识由 `date-fns` 按 ISO 自然周规则计算为 `YYYY-Www`（如 `2026-W31`）。当访问本周尚不存在的日期时，新便签会继承本周已有的周任务，从而持续满足同周一致性。

## 项目结构

```text
DailyNote/
├─ src/
│  ├─ components/          React UI 组件
│  ├─ lib/                 日期、桌面桥接与浏览器预览
│  ├─ store/               Zustand 状态
│  ├─ App.tsx
│  └─ main.tsx
├─ src-tauri/
│  ├─ capabilities/        Tauri 2 权限
│  ├─ src/
│  │  ├─ commands.rs       CRUD、周同步、窗口 commands
│  │  ├─ lib.rs            插件、数据库、托盘与快捷键
│  │  └─ main.rs
│  ├─ Cargo.toml
│  └─ tauri.conf.json
├─ package.json
└─ README.md
```

## 关键实现说明

- `notes.date` 是唯一主键，日期格式为 `YYYY-MM-DD`。
- 周任务同步使用 `UPDATE notes ... WHERE week_identifier = $2` 并包裹在事务中。
- 后端提交同步后发送 `week-tasks-updated` 事件；当前视图同时会重新读取便签。
- 布局与置顶偏好存储在前端设置中；窗口几何按当前日期防抖写入 `notes`。
