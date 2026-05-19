# 2faauth 实现计划

目标：在 `2faauth` 插件中提供仅私聊可用的 TOTP 管理与生成功能，并支持条目保存、直接查询、导出和清理。

当前状态：

- 已实现 `lb2fa` 命令基础能力：`!lb2fa` 显示所有认证器验证码和倒计时，`!lb2fa <name>` 直接查询单个条目，以及 `status`、`add`、`remove`、`list`、`export`、`clear`、`reset`、`help`。
- `enable` / `disable` 不再作为用户聊天命令展示或使用，改由 WebUI 插件配置 `enabled` 控制。
- 已新增 WebUI 配置 `allowed_user_ids`，用于指定允许使用 2FA 的私聊用户 ID；留空时允许所有私聊用户。
- 已支持通过 `pyotp` 生成 TOTP。
- 用户侧命令已固定使用默认 TOTP 参数：6 位验证码、30 秒周期，不再暴露位数和周期参数。
- WebUI 启用后，第一次授权私聊使用会自动生成 Fernet 用户密钥，并派生用户唯一标识。
- 新增条目只保存 `type` 和 `secret`；导出 JSON 也只暴露 `type` 和 `secret`。
- 条目名已增加保留关键字校验，禁止使用 `add`、`remove`、`list`、`status`、`export`、`clear`、`reset`、`help`、`cleanup`、`purge` 等命令名或别名。
- 保存条目时优先使用自动生成的用户密钥加密；旧配置项 `encryption_key` / `enc_key` 仍作为 fallback 解密旧数据。
- `clear` 会删除条目，但保留用户密钥和用户唯一标识；启用状态仍由 WebUI 配置决定。
- `reset` / `cleanup` / `purge` 会彻底删除条目、用户密钥和用户唯一标识，便于重新验证首次初始化流程。
- 已更新中文说明与英文 `README.md`。

后续任务：

1. 补充自动化测试：模拟 `ExecuteContext` 调用，覆盖 WebUI 启用状态、允许用户校验、首次密钥生成、添加、全部验证码显示、直接查询、导出、清理、重置、私聊限制和错误参数。
2. 验证插件加载链路：确认 `manifest.yaml`、`main.py`、命令 YAML 与 LangBot 运行环境中的加载行为一致。
3. 导入支持（可选）：支持从导出的 JSON 批量恢复条目。
4. WebUI/二维码支持（可选）：显示条目、生成 `otpauth://` URL 或二维码。
5. 权限与审计（可选）：添加访问控制和操作日志。

里程碑：

- M1：完成当前命令功能、默认参数收敛、WebUI 启用控制、允许私聊用户配置、首次密钥生成、README 更新。
- M2：补齐基础自动化测试与加载链路验证。
- M3：实现导入、WebUI 展示与二维码支持。
