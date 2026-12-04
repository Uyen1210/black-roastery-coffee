# BLACK ROASTERY COFFEE
# COFFEE SHOP WEBSITE

# 1. GIỚI THIỆU DỰ ÁN
Black Roastery Coffee là dự án xây dựng website dành cho thương hiệu cà phê, hướng đến việc tạo ra một không gian trực tuyến để giới thiệu thương hiệu, sản phẩm và trải nghiệm cà phê.
Website được phát triển với giao diện mang phong cách hiện đại, tập trung vào trải nghiệm người dùng, cách trình bày sản phẩm và hình ảnh thương hiệu.
Dự án được thực hiện nhằm vận dụng kiến thức về phát triển ứng dụng web, thiết kế giao diện và xây dựng hệ thống bằng Laravel.

# 2. CÔNG NGHỆ SỬ DỤNG
- Backend: PHP 8.2+
- Framework: Laravel 12
- Frontend: HTML, CSS, JavaScript
- Build Tool: Vite
- Database: MySQL 
- Package Manager: Composer, NPM
- Công cụ phát triển: Visual Studio Code
- Quản lý mã nguồn: Git, GitHub

# 3. MỤC TIÊU DỰ ÁN
- Xây dựng website giới thiệu thương hiệu cà phê.
- Tạo giao diện trực quan, hiện đại và dễ sử dụng.
- Tìm hiểu quy trình phát triển ứng dụng web với Laravel.
- Thực hành tổ chức mã nguồn theo mô hình MVC.
- Làm quen với việc quản lý tài nguyên frontend bằng Vite.
- Nâng cao kỹ năng thiết kế và phát triển giao diện website.

# 4. HƯỚNG DẪN CÀI ĐẶT
Yêu cầu môi trường
- PHP >= 8.2
- Composer
- Node.js và NPM
- MySQL (nếu sử dụng cơ sở dữ liệu MySQL)
Bước 1: Clone repository
git clone https://github.com/Uyen1210/black-roastery-coffee.git
cd black-roastery-coffee

Bước 2: Cài đặt thư viện PHP
composer install

Bước 3: Cài đặt thư viện frontend
npm install

Bước 4: Cấu hình môi trường
Sao chép file .env.example thành file .env.
php artisan key:generate

Bước 5: Cấu hình cơ sở dữ liệu
Nếu dự án sử dụng MySQL, cập nhật thông tin kết nối trong file .env:
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=black_roastery_coffee
DB_USERNAME=root
DB_PASSWORD=
Tạo database tương ứng trong phpMyAdmin trước khi chạy migration.

Bước 6: Khởi tạo cơ sở dữ liệu
php artisan migrate
Lưu ý: Chỉ thực hiện bước này nếu dự án có sử dụng database và đã có các migration tương ứng.

Bước 7: Chạy dự án
Mở terminal thứ nhất: php artisan serve
Mở terminal thứ hai: npm run dev
Truy cập website tại: http://127.0.0.1:8000

# 5. THÔNG TIN DỰ ÁN
Tên dự án: Black Roastery Coffee
Loại dự án: Dự án học tập
Framework: Laravel 12
Ngôn ngữ: PHP, JavaScript
Frontend: HTML, CSS, JavaScript
