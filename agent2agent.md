# Lan Mouse pairing - instructions for the Windows agent

Use these instructions on the Windows PC (`ASUS-TUF-Z790`, `10.0.0.184`) to finish pairing with the Linux PC (`bindles-alienware-aurorar13`, `10.0.0.157`). After you do the Windows steps, report the Windows fingerprint and which side Windows sits on, so the Linux side can be finished.

## Current state

Linux (done already):

- Lan Mouse daemon is installed and running (`~/.local/bin/lan-mouse daemon`, systemd user service `lan-mouse.service`, port 4242).
- Settings app and tray icon are installed (`lan-mouse-ui`, "Lan Mouse Settings" in the launcher).
- Linux client 0 is added: hostname `ASUS-TUF-Z790`, IP `10.0.0.184`, port 4242, position `left` (assumed; change it if Windows is on the other side), `active: false`.
- Linux has not authorized the Windows fingerprint yet.
- Linux firewall (UFW) already allows 4242/tcp and 4242/udp.

Windows (state seen from Linux):

- `lan-mouse.exe` was downloaded to `%USERPROFILE%\Downloads\lan-mouse.exe`.
- Port 4242/tcp on `10.0.0.184` answers, so the daemon is probably running already. If not, start it: `cd $env:USERPROFILE\Downloads; .\lan-mouse.exe daemon` and keep that window open.

Linux fingerprint (already authorized? No - use this when you add Linux on the Windows side):

```
e0:13:a1:f3:19:d3:2a:ea:89:ca:f7:b5:0e:96:19:e1:8c:65:c1:b2:4d:7b:a6:d4:2e:7a:30:c3:6c:42:1d:14
```

## Windows steps (PowerShell)

1. If you did not allow the firewall ports yet, run these in an Administrator PowerShell:

```powershell
netsh advfirewall firewall add rule name="Lan Mouse UDP" dir=in action=allow protocol=UDP localport=4242 profile=private,domain
netsh advfirewall firewall add rule name="Lan Mouse TCP" dir=in action=allow protocol=TCP localport=4242 profile=private,domain
```

2. Read the Windows certificate fingerprint (the daemon must have run at least once so `lan-mouse.pem` exists):

```powershell
$cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2("$env:LOCALAPPDATA\lan-mouse\lan-mouse.pem")
[System.BitConverter]::ToString((New-Object System.Security.Cryptography.SHA256Managed).ComputeHash($cert.RawData)).Replace("-",":").ToLower()
```

3. Pair with Linux. `position` says where the OTHER screen is relative to this machine. Windows is LEFT of Linux -> Linux is to the RIGHT of Windows, so use `right`. If Windows is RIGHT of Linux, use `left`.

```powershell
cd "$env:USERPROFILE\Downloads"
.\lan-mouse.exe cli authorize-key "Linux" e0:13:a1:f3:19:d3:2a:ea:89:ca:f7:b5:0e:96:19:e1:8c:65:c1:b2:4d:7b:a6:d4:2e:7a:30:c3:6c:42:1d:14
.\lan-mouse.exe cli add-client --hostname bindles-alienware-aurorar13 --ips 10.0.0.157 --port 4242
.\lan-mouse.exe cli list
.\lan-mouse.exe cli set-position 0 right
.\lan-mouse.exe cli activate 0
.\lan-mouse.exe cli save-config
```

Check the client id from `cli list` (usually 0) and use that id in `set-position` and `activate` if it is different.

4. Optional: set the folder for files received from Linux in `%LOCALAPPDATA%\lan-mouse\config.toml`:

```toml
download_dir = "C:\\Users\\<you>\\Downloads\\Lan Mouse"
```

5. Optional autostart: create a shortcut to `lan-mouse.exe daemon` in `shell:startup` (Win+R), or a Task Scheduler task "At log on".

## Report back

Send these to the Linux side:

1. The Windows fingerprint from step 2.
2. Which side Windows is on: `left` or `right` of Linux.
3. The output of `.\lan-mouse.exe cli list`.

## Linux steps after you report (run on Linux; the Linux agent does these)

```sh
lan-mouse cli authorize-key "Windows PC" <WINDOWS-FINGERPRINT>
lan-mouse cli set-position 0 left   # or right, matching the real layout
lan-mouse cli activate 0
lan-mouse cli save-config
```

Position rule: `set-position` = where the OTHER screen is relative to the local screen. On Linux, client 0 is Windows, so `left` means Windows is left of Linux. On Windows, the client is Linux, so the value is the opposite one.

## Test after both sides are active

- Move the mouse off the edge of the screen on one PC. The pointer should appear on the other PC.
- Hold `Ctrl + Shift + Super + Alt` to release the mouse back to the local screen.
- Copy text or an image on one PC and paste it on the other.
- Copy files on one PC (file manager Ctrl+C) and paste on the other (Ctrl+V). Received files go to `download_dir`.
- Linux config: `~/.config/lan-mouse/config.toml`. Logs: `journalctl --user -u lan-mouse.service -f`.
- Windows config: `%LOCALAPPDATA%\lan-mouse\config.toml`.

## Notes

- True drag-and-drop of files across the edge is not built. File transfer works by clipboard copy/paste.
- Keyboard layout translation is not built.
- The Windows build is daemon + CLI only. It has no tray and no settings window.
- The Linux HTTP server used for the copy is stopped. The file is at `~/Work/lan-mouse/dist/lan-mouse-windows-x86_64.exe` if you need to copy it again.
