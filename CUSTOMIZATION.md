# Customization — Arch Linux WSL

Catatan kustomisasi tampilan & pengalaman pakai Arch Linux di WSL 2.
Dipisah dari `README.md` (yang fokus ke instalasi) supaya mudah dirawat.

> **Catatan:** nama user, hostname, dan GUID distro di dokumen ini contoh yang
> disamarkan (`John` / `john` / `AcerAspire5` / `{a1b2c3d4-...}`). Sesuaikan dengan
> milik Anda sendiri.

---

## 1. Font Nerd di jendela Arch (Start Menu)

### Masalah

Prompt **Oh My Zsh + Powerlevel10k** menampilkan simbol `?` (kotak/pertanyaan) karena
font default console Windows (Lucida Console / Consolas) tidak punya glyph Nerd Font
(Powerline, Devicons, Font Awesome, dll).

### Kenapa tidak cukup set di Arch

Font console di WSL **bukan** diatur dari sisi Linux. Jendela dibuka oleh
`wsl.exe` → host console Windows, jadi yang menentukan font adalah:

- **Windows Console Host (`conhost.exe`)** — membaca setelan dari shortcut `.lnk`
- **Windows Terminal** — membaca `profiles` di `settings.json`

Karena Windows Terminal belum tentu terpasang (default terminal = Windows Console
Host, `DelegationConsole = {00000000-...}`), font harus ditanam di **shortcut
`ArchLinux.lnk`**.

### Font yang dipakai (kondisi akhir)

| Item | Nilai |
| --- | --- |
| Nama font | `MesloLGS Nerd Font Mono` |
| Ukuran | `Y = 14` |
| Weight | `700` (Bold) |
| Family | `54` (`TMPF_TRUETYPE`) |
| File font | `C:\Windows\Fonts\MesloLGSNerdFontMono-Regular.ttf` |
| Alpha jendela | `0xE7` (231/255) — lihat bagian 2 |

Font Nerd lain yang terpasang (kalau mau ganti): `JetBrainsMono NF` / `NFM` / `NFP` /
`NL NF` / `NL NFM` / `NL NFP`, `MesloLGS` / `MesloLGL` / `MesloLGM` / `MesloLGS` ×
(`Nerd Font`, `Nerd Font Mono`, `Nerd Font Propo`), plus varian `DZ`.

Singkatan nama family:
- **NF** = Nerd Font (proporsional)
- **NFM** = Nerd Font Mono (glyph dijamin monospace — **paling aman untuk terminal**)
- **NFP** = Nerd Font Propo (proporsional)
- **NL** = No Ligature

### Catatan: conhost tidak punya font fallback

Windows Console Host (`conhost.exe`) **tidak** mengganti glyph yang tidak ada ke font
lain — langsung jadi `?`. Windows Terminal punya fallback (Cascadia Mono → Segoe UI
Symbol), conhost tidak. Jadi semua glyph yang dipakai prompt harus ada di **satu** font
yang dipilih di shortcut.

Cara cek cepat ketersediaan codepoint di file font (WPF `GlyphTypeface`, read-only):

```powershell
Add-Type -AssemblyName PresentationCore
$gt = New-Object System.Windows.Media.GlyphTypeface([Uri]'C:\Windows\Fonts\MesloLGSNerdFontMono-Regular.ttf')
foreach ($cp in 0xE0B0, 0xE700, 0xF015, 0x21B5, 0x2611) {
  "U+{0:X4} = {1}" -f $cp, $(if ($gt.CharacterToGlyphMap.ContainsKey($cp)) {'YES'} else {'-- MISSING --'})
}
```

Hasil pengecekan 89 codepoint ikon p10k (mode `nerdfont-complete`, p10k 1.21.1):

| Font | Codepoint hilang |
| --- | --- |
| `MesloLGS Nerd Font Mono` | 1 → `U+FD03` |
| `JetBrainsMonoNL NFM SemiBold` | 3 → `U+21B5` (↵), `U+2611` (☑), `U+FD03` |

Semua glyph Nerd Font v3 inti (Powerline `E0B0`/`E0B2`, Devicons `E700`/`E70C`,
FontAwesome `F015`/`F07C`/`F126`, Octicons `F408`, Codicons `EA60`, Material Design
SMP `F0001`) **ada** di kedua font.

> Mode `nerdfont-complete` di p10k sudah deprecated; p10k menyarankan `nerdfont-v3`
> untuk Nerd Fonts v3. Konfigurasi p10k (`p10k configure` / `~/.p10k.zsh`) sengaja
> **tidak** disetel di dokumen ini — silakan atur sendiri sesuai selera.

