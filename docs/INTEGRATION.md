# Hướng Dẫn Tích Hợp & Tài Liệu API (`PPAPIKey.h` — v6.3)

[← Quay lại README](../README.md) · [Tiếng Việt](#phiên-bản-tiếng-việt) · [English](#english-version) · [Anti-Hex Guide](ANTI_HEX.md)

---

## <a name="phiên-bản-tiếng-việt"></a>Phiên Bản Tiếng Việt

### Mục Lục
- [1. Yêu Cầu Hệ Thống](#1-yêu-cầu-hệ-thống)
- [2. Cài Đặt & Cấu Hình Makefile](#2-cài-đặt--cấu-hình-makefile)
- [3. Giao Diện `PPAPIKey.h` (v6.3)](#3-giao-diện-ppapikeyh-v63)
- [4. Hướng Dẫn Sử Dụng Các Hàm Mới 6.3](#4-hướng-dẫn-sử-dụng-các-hàm-mới-63)
  - [4.1 `loadingWithPayloadC`](#41-loadingwithpayloadc--tải-dữ-liệu-lõi-từ-server)
  - [4.2 `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL`](#42-pp_require_active_session_or_fail--rải-chốt-kiểm-tra-phiên)
  - [4.3 `verifySessionC`](#43-verifysessionc--kiểm-tra-tùy-biến--trộn-dữ-liệu)
- [5. Các Hàm Cơ Bản & Quản Lý Key](#5-các-hàm-cơ-bản--quản-lý-key)
- [6. Template `tweak.mm` Hoàn Chỉnh](#6-template-tweakmm-hoàn-chỉnh)
- [7. Bảng Thay Đổi API (5.7 / 6.0 → 6.3)](#7-bảng-thay-đổi-api-57--60--63)

---

### 1. Yêu Cầu Hệ Thống

| Thành Phần       | Phiên Bản                |
| ---------------- | ------------------------ |
| **Nền Tảng**     | iOS 14.0+                |
| **Kiến Trúc**    | `arm64`, `arm64e`        |
| **Build System** | Theos                    |
| **Chuẩn C++**    | `gnu++17` / `c++17`      |
| **Ngôn Ngữ**     | Objective-C / C / C++    |

---

### 2. Cài Đặt & Cấu Hình Makefile

Cài Theos (nếu chưa có):

```bash
# macOS
brew install theos
# Hoặc xem: https://theos.dev/docs/installation
```

Đặt `PPAPIKey.h` và **1 trong 4 file `.a`** vào thư mục dự án, sau đó khai báo trong `Makefile`:

```makefile
ARCHS = arm64 arm64e
TARGET = iphone:clang:latest:14.0

TWEAK_NAME = YourTweak

$(TWEAK_NAME)_FRAMEWORKS = UIKit AVFoundation Foundation SystemConfiguration SafariServices AudioToolbox Accelerate

# Chọn 1 biến thể APIKey 6.3 phù hợp:
$(TWEAK_NAME)_LDFLAGS += libPPAPIKey_full.a            # Standard Full (Anti-Hex ký số, VIP3)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_basic.a         # Standard Basic (không cần Anti-Hex)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_compat_full.a   # Compat Full (tương thích cao, Anti-Hex, VIP3)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_compat_basic.a  # Compat Basic (tương thích cao)

$(TWEAK_NAME)_CCFLAGS = -std=gnu++17 -Wno-deprecated-declarations -Wno-unused-variable
$(TWEAK_NAME)_FILES = tweak.mm

include $(THEOS_MAKE_PATH)/tweak.mk
```

> **Lưu ý với bản Full (`libPPAPIKey_full.a` / `libPPAPIKey_compat_full.a`):** Sau khi build ra `.dylib`, bạn **bắt buộc** chạy bước `pphash protect` trước khi ký `ldid`/`codesign`. Xem chi tiết tại [ANTI_HEX.md](ANTI_HEX.md).

---

### 3. Giao Diện `PPAPIKey.h` (v6.3)

`PPAPIKey.h` cung cấp C Bridge thuần, dùng được từ Objective-C, Objective-C++ hoặc C/C++ (`-fblocks`):

```c
#import <Foundation/Foundation.h>
#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

void setTokenC(const char *_Nullable token);
void setENC(int enable);  // 1 = English, 0 = Tiếng Việt
void setVerC(const char *_Nullable ver);

// Cổng xác thực cơ bản (giữ tương thích ngược)
void loadingC(void (^_Nonnull execute)(void));

// [MỚI 6.3] Xác thực Ed25519 + tải dữ liệu lõi từ server, tự xóa trắng RAM sau khi execute() trả về
void loadingWithPayloadC(void (^_Nonnull execute)(const uint8_t *_Nullable payload, size_t len));

// [MỚI 6.3] Kiểm tra challenge-response phiên hoạt động + toàn vẹn runtime (trả 0 nếu chưa auth hoặc bị tamper)
uint64_t verifySessionC(uint64_t challenge);

// Lấy dữ liệu package (version hỗ trợ 1 hoặc 2; khuyến nghị 2)
void packageData(int version, void (^_Nonnull completion)(id _Nullable data));

// Thông tin key & thiết bị
const char *getDeviceKeyC(void);
const char *getKeyExpireC(void);
const char *getKeyAmountC(void);
const char *getDeviceIDC(void);
const char *getAppBundleC(void);

// Quản lý key
void exitKeyC(void (^_Nonnull completion)(BOOL success));
void copyKeyC(void (^_Nonnull completion)(BOOL success));

#ifdef __cplusplus
}
#endif

// [MỚI 6.3] Rải macro này vào nhiều hàm tính năng với mỗi nơi một salt_u64 khác nhau
#define PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(salt_u64, on_fail_stmt)                                      \
    do                                                                                                 \
    {                                                                                                  \
        uint64_t _pp_sess_ch = (uint64_t)(salt_u64) ^ ((uint64_t)(uintptr_t)&_pp_sess_ch);             \
        uint64_t _pp_sess_exp = ((_pp_sess_ch ^ 0x9E3779B97F4A7C15ULL) * 0xBF58476D1CE4E5B9ULL) | 1ULL; \
        if (verifySessionC(_pp_sess_ch) != _pp_sess_exp)                                               \
        {                                                                                              \
            on_fail_stmt;                                                                              \
        }                                                                                              \
    } while (0)
```

---

### 4. Hướng Dẫn Sử Dụng Các Hàm Mới 6.3

#### 4.1 `loadingWithPayloadC` — Tải dữ liệu lõi từ server

**Vì sao nên dùng thay `loadingC`?**  
Với `loadingC` truyền thống, nếu toàn bộ offset game / khóa giải mã / cấu hình nằm sẵn trong code của bạn, kẻ gian có thể sửa lệnh gọi `loadingC` để nhảy thẳng vào code chính. Với `loadingWithPayloadC`, dữ liệu cốt lõi được giữ trên server (**Portal → Package → Package Data**) và chỉ được trả về sau khi xác thực chữ ký **Ed25519** thành công.

**Bước 1 — Cấu hình Package Data trên [APIKey Portal](https://v5.ppapikey.xyz):**
Ví dụ lưu chuỗi JSON chứa các offset/config quan trọng:
```json
{
  "offset_speed": "0x1A2B3C4",
  "offset_aim": "0x2B3C4D8"
}
```

**Bước 2 — Gọi `loadingWithPayloadC` trong tweak:**
```objective-c
#import "PPAPIKey.h"

static uintptr_t g_offsetSpeed = 0;
static uintptr_t g_offsetAim   = 0;
static BOOL      g_configReady = NO;

static void startMyTweak(void) {
    setTokenC("your_package_token_here");
    setENC(0);       // 0 = Tiếng Việt, 1 = English
    setVerC("1.0");

    loadingWithPayloadC(^(const uint8_t *payload, size_t len) {
        // 1. Luôn kiểm tra NULL/rỗng (xảy ra khi package chưa có Package Data hoặc lỗi tải)
        if (!payload || len == 0) {
            return;
        }

        // 2. Parse dữ liệu NGAY TRONG block này
        NSData *jsonData = [NSData dataWithBytes:payload length:len];
        NSDictionary *cfg = [NSJSONSerialization JSONObjectWithData:jsonData options:0 error:nil];
        if (![cfg isKindOfClass:[NSDictionary class]]) {
            return;
        }

        NSString *speedHex = cfg[@"offset_speed"];
        NSString *aimHex   = cfg[@"offset_aim"];
        if (speedHex.length == 0 || aimHex.length == 0) {
            return;
        }

        g_offsetSpeed = (uintptr_t)strtoull(speedHex.UTF8String, NULL, 16);
        g_offsetAim   = (uintptr_t)strtoull(aimHex.UTF8String, NULL, 16);
        g_configReady = YES;

        // 3. Khởi tạo menu / hook với dữ liệu vừa nhận
        setupMenuAndHooks(g_offsetSpeed, g_offsetAim);
    });
}
```

> **Quy tắc bắt buộc khi dùng `loadingWithPayloadC`:**
> - **Không lưu con trỏ `payload` để dùng sau block:** ngay khi callback kết thúc, bộ nhớ `payload` bị **xóa trắng (`zeroize`) và giải phóng (`free`)**. Hãy parse hoặc copy dữ liệu cần thiết ngay bên trong callback.
> - **Thread:** block `execute` luôn được gọi trên **main thread** (an toàn cho UIKit).
> - **Thứ tự gọi:** luôn gọi `setTokenC`, `setENC`, `setVerC` **trước** `loadingWithPayloadC`.

---

#### 4.2 `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL` — Rải chốt kiểm tra phiên

Macro này kiểm tra đồng thời: trạng thái đã xác thực, không có dấu hiệu tamper/hook, toàn vẹn `__TEXT` + chữ ký Ed25519 (`SECURE_HASH_SIG`), và trạng thái constructor (trên bản Full). Nếu bất kỳ điều kiện nào sai, nó thực thi ngay `on_fail_stmt`.

Hãy **rải trực tiếp vào 3–5 hàm tính năng quan trọng**, mỗi nơi dùng một số **`salt_u64` 64-bit khác nhau**:

```objective-c
// 1. Hàm void (ví dụ: mở menu)
void openModMenu(void) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x1F4A7C2E9B830511ULL, return;);
    showFloatingMenu();
}

// 2. Hàm trả về giá trị (ví dụ: bật tính năng)
BOOL enableSpeedHack(float multiplier) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x8C3D91F042A67E53ULL, return NO;);
    if (!g_configReady || g_offsetSpeed == 0) return NO;
    applySpeedPatch(g_offsetSpeed, multiplier);
    return YES;
}

// 3. Trong hàm hook (trả về hành vi gốc nếu fail)
static float (*orig_getMoveSpeed)(void *self);
static float hook_getMoveSpeed(void *self) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x55E90B24C7138AD7ULL, return orig_getMoveSpeed(self););
    return orig_getMoveSpeed(self) * g_speedMultiplier;
}

// 4. Khi cần chạy nhiều lệnh lúc fail (bọc bằng { ... })
void applyAimbotStep(void) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x9A21F46B0D8E3C19ULL, {
        g_aimEnabled = NO;
        return;
    });
    runAimbot(g_offsetAim);
}
```

> **Lưu ý tránh sai lầm phổ biến:**
> - ❌ **Không gom macro vào 1 hàm wrapper chung** kiểu `BOOL isLicensed()` rồi gọi lại ở mọi nơi — kẻ gian chỉ cần patch 1 hàm đó thành `return YES`.
> - ❌ **Không gọi trước khi `loadingWithPayloadC` / `loadingC` xác thực xong.**
> - ✅ An toàn trên **mọi thread**. Trong render loop 60–120 FPS, nên gọi định kỳ (ví dụ mỗi 60–120 frame) để giữ hiệu năng mượt.

---

#### 4.3 `verifySessionC` — Kiểm tra tùy biến & trộn dữ liệu

Dùng trực tiếp khi bạn viết bằng **Swift** hoặc muốn **trộn trực tiếp kết quả xác thực vào phép tính offset** (kể cả cracker bỏ qua lệnh `if`, địa chỉ vẫn tính ra sai):

```c
// Trộn kết quả verifySessionC vào offset (Data-Flow Coupling)
static inline uintptr_t resolveProtectedOffset(uintptr_t rawOffset, uint64_t salt) {
    uint64_t ch  = salt ^ ((uint64_t)(uintptr_t)&ch);
    uint64_t exp = ((ch ^ 0x9E3779B97F4A7C15ULL) * 0xBF58476D1CE4E5B9ULL) | 1ULL;
    uint64_t got = verifySessionC(ch);
    // Phiên sạch: (got ^ exp) == 0 -> đúng rawOffset
    // Chưa auth / bị tamper: got == 0 -> offset bị lệch thành địa chỉ rác
    return rawOffset ^ (uintptr_t)(got ^ exp);
}
```

Ví dụ gọi từ **Swift**:
```swift
func isSessionValid(salt: UInt64) -> Bool {
    var local: UInt64 = 0
    let addr = withUnsafePointer(to: &local) { UInt64(UInt(bitPattern: $0)) }
    let ch = salt ^ addr
    let expected = ((ch ^ 0x9E3779B97F4A7C15) &* 0xBF58476D1CE4E5B9) | 1
    return verifySessionC(ch) == expected
}
```

---

### 5. Các Hàm Cơ Bản & Quản Lý Key

#### Xác thực cơ bản (`loadingC` — tương thích ngược)
```objective-c
setTokenC("your_package_token_here");
setENC(0);
setVerC("1.0");

loadingC(^{
    NSLog(@"[APIKey] Xác thực thành công");
});
```

#### Lấy dữ liệu package (`packageData`)
```objective-c
// version = 1 (tiêu chuẩn) hoặc 2 (khuyến nghị — giao thức v4 ký Ed25519 + chống phát lại)
packageData(2, ^(id _Nullable data) {
    if (data) {
        NSLog(@"[APIKey] Package data: %@", data);
    }
});
```

#### Đọc thông tin thiết bị & key
```objective-c
// Lưu ý: các hàm const char * trả về buffer tạm — copy sang NSString nếu cần giữ lâu dài
const char *key    = getDeviceKeyC();
const char *expire = getKeyExpireC();
const char *amount = getKeyAmountC();
const char *udid   = getDeviceIDC();
const char *bundle = getAppBundleC();
```

#### Sao chép & Đăng xuất key (`copyKeyC` / `exitKeyC`)
```objective-c
copyKeyC(^(BOOL success) {
    NSLog(@"[APIKey] Copy key: %@", success ? @"OK" : @"FAIL");
});

exitKeyC(^(BOOL success) {
    NSLog(@"[APIKey] Exit key: %@", success ? @"OK" : @"FAIL");
});
```

---

### 6. Template `tweak.mm` Hoàn Chỉnh

```objective-c
#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>
#include <CoreFoundation/CoreFoundation.h>
#import "PPAPIKey.h"

static uintptr_t g_offsetMain = 0;
static BOOL      g_ready      = NO;

static void onTapFeatureButton(void) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x3B7E19C4A02D5F61ULL, {
        g_ready = NO;
        return;
    });
    if (!g_ready || g_offsetMain == 0) return;
    // Thực thi tính năng với g_offsetMain...
}

static void launch_callback(CFNotificationCenterRef __unused c,
                            void *__unused o,
                            CFStringRef __unused n,
                            const void *__unused obj,
                            CFDictionaryRef __unused ui)
{
    dispatch_async(dispatch_get_main_queue(), ^{
        setTokenC("your_package_token_here");
        setENC(0);
        setVerC("1.0");

        loadingWithPayloadC(^(const uint8_t *payload, size_t len) {
            if (!payload || len == 0) return;

            NSData *raw = [NSData dataWithBytes:payload length:len];
            NSDictionary *cfg = [NSJSONSerialization JSONObjectWithData:raw options:0 error:nil];
            if (![cfg isKindOfClass:[NSDictionary class]]) return;

            NSString *hex = cfg[@"offset_main"];
            if (hex.length == 0) return;

            g_offsetMain = (uintptr_t)strtoull(hex.UTF8String, NULL, 16);
            g_ready = YES;

            PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x74D2E81A9F05C3B9ULL, return;);
            // Khởi tạo menu / cài đặt hook tại đây
        });
    });
}

__attribute__((constructor))
static void tweak_init(void)
{
    CFNotificationCenterAddObserver(
        CFNotificationCenterGetLocalCenter(),
        NULL,
        launch_callback,
        (CFStringRef)UIApplicationDidFinishLaunchingNotification,
        NULL,
        CFNotificationSuspensionBehaviorDeliverImmediately
    );
}
```

---

### 7. Bảng Thay Đổi API (5.7 / 6.0 → 6.3)

| API cũ (5.7 / 6.0 ObjC) | API 6.3 (Thuần C) | Ghi Chú |
| ----------------------- | ----------------- | ------- |
| `sharedInstance` / `shared` | *Đã loại bỏ (từ 6.2)* | Gọi thẳng hàm C trong `PPAPIKey.h` |
| `setToken:` / `setEN:` / `setVer:` | `setTokenC`, `setENC`, `setVerC` | Chuẩn C thuần |
| `loading:` | `loadingC(execute)` | Giữ tương thích ngược |
| — | **`loadingWithPayloadC(execute)`** | **[Mới 6.3]** Nhận payload từ server + tự xóa trắng RAM |
| — | **`verifySessionC(challenge)`** | **[Mới 6.3]** Kiểm tra phiên & toàn vẹn theo challenge-response |
| — | **`PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(...)`** | **[Mới 6.3]** Macro rải chốt bảo vệ vào từng hàm tính năng |
| `packageData:` | `packageData(version, cb)` | `version` chỉ hỗ trợ `1` hoặc `2` |
| `getDeviceKey` / `getDeviceID` | `getDeviceKeyC()` / `getDeviceIDC()` | Kèm `getKeyExpireC`, `getKeyAmountC`, `getAppBundleC` |
| `exitKey` / `copyKey` | `exitKeyC(cb)` / `copyKeyC(cb)` | Trả kết quả qua `BOOL success` |

---

## <a name="english-version"></a>English Version

### 1. Requirements

| Component        | Version               |
| ---------------- | --------------------- |
| **Platform**     | iOS 14.0+             |
| **Architecture** | `arm64`, `arm64e`     |
| **Build System** | Theos                 |
| **C++ Standard** | `gnu++17` / `c++17`   |
| **Language**     | Objective-C / C / C++ |

---

### 2. Installation & Makefile Setup

```makefile
ARCHS = arm64 arm64e
TARGET = iphone:clang:latest:14.0

TWEAK_NAME = YourTweak

$(TWEAK_NAME)_FRAMEWORKS = UIKit AVFoundation Foundation SystemConfiguration SafariServices AudioToolbox Accelerate

# Choose one APIKey 6.3 archive:
$(TWEAK_NAME)_LDFLAGS += libPPAPIKey_full.a            # Standard Full (Ed25519 Anti-Hex, VIP3)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_basic.a         # Standard Basic (no Anti-Hex step)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_compat_full.a   # Compat Full (high compatibility, Anti-Hex, VIP3)
# $(TWEAK_NAME)_LDFLAGS += libPPAPIKey_compat_basic.a  # Compat Basic (high compatibility)

$(TWEAK_NAME)_CCFLAGS = -std=gnu++17 -Wno-deprecated-declarations -Wno-unused-variable
$(TWEAK_NAME)_FILES = tweak.mm

include $(THEOS_MAKE_PATH)/tweak.mk
```

> **Note for Full builds:** You must run `pphash protect` before signing (`ldid`/`codesign`). See [ANTI_HEX.md](ANTI_HEX.md#english-version).

---

### 3. New Security APIs in 6.3

#### `loadingWithPayloadC` — Data-Dependent Execution

Runs the full Ed25519-verified authentication flow, fetches your package's **Package Data** (configured on [APIKey Portal](https://v5.ppapikey.xyz)), passes the decrypted bytes to your block on the **main thread**, and **immediately zeroizes and frees the buffer** once your block returns.

```objective-c
setTokenC("your_package_token_here");
setENC(1); // 1 = English, 0 = Vietnamese
setVerC("1.0");

loadingWithPayloadC(^(const uint8_t *payload, size_t len) {
    if (!payload || len == 0) return;

    NSData *raw = [NSData dataWithBytes:payload length:len];
    NSDictionary *cfg = [NSJSONSerialization JSONObjectWithData:raw options:0 error:nil];
    if (![cfg isKindOfClass:[NSDictionary class]]) return;

    // Parse offsets / keys / feature config immediately inside the callback.
    // Do NOT retain the raw `payload` pointer — it is zeroized right after return.
    initFeaturesFromConfig(cfg);
});
```

#### `PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(salt_u64, on_fail_stmt)`

Drop this macro directly into 3–5 core feature functions (menu toggle, hooks, feature handlers) with a **different 64-bit `salt_u64`** at each site:

```objective-c
void openModMenu(void) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x1F4A7C2E9B830511ULL, return;);
    showFloatingMenu();
}

BOOL enableFeature(void) {
    PP_REQUIRE_ACTIVE_SESSION_OR_FAIL(0x8C3D91F042A67E53ULL, return NO;);
    return runFeature();
}
```

- Do **not** wrap the macro inside a single shared `isLicensed()` helper (an attacker could patch that one function).
- Do **not** call it before `loadingWithPayloadC` / `loadingC` finishes authentication.
- Thread-safe across UI and game threads (in 60–120 FPS render loops, check periodically every ~60–120 frames).

#### `verifySessionC(uint64_t challenge)`

Returns `((challenge ^ 0x9E3779B97F4A7C15ULL) * 0xBF58476D1CE4E5B9ULL) | 1ULL` when the session and binary integrity are valid, or `0ULL` otherwise. Use directly from Swift or fold `(verifySessionC(ch) ^ expected)` into address/offset math for caller-side data-flow coupling.

---

### 4. Legacy-Compatible & Utility APIs

- `loadingC(^{ ... })` — Backward-compatible entry gate (no payload argument).
- `packageData(2, ^(id data) { ... })` — Fetches package data (`version` accepts `1` or `2`; `2` recommended).
- `getDeviceKeyC()`, `getKeyExpireC()`, `getKeyAmountC()`, `getDeviceIDC()`, `getAppBundleC()` — Return temporary C strings (copy into `NSString` if retained).
- `copyKeyC(^(BOOL success){ ... })` and `exitKeyC(^(BOOL success){ ... })` — Copy or clear the active key.

---

[← Back to README](../README.md) · [Anti-Hex Guide →](ANTI_HEX.md#english-version)
