# Franklin T10 (RT410) - SIM unlock notes

Brief notes on freeing a **Franklin T10** hotspot (`RT410`, firmware `RT41021.FR.2669`)
from its carrier SIM lock. Everything was done locally against the device
(`192.168.0.1`) - no carrier or manufacturer contact, no paid service.

> For devices you own. Unlocking changes modem state; do it at your own risk.

## Network service ("No Service") - band compatibility

After unlocking, a UAE `du` SIM showed **No Service**. This is a hardware band
limitation, not a lock problem:

Supported bands of the RT410 (FCC ID `XHG-RT410`, fccid.io filing):

- LTE: B2, B4, B5, B12, B25, B26, B41, B66, B71
- WCDMA: B2, B4, B5

Typical UAE networks:

- du / Etisalat LTE: B1, B3, B7, B20 - 3G: B1, B8

No overlap, so the modem cannot register:

```
AT+CPIN?   -> +CPIN: READY            (SIM is fine)
AT+CREG?   -> +CREG: 0,0              (not registered, not searching)
AT+CEREG?  -> +CEREG: 0,0
AT+COPS?   -> +COPS: 0                (no operator)
AT+COPS=?  -> +CME ERROR: operation not allowed
AT+COPS=1,2,"42403" -> +CME ERROR: no network service
```

The SIM is read correctly (IMSI `42403...`), but the radio ranges do not match.
The hotspot only works on networks using one of the supported bands (US
carriers and a few others).

## Script

`unlock_t10.sh` automates the procedure (Linux host with `curl` + `python3`).
The admin password defaults to the factory password **`admin`** (per the
Franklin T10 User Guide); set `T10_PASSWORD` if the password was changed.

```bash
./unlock_t10.sh probe    # test command execution
./unlock_t10.sh status   # show SIM-lock state
./unlock_t10.sh reveal   # 1 wrong code -> read expected code
./unlock_t10.sh apply <code>   # disable SIM lock
```

`T10_IP` overrides the device address (default `192.168.0.1`).
`reveal` submits exactly one wrong code, prints the expected code from
`/var/tmp/check_simlock_security`, then clears the failure counter.
Only 2 wrong codes are allowed before the device reboots.

If the device still has the factory password, it forces a change on first
login. Pass a new one and the script does it automatically:

```bash
T10_PASSWORD=admin T10_NEW_PASSWORD='MyNewPass123' ./unlock_t10.sh probe
```

## Result

- `simlock_enable`: `on` -> `off`
- Verified again after a full reboot: still `off` (persistent, stored in modem NV).

## How it works

1. **Web UI access.** Log into the admin web interface (`http://192.168.0.1`).
2. **Config backup.** Backup & Restore page -> download the encrypted config
   (`GET /cgi-bin/settings.device-backup_and_restore.cgi?command=backup`).
3. **Command injection in the upload filename.** The restore upload endpoint
   `POST /cgi-bin/file_send.cgi?command=user_cfg_restore` interpolates the
   multipart `filename` into a shell command. Shell substitutions in the
   filename are executed (verify with `$(sleep 5)` - the request takes 5 s
   longer, twice).
   - The filename is also used as a file path, so it must not contain a literal
     `/`: build slashes at runtime, e.g. `P=$(printf '\057')`.
   - The CGI's stdout is the HTTP response, so output can be exfiltrated with
     `...>/proc/$PPID/fd/1`.
   - Example filename (single line):

     ```
     $(P=$(printf '\057')&&exec>${P}proc${P}${PPID}${P}fd${P}1&&id&&true)
     ```

   This runs as `www-data`.
4. **Read the expected unlock code.** Submit any wrong code once:

   ```json
   POST /cgi-bin/settings.mobile_network-sim.cgi
   {"command":"save_simlock_enable",
    "data":{"security_code":"00000000","simlock_enable":"off"}}
   ```

   The check writes the expected code to `/var/tmp/check_simlock_security`
   (`code=XXXXXXXX`). Read it with the same exfil trick.
5. **Unlock.** Submit the real code:

   ```json
   POST /cgi-bin/settings.mobile_network-sim.cgi
   {"command":"save_simlock_enable",
    "data":{"security_code":"<code>","simlock_enable":"off"}}
   ```

6. **Verify.** `{"command":"load_simlock_enable"}` returns
   `"simlock_enable": "off"`. Re-confirmed after reboot.

## Why this works (short version)

The code check runs in `QCMAP_Web_CLIENT` on the device: it derives the
expected 8-hex-digit code, writes it to `/var/tmp/check_simlock_security` and
compares it with user input. The code file is readable once you have any code
execution on the device, so the "secret" is disclosed by the check itself.

## Fix suggestions (for Franklin / carrier)

- Never pass multipart filenames (or any user input) to a shell; use `exec*`
  with argument vectors, or strictly allow-list `[A-Za-z0-9._-]`.
- Do not leave the expected SIM-lock code in a world-readable temp file.
- Run CGIs with the least privilege and a dedicated sandbox.

---

## بالعربي (ملخص)

- الجهاز: Franklin T10 (RT410) إصدار RT41021.FR.2669.
- تم استغلال ثغرة حقن أوامر في اسم الملف المرفوع عبر صفحة استعادة النسخة
  الاحتياطية في واجهة الويب، والحصول على تنفيذ أوامر بصلاحيات `www-data`.
- عند إدخال رمز فتح خاطئ مرة واحدة، يكتب النظام الرمز الصحيح في
  `/var/tmp/check_simlock_security`، فقرأناه ثم أدخلناه من صفحة SIM.
- النتيجة: `simlock_enable = off` وبقي كذلك بعد إعادة التشغيل.
- الطريقة للجهاز الذي تملكه فقط.
- ملاحظة للشبكة: الجهاز يدعم نطاقات LTE الأمريكية فقط (B2/B4/B5/B12/B25/B26/B41/B66/B71)،
  لذا لا يمكنه الاتصال بشبكات du/Etisalat في الإمارات (B1/B3/B7/B20) — سبب رسالة
  "No Service" هو عدم توافق النطاقات وليس القفل.
