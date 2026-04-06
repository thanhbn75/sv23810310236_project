# Hệ thống Quản trị Danh mục & Sản phẩm - Laravel Filament

Dự án bài tập xây dựng phân hệ Admin sử dụng Framework Laravel và Thư viện Filament PHP (v3.2).

## 📌 Thông tin sinh viên
- **Họ và tên:** Vũ Minh Thành
- **MSSV:** sv23810310236
---

## 🛠 Tính năng chính

### 1. Quản lý Danh mục (Category)
- Tự động tạo **Slug** khi nhập tên danh mục.
- Hiển thị danh sách dạng bảng với bộ lọc trạng thái hiển thị (`is_visible`).
- Các trường: `id`, `name`, `slug`, `description`, `is_visible`.

### 2. Quản lý Sản phẩm (Product)
- **Giao diện Form:** Sử dụng **Grid layout** chia cột khoa học.
- **Mô tả:** Tích hợp trình soạn thảo văn bản **Rich Editor**.
- **Hình ảnh:** Hỗ trợ upload 01 ảnh đại diện cho sản phẩm.
- **Trường sáng tạo:** `discount_percent` (Phần trăm giảm giá) kèm logic validation (0-100%).
- **Định dạng:** Hiển thị giá tiền theo định dạng **VNĐ** trong bảng danh sách.
- **Tìm kiếm & Lọc:** Tìm kiếm nhanh theo tên và lọc sản phẩm theo từng danh mục.

---

## 🎨 Tùy biến Hệ thống
- **Database Prefix:** Tất cả các bảng trong cơ sở dữ liệu đều bắt đầu bằng tiền tố `sv23810310236_`.
- **Resource Slug:** URL của các tài nguyên bắt đầu bằng MSSV (Ví dụ: `/admin/sv23810310236-products`).
- **Branding:** Thay đổi màu sắc chủ đạo (Primary Color) từ Amber sang **Teal/Blue** trong `AdminPanelProvider`.

---

## 🚀 Hướng dẫn cài đặt

### 1. Clone Project
```bash
git clone https://github.com/thanhbn75/sv23810310236_project.git
cd sv23810310236_project

### 2. Cài đặt dependencies

composer install
npm install && npm run build
### 3. Cài đặt môi trường
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=[tên_database]
DB_USERNAME=[tên_username]
DB_PASSWORD=[tên_password]
### 4. Khởi tạo Database và Tạo Admin
php artisan key:generate
php artisan migrate:fresh
php artisan storage:link
php artisan make:filament-user
### 5. Chạy ứng dụng
php artisan serve