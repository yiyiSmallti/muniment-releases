# muniment-releases

Alcove 投标插件 `@precinct/muniment` 的发布包。源码在私有仓库 precinct-muniment；这里只放构建工作流和 Release。

每个 Release 有两个文件：未签名的 `precinct-muniment-<版本>.tgz` 和 `SHA256SUMS`。`SHA256SUMS` 带 GitHub 的构建证明（attestation），证明它出自本仓库 `main` 上的 `.github/workflows/release.yml`。Release 说明里写着对应的源码 tag 和提交。

Alcove 用户不用从这里下载：Dovetail 核对构建证明之后签名，再上架 Alcove 插件市场，在 Alcove 的插件页安装即可。安装前要先装 `@precinct/quire`（>=0.3.0），要求 Alcove >=0.1.7。

发版时先在源码 `main` 上推 `v<版本>` tag，再手动运行本仓库的 `release.yml` 并填上这个 tag。它会核对 tag 在 `main` 上，然后构建插件、跑 Index 端到端验收（含配套 Quire 的两步检查），打包发布。不填 tag 时只检查 `main`，不发布。
