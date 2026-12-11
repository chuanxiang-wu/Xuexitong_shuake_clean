# 学习通刷课（纯净开源版）

一个基于 **Selenium** 驱动的学习通（超星）课程自动播放辅助工具，使用 Python + customtkinter
构建图形界面。本仓库从上游项目 [Mortal004/Xuexitong_shuake](https://github.com/Mortal004/Xuexitong_shuake)
整理而来，**去除了所有广告、推广与联网更新逻辑**，只保留课程播放相关的功能代码。

> 界面截图见 `docs/images/`。

## 这是什么

程序在本机启动一个真实的 Edge / Chrome 浏览器，自动完成学习通课程中的视频播放、文档阅读、
PPT 浏览、直播回放等任务，并把每门课的完成记录写入本地文本文件。它不修改学习通服务器上的
数据，也不代替你参加考试。

## 原理

- 使用 **Selenium WebDriver** 驱动本机已安装的真实浏览器，模拟正常用户的点击与播放操作。
- 通过浏览器 DevTools 协议读取播放器状态（当前时长、总时长、暂停状态），据此推进进度。
- 视频进度依赖播放器自身的心跳上报，因此程序必须让页面保持前台播放，不能把窗口最小化。
- 全部配置与运行记录都以本地文件（JSON / TXT）保存，不经过任何第三方服务器。

## 功能特性

| 功能 | 说明 |
| --- | --- |
| 视频自动播放 | 自动切换任务点、自动下一集，支持倍速设置 |
| 文档 / PPT 阅读 | 自动翻页并停留足够时长 |
| 直播回放 | 播放已结束的直播回放 |
| 题库查询 | 本地缓存题目与答案，支持导出查看 |
| AI 答题 | 可选，填写 DeepSeek API Key 后启用 |
| 自动签到 | 独立的签到窗口，支持多种签到类型 |
| 定时刷课 | 设定时间段自动开始 / 结束 |
| 多端学习 | 解除学习通多端监控（谨慎开启） |
| 跳过人脸 | 针对需要人脸认证的课程 |
| 防锁屏 | 运行期间阻止系统锁屏 |
| 主题切换 | 7 套配色，实时生效 |

## 与上游版本的差异

| 项目 | 上游版本 | 本仓库 |
| --- | --- | --- |
| 启动强制更新弹窗 | 启动即联网检查版本，无法跳过 | 已删除，完全离线 |
| 主页版本更新按钮 | 存在 | 已删除 |
| 启动免责须知弹窗 | 每次启动弹出 | 已删除 |
| 推广 / 捐赠页面 | 独立菜单页 + 收款图片 | 已删除（菜单由 8 项改为 7 项） |
| 报错文案里的推广联系方式 | 附带邮箱与"仅服务付费用户"话术 | 改为提示查看 `error.log` 与使用文档 |
| 帮助文档推广内容 | 含社群、网盘、捐赠信息 | 重写为纯使用说明 |
| 未使用的浏览器扩展 | 附带 `zyb-*.crx` | 已删除 |
| 用户数据 | 附带 `cookies.pkl` 与真实课程记录 | 已删除，配置文件改为空白模板 |
| 收款图片 | `money.png` / `money.jpg` / `give_money.png` 等 | 已删除 |

## 目录结构

```
Xuexitong_shuake_clean/
├── main.py                     # 命令行入口（核心刷课流程）
├── start.py                    # 图形界面入口
├── requirements.txt
├── LICENSE
├── README.md
├── core/
│   └── config_manager.py       # 配置读写（JSON / TXT）
├── gui/
│   ├── setting_panel.py        # 设置页面
│   ├── sign_window.py          # 自动签到窗口
│   ├── timer_window.py         # 定时刷课窗口
│   └── tooltip.py              # 控件提示
├── task/
│   ├── do_work.py              # 任务分发
│   ├── watch_vido.py           # 视频播放
│   ├── watch_ppt.py            # PPT 浏览
│   ├── play_audio.py           # 音频播放
│   ├── reading.py              # 文档阅读
│   ├── watch_live.py           # 直播回放
│   ├── finish_dicussion.py     # 讨论区
│   ├── quiz_ai.py              # 答题逻辑
│   ├── img/                    # 界面图标
│   ├── record/                 # 刷课记录（运行时生成）
│   ├── tool/                   # 工具函数与配置文件
│   └── xxt/                    # 学习通接口封装
├── edgedriver_win64/           # 放置 WebDriver
└── docs/
    ├── 使用文档.md
    └── images/                 # 界面截图（可自行补充）
```

## 快速开始

### 1. 环境要求

- Windows 10 / 11（64 位）
- Python 3.9+（推荐 3.11）
- Microsoft Edge 或 Google Chrome

### 2. 安装依赖

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 3. 准备 WebDriver

1. 打开 `edge://version`（Chrome 为 `chrome://version`），记下浏览器版本号。
2. 访问 [Microsoft Edge WebDriver](https://developer.microsoft.com/microsoft-edge/tools/webdriver/)
   或 [Chrome for Testing](https://googlechromelabs.github.io/chrome-for-testing/) 下载**版本号前三段一致**的驱动。
3. 解压后把 `msedgedriver.exe`（Chrome 为 `chromedriver.exe`）放到 `edgedriver_win64\` 目录下。

### 4. 启动

```powershell
python start.py     # 图形界面
```

首次启动请先进入「设置」填写账号与课程，再回到「主页」点击「▶ 开始刷课」。

## 配置说明

配置文件为 `task/tool/account_info.json`，图形界面保存时自动写入。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `browser` | 浏览器类型 | `edge` / `chrome` |
| `driver_path` | WebDriver 相对路径 | `edgedriver_win64\\msedgedriver.exe` |
| `phone_number` | 学习通手机号 | `"13800000000"` |
| `password` | 学习通密码 | `""` |
| `cour` | 课程名称列表 | `["高等数学"]` |
| `choice` | 章节测验处理方式 | `不刷题` / `随机答题` / `DeepSeek AI` |
| `speed` | 播放倍速 | `1` ~ `16` |
| `task_type` | 任务类型 | `章节` / `作业` |
| `pass_face` | 跳过人脸认证 | `0` / `1` |
| `pass_vido` | 秒过视频（可拖进度条时） | `0` / `1` |
| `video_title_choice` | 视频内题目处理 | `随机答题` / `DeepSeek AI` |
| `discussion_choice` | 讨论区处理 | `跳过讨论` / `DeepSeek AI` |
| `lock_screen` | 防锁屏 | `0` / `1` |
| `multi_device` | 多端学习 | `0` / `1` |
| `timer_active` | 定时刷课开关 | `0` / `1` |
| `timer_start` / `timer_end` | 定时区间 | `04:00:00` |
| `API` | DeepSeek API Key（可选） | `""` |
| `after_finish_question` | 完成后是否继续答题 | `""` |
| `homework` | 作业选择方式 | `手动选择` / `自动选择` |

## 常见问题

1. **`SessionNotCreatedException`**：WebDriver 版本与浏览器版本不匹配，按上文第 3 步重新下载驱动。
2. **跳进度后不计数**：学习通只统计真实播放时长，拖动进度条不会增加完成度，请勿跳到结尾。
3. **倍速被打回 1X**：播放器前端会校验倍速并自动重置，属于平台行为，建议使用 1~2 倍速。
4. **多端登录告警**：请先在其他手机 / 电脑上退出该账号，再运行本程序。
5. **选择「不刷题」后视频里的题目怎么办**：程序会跳过题目直接继续播放，但部分课程要求答对才能解锁下一节。

更多问题见 [docs/使用文档.md](docs/使用文档.md) 的故障排查章节。

## 免责声明

本程序仅供个人学习研究使用，不得用于任何商业用途。使用本程序产生的一切后果（包括但不限于
账号异常、课程成绩异常、违反学校规定或平台服务条款）由使用者自行承担，作者不提供任何担保。
请自觉遵守所在学校的规定与学习通的服务条款，并优先通过官方途径完成学习任务。

## 许可证与致谢

- 本项目整理自 [Mortal004/Xuexitong_shuake](https://github.com/Mortal004/Xuexitong_shuake)，感谢原作者的开源工作。
- 许可证沿用上游 **MIT 风格许可**（见 [LICENSE](LICENSE)）：允许自由使用、修改与分发，
  **禁止任何形式的商业使用**。
- 使用到的第三方库：customtkinter、Selenium、Pillow、requests、colorama、fonttools、openai。
