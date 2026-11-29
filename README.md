# CMCU EVENT – PROG2008

Hệ thống quản lý đăng ký tham gia sự kiện sinh viên – Nhóm 1, Trường Đại học CMC.

## 1. Giới thiệu

Website giúp sinh viên tìm kiếm, xem thông tin, đăng ký, hủy đăng ký và theo dõi lịch sử tham gia. Quản trị viên quản lý sự kiện, danh mục, ảnh, trạng thái đăng ký và danh sách người tham gia. Hệ thống kiểm tra thời gian, sức chứa và đăng ký trùng. Khách vãng lai xem thông tin công khai, tạo tài khoản và đăng nhập. Hai role thực tế là `Admin` và `User`.

- Nền tảng: C#, ASP.NET Core MVC trên .NET 10, Razor, HTML, CSS, JavaScript.
- Dữ liệu: EF Core 10.0.15, SQL Server, ASP.NET Core Identity, 11 bảng (3 nghiệp vụ, 7 Identity, 1 lịch sử migration).
- Quản lý dự án: GitHub, Trello, Google Drive; 5 giai đoạn theo Scrum ở quy mô học phần.
- Phạm vi: không có điểm danh QR, thanh toán, giao nhiệm vụ nhân viên, xác thực email hoặc đặt lại mật khẩu.

## 2. Phân công

| Thành viên | Trách nhiệm | Tỷ lệ phân công |
|---|---|---:|
| Trần Duy Long | Trưởng nhóm; cấu hình, trang chủ, tích hợp GitHub, kiểm thử, triển khai IIS, README và TEST_CASES | 20% |
| Nguyễn Văn Công Minh | CRUD sự kiện/danh mục, tìm kiếm, lọc, phân trang, validation, tải ảnh, đóng/mở đăng ký | 20% |
| Trần Lâm | EF Core, database, migration, nghiệp vụ đăng ký/hủy và sức chứa | 20% |
| Nguyễn Thị Yến Nhi | Razor Views, CSS responsive, JavaScript, giao diện | 20% |
| Bùi Anh Tú | Identity, đăng ký/đăng nhập/đăng xuất, phân quyền và bảo mật | 20% |

## 3. Cấu trúc mã nguồn

| Đường dẫn | Vai trò |
|---|---|
| `EventManagement.csproj` | Target framework net10.0 và các gói NuGet |
| `Program.cs` | Đăng ký MVC, EF Core, Identity, bộ lọc chống CSRF và middleware; routing mặc định |
| `appsettings.json` | Chuỗi kết nối DefaultConnection |
| `Properties/launchSettings.json` | Profile Development, cổng 7240 HTTPS và 5240 HTTP |
| `Controllers/HomeController.cs` | Lấy tối đa 3 sự kiện chưa kết thúc, sắp xếp theo StartTime |
| `Controllers/` | Xử lý request, CRUD, đăng ký, tài khoản |
| `Models/`, `ViewModels/` | Thực thể và dữ liệu biểu mẫu/danh sách |
| `Data/`, `Migrations/` | DbContext, dữ liệu mẫu và migration |
| `Views/`, `wwwroot/` | Razor, CSS, JavaScript và ảnh |
| `TEST_CASES.md` | Kết quả kiểm thử được ghi nhận |

## 4. Cài đặt và chạy local

### 4.1. Chuẩn bị

