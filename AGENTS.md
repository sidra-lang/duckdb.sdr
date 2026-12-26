# AGENTS.md — Maintenance & PR Rules (`duckdb.sdr`)

Native DuckDB 2.x bindings and composable Query DSL (`duckdb.duckdb`, `duckdb.dsl`) for Sidra.

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)`.

1. **Never edit or commit directly on `main` in `~/code/duckdb.sdr`**:
   - Keep `~/code/duckdb.sdr` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/duckdb.sdr worktree add -b <type>/<topic> <workspace>/duckdb-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after `Test (linux-x86_64)` passes.
   - Do not self-merge breaking public API changes without user review.

## Engineering Rules & Verification

- Keep platform-specific DuckDB header/library search paths inside `[[target.native.when]]` (`os = "macos"` and `os = "linux"`) in `sidra.toml`.
- Note that `sidra-lang/tabular.sdr` pins `duckdb.sdr` by commit + `sha256` in `sidra.lock`; bump `version` in `sidra.toml` when publishing new features intended for downstream MVS upgrades.
- Verify locally before opening a PR:
  ```sh
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
  ```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
