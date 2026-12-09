<div align="center">

# 纸飞工作台 · PaperFly Stage

<p><strong>简体中文</strong> &nbsp;·&nbsp; <a href="README_EN.md">English</a></p>

**为 Android 平板与手机打造的实时多应用工作台**

把正在用的应用留在侧栏或顶部卡片栏，随时一眼看清实时画面；轻点即切主窗口，拖入主区即成分屏，常用组合一键唤醒。

<p>
  <a href="https://github.com/businiaoyo/paperfly-stage/releases/latest">
    <img src="https://img.shields.io/github/v/release/businiaoyo/paperfly-stage?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=1b2029" alt="最新版本" />
  </a>
  <img src="https://img.shields.io/badge/Android-11%2B-3ddc84?style=flat-square&logo=android&logoColor=white" alt="Android 11+" />
  <img src="https://img.shields.io/badge/%E6%97%A0%E9%9C%80_Root-%E6%97%A0%E7%BA%BF_ADB_%2F_Shizuku-4b5563?style=flat-square" alt="无需 Root" />
  <a href="https://github.com/businiaoyo/paperfly-stage/releases/latest">
    <img src="https://img.shields.io/github/downloads/businiaoyo/paperfly-stage/total?style=flat-square&label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=2563eb" alt="累计下载" />
  </a>
</p>

<p>
  <strong><a href="https://github.com/businiaoyo/paperfly-stage/releases/latest">下载最新 Android 安装包</a></strong>
  &nbsp;·&nbsp;
  <a href="#手机竖屏模式">手机竖屏模式</a>
  &nbsp;·&nbsp;
  <a href="#多任务布局">12 种多任务布局</a>
  &nbsp;·&nbsp;
  <a href="#3-步快速上手">3 步快速上手</a>
  &nbsp;·&nbsp;
  <a href="#兼容性与更新">兼容性</a>
</p>

<br />

<img src="docs/screens/default.webp" alt="纸飞工作台默认界面" width="92%" />

<sub>小米平板 7S Pro 实机截图 · 左侧实时卡片栏，右侧全尺寸主应用，底部 Dock 快速切换与添加应用</sub>

</div>

<br />

## 为什么选择纸飞工作台

| 特性 | 实际体验 |
| --- | --- |
| **实时卡片，无感换主** | 侧栏与顶部卡片均呈现应用真实画面；轻点即可平滑切为主应用，原应用退回卡片栏继续保留现场，不重启、不重载。 |
| **平板 & 手机双形态** | 平板与横屏采用沉浸透视侧栏；手机竖屏自动切换为**顶部横排卡片栏**，主应用全宽 1:1 铺满，单手操作同样顺手。 |
| **灵活分屏 & 视口适配** | 拖拽侧卡直达分屏，支持自由移动缩放与 **12 种多任务布局**；锁竖屏应用在横屏自动以无黑边圆角竖窗居中，支持四档比例与三档字号。 |
| **高刷跟手 & 跨应用归位** | Android 14+ 自有虚拟屏对齐物理主屏高刷（实测 144 / 240 Hz）；应用内跳转拉起工作台另一应用时自动归位并切为主卡。 |
| **应用组合 & 分身独立运行** | 把常用多应用工作流存成组合，支持桌面快捷方式一键拉起；支持系统分身应用独立识别、同台运行与持久化保存。 |
| **免 Root 激活 & 应用内升级** | 通过本机无线 ADB、USB 或 Shizuku 激活，无需 Root；V1.1.0 起支持在 App 内直接检查、下载并校验 GitHub 正式版更新。 |

---

## 平板工作台：把空间留给正在做的事

默认侧栏方便随时预览后台应用动态；横屏写作、阅读或追剧时，可将侧栏收紧为**紧凑**或**仅图标**，把更多宽度释放给主应用。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/screens/compact.webp"><img src="docs/screens/compact.webp" alt="紧凑侧栏" /></a><br />
      <sub><strong>紧凑侧栏</strong> · 缩小预览宽度，释放主区空间</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/screens/icons.webp"><img src="docs/screens/icons.webp" alt="仅图标侧栏" /></a><br />
      <sub><strong>仅图标侧栏</strong> · 仅保留快捷图标入口，视野最大化</sub>
    </td>
  </tr>
