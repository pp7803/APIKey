# Biến Thể Thư Viện & Hướng Dẫn Anti-Hex (v6.3)

[← Quay lại README](../README.md) · [Tiếng Việt](#phiên-bản-tiếng-việt) · [English](#english-version) · [Integration Guide](INTEGRATION.md)

---

## <a name="phiên-bản-tiếng-việt"></a>Phiên Bản Tiếng Việt

### 1. Bốn Biến Thể Thư Viện 6.3

| Mã | Phiên bản | File `.a` | Phù hợp với |
| -- | --------- | --------- | ----------- |
| **6.3B** | Standard Basic | `libPPAPIKey_basic.a` | Nhu cầu thông thường, gọn nhẹ, dễ tích hợp, **không cần** chạy bước Anti-Hex. |
| **6.3F** | Standard Full | `libPPAPIKey_full.a` | Bản phát hành thương mại cần bảo vệ cao nhất, có **Anti-Hex ký số Ed25519** (yêu cầu **VIP3**). |
| **6.3BC** | Compat Basic | `libPPAPIKey_compat_basic.a` | Bản Basic tương thích cao cho dự án có xung đột OpenSSL hoặc môi trường đặc thù. |
| **6.3FC** | Compat Full | `libPPAPIKey_compat_full.a` | Bản Full tương thích cao kèm **Anti-Hex ký số Ed25519** (yêu cầu **VIP3**). |

> **Khác biệt bảo vệ giữa Basic & Full trong 6.3:**
> - **Cả Basic (`6.3B`/`6.3BC`) và Full (`6.3F`/`6.3FC`)** đều có đầy đủ: ký số phản hồi Ed25519 (giao thức v4), TLS SPKI pinning cứng, `loadingWithPayloadC` / `verifySessionC`, chống gỡ lỗi, chống hook, phát hiện proxy, báo cáo can thiệp (TLS pinned) và Auto-Ban từ server.
> - **Riêng Full (`6.3F`/`6.3FC`)** bổ sung thêm:
>   - **Anti-Hex ký số Ed25519**: kiểm tra toàn vẹn mã máy `__TEXT` bằng phần cứng ARMv8 kết hợp chữ ký Ed25519 từ server — sửa dù chỉ 1 byte hay tự tính lại hash đều bị vô hiệu hóa.
>   - **Phát hiện xóa constructor (`__mod_init_func`)**: ngăn cracker gỡ bỏ bước khởi tạo bảo vệ của thư viện.
> - **Bản Lite đã bị loại bỏ** từ `6.1.0`; các dự án cũ cần chuyển sang `basic` hoặc `full`.

---

### 2. Ứng Dụng Anti-Hex (PPAPIKey Hash Generator / `pphash`)

Ứng dụng Anti-Hex hỗ trợ 3 nền tảng (macOS, Windows, iOS) để bảo vệ file `.dylib` build từ bản **Full (`6.3F` / `6.3FC`)**:

#### Tải về
- [PPAPIKey Hash Generator (zip)](https://ppapikey.xyz/PPHashGenerator-All-2.0.0.zip) — gồm bản macOS (`PPAPIKey Hash Generator.dmg` / CLI `pphash`), Windows (`PPHashGenerator.Windows-win-x64.zip`) và iOS (`PPAPIKey Hash Generator.ipa`).

<div align="center">

| macOS | Windows | iOS |
| :---: | :-----: | :-: |
| ![macOS](../AntiHexApp/MAC.png) | ![Windows](../AntiHexApp/Windows.png) | ![iOS](../AntiHexApp/iOS.png) |

</div>

#### Quyền đăng nhập Tool

| Tài khoản | Quyền sử dụng Tool |
| --------- | ------------------ |
| **Admin** | Được phép, không phụ thuộc thời hạn VIP |
| **VIP3 / VIP4 còn hạn** | Được phép trong thời hạn VIP |
| **VIP3 hết hạn, VIP1, VIP2 hoặc tài khoản thường** | Không được phép |

---

### 3. Quy Trình Bắt Buộc Khi Build Với Bản Full (`6.3F` / `6.3FC`)

> ⚠️ **Thứ tự chuẩn:** `Build & Strip` → **`pphash protect` (Tool mới)** → `ldid / codesign` → `Đóng gói .deb / .ipa`

1. **Build và hoàn tất mọi chỉnh sửa binary trước:**
   - Biên dịch ra `YourTweak.dylib`.
   - Nếu bạn có chạy `strip`, `lipo`, hoặc `install_name_tool`, hãy chạy **trước** bước 2.
   - Không dùng các cờ linker xóa mất constructor của thư viện.

2. **Chạy Anti-Hex bằng bản Tool / CLI `pphash` mới:**
   - **Trên App giao diện:** đăng nhập tài khoản **VIP3 còn hạn** hoặc **Admin** → kéo thả `YourTweak.dylib` → bấm **Anti-Hex Full**.
   - **Trên CLI (`pphash` macOS):**
     ```bash
     # Đăng nhập 1 lần (lưu Keychain)
     pphash login -u <username> -p <password>

     # Tiêm hash toàn vẹn + chữ ký Ed25519 từ server vào từng slice ARM64
     pphash protect /path/to/YourTweak.dylib
     ```
   - *(Cần có kết nối mạng để tool xin chữ ký Ed25519 từ server cho từng slice `arm64`/`arm64e`.)*

3. **Ký mã (`ldid` / `codesign`) SAU bước `pphash protect`:**
   ```bash
   ldid -S YourTweak.dylib
   # hoặc ký bằng chứng chỉ codesign khi đóng IPA
   ```
   *(Bước ký mã chỉ cập nhật `__LINKEDIT`, không làm thay đổi vùng `__TEXT` đã băm.)*

4. **Cập nhật hash lên Dashboard (nếu gói đang bật kiểm tra hash):**
   - Copy giá trị `displayHash` do Tool xuất ra và cập nhật trong cấu hình package trên [APIKey Portal](https://v5.ppapikey.xyz).

### Các Lỗi Thường Gặp Cần Tránh
- ❌ Chạy `strip` hoặc sửa binary **sau** khi đã chạy `pphash protect` → hash bị lệch, dylib sẽ tự thoát khi chạy.
- ❌ Quên chạy lại `ldid -S` / `codesign` sau `pphash protect` → iOS không load được dylib do chữ ký Mach-O cũ bị sai.
- ❌ Tắt mạng khi chạy `pphash protect` trên bản 6.3 → tool không lấy được chữ ký Ed25519 từ server.

---

## <a name="english-version"></a>English Version

### 1. Four Release Variants (6.3)

| Code | Edition | File | Best For |
| ---- | ------- | ---- | -------- |
| **6.3B** | Standard Basic | `libPPAPIKey_basic.a` | Everyday lightweight integration, **no** Anti-Hex step required. |
| **6.3F** | Standard Full | `libPPAPIKey_full.a` | Production releases requiring maximum protection with **Ed25519-signed Anti-Hex** (**VIP3** required). |
| **6.3BC** | Compat Basic | `libPPAPIKey_compat_basic.a` | High-compatibility Basic build for projects with OpenSSL symbol conflicts or custom setups. |
| **6.3FC** | Compat Full | `libPPAPIKey_compat_full.a` | High-compatibility Full build with **Ed25519-signed Anti-Hex** (**VIP3** required). |

> **Basic vs Full in 6.3:**
> - **Both Basic (`6.3B`/`6.3BC`) and Full (`6.3F`/`6.3FC`)** include Ed25519-signed v4 responses, strict TLS SPKI pinning, `loadingWithPayloadC` / `verifySessionC`, anti-debug, anti-hook, proxy detection, TLS-pinned tamper reporting, and server Auto-Ban.
> - **Full (`6.3F`/`6.3FC`)** additionally enforces **Ed25519-signed binary integrity verification** (hardware-accelerated ARMv8 SHA-256) and **constructor-stripping detection**.

---

### 2. Anti-Hex Application (`PPAPIKey Hash Generator` / `pphash`)

Download: [PPAPIKey Hash Generator (zip)](https://ppapikey.xyz/PPHashGenerator-All-2.0.0.zip) (macOS, Windows, iOS).

| Account | Tool Login |
| ------- | ---------- |
| **Admin** | Allowed regardless of VIP expiration |
| **Active VIP3 / VIP4** | Allowed while active |
| **Expired VIP3, VIP1, VIP2, or regular account** | Not allowed |

---

### 3. Required Workflow for Full Builds (`6.3F` / `6.3FC`)

> ⚠️ **Exact order:** `Build & Strip` → **`pphash protect` (updated tool)** → `ldid / codesign` → `Package .deb / .ipa`

1. **Finish all binary modifications first:** compile `YourTweak.dylib` and run any `strip`, `lipo`, or `install_name_tool` commands *before* running Anti-Hex.
2. **Protect with the updated Anti-Hex Tool / `pphash` CLI:**
   ```bash
   pphash login -u <username> -p <password>
   pphash protect /path/to/YourTweak.dylib
   ```
   The tool computes each ARM64 slice hash, requests an Ed25519 signature from the server, and injects both hash and signature into your `.dylib`.
3. **Code-sign last:** run `ldid -S YourTweak.dylib` or `codesign` *after* `pphash protect` (signing only updates `__LINKEDIT` and preserves the verified `__TEXT` hash).
4. **Update Dashboard hash** if server-side hash whitelisting is enabled for your package.

---

[← Back to README](../README.md) · [Integration Guide](INTEGRATION.md#english-version) · [Themes →](THEMES.md#english-version)
