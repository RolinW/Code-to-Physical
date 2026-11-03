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
├── assets/
│   ├── css/style.css       # 全站样式
│   ├── js/log.js           # 代码高亮 + 复制按钮（无依赖）
│   └── lab1 ~ lab5/        # 各实验的接线图、录屏 GIF、sketch.ino
├── Ref/                    # 原始素材（未纳入版本控制）
└── .nojekyll               # 让 GitHub Pages 跳过 Jekyll 处理
```

## 本地查看

直接双击 `index.html` 即可。若想用本地服务器（推荐，便于检查路径）：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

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
