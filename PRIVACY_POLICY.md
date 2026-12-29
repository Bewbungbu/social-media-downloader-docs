# Privacy Policy — Social Media Downloader

**Last Updated:** December 29, 2026  
**Developer:** Bewbungbu

---

## English

### 1. Overview
**Social Media Downloader** is a free browser extension that helps users save photos, videos, Reels, Stories, and Highlights from supported social media platforms (Instagram, TikTok, Facebook, and Threads) directly to a local folder selected by the user.

### 2. Data Collection & Transmission
**We do NOT collect, store, sell, or transmit any personal data.**
- **100% Local Processing:** All scanning, metadata parsing, video muxing, and file writing happen exclusively inside your browser on your own device.
- **No External Servers:** The extension does not communicate with any developer-owned backend, analytics service, advertising network, or third-party tracking server.
- **No Credential / Cookie Exfiltration:** Session cookies are never exported, logged, stored in extension storage, or sent outside your browser. They are only checked locally by the extension's background service worker to show whether you are signed in to a supported platform, and standard browser requests are made directly to the official platform CDNs.

### 3. Local Storage Usage
The extension uses your browser's local storage (`chrome.storage.local` and `IndexedDB`) strictly to remember your preferences on your own device:
- UI theme (Light / Dark) and language (Vietnamese / English)
- Download concurrency, scope filter, and caption CSV toggle
- Your chosen output directory handle (via the browser's File System Access API)
- Up to 15 recently downloaded URLs (which you can clear anytime via the **Clear history** button)

### 4. Permissions Explained
- `sidePanel`: Displays the extension's download panel alongside your active tab.
- `tabs`: Reads the URL of the active tab only when it matches a supported platform (Instagram, TikTok, Facebook, Threads) and opens/navigates tabs when scanning a profile.
- `cookies`: Checks locally whether you are signed in to a supported platform and reads Instagram's CSRF token required for authenticated API requests. Raw session cookies are never exposed or transmitted to any third party.
- `storage`: Saves your local UI preferences and recent download history on your device.
- `declarativeNetRequest`: Sets standard `Referer` / `Origin` headers on requests initiated by the extension to official platform CDNs so media downloads succeed without HTTP 403 errors.
- `host_permissions`: Restricted exclusively to official Instagram, TikTok, Facebook, and Threads domains and their media CDNs.

### 5. User Responsibility
Users are responsible for respecting copyright, privacy rights, and the terms of service of each platform when downloading media.

### 6. Contact
If you have any questions about this Privacy Policy, please contact the developer (**Bewbungbu**) via email at `lipkidsg@gmail.com` or through the support section on the Microsoft Edge Add-ons / Chrome Web Store listing page.

---

## Tiếng Việt

### 1. Tổng quan
**Social Media Downloader** là tiện ích mở rộng trình duyệt miễn phí giúp người dùng tải ảnh, video, Reels, Story và Highlights từ các nền tảng được hỗ trợ (Instagram, TikTok, Facebook và Threads) trực tiếp về thư mục trên máy tính do người dùng chọn.

### 2. Thu thập & truyền dữ liệu
**Chúng tôi KHÔNG thu thập, không lưu trữ, không bán và không truyền bất kỳ dữ liệu cá nhân nào.**
- **Xử lý 100% cục bộ:** Mọi thao tác quét bài, ghép luồng video và ghi file đều diễn ra hoàn toàn trên trình duyệt của người dùng.
- **Không có máy chủ ngoài:** Tiện ích không kết nối tới bất kỳ máy chủ bên thứ ba, công cụ phân tích (analytics) hay mạng quảng cáo nào.
- **Không trích xuất Cookie/Tài khoản:** Cookie phiên đăng nhập tuyệt đối không bị lưu ra ngoài, không in vào nhật ký và không gửi đi bất cứ đâu. Tiện ích chỉ kiểm tra cục bộ trong `background` để hiển thị trạng thái đã/chưa đăng nhập.

### 3. Dữ liệu lưu cục bộ trên máy
Tiện ích chỉ dùng `chrome.storage.local` và `IndexedDB` trên máy bạn để nhớ:
- Giao diện Sáng/Tối và ngôn ngữ (Việt/Anh)
- Số luồng tải, phạm vi tải và tùy chọn xuất `captions.csv`
- Thư mục lưu bạn đã chọn
- Tối đa 15 đường dẫn tải gần đây (có thể xóa bất cứ lúc nào bằng nút **Xóa lịch sử**)

### 4. Trách nhiệm người dùng
Người dùng tự chịu trách nhiệm tuân thủ bản quyền, quyền riêng tư và điều khoản sử dụng của từng nền tảng khi tải nội dung.
