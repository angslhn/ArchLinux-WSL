# Tuning — Arch Linux WSL

Catatan tuning resource dan ruang disk untuk distro WSL 2. Semua angka di bawah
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

## 4. Opsional: aplikasi GUI (Firefox) & GPU — khusus AMD

Bagian ini **opsional** dan **hanya berlaku untuk GPU AMD**. Kalau GPU-nya
Intel atau NVIDIA, paket dan driver yang dibutuhkan berbeda.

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
| `vulkan-dzn` | driver Vulkan **D3D12** — jalur GPU paravirtual WSLg untuk AMD |

Catatan:

- `mesa` di Arch sudah menggantikan `libva-mesa-driver` (lihat `Replaces` di
  `pacman -Si mesa`), jadi tidak perlu install itu terpisah.
- `vulkan-radeon` adalah driver Vulkan native AMD (bukan D3D12). Untuk WSLg,
  jalur yang dipakai adalah `vulkan-dzn`; `vulkan-radeon` tidak diperlukan
  kecuali memang mau mencoba jalur native.
- Font: paket `firefox` bergantung pada `ttf-font` (virtual). Kalau belum ada
  font sama sekali, fontconfig tidak menemukan apa pun — install satu paket font
  (mis. `ttf-dejavu`) atau pakai font yang sudah ada.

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

> **Hanya untuk AMD.** Bagian ini tidak berlaku untuk Intel/NVIDIA — paket
> driver dan jalur Vulkan-nya berbeda.

---

## 5. Referensi

- `.wslconfig`: <https://learn.microsoft.com/windows/wsl/wsl-config>
- `wsl --manage` (compact / sparse): <https://learn.microsoft.com/windows/wsl/basic-commands>
- `autoMemoryReclaim`: <https://learn.microsoft.com/windows/wsl/wsl-config#experimental-settings>
- Oh My Zsh plugins: <https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins>
- zsh-syntax-highlighting: <https://github.com/zsh-users/zsh-syntax-highlighting>
- zsh-autosuggestions: <https://github.com/zsh-users/zsh-autosuggestions>
- history-substring-search: <https://github.com/zsh-users/zsh-history-substring-search>
- WSLg: <https://github.com/microsoft/wslg>
- Vulkan D3D12 (`vulkan-dzn`): <https://docs.mesa3d.org/drivers/dzn.html>
