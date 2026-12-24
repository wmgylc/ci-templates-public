# ci-templates-public

`wmgylc` 公开仓库复用的统一 GitHub Actions 门禁工作流。

本仓库由私有控制仓库自动镜像，仅包含自包含的可复用工作流；请通过调用方仓库的 `@v1` 引用，不要直接修改本仓库文件。

- `pr-gate.yml`：统一 PR 质量门禁（diff 限制、确定性测试、日志契约探针、代码审查与自动合并）
- `deploy-trigger.yml`：`main` 合并后的统一部署触发
