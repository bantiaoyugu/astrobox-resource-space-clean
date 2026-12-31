# 空间清理（space_clean）v1.0.4 构建与审核复现说明

## 工具链与依赖
- Canopus CLI：`0.2.1`（`canopus --version` 核对）
- Canopus 官方 SDK（含 `targets/` 固件 target pack、`sdk/rust/canopus-abi` 与 `canopus-runtime` crate）
- Rust toolchain：`stable`，已安装 `rustup target add thumbv8m.main-none-eabi`；工具链自带 `ld.lld`
- Python 3 + Pillow（仅用于生成启动器图标 blob）

## 目录准备
将官方 Canopus SDK 检出到任意目录，令环境变量 `CANOPUS_ROOT=<SDK 根目录>`，仓库内 `Cargo.toml` 默认以相对/绝对 path 引用 `canopus-abi` 与 `canopus-runtime`，复现前将 `Cargo.toml` 两处 path 依赖的父目录指向该 SDK 的 `sdk/rust/`。

## 构建命令
在解压后的工程根目录（含 `Canopus.toml`）执行：
```bash
export CANOPUS_ROOT=/path/to/canopus
./scripts/build.sh
```
该脚本依次执行：
1. `python3 tools/make_icon.py` 生成 64×64 v9 图标，并由 v9 生成 v8 / v8-RGB565 图标；
2. `cargo test --offline` 运行清理逻辑单元测试；
3. `canopus build` 对 `Canopus.toml` `targets.include` 中全部 13 个固件 target 分别 release 编译并通过官方 ELF verifier；
4. `canopus package` 与 `canopus package verify dist/space_clean-1.0.4.canopus` 打包并验包，输出含 13 个 target 产物的 `space_clean-1.0.4.canopus`（`version = 1.0.4`, `version_code = 5`）。

## 关于离线 C 构造器 shim（tools/cc-shim.sh）
构建环境无 clang 时，`scripts/build.sh` 将 `CC` 指向 `tools/cc-shim.sh`：
- 对 11 个自定义 loader 目标（走 `ctx->services->module_register`），复用官方 `canopus_ctor.c` 预编译对象 `tools/canopus_ctor_179.o`（仅重定位到模块自身 descriptor/stop 符号，无固件绝对地址，各 target 通用）；
- 对 2 个 stock-modlib 目标（Band 10 Pro `3.101.036` / `3.101.043`），返回空 ARM 对象 `tools/empty_arm.o`，其注册改由 Rust `build.rs` + `src/lib.rs` 内按目标编译期嵌入官方参数的身份守卫 + CMR1 `/dev/canopus` 40 字节帧构造器（写入 `.init_array`，析构写入 `.fini_array`）完成。
若审核环境装有 clang 而直接编译官方 `sdk/rust/c_shim/canopus_ctor.c`，两条路径生成的入口语义完全等价。

## 官方商店上架包的分组打包（重要）
官方商店映射 6 个机型（`xmb9p`、`xmb10`、`xmb10nfc`、`xmb10p`、`xmb11`、`xmb11nfc`），为保证每个下载条目的 `canopus.targets` 与其包内 `manifest.json` 的 targets 完全一致，商店包按机型族拆分为 4 个独立 `.canopus`：

1. 先执行上面的 `./scripts/build.sh`（构建并验证全部 13 个 target 到 `build/<target_id>/`）。
2. 再执行 `./tools/package_store_groups.sh`：脚本将上述 6 机型对应的 11 个 target 产物复制到 4 个独立临时暂存目录（仅改写各临时目录副本 `Canopus.toml` 的 `targets.include`），分别调用官方 `canopus package` 与 `canopus package verify`，输出到 `dist/store/`：
   - `space_clean-1.0.4-band9pro.canopus`（1 target：`xiaomi-band-9-pro-3.1.190`）→ `xmb9p`
   - `space_clean-1.0.4-band10.canopus`（2 targets：`3.1.28`/`3.1.33`）→ `xmb10`、`xmb10nfc`
   - `space_clean-1.0.4-band10pro.canopus`（2 targets：`3.101.036`/`3.101.043`）→ `xmb10p`
   - `space_clean-1.0.4-band11.canopus`（6 targets：`4.100.139/155/179/188/211/230`）→ `xmb11`、`xmb11nfc`
