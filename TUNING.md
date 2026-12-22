# Tuning — Arch Linux WSL

Catatan tuning resource, ruang disk, jaringan, dan integrasi desktop untuk distro WSL 2. Semua angka di bawah
adalah hasil pengukuran pada lingkungan berikut: paket WSL **3.0.5**, kernel
`6.18.58.1`, Windows 10 Pro 22H2 build 19045.

> **Istilah:** "WSL 2" di dokumen ini adalah **versi distro/arsitektur** (VM
> ringan dengan kernel Linux asli), sedangkan "WSL 3.0.5" adalah **versi paket
> aplikasi `wsl.exe`**. Keduanya bukan hal yang sama dan bisa berbeda angka —
> paket WSL 3.x tetap menjalankan distro berversi WSL 2. Yang menentukan
> perilaku di bawah adalah kombinasi keduanya.

---

## 1. Batas resource: `.wslconfig`

Lokasi: `%USERPROFILE%\.wslconfig`

```ini
[wsl2]
memory=6GB
processors=6
swap=2GB

[experimental]
autoMemoryReclaim=gradual
```

Catatan penting:

- Di WSL **3.0.5**, `autoMemoryReclaim` harus di bawah `[experimental]`. Kalau
  ditaruh di `[wsl2]`, WSL menolak dengan
  `Unknown key 'wsl2.autoMemoryReclaim'` dan seluruh file dianggap tidak valid.
- Perubahan baru berlaku setelah `wsl --shutdown`, bukan `wsl --terminate`.
- `wsl --terminate archlinux` **tidak** melepas RAM — VM tetap hidup. Yang
  benar-benar membebaskan RAM adalah `wsl --shutdown` (vmmem kembali 0 MB).
  Jalankan `wsl --shutdown` bila ingin RAM benar-benar bebas sebelum aktivitas
  berat (mis. kompilasi, build, atau aplikasi lain yang butuh RAM besar).

Hasil verifikasi:

| Setelan | Nilai terukur |
| --- | --- |
| `memory=6GB` | `Mem total 5928 MB` (`free -m`) |
| `processors=6` | `nproc` = 6 |
| `swap=2GB` | `/dev/sdc` 2G, `Swap total 2048 MB` |
| `autoMemoryReclaim=gradual` | vmmem 3.941 MB → 1.011 MB dalam 30 detik setelah memori dilepas |

### Apakah WSL auto-start saat boot?

Tidak. `wslservice` memang `StartType = Automatic` (idle ±28 MB), tetapi proses
`vmmem` baru muncul setelah distro dijalankan. Saat `wsl --shutdown`, `vmmem` =
0 MB. Jadi tidak ada RAM yang terpakai selama Arch tidak dibuka.

### Membebaskan RAM sepenuhnya

```powershell
wsl --shutdown
```

Cek cepat: `Get-Process vmmem -ErrorAction SilentlyContinue` → kalau tidak ada
output, RAM sudah bebas.

---

## 2. Ruang disk: apakah VHDX mengecil setelah file dihapus?

Singkatnya: **tidak otomatis.** `ext4.vhdx` bersifat *thin-provisioned* — ia
tumbuh saat ada data ditulis, tetapi ruang di dalam ext4 yang dihapus tidak
otomatis dikembalikan ke Windows. Mirip VMware: disk virtual tidak menyusut
sendiri kecuali di-compact.

Lokasi file: `%LOCALAPPDATA%\wsl\{<distro-guid>}\ext4.vhdx`

Yang terukur (contoh nyata):

| Langkah | Ukuran VHDX (allocated) |
| --- | --- |
| Awal | 1.117 MB |
| Tulis file 3 GB berisi data acak, lalu `wsl --shutdown` | 4.196 MB |
| Hapus file di dalam Arch + `wsl --shutdown` | 4.198 MB (tidak turun) |
| `wsl --manage archlinux --compact` | 1.126 MB |

