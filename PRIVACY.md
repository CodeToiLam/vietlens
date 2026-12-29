# Chính sách quyền riêng tư / Privacy Policy — VietLens

*Cập nhật lần cuối / Last updated: 29/12/2026*

Tài liệu này mô tả chính xác cách tiện ích **VietLens: Dịch Web & Truyện Tranh** (`VietLens`) xử lý dữ liệu và sử dụng từng quyền trong `manifest.json`. Nhà phát triển (**CodeToiLam**) không thu thập, không bán, không chia sẻ dữ liệu duyệt web và không chèn quảng cáo hay mã theo dõi.

---

## Tiếng Việt

### 1. Dữ liệu lưu cục bộ trên trình duyệt (`storage`)
Các dữ liệu sau chỉ được lưu trên thiết bị của bạn thông qua `chrome.storage.local` và `IndexedDB`:
- Tùy chọn hiển thị, ngôn ngữ, chế độ dịch web/truyện, danh sách tên miền tự dịch.
- Từ điển riêng do bạn tự nhập (`glossary`), ngữ cảnh chương/sổ nhân vật tạm thời.
- Bộ nhớ đệm bản dịch cục bộ (cache) và bộ đếm hạn ngạch ảnh miễn phí (chỉ dùng nếu bạn chủ động bật mục kiểm tra bản quyền).
- Mã API Key riêng (Gemini, OpenRouter, Groq, DeepSeek, Anthropic, Cloud Vision hoặc endpoint tùy chỉnh) và mã bản quyền/ID thiết bị ngẫu nhiên nếu bạn nhập vào mục Cài đặt.

### 2. Dữ liệu chỉ gửi ra ngoài khi bạn sử dụng tính năng tương ứng
- **Google Translate (`https://translate.googleapis.com`):** Mặc định được dùng cho dịch ảnh (`Google Translate`) hoặc khi bạn chọn `Google Translate` ở tab Trang web (và dự phòng khi bật fallback). Chỉ văn bản/đoạn chữ OCR cần dịch được gửi tới Google Translate. Khi bạn chọn **Offline** ở cả hai tab, không có văn bản hay ảnh nào được gửi ra ngoài.
- **API Key AI riêng (BYOK):** Chỉ khi bạn tự dán API Key và chọn chế độ **AI (Key riêng)**, nội dung cần dịch mới được gửi trực tiếp từ trình duyệt của bạn tới đúng nhà cung cấp bạn đã chọn:
  - Google Gemini (`https://generativelanguage.googleapis.com`)
  - OpenRouter (`https://openrouter.ai`)
  - Groq (`https://api.groq.com`)
  - DeepSeek (`https://api.deepseek.com`)
  - Anthropic Claude (`https://api.anthropic.com`)
  - Google Cloud Vision (`https://vision.googleapis.com`, tùy chọn)
  - Hoặc địa chỉ OpenAI-compatible / LLM cục bộ do chính bạn cấu hình.
- **Tải thêm mô hình OCR tùy chọn:** Nếu bạn tự bấm nút **Tải** cho các mô hình OCR không đi kèm sẵn (ngoài `PP-OCRv5` cục bộ), tiện ích sẽ tải tệp mô hình từ GitHub (`media.githubusercontent.com` / `raw.githubusercontent.com`, kho `PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models`) và lưu vào bộ nhớ cục bộ của trình duyệt.
- **Kiểm tra bản quyền (mặc định TẮT):** Tính năng `enableProLicense` mặc định đang tắt. Chỉ khi bạn chủ động bật công tắc kiểm tra bản quyền, nhập URL máy chủ và License Key, mã khóa cùng ID thiết bị ngẫu nhiên mới được gửi tới máy chủ xác thực đó.
- **Không qua máy chủ trung gian của nhà phát triển:** Ở chế độ Offline, Google Translate và AI (Key riêng), dữ liệu không đi qua bất kỳ máy chủ nào của CodeToiLam.

