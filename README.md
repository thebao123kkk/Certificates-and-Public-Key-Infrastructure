# 🔐 Xây Dựng Hệ Thống Mạng Doanh Nghiệp Tích Hợp PKI Trên Windows Server 2019

> **Báo cáo cuối kỳ môn: Quản Trị Hệ Thống Mạng**  
> **Chuyên ngành:** Mạng Máy Tính và Truyền Thông Dữ Liệu — Khoa Công Nghệ Thông Tin  
> **Giảng viên hướng dẫn:** ThS. Lê Viết Thanh

---

## 👥 Thông Tin Tác Giả

| STT | Họ và Tên | MSSV |
|-----|-----------|------|
| 1 | **Đặng Hoàng Phú** | 52300237 |
| 2 | **Tiêu Thế Bảo** | 52300180 |

> 📌 **Lớp:** 23050401 &nbsp;|&nbsp; **Khóa:** 27 &nbsp;|&nbsp; **Năm học:** 2024–2025

---

## 📋 Mô Tả Đề Tài

Đề tài xây dựng mô hình **hệ thống mạng doanh nghiệp thu nhỏ** trên nền tảng **Windows Server 2019**, tích hợp **hạ tầng khóa công khai (PKI — Public Key Infrastructure)** nhằm đảm bảo quản trị tập trung và bảo mật toàn diện cho các dịch vụ nội bộ.

### 🌐 Về Windows Server 2019

**Windows Server 2019** là hệ điều hành máy chủ của Microsoft, ra mắt năm 2018, được xây dựng trên nền Windows Server 2016 với nhiều cải tiến đáng kể:

- **Active Directory Domain Services (AD DS):** Quản lý tập trung người dùng, máy tính, phân quyền và chính sách bảo mật (Group Policy) trên toàn mạng.
- **Active Directory Certificate Services (AD CS):** Xây dựng hạ tầng PKI nội bộ, cấp phát và quản lý chứng chỉ số (X.509) cho các dịch vụ và người dùng.
- **DNS Server:** Phân giải tên miền nội bộ, tích hợp với Active Directory để định vị tài nguyên trong domain.
- **DHCP Server:** Tự động cấp phát địa chỉ IP và thông tin cấu hình mạng cho các thiết bị trong domain.
- **Internet Information Services (IIS 10):** Web server hỗ trợ HTTP/2, HTTPS/TLS, cô lập ứng dụng qua Application Pools.
- **Routing and Remote Access Service (RRAS):** Hỗ trợ VPN với xác thực chứng chỉ số (EAP-TLS), tạo kênh truyền an toàn cho nhân viên từ xa.
- **File Services (SMB):** Lưu trữ và chia sẻ dữ liệu tập trung với phân quyền NTFS và mã hóa EFS.

### 🎯 Mục Tiêu Đề Tài

Đề tài hướng đến giải quyết các bài toán bảo mật thực tế trong doanh nghiệp:

1. **Xây dựng hệ thống PKI phân cấp** (Root CA → Subordinate CA) theo chuẩn doanh nghiệp
2. **Triển khai Domain Controller** — quản lý tập trung danh tính, xác thực bằng Kerberos và áp đặt chính sách qua GPO
3. **Bảo mật Web Server** — cấp chứng chỉ SSL/TLS, phục vụ HTTPS không cảnh báo trên client
4. **Xác thực VPN bằng chứng chỉ** (EAP-TLS) — thay thế username/password truyền thống
5. **Bảo mật File Server** — phân quyền NTFS, mã hóa dữ liệu nhạy cảm bằng EFS
6. **Tự động hóa cấp phát chứng chỉ** cho client thông qua Group Policy Auto Enrollment

### 🗺️ Mô Hình Mạng & Địa Chỉ IP

```
                        [ Internet / NAT ]
                               |
                    [ VMware Virtual Network ]
                          192.168.10.0/24
         ┌──────────────────────────────────────────┐
         │                                          │
   [Domain Controller]                         [Root CA]
     DC01 — .20                              CA — .5
     (AD DS, DNS, DHCP)               (Standalone Root CA)
         │
   ┌─────┼──────────────────┐
   │     │                  │
[Web01] [VPN01]           [FILE01]
  .30    .60                .50
(IIS/HTTPS) (RRAS/EAP-TLS) (File Server)
         │
   [CLIENT01 .71] [CLIENT02 .72]
      (Windows 10 — Domain Joined)
```

| Máy chủ / Thiết bị | Hostname | Địa chỉ IP | Gateway | DNS |
|---|---|---|---|---|
| Root CA | CA | 192.168.10.5 | 192.168.10.1 | 192.168.10.20 |
| Domain Controller | DC01 | 192.168.10.20 | 192.168.10.1 | 127.0.0.1 |
| Web Server | WEB01 | 192.168.10.30 | 192.168.10.1 | 192.168.10.20 |
| File Server | FILE01 | 192.168.10.50 | 192.168.10.1 | 192.168.10.20 |
| VPN Server | VPN01 | 192.168.10.60 | 192.168.10.1 | 192.168.10.20 |
| Client 01 | CLIENT01 | 192.168.10.71 | 192.168.10.1 | 192.168.10.20 |
| Client 02 | CLIENT02 | 192.168.10.72 | 192.168.10.1 | 192.168.10.20 |