</table>

Dock 可按需隐藏或自动收起，所有常用开关（「侧栏保持活跃」「工作台全屏」「多任务」「多指手势」）均全局持久化记忆。关闭「侧栏保持活跃」后，侧卡会暂停后台活动并保留最后一帧画面，再次点按瞬间恢复。

<div align="center">
  <a href="docs/screens/hide-dock.webp"><img src="docs/screens/hide-dock.webp" alt="隐藏 Dock" width="90%" /></a><br />
  <sub>隐藏 Dock 后的沉浸主区体验</sub>
</div>

---

## 手机竖屏模式

在手机竖屏等窄屏场景下，工作台默认自动启用**顶部横向卡片栏**，彻底告别左右挤压：

- **全宽 1:1 主视野**：主应用占满屏幕宽度，隐藏 Dock 后纵向直达底部，几乎零多余留白。
- **直觉单手手势**：顶部卡片栏左右滑动切换、**轻点无感换主**、**向下拖入主区直接上下分屏**、**向上滑出移除卡片**；主卡顶缘正中提供紧凑的 `···` 菜单胶囊。
- **自动随横竖屏切换**：手机旋转至横屏或使用平板时自动保持原有左右侧栏，也可在「外观与比例」中随时手动切换。

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/screens/phone-top-rail-full.webp"><img src="docs/screens/phone-top-rail-full.webp" alt="手机竖屏隐藏 Dock 满屏形态" width="300" /></a><br />
      <sub><strong>隐藏 Dock · 纵向满屏</strong></sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/screens/phone-top-rail-dock.webp"><img src="docs/screens/phone-top-rail-dock.webp" alt="手机竖屏带 Dock 完整形态" width="300" /></a><br />
      <sub><strong>带 Dock · 多卡实时预览</strong></sub>
    </td>
  </tr>
</table>
</div>

---

## 在主区同时用几个应用

- **拖拽即分屏**：把侧卡或顶部卡片直接拖进主区即可合成分屏，拖动中间分隔条实时重分配宽度；切换其他应用时，整组分屏会一起退回卡片栏。
- **自由窗口**：切换到自由布局后，可像桌面系统一样分别移动、缩放与层叠多个应用窗口。
- **锁竖屏应用无黑边适配**：横屏下自动以 `9:16` / `3:4` 圆角竖窗居中呈现；长按 Dock 应用图标可随时调节四档窗口比例与三档内容大小。
- **跨应用跳转自动归位**：在一个应用里点击链接拉起工作台中的另一张卡片时，目标任务会自动归位并切为主窗口，原应用优雅退回侧栏。

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/screens/split.webp"><img src="docs/screens/split.webp" alt="并排分屏" /></a><br />
      <sub><strong>并排分屏</strong> · 拖入主区即合为一组</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/screens/split-resized.webp"><img src="docs/screens/split-resized.webp" alt="拖动后重新分配宽度" /></a><br />
      <sub><strong>实时调比例</strong> · 拖动分隔条画面即时跟随</sub>
    </td>
  </tr>
</table>

<div align="center">
  <a href="docs/screens/freeform.webp"><img src="docs/screens/freeform.webp" alt="自由窗口布局" width="90%" /></a><br />
  <sub>自由窗口模式 · 多个应用独立移动与缩放</sub>
</div>

---

## 多任务布局

点击左上角多任务图标即可进入平铺多任务，直接操作屏幕上的每一个窗口；通过 Dock 右侧的布局按钮可在双窗、三窗、四窗的 **12 种网格布局**间一键切换。

<table>
  <tr>
    <td align="center" width="33%"><a href="docs/screens/two-columns.webp"><img src="docs/screens/two-columns.webp" alt="左右双分" /></a><br /><sub>左右双分</sub></td>
    <td align="center" width="33%"><a href="docs/screens/three-left.webp"><img src="docs/screens/three-left.webp" alt="左一右二" /></a><br /><sub>左一右二</sub></td>
  