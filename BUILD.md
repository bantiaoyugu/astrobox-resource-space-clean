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
