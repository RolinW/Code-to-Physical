# HTML Log · 从代码到实物：造你所想

《从代码到实物：造你所想》课程的学习日志网站。使用原生 HTML / CSS 手写，无框架、无构建步骤、无外部依赖，克隆后直接打开 `index.html` 即可浏览。

## 内容

| 页面 | 内容 |
| --- | --- |
| `index.html` | 首页：个人介绍位、实验进度总览、五个实验的入口 |
| `lab1.html` | 串口通信 Hello World |
| `lab2.html` | 数字输出：LED 闪烁 |
| `lab3.html` | 数字输入：按键状态读取 |
| `lab4.html` | 模拟输出：呼吸灯 |
| `lab5.html` | 模拟输入：光敏电阻采样 |

每个实验页固定四部分：**电路图与接线图 → 程序代码 → 运行效果 → 运行说明**。

## 目录结构

```
.
├── index.html
├── lab1.html ~ lab5.html
├── start.cmd / check.cmd   # 双击即可：启动预览 / 只做自检
├── start.ps1               # 启动脚本本体（自检 + 本地服务器）
├── tools/check_site.py     # 站点自检脚本（仅标准库）
├── assets/
│   ├── css/style.css       # 全站样式
│   ├── js/log.js           # 代码高亮 + 复制按钮（无依赖）
│   └── lab1 ~ lab5/        # 各实验的接线图、录屏 GIF、sketch.ino
├── Ref/                    # 原始素材（未纳入版本控制）
└── .nojekyll               # 让 GitHub Pages 跳过 Jekyll 处理
```

## 本地启动与自检

不需要联网，也不需要安装任何依赖（有 Python 3 即可，Windows 上通常已自带或可从 python.org 安装）。

| 操作 | 作用 |
| --- | --- |
| 双击 `start.cmd` | 先自检，再启动本地服务器并自动打开浏览器 |
| 双击 `check.cmd` | 只做自检，不启动服务（交作业前跑一遍） |
| `.\start.ps1` | 同上，启动并打开浏览器 |
| `.\start.ps1 -CheckOnly` | 只检查 |
| `.\start.ps1 -Port 9000` | 指定端口（默认 8788，被占用会自动顺延） |
| `.\start.ps1 -NoBrowser` | 只启动服务，不自动开浏览器 |

自检内容（`tools/check_site.py`，仅用标准库）：

1. 页面与素材是否齐全、有无空文件；
2. 所有 `src` / `href` 是否指向真实存在的文件，有无绝对路径；
3. HTML 标签是否闭合，`title` / `lang` / `viewport` / 当前页标记是否正常；
4. 是否引用了外部 http(s) 资源（断网会失效）；
5. 每个实验页的「电路图与接线图 / 程序代码 / 运行效果 / 运行说明」四件套是否齐全。

通过时退出码为 0，有问题时退出码为 1 并逐条列出。服务器在独立窗口中运行，关闭该窗口即停止。

不用脚本也可以：直接双击 `index.html`（`file://` 方式），或用
`python -m http.server 8000` 后访问 http://localhost:8000/。

## 发布到 GitHub Pages

1. 在 GitHub 新建公开仓库（建议命名为 `拼音-学号`，符合课程收集脚本的约定）；
2. 推送本仓库内容到 `main` 分支；
3. 仓库 → **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** → Save；
4. 约 1–2 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。

## 待补充

- [ ] 首页「姓名 / 学号」两处占位
- [ ] 中期创客项目（成果 + 团队介绍）
- [ ] 期末创新项目（成果 + 团队介绍）
- [ ] 课程总结与思考