### Cara: menyalin ConsoleDataBlock dari shortcut lain

Shortcut `.lnk` menyimpan setelan console di **ConsoleDataBlock** (204 byte,
signature `0xA0000002`) di dalam ExtraData. Blok ini bisa disalin dari shortcut yang
sudah benar ke shortcut Arch.

```powershell
$src = "$env:USERPROFILE\Desktop\Windows PowerShell.lnk"       # sumber (sudah ada font Nerd)
$dst = "$env:APPDATA\Microsoft\Windows\Start Menu\ArchLinux.lnk"

$b = [IO.File]::ReadAllBytes($src)
$start = -1
for ($i = 0; $i -lt $b.Length - 4; $i++) {
  # BlockSize 0xCC (204) + signature 0xA0000002 (Console)
  if ([BitConverter]::ToInt32($b,$i) -eq 0xCC -and
      [BitConverter]::ToInt32($b,$i+4) -eq -1610612734) { $start = $i; break }
}
$block = $b[$start..($start + 203)]

$d = [IO.File]::ReadAllBytes($dst)
$term = $d.Length - 4                      # TerminalBlock 0x00000000 di akhir file
$out = New-Object byte[] ($d.Length + 204)
[Array]::Copy($d, 0, $out, 0, $term)
[Array]::Copy($block, 0, $out, $term, 204)
[Array]::Copy($d, $term, $out, $term + 204, 4)
[IO.File]::WriteAllBytes($dst, $out)
```

> **Penting:** `[BitConverter]::ToInt32` mengembalikan **signed** int32, jadi
> `0xA0000002` harus ditulis **`-1610612734`**. Kalau ditulis `0xA0000002` dan di-cast
> ke `[uint32]`, PowerShell melempar *"Value was either too large or too small"* dan
> file jadi rusak. Selalu `Copy-Item *.bak` dulu sebelum mengubah `.lnk`.

### Verifikasi

```powershell
$d = [IO.File]::ReadAllBytes($dst)
for ($i=0; $i -lt $d.Length-4; $i++) {
  if ([BitConverter]::ToInt32($d,$i) -eq 0xCC -and [BitConverter]::ToInt32($d,$i+4) -eq -1610612734) {
    $o = $i
    "FaceName : " + [Text.Encoding]::Unicode.GetString($d,$o+44,64).Split([char]0)[0]
    "Size     : " + [BitConverter]::ToInt16($d,$o+34)
    "Weight   : " + [BitConverter]::ToInt32($d,$o+40)
  }
}
```

Cek font yang **benar-benar aktif** di jendela yang sedang jalan (butuh P/Invoke
`AttachConsole` + `GetCurrentConsoleFontEx`):

```
wsl.exe 12072 => MesloLGS Nerd Font Mono | 7x14 | weight=700 | family=54
```

> Catatan: `AttachConsole` harus diberi **PID proses klien** (`wsl.exe`), bukan PID
> `conhost.exe`. Kalau salah, hasilnya `AttachConsole failed: 6` (ERROR_INVALID_HANDLE).

### Kalau nanti pakai Windows Terminal

Windows Terminal mengabaikan ConsoleDataBlock di `.lnk`. Font diatur di
`settings.json` → `profiles` → `"font": { "face": "MesloLGS Nerd Font Mono", "size": 11 }`.
Profil Arch sendiri sudah otomatis dibuat WSL di
`%LOCALAPPDATA%\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\`.

---

## 2. Transparansi jendela (alpha)

### Masalah

Jendela Arch tampak solid, sedangkan jendela PowerShell semi-transparan.

### Di mana nilainya disimpan

**Bukan** di `HKCU\Console\WindowAlpha` (itu default 247 untuk semua console).
Nilai per-shortcut disimpan di **PropertyStore** di dalam `.lnk`, sebagai
`VT_UI4` dengan **PID 6** (properti `Console`/`WindowAlpha`):

```
11 00 00 00  06 00 00 00  00 02 00 00  [XX] 00 00 00
   VT_UI4       PID 6         VT_UI4      ^--- alpha (0-255)
```

| Shortcut | PID 6 | Alpha | Hasil |
| --- | --- | --- | --- |
| Desktop `Windows PowerShell.lnk` | `0x0000E700` | **231** | `231/255` (semi-transparan) |
| `ArchLinux.lnk` (sebelum) | `0x0000F700` | 247 | solid |
| `ArchLinux.lnk` (sesudah) | `0x0000E700` | **231** | sama dengan PowerShell |

### Cara mengubah

```powershell
$dst = "$env:APPDATA\Microsoft\Windows\Start Menu\ArchLinux.lnk"
Copy-Item $dst "$dst.bak" -Force

