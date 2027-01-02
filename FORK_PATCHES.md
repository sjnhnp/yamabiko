# Fork 补丁台账 (`sjnhnp/yamabiko`)

- **上游仓库**：`https://github.com/AFK-in-RL/yamabiko.git`
- **基准提交（Base Commit）**：`f50a2e1`（`yamabiko 314.75`）
- **上次合并记录**：2027-01-02 智能合并上游 `a745cce..f50a2e1`（`314.75`：Windows 启动大路由表提速 13–20s→0.05s、Windows 退出崩溃修复、macOS DNS 守护、iOS 跨签名面板通信、`auto = false` 不写防火墙规则、knock/站点切换修复；1 处冲突 `gui/lib/core.dart` 已解）。
- **授权提示**：仓库使用 **PolyForm Noncommercial License 1.0.0**；向 `AFK-in-RL/yamabiko` 提 PR 需按 `CONTRIBUTING.md` 同意非商用/商用双授权。
- **用途**：记录本 fork 相对上游的全部自定义修复与优化，供后续**智能合并上游（rebase / merge）**时逐项判定保留、丢弃或人工融合。
- **备注**：本次修改按需求未执行本地编译/测试，也**未改动 `go.mod` / `go.sum`**（避免无 `go mod tidy` 时破坏哈希校验）。推送后请在 CI 或目标环境核验。

---

## 与 fork 版 `tsubasa` 的联动说明

- 当前 [go.mod](go.mod) 已随上游 `314.75` 同步更新（运行 `release` 时勾选 `use_fork_tsubasa` 仍会使用 `sjnhnp/tsubasa@main`）。
- 若要让 `yamabiko` 构建时直接吃进 fork 后的 `tsubasa`（由于 fork 的 `go.mod` module path 仍为 `github.com/AFK-in-RL/tsubasa`，必须用**本地目录 `replace`**，不可写 `github.com/sjnhnp/tsubasa@...`）：
  ```sh
  go mod edit -replace=github.com/AFK-in-RL/tsubasa=../tsubasa
  go mod tidy
  ```
- GitHub Actions 一键发布工作流 [release.yml](.github/workflows/release.yml) 已内置该逻辑（勾选 `use_fork_tsubasa` 自动拉取 `sjnhnp/tsubasa@main` 到 `$RUNNER_TEMP/tsubasa-fork` 并执行本地 `replace`），且不改动仓库 `go.mod` / `go.sum`。
- 若只想先吃进上游 PR #60/#61：
  ```sh
  go get github.com/AFK-in-RL/tsubasa@f7778d3
  go mod tidy
  ```
- 如需在本地双仓联调，也可使用临时 `go.work` 而不是提交 `replace` 到主线 `go.mod`。

---

## 补丁总览

### A. 高优先级 Bug / 数据竞争 / iOS 稳定性

| ID | 优先级 | 文件 | 关键符号 | 改动摘要 | 合并上游策略 |
|---|---|---|---|---|---|
| `Y-BUG-01` | High | `internal/yamabiko/tunnel.go` | `prepareForSystem` | *(上游 `313.42` 已用更优方式解决：iOS 上 fake-TCP 链接自动改走 UDP 而非报错拒绝，已采纳上游 `prepareForSystem`。)* | 已并入上游。 |
| `Y-BUG-02` | High | `mobile/vpn/Tunnel/PacketTunnelProvider.swift` | `reading`, `readingLock` | 为跨队列读写的 `reading` 增加 `NSLock` 保护，消除数据竞争。 | 必须保留直至上游同步修复。 |
| `Y-BUG-03` | High | `internal/yamabiko/tunnel.go`, `mobile/tunnel.go`, `mobile/vpn/Tunnel/PacketTunnelProvider.swift` | `TunnelSettings.Servers`, `directRouter.SetSystemSplit`, `Tunnel.SetSystemSplit`, `MobileSetSystemSplit`, `apply` | 在 `TunnelSettings` 明确输出 `servers`（避免 Swift 靠 `.hasSuffix("/32")` 误把用户直连 `/32` 当成服务器）；iOS `excludedRoutes` 回退为仅传 `servers` 时调用 `MobileSetSystemSplit(false)` 清空 `r.system`，避免规则覆盖 IP 时 `dr.Set(addr, true)` 报错（已适配上游 `313.42` `eff.begin` 与 `r.system` 重构）。 | **注意联动**：需同时保留 Go 导出方法 `SetSystemSplit` 与 Swift 调用，合并时勿漏掉一端。 |
| `Y-PERF-01` | High | `mobile/tunnel.go` | `InputPacket`, `packets`, `flowDevice` | *(上游 `313.70` 已内置 `packets` 池化实现，已采纳上游版本并移除重复 `inBufPool`。)* | 已并入上游。 |

### B. 中低优先级修复 / 性能 / 安全与隐私

