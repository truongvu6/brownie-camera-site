# Brownie Camera — Vercel site + Email backend

## Deploy nhanh
1) Tạo repo GitHub, push toàn bộ thư mục này.
2) Vào Vercel → New Project → Import repo → Deploy.

## ENV để gửi email
- SMTP_HOST (vd: smtp.gmail.com)
- SMTP_PORT (587 hoặc 465)
- SMTP_USER (user SMTP / app password)
- SMTP_PASS (password SMTP)
- ORDER_EMAIL_TO (email cửa hàng nhận bản sao)
- ORDER_EMAIL_FROM (from email, tùy chọn)
- SITE_NAME (ví dụ: Brownie Camera)

Nếu không set ENV, API chạy **demo mode** (không gửi email, vẫn trả về ok để test).

## Ghi chú
- Sửa danh mục trong `script.js` (mảng CAMERAS).
- Quản trị & tài khoản là demo (localStorage). Làm thật: thêm DB/Auth (Supabase/Firebase).
- Thay `assets/logo.png` bằng logo thật.
