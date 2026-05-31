# 生成 .vsix 安装包

本文说明如何在本仓库中编译扩展并打包为 VS Code 可安装的 `.vsix` 文件。

## 什么是 .vsix

`.vsix` 是 VS Code 扩展的安装包格式，本质上是一个 zip 归档，内含编译后的 `out/`、资源文件、`package.json` 以及本地化 manifest 等。用户可通过 **从 VSIX 安装…** 在本地安装，也可通过 [Visual Studio Marketplace](https://marketplace.visualstudio.com/) 发布（需另行配置发布凭据）。

## 前置条件

| 依赖 | 说明 |
|------|------|
| [Node.js](https://nodejs.org/) | 建议 LTS（项目 bundle 目标为 Node 20） |
| [pnpm](https://pnpm.io/) | 版本与 `package.json` 中 `packageManager` 一致（当前为 `pnpm@11.1.0`） |

首次克隆仓库后安装依赖：

```sh
pnpm install
```

打包工具 [@vscode/vsce](https://github.com/microsoft/vscode-vsce) 通过 `pnpm dlx` 按需下载，无需全局安装。

## 快速打包

在项目根目录执行：

```sh
pnpm run package
```

该命令会：

1. 调用 `@vscode/vsce package`；
2. 自动执行 `package.json` 中的 **`vscode:prepublish`** 脚本（清理 `out/` 并重新编译）；
3. 根据 `.vscodeignore` 排除开发文件后生成 `.vsix`。

因此**通常不必**再单独执行 `pnpm run vscode:prepublish`。若你只想验证编译、暂不打包，可单独运行：

```sh
pnpm run vscode:prepublish
# 或等价于：pnpm run compile
```

## 输出文件

生成的文件名形如：

```text
wch-vscode-<version>.vsix
```

其中 `<version>` 来自 `package.json` 的 `version` 字段（例如当前为 `0.0.4` 时，输出为 `wch-vscode-0.0.4.vsix`）。文件位于**仓库根目录**。

`.vsix` 已列入 `.gitignore`，不会误提交到 Git。

## 发布前检查清单

1. **版本号**：在 `package.json` 中递增 `version`，并视需要更新 `CHANGELOG.md`。
2. **编译与检查**（推荐在打包前执行）：
   ```sh
   pnpm run compile
   pnpm run lint
   pnpm test
   ```
3. **打包**：
   ```sh
   pnpm run package
   ```
4. **本地试装**：安装生成的 `.vsix`，在带有 MRS2 工程的工作区中验证侧边栏、编译、下载、调试等关键路径。

## 本地安装 .vsix

### 在 Cursor 中安装（推荐）

本扩展未上架 Cursor 扩展市场，请使用打包得到的 `.vsix` 侧载安装。Cursor **无法**使用 Microsoft 的 C/C++ 扩展，但安装本扩展后，WCH 工程的编译、下载、调试等功能可正常使用。

1. 打开 **Cursor**。
2. 按 `Ctrl+Shift+P`（macOS 为 `Cmd+Shift+P`）打开命令面板。
3. 输入并选择：**Extensions: Install from VSIX…**（中文界面可能显示为 **从 VSIX 安装…**）。
4. 在文件选择对话框中选中 `wch-vscode-<version>.vsix`（通常在仓库根目录，例如 `wch-vscode-0.0.4.vsix`）。
5. 按提示完成安装，必要时 **重新加载窗口**（命令面板：**Developer: Reload Window**）。
6. 打开包含 MRS2 工程的工作区，在设置中配置 `wchVscode.mounRiverStudioPath`（指向 MounRiver Studio 2 安装目录）。

升级版本时，可先卸载旧版扩展，再重复上述步骤安装新的 `.vsix`；或在 `package.json` 中提高 `version` 后重新 `pnpm run package`，避免与已安装版本冲突。

### 在 VS Code 中安装

**命令面板（与 Cursor 相同）：**

1. 按 `Ctrl+Shift+P`（macOS 为 `Cmd+Shift+P`）。
2. 选择 **Extensions: Install from VSIX…** / **从 VSIX 安装…**。
3. 选择 `wch-vscode-<version>.vsix`。

**扩展视图：**

1. 打开扩展视图（`Ctrl+Shift+X` / `Cmd+Shift+X`）。
2. 扩展视图右上角 **⋯** → **从 VSIX 安装…**（Install from VSIX…）。
3. 选择 `.vsix` 文件。

### 命令行安装（可选）

将 `<path-to-vsix>` 替换为实际路径。

VS Code：

```sh
code --install-extension <path-to-vsix>
```

Cursor：

```sh
cursor --install-extension <path-to-vsix>
```

## 打包时包含哪些文件

`vsce` 会打包仓库中的文件，并减去 `.vscodeignore` 中列出的路径。本仓库主要排除：

- 源码 `src/`、TypeScript 配置、测试与 ESLint 配置；
- 源码映射 `**/*.map`；
- 开发目录（`.git/`、`.vscode/`、`.vscode-test/` 等）；
- 锁文件 `pnpm-lock.yaml`（发布包内不携带）。

运行时扩展入口为 `package.json` 中的 `"main": "./out/extension.js"`，调试适配器为 `./out/debug/wchRiscvDebugAdapter.js`，因此**必须先成功执行编译**，`out/` 中才会有可运行产物。

`package.json` 中配置了：

```json
"vsce": {
  "dependencies": false,
  "yarn": false
}
```

且 `package` 脚本使用 `--no-dependencies`，表示不把 `node_modules` 打进 VSIX；运行时依赖由扩展安装环境提供（`@vscode/debugadapter` 等已 bundle 进 `out/` 或通过 `external:vscode` 处理）。

## 与 Marketplace 发布的关系

本地 `.vsix` 仅用于侧载或内部分发。若要发布到 Marketplace，除版本与 CHANGELOG 外，还需要：

- 在 [Azure DevOps](https://dev.azure.com/) 创建 Personal Access Token（Publishing scope）；
- 使用发布者 ID `winerealms`（见 `package.json` 的 `publisher`）登录 `vsce`。

仓库提供的发布命令（需已配置凭据）：

```sh
pnpm run publish
```

该命令同样会先执行 `vscode:prepublish`，再调用 `vsce publish`。发布流程、令牌与权限说明以 [vsce 官方文档](https://github.com/microsoft/vscode-vsce#publishing-extensions) 为准。

## 常见问题

### `pnpm run package` 报错：找不到 `out/extension.js`

说明 `vscode:prepublish` / 编译未成功。先执行：

```sh
pnpm run compile
```

根据终端中的 TypeScript 或 esbuild 错误修复后再打包。

### 能否用 npm 或 yarn？

项目约定使用 **pnpm**（`packageManager` 与 `pnpm-lock.yaml`）。请使用 `pnpm install` 与 `pnpm run package`，避免混用 `package-lock.json` 导致依赖不一致。

### 打包很慢或每次下载 vsce

`pnpm dlx @vscode/vsce` 会拉取临时包。若需频繁打包，可在本机全局或项目 devDependency 安装 `@vscode/vsce`，并把 `package` 脚本改为直接调用 `vsce`（需自行维护，当前仓库以 `dlx` 为准）。

### C/C++ 扩展与代码提示

本扩展**不强制**安装 [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)（`ms-vscode.cpptools`）。激活时会尝试生成 `.vscode/c_cpp_properties.json`；若已安装 C/C++ 扩展，该文件用于 IntelliSense。未安装时，编译、下载、调试等 WCH 功能仍可正常使用。

## 相关脚本一览

| 脚本 | 作用 |
|------|------|
| `pnpm run clean` | 删除 `out/` |
| `pnpm run compile` | 类型检查 + esbuild 打包到 `out/` |
| `pnpm run vscode:prepublish` | `clean` + `compile`（vsce 打包/发布前自动调用） |
| `pnpm run package` | 生成 `.vsix` |
| `pnpm run publish` | 发布到 Marketplace（需凭据） |