Cài .NET 10 SDK, SQL Server (Express hoặc instance hiện có), SSMS và VS Code (khuyến nghị C# Dev Kit). Dùng Windows Authentication trong môi trường học tập.

Clone **main** để lấy mã nguồn tích hợp; nhánh Long là nhánh làm việc cá nhân, không dùng như bộ cài độc lập. Các lệnh chạy trong thư mục chứa `EventManagement.csproj`.

```powershell
git clone https://github.com/azzazzazza109-ctrl/CMCUEvent.git
cd CMCUEvent
dotnet --version
dotnet restore
dotnet build
```

Nếu dự án chưa đủ tệp sau khi clone, kiểm tra trạng thái tích hợp trước khi tiếp tục. Mở `appsettings.json`, chỉnh `Server` theo tên instance trong SSMS (mặc định `localhost\\SQLEXPRESS` trong JSON). Database là `EventManagementDb`; chuỗi mẫu dùng Windows Authentication. `TrustServerCertificate=True` chỉ phù hợp máy học tập/local.

### 4.2. Cơ sở dữ liệu

Nếu chưa có công cụ EF, cài một lần:

```powershell
dotnet tool install --global dotnet-ef --version 10.0.15
```

Nếu đã cài, kiểm tra `dotnet ef --version` và cập nhật về phiên bản tương thích khi cần. Mở terminal mới nếu lệnh chưa nhận.

```powershell
dotnet ef migrations list
dotnet ef database update
```

Migration `20261126104304_InitialCreate` đã có trong `main` lúc kiểm tra. Không tạo thêm migration InitialCreate, không xóa database cũ. Sao lưu và kiểm tra chuỗi kết nối trước khi cập nhật một database có dữ liệu. Mở SSMS để kiểm tra 11 bảng.

### 4.3. Khởi tạo tài khoản và dữ liệu mẫu (chỉ khi cần)

Dùng database học tập riêng. Seed tạo hai role, tài khoản Admin/User và dữ liệu mẫu khi chạy ở Development. Nếu đã có dữ liệu, không cần seed lại. Chọn mật khẩu riêng đủ mạnh và không đăng chúng lên GitHub. Nhập giá trị vào biến môi trường của phiên PowerShell; không lưu trong appsettings hoặc README.

```powershell
$env:ASPNETCORE_ENVIRONMENT = 'Development'
$env:Seed__AdminEmail = Read-Host 'Email Admin demo'
$env:Seed__AdminPassword = [System.Net.NetworkCredential]::new('',(Read-Host 'Mat khau Admin' -AsSecureString)).Password
$env:Seed__UserPassword = [System.Net.NetworkCredential]::new('',(Read-Host 'Mat khau User demo' -AsSecureString)).Password
dotnet run -- --seed
Remove-Item Env:Seed__AdminEmail, Env:Seed__AdminPassword, Env:Seed__UserPassword
```

User mẫu sử dụng email `student@event.test`. Seed không thay mật khẩu tài khoản đã tồn tại; không tự nâng quyền tài khoản có role khác. Nếu Events đã có dữ liệu, seed không tạo lại 8 sự kiện mẫu. Không công khai tài khoản hoặc dữ liệu demo. Kiểm tra cả mã nguồn và lịch sử Git nếu từng đưa mật khẩu lên kho công khai; đổi mật khẩu đã lộ.

### 4.4. Chạy website

```powershell
dotnet dev-certs https --trust
dotnet run
```

Mở `https://localhost:7240` hoặc `http://localhost:5240` theo địa chỉ thực tế Terminal hiển thị. Ctrl+C để dừng. Không cần npm hoặc Node.js.

## 5. Kiểm thử

Theo báo cáo nhóm, ngày 26/11/2026 kiểm thử thủ công trên Windows, SQL Server và trình duyệt Chrome: 26 ca, lần đầu 23 PASS / 3 FAIL, ghi nhận 4 lỗi; sau sửa kết quả tổng hợp 26/26 đạt. Có 4 ca ghi kết quả lần 2 riêng (TC-02, 11, 12, 20); các ô khác để trống. Xem [TEST_CASES.md](TEST_CASES.md) để biết kết quả, giới hạn minh chứng và cách kiểm thử lại. Đây là kết quả bản chạy cục bộ của nhóm, không phải một lần chạy mới trên commit GitHub hiện tại.

## 6. Build, Publish và IIS

```powershell
dotnet build -c Release
dotnet publish -c Release -o ..\Publish_CMCU_Event
```

Trên Windows cài IIS và .NET 10 Hosting Bundle. Tạo Application Pool `CMCUEventPool` (No Managed Code, Integrated); tạo site `CMCUEvent` trỏ tới thư mục Publish, binding HTTP `127.0.0.1:8080`, host name trống. Cấp quyền đọc/thực thi thư mục Publish, quyền Modify riêng cho `wwwroot/uploads`. Khi dùng Windows Authentication và SQL Server trên cùng máy, tạo login/user cho `IIS APPPOOL\CMCUEventPool` và chỉ cấp quyền dữ liệu cần thiết (`db_datareader`, `db_datawriter` trong bản demo); không cấp sysadmin/db_owner. Sao lưu database và uploads trước khi publish lại.

Mở `http://127.0.0.1:8080`. Nếu lỗi 400 Invalid Hostname, kiểm tra binding; nếu lỗi SQL 4060, kiểm tra database, connection string và quyền của app pool. Nhóm đã xử lý hai lỗi này và chạy thành công IIS local theo minh chứng ngày 26/11/2026. Nếu dùng môi trường production, cấu hình chuỗi kết nối và secret ngoài kho mã nguồn, chứng chỉ HTTPS/SQL hợp lệ; không dùng thông tin demo.

### Truy cập từ xa (demo tùy chọn)

```powershell
cloudflared tunnel --url http://127.0.0.1:8080
```

Chỉ chạy khi IIS hoạt động và đã bảo vệ tài khoản/dữ liệu. URL Quick Tunnel là tạm thời; giữ máy, IIS, SQL Server và tiến trình tunnel hoạt động. Báo cáo mới nhất ghi nhận kiểm tra kết nối tunnel PASS, chưa xác nhận truy cập từ thiết bị ngoài mạng. Không mở SQL Server trực tiếp ra Internet.

## 7. Quản lý tiến độ và bàn giao

Sprint 0: phát biểu bài toán; Sprint 1: khảo sát; Sprint 2: phân tích và thiết kế; Sprint 3: triển khai, tích hợp và kiểm thử; Sprint 4: đóng gói và bàn giao. Trello theo dõi 25 nhiệm vụ; Drive lưu tài liệu và minh chứng; GitHub quản lý nhánh, commit và PR. Kiểm tra `main`, build và retest trước khi chốt bản bàn giao. Không ghi đè nhánh thành viên bằng force push.

Hệ thống hiện ở phạm vi đồ án; chưa có kiểm thử tải lớn, kiểm toán bảo mật toàn diện hoặc log nghiệm thu đầy đủ trên phiên bản GitHub cuối cùng.