| ID | 优先级 | 文件 | 关键符号 | 改动摘要 | 合并上游策略 |
|---|---|---|---|---|---|
| `Y-BUG-04` | Med | `internal/yamabiko/watch.go` | `answer` | 当 `see()` 序列化为空对象 `"{}"` 时不再输出尾随逗号的非法 JSON。 | 小改动，易 rebase。 |
| `Y-BUG-05` | Med | `internal/names/desk.go`, `internal/yamabiko/flows.go`, `liveclient.go`, `rules.go`, `control.go` | `Desk.Rules`, `flowsView.cutFlows`, `liveClient.beginAgainWhere`, `whereMoved`, `takesRules` | 通过面板保存纯域名/IP 规则（`rs.each == false`、`apps.moved() == nil`）且规则发生变化时，自动比对前后 `names.Rules.Closest` 的判定/lane，立刻切断受影响的已有 TCP/UDP 连接（含 `l.mux.forget`），无需重启或等待长连接自然断开。 | 上游未补纯域名/IP 规则热切连接前保留。 |
| `Y-PERF-02` | Med | `internal/yamabiko/tunmux.go` | `widePool`, `muxWideBufSize` | 增加二级池（65535 B）覆盖 Linux `wideMTU = 65535`，避免大包回退到堆分配；`put()` 按 `cap(*bp)` 归还对应池。 | 上游未合入前保留。 |
| `Y-SEC-01` | Med | `internal/yamabiko/nodes.go`, `internal/yamabiko/keys.go` | `derived.keys`, `pskFor`, `PrimeKeys` | `derived.keys` map key 从明文密码 `string` 改为 `sha256.Sum256([]byte(password))` (`[32]byte`)，避免进程生命周期内常驻明文密码。 | 合并时确保所有访问 `derived.keys` 的文件都一致使用 `[32]byte` key。 |
| `Y-PERF-03` | Med | `internal/flows/flows.go` | `conn.count`, `conn.Write` | `Way` 字段内联已由上游 `313.70` 原生采纳（移除 `GoesBy`/`Way()`）；保留 `!b.News.Watched()` 时跳过 `time.Now()` 与 `News.Tell()` 节流至 `250ms`，以及将 `Write` 错误（排除 `EOF`/deadline）记入 `c.why`。 | 依赖 `tsubasa/news` 的 `Watched() bool`。 |
| `Y-PERF-04` | Med | `internal/socks/udp.go` | `udpBufPool`, `run`, `serve` | 使用 `sync.Pool` 复用 65535 B 接收缓冲并在 `serve` 中复用本地 `out` 切片（`WriteToUDPAddrPort` 同步拷贝），消除高目标数下 64 KiB × 256 内存尖峰与逐包分配。 | 小改动，易 rebase。 |
| `Y-SEC-02` | Med | `internal/names/desk.go` | `Desk.RouteOutbound` | 当 `d.opt().HostsAt` 命中且 `Hosts` 未查到 `internal` / `*.internal` 主机名时，本地返回 `NXDOMAIN`，不再泄漏到国内上游 DNS（已适配上游 `d.opt()` 重构）。 | 安全隐私相关，上游未修前保留。 |
| `Y-SEC-03` | Med | `internal/names/rules.go` | `ReadList` | 本地规则文件读取增加 `maxListBody = 32 MiB` 上限（与远程 `fetchList` 一致），防意外超大文件 OOM。 | 小改动，易 rebase。 |
| `Y-PERF-05` | Low | `internal/names/cache.go` | `Desk.fromCache` | 当 `len(changes) == 0 && d.pending == 0` 时释放锁后直接调用 `d.toApp(pkt)`（已适配上游 `314.72` `d.toApp`），免除绕道 `Run` goroutine 的闭包分配与延迟（已适配上游 `d.opt()` 重构）。 | 合并时仔细核对各分支的 `d.mu.Unlock()`（已从 `defer` 改为显式解锁）。 |
| `Y-PERF-06` | Low | `internal/approute/approute.go` | `Router` | *(上游 `313.70` 已重写为 Lua/geosite/country/tree/ask 规则引擎并原生采用指针存储 `PushFront(&fresh)`，已完整采纳上游版本。)* | 已并入上游。 |
| `Y-PERF-07` | Low | `internal/yamabiko/tunnel.go` | `directRouter.mu` | 将 `directRouter.mu` 改为 `sync.RWMutex`，`outside()` 只读检查改 `RLock`/`RUnlock`。 | 与 `Y-BUG-03` 同文件，易解。 |
| `Y-UI-01` | Low–Med | `gui/lib/follow.dart`, `gui/lib/main.dart` | `Follow`, `Api._see` | `follow.dart` 增加 `_gen` 代际计数（隐藏/销毁时失效在途响应并取消定时器）；`main.dart` 长轮询 `_see(wait: true)` 增加 `180s` 上限（兼容 `follow_test.dart` 的 `125s` 静默断言，且兼容 `http: ^1.2.0` 无 `AbortableRequest`）。 | 若上游升级 `http >= 1.5.0` 并接入 `AbortableRequest`，优先采用上游方案。 |
| `Y-UI-02` | Low | `gui/lib/core.dart` | `CoreLauncher.askKeeper`, `_say` | 已适配上游 `314.75` `_say()` 辅助函数，在 `_say` 中为 `Socket.connect` 与读取响应保留 5s 超时及 `finally` 销毁 socket（`askKeeper` 传第 4 个位置参数 `true` 开启 `StartFailed` 超时抛错，防 `keeper.sock` 挂死导致按钮永久卡住）。 | 小改动，易 rebase。 |
| `Y-UI-03` | Low–Med | `gui/lib/settingspage.dart` | `_save`, `_enterRaw`, `KeyRow` | Form 保存成功后失效 `_rawLoaded`/`_rawRead` 缓存确保切回 Raw TOML 重新读取；`_enterRaw` 新增 `keepNote` 避免切换 Tab 时静默清空错误提示，离开有未保存修改的 Tab 时提示 `Changes here are not saved`（已适配上游 `314.67` 将 `SegmentedButton` 改为 `KeyRow<bool>`）。 | 小改动，易 rebase；注意 `_enterRaw` 新增默认参数 `keepNote = false`。 |
| `Y-OPS-01` | Ops | `.github/workflows/release.yml`, `mac.yml`, `windows.yml`, `linux.yml` | `release`, `on` | 一键发布工作流（8 个输入：版本自动递增、`windows_amd64`、合并 `linux` amd64+arm64、`freebsd`、`macos_panel`、合并 `ios` VPN+Trial、新增 `android` arm64 APK（预览版，支持可选 `YAMABIKO_KEYSTORE_B64`/`YAMABIKO_KEYSTORE_PASSWORD` 签名）、`use_fork_tsubasa` 本地 `replace`；`build-tools` 放固定工具零 cache、Windows zip 内置 `WinDivert 2.2.2` x64 并校验证书签名、直接发布并默认自动删除 Actions 附件、统一 `SHA256SUMS` 使用 `-b` 二进制格式含 `.apk` 并用 `UPDATE_SIGNING_KEY` 生成 `.sig` 签名以兼容内置 `-update`）；已接入上游 `mobile/bind.sh` 的 iOS AES/PMULL/SHA `-overlay` 与 `313.42` `mobile/vpn/panel.sh release`（iOS Flutter 完整控制面板）；`mac.yml`、`windows.yml`、`linux.yml` 仅 `workflow_dispatch` 手动运行。 | fork 专属配置，合并上游时保留。 |

