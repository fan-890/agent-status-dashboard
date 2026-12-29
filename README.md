# 桌面智能体状态看板（Agent Status Dashboard）

一个零依赖的纯前端单页控制台原型，模拟桌面 AI 智能体的运行状态、任务进度、高风险操作确认弹窗与模型切换。

打开 `index.html` 即可看到成品级控制台界面，并直接演示完整交互流程。

## 功能列表

- **状态指示灯**：实时展示智能体当前状态（空闲 / 执行中 / 待确认）。
- **任务进度条与步骤追踪**：使用定时器每 0.8 秒自动推进任务进度，并高亮当前执行阶段。
- **待确认弹窗**：当进度到达 60%（或点击「手动弹出确认框」）时自动暂停并弹窗，提供「批准继续执行」与「拒绝并中止」按钮。
- **模型切换下拉框**：支持随时切换推理模型（如 Gemini 2.5 Flash、Gemini 2.5 Pro、Claude Sonnet、Local Qwen 14B），实时记录日志。
- **实时执行日志**：类终端风格的滚动日志面板，记录每一步状态变化与用户操作。

## 运行方法

1. 下载或克隆本项目。
2. 直接双击 `index.html`，用任意现代浏览器（Chrome / Edge / Safari）打开即可演示。
3. 点击「启动模拟任务」观察自动推进与待确认弹窗效果。

## 截图展示

> 提示：推送到 GitHub 后，截取看板主界面和弹窗界面，分别保存为 `screenshots/dashboard.png` 与 `screenshots/modal.png`，下面的图片就会自动显示。

![看板主界面](screenshots/dashboard.png)

![待确认弹窗](screenshots/modal.png)

## 文件结构

```text
agent-status-dashboard/
├── index.html          # 主页面（HTML + CSS + JS 全部内聚，含中文注释）
├── screenshots/        # 截图目录（放 dashboard.png / modal.png）
└── README.md           # 项目说明文档
```
