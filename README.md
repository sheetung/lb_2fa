# 2faauth

2faauth adds private-chat TOTP management for LangBot. It can generate one-time passwords from a secret directly, save named TOTP entries, trigger saved entries, and export or clear the stored data.

All commands are intended for private chat only.

## First Enable

Run `!lb2fa enable` before saving entries. On first enable, the plugin automatically creates a random Fernet user key and a derived user ID.

The first-enable reply includes:

- `user_id`: the unique user identifier derived from the key.
- `key`: the encryption/decryption key used for saved 2FA entries.

Save this key somewhere safe. It is shown when first generated and is not shown again by normal status checks. If you run `!lb2fa add` before `!lb2fa enable`, the plugin also initializes the key before saving the entry so new entries are not stored as plaintext.

## Commands

- `!lb2fa <secret>`: Generate a temporary TOTP code with the default 6-digit, 30-second settings.
  - Example: `!lb2fa JBSWY3DPEHPK3PXP`
- `!lb2fa enable`: Enable 2FA. The first enable creates the user key and user ID.
- `!lb2fa disable`: Disable the 2FA flag while keeping the user key and saved entries.
- `!lb2fa status`: Show the 2FA flag state and user ID. It does not print the encryption key.
- `!lb2fa add <name> <secret>`: Add or update a named TOTP entry with the default 6-digit, 30-second settings.
  - Example: `!lb2fa add gmail JBSWY3DPEHPK3PXP`
- `!lb2fa remove <name>`: Remove a saved entry.
- `!lb2fa list`: List saved entries and their types.
- `!lb2fa trigger <name>`: Generate the current one-time password for a saved entry and show the remaining seconds.
- `!lb2fa export`: Export all saved entries as structured JSON containing `type` and `secret`.
- `!lb2fa clear`: Remove all entries and disable the 2FA flag. The user key and user ID are kept.
- `!lb2fa reset`: Fully remove entries, the 2FA flag, the user key, and the user ID. Aliases: `cleanup`, `purge`. The next `!lb2fa enable` creates a new key.

## Security Notes

Saved entries are encrypted with the automatically generated Fernet user key after the key is initialized. The key is stored in plugin storage so the plugin can decrypt entries later, and the first generated copy is returned to the user for safekeeping.

For compatibility with older data, `encryption_key` or `enc_key` from plugin configuration is still accepted as a fallback decryption key. New saves prefer the automatically generated user key once it exists.

Example exported JSON:

```json
{
  "gmail": {
    "type": "totp",
    "secret": "JBSWY3DPEHPK3PXP"
  }
}
```

## Dependencies

The plugin requires `pyotp` and `cryptography`. They are already listed in `requirements.txt`.

## Notes

`trigger` currently returns the TOTP code as plain text in private chat. QR code support, `otpauth://` URL generation, WebUI management, and import workflows can be added later.