Catatan:

- Menulis data **nol** (`dd if=/dev/zero`) hampir tidak memperbesar VHDX karena
  WSL/Windows mendeteksi blok nol. Data acak (`/dev/urandom`) memperbesar sesuai
  ukuran nyata.
- `--compact` hanya bisa saat distro berhenti (`wsl --shutdown` dulu).
- `wsl --manage archlinux --set-sparse true` membuat file ditandai *sparse* di
  NTFS, tetapi pada paket WSL 3.0.5 belum terlihat mengecil otomatis setelah file
  dihapus + `fstrim` — ukuran tetap 4.203 MB sampai `--compact` dijalankan.
  Mode ini juga masih *experimental* (WSL memberi peringatan).
- `fstrim` di dalam Arch (`/` sudah mount dengan opsi `discard`) tidak
  mengecilkan file VHDX pada pengujian ini.

### Cara menghemat ruang disk

```powershell
wsl --shutdown
wsl --manage archlinux --compact
```

Untuk mengecek ukuran nyata di disk (bukan ukuran logis):

```powershell
$vhdx = "$env:LOCALAPPDATA\wsl\{<distro-guid>}\ext4.vhdx"
"{0:N0} MB" -f ((Get-Item $vhdx).Length / 1MB)
```

---

## 3. Zsh plugin: pilihan dan biaya startup

Di `~/.zshrc`:

```zsh
plugins=(git zsh-autosuggestions history-substring-search zsh-syntax-highlighting)
```

Empat plugin itu dipilih karena fungsional dan **tidak menambah waktu startup
secara berarti**. Semua plugin bawaan Oh My Zsh yang lain sudah tersedia di
`~/.oh-my-zsh/plugins/`, tinggal ditambahkan bila perlu.

### Kenapa hanya empat

Setiap plugin bawaan Oh My Zsh menambah waktu shell start. Diukur dengan:

```zsh
for i in 1 2 3; do
  a=$(date +%s%N); zsh -i -c exit >/dev/null 2>&1; b=$(date +%s%N)
  echo $(( (b-a)/1000000 )) ms
done
```

| Kombinasi | Rata-rata startup |
| --- | --- |
| `git zsh-autosuggestions zsh-syntax-highlighting` | ~270–480 ms |
| + `history-substring-search` | ~277–330 ms (setara, dalam noise pengukuran) |
| + 9 plugin bawaan sekaligus | ~1.690 ms |

Contoh plugin yang **mahal**:

| Plugin | Biaya | Penyebab |
| --- | --- | --- |
| `urltools` | +1.100 ms | memanggil `perl -MURI::Escape -e 1` saat load |
| bundle 9 plugin bawaan | +1.400 ms | akumulasi |

Plugin lain yang diuji dan murah (di bawah noise): `sudo`, `z`, `dirhistory`,
`colored-man-pages`, `copybuffer`, `extract`, `jsontools`, `archlinux`,
`aliases`, `web-search`.

### Urutan plugin itu penting

`zsh-syntax-highlighting` **harus** jadi elemen terakhir `plugins=()`. Plugin ini
membungkus widget ZLE; kalau ada plugin lain dimuat setelahnya, pewarnaan bisa
tidak jalan.

### history-substring-search: perlu bindkey manual

Di terminal WSL, `$terminfo[kcuu1]` = `^[OA` (application mode), sedangkan Oh My
Zsh mengikat `^[[A` ke `up-line-or-beginning-search`. Akibatnya panah atas bisa
tidak memakai substring search. Tambahkan di akhir `~/.zshrc`:

```zsh
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down
bindkey '^[OA' history-substring-search-up
bindkey '^[OB' history-substring-search-down
```

Verifikasi:

```zsh
bindkey | grep -E '\^\[\[A|\^\[OA'
```

Hasil yang benar: keduanya menunjuk ke `history-substring-search-up`.

