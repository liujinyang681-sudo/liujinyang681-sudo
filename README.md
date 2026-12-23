<div align="center">

<!-- 明暗双主题自适应专属工程风 Banner -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="ljy67 Engineering Profile Banner" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br />

<!-- 动态打字机标语 -->
<a href="https://github.com/liujinyang681-sudo">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1100&color=F59E0B&center=true&vCenter=true&width=760&height=42&lines=%F0%9F%90%B8+Creator+of+MilkFrog+Format+%C2%B7+~2.6MB+Rust+Converter;%F0%9F%A6%80+Rust+Native+%C2%B7+Ultra-Lightweight+Offline+Software;%E2%9A%A1+Zero-Dependency+Developer+Tools+%26+Native+Runtimes;%E2%9C%A8+Clean-Room+Architecture+%C2%B7+Performance+Without+Bloat"
    alt="Typing SVG"
  />
</a>

<!-- 实时状态与核心指标徽章 -->
<p>
  <img src="https://komarev.com/ghpvc/?username=liujinyang681-sudo&label=PROFILE+VIEWS&color=10b981&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/liujinyang681-sudo?label=Followers&style=flat-square&color=0ea5e9&logo=github" alt="GitHub Followers" />
  <img src="https://img.shields.io/github/stars/liujinyang681-sudo?affiliations=OWNER&label=Stars&style=flat-square&color=f59e0b&logo=github" alt="GitHub Stars" />
  <img src="https://img.shields.io/badge/Focus-Rust%20%26%20Node.js-f97316?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Philosophy-Zero--Bloat-18181b?style=flat-square" alt="Zero Bloat" />
</p>

</div>

---

## 👨‍💻 关于我 · About Me

你好，我是 **ljy67**（`@liujinyang681-sudo`），一名热衷于**极致轻量、零依赖与原生高性能**的开发者与开源作者。  
Hi there! I'm **ljy67**, an independent developer focused on **zero-dependency runtimes, blazing-fast Rust native tools, and clean-room engineering**.

