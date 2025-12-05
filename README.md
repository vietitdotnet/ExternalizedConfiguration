# Externalized Configuration in ASP.NET Core

# (Cấu hình tách biệt bên ngoài trong ASP.NET Core)

ASP.NET Core hỗ trợ một hệ thống cấu hình mạnh mẽ cho phép bạn giữ các thông tin nhạy cảm **bên ngoài mã nguồn**, giúp tăng bảo mật, linh hoạt và dễ quản lý theo môi trường (Development / Production).
This document explains how to structure and manage configuration using:
Tài liệu này mô tả cách cấu trúc & quản lý cấu hình bằng:

* `appsettings.json`
* `appsettings.{Environment}.json`
* **User Secrets** (Development)
* **Environment Variables** (Production)

***

## 1\. Configuration File Structure

## (Cấu trúc các tệp cấu hình)

ASP.NET Core loads configuration in the following priority:
ASP.NET Core nạp cấu hình theo thứ tự ưu tiên sau:

1. Command-line arguments
2. Environment variables
3. User Secrets (Development only)
4. `appsettings.{Environment}.json`
5. `appsettings.json`

Files later in the list are **overridden** by earlier ones.
Các file phía dưới sẽ được **ghi đè** bởi các nguồn cấu hình phía trên.

***

## 2. `appsettings.json` (Base Configuration)

## (Cấu hình nền tảng)

This file stores default configuration and must be committed to source control.
Tệp này chứa cấu hình mặc định và **nên commit vào Git**.
Sensitive values should stay empty or placeholders.
Giá trị nhạy cảm phải để trống hoặc placeholder.

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Authentication": {
    "Google": {
      "ClientId": "",
      "ClientSecret": ""
    }
  },
  "JWT": {
    "Secret": "",
    "ValidIssuer": "MyApp.Api",
    "ValidAudience": "MyApp.Client",
    "AccessTokenValidityInSeconds": 3600
  },
  "ConnectionStrings": {
    "SQLServerAppDatabase": ""
  }
}
```

***

## 3. `appsettings.Development.json`

## (Cấu hình môi trường Development)

Used only when `ASPNETCORE_ENVIRONMENT=Development`.
Chỉ được dùng khi môi trường đang là Development.
Không nên chứa secret — secrets phải để trong **User Secrets**.
Do **không commit** User Secrets, nên bạn có thể commit file này.

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
}
```

***

## 4. `appsettings.Production.json`

## (Cấu hình môi trường Production)

Should not contain secrets — Production secrets come from **environment variables**.
Không chứa secret — Các secret phải được lấy từ **biến môi trường**.

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Error",
      "Microsoft.AspNetCore": "Warning"
    }
  },

```
***

## 5\. Development Secrets \(User Secrets\)

## (Quản lý secret trong môi trường Development)

### Initialize

### (Khởi tạo)

```
dotnet user-secrets init
```

### List

### (Xem danh sách)

```
dotnet user-secrets list
```

### Set secrets

### (Thiết lập secret)

```
dotnet user-secrets set "ConnectionStrings:SQLServerAppDatabase" "Server=DESKTOP-40F80LR\SQLEXPRESS;Database=PharamacyAppDb;Trusted_Connection=True;TrustServerCertificate=True;Encrypt=False;MultipleActiveResultSets=true"

dotnet user-secrets set "Authentication:Google:ClientId" "xxx-dev-client-id"
dotnet user-secrets set "Authentication:Google:ClientSecret" "xxx-dev-client-secret"

dotnet user-secrets set "JWT:Secret" "DevSecretKeyForJwt123!"
```

### Set Development environment

### (Thiết lập môi trường Development)

```
setx ASPNETCORE_ENVIRONMENT "Development"
```

***

## 6\. Production Secrets \(Environment Variables\)

## (Quản lý secret trong môi trường Production)

ASP.NET Core uses double underscores `__` to represent nested JSON keys.
ASP.NET Core dùng dấu gạch dưới kép `__` để biểu thị key lồng nhau.

### Set Production environment

### (Thiết lập môi trường Production)

```
setx ASPNETCORE_ENVIRONMENT "Production"
```

### Set Production secrets

### (Thiết lập secret cho Production)

```
setx ConnectionStrings__SQLServerAppDatabase "Server=PROD-SERVER;Database=PharmacyDb;Trusted_Connection=False;User Id=xxx;Password=xxx;"
setx JWT__Secret "prod-real-secret-987654"
setx Authentication__Google__ClientId "prod-google-id"
setx Authentication__Google__ClientSecret "prod-google-secret"
```

***

## 7\. Running the Application

## (Chạy ứng dụng)

Run without launch profile:
Chạy không dùng launch profile:

```
dotnet run --no-launch-profile
```

ASP.NET Core will automatically load the correct configuration set based on environment.
ASP.NET Core sẽ tự động chọn đúng file cấu hình dựa trên môi trường.

***

## 8\. Summary

## (Tóm tắt)

✔ Secrets are never stored in source code
✔ Secret không nằm trong mã nguồn
✔ Different configuration per environment
✔ Mỗi môi trường có cấu hình riêng
✔ Safe deployment for Production
✔ Deploy Production an toàn
✔ One codebase — multiple environments
✔ Một codebase – chạy nhiều môi trường