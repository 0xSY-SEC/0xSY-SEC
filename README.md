<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:0e7490,100:38bdf8&height=200&section=header&text=0xSY&fontSize=70&fontColor=e0f2fe&animation=fadeIn&fontAlignY=34&desc=Web%20Security%20%C2%B7%20Bug%20Hunting&descAlignY=56&descAlign=50&descSize=20" width="100%" alt="0xSY — Web Security · Bug Hunting" />

Web 安全 · 漏洞研究 · AI Agent 与自动化工具

[![博客：0xSY](assets/badges/blog.svg)](https://0xsy-sec.github.io/)
[![公众号：0xSY](assets/badges/wechat.svg)](assets/wechat-qr.jpg)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/terminal-light.svg" />
  <img alt="终端：whoami、关注方向、博客目录" src="assets/terminal-light.svg" width="100%" />
</picture>

</div>

## 关于我

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/about-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/about-light.svg" />
  <img alt="写 Web 安全与漏洞研究，也把资产发现、攻击面管理和 AI Agent 做成工具" src="assets/about-light.svg" width="100%" />
</picture>

<p align="center">
  做 Web 安全与漏洞研究，也做 AI Agent 工程与攻防自动化工具。<br/>
  关注方向：Agent 编排与工具链 · 浏览器自动化与流量分析 · Web 攻击面与漏洞挖掘 · Rust 工程实现
</p>

</div>

## 精选项目

<div align="center">

<a href="https://github.com/0xSY-SEC/0xSY-Agent">
  <img src="https://img.shields.io/badge/Featured-0xSY--Agent-0e7490?style=for-the-badge&logo=rust&logoColor=white" alt="精选项目 0xSY-Agent" />
</a>

</div>

### [0xSY-Agent](https://github.com/0xSY-SEC/0xSY-Agent)

> 用 **Rust** 原生实现的「主 Agent + 子 Agent」通用智能体平台，面向复杂任务编排与渗透测试实战。

[![Rust](https://img.shields.io/badge/Rust-2024-orange?style=flat-square&logo=rust)](https://github.com/0xSY-SEC/0xSY-Agent)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=nextdotjs)](https://github.com/0xSY-SEC/0xSY-Agent)
[![Python](https://img.shields.io/badge/browser--use%20Sidecar-Python-blue?style=flat-square&logo=python)](https://github.com/0xSY-SEC/0xSY-Agent)

- **主 + 子 Agent 原生编排**：一个循环多个实例，支持后台并行子 Agent、实时事件转发、打断/排队插话与 Coordinator 纯调度模式。
- **多 Agent 浏览器互不干扰**：同 Chrome 共享 Cookie / 登录态，不同 Agent 各自绑定独立 Tab，支持 `state_version` 防误点与显式共享标签。
- **Burp 风格流量面板 + 对话内嵌**：抓包实时查看、Repeater 重放、HAR / cURL / Python 导出、WebSocket 帧、一键把数据包上下文交给 Agent 分析。
- **人机接管（HITL）**：实时投屏浏览器画面，人工可随时接管鼠标键盘、粘贴文字处理登录与验证码后交还 Agent。
- **MCP 与扩展**：支持 stdio 与 Streamable HTTP 远程 MCP、`listChanged` 工具热更新、MCP Prompts 斜杠命令与自定义 Skill。
- **平台日常闭环**：后台 Bash 与任务看板、附件多模态（图片 / PDF）、会话 Fork / 全文搜索 / 中断恢复、跨会话长期记忆、多模型路由与重试故障切换。

<details>
  <summary>👀 点击查看 0xSY-Agent 控制台界面预览</summary>
  <br/>
  <div align="center">
    <img src="https://raw.githubusercontent.com/0xSY-SEC/0xSY-Agent/master/docs/screenshots/chat-console.png" alt="0xSY-Agent 对话与内嵌流量面板" width="96%" />
    <br/><br/>
    <img src="https://raw.githubusercontent.com/0xSY-SEC/0xSY-Agent/master/docs/screenshots/traffic-burp.png" alt="0xSY-Agent 流量面板" width="48%" />
    <img src="https://raw.githubusercontent.com/0xSY-SEC/0xSY-Agent/master/docs/screenshots/mcp-admin.png" alt="0xSY-Agent MCP 管理页" width="48%" />
    <br/><br/>
    <a href="https://github.com/0xSY-SEC/0xSY-Agent">
      <img src="https://img.shields.io/badge/前往仓库-查看源码与快速上手-0e7490?style=for-the-badge&logo=github&logoColor=white" alt="前往 0xSY-Agent 仓库" />
    </a>
  </div>
</details>

<p align="center">
  <sub>其他：个人博客源码与站点 <a href="https://0xsy-sec.github.io/">0xSY-SEC.github.io</a>（Hugo · 记录漏洞研究与工具开发）</sub>
</p>

## 技术栈

<div align="center">

<img src="https://skillicons.dev/icons?i=rust,python,go,fastapi,react,nextjs,ts,linux,docker,postgres&perline=10" alt="技术栈：Rust、Python、Go、FastAPI、React、Next.js、TypeScript、Linux、Docker、PostgreSQL" />

<br/>

<img src="https://img.shields.io/badge/AI%20Agents-0e7490?style=flat-square&logo=probot&logoColor=white" alt="AI Agents" />
<img src="https://img.shields.io/badge/LLM%20%26%20MCP-0369a1?style=flat-square&logoColor=white" alt="LLM 与 MCP" />
<img src="https://img.shields.io/badge/Web%20Security-1e293b?style=flat-square&logo=hackthebox&logoColor=9fef00" alt="Web Security" />

<br/>

<img src="assets/badges/burp.svg" height="32" alt="Burp Suite" />
<img src="assets/badges/ida.svg" height="32" alt="IDA" />
<img src="assets/badges/nmap.svg" height="32" alt="nmap" />

</div>

## GitHub 统计

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=0xSY-SEC&show_icons=true&hide_border=true&theme=tokyonight&bg_color=0d1117&title_color=38bdf8&icon_color=22d3ee&text_color=c9d1d9&locale=cn" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=0xSY-SEC&show_icons=true&hide_border=true&theme=default&bg_color=ffffff&title_color=0e7490&icon_color=0369a1&text_color=24292f&locale=cn" />
  <img alt="GitHub 统计" src="https://github-readme-stats.vercel.app/api?username=0xSY-SEC&show_icons=true&hide_border=true&theme=default&bg_color=ffffff&title_color=0e7490&icon_color=0369a1&text_color=24292f&locale=cn" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=0xSY-SEC&hide_border=true&theme=tokyonight&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&locale=zh_Hans" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=0xSY-SEC&hide_border=true&theme=default&background=FFFFFF&ring=0E7490&fire=0369A1&currStreakLabel=0E7490&locale=zh_Hans" />
  <img alt="连续贡献" src="https://streak-stats.demolab.com?user=0xSY-SEC&hide_border=true&theme=default&background=FFFFFF&ring=0E7490&fire=0369A1&currStreakLabel=0E7490&locale=zh_Hans" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=0xSY-SEC&layout=compact&hide_border=true&langs_count=8&theme=tokyonight&bg_color=0d1117&title_color=38bdf8&text_color=c9d1d9&locale=cn" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=0xSY-SEC&layout=compact&hide_border=true&langs_count=8&theme=default&bg_color=ffffff&title_color=0e7490&text_color=24292f&locale=cn" />
  <img alt="常用语言" src="https://github-readme-stats.vercel.app/api/top-langs/?username=0xSY-SEC&layout=compact&hide_border=true&langs_count=8&theme=default&bg_color=ffffff&title_color=0e7490&text_color=24292f&locale=cn" />
</picture>

</div>

## 成就

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-trophy-nu.vercel.app/?username=0xSY-SEC&theme=nord&no-frame=true&no-bg=true&row=1&column=8&margin-w=6" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-trophy-nu.vercel.app/?username=0xSY-SEC&theme=flat&no-frame=true&no-bg=true&row=1&column=8&margin-w=6" />
  <img alt="成就" src="https://github-profile-trophy-nu.vercel.app/?username=0xSY-SEC&theme=flat&no-frame=true&no-bg=true&row=1&column=8&margin-w=6" width="100%" />
</picture>

</div>

## 贡献

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/profile-3d-contrib/profile-cyan-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/profile-3d-contrib/profile-cyan-light.svg" />
  <img alt="三维贡献图" src="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/profile-3d-contrib/profile-cyan-light.svg" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/github-contribution-grid-snake.svg" />
  <img alt="贡献蛇" src="https://raw.githubusercontent.com/0xSY-SEC/0xSY-SEC/output/github-contribution-grid-snake.svg" />
</picture>

</div>

## 最新文章

来自 [博客](https://0xsy-sec.github.io/)（Hugo Blowfish）。

<!-- BLOG-POST-LIST:START -->
- [站点已就绪](https://0xsy-sec.github.io/posts/notes/welcome/)
<!-- BLOG-POST-LIST:END -->

<div align="center">

<img src="assets/wechat-qr.jpg" width="140" alt="公众号「0xSY」" />

<br/>

<sub>公众号「0xSY」</sub>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=0xSY-SEC&label=%E8%AE%BF%E9%97%AE&color=0e7490&style=flat" alt="访问" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:0e7490,100:020617&height=120&section=footer" width="100%" alt="" />
