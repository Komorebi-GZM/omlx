# 验证记录：omlx Formula `fix/xgrammar-dep`

- 分支/提交：`Komorebi-GZM/omlx@fix/xgrammar-dep`，`d4c9eea`（*formula: make xgrammar opt-out to avoid torch download (#6200)*）
- 机器：Apple M2（8 核 / 16 GB），macOS 27.2.1 (26B131)，Xcode 27.2 / CLT 27.2，Homebrew 7.0.16 → 7.0.20，pip = 清华 TUNA，brew = USTC 镜像
- 时间：2026-12-08 14:55 – 16:35（Asia/Shanghai）
- 起始状态：原本**未安装** omlx，`/opt/homebrew/Cellar/omlx` 不存在

## 结论：两条路径都通过，PR 的核心修复有效；但 CI 会红

| 路径 | 结果 | 体量 | 耗时 |
| --- | --- | --- | --- |
| 默认（含 xgrammar） | ✅ import + 原生绑定可用 | 63,168 文件 / 2.6 GB | built in 12 minutes |
| `--without-grammar` | ✅ xgrammar / torch / tvm_ffi 全部缺席 | 42,717 文件 / 1.8 GB | built in 48 minutes |

`--without-grammar` 让用户少装 **0.8 GB**（torch 2.15.0 + xgrammar + tvm-ffi）且功能正常。
`brew test` 在 opt-out 安装上跑过（exit 0）；默认安装在卸载前做过更严格的检查
（`import xgrammar`、原生 binding 编译 grammar、`otool -l` 复核 rpath），但没跑 `brew test`。

> 构建耗时差异（12 min vs 48 min）属实：两次都是 `--no-cache-dir` + `--no-binary` 全量重建 Rust 扩展，
> 第二次 pydantic-core 走 `-C lto=fat` 单次编译就占了二十多分钟，属正常波动，与 opt-out 无关。

### 默认路径实测

```
xgrammar import OK -> .../site-packages/xgrammar/__init__.py       # exit 0
xgrammar 0.2.9 / apache-tvm-ffi 0.1.11 / torch 2.15.0
TokenizerInfo.from_huggingface: True
Grammar.from_json_schema(...) -> 序列化长度 1422                   # 原生绑定确实加载
```

post_install 的 dylib patch 生效（`install-default.log` 第 93–102 行）：

```
==> Patching xgrammar macOS arm64 wheel
==>   adding rpath -> .../site-packages/tvm_ffi/lib
==>   RECORD already lists the dylib
==>   verifying import xgrammar...
```

`otool -l libxgrammar_bindings.dylib` 复核：`LC_RPATH = site-packages/tvm_ffi/lib` ✅

### opt-out 路径实测

```
xgrammar absent: True
torch absent: True      tvm_ffi absent: True
omlx 0.8.6rc1           omlx --version -> 0.8.6rc1
brew test -> exit 0（omlx --version / omlx_web 模板 / spacy en_core_web_sm 三项通过）
```

## 必须修的问题

### P1 `tests/test_homebrew_formula.py` 与本分支公式不一致 —— CI 必红

`TestSharedPipFlags::test_audio_extra_is_the_only_mlx_audio_source` 断言（第 119 行）：

```python
assert '"audio,cluster,grammar" : "audio,cluster"' in formula
```

公式实际是反序三元式（第 122 行）：

```ruby
extras = build.without?("grammar") ? "audio,cluster" : "audio,cluster,grammar"
```

核对结果：`needle in formula` → **False**。

CI 证据：`.github/workflows/ci.yml:53` 直接 `python -m pytest -m "not slow and not integration"`，
该文件在收集范围内（无 marker），所以这条断言会让 PR 的 CI 失败。合并前需同步改断言（或让公式与断言同序）。

### P1 脚本里的验证一行命令会误报失败

```python
import xgrammar as xg; print('xgrammar OK', xg.__version__)
```

xgrammar 0.2.9 **没有** `__version__`（`hasattr` → False），import 成功后仍抛 `AttributeError` 退出 1。
应改为 `importlib.metadata.version('xgrammar')`。

### P2 新选项零文档

全仓库（README 五种语言 + docs/）只有 `Formula/omlx.rb` 出现 `without-grammar`；
README 的 Homebrew 段落只写了 `--with-custom-kernel`。用户无从知道能跳过 ~2 GB 的 torch。

### P2 `post_install` 已被 Homebrew 7 弃用

安装日志：`Warning: Calling 'post_install' is deprecated! Use 'post_install_steps' instead.`
未来版本移除后，macOS 27 的 xgrammar dylib patch 会在用户机器上静默失效 —— 建议本 PR 一并迁移。

### P3 patch 2（RECORD）在当前环境未被真正覆盖

`skip_clean "libexec"` 在 macOS 27 生效，Homebrew 没删 RECORD，所以走的是“已存在”分支。
这条分支只有在 macOS < 27 或不 skip_clean 的路径上才会真正执行。

## 环境差异（与脚本假设不同，非 PR 缺陷）

1. **Homebrew 7 不支持本地路径安装公式**
   `brew install --build-from-source ./Formula/omlx.rb` → `Error: Invalid tap name: './formula'`
   （`cli/named_args.rb:466 load_formula_or_cask` → `Utils.tap_from_full_name` → `Tap.fetch`）。
   验证时改用等价本地 tap：`brew tap-new komorebi/omlx-formula-test --no-git` + 同一份 `Formula/omlx.rb`，
   dry-run 显示 `Trusted formula`。**如果这是 brew 7 的回归，PR 里的“本地验证”步骤以后都需要改。**

2. **brew 7 卸载会连带删依赖**
   `brew uninstall --ignore-dependencies <tap>/omlx` 实际把 rust / python@3.11 / llvm / z3 / libgit2 / llhttp 一起卸了，
   第二次安装因此要把 llvm（1.9 GB）重新装回。

3. **镜像 API 触发 openssl@3 降级**
   安装时执行了 `Upgrading ... dependency: openssl@3 (3.6.3 -> 3.5.10)`；
   已把 `/opt/homebrew/opt/openssl@3` 手动指回 3.6.3，`python@3.14 ssl`、`ffmpeg`、`dotnet` 均复测正常。
   回滚命令（如需）：`brew link --overwrite openssl@4 && ln -sfn ../Cellar/openssl@3/3.6.3 /opt/homebrew/opt/openssl@3`

## 机器最终状态

- `omlx 0.8.6rc1` 已安装（**opt-out 路径**，无 xgrammar），未启用 `brew services`
- 新增依赖：llvm 23.1.7_1、rust 1.100.1、python@3.11、z3、libgit2、llhttp、pkgconf
- 升级：ca-certificates、openssl@4 4.1.0→4.1.1、xz、zstd；**brew 自身 7.0.16→7.0.20**
- 本地 tap `komorebi/omlx-formula-test`、源码 `/tmp/omlx-test` 保留以便复现
- 切回默认（含 xgrammar）：`brew reinstall --build-from-source komorebi/omlx-formula-test/omlx`

---

## 当前挂起（2026-12-08 16:48）

- PR [#6204](https://github.com/jundot/omlx/pull/6204) OPEN / MERGEABLE，head = `Komorebi-GZM:fix/xgrammar-dep`，3 个提交
  （`d4c9eea` formula + `78d3ccd` test 修复 + `6b47d4b` 文档）
- CI：**no checks reported** —— 首次贡献者工作流需维护者批准，至今未触发
- 上游 main 现状：已用 `--with-grammar`（opt-in，默认不装）；本 PR 是相反的 `--without-grammar`（默认装）
- 决定权交 jundot，三选一后 M2 再动：

| jundot 选择 | M2 上要跑的动作 | 备注 |
| --- | --- | --- |
| ① 默认装（PR 原样） | 已跑完：默认路径 + `--without-grammar` 双验证 | 本次结果即 Validation |
| ② 只改报错文案 | 触发 #6200 原报错，确认新文案 | ~2 分钟，不依赖 CI |
| ③ `brew info` 提示 | 看一遍 `brew info omlx` 输出 | ~1 分钟，不依赖 CI |

- 机器现状：`omlx 0.8.6rc1`（opt-out 安装，未启服务）；本地 tap `komorebi/omlx-formula-test` 与 `/tmp/omlx-test` 保留
