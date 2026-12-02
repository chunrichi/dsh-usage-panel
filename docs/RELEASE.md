# 发布与更新

目标：使用者从 npm 安装一次之后，作者发布新版本即可在 DSH 插件页点**更新**完成升级。

## 一键更新成立的前提

DSH 只对同时满足下列条件的第三方 bundle 显示**版本**区块与**更新**按钮（`update: 'registry'`）：

1. 安装时以 registry spec 保存，且依赖名就是包自己的名字（`@chunrichi/dsh-usage-panel@^1.5.0`）。`npm:` 别名、`link:`、tarball、未固定完整 commit 的 git 安装都不算。
2. 包清单声明 semver `version` 和 `dsh.bundle.patch`（本包均有）。
3. 新版本的 `engines.dsh`（若声明）或 `@deepseek-ai/dsh*` peer 依赖接受当前运行的 DSH。本包没有声明 `engines.dsh`，因此不限制宿主版本。
4. registry 上存在比已安装版本更高的版本；检查默认取最新 20 个，且只列比已安装新的版本。

## 一次性准备

- npm 账号需拥有 `@chunrichi` scope 的发布权限（本仓库作者账号为 `chunrichi`）。
- 在 npm 创建 Granular Access Token（Read and write，限定 `@chunrichi` scope 与 `dsh-usage-panel` 包），保存为 GitHub 仓库 secret `NPM_TOKEN`。
- 可选：改用 npm Trusted Publishing，在 npm 包设置里绑定本仓库与 `.github/workflows/publish.yml`，然后删掉 workflow 里的 `NODE_AUTH_TOKEN`。首次发布前还没有包，因此通常先用 token 发第一版。

本包无构建步骤、无运行时依赖，发布的就是仓库里的 `index.js` / `client.js` / patch / locale / 图标；`files` 同时带上 `README.md` 里的截图，插件详情页才能显示图片。

本机 npm 配置可能指向 `registry.npmmirror.com`（只读镜像，不能发布），因此 `package.json` 的 `publishConfig.registry` 固定为 npm 官方源，CI 也用官方源；手动发布时若仍报 `E403`，显式加 `--registry https://registry.npmjs.org`。`npm whoami` 显示未登录时，先 `npm login`（或 `npm config set //registry.npmjs.org/:_authToken=...`）。

## 首次发布

```bash
npm run check            # node --check index.js && node --check client.js
npm pack --dry-run       # 确认 tarball 内容
git tag v1.5.0
git push origin v1.5.0   # 触发 .github/workflows/publish.yml
```

CI 会校验 tag 与 `package.json` 版本一致，然后执行 `npm publish --access public --provenance`。也可以在本地手动发布（需要 `npm login` 与 2FA）：

```bash
npm publish --access public
```

## 之后每次更新

1. 修改代码与文档，必要时补充 `CHANGELOG.md`。
2. 提升 `package.json` 的 `version`（semver），提交。
3. 打 tag 并推送：`git tag v1.6.0 && git push origin v1.6.0`。
4. 确认发布成功：`npm view @chunrichi/dsh-usage-panel version`。
5. 使用者在**插件 → 已安装插件 → 本插件 → 版本**里点**重新检查**，出现**可更新**后点**更新**。

更新由 DSH 的 `updateBundle` 执行：校验目标版本 → 卸载旧版本 → 安装 `@chunrichi/dsh-usage-panel@x.y.z`（带 `expected` 校验，装错包/版本会撤销）→ 重新组合。启用 HMR 时立即生效；未启用时提示重启。失败会清理目标版本并重装旧版本（结果报 `restore`），删除后安装失败则保持未安装。

## 回滚与弃用

- `npm deprecate @chunrichi/dsh-usage-panel@x.y.z "原因"`：让版本列表显示弃用说明，不删除已安装副本。
- 发布修复版本（patch）是首选回滚方式；npm 发布 72 小时后一般不能 unpublish。
- 插件页的「更新」只接受更高版本；要降级需先卸载，再安装指定版本。

## 本地开发与验证

- 开发时仍用 `link:` 安装（见根 README「方式三」），它**没有**版本区块。
- 想验证「安装 → 更新」全链路，需要在另一个 profile 或另一台机器上用 npm 包名安装，并发布一个更高版本；也可以在发布前用 `npm pack` 检查 tarball，再在测试 profile 中安装 tarball（tarball 安装本身没有更新按钮）。
- 更新检查会询问 registry 计划：调用方指定的 registry → 本进程上次安装该包用的 registry → 配置的 registry → `fallbackRegistries`（默认 npmmirror）。只发布到 npm 官方源时，国内镜像同步可能有延迟，用户重试即可。
