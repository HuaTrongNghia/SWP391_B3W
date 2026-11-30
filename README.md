# HorseTrack – SWP391 B3W

| Thư mục / file | Nội dung |
| --- | --- |
| [`BACKEND`](BACKEND) | API Spring Boot (Java 21) |
| [`DATABASE`](DATABASE) | Script SQL Server (EquineCareDB): `DATABASE` tạo bảng, các file `DATABASE_*.sql` cập nhật hoặc dọn dữ liệu |
| [`FRONTEND`](FRONTEND) | Web React + Vite + TypeScript |
| [`SRS_SWP391.docx`](SRS_SWP391.docx) | Tài liệu đặc tả yêu cầu (SRS) |

Mật khẩu DB và JWT secret không có trong repo. Chạy BE ở máy: sao chép `BACKEND/config/secrets.example.properties` thành `BACKEND/config/secrets.properties` rồi điền giá trị.
