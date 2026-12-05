# muniment-releases

Alcove 投标插件 `@precinct/muniment` 的发布包。源码在私有仓库 precinct-muniment；这里只放构建工作流和 Release。

每个 Release 有两个文件：未签名的 `precinct-muniment-<版本>.tgz` 和 `SHA256SUMS`。`SHA256SUMS` 带 GitHub 的构建证明（attestation），证明它出自本仓库 `main` 上的 `.github/workflows/release.yml`。Release 说明里写着对应的源码 tag 和提交。

Alcove 用户不用从这里下载：Dovetail 核对构建证明之后签名，再上架 Alcove 插件市场，在 Alcove 的插件页安装即可。安装前要先装 `@precinct/quire`（>=0.3.0），要求 Alcove >=0.1.7。

`release.yml` 每半小时检查一次源码 `main` 上有没有还没发布的 `v<版本>` tag。有的话，它会构建插件、跑一遍 Index 端到端验收、打包并发布。