Cara pakai: ketik potongan perintah (tidak harus di awal), lalu tekan `↑`.

### Cara mengukur dampak plugin baru

```zsh
# baseline
for i in 1 2 3 4 5; do a=$(date +%s%N); zsh -i -c exit >/dev/null 2>&1; b=$(date +%s%N); echo $(( (b-a)/1000000 )) ms; done
```

Lalu tambah satu plugin, ulangi. Kalau ada lompatan > 100 ms, plugin itu
penyebabnya.

> Catatan: pengukuran di WSL ikut dipengaruhi cold/warm cache filesystem. Jalankan
> 1–2 kali pemanasan sebelum mengambil angka.

---

## 4. Opsional: aplikasi GUI (Firefox) & GPU — contoh kasus AMD

Bagian ini **opsional**. Contoh di bawah memakai GPU AMD, tetapi paket yang
dibutuhkan di WSL sebenarnya sama untuk semua vendor (`mesa` + `vulkan-dzn`),
karena jalurnya lewat D3D12 Windows — lihat subbagian
"Jangan install `vulkan-radeon` / `vulkan-intel` di WSL".

### Kondisi WSLg (sudah aktif tanpa setup)

WSLg sudah menyediakan display server, jadi aplikasi GUI Linux bisa jalan tanpa
install X server/Wayland sendiri. Yang sudah tersedia otomatis:

| Komponen | Nilai |
| --- | --- |
| WSLg | 1.0.79 (sudah aktif) |
| Wayland | `WAYLAND_DISPLAY=wayland-0` |
| X11 (XWayland) | `DISPLAY=:0`, socket di `/mnt/wslg/.X11-unix/X0` |
| Audio | `PULSE_SERVER=unix:/mnt/wslg/PulseServer` |
| GPU paravirtual | `/dev/dxg` ada |
| Driver GPU dari Windows | `/usr/lib/wsl/lib/{libd3d12,libd3d12core,libdxcore}.so` |

Jadi `firefox` bisa jalan begitu paketnya terpasang — tidak perlu setup display
server manual.

### Yang perlu di-install

Firefox di Arch menarik dependensi GUI (GTK3, cairo, pango, fontconfig, dll.)
secara otomatis. Yang **tidak** ikut dan perlu ditambahkan sendiri untuk GPU:

```bash
sudo pacman -S firefox mesa vulkan-dzn
```

| Paket | Fungsi |
| --- | --- |
| `firefox` | browsernya (menarik GTK3, fontconfig, `ttf-font`, dll.) |
| `mesa` | driver OpenGL/EGL — lewat `libglvnd` |
| `vulkan-dzn` | driver Vulkan **D3D12** — jalur GPU paravirtual WSLg (semua vendor) |

Catatan:

- `mesa` di Arch sudah menggantikan `libva-mesa-driver` (lihat `Replaces` di
  `pacman -Si mesa`), jadi tidak perlu install itu terpisah.
- Font: paket `firefox` bergantung pada `ttf-font` (virtual). Kalau belum ada
  font sama sekali, fontconfig tidak menemukan apa pun — install satu paket font
  (mis. `ttf-dejavu`) atau pakai font yang sudah ada.

### Jangan install `vulkan-radeon` / `vulkan-intel` di WSL

Di WSL, **hanya `vulkan-dzn` yang berguna**. `vulkan-radeon` dan `vulkan-intel`
adalah driver Vulkan **native** (bicara langsung ke GPU lewat kernel DRM), dan
di WSL tidak akan menemukan device:

| Paket | Driver | Backend | Berguna di WSL? |
| --- | --- | --- | --- |
| `vulkan-dzn` | Dozen (`libvulkan_dzn.so`) | D3D12 lewat `/dev/dxg` | **Ya** |
| `vulkan-radeon` | RADV (`libvulkan_radeon.so`) | kernel DRM `amdgpu` | Tidak |
| `vulkan-intel` | ANV/HASVK (`libvulkan_intel*.so`) | kernel DRM `i915`/`xe` | Tidak |

