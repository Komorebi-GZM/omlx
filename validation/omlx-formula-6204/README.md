# Homebrew validation evidence — formula xgrammar opt-out (#6200 / #6204)

这个分支只放验证证据，不改代码。PR 本身见
[jundot/omlx#6204](https://github.com/jundot/omlx/pull/6204)（head `Komorebi-GZM:fix/xgrammar-dep`）。

## 内容

| 文件 | 说明 |
| --- | --- |
| `validation.md` | 结论、证据、缺陷清单、机器状态变更、当前挂起方向 |
| `env.txt` | 测试机环境（M2 / macOS 27.2.1 / Homebrew 7.0.16→7.0.20 / Xcode 27.2） |
| `install-default.log` | 默认路径（含 xgrammar）brew 日志，含 dylib patch 输出 |
| `install-optout.log` | `--without-grammar` 路径 brew 日志 |
| `verify.txt` | 两条路径的导入验证原始输出 |
| `state-after.txt` | 安装后相关包版本与 keg 体积 |

## 复现（本机已清理，按需重建）

Homebrew 7 已不接受本地 `.rb` 路径安装（`Invalid tap name`），用本地 tap 等价：

```bash
git clone -b fix/xgrammar-dep --depth 1 https://gh-proxy.com/https://github.com/Komorebi-GZM/omlx /tmp/omlx-test
cd /tmp/omlx-test
brew tap-new komorebi/omlx-formula-test --no-git
TAP="$(brew --repository)/Library/Taps/komorebi/homebrew-omlx-formula-test"
mkdir -p "$TAP/Formula" && cp Formula/omlx.rb "$TAP/Formula/"

# 默认路径（约 2.6 GB / 12–48 分钟）
brew install --build-from-source komorebi/omlx-formula-test/omlx
/opt/homebrew/opt/omlx/libexec/bin/python -c \
  "import xgrammar; import importlib.metadata as m; print('xgrammar OK', m.version('xgrammar'))"

# opt-out 路径
brew uninstall --ignore-dependencies komorebi/omlx-formula-test/omlx
brew install --build-from-source komorebi/omlx-formula-test/omlx --without-grammar
/opt/homebrew/opt/omlx/libexec/bin/python -c \
  "import importlib.util as u; print('xgrammar absent:', u.find_spec('xgrammar') is None)"
```

注意：`xgrammar 0.2.9` **没有** `__version__`，别用 `xg.__version__` 判断安装是否成功。
