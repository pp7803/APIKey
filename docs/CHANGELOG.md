# Lịch Sử Thay Đổi / Changelog (APIKey)

[← Quay lại README](../README.md) · [Tiếng Việt](#phiên-bản-tiếng-việt) · [English](#english-version)

---

## <a name="phiên-bản-tiếng-việt"></a>Phiên Bản Tiếng Việt

<details open>
<summary><strong>v6.3.0</strong> — Ký số Ed25519 toàn diện (v4), TLS SPKI Pinning cứng, Anti-Hex ký số & API chống bypass</summary>

**Build:** `PPAPIKey 6.3B` · `PPAPIKey 6.3F` · `PPAPIKey 6.3BC` · `PPAPIKey 6.3FC`

| Hạng mục | Thay đổi |
| -------- | -------- |
| **Giao thức v4 ký số Ed25519** | Toàn bộ phản hồi trọng yếu (`package`, `key`, `packagedata`) đều được ký số **Ed25519** và ràng buộc theo nonce từng phiên — chặn hoàn toàn giả lập server và MITM mà vẫn tương thích 100% với client cũ. |
| **TLS SPKI Pinning cứng** | Xóa cơ chế tự tin cậy lần đầu (TOFU) và xác thực chuỗi chứng chỉ đầy đủ kết hợp danh sách SPKI pin cứng trên cả luồng chính lẫn luồng báo cáo can thiệp (Normal & Compat). |
| **Anti-Hex ký số Ed25519 (Full)** | Nâng cấp cơ chế toàn vẹn bản Full (`6.3F`/`6.3FC`) hỗ trợ chữ ký Ed25519 từ server qua **PPAPIKey Hash Generator / `pphash`** mới; gắn trực tiếp kết quả toàn vẹn vào luồng thực thi và tối ưu tốc độ băm bằng phần cứng ARMv8 SHA-256. |
| **API chống bỏ qua xác thực** | Thêm `loadingWithPayloadC` (nhận dữ liệu lõi từ server và tự xóa trắng RAM sau callback), `verifySessionC(challenge)` và macro `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL` để kiểm tra phiên tại nhiều điểm tính năng. |
| **Phát hiện xóa Constructor & Siết Anti-Hook** | Bổ sung kiểm tra khởi tạo constructor trên bản Full, đóng các cửa sau bỏ qua bảo vệ runtime và mở rộng kiểm tra hook trên thân hàm. |
| **Chống phân tích tĩnh trên cả `arm64` & `arm64e`** | Xóa sạch chuỗi nhạy cảm dạng plaintext và metadata nội bộ khỏi file `.a`, khắc phục tối ưu trình biên dịch để giữ vững gọi hàm gián tiếp trên cả 2 kiến trúc. |

</details>

<details>
<summary><strong>v6.2.0</strong> — Phòng thủ chủ động, Auto-Ban thiết bị & Âm thanh mới</summary>

**Build:** `PPAPIKey 6.2B` · `PPAPIKey 6.2F` · `PPAPIKey 6.2BC` · `PPAPIKey 6.2FC`

| Hạng mục | Thay đổi |
| -------- | -------- |
| **Thuần C (`PPAPIKey.h`)** | Loại bỏ hoàn toàn cách gọi Objective-C cũ (`[PPAPIKey shared]`, `setToken:`, `loading:`, …) để chống giả mạo lời gọi; chuyển toàn bộ sang các hàm C (`setTokenC`, `loadingC`, `packageData`, …). |
| **Giao thức v3 & Bảo vệ thực thi** | Nâng cấp toàn bộ `loading`, `key`, `package`, `packagedata` lên chuẩn mã hóa mới chống lặp gói tin; ngăn chặn bỏ qua bước kiểm tra để chạy thẳng chức năng chính và tăng cường bảo vệ bản quyền offline. |
| **Tự động báo cáo can thiệp** | Khi phát hiện hành vi crack (hook hàm, gắn trình gỡ lỗi, vượt rào kiểm tra, bật proxy nghe lén hoặc chỉnh sửa file trên bản Full), thư viện âm thầm gửi báo cáo mã hóa về server trước khi thoát ứng dụng. |
| **Server Auto-Ban** | Server tự động đưa thiết bị vi phạm vào danh sách cấm, khóa key liên quan và lưu lịch sử chi tiết. Hỗ trợ bật/tắt **Auto-Ban** riêng cho từng package trên Web Portal & App Mobile. |
| **Chặn thiết bị thời gian thực** | Áp dụng chặn thiết bị bị cấm khi xác thực key và đẩy lệnh khóa tức thì về máy đang sử dụng. |
| **Âm thanh mới & Sửa lỗi** | Thay mới âm thanh khi tải (2 giây), thành công (1 giây), thất bại (1 giây); khắc phục lỗi nhận dữ liệu bị chia nhỏ từ máy chủ. |
| **Tương thích mở rộng** | Hỗ trợ đầy đủ cả `arm64` và `arm64e` cùng 4 biến thể `B`, `F`, `BC`, `FC`. |

</details>

<details>
<summary><strong>v6.1.0</strong> — Theme đầy đủ & bản Custom</summary>

**Build:** `PPAPIKey 6.1.0B` · `PPAPIKey 6.1.0F` · `PPAPIKey 6.1.0BC` · `PPAPIKey 6.1.0FC`

| Hạng mục | Thay đổi |
| -------- | -------- |
| **Theme** | Hoàn thiện ba nhóm Check Key, Enter Key và Extension cho 13 phong cách; Enter Key có thêm lựa chọn UIKit (`UIAL`) |
| **Giao diện** | Làm mới bố cục, hiệu ứng nền, góc card, màu Dark Mode và khả năng hiển thị trên nhiều màn hình |
| **Phân phối** | Thêm bản Basic Custom (`BC`) và Full Custom (`FC`) bên cạnh Basic (`B`) và Full (`F`) tiêu chuẩn |
| **Ổn định** | Cải thiện chuyển tiếp giữa loading, Get UDID, nhập key, cập nhật và thông báo kết quả |

</details>

<details>
<summary><strong>v6.0.5</strong> — Sửa lỗi giao diện (Fix bug UI)</summary>

**Build:** `PPAPIKey 6.0.5B` · `PPAPIKey 6.0.5F`

- Căn giữa Loading HUD khi bật `pp_isHide = ON`; dọn sạch dim background tránh liệt cảm ứng nút khi chuyển modal; chống đè modal offline khi host retry; loại bỏ hiện tượng chớp tắt loading thông tin thiết bị.

</details>

<details>
<summary><strong>v6.0.4</strong> — Tinh chỉnh Glass UI & chính sách âm thanh</summary>

**Build:** `PPAPIKey 6.0.4B` · `PPAPIKey 6.0.4F`

- **UI · Glass:** Blur fullscreen; layout trực tiếp trên nền; OK tím; FA icon; countdown moto; spacing loading/alert.
- **Âm thanh:** Gỡ `enterkey_showing`, `getudid_showing`; giữ haptic.

</details>

<details>
<summary><strong>v6.0.3</strong> — Hệ thống UDID & enter-key PGAM</summary>

**Build:** `PPAPIKey 6.0.3B` · `PPAPIKey 6.0.3F`

- Giao diện Get UDID · theme nhập key **PGAM** · thêm âm thanh giao diện · lớp anti-crack · sửa lỗi overlay `.tipa`.

</details>

<details>
<summary><strong>v6.0.2</strong> — Theme nhập key & hiệu năng</summary>

**Build:** `PPAPIKey 6.0.2B` · `PPAPIKey 6.0.2F`

- Làm lại giao diện nhập key và alert xác thực trên mọi theme; engine **UIAL** và **GLASS**; sửa lỗi CPU cao / UUID/UDID.

</details>

<details>
<summary><strong>v6.0.1</strong> — Polish HUD theo theme</summary>

**Build:** `PPAPIKey 6.0.1B` · `PPAPIKey 6.0.1F`

- Hoàn thiện HUD cho `CST`, `JG`, `MBP`, `SCL`, `Minecraft`, `Glass`.

</details>

<details>
<summary><strong>v6.0.0</strong> — Viết lại lớn</summary>

- Kiến trúc tweak / core tách biệt · C Bridge API · thư viện kép (`basic` / `full`) · iOS tối thiểu **14.0** · **gnu++17**.

</details>

---

## <a name="english-version"></a>English Version

<details open>
<summary><strong>v6.3.0</strong> — Ed25519 Signed Protocol (v4), Strict TLS SPKI Pinning, Signed Anti-Hex & Caller-Side Bypass APIs</summary>

**Builds:** `PPAPIKey 6.3B` · `PPAPIKey 6.3F` · `PPAPIKey 6.3BC` · `PPAPIKey 6.3FC`

| Area | Changes |
| ---- | ------- |
| **Ed25519 Signed v4 Protocol** | All critical responses (`package`, `key`, `packagedata`) are now signed with **Ed25519** and bound to per-session nonces — eliminating fake-server and MITM spoofing while keeping full backward compatibility for existing clients. |
| **Strict TLS SPKI Pinning** | Removed trust-on-first-use (TOFU) fallback; enforced standard certificate chain verification and hardcoded SPKI pinning across both main requests and tamper reporting (Normal & Compat). |
| **Ed25519-Signed Anti-Hex (Full)** | Upgraded Full-edition (`6.3F`/`6.3FC`) integrity checks to verify server-issued Ed25519 signatures via the updated **PPAPIKey Hash Generator / `pphash`**, coupled directly into execution paths and accelerated with ARMv8 hardware SHA-256. |
| **Caller-Side Bypass Defense APIs** | Added `loadingWithPayloadC` (server-delivered payload with automatic RAM zeroization), `verifySessionC(challenge)`, and `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL` to enforce session checks across multiple feature call sites. |
| **Constructor & Anti-Hook Hardening** | Added constructor-stripping detection on Full builds, closed runtime guard bypass paths, and expanded function-body hook verification. |
| **Static Analysis Hardening (`arm64` & `arm64e`)** | Eliminated plaintext sensitive strings and internal ObjC metadata leaks from distributed `.a` archives and reinforced indirect calls across both architectures. |

</details>

<details>
<summary><strong>v6.2.0</strong> — Active Defense, Server Auto-Ban & Refreshed Audio</summary>

**Builds:** `PPAPIKey 6.2B` · `PPAPIKey 6.2F` · `PPAPIKey 6.2BC` · `PPAPIKey 6.2FC`

- Removed legacy Objective-C wrapper (`[PPAPIKey shared]`) in favor of 100% pure C functions in `PPAPIKey.h`.
- Upgraded to v3 encrypted transport with anti-replay protection, silent encrypted tamper reporting, server Auto-Ban, and real-time device blocking.
- Refreshed built-in sound effects (loading 2s, success 1s, failure 1s) and fixed split-packet handling.

</details>

<details>
<summary><strong>v6.1.0</strong> — Complete Themes & Compat Builds</summary>

**Builds:** `PPAPIKey 6.1.0B` · `PPAPIKey 6.1.0F` · `PPAPIKey 6.1.0BC` · `PPAPIKey 6.1.0FC`

- Completed 13 styles across Check Key, Enter Key (+ `UIAL`), and Extension; introduced Compat (`BC`/`FC`) editions.

</details>

<details>
<summary><strong>v6.0.0 – v6.0.5</strong> — Major Rewrite & Polish</summary>

- Decoupled tweak/core architecture, dual `basic`/`full` archives, iOS 14.0+ & `gnu++17`, Glass & UIAL engines, Get UDID flow, PGAM theme, and HUD/modal stability fixes.

</details>

---

[← Back to README](../README.md)
