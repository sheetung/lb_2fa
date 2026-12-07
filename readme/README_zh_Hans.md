# 2faauth

本插件提供通过命令管理和触发 TOTP（基于时间的一次性密码）的能力。所有命令仅在私聊中可用。启用/禁用不再通过用户聊天命令操作，而是在插件 WebUI 配置端控制。

## 源码调试

在插件目录执行以下命令，并参照 `.env.example` 在 `.env` 中配置调试连接。

```bash
uv venv .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/lbp run
```

## WebUI 配置

- `enabled`：是否启用 2faauth。
- `allowed_user_ids` 是共享 2FA 验证库的私聊白名单。配置前可私聊发送 `/lb2fa id` 查询自己的用户 ID。多个可信 ID 可用逗号、空格、分号或换行分隔。

开启 `enabled` 后，第一次授权私聊使用会自动随机生成 Fernet 用户密钥，并派生一个用户唯一标识。

首次初始化回复中会包含：

- `用户唯一标识`：由密钥派生，用于标识当前 2FA 用户。
- `加解密密钥`：用于已保存 2FA 条目的加密和解密。

请立即保存这个密钥。正常的 `status` 不会再次展示密钥。

## 主要命令

- `/lb2fa`：显示所有已保存认证器名称、当前 TOTP 验证码和倒计时。
- `/lb2fa <name>`：直接查询指定保存条目的当前 TOTP 验证码。
	- 示例：`/lb2fa gmail`
- `/lb2fa id`：查看当前私聊用户 ID。配置白名单或开启 2FA 功能前也可使用。
- `/lb2fa status`：查看 WebUI 启用状态、当前私聊用户 ID、白名单状态和用户唯一标识。
- `/lb2fa add <name> <secret>`：添加或更新一个默认 6 位、30 秒周期的 TOTP 条目。条目名不能使用 `id`、`add`、`remove`、`list`、`status`、`export`、`clear`、`reset`、`help`、`cleanup`、`purge` 等保留命令关键字。
	- 示例：`/lb2fa add gmail JBSWY3DPEHPK3PXP`
- `/lb2fa remove <name>`：删除指定条目。
- `/lb2fa list`：列出已保存的条目及其类型。
- `/lb2fa export <解密密钥>`：使用保存条目时的密钥解密，成功后返回原始 JSON。旧版明文数据需要先重新加密保存才能导出。
- `/lb2fa clear`：清除所有保存条目；用户密钥和唯一标识会保留，启用状态仍由 WebUI 配置决定。
- `/lb2fa reset`：彻底清理条目、用户密钥和唯一标识；别名：`cleanup`、`purge`。启用状态仍由 WebUI 配置决定。
- `/lb2fa help`：显示命令帮助。

## 安全提示

初始化用户密钥后，已保存条目会使用自动生成的 Fernet 密钥加密保存。插件会在插件存储中保存该密钥，以便后续解密；首次生成时也会把密钥返回给用户自行保存。

为了兼容旧数据，插件配置中的 `encryption_key` 或 `enc_key` 仍可作为旧条目的 fallback 解密密钥。一旦自动生成的用户密钥存在，新的保存会优先使用该用户密钥加密。

导出的 JSON 示例：

```json
{
	"gmail": {
		"type": "totp",
		"secret": "JBSWY3DPEHPK3PXP"
	}
}
```

## 问题反馈及功能开发

[![QQ群](https://img.shields.io/badge/QQ群-965312424-green)](https://qm.qq.com/cgi-bin/qm/qr?k=en97YqjfYaLpebd9Nn8gbSvxVrGdIXy2&jump_from=webapi&authKey=41BmkEjbGeJ81jJNdv7Bf5EDlmW8EHZeH7/nktkXYdLGpZ3ISOS7Ur4MKWXC7xIx)
