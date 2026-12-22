# Arch Linux di WSL 2 — Catatan Instalasi

Dokumentasi ini mencatat proses instalasi **Arch Linux resmi di WSL 2** (image `.wsl` dari
`archlinux-wsl`, bukan ArchWSL) di Windows 10, termasuk semua masalah yang ditemui dan
solusinya. Semua langkah di sini sudah dijalankan dan diverifikasi.

> **Istilah — "WSL 2" vs "WSL 3.0.5":** keduanya hal berbeda.
>
> - **WSL 2** = versi/arsitektur **distro**, yaitu VM ringan dengan kernel Linux
>   asli. Ini yang dimaksud di judul dan di seluruh dokumen saat membahas
>   "distro WSL 2".
> - **WSL 3.0.5** = versi **paket aplikasi `wsl.exe`** (dirilis terpisah lewat
>   MSI/GitHub Releases). Paket WSL 3.x tetap menjalankan distro berversi WSL 2.
>
> Jadi wajar kalau dokumen ini menyebut WSL 2 dan 3.0.5 bersamaan: yang satu
> menyangkut arsitektur distro, yang lain versi aplikasinya.

> Referensi utama: <https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL>

> **Catatan:** nama user, hostname, model laptop, dan GUID distro di dokumen ini adalah
> contoh yang disamarkan. Di mesin Anda nilainya akan berbeda — sesuaikan sendiri.

---

## 1. Spesifikasi mesin

| Item | Nilai |
| --- | --- |
| OS | Microsoft Windows 10 **Pro** 22H2 (Build **19045.7663**) |
| Arsitektur | x64 |
| CPU | AMD Ryzen 5 5500U (6 core / 12 thread) |
| Virtualisasi firmware | Enabled (AMD-V / SVM) |
| SLAT & VM Monitor Mode Extensions | Yes |
| RAM | 16 GB |
| Model | Acer Aspire 5 (`AcerAspire5`) |
| User Windows | `John` |

### Syarat WSL 2 (semua terpenuhi)

- Windows 10 build **19041+** (di sini 19045) atau Windows 11
- Virtualisasi CPU aktif di UEFI/BIOS
- CPU mendukung SLAT
- Edisi apa pun boleh (Home/Pro) — Hyper-V penuh **tidak** diperlukan

---

## 2. Hasil akhir (verifikasi)

| Komponen | Nilai |
| --- | --- |
| WSL | **3.0.5.0** |
| Kernel | `6.18.58.1-1` (`6.18.58.1-microsoft-standard-WSL2`) |
| WSLg | 1.0.79 |
| MSRDC | 1.2.7391 |
| Direct3D | 1.611.1-81528511 |
| Default WSL version | 2 |
| Distro | `archlinux` (default, ditandai `*`) |
| Distro version | WSL **2** |
| Image | `archlinux-2026.12.01.184269.wsl` (113,1 MB) |
| SHA256 | `6708abd8ea7ed1af3b9eb7f424d0eb8afe28ae329d7187454c3d9e6bf6b3c698` (cocok dengan file `.SHA256`) |
| Install path (VHDX) | `C:\Users\John\AppData\Local\wsl\{a1b2c3d4-e5f6-7890-abcd-ef1234567890}\ext4.vhdx` |
| Ukuran VHDX | ± 867 MB (dari 1 TB virtual, sparse) |
| systemd | `running` |
| Paket terpasang | 139 |
| Locale | `LANG=C.UTF-8` |

### User & konfigurasi

