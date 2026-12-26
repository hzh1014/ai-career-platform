# AI 职业发展与面试指导平台

面向高校求职辅导的 Web 应用。学生选定一个岗位后，可以对照技能要求找出差距，用自己的项目和实习经历生成定制简历，再围绕同一岗位练习技术面试或 HR 面试。校友可以发布岗位，教师可以筛选合适的学生并导出推荐材料。

[快速体验](#快速体验) · [模型配置](#模型配置) · [系统架构](docs/ARCHITECTURE.md) · [部署](#部署) · [测试](#测试)

| 定制简历与 A4 预览 | 技术面试与语音作答 |
| :---: | :---: |
| ![简历编辑页左侧为个人资料，右侧同步预览排版](presentation/assets/resume.png) | ![技术面试第一题，支持播放题目、录音和上传音频](presentation/assets/room.png) |

## 从岗位到面试

- **岗位匹配**　发布者可以手动填写技能要求，也可以让 AI 从岗位描述中提取后再修订。系统按学生自评与岗位要求计算匹配度，列出每项待补齐的技能。[查看匹配示例](presentation/assets/match.png)
- **定制简历**　模型从学生已有资料中选出相关条目，服务端核对条目编号并填入原文。每次生成都会保存一份新简历。学生可以编辑最多 1200 字的正文、下载 DOCX，或通过浏览器打印成 PDF。
- **语音面试**　每场默认 5 题，支持根据回答追问。面试结束后，学生可以回看转写内容、各项得分和练习建议。[查看反馈报告](presentation/assets/report.png)
- **教师推荐**　教师可按最晚到岗日期筛选学生，每批为 1–10 人生成独立的岗位简历。导出任务在 24 小时内支持下载 ZIP 和重试失败项，使用记录可导出为 CSV。[查看学生匹配排名](presentation/assets/teacher.png)

学生的私人简历、面试录音和报告仅本人可见。学生在“我的资料”中主动授权后，教师批量导出的简历才会包含电话和邮箱字段。撤回授权或修改联系方式后，含旧信息的导出任务会失效，已下载的文件无法收回。

## 快速体验

用 **Python 3.13、Git 和 PowerShell** 在本机运行。无需 API 密钥即可体验学生端的岗位匹配和教师端的学生排名。FastAPI 直接提供页面和静态资源。

### 1. 安装依赖

```powershell
git clone https://github.com/hzh1014/ai-career-platform.git
Set-Location ai-career-platform
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 2. 初始化本地配置

以下命令从 [配置模板](.env.example) 创建 `.env`，并生成随机会话密钥。已有 `.env` 时，请确认 `SESSION_SECRET` 已设为至少 32 个字符的随机值。

```powershell
if (-not (Test-Path -LiteralPath .env)) {
    $sessionSecret = .\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(32))"
    (Get-Content -LiteralPath .env.example) -replace '^SESSION_SECRET=$', "SESSION_SECRET=$sessionSecret" |
        Set-Content -LiteralPath .env -Encoding utf8
}
```

### 3. 启动演示

在同一个 PowerShell 窗口执行。演示账号使用公开密码，因此这里为 `scripts.seed` 指定独立的本地演示库 `data/demo.db`。

```powershell
$env:DATABASE_URL = "sqlite:///./data/demo.db"
.\.venv\Scripts\python.exe -m scripts.seed
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