$d = [IO.File]::ReadAllBytes($dst)
$pat = @(0x11,0,0,0, 0x06,0,0,0, 0x00,0x02,0,0, 0x00,0xF7,0,0)   # PID 6, alpha 247
$hit = -1
for ($i = 0; $i -le $d.Length - $pat.Length; $i++) {
  $ok = $true
  for ($j = 0; $j -lt $pat.Length; $j++) { if ($d[$i+$j] -ne $pat[$j]) { $ok = $false; break } }
  if ($ok) { $hit = $i; break }
}
if ($hit -ge 0) {
  $d[$hit + 13] = 0xE7            # 231
  [IO.File]::WriteAllBytes($dst, $d)
}
```

Nilai alpha: `0xFF` (255) = solid, `0xE7` (231) = sama dengan PowerShell,
`0xB4` (180) = lebih transparan lagi.

### Verifikasi

```powershell
# AttachConsole ke PID wsl.exe, lalu:
GetLayeredWindowAttributes(GetConsoleWindow(), ...)
# → layered=True alpha=231/255 flags=2
```

`flags=2` = `LWA_ALPHA`, artinya transparansi memakai nilai alpha (bukan color key).

> Transparansi hanya berlaku di **Windows Console Host**. Windows Terminal punya
> setelan sendiri (`"opacity": 90` di `settings.json`).

---

## 3. Prompt: Oh My Zsh + Powerlevel10k

Kondisi umum setelah wizard `p10k configure` dijalankan:

| Item | Nilai |
| --- | --- |
| Framework | Oh My Zsh (`~/.oh-my-zsh`) |
| Tema | `ZSH_THEME="powerlevel10k/powerlevel10k"` |
| Versi p10k | `1.21.1` |
| Mode ikon default | `nerdfont-complete` (deprecated di p10k; disarankan `nerdfont-v3`) |
| `~/.p10k.zsh` | dibuat wizard `p10k configure` (contoh style: `p10k-rainbow`) |
| Font | `MesloLGS Nerd Font Mono` (lihat bagian 1) |

Wizard `p10k configure` menghasilkan `~/.p10k.zsh` yang menjadi sumber semua
setelan prompt. Simbol `?` yang muncul sebelum font diperbaiki murni masalah
font (lihat bagian 1), bukan masalah p10k.

> **Konfigurasi p10k tidak disetel di bagian ini.** Jalankan sendiri
> `p10k configure` di Arch dan sesuaikan tampilannya sesuai selera. Yang perlu
> diperhatikan hanya: pilih mode glyph yang semua codepoint-nya ada di font yang
> dipakai (lihat tabel "Codepoint hilang" di bagian 1). Contoh hasil kustomisasi
> palet ada di bagian 4.

---

## 4. Warna prompt p10k: monokrom putih + abu

Default `p10k-rainbow` memakai latar berwarna (biru untuk `dir`, hijau untuk
`vcs`, dst.). Palet bisa diubah seluruhnya jadi **putih + abu** saja.

### Palet yang dipakai

Hanya 4 kode warna (semuanya greyscale ramp 256-color):

| Kode | Warna | Peran |
| --- | --- | --- |
| `255` | putih | teks di atas latar gelap, latar `os_icon` & `time` |
| `240` | abu gelap | latar `dir`, `status`, segmen kanan |
| `235` | hampir hitam | teks di atas latar terang (`os_icon`, `time`, `vcs`) |
| `242` | abu sedang | frame `╭─` / `╰─` / `─╮` / `─╯` |

### Hasil akhir (terukur dari render ANSI)

```
╭─    ~                      ✔  at 05:50:05 PM  ─╮
╰─❯ ─╯
```

Kode warna yang benar-benar dikeluarkan prompt (diverifikasi dari output ANSI):

| Arah | Kode |
| --- | --- |
| Foreground | `235, 240, 242, 255` |
| Background | `240, 255` |

Tidak ada lagi kode warna non-grey (biru `4`, hijau `2`, kuning `3`, merah `1`,
`208`, dst.).

### Perubahan spesifik

| Item | Sebelum | Sesudah |
| --- | --- | --- |
| `POWERLEVEL9K_DIR_BACKGROUND` | `4` (biru) | `240` (abu gelap) |
| `POWERLEVEL9K_DIR_FOREGROUND` | `254` | `255` |
| `POWERLEVEL9K_OS_ICON_BACKGROUND` | `7` | `255` (putih) |
| `POWERLEVEL9K_OS_ICON_FOREGROUND` | `232` | `235` |
| `POWERLEVEL9K_TIME_BACKGROUND` | `7` | `255` (putih) |
| `POWERLEVEL9K_TIME_FOREGROUND` | `0` | `235` |
| `POWERLEVEL9K_VCS_CLEAN_BACKGROUND` | `2` (hijau) | `245` |
| `POWERLEVEL9K_VCS_MODIFIED_BACKGROUND` | `3` (kuning) | `247` |
| `POWERLEVEL9K_VCS_CONFLICTED_BACKGROUND` | `3` | `247` |
| `POWERLEVEL9K_VCS_LOADING_BACKGROUND` | `8` | `248` |
| `POWERLEVEL9K_STATUS_OK_BACKGROUND` | `0` | `240` |
| `POWERLEVEL9K_STATUS_ERROR_BACKGROUND` | `1` (merah) | `250` |
| `POWERLEVEL9K_PROMPT_CHAR_OK_*_FOREGROUND` | `76` (hijau) | `255` |
| `POWERLEVEL9K_PROMPT_CHAR_ERROR_*_FOREGROUND` | `196` (merah) | `250` |
| `my_git_formatter` locals | `%7F` / `%0F` / `%1F` | `%238F` / `%235F` |

### `prompt_char` diaktifkan

Sebelumnya `prompt_char` di-comment di `POWERLEVEL9K_LEFT_PROMPT_ELEMENTS`,
sehingga baris kedua hanya menampilkan `%` (bold reverse bawaan zsh). Sekarang
diaktifkan sehingga muncul `❯` putih di baris kedua:

```zsh
typeset -g POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(
  os_icon
  dir
  vcs
  newline
  prompt_char
)
```

### Cara mengubah lagi

Edit langsung `~/.p10k.zsh`, lalu muat ulang tanpa restart shell:

```zsh
source ~/.p10k.zsh
```

Backup sebelum perubahan monokrom: `~/.backups/.p10k.zsh.bak-mono` (boleh dihapus
setelah yakin).

### Catatan teknis: memverifikasi warna tanpa mata

Untuk memastikan tidak ada teks yang jadi tak terlihat (`fg == bg`), prompt
dirender lewat pseudo-TTY lalu kode ANSI-nya didecode:

```bash
printf 'exit\n' | TERM=xterm-256color script -q -c "zsh -i" /dev/null 2>&1 > /tmp/p.raw
# lalu parse \x1b[38;5;Nm (fg) dan \x1b[48;5;Nm (bg)
```

Hasil cek: tidak ada karakter dengan `fg == bg`, dan seluruh kode warna masuk
himpunan `{235, 240, 242, 245, 247, 248, 250, 255}`.

> Catatan: `p10k display` bisa gagal dengan `p10k:80: bad math expression: empty string`
> pada sebagian versi p10k, jadi verifikasi lewat render ANSI lebih andal.

---

## 5. Ringkasan file yang diubah

| File | Perubahan |
| --- | --- |
| `...\Start Menu\ArchLinux.lnk` | ConsoleDataBlock (font Nerd, 204 byte) + PropertyStore PID 6 (alpha 231) |
| `HKCU\Console` (default) | `WindowAlpha = 0xF7` (247) — **tidak** diubah, hanya default |
| `~/.p10k.zsh` | Palet monokrom putih+abu, `prompt_char` (`❯`) diaktifkan |
| `~/.zshrc` | `plugins=(git zsh-autosuggestions history-substring-search zsh-syntax-highlighting)` + `bindkey` panah untuk history-substring-search |

Backup: `ArchLinux.lnk.bak` (dibuat saat mengubah, boleh dihapus setelah verifikasi),
`~/.backups/.p10k.zsh.bak-mono` (backup sebelum perubahan warna),
`~/.backups/.zshrc.bak-plugins` (backup sebelum menambah plugin).

---

## 6. Referensi

- MS-SHLLINK — ConsoleDataBlock: <https://learn.microsoft.com/openspecs/windows_protocols/ms-shllink/>
- Nerd Fonts: <https://www.nerdfonts.com/>
- Powerlevel10k: <https://github.com/romkatv/powerlevel10k>
- Oh My Zsh: <https://github.com/ohmyzsh/ohmyzsh>
- 256-color palette (greyscale ramp 232–255): <https://en.wikipedia.org/wiki/ANSI_escape_code#8-bit>
