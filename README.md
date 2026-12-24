<div align="center">

# APIKey 6.3

**Enterprise-grade license authentication, cryptographic integrity verification & active tamper defense for iOS tweaks**

[![Version](https://img.shields.io/badge/release-6.3.0-2563EB?style=flat-square)](https://github.com/pp7803/APIKey/releases)
[![Platform](https://img.shields.io/badge/iOS-14.0%2B-lightgrey?style=flat-square)](https://www.apple.com/ios)
[![Architecture](https://img.shields.io/badge/arch-arm64%20%7C%20arm64e-blue?style=flat-square)]()
[![License](https://img.shields.io/badge/license-Proprietary-red?style=flat-square)](LICENSE)
[![Theos](https://img.shields.io/badge/build-Theos-orange?style=flat-square)](https://theos.dev)

[Tiếng Việt](#phiên-bản-tiếng-việt) · [English](#english-version) · [Hướng Dẫn Tích Hợp](docs/INTEGRATION.md) · [Anti-Hex](docs/ANTI_HEX.md) · [Chủ Đề](docs/THEMES.md) · [Changelog](docs/CHANGELOG.md) · [Portal](https://v5.ppapikey.xyz)

</div>

---

## <a name="phiên-bản-tiếng-việt"></a>Phiên Bản Tiếng Việt

### Tài Liệu Hướng Dẫn

Tài liệu được tách thành các trang riêng để dễ tra cứu:

| Tài liệu | Nội dung |
| -------- | -------- |
| **[Hướng Dẫn Tích Hợp & API (`PPAPIKey.h`)](docs/INTEGRATION.md)** | Cài đặt Theos, cấu hình `Makefile`, chi tiết API 6.3 (`loadingWithPayloadC`, `verifySessionC`, `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`, `loadingC`, `packageData`, …) và mẫu `tweak.mm`. |
| **[Biến Thể Thư Viện & Anti-Hex Full](docs/ANTI_HEX.md)** | So sánh 4 biến thể `6.3B` / `6.3F` / `6.3BC` / `6.3FC`, quy trình ký bảo vệ `pphash protect` (Ed25519), thứ tự `strip → pphash → ldid/codesign` và tải ứng dụng Anti-Hex. |
| **[Thư Viện Chủ Đề (13 Themes)](docs/THEMES.md)** | Xem trước đầy đủ 13 theme cho 3 nhóm `CHECKKEY`, `ENTERKEY` (+ `UIAL`) và `EXTENSION`. |
| **[Lịch Sử Thay Đổi (Changelog)](docs/CHANGELOG.md)** | Chi tiết thay đổi từng phiên bản từ `v6.0.0` đến `v6.3.0`. |

---

### Phát Hành 6.3.0

> **Bốn biến thể phát hành:** `6.3B` · `6.3F` · `6.3BC` · `6.3FC`

| Hạng mục | Tóm tắt |
| -------- | ------- |
| **Xác thực chữ ký bất đối xứng (Giao thức v4)** | Toàn bộ phản hồi quan trọng từ server (`package`, `key`, `packagedata`) đều được ký số **Ed25519** kèm kiểm tra nonce chống phát lại — chặn triệt để tấn công giả lập server và MITM. |
| **Ghim chứng chỉ TLS cứng (SPKI Pinning)** | Loại bỏ hoàn toàn cơ chế tự tin cậy lần đầu; áp dụng xác thực chuỗi chứng chỉ chuẩn và danh sách SPKI pin cứng trên cả luồng chính lẫn luồng báo cáo can thiệp (Normal & Compat). |
| **Anti-Hex ký số Ed25519 (Bản Full)** | Hash toàn vẹn của file `.dylib` trên bản Full được server ký số Ed25519 thông qua **PPAPIKey Hash Generator / `pphash` mới**, ngăn chặn việc sửa hex rồi tự tính lại hash. |
| **API chống bỏ qua bước xác thực (6.3)** | Bổ sung **`loadingWithPayloadC`** (nhận dữ liệu lõi từ server và tự xóa trắng RAM sau khi dùng), **`verifySessionC`** và macro **`PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`** để rải chốt kiểm tra phiên vào nhiều hàm tính năng. |
| **Siết chặt chống phân tích tĩnh & runtime** | Ẩn toàn bộ chuỗi nhạy cảm, ẩn metadata nội bộ, tăng cường gọi hàm gián tiếp trên cả `arm64` và `arm64e`, bổ sung phát hiện xóa constructor trên bản Full và nâng tốc độ kiểm tra toàn vẹn bằng phần cứng ARMv8. |
| **Phòng thủ chủ động & Auto-Ban** | Âm thầm gửi báo cáo mã hóa (có TLS pinning) về server khi phát hiện can thiệp, hỗ trợ tự động cấm thiết bị theo từng package và chặn thời gian thực. |

---

### Bắt Đầu Nhanh

1. **Cài Theos** và đăng ký tài khoản tại **[APIKey Portal](https://v5.ppapikey.xyz)** để lấy `package token`.
2. **Tải bộ phát hành 6.3.0** tại [Releases](https://github.com/pp7803/APIKey/releases) gồm `PPAPIKey.h` và 4 file `.a`:
   - `libPPAPIKey_full.a` (`6.3F`) — Standard Full *(có Anti-Hex ký số, yêu cầu VIP3)*
   - `libPPAPIKey_basic.a` (`6.3B`) — Standard Basic *(gọn nhẹ, không cần bước Anti-Hex)*
   - `libPPAPIKey_compat_full.a` (`6.3FC`) — Compat Full *(tương thích cao, có Anti-Hex ký số, yêu cầu VIP3)*
   - `libPPAPIKey_compat_basic.a` (`6.3BC`) — Compat Basic *(tương thích cao, không cần bước Anti-Hex)*
3. **Tích hợp vào `Makefile` và code tweak** theo [Hướng Dẫn Tích Hợp & API](docs/INTEGRATION.md) (khuyến nghị dùng `loadingWithPayloadC` + rải `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`).
4. **Với bản Full (`6.3F` / `6.3FC`):** sau khi build & strip xong `.dylib`, chạy **`pphash protect`** bằng tool mới rồi mới ký mã `ldid`/`codesign`. Xem chi tiết tại [Hướng Dẫn Anti-Hex](docs/ANTI_HEX.md).

---

### Hỗ Trợ & Bản Quyền

| Kênh | Liên hệ |
| ---- | ------- |
| **Portal developer** | [v5.ppapikey.xyz](https://v5.ppapikey.xyz) |
| **Telegram** | [@pdp7803](https://t.me/pdp7803) |
| **Email** | duyphatpham783@gmail.com |

> **Khuyến nghị:** Tắt tùy chọn **Auto-Ban** trên dashboard trong lúc thử nghiệm nội bộ để tránh tự khóa máy test, và bật lại khi phát hành chính thức.

```
Copyright © 2024–2026 Phát Phạm (@pdp7803). All rights reserved.
```

---

## <a name="english-version"></a>English Version

### Documentation Guides

Documentation is organized into focused guides:

| Guide | Contents |
| ----- | -------- |
| **[Integration & API Reference (`PPAPIKey.h`)](docs/INTEGRATION.md#english-version)** | Theos setup, `Makefile` configuration, v6.3 API reference (`loadingWithPayloadC`, `verifySessionC`, `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`, `loadingC`, `packageData`, …), and full `tweak.mm` templates. |
| **[Library Variants & Anti-Hex Guide](docs/ANTI_HEX.md#english-version)** | Comparison of `6.3B` / `6.3F` / `6.3BC` / `6.3FC`, Ed25519-signed `pphash protect` workflow, required `strip → pphash → ldid/codesign` build order, and Anti-Hex app downloads. |
| **[UI Themes Gallery (13 Themes)](docs/THEMES.md#english-version)** | Previews of all 13 themes across `CHECKKEY`, `ENTERKEY` (+ `UIAL`), and `EXTENSION`. |
| **[Changelog](docs/CHANGELOG.md#english-version)** | Complete release history from `v6.0.0` to `v6.3.0`. |

---

### Release 6.3.0

> **Four release builds:** `6.3B` · `6.3F` · `6.3BC` · `6.3FC`

| Category | Summary |
| -------- | ------- |
| **Ed25519 Signed Responses (v4 Protocol)** | All critical server responses (`package`, `key`, `packagedata`) are signed with **Ed25519** and bound to per-request nonces — preventing fake servers and MITM spoofing. |
| **Strict TLS SPKI Pinning** | Removed trust-on-first-use behavior; enforces standard certificate chain verification with hardcoded SPKI pinning across both main API requests and tamper reporting (Normal & Compat). |
| **Ed25519-Signed Anti-Hex (Full Builds)** | Full-edition integrity hashes are signed by the server via the updated **PPAPIKey Hash Generator / `pphash`**, blocking static binary patches followed by manual hash recalculation. |
| **Caller-Side Bypass Defense (6.3 APIs)** | Added **`loadingWithPayloadC`** (server-delivered payload with automatic RAM zeroization), **`verifySessionC`**, and **`PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`** to enforce active session checks across multiple feature entry points. |
| **Hardened Static & Runtime Protection** | Eliminated sensitive plaintext strings and internal ObjC metadata leaks, strengthened indirect calls on both `arm64` and `arm64e`, added constructor-stripping detection on Full builds, and accelerated integrity hashing with ARMv8 hardware SHA-256. |
| **Active Defense & Auto-Ban** | Silently delivers encrypted, TLS-pinned tamper reports to the server, supporting per-package Auto-Ban and real-time device blocking. |

---

### Quick Start

1. **Install Theos** and register at **[APIKey Portal](https://v5.ppapikey.xyz)** to obtain your `package token`.
2. **Download release 6.3.0** from [Releases](https://github.com/pp7803/APIKey/releases) (`PPAPIKey.h` + 4 `.a` archives):
   - `libPPAPIKey_full.a` (`6.3F`) — Standard Full *(Ed25519 Anti-Hex, VIP3 required)*
   - `libPPAPIKey_basic.a` (`6.3B`) — Standard Basic *(lightweight, no Anti-Hex step)*
   - `libPPAPIKey_compat_full.a` (`6.3FC`) — Compat Full *(high compatibility, Ed25519 Anti-Hex, VIP3 required)*
   - `libPPAPIKey_compat_basic.a` (`6.3BC`) — Compat Basic *(high compatibility, no Anti-Hex step)*
3. **Configure your `Makefile` and tweak code** following the [Integration & API Guide](docs/INTEGRATION.md#english-version) (`loadingWithPayloadC` + `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL` recommended).
4. **For Full builds (`6.3F` / `6.3FC`):** after building and stripping your `.dylib`, run **`pphash protect`** with the updated tool, then sign with `ldid`/`codesign` last. See the [Anti-Hex Guide](docs/ANTI_HEX.md#english-version).

---

### Support & License

| Channel | Contact |
| ------- | ------- |
| **Developer portal** | [v5.ppapikey.xyz](https://v5.ppapikey.xyz) |
| **Telegram** | [@pdp7803](https://t.me/pdp7803) |
| **Email** | duyphatpham783@gmail.com |

> **Recommendation:** Disable **Auto-Ban** in package settings during internal testing to avoid locking your own test devices, and re-enable it for public releases.

```
Copyright © 2024–2026 Phat Pham (@pdp7803). All rights reserved.
```

---

<div align="center">

**APIKey 6.3** · License Authentication & Active Defense Framework for iOS

[Portal](https://v5.ppapikey.xyz) · [Releases](https://github.com/pp7803/APIKey/releases) · [Integration](docs/INTEGRATION.md) · [Anti-Hex](docs/ANTI_HEX.md) · [Themes](docs/THEMES.md) · [Changelog](docs/CHANGELOG.md)

</div>