| Item | Nilai |
| --- | --- |
| User | `john` (UID/GID **1000**) |
| Grup | `wheel` |
| Shell | `/bin/zsh` |
| Default user WSL | `john` (registry `DefaultUid = 1000`) |
| Sudo | `%wheel ALL=(ALL:ALL) ALL` (`visudo -c` → parsed OK) |
| `/etc/wsl.conf` | `[network] hostname=AcerAspire5` + `[boot] systemd=true` + `[user] default=john` |
| Hostname | `AcerAspire5` (permanen via `/etc/wsl.conf`, bukan hanya `hostnamectl`) |
| Paket tambahan | `sudo`, `zsh` (tidak ada di image bawaan) |
| Password | ✅ sudah diset (hash yescrypt `$y$j9T$`, status `P`) — lihat [Troubleshooting 8.8](#88-sudo-sorry-try-again-padahal-password-benar) |

---

## 3. Langkah instalasi yang dilakukan

### 3.1 Aktifkan fitur Windows

```powershell
dism /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Keduanya mengembalikan exit code **3010** = sukses, perlu reboot.
`HypervisorPlatform` **tidak** perlu diaktifkan.

Lalu **restart Windows** (wajib — tanpa ini `wsl` akan menolak jalan dengan
`Wsl/WSL_E_WSL_OPTIONAL_COMPONENT_REQUIRED`).

### 3.2 Install paket WSL 3.0.5

`winget` **gagal** (lihat bagian Troubleshooting), jadi dipakai MSI resmi dari GitHub:

```powershell
# Download
Invoke-WebRequest -Uri "https://github.com/microsoft/WSL/releases/download/3.0.5/wsl.3.0.5.0.x64.msi" `
  -OutFile "$env:USERPROFILE\Downloads\wsl-setup\wsl.3.0.5.0.x64.msi"

# Install senyap
Start-Process msiexec.exe -ArgumentList "/i `"$env:USERPROFILE\Downloads\wsl-setup\wsl.3.0.5.0.x64.msi`" /qn /norestart" -Wait
```

### 3.3 Set default WSL ke versi 2

```powershell
wsl --set-default-version 2
```

### 3.4 Download image Arch resmi

Sumber: <https://fastly.mirror.pkgbuild.com/wsl/latest/> (mirror resmi `archlinux-wsl`).

```powershell
Invoke-WebRequest -Uri "https://fastly.mirror.pkgbuild.com/wsl/latest/archlinux-2026.12.01.184269.wsl" `
  -OutFile "$env:USERPROFILE\Downloads\wsl-setup\archlinux.wsl"
Invoke-WebRequest -Uri "https://fastly.mirror.pkgbuild.com/wsl/latest/archlinux-2026.12.01.184269.wsl.SHA256" `
  -OutFile "$env:USERPROFILE\Downloads\wsl-setup\archlinux.wsl.SHA256"

# Verifikasi checksum
(Get-FileHash "$env:USERPROFILE\Downloads\wsl-setup\archlinux.wsl" -Algorithm SHA256).Hash.ToLower()
Get-Content "$env:USERPROFILE\Downloads\wsl-setup\archlinux.wsl.SHA256"
```

> Nama file image berubah tiap bulan (format `archlinux-YYYY.MM.DD.NNNNNN.wsl`).
> Cek daftar terbaru di halaman mirror, lalu pakai nama file yang ada di sana.

### 3.5 Import image sebagai distro

```powershell
wsl --install --from-file "$env:USERPROFILE\Downloads\wsl-setup\archlinux.wsl" --name archlinux
```

Perintah ini otomatis: generate pacman keys → populate keyring → install → launch.
Setara dengan `wsl --install archlinux` (otomatis, butuh internet) atau double-click file `.wsl`.

### 3.6 Update sistem (wajib untuk rolling release)

```powershell
wsl -d archlinux -- pacman -Syu --noconfirm
```

Hasil: 22 paket ter-upgrade, termasuk `glibc`, `openssl`, `curl`, `sqlite`,
`archlinux-keyring`, `shadow`.

### 3.7 Buat user & konfigurasi

```powershell
# sudo & zsh tidak ada di image bawaan
wsl -d archlinux -- pacman -S --noconfirm sudo zsh

# Buat user
wsl -d archlinux -- useradd -m -G wheel -s /bin/zsh john

# Aktifkan sudo untuk grup wheel
wsl -d archlinux -- sed -i 's/^# %wheel ALL=(ALL:ALL) ALL/%wheel ALL=(ALL:ALL) ALL/' /etc/sudoers
wsl -d archlinux -- visudo -c
```

Isi `/etc/wsl.conf`:

```ini
[network]
hostname = AcerAspire5

[boot]
systemd=true

[user]
default=john
```

> **Penting saat menulis file dari PowerShell:** `wsl -d archlinux -- bash -c 'printf "...\n..."'`
> **merusak** backslash (menjadi huruf `n` literal) dan membuat `wsl.conf` invalid.
> Pakai base64 atau tulis file lewat editor:
>
> ```powershell
> $b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("[boot]`nsystemd=true`n`n[user]`ndefault=john`n"))
> wsl -d archlinux -- bash -c "echo $b64 | base64 -d > /etc/wsl.conf"
> ```

Set default user lewat WSL (alternatif yang lebih rapi, WSL ≥ 2.4.10):

```powershell
wsl --manage archlinux --set-default-user john
wsl --terminate archlinux   # agar perubahan berlaku
```

Set password user (dari PowerShell, sebagai root):

```powershell
wsl -d archlinux -u root -- passwd john
```

---

## 4. Cara pakai

```powershell
wsl -d archlinux                # masuk sebagai john (default)
wsl -d archlinux -u root        # masuk sebagai root (kalau terkunci)
wsl -d archlinux -- <perintah>  # jalankan perintah tanpa shell interaktif
wsl --terminate archlinux       # matikan distro
wsl --shutdown                  # matikan semua distro + VM WSL
wsl -l -v                       # daftar distro
```

Dari GUI: Start Menu → **ArchLinux** (lihat bagian [Start Menu](#7-start-menu--nama)).

---

## 5. Akses file & interop Windows ↔ Arch

### 5.1 Dari Arch → folder Windows

Drive Windows otomatis ter-mount di `/mnt/`:

```bash
cd /mnt/c/Users/John                # home Windows
cd "/mnt/c/Users/John/Downloads"    # path dengan spasi: pakai kutip
cd /mnt/d                           # drive D:
ls /mnt/c/Windows/System32          # file sistem Windows
```

Mount-nya tipe `9p` (drvfs) dengan `uid=1000`, jadi bisa dibaca-tulis tanpa sudo:

```
C:\ on /mnt/c type 9p (rw,noatime,aname=drvfs;path=C:\;uid=1000;gid=1000,...)
```

### 5.2 Dari Windows → folder Arch

Lewat UNC path `\\wsl.localhost\<nama-distro>\...` (alias lama: `\\wsl$\...`):

| Tujuan | Path |
| --- | --- |
| Home user | `\\wsl.localhost\archlinux\home\john` |
| Root filesystem | `\\wsl.localhost\archlinux\` |
| `/etc` | `\\wsl.localhost\archlinux\etc` |

Dari PowerShell / Explorer:

```powershell
explorer.exe "\\wsl.localhost\archlinux\home\john"
```

Dari dalam Arch:

```bash
explorer.exe .          # buka folder saat ini di File Explorer
explorer.exe ~          # buka home Arch
```

Bisa dibaca-tulis penuh dari Windows (dites: buat file, baca, hapus — OK).

> UNC path hanya hidup selama distro berjalan. Kalau `\\wsl.localhost\archlinux`
> tidak bisa diakses, jalankan dulu `wsl -d archlinux` sekali, atau cek
> `wsl -l -v` apakah distronya benar-benar ada.

### 5.3 Konversi path

```bash
wslpath -w /home/john                        # → \\wsl.localhost\archlinux\home\john
wslpath -u 'C:\Users\John\Downloads'         # → /mnt/c/Users/John/Downloads
```

### 5.4 Interop: jalankan program Windows dari Arch

Aktif secara default (`/proc/sys/fs/binfmt_misc/WSLInterop` ada), jadi `*.exe` bisa
dipanggil langsung:

```bash
notepad.exe file.txt
cmd.exe /c dir
code .                    # VS Code (kalau terpasang di Windows)
/mnt/c/Windows/System32/cmd.exe /c echo INTEROP_OK
```

### 5.5 ⚠️ Jangan kerja di `/mnt/c` untuk proyek

| Lokasi | Kecepatan | Izin file |
| --- | --- | --- |
| `/home/john` (ext4 di dalam VHDX) | ✅ **Cepat** (native) | ✅ Normal (755/644) |
| `/mnt/c/...` (9p/drvfs) | ❌ **Lambat** (2–10x untuk operasi banyak file) | ⚠️ Semua jadi **777**, owner `john` |

Contoh: file baru di `/mnt/c` → `stat -c '%a %U'` = `777 john`. Penyebabnya opsi
`metadata` belum aktif. Kalau butuh izin yang benar di sisi Windows, tambahkan ke
`/etc/wsl.conf`:

```ini
[automount]
options = "metadata"
```

Rekomendasi untuk proyek (git, node_modules, build):

1. Simpan repo di **`/home/john/...`** (ext4) — cepat dan izin benar
2. Akses dari Windows lewat `\\wsl.localhost\archlinux\home\john\...`
3. Jangan `cp -r` repo bolak-balik antara `/mnt/c` dan `~`; kalau repo sudah ada di
   Windows, `git clone` ulang ke `~` (hindari masalah permission dan CRLF)

---

## 6. Struktur file

| Path | Keterangan |
| --- | --- |
| `C:\Users\John\AppData\Local\wsl\{a1b2c3d4-e5f6-7890-abcd-ef1234567890}\ext4.vhdx` | Disk root filesystem Arch (jangan dipindah manual) |
| `...\shortcut.ico` | Ikon distro untuk shortcut |
| `C:\Users\John\AppData\Roaming\Microsoft\Windows\Start Menu\ArchLinux.lnk` | Shortcut Start Menu |
| `C:\Users\John\AppData\Local\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\{47a57f59-c5b7-512d-97b2-df2b10a5fac5}.json` | Profil Windows Terminal |
| `C:\Users\John\Downloads\wsl-setup\` | Installer (sudah tidak diperlukan, boleh dihapus) |

### Shortcut Start Menu

- **Target**: `C:\Program Files\WSL\wsl.exe`
- **Arguments**: `--distribution-id {a1b2c3d4-...} --cd ~`
- **Icon**: `...\wsl\{a1b2c3d4-...}\shortcut.ico,0`

### Registry WSL

`HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss\{a1b2c3d4-e5f6-7890-abcd-ef1234567890}`

| Value | Isi |
| --- | --- |
| `DistributionName` | `archlinux` |
| `Version` | `2` |
| `DefaultUid` | `1000` |
| `BasePath` | `C:\Users\John\AppData\Local\wsl\{a1b2c3d4-...}` |
| `ShortcutPath` | `...\Start Menu\ArchLinux.lnk` |
| `VhdFileName` | `ext4.vhdx` |
| `Flavor` | `arch` |

Cari GUID distro Anda dengan:

```powershell
Get-ChildItem 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss' |
  ForEach-Object { $v = Get-ItemProperty $_.PSPath; "$($v.DistributionName) | $($_.PSChildName) | uid=$($v.DefaultUid)" }