> **Domain:** `baophu.com` &nbsp;|&nbsp; **Subnet:** `192.168.10.0/24`

---

## 📁 Cấu Trúc Thư Mục

```
52300237_52300180/
│
├── 📄 52300237_52300180_BaoCao.pdf     # Báo cáo đề tài (bản PDF hoàn chỉnh)
├── 📦 52300237_52300180_Latex.zip      # Mã nguồn LaTeX của báo cáo
├── 📊 52300237_52300180_Slide.pdf      # Slide thuyết trình
└── 📖 README.md                        # File hướng dẫn này
```

---

## 🚀 Hướng Dẫn Sử Dụng & Tái Triển Khai

### Yêu Cầu Hệ Thống

| Phần mềm / Tài nguyên | Yêu cầu |
|---|---|
| Phần mềm ảo hóa | VMware Workstation Pro (hoặc VMware Player) |
| Hệ điều hành máy chủ | Windows Server 2019 (Standard/Datacenter) |
| Hệ điều hành client | Windows 10 Pro / Enterprise / Education |
| RAM khuyến nghị | Tối thiểu 16 GB (cho toàn bộ hệ thống) |
| Dung lượng lưu trữ | Tối thiểu 100 GB trống |

---

### Bước 1 — Chuẩn Bị Môi Trường Ảo Hóa

1. Cài đặt **VMware Workstation Pro**
2. Tạo các máy ảo (VM) theo bảng địa chỉ IP ở trên
3. Cài **Windows Server 2019 (Server Core hoặc Desktop Experience)** cho các máy chủ
4. Cài **Windows 10** cho các máy client
5. Cấu hình card mạng tất cả VM cùng dải `192.168.10.0/24` (Host-only hoặc Custom VMnet)

---

### Bước 2 — Triển Khai Domain Controller (DC01)

```powershell
# Cài đặt vai trò Active Directory
Install-WindowsFeature AD-Domain-Services
Install-ADDSForest

# Cài đặt và ủy quyền DHCP
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerInDC -DnsName "baophu.com" -IPAddress 192.168.10.20

# Tạo DHCP Scope
Add-DhcpServerv4Scope -Name "LAN-Scope" -StartRange 192.168.10.70 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -Router 192.168.10.1
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.20 -DnsDomain "baophu.com"

# Tạo cấu trúc OU
New-ADOrganizationalUnit -Name "Administration"
New-ADOrganizationalUnit -Name "Employee-Accounts"
New-ADOrganizationalUnit -Name "Servers"
New-ADOrganizationalUnit -Name "PKI-Infrastructure"

# Kích hoạt Group Policy Auto Enrollment
Install-WindowsFeature GPMC
New-GPO -Name "PKI-AutoEnroll-User"
New-GPO -Name "PKI-AutoEnroll-Computer"
```

---

### Bước 3 — Triển Khai Hệ Thống PKI (Root CA + Sub CA)

**3.1 — Cài đặt Root CA (Standalone, độc lập khỏi domain):**

```powershell
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority `
  -CAType StandaloneRootCA `
  -CACommonName "ABC-ROOT-CA" `
  -KeyLength 4096 `
  -HashAlgorithm SHA256 `
  -ValidityPeriod Years `
  -ValidityPeriodUnits 20 `
  -Force

# Xuất chứng chỉ Root CA
cmd /c "certutil -f -ca.cert C:\PKI\ABC-ROOT-CA.cer"

# Publish vào Domain (chạy trên DC)
certutil -dspublish -f C:\PKI\ABC-ROOT-CA.cer RootCA

# Tắt Root CA sau khi publish (bảo mật)
shutdown /s /t 0
```

**3.2 — Cài đặt Subordinate CA (Enterprise CA, join domain):**

```powershell
Add-Computer -Domain "baophu.com" -Restart

Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority `
  -CAType EnterpriseSubordinateCA `
  -CACommonName "ABC-ISSUING-CA" `
  -KeyLength 4096 `
  -HashAlgorithm SHA256 `
  -Force `
  -OutputCertRequestFile C:\PKI\ABC-ISSUING-CA.req

# Sau khi Root CA ký: hoàn tất cài đặt Sub CA
certutil -installcert C:\PKI\ABC-ISSUING-CA.cer
certutil -dspublish -f C:\PKI\ABC-ISSUING-CA.cer SubCA
```

---

### Bước 4 — Cấu Hình Web Server (HTTPS)

```powershell
# Join domain và cài IIS
Add-Computer -Domain "baophu.com" -Restart
Install-WindowsFeature Web-Server

# Tạo Certificate Request
notepad C:\web01.inf
# (Điền thông tin CN=web01.baophu.com, xem báo cáo để biết nội dung file .inf)

certreq -new C:\web01.inf C:\web01.req
certreq -submit C:\web01.req C:\web01.cer
certreq -accept C:\web01.cer

