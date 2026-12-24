# 开发入口 / Development

[简体中文](#简体中文) · [English](#english) · [首页 / Home](Home)

## 简体中文

### 从源码运行

先安装 Rust、Git LFS 和所在平台的构建依赖。完整命令以仓库内的[贡献指南](https://github.com/Idea2Crate/Snip2Pin/blob/main/CONTRIBUTING.md#本地构建)为准；macOS 打包需要完整 Xcode 和 `ibtool`。

```sh
git clone https://github.com/Idea2Crate/Snip2Pin.git
cd Snip2Pin
git lfs install --local
git lfs pull
cargo xtask check
cargo run --locked
```

开发工具链由 `rust-toolchain.toml` 固定。`cargo run --locked -- --demo` 使用生成图片，不读取真实桌面；WASM 沙箱与原生版共用 Rust 界面和交互规则。

### 贡献与打包

| 内容 | 维护位置 |
| --- | --- |
| 构建依赖、pre-commit、贡献步骤 | [CONTRIBUTING.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/CONTRIBUTING.md) |
| 产品范围、代码结构与实现约束 | [AGENTS.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/AGENTS.md) |
| CI、原生验收、打包、签名与手动发版 | [docs/workflow.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/docs/workflow.md) |
| 项目许可 | [LICENSE](https://github.com/Idea2Crate/Snip2Pin/blob/main/LICENSE) |
| 第三方许可来源与补充说明 | [packaging/licenses](https://github.com/Idea2Crate/Snip2Pin/tree/main/packaging/licenses) |

实现和维护规范以仓库文件为准，Wiki 提供入口，避免复制一套容易过期的流程。提交和 PR 标题使用 Conventional Commits；涉及原生窗口、权限和安装时，须区分自动检查与真实交互验收，尚未验收的修复保持 Draft。

合并和版本号修改不会自动发版。发行通过独立手动流程进行，候选包、测试包和公开 Release 分开管理。项目使用 MIT，分发时保留项目许可与第三方声明。

## English

### Run from source

Install Rust, Git LFS and your platform's native build dependencies. Follow [Contributing](https://github.com/Idea2Crate/Snip2Pin/blob/main/CONTRIBUTING.md#本地构建) for the maintained setup commands. macOS packaging requires full Xcode and `ibtool`.

```sh
git clone https://github.com/Idea2Crate/Snip2Pin.git
cd Snip2Pin
git lfs install --local
git lfs pull
cargo xtask check
cargo run --locked
```

`rust-toolchain.toml` pins the development toolchain. `cargo run --locked -- --demo` uses generated images without reading the desktop. The WASM sandbox shares the native app's Rust UI and interaction rules.

### Contribute and package

| Topic | Maintained source |
| --- | --- |
| Build dependencies, pre-commit and contributions | [CONTRIBUTING.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/CONTRIBUTING.md) |
| Product scope, module structure and implementation rules | [AGENTS.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/AGENTS.md) |
| CI, native acceptance, packaging, signing and manual releases | [docs/workflow.md](https://github.com/Idea2Crate/Snip2Pin/blob/main/docs/workflow.md) |
| Project license | [LICENSE](https://github.com/Idea2Crate/Snip2Pin/blob/main/LICENSE) |
| Third-party attribution sources | [packaging/licenses](https://github.com/Idea2Crate/Snip2Pin/tree/main/packaging/licenses) |

Repository files remain the source of truth for development rules; the Wiki links to them without maintaining a second copy. Commits and PR titles use Conventional Commits. Distinguish automated checks from native interaction acceptance, and keep unverified fixes in draft PRs.

Merging or changing a version does not publish a release. Publication uses a separate manual workflow, with test artifacts, candidates and public Releases kept distinct. The project uses MIT; distributions preserve the project license and third-party notices.