---

## 刻意未改动 / 留待上游评估的项

- **`go.mod` / `go.sum`**：因未在本地执行 `go mod tidy`，未直接修改依赖哈希，见上方联动说明。
- **iOS `Adapter.writePacket` 批量 IPC 写**：需要扩展 `relay.PacketIO` / `PacketFlow` 跨仓库接口（涉及 `tsubasa`），风险高于独立小补丁，留待上游统一设计。
- **iOS 3 个 gVisor netstack 实例合并/懒启动**：涉及启动与分流状态机重构，留待上游评估。
- **`internal/yamabiko/flows.go` 拨号元信息查询**：保留在拨号时记录 host/lane，避免用户稍后打开 `/flows` 面板时已有连接丢失信息。
- **`[apps]` `smart` DNS 与 `names.Desk` 优先级**：改变路由器顺序属于行为变更，需产品层面决定，未擅自调整。

---

## 后续智能合并上游 Playbook

1. **拉取上游并创建对比分支**：
   ```sh
   git remote add upstream https://github.com/AFK-in-RL/yamabiko.git  # 若未添加
   git fetch upstream
   git checkout -b sync-upstream
   git merge --no-commit --no-ff upstream/main
   ```
2. **逐项对照本表**：上游已合入的补丁（尤其 `Y-BUG-01..04`、`Y-SEC-01..03`、`Y-PERF-01..07`、`Y-UI-01..02`）直接采用上游版本并从本表移除。
3. **高概率冲突文件核查点**：
   - `internal/yamabiko/tunnel.go` + `mobile/tunnel.go` + `mobile/vpn/Tunnel/PacketTunnelProvider.swift`：确保 `Servers`、`SetSystemSplit`/`MobileSetSystemSplit`、`readingLock`、`pre.nodes` 校验一致。
   - `internal/yamabiko/nodes.go` + `keys.go`：确保 `derived.keys` 全仓统一用 `[32]byte`。
   - `internal/flows/flows.go`：确保 `Flow.way` 读写均受 `f.book.mu` 保护，且 `conn.count` 按 `Watched()` 节流。
   - `internal/names/cache.go`：确保每条提前返回分支都配对 `d.mu.Unlock()`。
   - `gui/lib/follow.dart` & `main.dart`：留意 `pubspec.yaml` 中 `http` 版本与 `gui/test/follow_test.dart` 的 `125s` 静默断言。
4. **构建 `tsubasa` 联动验证**：如需配合 fork 版 `tsubasa`，合并后在 CI 或本地重新执行 `go mod edit -replace=... && go mod tidy` 并更新本文件顶部 `Base Commit`。
