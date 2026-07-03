# Exam Computer Monitoring System 🖥️

Hệ thống giám sát máy tính phòng thi theo thời gian thực, gồm 4 thành phần: **Client (thí sinh)**, **Desktop (giám thị/quản lý)**, **Web UI (bản web cho giám thị/quản lý)** và **Server**.

> Mục tiêu: hỗ trợ tổ chức thi an toàn, theo dõi trạng thái máy thi realtime, quản lý phòng thi, và điều phối kỳ thi tập trung.

---

## 📌 Tổng quan vai trò hệ thống

### 1) Client App (Thí sinh)
Cài trên máy thí sinh để:
- Kết nối vào phòng thi bằng thông tin được cấp
- Gửi trạng thái máy theo thời gian thực
- Nhận lệnh điều phối từ hệ thống (nếu có)

### 2) Desktop App (Giám thị / Quản lý thi)
Ứng dụng desktop dành cho cán bộ coi thi/quản trị để:
- Tạo phòng thi
- Tạo mã phòng, thiết lập mật khẩu
- Quản lý danh sách máy tham gia
- Theo dõi, giám sát và điều phối trong suốt ca thi

### 3) Web UI (Giám thị / Quản lý thi)
Phiên bản web của desktop app, phục vụ:
- Truy cập nhanh qua trình duyệt
- Theo dõi và quản trị thi tương tự desktop
- Linh hoạt khi vận hành đa thiết bị

### 4) Server
Backend trung tâm chịu trách nhiệm:
- Xử lý nghiệp vụ hệ thống thi
- Quản lý kết nối realtime
- Đồng bộ dữ liệu giữa client, desktop và web-ui
- Lưu trữ, truy vết và cung cấp API

---

## 🧩 Danh sách repository

- **Client (thí sinh):** https://github.com/nkdkhtl/computer-monitoring-client  
- **Desktop (giám thị/quản lý):** https://github.com/nkdkhtl/computer-monitoring-desktop  
- **Server (xử lý hệ thống):** https://github.com/nkdkhtl/computer-monitoring-server  
- **Web UI (phiên bản web của desktop):** https://github.com/nkdkhtl/computer-monitoring-web-ui  

---

## 🏗️ Kiến trúc tổng thể

```text
[Client App - Thí sinh]  <--realtime/API-->  [Server]  <--API/realtime-->  [Desktop App - Giám thị]
                                                              └------------> [Web UI - Giám thị]
```

- **Client** là phía được giám sát trong phòng thi
- **Desktop/Web UI** là phía điều hành, giám sát và quản lý kỳ thi
- **Server** là lõi điều phối toàn bộ luồng dữ liệu và nghiệp vụ

---

## 🛠️ Công nghệ chính (theo repo hiện tại)

- **computer-monitoring-client:** C#, Winforms, AntD.
- **computer-monitoring-desktop:** C#, Winforms, AntD.  
- **computer-monitoring-server:** ASP.NET Core, WebSocket.
- **computer-monitoring-web-ui:** React, TypeScript, TailwindCSS . 

---

## ✨ Nhóm chức năng chính

- Quản lý phòng thi: tạo phòng, mã phòng, mật khẩu
- Tổ chức và giám sát phiên thi realtime
- Theo dõi trạng thái các máy thí sinh
- Điều phối từ giám thị/quản lý đến client
- Đồng bộ dữ liệu đa nền tảng (desktop + web)

---

## 🚀 Luồng triển khai khuyến nghị

1. Khởi chạy **Server**
2. Khởi chạy **Desktop** và/hoặc **Web UI** cho giám thị
3. Cài đặt, khởi chạy **Client** trên máy thí sinh
4. Tạo phòng thi từ Desktop/Web UI và cho client tham gia

---

## 🔐 Bảo mật vận hành (khuyến nghị)

- Dùng HTTPS/WSS trong môi trường production
- Quản lý chặt chẽ mã phòng và mật khẩu phòng
- Phân quyền rõ cho tài khoản giám thị/quản trị
- Không commit secrets/config nhạy cảm lên GitHub
- Bật logging/audit để truy vết sự cố trong kỳ thi

---

## 👤 Maintainer

**nkdkhtl**
