# 🎬 Trọng Drama Master

Nền tảng chuyên nghiệp tự động hóa sản xuất phim ngắn AI, tích hợp quy trình từ kịch bản đến video hoàn chỉnh dưới dạng ứng dụng Desktop (Electron).

---

## 🚀 Hướng dẫn nhanh

### 1. Cài đặt môi trường
- **Node.js**: Phiên bản 20 trở lên.
- **FFmpeg**: Yêu cầu cài đặt trên máy tính và đã cấu hình biến môi trường (PATH).

### 2. Cài đặt Dependencies
Cài đặt phụ thuộc cho toàn bộ các thành phần:
```bash
# Cài đặt tại root
npm install

# Cài đặt cho Backend
cd backend && npm install

# Cài đặt cho Frontend
cd ../frontend && npm install
```

### 3. Khởi chạy dự án (Chế độ Development)
Chạy đồng thời Frontend và Backend trong trình duyệt:
```bash
npm run dev
```

Chạy ứng dụng dưới dạng Desktop (Electron):
```bash
npm run electron:dev
```

### 4. Đóng gói ứng dụng (Build)
Để tạo bản cài đặt cho Windows/MacOS:
```bash
npm run electron:build
```

---

## 📂 Cấu trúc dự án

- **`electron/`**: Mã nguồn khởi tạo và quản lý cửa sổ ứng dụng Desktop.
- **`frontend/`**: Giao diện người dùng hiện đại xây dựng trên nền tảng Nuxt 3 & Vue 3.
- **`backend/`**: Hệ thống API Server, quản lý Database (SQLite/Drizzle) và điều phối AI Agents (Mastra).
- **`ai_svc-develop/`**: Các dịch vụ AI và module xử lý ngôn ngữ/hình ảnh bổ trợ.
- **`skills/`**: Thư viện chứa các "kỹ năng" và chỉ dẫn logic cho AI Agents.
- **`data/`**: Thư mục lưu trữ Database và các tài nguyên đa phương tiện (hình ảnh, video, âm thanh) được tạo ra.
- **`configs/`**: Thư mục chứa tệp cấu hình `config.yaml`.

---

## ✨ Tính năng nổi bật

- **⚡ Quy trình tự động hóa**: Chuyển đổi từ truyện chữ, kịch bản thô sang video phim ngắn hoàn chỉnh chỉ với vài thao tác.
- **🧩 Thuật toán Chunking**: Khả năng xử lý kịch bản siêu dài (hàng chục nghìn ký tự) mà không bị AI bỏ sót nội dung hoặc làm ẩu.
- **🎬 Nhận diện phong cách (Style Aware)**: AI tự động điều chỉnh nhịp phim, góc máy và cách cắt cảnh dựa trên thể loại (Recap, Phim ngắn, Video dọc).
- **🎙️ Quản lý nhân vật & Giọng nói**: Tích hợp sẵn hệ thống gán giọng đọc AI (TTS) và quản lý tạo hình nhân vật nhất quán.

---
<div align="center">
Made with ❤️ for Trọng Drama Master.
</div>
