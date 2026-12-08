# Thực hành Điện toán Đám mây: Ánh xạ AWS S3 thành ổ đĩa mạng trên Windows bằng Rclone

- **Sinh viên thực hiện:** Nguyễn Thị Hà
- **Mã sinh viên:** 23001602
- **Dịch vụ sử dụng:** Amazon S3, AWS IAM, Rclone, WinFsp
- **Thông tin lưu trữ:** Bucket `nguyenha-s3-23001602` / Thư mục `aws_folder` (Region: `ap-southeast-2`)

---

## 1. Mục tiêu bài thực hành
- Khởi tạo dịch vụ lưu trữ đối tượng (Object Storage) trên nền tảng AWS S3 và phân quyền truy cập qua AWS IAM.
- Kết nối và ánh xạ (mount) thư mục lưu trữ trên đám mây AWS S3 thành một ổ đĩa cục bộ (`Z:`) trên hệ điều hành Windows để thao tác dữ liệu trực tiếp như ổ cứng thông thường.

---

## 2. Các bước triển khai

### Bước 1: Tạo S3 Bucket và IAM User trên AWS Console
1. Tạo S3 Bucket tên `nguyenha-s3-23001602` tại vùng `ap-southeast-2` (Sydney), bật chế độ chặn truy cập công khai (*Block all public access*) và tạo thư mục con `aws_folder/`.
2. Tạo IAM User tên `rclone-user`, gắn chính sách quyền `AmazonS3FullAccess` và tạo cặp **Access Key / Secret Access Key** phục vụ kết nối từ máy trạm.

### Bước 2: Cài đặt WinFsp và Rclone trên Windows
Mở PowerShell và cài đặt trình điều khiển hệ thống tệp ảo WinFsp cùng công cụ Rclone:
```powershell
winget install WinFsp.WinFsp
winget install Rclone.Rclone
```

### Bước 3: Cấu hình Rclone kết nối tới AWS S3
Tạo profile kết nối tên `aws_s3` liên kết với tài khoản IAM vừa khởi tạo (thông tin khóa bảo mật được ẩn để đảm bảo an toàn):
```powershell
rclone config create aws_s3 s3 provider AWS access_key_id "<YOUR_ACCESS_KEY_ID>" secret_access_key "<YOUR_SECRET_ACCESS_KEY>" region ap-southeast-2
```

### Bước 4: Mount thư mục S3 thành ổ đĩa mạng `Z:`
Chạy lệnh ánh xạ thư mục `aws_folder` lên ổ đĩa `Z:` với cơ chế bộ nhớ đệm đầy đủ:
```powershell
rclone mount aws_s3:nguyenha-s3-23001602/aws_folder Z: --vfs-cache-mode full --dir-cache-time 5s
```

---

## 3. Kết quả kiểm thử và Minh chứng (Before / After)

1. **Khởi tạo khóa truy cập IAM (`01_iam_create_access_key.jpg`):** Tạo thành công Access Key cho `rclone-user`.
2. **Cấu hình và chạy lệnh Mount (`02_rclone_config_and_mount.jpg`):** Rclone nhận diện thành công bucket `nguyenha-s3-23001602` và khởi chạy dịch vụ mount ổ đĩa.
3. **Hiển thị ổ đĩa mạng trong Windows (`03_this_pc_drive_z_mounted.jpg`):** Ổ đĩa `aws_s3 nguyenha-s3-23001602 (Z:)` xuất hiện trong mục *Devices and drives* của This PC.
4. **Thao tác tạo tệp trên máy trạm (`04_drive_z_file_created.jpg`):** Tạo mới tệp `abc.test.doc` trực tiếp bên trong ổ đĩa `Z:` trên File Explorer.
5. **Đóng gói mã nguồn và tài liệu (`05_vscode_repo_setup.jpg`):** Tổ chức thư mục dự án, script `mount.ps1` và ảnh minh chứng trên VS Code.
6. **Xác nhận đồng bộ lên đám mây (`06_s3_sync_after_result.jpg`):** Tệp `abc.test.doc` tự động đồng bộ và hiển thị đầy đủ trên giao diện AWS S3 Console (`nguyenha-s3-23001602/aws_folder/`).

*(Toàn bộ ảnh chụp màn hình chi tiết được lưu trong thư mục [`screenshots/`](./screenshots))*

---

## 4. Dọn dẹp tài nguyên sau thực hành
- Nhấn tổ hợp phím `Ctrl + C` tại cửa sổ PowerShell đang chạy `rclone mount` để ngắt kết nối ổ đĩa `Z:`.
- Xóa toàn bộ đối tượng bên trong thư mục `aws_folder/`, xóa Bucket `nguyenha-s3-23001602` trên S3 Console và vô hiệu hóa/xóa Access Key của `rclone-user` trên IAM Console để tránh phát sinh chi phí và đảm bảo bảo mật.