Bukti dari kernel WSL (`6.18.58.1-microsoft-standard-WSL2`):

- `modules.builtin` tidak memuat `amdgpu`, `i915`, maupun `xe` — yang ada hanya
  `drm.ko` dan `vgem.ko`.
- `/dev/dri/card0` dan `/dev/dri/renderD128` memang muncul, tetapi driver-nya
  `faux_driver` (node tiruan), bukan GPU asli.
- Jalur GPU nyata cuma satu: `/dev/dxg` → `/usr/lib/wsl/lib/libd3d12.so` → GPU
  Windows.

Jadi `vulkan-radeon`/`vulkan-intel` di WSL hanya jadi paket mati (~18 MB dan
~44 MB terpasang) tanpa efek. Install keduanya baru masuk akal kalau distro yang
sama dipakai di bare-metal (dual-boot), bukan di WSL. `vulkan-dzn` sendiri
hardware-agnostik — jalan untuk GPU AMD, Intel, maupun NVIDIA di Windows.

### Verifikasi setelah install

```bash
# GPU terdeteksi lewat D3D12?
vulkaninfo --summary 2>/dev/null | grep -iE "deviceName|driverName"
glxinfo -B 2>/dev/null | grep -iE "OpenGL renderer|OpenGL version"

# jalankan firefox
firefox
```

Kalau `vulkaninfo`/`glxinfo` belum ada, paketnya `vulkan-tools` / `mesa-utils`.

### Kalau GPU tidak terdeteksi

- Pastikan `/dev/dxg` ada: `ls -la /dev/dxg`
- Pastikan `WSLg` jalan: `ls /mnt/wslg/runtime-dir/wayland-0`
- Driver GPU di sisi **Windows** harus terpasang benar (di WSL, driver GPU
  selalu berasal dari Windows, bukan dari Linux).

> **Catatan vendor.** Di WSL, driver GPU selalu berasal dari sisi Windows, dan
> jalur Vulkan yang dipakai adalah `vulkan-dzn` (D3D12) — berlaku untuk AMD,
> Intel, maupun NVIDIA. Driver Vulkan native (`vulkan-radeon` / `vulkan-intel`)
> tidak terpakai di WSL; lihat subbagian
> "Jangan install `vulkan-radeon` / `vulkan-intel` di WSL".

---

## 5. Kalau `pacman` gagal konek padahal Windows bisa internet

Gejalanya: `pacman -Sy` (atau `curl`) di WSL gagal terus dengan
`Connection reset by peer` / `Connection timed out`, sementara browser dan
`curl` di Windows bisa membuka situs yang sama tanpa masalah.

Penyebab paling sering **bukan** pacman, mirrorlist, keyring, atau WSL-nya —
melainkan jalur keluar **IPv4 di jaringan host** yang dibatasi (captive portal,
pembatasan operator, VPN split-tunnel, dsb.). WSL dengan NAT mode
**hanya punya IPv4**, jadi kalau IPv4 host bermasalah, WSL ikut mati walaupun
Windows masih jalan lewat IPv6.

### Langkah diagnosis

1. Di WSL, pisahkan DNS dari koneksi:

   ```bash
   getent hosts archlinux.org          # DNS jalan?
   curl -4 -sS -o /dev/null -w "%{http_code}\n" --max-time 10 \
     https://geo.mirror.pkgbuild.com/core/os/x86_64/core.db
   ```

   Kalau `getent` berhasil tapi `curl` gagal → DNS sehat, yang bermasalah TCP
   keluar. Lanjut ke langkah 2.

