# Kết quả kiểm thử CMCU EVENT – PROG2008

## 1. Phạm vi và kết quả tổng hợp

- Nguồn: báo cáo CMCU EVENT Nhóm 1 bản 44 trang, chương 4, bảng 4.2–4.6 và minh chứng kiểm thử ngày 26/11/2026.
- Môi trường: Windows, ASP.NET Core MVC .NET 10, SQL Server, Chrome; kiểm thử thủ công trên bản chạy cục bộ.
- Lần đầu: 26 ca, 23 PASS, 3 FAIL (TC-02, TC-11, TC-20). Phát hiện 4 lỗi (TC-20 bao gồm BUG-03 và BUG-04).
- Lần 2: 4 ca có kết quả riêng (TC-02, TC-11, TC-12, TC-20), đều PASS. Các ô trống không có kết quả lần 2 riêng.
- Kết quả tổng hợp sau sửa: 26/26 ca đạt theo hồ sơ nhóm; không đồng nghĩa toàn bộ 26 ca đã được chạy lại riêng biệt.

PASS: đạt yêu cầu; FAIL: chưa đạt yêu cầu. Đây là kết quả đã ghi nhận, không phải lần chạy mới trên nhánh Long hoặc main. Một số thao tác được nhóm xác nhận nhưng chưa có log/ảnh độc lập; giữ các giới hạn trong cột kết quả thực tế.

## 2. Bảng kết quả 26 Test Case

| Mã | Thao tác | Mong đợi | Kết quả thực tế | Lần 1 | Lần 2 |
|---|---|---|---|:---:|:---:|
| TC-01 | Đăng ký email mới | Tạo User | Tạo tài khoản, yêu cầu đăng nhập. | PASS |  |
| TC-02 | Đăng ký email trùng | Từ chối trùng; báo lỗi rõ ràng | Từ chối email trùng; lần 2 chỉ hiện một lỗi tiếng Việt. | FAIL | PASS |
| TC-03 | Đăng nhập đúng | Hiện menu lịch sử | Đăng nhập đúng, hiện menu Đã đăng ký. | PASS |  |
| TC-04 | Nhập sai mật khẩu | Báo lỗi đăng nhập | Báo lỗi khi sai mật khẩu; chưa kiểm tra riêng khóa tạm. | PASS |  |
| TC-05 | Đăng xuất, vào lịch sử | Yêu cầu đăng nhập | Menu trở về Đăng nhập/Đăng ký; lịch sử yêu cầu đăng nhập. | PASS |  |
| TC-06 | User vào URL quản trị | Từ chối quyền | AccessDenied ở hai URL; chưa đo mã HTTP riêng. | PASS |  |
| TC-07 | Khách mở sự kiện | Yêu cầu đăng nhập | Hiện link đăng nhập; nhóm xác nhận POST bị chặn. | PASS |  |
| TC-08 | CRUD danh mục chưa dùng | Thao tác thành công | Thêm, xem, đổi tên và xóa danh mục thành công. | PASS |  |
| TC-09 | Xóa danh mục đang dùng | Từ chối | Không xóa được Hội thảo; danh mục vẫn còn. | PASS |  |
| TC-10 | CRUD sự kiện chưa đăng ký | Thao tác thành công | Thêm, xem, sửa và xóa Noel thành công. | PASS |  |
| TC-11 | Ngày kết thúc ≤ bắt đầu | Không lưu ngày sai; hết lỗi khi sửa đúng | Lần 1: lỗi ngày còn hiển thị. Lần 2: sửa ngày hợp lệ, lỗi biến mất. | FAIL | PASS |
| TC-12 | Sức chứa 0, âm, hoặc quá thấp | Không lưu | 0 và -10 bị chặn; nhóm xác nhận kiểm tra giảm sức chứa. Lần 2 thử lại -10. | PASS | PASS |
| TC-13 | Tìm, lọc, chuyển trang | 6 mục/trang; giữ lọc | Tìm Noel, lọc, kết quả rỗng, 6+2 đúng; nhóm xác nhận bộ lọc Admin và giữ lọc. | PASS |  |
| TC-14 | User đăng ký còn chỗ | Registered; giảm 1 | Đăng ký Hội thảo thành công; số chỗ 99 → 98. | PASS |  |
| TC-15 | Gửi POST đăng ký lặp | Không tạo trùng | Đã đăng ký; số chỗ không giảm thêm; nhóm xác nhận POST lặp. | PASS |  |
| TC-16 | Đầy, đóng, quá giờ | Từ chối đăng ký | Không có nút đăng ký; nhóm xác nhận thử trực tiếp máy chủ. | PASS |  |
| TC-17 | Hủy trước giờ; đăng ký lại | Tăng/giảm chỗ; không trùng | Số chỗ 98 → 99 → 98; một dòng lịch sử; chưa đối chiếu SQL. | PASS |  |
| TC-18 | User B POST Cancel của A | 404; A không đổi | B không thấy lịch sử A; nhóm xác nhận POST hủy bị chặn. | PASS |  |
| TC-19 | 2 phiên đăng ký chỗ cuối | Tối đa 1 Registered | Đá Cầu: 1 thành công, 1 hết chỗ; Admin 1/1. | PASS |  |
| TC-20 | Kiểm tra ở 375px | Đọc được, cuộn bảng | Lần 1: lỗi nút hủy và bảng nhỏ. Lần 2: nút một dòng, bảng cuộn ngang. | FAIL | PASS |
| TC-21 | Upload JPG/PNG, file sai | Ảnh đúng; từ chối file sai | JPG Noel hiện đúng; file sai bị chặn; nhóm xác nhận thử PNG và >2 MB. | PASS |  |
| TC-22 | Xóa sự kiện có lịch sử | Từ chối | Từ chối xóa Đá Cầu, còn 1/1; nhóm xác nhận ca lịch sử đã hủy. | PASS |  |
| TC-23 | Admin/User vào Participants | Admin có, User bị chặn | Admin xem được; User bị từ chối, khách về đăng nhập. | PASS |  |
| TC-24 | Chi tiết ID không tồn tại | 404 | Details/999999 trả HTTP 404. | PASS |  |
| TC-25 | Đóng/mở sự kiện tương lai | Đóng chặn, mở cho nếu đủ điều kiện | Hết chỗ bị chặn; còn chỗ đăng ký được; nhóm xác nhận chu trình đóng/mở. | PASS |  |
| TC-26 | POST thiếu token | 400; dữ liệu không đổi | Workshop ID 4: HTTP 400, vẫn 50 chỗ; nhóm xác nhận đối chứng hợp lệ. | PASS |  |

