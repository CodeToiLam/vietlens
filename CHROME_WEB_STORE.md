# Chrome Web Store Listing — VietLens

> Bộ nội dung copy-paste sẵn cho từng ô trên **Chrome Web Store Developer Dashboard**. Mọi giới hạn ký tự đã được kiểm tra từ nguồn cấu hình chung `brand.json` / `VietLensExtension/manifest.json`.

---

## 1. Thông tin cơ bản (Store Listing)

| Ô trên Dashboard | Giới hạn | Giá trị dán sẵn |
| --- | --- | --- |
| **Title (`name`)** | ≤ 45 ký tự (khuyến nghị) | `VietLens: Dịch Web & Truyện Tranh` *(33/45)* |
| **Short Name (`short_name`)** | ≤ 12 ký tự | `VietLens` *(8/12)* |
| **Summary (`description`)** | ≤ 132 ký tự | `Dịch trang web và truyện tranh Trung, Nhật, Anh sang tiếng Việt. Hỗ trợ dịch song ngữ, đọc offline và tinh chỉnh bằng AI.` *(121/132)* |
| **Category** | — | `Productivity` *(hoặc `Tools`)* |
| **Language** | — | `Vietnamese` *(Tiếng Việt)* |
| **Homepage URL** | — | `https://github.com/CodeToiLam/vietlens` |
| **Support URL** | — | `https://github.com/CodeToiLam/vietlens/issues` |
| **Privacy Policy URL** | Bắt buộc | `https://codetoilam.github.io/vietlens/PRIVACY` |
| **Terms of Use URL** | Tùy chọn | `https://codetoilam.github.io/vietlens/TERMS` |
| **Package ZIP** | ≤ 2 GB | `vietlens-chrome-web-store.zip` *(54.23 MB nén / 82.49 MB gốc)* |

### Ảnh đồ họa (trong `store-assets/`)
- **Store icon (128×128 RGBA, lề trong suốt 16px):** `store-assets/icon-128.png`
- **Small promo tile (440×280 PNG 24-bit RGB, no alpha):** `store-assets/promo-tile-440x280.png`
- **Marquee promo tile (1400×560 PNG 24-bit RGB, no alpha):** `store-assets/marquee-1400x560.png`
- **Screenshots (1280×800 PNG 24-bit RGB, no alpha):**
  1. `store-assets/screenshots/01-bilingual-web.png`
  2. `store-assets/screenshots/02-manga-translation.png`
  3. `store-assets/screenshots/03-popup-modes.png`
  4. `store-assets/screenshots/04-ecommerce-and-shortcuts.png`

---

## 2. Detailed Description (Copy-paste — Tiếng Việt trên, English dưới)

```text
VietLens giúp bạn đọc trang web, tiểu thuyết và truyện tranh tiếng Trung, Nhật, Anh sang tiếng Việt ngay trên trình duyệt — gọn chữ, sạch bố cục và giữ nguyên trải nghiệm đọc gốc.

TÍNH NĂNG CHÍNH

Dịch trang web & tiểu thuyết
• Chế độ hiển thị linh hoạt: Thay thế trực tiếp, Song ngữ đối chiếu hoặc quay về bản Gốc tức thì.
• 3 văn phong tiếng Việt: Thuần Việt tự nhiên, Truyện (VietPhrase) và Hán-Việt.
• Từ điển offline tích hợp sẵn (Trung, Nhật, Anh) giúp tra dịch nhanh ngay trên thiết bị.
• Tự dịch theo tên miền yêu thích và hỗ trợ Từ điển riêng để cố định tên nhân vật, thuật ngữ.

Dịch ảnh truyện tranh & thương mại
• Nhận diện chữ (OCR) trực tiếp trên trình duyệt bằng PP-OCRv5 & Tesseract WASM tích hợp sẵn.
• Dàn chữ gọn vào bóng thoại, tự khớp màu nền sáng/tối và xử lý tốt ảnh webtoon dài.
• Tách riêng chế độ Truyện tranh và ảnh sản phẩm Thương mại để giữ bố cục bảng thông số.
• Rê chuột lên ảnh để dịch nhanh, hoặc bật tự dịch khi cuộn trang.

Ba tùy chọn bộ dịch
• Offline: Chạy cục bộ trên máy bằng từ điển tích hợp, không gửi văn bản ra ngoài.
• Google Translate: Dịch trực tuyến miễn phí, tự động quay về Offline nếu bị giới hạn.
• AI (Key riêng): Kết nối trực tiếp API Key của bạn (Google Gemini, OpenRouter, Groq, DeepSeek, Anthropic hoặc OpenAI-compatible) để biên tập câu chữ tự nhiên hơn.

Phím tắt & thao tác nhanh
• Alt + T: Bật/tắt dịch trang web hiện tại.
• Alt + M: Bật/tắt tự dịch ảnh truyện tranh khi cuộn.
• Chuột phải vào ảnh → Dịch ảnh này.
• Giữ phím Alt (hoặc giữ nút "Xem gốc" trên ảnh) để đối chiếu ảnh gốc tức thì.

Quyền riêng tư
• Cài đặt, từ điển riêng và bộ nhớ đệm được lưu cục bộ trên thiết bị.
• Không chèn quảng cáo, không theo dõi lịch sử duyệt web, không bán dữ liệu người dùng.
• Văn bản/ảnh chỉ gửi ra ngoài khi bạn dùng Google Translate hoặc kết nối API Key AI riêng.
• Chính sách quyền riêng tư: https://codetoilam.github.io/vietlens/PRIVACY

---

ENGLISH

VietLens translates Chinese, Japanese, and English web pages, novels, and comic images into Vietnamese right inside your browser while keeping the original layout intact.

KEY FEATURES
• Web & novel translation: Switch between Replace, Bilingual, and Original views with natural Vietnamese, VietPhrase, or Sino-Vietnamese styles.
• Built-in offline dictionaries: Translate directly on your device without sending text externally when Offline mode is selected.
• Manga & image translation: On-device OCR (bundled PP-OCRv5 & Tesseract WASM), smart speech-bubble fitting, adaptive background colors, long webtoon tiling, and separate Commerce mode for product specs.
• Three translation options: Offline dictionaries, free Google Translate with offline fallback, or your own AI API key (Google Gemini, OpenRouter, Groq, DeepSeek, Anthropic, or OpenAI-compatible).
• Custom glossary & shortcuts: Lock character names, enable auto-translate per domain, press Alt+T for pages, Alt+M for comics, right-click any image to translate, and hold Alt to peek at the original image.

PRIVACY
• Preferences, custom glossary, and cache stay locally on your device.
• No ads, no browsing-history tracking, no data selling, and no remote executable code.
• Content is only sent externally when you use Google Translate or your own AI API key.
• Privacy Policy: https://codetoilam.github.io/vietlens/PRIVACY
```