2. Di **Windows** (bukan di WSL), bandingkan IPv4 vs IPv6 ke URL yang sama:

   ```powershell
   curl.exe -4 -sS -o NUL -w "%{http_code}`n" --max-time 10 https://example.com
   curl.exe -6 -sS -o NUL -w "%{http_code}`n" --max-time 10 https://example.com
   ```

   Kalau `-6` dapat `200` dan `-4` timeout → **jalur IPv4 host yang bermasalah**,
   bukan WSL. Ini kasus yang dibahas bagian ini.

3. Cek apakah WSL punya IPv6:

   ```bash
   ip -6 route        # ada "default via ..." atau tidak?
   ```

   Di NAT mode biasanya hanya ada `fe80::/64` (link-local) tanpa default route —
   artinya WSL **tidak bisa** ikut jalur IPv6 yang sehat.

### Solusi

| Cara | Catatan |
| --- | --- |
| Pakai jaringan lain | Paling sederhana: hotspot/tethering lain yang IPv4-nya normal |
| Nyalakan VPN/tunnel di Windows | Mis. Cloudflare WARP. Trafik WSL lewat NAT host ikut ter-tunnel sehingga keluar lewat IPv4 yang sehat. Cukup nyalakan saat install, lalu boleh dimatikan |
| Proxy HTTP di `/etc/pacman.conf` | Kalau ada proxy di host: tambahkan `XferCommand` atau set `http_proxy`/`https_proxy` |
| `networkingMode=mirrored` | Membawa stack jaringan host (termasuk IPv6) ke WSL, tapi butuh **Windows 11 22H2+** (build 22621+) |

Contoh alur yang berhasil: nyalakan tunnel di Windows → `pacman -Sy` → install →
matikan tunnel lagi kalau tidak dipakai.

```bash
sudo pacman -Sy
sudo pacman -S <paket>
```

### Yang **bukan** penyebab (jangan buang waktu di sini)

Untuk kasus ini, hal-hal berikut sudah terbukti tidak berpengaruh:

- **Offload adapter** — RSC, LSO v2, checksum offload di `vEthernet (WSL)`
  maupun adapter fisik. Men-toggle-nya tidak memperbaiki, malah bisa
  **mereset adapter virtual** dan mematikan DNS proxy WSL (listener UDP 53 di
  host). Kalau itu terjadi, pulihkan dengan:

  ```powershell
  wsl --shutdown
  Restart-Service vmcompute -Force
  Restart-Service hns -Force
  ```

- **MTU** — menurunkan MTU `eth0` (sampai 576) atau MTU adapter host tidak
  mengubah hasil.
- **TTL** — `net.ipv4.ip_default_ttl` tidak relevan.
- **`NetworkManager` / `systemd-resolved`** — WSL tidak memakai keduanya untuk
  `eth0`; IP, route, dan `/etc/resolv.conf` diatur langsung oleh WSL. Kalau
  `ip -4 addr` dan `ip route` sudah benar, jangan kejar ke sana.
- **Mirrorlist / keyring** — kalau `getent` jalan dan `curl` ke IP langsung
  gagal, ganti mirror tidak akan menolong.

> **Intinya:** uji dari Windows dulu (`curl -4` vs `curl -6`). Kalau Windows
> sendiri gagal di IPv4, masalahnya di jaringan, bukan di WSL.

---

## 6. `xdg-open`: buka link di Firefox WSL, bukan browser Windows

Setelah Firefox terpasang di WSL, perintah seperti `xdg-open <url>` (dipakai
`gh auth login`, `git`, `cargo`, dll.) **tidak** membuka Firefox WSL. Penyebabnya
ada di `xdg-open` versi Arch: ia mendeteksi WSL lewat `/proc/version` (mengandung
`microsoft`) lalu menyetel `DE=wsl`, yang memanggil
`rundll32.exe url.dll,FileProtocolHandler` — jadi yang terbuka adalah browser
**Windows**.

Cek cepat:

```bash
xdg-mime query default x-scheme-handler/https   # firefox.desktop (sudah benar)
xdg-open https://example.com                   # tapi yang terbuka browser Windows
```

### Solusi

Tiga bagian, semuanya di sisi user (tidak menyentuh file sistem):

1. **Paksa `xdg-open` lewat jalur generic** (bukan `DE=wsl`), di `~/.zshrc`:

   ```bash
   export XDG_CURRENT_DESKTOP=X-Generic
   ```

   `detectDE()` memeriksa `XDG_CURRENT_DESKTOP` lebih dulu, jadi `X-Generic`
   membuatnya memakai `open_generic()` → `mimeapps.list` → desktop entry.

2. **Daftarkan Firefox sebagai handler default** (butuh `xdg-utils`):

   ```bash
   sudo pacman -S xdg-utils
   xdg-mime default firefox-wsl.desktop x-scheme-handler/http
   xdg-mime default firefox-wsl.desktop x-scheme-handler/https
   xdg-mime default firefox-wsl.desktop text/html
   ```

3. **Buat desktop entry sendiri dengan `setsid -f`**, di
   `~/.local/share/applications/firefox-wsl.desktop`:

   ```ini
   [Desktop Entry]
   Type=Application
   Name=Firefox (WSL)
   Exec=/usr/bin/setsid -f /usr/lib/firefox/firefox %u
   Terminal=false
   Icon=firefox
   Categories=Network;WebBrowser;
   MimeType=text/html;text/xml;application/xhtml+xml;x-scheme-handler/http;x-scheme-handler/https;
   ```

   Kenapa perlu entry terpisah, bukan memakai `firefox.desktop` bawaan:

   - `open_generic()` menjalankan `env <Exec> <url>` **di foreground**, jadi
     `xdg-open` (dan CLI yang memanggilnya, mis. `gh auth login`) akan
     **menggantung** sampai Firefox ditutup. `setsid -f` membuat Firefox
     detached sehingga `xdg-open` langsung kembali (±150 ms).
   - Entry terpisah di `~/.local/share/applications/` **menimpa** entry sistem
     bernama sama kalau namanya `firefox.desktop` — aksi bawaan seperti
     *New Window* / *New Private Window* ikut hilang. Nama lain
     (`firefox-wsl.desktop`) menghindari itu; `firefox.desktop` di
     `/usr/share/applications/` tetap utuh.

### Verifikasi

```bash
# harus kembali cepat (< 1 detik), bukan menggantung
time xdg-open https://example.com

