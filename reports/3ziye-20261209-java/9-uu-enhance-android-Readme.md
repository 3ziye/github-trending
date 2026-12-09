<div align="center">

# UU远程增强

**UU远程（`com.netease.uuremote`）本地会员能力解锁 · LSPosed 模块 + LSPatch 独立运行版**

[![Release](https://img.shields.io/github/v/release/MiaM1ku/uu-enhance-android?style=flat-square&logo=github&logoColor=FFFFFF&label=%E7%89%88%E6%9C%AC&labelColor=24292F&color=3B434E)](https://github.com/MiaM1ku/uu-enhance-android/releases/latest)
[![下载量](https://img.shields.io/github/downloads/MiaM1ku/uu-enhance-android/total?style=flat-square&logo=github&logoColor=FFFFFF&label=%E4%B8%8B%E8%BD%BD%E9%87%8F&labelColor=24292F&color=3B434E)](https://github.com/MiaM1ku/uu-enhance-android/releases)
[![构建状态](https://img.shields.io/github/actions/workflow/status/MiaM1ku/uu-enhance-android/build.yml?style=flat-square&logo=githubactions&logoColor=58A6FF&label=%E6%9E%84%E5%BB%BA&labelColor=24292F)](https://github.com/MiaM1ku/uu-enhance-android/actions/workflows/build.yml)
[![发布流水线](https://img.shields.io/github/actions/workflow/status/MiaM1ku/uu-enhance-android/publish.yml?style=flat-square&logo=githubactions&logoColor=58A6FF&label=%E5%8F%91%E5%B8%83&labelColor=24292F)](https://github.com/MiaM1ku/uu-enhance-android/actions/workflows/publish.yml)
[![LINUX DO](https://img.shields.io/badge/LINUX%20DO-%E7%A4%BE%E5%8C%BA-3B434E?style=flat-square&labelColor=24292F)](https://linux.do)

[![libxposed](https://img.shields.io/badge/libxposed-API%20102-3B434E?style=flat-square&logo=android&logoColor=3DDC84&labelColor=24292F)](https://github.com/libxposed/api)
[![LSPatch](https://img.shields.io/badge/LSPatch-v1.2-3B434E?style=flat-square&logo=android&logoColor=3DDC84&labelColor=24292F)](https://github.com/JingMatrix/LSPatch)
[![Android](https://img.shields.io/badge/Android-9%2B-3B434E?style=flat-square&logo=android&logoColor=3DDC84&labelColor=24292F)](https://developer.android.com)
[![Java](https://img.shields.io/badge/Java-17-3B434E?style=flat-square&logo=openjdk&logoColor=FFFFFF&labelColor=24292F)](https://openjdk.org)

</div>

UU远程（`com.netease.uuremote`）的本地会员能力解锁模块：LSPosed 模块 + LSPatch 独立运行版，全部由 GitHub Actions 自动构建发布。

- 源码：<https://github.com/MiaM1ku/uu-enhance-android>
- 下载：<https://github.com/MiaM1ku/uu-enhance-android/releases/latest>
- 模块商店：<https://github.com/Xposed-Modules-Repo/io.github.miam1ku.uuunlocker>

> ⚠️ **仅供学习与研究用途**
>
> 本项目仅用于 Android 逆向、Xposed / libxposed 框架相关技术的学习、研究与本地测试，
> 不得用于商业用途，也不得用于任何违反软件许可或服务条款的场景。
> 请在下载后 24 小时内删除，使用产生的一切后果由使用者自行承担。


- 框架：**libxposed API 102**（`io.github.libxposed:api:102.0.0`，compileOnly，不进包）
- 包名 / Xposed-Modules-Repo 仓库名：`io.github.miam1ku.uuunlocker`
- 产物：模块 APK（约 28 KB）+ 独立运行版 APK（LSPatch 集成模式，装完即用）

## 产物

| 文件 | 说明 |
|---|---|
| `io.github.miam1ku.uuunlocker-<code>-<ver>.apk` | LSPosed 模块本体，作用域已固定 `com.netease.uuremote` |
| `uuyc-<官方版本>-enhanced-<模块版本>.apk` | 独立运行版：模块被 LSPatch 嵌进官方 APK，无需 root / LSPosed / LSPatch 管理器 |
| `SHA256SUMS.txt` | 校验和 |

## CI

| Workflow | 触发 | 做的事 |
|---|---|---|
| [`Build`](.github/workflows/build.yml) | push / PR / 手动 | 编译模块 APK，上传 artifact |
| [`Release`](.github/workflows/publish.yml) | push tag / 手动 | 编译模块 → 下载官方 APK → LSPatch 打独立版 → 发本仓库 Release → 同步 Xposed-Modules-Repo |

> 文件名是 `publish.yml`：早先叫 `release.yml` 时 GitHub 没有注册该 workflow（同名文件疑似被特殊处理），改名后恢复正常，显示名仍是 `Release`。

`Release` 的关键步骤：

1. `./gradlew :app:assembleRelease`，版本号从 APK 元数据读，release tag 用 `VersionCode-VersionName`（对应 XMR 规则）。
2. `curl` 官方 APK：`https://api.nrd.nie.163.com/api/v1/release/dl/2?channel=gwqd`（302 到 `uuyc_<版本>.apk`），并从 APK 里读真实版本号。
3. 下载 [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch) 的 `lspatch-*-release.jar`（缓存），执行：
   ```bash
   java -jar lspatch.jar 官方.apk -m 模块.apk -o dist -f \
        -l 0 -k keystore/uu.jks <storepass> <alias> <keypass>
   ```
   产出 `*-lspatched.apk`（集成模式，模块被写进 `assets/lspatch/modules/`）。
4. 发布到本仓库 Release，并（可选）同步到 `Xposed-Modules-Repo/io.github.miam1ku.uuunlocker`。

### 同步 Xposed-Modules-Repo

XMR 的规则（[README](https://github.com/Xposed-Modules-Repo/.github/blob/main/profile/README.md)）：

1. 仓库名必须是模块包名 → `Xposed-Modules-Repo/io.github.miam1ku.uuunlocker`
2. 仓库描述非空，作为模块名
3. 至少一个 release，且 tag 必须是 `VersionCode-VersionName`

首次需要人工做一次：

1. 打开 <https://modules.lsposed.org/submission> 用 GitHub 登录，提交包名 `io.github.miam1ku.uuunlocker`；
2. bot 会创建 `Xposed-Modules-Repo/io.github.miam1ku.uuunlocker` 并给你权限，顺便把仓库描述填成「UU远程增强」；
3. 在本仓库 Settings → Secrets 添加 `XMR_TOKEN`（PAT，`repo` 权限）；
4. 重跑 `Release` workflow（或 push 新 tag），末尾的「同步到 Xposed-Modules-Repo」步骤会自动建同名 release 并上传模块 APK。

未配置 `XMR_TOKEN` 或目标仓库不存在时，该步骤只写 step summary 提示并跳过，不会让构建失败。

同步步骤里踩过的两个坑，已写进 workflow：

- **bot 建的仓库是空的**，而 release 的 tag 必须落在一个 commit 上，直接建 release 会 422 `Repository is empty`。
  所以 CI 会先检查 `repos/<repo>/commits`，空仓库就补一个初始 `README.md` 提交再发 release。
- **仓库描述**（XMR 用它当模块名）只能在有权限时 PATCH，空仓库阶段会 404；补完 commit 后再 PATCH 就成功了，
  现在 `Xposed-Modules-Repo/io.github.miam1ku.uuunlocker` 的描述是「UU远程本地会员能力解锁模块」。

已核验：`Xposed-Modules-Repo/io.github.miam1ku.uuunlocker` 的 `1-1.0.0` release 由 CI 创建，资产是
`io.github.miam1ku.uuunlocker-1-1.0.0.apk`；modules.lsposed.org 的模块页要等 bot 下一轮抓取。


###