---

## 3. Single Purpose Statement (English — Privacy Practices)

```text
Translates web page text and text inside images (comics, webtoons, and product images) from Chinese, Japanese, and English into Vietnamese directly inside the browser.
```

---

## 4. Permission Justifications (English — Privacy Practices)

| Permission | Copy-paste justification |
| --- | --- |
| `storage` | Stores user translation preferences, custom glossary, auto-translate domains, local translation cache, temporary chapter context, and optional user-supplied API keys strictly on the device via `chrome.storage.local`. |
| `activeTab` | Reads the active tab URL and falls back to `chrome.tabs.captureVisibleTab` only when the user explicitly requests translation of an image whose host blocks direct download. |
| `contextMenus` | Adds two context menu actions: translating a right-clicked image and toggling translation for the current page. |
| `scripting` | Injects the extension content script on demand into tabs that were already open before installation or reload so user-triggered translation works without forcing a page refresh. |
| `offscreen` | Hosts on-device OCR (PP-OCRv5 / Tesseract WASM) and browser TextDetector/Translator APIs inside an offscreen document because Manifest V3 service workers do not expose DOM or Canvas APIs. |
| `nativeMessaging` | Optionally communicates with a user-installed local Windows OCR helper (`com.vietlens.ocr`) to accelerate offline image OCR on Windows. Inactive unless the user manually installs the helper. |
| `declarativeNetRequestWithHostAccess` | Temporarily sets session-scoped `Referer` request headers while downloading images the user is viewing from CDNs with hotlink protection (such as `pximg.net`, `sinaimg.cn`, or same-site image CDNs). |
| `host_permissions` (`<all_urls>`) | Required so users can translate text, auto-translate chosen domains, and run OCR on cross-origin images across any website they visit, as target sites and image CDNs cannot be enumerated in advance. |

---

## 5. Khai báo Privacy Practices trên Dashboard

- **Remote code:** `No, I am not using Remote code`
  *(Tất cả JavaScript, CSS, WASM và mô hình PP-OCRv5 mặc định đều đóng gói sẵn trong file `.zip`. Các tệp tải tùy chọn chỉ là dữ liệu mô hình ONNX/bảng ký tự dạng data, không phải mã thực thi.)*
- **Data usage checkboxes:**
  - Tick **`Website content`** (Core functionality): chỉ khi người dùng dùng Google Translate hoặc AI Key riêng, văn bản/ảnh được gửi trực tiếp tới nhà cung cấp tương ứng.
  - Tick **`Authentication information`** *(tùy chọn minh bạch)* nếu bạn cân nhắc API Key/License Key được người dùng tự nhập và gửi tới nhà cung cấp AI/máy chủ xác thực họ cấu hình; mặc định không gửi tới nhà phát triển.
  - **Không tick**: Personally identifiable info (trừ khi bạn bật thu phí + gửi email/license), Health, Financial, Location, Web history, User activity.
- **Certifications (tick đủ cả 3):**
  - [x] I do not sell or transfer user data to third parties, outside of the approved use cases.
  - [x] I do not use or transfer user data for purposes that are unrelated to my item's single purpose.
  - [x] I do not use or transfer user data to determine creditworthiness or for lending purposes.

---

## 6. Ghi chú bản build hiện tại
- Kiểm tra bản quyền đang **tạm tắt mặc định** (`enableProLicense: false`) để người dùng cài từ Chrome Web Store sử dụng đầy đủ ngay lập tức; AI dùng API Key riêng của người dùng.
- Gói `.zip` đã loại bỏ `models/yennguyen45/` và `mt/` (~155 MB) để tối ưu dung lượng (**54.23 MB** nén / **82.49 MB** gốc); nếu chọn mô hình offline neural khi chưa cài bộ weight này, tiện ích tự động chạy bằng bộ từ điển offline tích hợp.
