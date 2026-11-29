# openwrt_caches

ZeroWrt 的**工具链缓存仓库**，配套 [MinimaxFlora/ZeroWrt](https://github.com/MinimaxFlora/ZeroWrt)，
设计上对齐 [sbwml/openwrt_caches](https://github.com/sbwml/openwrt_caches)。

## 它是干什么的

ZeroWrt 每次编译都要先编一遍工具链（gcc / binutils / musl / host 工具），在 GitHub 的 4 核
runner 上大约 30~50 分钟。这个仓库用**同一个** `zerowrt/build.sh`，只跑 `BUILD_TOOLCHAIN=y`
分支，把编好的 `build_dir`、`dl`、`staging_dir`、`tmp` 打成
`toolchain_<libc>_<arch>_gcc-<ver>[_ccache].tar.zst`，挂到 release tag `openwrt-25.12` 上。

ZeroWrt 构建时只要带 `BUILD_FAST=y`，就会先下载对应压缩包解压，跳过这段编译。

## 工作流 / 支持的组合

| gcc | workflow |
| --- | --- |
| 13 | `openwrt-25.12-build-toolchain-gcc13.yml` |
| 14 | `openwrt-25.12-build-toolchain-gcc14.yml` |
| 15 | `openwrt-25.12-build-toolchain-gcc15.yml` |
| 16 | `openwrt-25.12-build-toolchain-gcc16.yml` |

每个工作流内部按 `model × libc × tools` 做矩阵：

- `model`：`x86_64`（要 aarch64 就加 `nanopi-r5s`，并先在 ZeroWrt 里补对应配置）
- `libc`：`musl`（要 glibc 就加 `glibc`，同时 ZeroWrt 侧要带 `ENABLE_GLIBC=y`）
- `tools`：`noccache`、`ccache`（ccache 版只给开了 `ENABLE_CCACHE=y` 的构建用）

资产名规则：

```
toolchain_{musl|glibc}_{x86_64|aarch64_generic}_gcc-{13|14|15|16}[_ccache].tar.zst
```

## 首次使用（三步）

1. 在 GitHub 新建仓库 **`MinimaxFlora/openwrt_caches`**（public），默认分支 `main`。
2. `git push` 本目录（含 `.github/`）。
3. **推送即自动编译**：这一次提交同时改动了 4 个 workflow 文件，所以 4 个版本会一起触发
   （每个版本 `noccache` + `ccache` 各一个 job = 一共 8 个 job），全部跑完后 release
   `openwrt-25.12` 里就有资产了。

## 触发方式

| 方式 | 触发范围 | 用途 |
| --- | --- | --- |
| `push` 到某个 workflow 文件 | 只重编该 gcc 版本（2 个 job） | 日常：改了 gcc15 的配置就只重跑 15 |
| Actions → Run workflow | 手动选某个 gcc 版本 | 补编、重试、首次只想跑一个版本 |

每个 workflow 的 `on.push.paths` 只盯自己那个文件，所以改 README 这类提交不会触发构建；
首次 push 因为 4 个文件同时新增，会一起跑满 8 个 job。

想调整：

- **只想 push 时跑默认的 gcc15** → 把 `gcc13/14/16` 三个文件里的 `push:` 段删掉（只留
  `workflow_dispatch:`），它们就变成纯手动。
- **push 任何改动都重编（含 README）** → 把 `paths:` 整段删掉。
- 同一版本同一变体用 `concurrency` 串行（不会互相覆盖资产），连续推送只会排队，不会并发打架。

> 公开仓库的 Actions 分钟数不计费，但 8 个 job 同时跑会各占一个 runner、各下 1~2 GB 源码，
> 第一次跑建议就让它跑完，之后按版本单独触发。

ZeroWrt 那边不用改任何东西：`zerowrt/build.sh` 默认就去这里取

```
https://github.com/MinimaxFlora/openwrt_caches/releases/download/openwrt-25.12/toolchain_musl_x86_64_gcc-15.tar.zst
```

> 想换仓库/tag，改 `zerowrt/build.sh` 里的 `TOOLCHAIN_CACHE_REPO` / `TOOLCHAIN_CACHE_TAG`，
> 或直接用环境变量 `ZEROWRT_TOOLCHAIN_URL` 覆盖。

## 注意事项

- **缓存跟源码版本绑定**。ZeroWrt 的 `tags/v25` 升到新的 v25.12.x 之后，最好把工具链工作流
  重跑一次；否则新源码里工具链相关改动不会被包含。
- **push 触发只认本仓库的 workflow 文件**。真正决定工具链内容的是 ZeroWrt 侧的
  `zerowrt/build.sh`（gcc 版本、`ENABLE_LTO/MOLD` 等开关都在那儿）——那边改了**不会**自动触发
  这里，需要手动 Run workflow 重编一次。跨仓库自动触发要 PAT，目前没接。
- **首次 push 会 8 个 job 一起写同一个 release**。极少数情况下某个 job 会因为并发创建
  release 收到 422 而失败，重跑那个 job 即可，已上传的资产不会被清掉（`allowUpdates`）。
- **gcc 16** 依赖 ZeroWrt 仓库里的
  `zerowrt/patch/generic-25.12/0013-toolchain-gcc-add-support-for-GCC-16.patch`，
  workflow 走 `build.sh`，会自动打上，不需要在这里额外处理。
- **gcc 13** 是 25.12 源码自带但上游没有预编译缓存，如果个别包在 gcc 13 下编不过，用 14/15。
- **token**：用内置 `GITHUB_TOKEN`（工作流已声明 `permissions: contents: write`），
  不需要额外 secrets。
- 一个压缩包通常几百 MB（含 `dl` 下载缓存），单个 GitHub release 资产上限 2 GB。