### 3. Giải thích từng quyền trong `manifest.json`
| Quyền | Mục đích sử dụng thực tế |
| --- | --- |
| `storage` | Lưu cài đặt, từ điển riêng, cache bản dịch, sổ nhân vật, tên miền tự dịch và API Key cục bộ trên máy. |
| `activeTab` | Đọc URL tab hiện tại và chụp vùng hiển thị (`captureVisibleTab`) khi người dùng chủ động dịch ảnh bị chặn tải trực tiếp. |
| `contextMenus` | Thêm 2 mục chuột phải: dịch ảnh đang chọn và bật/tắt dịch trang hiện tại. |
| `scripting` | Nạp lại content script khi cần trên các tab mở sẵn trước lúc cài/tải lại tiện ích. |
| `offscreen` | Chạy nhận diện chữ OCR (PP-OCRv5 / Tesseract WASM) và API `TextDetector`/`Translator` của trình duyệt trong Offscreen Document (do MV3 service worker không có DOM/Canvas). |
| `nativeMessaging` | Giao tiếp tùy chọn với tiện ích phụ trợ Windows Native OCR (`com.vietlens.ocr`) do người dùng tự cài đặt để tăng tốc OCR offline. Không hoạt động nếu bạn không cài. |
| `declarativeNetRequestWithHostAccess` | Đặt tạm header `Referer` theo phiên (`updateSessionRules`) khi tải ảnh truyện/sản phẩm bạn đang xem từ các CDN chặn hotlink (như `pximg.net`, `sinaimg.cn` hoặc CDN cùng trang). |
| `host_permissions: <all_urls>` | Cho phép dịch văn bản, dịch ảnh và tự dịch theo tên miền trên bất kỳ trang web nào bạn mở (không thể liệt kê trước mọi website hoặc CDN ảnh). |

### 4. Liên hệ & thay đổi chính sách
Mọi cập nhật đối với chính sách này sẽ được công bố tại trang GitHub repository: `https://github.com/CodeToiLam/vietlens`.
Nếu có câu hỏi về quyền riêng tư, vui lòng mở Issue tại `https://github.com/CodeToiLam/vietlens/issues`.

---

## English

### 1. Data Stored Locally on Your Device (`storage`)
VietLens stores the following strictly on your device using `chrome.storage.local` and `IndexedDB`:
- Display, reading-style, language, and image translation preferences, plus auto-translate domains.
- Your custom glossary, temporary chapter context/character ledger, and local translation cache.
- Optional daily image counter (only active if license verification is turned on).
- Optional user-supplied API keys (Gemini, OpenRouter, Groq, DeepSeek, Anthropic, Cloud Vision, or custom OpenAI-compatible URL) and optional license key / random local `deviceId`.

### 2. When Data Leaves Your Device
- **Google Translate (`https://translate.googleapis.com`):** Used by default for image translation (`Google Translate`) and optionally for web pages (or fallback when enabled). Only the text/OCR segments being translated are sent. When set to **Offline** on both tabs, no page text or image leaves your device.
- **Bring-Your-Own AI Key (BYOK):** Only when you enter your own API key and select **AI (Key riêng)** does VietLens send content directly from your browser to the provider you chose (`generativelanguage.googleapis.com`, `openrouter.ai`, `api.groq.com`, `api.deepseek.com`, `api.anthropic.com`, `vision.googleapis.com`, or your custom endpoint).
- **Optional OCR Model Downloads:** Only when you explicitly click **Download** for a non-bundled OCR tier (beyond the bundled local `PP-OCRv5`), model weights are fetched from `media.githubusercontent.com` / `raw.githubusercontent.com` (`PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models`) and cached locally.
- **Optional License Verification (OFF by default):** License checking is disabled by default (`enableProLicense: false`). Only if you explicitly enable it and provide a server URL and license key are that key and a random `deviceId` sent to that server.
- **No developer tracking or telemetry:** CodeToiLam does not collect analytics, browsing history, or ad-targeting data, does not sell user data, and does not execute remote code.

### 3. Manifest Permissions Mapping
| Permission | Exact Usage |
| --- | --- |
| `storage` | Stores preferences, custom glossary, translation cache, character ledger, auto-translate domains, and optional API keys locally. |
| `activeTab` | Reads the active tab URL and uses `captureVisibleTab` fallback when translating user-requested images blocked from direct fetch. |
| `contextMenus` | Adds two right-click menu actions: translate this image and toggle page translation. |
| `scripting` | Injects content scripts when needed on tabs opened before installation or reload. |
| `offscreen` | Runs on-device OCR (PP-OCRv5 / Tesseract WASM) and browser `TextDetector`/`Translator` APIs because MV3 service workers lack DOM/Canvas. |
| `nativeMessaging` | Optionally communicates with a user-installed local Windows OCR helper (`com.vietlens.ocr`) for faster offline OCR. Inactive unless installed. |
| `declarativeNetRequestWithHostAccess` | Temporarily adds session-scoped `Referer` rules to fetch images the user is viewing from CDNs with hotlink protection (e.g., `pximg.net`, `sinaimg.cn`). |
| `host_permissions: <all_urls>` | Required so users can translate text and images on any website and load cross-origin comic images they view; target websites cannot be enumerated in advance. |

### 4. Contact & Updates
Policy updates are published at `https://github.com/CodeToiLam/vietlens`. For privacy inquiries, please open an issue at `https://github.com/CodeToiLam/vietlens/issues`.