# Firefox harus jalan dengan URL sebagai argumen
ps -eo args | grep -E "^/usr/lib/firefox/firefox" | grep -v contentproc
# → /usr/lib/firefox/firefox https://example.com

# dan tetap lewat Wayland (WSLg)
ss -xp | grep -i wayland | grep -i firefox
```

### Kalau ingin tetap membuka browser Windows

Jangan set `XDG_CURRENT_DESKTOP=X-Generic`. Biarkan `DE=wsl` aktif — `xdg-open`
akan memakai `rundll32.exe` seperti default-nya WSL. Pilihan ini masuk akal kalau
Firefox WSL tidak dipakai.

---

## 7. Referensi

- `.wslconfig`: <https://learn.microsoft.com/windows/wsl/wsl-config>
- `wsl --manage` (compact / sparse): <https://learn.microsoft.com/windows/wsl/basic-commands>
- `autoMemoryReclaim`: <https://learn.microsoft.com/windows/wsl/wsl-config#experimental-settings>
- Oh My Zsh plugins: <https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins>
- zsh-syntax-highlighting: <https://github.com/zsh-users/zsh-syntax-highlighting>
- zsh-autosuggestions: <https://github.com/zsh-users/zsh-autosuggestions>
- history-substring-search: <https://github.com/zsh-users/zsh-history-substring-search>
- WSLg: <https://github.com/microsoft/wslg>
- Vulkan D3D12 (`vulkan-dzn`): <https://docs.mesa3d.org/drivers/dzn.html>
- WSL networking (NAT vs mirrored): <https://learn.microsoft.com/windows/wsl/networking>
