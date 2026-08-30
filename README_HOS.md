# coreutilsforHOS — uutils/coreutils 鸿蒙适配 fork

本仓库是 [uutils/coreutils](https://github.com/uutils/coreutils) 的鸿蒙（HarmonyOS PC，`aarch64-unknown-linux-ohos`）适配 fork：上游 main 基线 `0155dfb` + 一个 OHOS 适配补丁 commit（`4996050`，见 [补丁](#ohos-适配补丁)）。构建/安装/测试全部走上游原流程（`make`）。

## 目标与现状

把 GNU coreutils 全集（108 命令，uutils 与其一一对应）原生构建并运行在 HarmonyOS 上：补齐鸿蒙 toybox 缺失的命令，为开发者提供 GNU 兼容命令行体验。本机即 OHOS 目标机，直接原生构建、真机验证。

现状对账（本机实测）：

| 项 | 数量 |
|---|---|
| GNU coreutils 全集（= uutils 命令集） | 108 |
| 鸿蒙 toybox 已提供 | 83 |
| 缺失（toybox 无） | 25 |
| 对账 | 83 + 25 = 108 |

缺失的 25 个：arch, b2sum, base32, basenc, csplit, dir, dircolors, fold, hostid, join, numfmt, pathchk, pinky, pr, ptx, runcon, sha224sum, shuf, stdbuf, stty, sum, tsort, unexpand, users, vdir
（runcon/chcon 属 SELinux 域，OHOS 无 SELinux，不构建，属正确降级）

覆盖策略：uutils 产物放 PATH 前缀目录（如 `/usr/local/bin`）补齐/覆盖；toybox 保留在系统位（系统流程依赖 mount/ps/top 等非 coreutils 命令）。

## OHOS 适配补丁（commit 4996050）

| 文件 | 根因（实测） | 改动 |
|---|---|---|
| `src/uucore/src/lib/features/utmpx.rs` | OHOS libc 无 glibc 的 `__UT_*` 前缀常量；SDK libc.so 已删除 utmp 符号 | 常量并入 musl 分支（无下划线形式）；`setutxent/getutxent/endutxent/utmpxname` 提供与 musl 语义一致的同名 stub |
| `src/uucore/src/lib/features/fsext.rs` | `statfs.f_type` 在 OHOS 是 u64 | OHOS 并入 musl 分支 `try_into().unwrap()` |
| `src/uu/hostid/src/hostid.rs` | SDK libc 无 `gethostid` 符号 | OHOS 自实现：读 `/etc/hostid`，否则 hostname FNV-1a 哈希 |
| `src/uu/date/src/date.rs` | jiff `try_system()` 只读 `/etc/localtime`/zoneinfo，OHOS 均无 → 回退 UTC | 新增 `system_zone()`：OHOS 下透传 `OH_TimeService_GetTimeZone` 返回的系统时区 ID，用内嵌 IANA tzdata（jiff-tzdb）按 ID 解析；非 OHOS 保持 jiff 原逻辑 |
| `src/uu/date/Cargo.toml` | 见上 | `[target.'cfg(target_env = "ohos")'.dependencies] jiff-tzdb = "0.1"`（仅 OHOS 编译） |
| `Cargo.lock` | 新增依赖 | 同步 `+ jiff-tzdb`（上游惯例跟踪 lock） |

## 构建（接入上游原流程）

前置：
```zsh
export PATH="$HOME/.bitfun-ccshim:$HOME/.harmonybrew/bin:$PATH"  # cc→OHOS clang、ar→llvm-ar
export CARGO_BUILD_JOBS=4
```

```zsh
make build              # unix 平台默认 feat_os_unix（96 命令全集），每命令独立二进制 → target/debug/<cmd>
make build MULTICALL=y  # multi-call 单二进制 → target/debug/coreutils（等价 cargo build --no-default-features --features feat_os_unix）
make install            # 按 MULTICALL 安装：独立二进制或多调用 + 每命令软链 + man/completion
```

- `feat_os_unix` = feat_Tier1(10) + feat_common_core(78) + feat_require_unix_core(16) + hostid + utmpx(4)，共 96 命令；不启用 selinux/systemd_logind。
- 依赖走 rsproxy 镜像（`~/.cargo/config.toml`）。
- 完整测试：本机受链接限制（同 aws-lc-sys 场景，`cargo test` 链接不过），编译层用 `make build` 已覆盖；行为验证见下。

## 真机验证（本机已通过）

| 验证 | 命令 | 期望 |
|---|---|---|
| 系统时区一致 | `./target/debug/date "+%F %T %z %Z"`（multi-call 时 `./target/debug/coreutils date …`） | 与 `date` 相同，`+0800 CST` |
| tzdata DST 历史生效 | `./target/debug/date -d 1987-06-01 "+%z %Z"` | `+0900 CDT`（中国 1986-1991 夏令时） |
| 缺失命令可用 | `printf 'hello coreutils for HOS' \| ./target/debug/b2sum` | 128 位 hex |
| 负向用例（utmpx stub） | `./target/debug/who; ./target/debug/users` | 空输出（OHOS 无 utmp 数据源，正确降级） |
| runcon 不构建 | — | SELinux 域，无 SELinux 时属预期 |

## 已知限制（运行时降级）

- who/uptime/users/pinky：OHOS 无 utmp/登录会话机制，utmpx stub 返回空（uptime 仍从 /proc 读负载）
- cp `--preserve`：沙箱对属性写入（xattr/时间戳）受限，uutils 严格报错（toybox 静默跳过）
- 对 `/` 等系统目录的读取受应用沙箱权限限制
- chcon/runcon：SELinux 域，不构建

## 与上游关系

- 基线：`uutils/coreutils` main `0155dfb`（fork 于 GitCode，本仓库保持同步跟踪）
- 补丁均为 `cfg(target_env = "ohos")` 级小改动（最小 diff），可回流上游：uutils CI 目前无 `aarch64-unknown-linux-ohos` job（有 android/freebsd/openbsd/wasi），增加 OHOS target 支持是对上游有价值的贡献方向