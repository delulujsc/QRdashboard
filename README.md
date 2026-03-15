# 📊 Smart QR Analytics Dashboard

Ứng dụng dashboard phân tích dữ liệu quét mã QR — **một file HTML duy nhất**, không cần server, không cần cài đặt.

## 🚀 Triển khai lên GitHub Pages (5 phút)

### Bước 1 — Tạo repository
1. Vào [github.com](https://github.com) → **New repository**
2. Đặt tên: `qr-analytics` (hoặc tên bất kỳ)
3. Chọn **Public** → bấm **Create repository**

### Bước 2 — Upload file
1. Bấm **Add file** → **Upload files**
2. Kéo thả file `index.html` vào
3. Bấm **Commit changes**

### Bước 3 — Bật GitHub Pages
1. Vào tab **Settings** → mục **Pages** (bên trái)
2. Source: chọn **Deploy from a branch**
3. Branch: chọn **main** → **/ (root)** → bấm **Save**
4. Chờ ~1 phút → link sẽ hiện ra: `https://[username].github.io/qr-analytics`

---

## 📁 Cấu trúc file Excel hỗ trợ

App tự động nhận diện các cột sau (không phân biệt thứ tự):

| Cột | Tên cột mẫu | Mô tả |
|-----|-------------|-------|
| Ngày giờ | `Ngày/giờ` | Thời điểm quét (ISO hoặc bất kỳ) |
| Tên QR | `Tên QR` | Tên/ID của mã QR |
| Quốc gia | `Tên quốc gia` | Tên đầy đủ quốc gia |
| Thành phố | `Thành phố` | Tên thành phố |
| Hệ điều hành | `Hệ điều hành` | Android / iOS / Other |
| Khách duy nhất | `Khách truy cập duy nhất` | 1 = duy nhất, 0 = lặp lại |

---

## ✨ Tính năng

- 🖱 **Drag & Drop** — kéo thả file `.xlsx` trực tiếp vào trang
- 📊 **4 metric cards** — Tổng quét, Duy nhất, Số QR, Khoảng thời gian
- 📈 **Biểu đồ đường** — hoạt động quét theo ngày (tự gộp nếu nhiều ngày)
- 🕐 **Heatmap theo giờ** — xác định khung giờ vàng
- 🍩 **3 biểu đồ tròn** — Hệ điều hành, Quốc gia, Thành phố
- 📋 **Bảng Top QR** — xếp hạng theo lượt quét + progress bar
- 🔒 **100% offline** — mọi dữ liệu xử lý trên trình duyệt, không gửi lên server

---

## 🛠 Công nghệ

- [SheetJS (xlsx)](https://sheetjs.com/) — đọc file Excel
- [Chart.js](https://chartjs.org/) — vẽ biểu đồ
- Google Fonts (DM Sans + Playfair Display)

---

*Powered by **DELULU JSC** · Smart QR Analytics*
