# 仓库角色与职责（谁做什么）

本文件用于明确本仓库的协作角色、职责范围与基本工作流，便于快速回答“谁做什么”。如需调整，请提交 Pull Request 更新本文件。

当前指派（请替换占位符为真实账号/团队）

- 仓库所有者（Owner）：@your-org/owners 或 @owner-handle
- 维护者（Maintainers）：@your-org/maintainers（可列多位）
- 审阅者（Reviewers）：@your-org/reviewers（可列多位）
- 发布负责人（Release Manager）：按版本轮值（例如：第 N 次发布由维护者轮值指定）
- 安全联系人（Security Contacts）：security@example.com（或团队别名）
- 文档负责人（Docs）：docs@example.com（或团队别名）

角色定义与职责

- 仓库所有者（Owner）
  - 拥有仓库最高权限，负责策略与方向性决策。
  - 管理团队成员与权限、分支保护、归档等。
  - 指定或调整维护者、发布负责人、安全联系人。

- 维护者（Maintainers）
  - 负责日常维护、路线规划与质量把控。
  - 审阅并合并 Pull Request，管理 Issue 与里程碑。
  - 协调发布与热修，推动规范落地。

- 审阅者（Reviewers）
  - 对提交的 Pull Request 进行代码审阅与质量把关。
  - 确保变更遵循编码规范、测试与安全要求。

- 提交者（Contributors）
  - 通过 Fork/分支提交变更，遵循贡献与提交规范。
  - 补充必要的文档、测试与变更说明。

- 发布负责人（Release Manager）
  - 牵头计划和执行版本发布，创建 Tag 与发布说明。
  - 与维护者一起评估回滚与修复策略。

- 安全联系人（Security Contacts）
  - 接收并响应安全漏洞披露。
  - 协调修复、发布安全公告与补丁版本。

- 文档负责人（Docs）
  - 维护文档结构、术语表与书写规范。
  - 保持 README、变更记录和使用指南的时效性。

基本工作流

- 分支策略（可按需调整）
  - 默认分支：main
  - 功能分支：feature/<topic>
  - 发布分支：release/<version>
  - 热修分支：hotfix/<topic>

- 提交流程
  - 从默认分支创建功能分支，完成开发与自测。
  - 提交 Pull Request，关联 Issue，附变更说明与测试结果。
  - 至少 1 名维护者或指定审阅者通过后合并（建议 Squash & Merge）。

- 发布流程
  - 发布负责人创建 Tag（vX.Y.Z），整理发布说明。
  - 如涉及重大变更，需提前在 Issue/讨论区公告并获得维护者共识。
  - 发现问题及时回滚或发布修复版本。

权限矩阵（概览）

- Owner：管理权限、保护规则、紧急处置、最终决策。
- Maintainer：审核合并、里程碑规划、发布与回滚建议。
- Reviewer：代码审阅与质量把控，无直接合并权限（可按需授予）。
- Contributor：提交 PR 与建议，无直接合并权限。

如何更新本文件

- 提交 PR 修改“当前指派”小节，@相关角色确认后合并。
- 角色大调整需由 Owner 或 Maintainer 确认并在 PR 中说明原因。
