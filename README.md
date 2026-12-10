# Free Rô Bốt Online

Website React + Vite kết nối Supabase. Dữ liệu được chia sẻ qua cơ sở dữ liệu online. Dashboard admin nhận cập nhật trực tiếp qua Supabase Realtime.

## Chức năng

- Đăng ký và đăng nhập bằng Supabase Auth.
- Người dùng gửi tên game, trò chơi, gói/số lượng và ghi chú.
- Người dùng chỉ xem dữ liệu của chính mình.
- Admin xem dữ liệu của tất cả người dùng.
- Admin đổi trạng thái, xóa dữ liệu và tìm kiếm.
- Dashboard tự tải lại khi có bản ghi mới.
- Row Level Security bảo vệ quyền truy cập ở cấp cơ sở dữ liệu.

Website không yêu cầu hoặc lưu mật khẩu tài khoản game.

## 1. Tạo dự án Supabase

1. Truy cập https://supabase.com và tạo dự án.
2. Mở SQL Editor.
3. Mở file `supabase/schema.sql`, sao chép toàn bộ nội dung và chạy.
4. Vào Project Settings > API. Sao chép Project URL và publishable key (hoặc anon key nếu dự án đang dùng key cũ).

## 2. Cấu hình website

Cài Node.js bản LTS. Trong thư mục dự án, tạo file `.env` bằng cách sao chép `.env.example`.

Điền thông tin:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

Không đưa `service_role` key vào file `.env` của website. Không chia sẻ key bí mật.

Cài đặt và chạy:

```bash
npm install
npm run dev
```

Mở địa chỉ local mà Vite hiển thị.

## 3. Tạo admin

1. Mở website, đăng ký tài khoản bằng email admin dự định sử dụng.
2. Trong Supabase, vào Authentication > Users, tìm email vừa đăng ký và xác nhận tài khoản nếu cần.
3. Mở SQL Editor, chạy lệnh sau, thay email bằng email admin:

```sql
update public.profiles
set role = 'admin'
where email = 'admin@example.com';
```

4. Đăng xuất rồi đăng nhập lại. Dashboard sẽ hiện quyền ADMIN.

Chỉ cấp quyền admin cho tài khoản do bạn kiểm soát. Không cho người dùng tự sửa `profiles.role`.

## 4. Đưa website lên mạng

Có thể triển khai bằng Vercel hoặc Netlify:

1. Đẩy thư mục dự án lên GitHub.
2. Tạo project mới trên Vercel, kết nối repository.
3. Thêm hai biến môi trường `VITE_SUPABASE_URL` và `VITE_SUPABASE_ANON_KEY`.
4. Deploy.
5. Trong Supabase Authentication > URL Configuration, đặt Site URL thành domain website và thêm domain đó vào Redirect URLs.

## 5. Lưu ý vận hành

- Dashboard cập nhật khi Supabase Realtime gửi sự kiện. Nếu chưa hoạt động, kiểm tra bảng `submissions` đã nằm trong publication `supabase_realtime`.
- Cấu hình SMTP riêng trong Supabase nếu muốn email xác nhận tài khoản hoạt động ổn định khi mở công khai.
- Dùng HTTPS khi đưa website lên mạng.
- Không lưu mật khẩu game, mã OTP, cookie hoặc thông tin đăng nhập của dịch vụ khác.
- Nên bật giới hạn đăng ký và CAPTCHA trong Supabase Auth nếu website bị spam.
- Sao lưu dữ liệu định kỳ trong Supabase.
