# Tuning — Arch Linux WSL

Catatan tuning resource dan ruang disk untuk WSL 2. Semua angka di bawah adalah
hasil pengukuran nyata di mesin ini (WSL 3.0.5, kernel 6.18.58.1, Windows 10 Pro
22H2 build 19045).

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
  Sebelum main game, jalankan `wsl --shutdown`.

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

### Sebelum main game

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

Yang terukur di mesin ini:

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
  NTFS, tetapi di build 3.0.5 ini belum terlihat mengecil otomatis setelah file
  dihapus + `fstrim` — ukuran tetap 4.203 MB sampai `--compact` dijalankan.
  Mode ini juga masih *experimental* (WSL memberi peringatan).
- `fstrim` di dalam Arch (`/` sudah mount dengan opsi `discard`) tidak
  mengecilkan file VHDX di pengujian ini.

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

## 3. Referensi

- `.wslconfig`: <https://learn.microsoft.com/windows/wsl/wsl-config>
- `wsl --manage` (compact / sparse): <https://learn.microsoft.com/windows/wsl/basic-commands>
- `autoMemoryReclaim`: <https://learn.microsoft.com/windows/wsl/wsl-config#experimental-settings>