## 3. Danh sách lỗi và kiểm thử lại

| Mã | Vấn đề / nguyên nhân | Sửa đổi | Lần 1 | Lần 2 |
|---|---|---|:---:|:---:|
| BUG-01 | Identity trả thông báo trùng hoặc tiếng Anh | HashSet loại thông báo trùng; dịch mã lỗi | FAIL | PASS |
| BUG-02 | Thông báo ngày chỉ cập nhật khi submit | Thêm input/change và validateTime | FAIL | PASS |
| BUG-03 | Nút hủy xuống nhiều dòng | CSS và View lịch sử | FAIL | PASS |
| BUG-04 | Cột thao tác khó xem trên mobile | CSS và View quản trị, cuộn ngang | FAIL | PASS |

Bản vá thay đổi 5 tệp: `Controllers/AccountController.cs`, `wwwroot/js/validation.js`, `wwwroot/css/site.css`, `Views/AdminEvents/Index.cshtml`, `Views/Registrations/Index.cshtml`. Không thay đổi schema. BUG-01–03 có ảnh minh chứng; BUG-04 được nhóm xác nhận. Chưa lưu log hồi quy riêng cho toàn bộ ca.

## 4. Kiểm thử lại trước khi bàn giao

1. Build bản main sau tích hợp; dùng database thử nghiệm, kiểm tra migration, không xóa dữ liệu hiện có.
2. Chuẩn bị tài khoản Admin/User và sự kiện đang mở, đóng, đã bắt đầu, hết chỗ; không dùng mật khẩu hoặc dữ liệu cá nhân thật khi demo.
3. Thực hiện lại các bước trong bảng. Kiểm tra cả yêu cầu máy chủ cho TC-07, 15, 16, 18, 23, 26. Với TC-04, kiểm tra riêng hành vi khóa tạm sau 5 lần sai.
4. TC-19: tạo sự kiện sức chứa 1 và hai tài khoản riêng, dùng hai phiên trình duyệt đăng ký gần đồng thời. Kiểm tra Admin hiển thị 1/1 và đối chiếu SQL bằng ID sự kiện thật. TC-17: kiểm tra số bản ghi sau hủy/đăng ký lại.
5. TC-20: kiểm tra màn hình 375px và cuộn ngang bảng; TC-21: thử JPG/PNG hợp lệ, file sai định dạng và quá 2 MB.
6. Ghi commit, môi trường, thời điểm, kết quả PASS/FAIL và ảnh/log thật của lần chạy mới. Không điền hồi tố cho ô trống. Sau triển khai IIS, kiểm tra lại tài khoản, CRUD, đăng ký/hủy và ảnh.

Ví dụ truy vấn đọc dữ liệu để đối chiếu TC-19 (thay ID mẫu bằng ID thật):

```sql
USE EventManagementDb;
SELECT EventId, COUNT(*) AS RegisteredCount
FROM Registrations
WHERE EventId = 123 AND Status = 'Registered'
GROUP BY EventId;
```

Mong đợi trong phép thử một chỗ cuối: một bản ghi Registered. Kết quả SQL cần được thu thập thật; bảng trên chỉ ghi kết quả từ hai phiên trình duyệt và trang quản trị trong hồ sơ trước.

## 5. Giới hạn

Chưa kiểm thử tải lớn, bảo mật toàn diện hoặc xác minh toàn bộ bản main mới trên IIS. Chưa có log SQL độc lập cho TC-19 và chưa có minh chứng truy cập Cloudflare từ thiết bị ngoài mạng. Các ảnh minh chứng nằm trong báo cáo nhóm, chương 4; không tạo liên kết ảnh giả hoặc đưa thông tin tài khoản lên kho công khai.
