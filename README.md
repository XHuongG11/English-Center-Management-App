# 🎓 Ứng Dụng Quản Lý Trung Tâm Anh Ngữ (English Center Management App)

Phần mềm quản lý Trung tâm Anh ngữ chuyên nghiệp, giao diện hiện đại được xây dựng trên nền tảng Windows Forms (.NET Framework) giúp tự động hóa quy trình quản lý học viên, khóa học, lớp học, lịch học, lịch thi, điểm danh và thống kê doanh thu.

---

## 🛠️ Công Nghệ Sử Dụng (Tech Stack)

### **Core & Framework**
- **Ngôn ngữ lập trình:** C#
- **Nền tảng:** .NET Framework 4.7.2 / 4.8 (Windows Forms)
- **Kiến trúc dữ liệu & ORM:** Entity Framework 6 (EF Code First)
- **Hệ quản trị cơ sở dữ liệu:** Microsoft SQL Server

### **Giao diện & UI Libraries**
- **Krypton Toolkit:** `ComponentFactory.Krypton.Toolkit`, `Navigator`, `Workspace`, `Docking` (Hỗ trợ layout & giao diện điều hướng chuyên nghiệp)
- **ReaLTaiizor UI:** Thư viện Custom Controls hiện đại cho WinForms
- **MetroModernUI (MetroFramework):** Thành phần giao diện chuẩn phong cách Metro UI
- **FontAwesome.Sharp:** Icon Vector chuẩn cho menu và nút bấm
- **MS Chart Control (`System.Windows.Forms.DataVisualization`):** Biểu đồ trực quan hóa dữ liệu thống kê

---

## ✨ Danh Sách Tính Năng Đã Làm (Completed Features)

### 1. 🔑 Đăng Nhập & Phân Quyền Hệ Thống (Authentication & Authorization)
- Đăng nhập hệ thống với phân quyền rõ ràng theo 2 vai trò chính: **Nhân viên (Staff)** và **Học viên (Student)**.
- Giao diện tự động thích ứng và bật/tắt các chức năng tương ứng với quyền của tài khoản đăng nhập.

### 2. 👨‍🎓 Quản Lý Học Viên (Student Management)
- Hiển thị danh sách học viên theo từng thẻ thông tin trực quan.
- Thêm mới, cập nhật, chỉnh sửa thông tin cá nhân học viên (Họ tên, SĐT, CCCD, Địa chỉ, Ngày sinh).
- Xóa / Cập nhật trạng thái học viên.
- Đăng ký lớp học / Ghi danh học viên vào các lớp học phù hợp.
- Giao diện tra cứu thông tin cá nhân dành riêng cho học viên.

### 3. 📚 Quản Lý Khóa Học & Loại Khóa Học (Course Management)
- **Quản lý Loại khóa học:** Tạo và phân loại danh mục (TOEIC, IELTS, Anh văn Giao tiếp, VSTEP,...).
- **Quản lý Khóa học:** 
  - Thêm mới, sửa, xóa khóa học.
  - Cấu hình thông tin chi tiết: Giá tiền, số buổi học, ngày bắt đầu, thuộc loại khóa học nào.
  - Hiển thị danh sách khóa học dạng Card UI hiện đại.
  - Cho phép học viên tra cứu danh sách các khóa học đã ghi danh.

### 4. 🏫 Quản Lý Lớp Học (Class Management)
- Tạo lớp học mới thuộc về khóa học tương ứng.
- Phân công Giảng viên (*Lecturer*), Phòng học (*Room*) và Ca học (*Shift*).
- Cập nhật và quản lý sĩ số, thông tin chi tiết của lớp học.
- Lọc danh sách lớp học linh hoạt.

### 5. 🗓️ Quản Lý Thời Khóa Biểu & Lịch Học (Schedule & Calendar Management)
- Hiển thị thời khóa biểu dạng **Lịch (Calendar View)** theo ngày và tháng (`frmLichHoc`).
- Xem chi tiết danh sách các ca học diễn ra trong ngày (`frmThongTinCaHoc`).

### 6. 📝 Quản Lý Điểm Danh (Attendance Management)
- Điểm danh học viên theo từng ca học / buổi học cụ thể (`frmDiemDanh`).
- Theo dõi trạng thái tham gia lớp học của từng học viên.

### 7. 📋 Quản Lý Lịch Thi & Kỳ Thi (Exam Schedule Management)
- Tạo và lập lịch thi (tên đợt thi, thời điểm thi).
- Gán lớp học và danh sách học viên vào kỳ thi (`ExamScheduleDetail`).
- Quản lý danh sách các đợt thi trực quan.

### 8. 💯 Quản Lý & Nhập Điểm Thi (Marks Management)
- Nhập điểm thi cho học viên theo từng lớp hoặc đợt thi (`frmNhapDiemThi`).
- Cập nhật, chỉnh sửa điểm thi.
- Tra cứu và xem điểm thi dành cho cả Nhân viên và Học viên (`FormXemDiemThi`).

### 9. 🔍 Bộ Lọc & Tìm Kiếm (Search & Filtering)
- Tìm kiếm nhanh học viên, lớp học, khóa học qua từ khóa (`UC_ThanhChucNang`).
- Bộ lọc nâng cao (`UC_Filter`) hỗ trợ lọc dữ liệu theo nhiều tiêu chí.

### 10. 📊 Báo Cáo & Thống Kê (Dashboard & Analytics)
- Dashboard dành cho Nhân viên: Thống kê tổng số học viên, khóa học, doanh thu trung tâm với biểu đồ trực quan (`FormThongKe`).
- Dashboard dành cho Học viên: Thống kê thông tin cá nhân, kết quả học tập và lịch học (`FormThongKeHocVien`).

---

## 📁 Cấu Trúc Thư Mục Dự Án (Project Structure)

```
QuanLyTrungTamAnhNgu/
├── Context.cs                   # DbContext kết nối SQL Server (EF Code First)
├── Initializer.cs               # Dữ liệu mẫu khởi tạo ban đầu (Database Initializer)
├── FormMain.cs                  # Giao diện chính điều hướng ứng dụng
├── frmLogin.cs                  # Form đăng nhập
├── Model/                       # Các lớp Entity đại diện cho bảng dữ liệu
│   ├── Student.cs, Course.cs, Class.cs, Lecturer.cs, ...
├── Map/                         # Cấu hình Entity Framework Mapping (Fluent API)
│   ├── StudentMap.cs, CourseMap.cs, ClassMap.cs, ...
├── ModifyUI/ & ReaLTaiizor.dll  # Tùy chỉnh giao diện và thư viện UI
└── UC_*.cs / Form*.cs           # Các UserControl và Form tính năng chi tiết
```