- 🔭 **当前主力维护**：[**奶蛙格式 · MilkFrog Format**](https://github.com/liujinyang681-sudo/milkfrog-format)（~2.6 MB 纯 Rust 离线万能文件转换器）与 [**MiniDeck**](https://github.com/liujinyang681-sudo/minideck)（零依赖微信小程序双线程浏览器调试工作台）
- ⚡ **工程信条**：拒绝臃肿的 GB 级套壳与黑盒依赖，偏好用 **Rust** 与 **纯标准 Web/Node.js API** 从零构建秒开、透明、可离线运行的生产力工具
- 🧩 **关注方向**：编译管线与 AST、浏览器双线程沙箱与增量 DOM Diff、多核并行计算（Rayon / LTO 体积优化）、无头 E2E 自动化测试
- 💬 **欢迎交流**：欢迎在任意项目仓库提 Issue / PR，一起探讨轻量化架构与开发者工具设计

```ts
const ljy67 = {
  role: "Systems & DevTools Builder",
  languages: ["Rust", "JavaScript", "TypeScript", "HTML/CSS", "PowerShell / Shell"],
  flagship: {
    milkfrog: "~2.6 MB pure Rust offline universal file converter (2.57x~60x faster)",
    minideck: "Zero-dep WeChat Mini Program dual-thread browser runtime & IDE",
  },
  principles: ["Zero-Dependency", "Offline-First", "Clean-Room Reimplementation", "No Bloat"],
};
```

---

## 🚀 旗舰开源作品 · Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🐸 <a href="https://github.com/liujinyang681-sudo/milkfrog-format">奶蛙格式 · MilkFrog Format</a></h3>
      <p>
        <img src="https://img.shields.io/github/v/release/liujinyang681-sudo/milkfrog-format?style=flat-square&color=f97316&label=Release" alt="MilkFrog Release" />
        <img src="https://img.shields.io/github/stars/liujinyang681-sudo/milkfrog-format?style=flat-square&color=f59e0b" alt="MilkFrog Stars" />
        <img src="https://img.shields.io/badge/Single%20EXE-~2.6%20MB-059669?style=flat-square" alt="2.6MB" />
      </p>
      <p><strong>纯 Rust 编写的超高速、极致轻量、100% 本地离线万能文件格式转换工具</strong><br />
      <sub>Blazing-fast, ~2.6 MB ultra-lightweight 100% offline universal file converter built with Rust.</sub></p>
      <ul>
        <li>🪶 <strong>降维级体积瘦身</strong>：单文件绿色版仅 <strong>~2.6 MB</strong>，相比动辄 1.5 GB+ 的传统工具体积缩小 <strong>140× ~ 589×</strong></li>
        <li>🔥 <strong>多核并行满速执行</strong>：基于 Rust <code>Rayon</code> 工作窃取池 + 混合 LTO 编译优化，1 GB PDF→JPG 仅 <strong>22.98s</strong>（提速 2.57×）</li>
        <li>📦 <strong>开箱即用零外部依赖</strong>：原生内置图片/多尺寸透明 ICO/PDF/CSV→XLSX/Markdown→EPUB 等高频格式转换</li>
        <li>🔌 <strong>重型引擎按需热装</strong>：应用内一键静默配置扩展专业引擎，100% 本地离线处理保障隐私安全</li>
      </ul>
      <p>
        <a href="https://github.com/liujinyang681-sudo/milkfrog-format"><strong>📂 项目主页</strong></a> ·
        <a href="https://github.com/liujinyang681-sudo/milkfrog-format#%E5%AE%9E%E6%B5%8B%E8%BD%AC%E6%8D%A2%E9%80%9F%E5%BA%A6%E5%A4%A7%E5%B9%85%E9%A2%86%E5%85%88">⚡ 实测对比</a> ·
        <a href="https://github.com/liujinyang681-sudo/milkfrog-format/releases/latest">⬇️ 下载绿色版</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🚀 <a href="https://github.com/liujinyang681-sudo/minideck">MiniDeck</a></h3>
      <p>
        <img src="https://img.shields.io/github/v/release/liujinyang681-sudo/minideck?style=flat-square&color=10b981&label=Release" alt="MiniDeck Release" />
        <img src="https://img.shields.io/github/stars/liujinyang681-sudo/minideck?style=flat-square&color=f59e0b" alt="MiniDeck Stars" />
        <img src="https://img.shields.io/badge/Dependencies-Zero-18181b?style=flat-square" alt="Zero Deps" />
      </p>
      <p><strong>零依赖、纯开源的微信小程序浏览器双线程运行时与桌面级调试工作台</strong><br />
      <sub>Zero-dependency dual-thread WeChat Mini Program browser runtime &amp; desktop IDE workbench.</sub></p>
      <ul>
        <li>⚡ <strong>秒开零依赖</strong>：纯 Node.js + 标准 Web API 自研 WXML AST / WXSS <code>rpx</code> 编译器，免装微信开发者工具与扫码</li>
        <li>🧬 <strong>真实双线程隔离</strong>：独立 <code>AppService</code> + 10 层 <code>WebView</code> iframe 栈 + Keyed 增量 DOM Diff + 细粒度 HMR</li>
        <li>📱 <strong>桌面 IDE 工作台</strong>：32+ 校准机型库、交互式元素审查器、内置编辑器（Studio / Preview 同源双版本）与局域网扫码</li>
        <li>🤖 <strong>原生 E2E 与静态构建</strong>：内置 Playwright 无头测试 Fixture 及纯静态站点一键打包</li>
      </ul>
      <p>
        <a href="https://github.com/liujinyang681-sudo/minideck"><strong>📂 项目主页</strong></a> ·
        <a href="https://github.com/liujinyang681-sudo/minideck/blob/main/docs/architecture.md">📘 架构白皮书</a> ·
        <a href="https://github.com/liujinyang681-sudo/minideck/releases/latest">⬇️ 下载发行包</a>
      </p>
    </td>
  </tr>
</table>

---

## 🛠️ 技术栈与工具箱 · Tech Stack

<div align="center">

<!-- 明暗双主题自适应 Skill Icons -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,js,ts,nodejs,html,css,powershell,bash,git,github,githubactions,vscode,linux,windows&perline=7&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust,js,ts,nodejs,html,css,powershell,bash,git,github,githubactions,vscode,linux,windows&perline=7&theme=light" />
  <img src="https://skillicons.dev/icons?i=rust,js,ts,nodejs,html,css,powershell,bash,git,github,githubactions,vscode,linux,windows&perline=7&theme=dark" alt="Tech Stack Icons" />
</picture>

<br /><br />

| 领域 · Domain | 核心技术 · Stack |
| :--- | :--- |
| **系统与原生工具** | `Rust` · `Rayon Parallelism` · `Hybrid LTO` · `Native Single-File Binary` |
| **运行时与前端工程** | `JavaScript (ESM / CJS)` · `Node.js >= 18` · `AST Compiler` · `Keyed DOM Diff` · `SSE HMR` |
| **测试与跨平台发布** | `Playwright E2E` · `Node SEA` · `GitHub Actions` · `Windows / macOS / Linux Packaging` |

</div>

---

## 📊 GitHub 数据面板 · Analytics

<div align="center">

<!-- 综合统计 + 语言分布（明暗双主题自适应） -->
<table>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=liujinyang681-sudo&show_icons=true&include_all_commits=true&count_private=true&title_color=10B981&icon_color=06B6D4&text_color=C9D1D9&bg_color=0D1117&border_color=30363D&border_radius=10" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=liujinyang681-sudo&show_icons=true&include_all_commits=true&count_private=true&title_color=059669&icon_color=0284C7&text_color=334155&bg_color=FFFFFF&border_color=CBD5E1&border_radius=10" />
        <img height="172" alt="ljy67 GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=liujinyang681-sudo&show_icons=true&include_all_commits=true&count_private=true&title_color=10B981&icon_color=06B6D4&text_color=C9D1D9&bg_color=0D1117&border_color=30363D&border_radius=10" />
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=liujinyang681-sudo&layout=compact&langs_count=6&title_color=10B981&text_color=C9D1D9&bg_color=0D1117&border_color=30363D&border_radius=10" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=liujinyang681-sudo&layout=compact&langs_count=6&title_color=059669&text_color=334155&bg_color=FFFFFF&border_color=CBD5E1&border_radius=10" />
        <img height="172" alt="ljy67 Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=liujinyang681-sudo&layout=compact&langs_count=6&title_color=10B981&text_color=C9D1D9&bg_color=0D1117&border_color=30363D&border_radius=10" />
      </picture>
    </td>
  </tr>
</table>

<!-- 连续提交统计 Streak Stats（明暗双主题自适应） -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=liujinyang681-sudo&background=0D1117&border=30363D&ring=10B981&fire=F97316&currStreakLabel=34D399&sideLabels=C9D1D9&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=8B949E&border_radius=10" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=liujinyang681-sudo&background=FFFFFF&border=CBD5E1&ring=059669&fire=EA580C&currStreakLabel=047857&sideLabels=334155&currStreakNum=0F172A&sideNums=0F172A&dates=64748B&border_radius=10" />
  <img alt="GitHub Streak Stats" src="https://streak-stats.demolab.com?user=liujinyang681-sudo&background=0D1117&border=30363D&ring=10B981&fire=F97316&currStreakLabel=34D399&sideLabels=C9D1D9&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=8B949E&border_radius=10" />
</picture>

<br /><br />

<!-- 活跃趋势概览卡片（明暗双主题自适应） -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=liujinyang681-sudo&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=liujinyang681-sudo&theme=default" />
  <img width="92%" alt="GitHub Activity Summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=liujinyang681-sudo&theme=github_dark" />
</picture>

</div>

---

<!-- 明暗双主题自适应定制 Footer -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img alt="Engineering Footer" src="./assets/footer-dark.svg" width="100%" />
  </picture>
</div>