# Gán chứng chỉ vào IIS (HTTPS port 443)
Import-Module WebAdministration
$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.Subject -like "*web01.baophu.com*" }
New-WebBinding -Name "Default Web Site" -Protocol https -Port 443
Get-Item "Cert:\LocalMachine\My\$($cert.Thumbprint)" | New-Item "IIS:\SslBindings\0.0.0.0!443"
```

**Kiểm tra:** Từ máy client, mở trình duyệt truy cập `https://web01.baophu.com` — trang web hiển thị không có cảnh báo bảo mật ✅

---

### Bước 5 — Cấu Hình VPN Server (EAP-TLS)

```powershell
# Cài đặt vai trò RRAS
Install-WindowsFeature RemoteAccess -IncludeManagementTools
Install-WindowsFeature Routing

# Cấp chứng chỉ cho VPN Server
notepad vpn-server.inf
# (Điền CN=VPN.baophu.com — xem báo cáo để biết nội dung file .inf)

certreq -new vpn-server.inf vpn-server.req
certreq -submit vpn-server.req vpn-server.cer
certreq -accept vpn-server.cer

# Kích hoạt RRAS
netsh ras set conf confstate = enabled
Restart-Service RemoteAccess

# Đăng ký NPS với Active Directory
netsh nps add registeredserver
```

**Kiểm tra:** Từ máy client, kết nối VPN tới `VPN.baophu.com` bằng chứng chỉ (EAP-TLS) — không cần nhập mật khẩu ✅

---

### Bước 6 — Cấu Hình File Server

```powershell
# Join domain và cài đặt File Server
Add-Computer -DomainName "baophu.com" -Restart
Install-WindowsFeature FS-FileServer -IncludeManagementTools

# Cấu hình ổ đĩa lưu trữ
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "DataDisk"

# Mã hóa thư mục nhạy cảm bằng EFS
New-Item -ItemType Directory -Path "E:\SensitiveData"
cipher /e "E:\SensitiveData"

# Phân quyền NTFS
icacls E:\SensitiveData /inheritance:r
icacls E:\SensitiveData /grant "BAOPHU\Domain Admins:(F)"
icacls E:\SensitiveData /grant "BAOPHU\Employee-File-Access:(OI)(CI)(M)"

# Tạo SMB Share
New-SmbShare `
  -Name "SensitiveData" `
  -Path "E:\SensitiveData" `
  -FullAccess "BAOPHU\Domain Admins" `
  -ChangeAccess "BAOPHU\Employee-File-Access"
```

**Kiểm tra:** Từ máy client, nhấn `Win + R` → gõ `\\FILE01\SensitiveData` → truy cập thư mục chia sẻ theo đúng phân quyền ✅

---

### Bước 7 — Kiểm Thử Tổng Thể

| Dịch vụ | Cách kiểm tra | Kết quả mong đợi |
|---|---|---|
| **Domain Controller** | Đăng nhập user domain trên Client | Xác thực thành công, GPO áp dụng |
| **PKI / CA** | Xem Certificate Store trên Client | Chuỗi tin cậy Root CA → Sub CA hợp lệ |
| **Web Server (HTTPS)** | Mở `https://web01.baophu.com` | Trang web hiển thị, không cảnh báo bảo mật |
| **VPN (EAP-TLS)** | Kết nối VPN bằng chứng chỉ | Kết nối thành công, không dùng mật khẩu |
| **File Server** | Truy cập `\\FILE01\SensitiveData` | Chỉ user có quyền mới truy cập được |
| **DHCP** | `ipconfig` trên Client | Nhận IP tự động từ dải `192.168.10.70–200` |

---

## 📖 Tài Liệu Tham Khảo

- Báo cáo chi tiết: `52300237_52300180_BaoCao.pdf`
- Slide thuyết trình: `52300237_52300180_Slide.pdf`
- [RFC 5280 — X.509 PKI Certificate Profile](https://www.rfc-editor.org/info/rfc5280)
- [ITU-T X.509 — Directory: Public-key and attribute certificate frameworks](https://www.itu.int/rec/T-REC-X.509-201910-I)
- [NIST SP 800-32 — Introduction to Public Key Technology](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-32.pdf)
- [Microsoft Docs — Active Directory Certificate Services](https://docs.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview)

---

## 📝 Ghi Chú

> ⚠️ Toàn bộ hệ thống được triển khai trong môi trường ảo hóa VMware, mô phỏng hạ tầng doanh nghiệp. Các địa chỉ IP và tên domain (`baophu.com`) là nội bộ, không truy cập được từ Internet.

> 💡 Root CA được **tắt (offline)** sau khi ký chứng chỉ cho Sub CA — đây là thực hành bảo mật tốt nhất (best practice) trong triển khai PKI thực tế.

> 📌 Để xem hướng dẫn cấu hình chi tiết kèm hình ảnh minh họa, vui lòng tham khảo file báo cáo PDF.

---

*© 2025 — Đặng Hoàng Phú (52300237) & Tiêu Thế Bảo (52300180) | Môn Quản Trị Hệ Thống Mạng | Khoa CNTT*
