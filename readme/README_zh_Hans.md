# 2faauth

本插件提供通过命令管理和触发 TOTP（基于时间的一次性密码）的能力。所有命令仅在私聊中可用。

## 首次启用

建议先执行 `!lb2fa enable`。第一次启用时，插件会自动随机生成一个 Fernet 用户密钥，并派生一个用户唯一标识。

首次启用回复中会包含：

- `用户唯一标识`：由密钥派生，用于标识当前 2FA 用户。
- `加解密密钥`：用于已保存 2FA 条目的加密和解密。

请立即保存这个密钥。正常的 `status` 不会再次展示密钥。如果你在 `enable` 前直接执行 `!lb2fa add`，插件也会先初始化密钥再保存条目，避免新条目明文落盘。

## 主要命令

- `!lb2fa <secret>`：直接生成临时 TOTP 验证码，默认 6 位、30 秒周期。
	- 示例：`!lb2fa JBSWY3DPEHPK3PXP`
- `!lb2fa enable`：启用 2FA；首次启用会生成用户密钥和用户唯一标识。
- `!lb2fa disable`：禁用 2FA 标记，但保留用户密钥和已保存条目。
- `!lb2fa status`：查看 2FA 当前状态和用户唯一标识，不展示加解密密钥。
- `!lb2fa add <name> <secret>`：添加或更新一个默认 6 位、30 秒周期的 TOTP 条目。
	- 示例：`!lb2fa add gmail JBSWY3DPEHPK3PXP`
- `!lb2fa remove <name>`：删除指定条目。
- `!lb2fa list`：列出已保存的条目及其类型。
- `!lb2fa trigger <name>`：生成并返回指定 TOTP 条目的当前一次性密码（并显示剩余秒数）。
- `!lb2fa export`：导出所有条目为结构化 JSON（包含 `type`, `secret`）。
- `!lb2fa clear`：清除所有条目并禁用 2FA；用户密钥和唯一标识会保留。
- `!lb2fa reset`：彻底清理条目、启用状态、用户密钥和唯一标识；别名：`cleanup`、`purge`。下次 `!lb2fa enable` 会重新生成密钥。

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

依赖：在插件环境中需要安装 `pyotp` 和 `cryptography`。请在 `requirements.txt` 中包含它们（已经添加）。

扩展说明：

- 当前 `trigger` 命令仅在私聊返回 TOTP 密码字符串；如需集成二维码、otpauth URL 或自动注入到某个认证流程，可进一步扩展实现。