```

> **Catatan:** nama **distro** di WSL tetap `archlinux` (lowercase) — dipakai untuk
> `wsl -d archlinux`. Yang diubah hanya **label Start Menu** menjadi `ArchLinux`.

---

## 7. Start Menu & nama

Label Start Menu diubah dari `archlinux` → **`ArchLinux`**:

1. Shortcut `...\Start Menu\archlinux.lnk` → `ArchLinux.lnk`
2. Registry `ShortcutPath` di-update ke path baru
3. Profil Windows Terminal (`Fragments\Microsoft.WSL\...json`) → `"name": "ArchLinux"`
4. Folder kosong `...\Start Menu\Programs\archlinux` → `Programs\ArchLinux`

> **Filesystem Windows case-insensitive**, jadi `Rename-Item archlinux.lnk ArchLinux.lnk`
> gagal dengan *"Source and destination path must be different"*.
> Harus **dua tahap**: `archlinux.lnk` → `archlinux-tmp.lnk` → `ArchLinux.lnk`.

---

## 8. Troubleshooting (yang benar-benar terjadi)

### 8.1 `winget install Microsoft.WSL` → `0x800700c1`

```
Installer failed with exit code: 0x800700c1 : %1 is not a valid Win32 application.
```

Penyebab: winget memasang MSIX bundle, gagal diproses di build ini.
**Solusi:** pakai MSI x64 dari GitHub Releases (`wsl.3.0.5.0.x64.msi`) — berhasil.

### 8.2 `Wsl/WSL_E_WSL_OPTIONAL_COMPONENT_REQUIRED`

```
This application requires the Windows Subsystem for Linux Optional Component.
```

Muncul saat `wsl --status`, `wsl --install --from-file`, dll. meski fitur sudah
`Enabled`. Penyebab: masih ada `CBS RebootPending = True` — komponen opsional belum
aktif sampai **reboot**. Cek dengan:

```powershell
Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
```

**Solusi:** restart Windows. Setelah reboot, `wsl --status` langsung jalan.

### 8.3 `wsl --version` menampilkan teks UTF-16 acak

Output `wsl.exe` adalah UTF-16LE; PowerShell salah decode. **Solusi:**

```powershell
$env:WSL_UTF8 = 1
```

### 8.4 `sudo -l -U john` hang

Setelah default user jadi `john`, perintah `wsl -d archlinux -- sudo ...` berjalan
sebagai user biasa dan `sudo` menunggu password di stdin yang tidak interaktif → hang.
**Solusi:** jalankan perintah administratif dengan `-u root`:

```powershell
wsl -d archlinux -u root -- <perintah>
```

Kalau sudah terlanjur hang: `Stop-Process -Name wsl -Force`.

### 8.5 `printf "\n..."` dari PowerShell merusak `/etc/wsl.conf`

`wsl -- bash -c 'printf "\n[user]\ndefault=..."'` menulis huruf `n` literal:

```ini
n[user]ndefault=johnn     # RUSAK
```

**Solusi:** pakai base64 (lihat [3.7](#37-buat-user--konfigurasi)) atau editor.

### 8.6 `wsl -d archlinux -- bash -c '...'` sering gagal karena quoting

PowerShell memproses kutip dan `$` sebelum sampai ke bash. Untuk perintah panjang,
kirim script lewat base64:

```powershell
$s = @'
echo "halo"
uname -r
'@
$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($s))
wsl -d archlinux -u root -- bash -c "echo $b64 | base64 -d | bash"
```

### 8.7 Unit systemd yang di-mask oleh image Arch

Sesuai rekomendasi Microsoft, image Arch WSL meng-mask unit berikut:

```
tmp.mount                             console-getty.service
getty@.service                        serial-getty@.service
systemd-firstboot.service             systemd-networkd.service
systemd-networkd-wait-online.service  systemd-resolved.service
systemd-tmpfiles-clean.service        systemd-tmpfiles-setup.service
systemd-tmpfiles-setup-dev.service    systemd-tmpfiles-setup-dev-early.service
```

Ini **normal**. Kalau perlu, unmask dengan `systemctl unmask <unit>`.
Karena `systemd-networkd` & `systemd-resolved` di-mask, jaringan WSL memakai
mekanisme bawaan WSL (bukan networkd) — jangan aktifkan tanpa alasan.

### 8.8 `sudo: Sorry, try again` padahal password benar

Gejala: password diyakini benar tapi `sudo` terus menolak, lalu akun seperti terkunci.

Penyebab: **`pam_faillock`**, bukan password salah. `/etc/pam.d/system-auth` memuat
`pam_faillock.so preauth` / `authfail` / `authsucc`. Default (semua baris di
`/etc/security/faillock.conf` masih dikomentari):

| Parameter | Default |
| --- | --- |
| `deny` | **3** |
| `fail_interval` | 900 detik |
| `unlock_time` | **600 detik** |

Jadi 3 percobaan gagal = akun di-lock 10 menit, dan **selama lock password yang benar
pun ditolak**. Percobaan gagal yang terjadi sebelum password di-set tetap dihitung.

Diagnosa (dari PowerShell):

```powershell
wsl -d archlinux -u root -- passwd -S john          # P = aktif, L = locked
wsl -d archlinux -u root -- faillock --user john    # daftar kegagalan + timestamp
```

Contoh output yang menandakan lock:

```
john:
When                Type  Source      Valid
2026-12-20 15:16:00 TTY   /dev/pts/0  V
2026-12-20 15:16:17 TTY   /dev/pts/0  V
2026-12-20 15:16:21 TTY   /dev/pts/0  V
```

**Solusi — reset counter lock:**

```powershell
wsl -d archlinux -u root -- faillock --user john --reset
```

Setelah reset, `sudo -v` langsung berhasil. Jika lupa password, set ulang dari root:

```powershell
wsl -d archlinux -u root -- passwd john
```

> **Jangan** ulangi percobaan >3x saat gagal — akan ke-lock 10 menit lagi.
> `wsl -u root` tidak pernah butuh password, jadi selalu ada jalur pemulihan.

### 8.9 Hostname WSL di-reset setiap start

`hostnamectl set-hostname AcerAspire5` **tidak permanen** — WSL menimpa hostname
dengan nama host Windows setiap distro dijalankan. Agar permanen, set di `/etc/wsl.conf`:

```ini
[network]
hostname = AcerAspire5
```

Lalu `wsl --terminate archlinux` dan verifikasi:

```powershell
wsl -d archlinux -- cat /proc/sys/kernel/hostname   # → AcerAspire5
wsl -d archlinux -- hostnamectl                     # → Static hostname: AcerAspire5
```

Catatan: `hostnamectl` di WSL menampilkan peringatan `Failed to query product UUID,
ignoring: Access denied` dan `Failed to query hardware serial` — itu **normal** (WSL
tidak meneruskan DMI/SMBIOS ke guest), tidak memengaruhi fungsi.

### 8.10 `\\wsl.localhost\archlinux` tidak bisa dibuka dari Explorer

- Pastikan distro sedang berjalan: `wsl -l -v` (STATE harus `Running`)
- Jalankan sekali `wsl -d archlinux`, lalu coba lagi
- Kalau distro memang sengaja dimatikan, buka dulu lewat Start Menu → ArchLinux
- Alternatif: dari dalam Arch, `explorer.exe .` (paling andal)

### 8.11 `pacman` gagal konek padahal Windows bisa internet

Kalau `pacman -Sy` terus gagal dengan `Connection reset by peer` atau
`Connection timed out` sementara browser/`curl` di Windows bisa membuka situs
yang sama, masalahnya biasanya di **jalur IPv4 jaringan host**, bukan di WSL —
WSL NAT mode hanya punya IPv4. Cek dari Windows dengan `curl.exe -4` vs
`curl.exe -6`; kalau IPv6 dapat `200` dan IPv4 timeout, ikuti langkah diagnosis
dan solusinya di
[`TUNING.md` bagian 5](TUNING.md#5-kalau-pacman-gagal-konek-padahal-windows-bisa-internet).

---

## 9. Langkah manual tersisa

### Password ✅ sudah diset

`passwd -S john` → `P` (aktif), hash **yescrypt** `$y$j9T$` (73 karakter).
`root` tetap `L` (locked) — sesuai anjuran, gunakan `sudo` saja.

Jika suatu saat lupa password atau akun ke-lock `pam_faillock`, lihat
[Troubleshooting 8.8](#88-sudo-sorry-try-again-padahal-password-benar).

### Opsional (sesuai ArchWiki)

| Kebutuhan | Perintah |
| --- | --- |
| Buka URL di browser Windows (`xdg-open`, login CLI cloud) | `sudo pacman -S xdg-utils` |
| Buka URL di Firefox WSL (bukan browser Windows) | `sudo pacman -S xdg-utils`, lalu ikuti [`TUNING.md` bagian 6](TUNING.md#6-xdg-open-buka-link-di-firefox-wsl-bukan-browser-windows) |
| GUI apps via WSLg (sudah aktif default) | `sudo pacman -S firefox` |
| GPU accel (OpenGL/Vulkan) | `sudo pacman -S mesa vulkan-dzn vulkan-icd-loader` lalu `export GALLIUM_DRIVER=d3d12` + `export LIBVA_DRIVER_NAME=d3d12` di `~/.zshrc` |
| Docker | `sudo mount --make-rshared /` (lihat Troubleshooting ArchWiki) |
| USB passthrough | `winget install usbipd`, lalu `usbipd bind/attach --wsl` |
| Izin file benar di `/mnt/c` | `[automount] options = "metadata"` di `/etc/wsl.conf` |
| Locale | `ln -sf /etc/locale.conf /etc/default/locale` lalu edit `/etc/locale.conf` |
| Hindari dependensi GTK4 berlebih | `xdg-desktop-portal-gtk-dummy` (AUR) |
| systemd user session error | `loginctl enable-linger john` |

---

## 10. Cleanup

Folder `C:\Users\John\Downloads\wsl-setup\` (± 464 MB) sudah tidak diperlukan:

```powershell
Remove-Item "$env:USERPROFILE\Downloads\wsl-setup" -Recurse -Force
```

Untuk mengecilkan VHDX setelah banyak hapus paket:

```powershell
wsl --shutdown
wsl --manage archlinux --compact
```

> Detail perilaku VHDX (kapan mengecil, kapan tidak) ada di
> [`TUNING.md`](TUNING.md).

---

## 11. Referensi

- ArchWiki — Install Arch Linux on WSL: <https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL>
- Project `archlinux-wsl`: <https://gitlab.archlinux.org/archlinux/archlinux-wsl>
- Mirror image `.wsl`: <https://fastly.mirror.pkgbuild.com/wsl/latest/>
- Rilis WSL: <https://github.com/microsoft/WSL/releases>
- Dokumentasi WSL: <https://learn.microsoft.com/en-us/windows/wsl>
- WSLg: <https://github.com/microsoft/WSLg>