打开 [登录页](http://127.0.0.1:8000/login)。[健康检查](http://127.0.0.1:8000/healthz) 可查看数据库连接和面试后台任务的运行状态。

| 角色 | 用户名 | 密码 | 登录后试一试 |
| --- | --- | --- | --- |
| 学生 | `student` | `Student123!` | 在“岗位”中打开“AI 算法实习生”，查看“我的匹配情况” |
| 教师 | `teacher` | `Teacher123!` | 打开同一岗位，选择“学生匹配与批量简历”，查看排名与技能差距 |

### 为什么示例学生的匹配度是 41%？

这个岗位有两项必备技能和两项加分技能，每项权重分别为 3 和 1。学生的 Python 达到要求的 3/4，SQL 已达标，沟通表达和 PyTorch 尚未填写。加权后得到 `(3 × 0.75 + 1) ÷ 8 ≈ 41%`。[查看计算逻辑](app/services/matching.py)

在“我的资料”中把 Python 自评从 3 调到 4 并保存，重新打开岗位，匹配度就会变为 **50%**。

### 使用自己的数据

按 `Ctrl+C` 停止服务。演示库设置仅在当前终端生效。在仓库根目录新开 PowerShell 窗口，直接执行上面的 Uvicorn 启动命令。默认数据库为 `data/app.db`，首次启动会自动建表。学生和校友可直接注册，开放教师注册需在 `.env` 中另设随机邀请码 `TEACHER_INVITE_CODE`。

## 模型配置

岗位技能提取、简历生成、匹配解释和批量简历导出需要文本模型。语音面试还需要语音服务，以及可执行的 `ffmpeg` 和 `ffprobe`。可通过 `FFMPEG_PATH` 和 `FFPROBE_PATH` 指定程序路径。

每题可录制或上传最长 90 秒、最大 20 MB 的音频。浏览器直接录音需要本机回环地址或 HTTPS，普通 HTTP 下可上传音频文件。

### 云端服务

在 `.env` 中填写 `DEEPSEEK_API_KEY` 以启用文本功能。使用语音面试时再填写 `SILICONFLOW_API_KEY`。保存后重启 Uvicorn。使用云端服务时，应用会将相应的岗位、学生资料或面试内容发送给所配置的服务处理。

### Windows 本机免费模型

本机模式使用 Ollama 运行 Qwen，faster-whisper 负责转写，Windows 中文音色负责朗读。先停止单独运行的 Uvicorn，确认已安装 Ollama、`Microsoft Huihui Desktop` 中文音色和上述音频工具。

启动 Ollama 后，在项目根目录安装额外依赖并下载模型。

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-local-ai.txt
ollama pull qwen2.5:3b
.\.venv\Scripts\python.exe -B -c "from faster_whisper.utils import download_model; download_model('small', output_dir='data/local-ai/whisper-small')"
```

将 `.env` 中的同名配置更新为以下值。两个 API 密钥字段填入本机客户端使用的占位值。

```dotenv
DEEPSEEK_BASE_URL=http://127.0.0.1:11434/v1
DEEPSEEK_API_KEY=local-ollama
LLM_MODEL=qwen2.5:3b
LLM_STRUCTURED_OUTPUT=true
SPEECH_BASE_URL=http://127.0.0.1:8766/v1
SILICONFLOW_API_KEY=local-speech
ASR_MODEL=whisper-small
TTS_MODEL=windows-sapi
TTS_VOICE="Microsoft Huihui Desktop"
```

用启动器统一管理文本、语音和网页服务。等待就绪后打开 [本机首页](http://127.0.0.1:8000/)，在原终端按 `Ctrl+C` 停机。

```powershell
.\.venv\Scripts\python.exe -B -m scripts.start_local_ai
```

## 部署

面试与简历导出任务随应用启动。**同一数据库只运行一个应用实例和一个 Uvicorn 工作进程**。公网 HTTPS 环境应设置 `SESSION_COOKIE_SECURE=true`，本机 HTTP 使用默认值 `false`。

| 场景 | 操作手册 |
| --- | --- |
| 升级已有 SQLite 数据库 | 停服、备份并按顺序补齐 [P3、P4、P5 迁移](HANDOVER.md#5-旧库迁移新库与启动) |
| 在 Linux 服务器上运行网站，Windows 主机提供模型服务 | [Docker 与 Caddy 部署](docs/docker-deployment.md) |
| 从 Windows 主机提供 HTTPS 访问 | [Docker Desktop 与 Tailscale Funnel 部署](docs/windows-funnel-deployment.md) |

## 测试

在项目根目录执行。测试夹具会重建 `test_app.db` 中的表，真实音频转码用例需要 `ffmpeg` 和 `ffprobe`。

```powershell
.\.venv\Scripts\python.exe -B -m pytest -p no:cacheprovider
```

## 代码导航

| 入口 | 用途 |
| --- | --- |
| [app/main.py](app/main.py) · [app/routers](app/routers/) | FastAPI 生命周期、页面路由与权限检查 |
| [app/services](app/services/) | 技能匹配、模型调用、面试评分、简历生成与批量导出 |
| [app/models.py](app/models.py) · [app/db.py](app/db.py) | SQLAlchemy 数据模型与 SQLite 会话 |
| [app/templates](app/templates/) · [app/static](app/static/) | Jinja2 模板、Bootstrap 样式和原生 JavaScript |
| [scripts](scripts/) · [tests](tests/) | 演示数据、迁移脚本、本机模型启动器与 pytest 用例 |

[项目概览](docs/PROJECT.md) · [技术决策](docs/DECISIONS.md) · [开发进度](docs/PROGRESS.md) · [路线图](docs/ROADMAP.md)
