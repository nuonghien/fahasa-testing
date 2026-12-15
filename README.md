# Kiểm thử website bán sách Fahasa (https://www.fahasa.com)

Bài tập lớn học phần **INT1401 – Kiểm thử và đảm bảo chất lượng phần mềm** – Nhóm __

| Liên kết | |
|---|---|
| Jira (quản lý công việc, ca kiểm thử, lỗi) | https://st-team-vhnm84kd.atlassian.net |
| Báo cáo kiểm thử | [`docs/TestReport_Fahasa_v0.2.xlsx`](docs/TestReport_Fahasa_v0.2.xlsx) |
| Code kiểm thử tự động | [`automation/`](automation/) |

## Thành viên

| STT | Họ tên | MSSV | Vai trò | Phân hệ phụ trách |
|---|---|---|---|---|
| 1 | Thành viên 1 | Axxxxx | Test Lead | M01 Tài khoản & Xác thực |
| 2 | Thành viên 2 | Axxxxx | Tester | M02 Danh mục, Tìm kiếm & Đánh giá |
| 3 | Thành viên 3 | Axxxxx | Tester | M03 Giỏ hàng & Khuyến mãi |
| 4 | Thành viên 4 | Axxxxx | Tester | M04 Đặt hàng & Đơn hàng |
| 5 | Thành viên 5 | Axxxxx | Security & Perf Tester | M05 Thanh toán, M06 Phi chức năng |

## Phạm vi

95 ca kiểm thử chia theo 6 phân hệ, trong đó 43 ca được tự động hóa bằng Selenium + pytest:

| Mã | Phân hệ | Số TC |
|---|---|---|
| FHS-M01 | Tài khoản & Xác thực (đăng ký SĐT + OTP, đăng nhập, quên mật khẩu, sổ địa chỉ) | 20 |
| FHS-M02 | Danh mục, Flash Sale, Tìm kiếm, Bộ lọc, Chi tiết sản phẩm, Đánh giá | 18 |
| FHS-M03 | Giỏ hàng, Mã giảm giá, Freeship | 15 |
| FHS-M04 | Đặt hàng, Phí vận chuyển, Hóa đơn GTGT, Theo dõi & hủy đơn | 14 |
| FHS-M05 | Thanh toán COD, ZaloPay, VNPAY, ShopeePay, MoMo, ATM, Visa và F-Point | 17 |
| FHS-M06 | Phi chức năng: giao diện, hiệu năng, bảo mật cơ bản, tương thích trình duyệt | 11 |

Kỹ thuật thiết kế: phân vùng tương đương, giá trị biên, bảng quyết định, chuyển trạng thái, đoán lỗi.

## Cấu trúc thư mục

```
docs/        File Test Report (Excel): Cover, danh sách test suite, 6 sheet ca kiểm thử, Test Report & Defect Log
automation/  Selenium + pytest (Page Object), ghi kết quả ngược vào file Excel – xem automation/README.md
jira/        File CSV dùng để import Epic/Task vào Jira
```

## Chạy kiểm thử tự động

```bat
cd automation
pip install -r requirements.txt
set FHS_USER=09xxxxxxxx
set FHS_PASSWORD=MatKhauTest
pytest
python update_report.py ..\docs\TestReport_Fahasa_v0.2.xlsx
```

## Phạm vi an toàn

Kiểm thử trên website thật của Fahasa, với tư cách một khách hàng bình thường. Không sửa request, không giả callback
cổng thanh toán, không chạy tải lớn, không nhập thẻ thật. Các ca thanh toán chỉ kiểm tra tới bước chuyển sang cổng.
Mọi đơn hàng test đều được hủy sau khi chạy.
