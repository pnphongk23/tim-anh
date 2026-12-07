# Tìm ảnh có mặt mình (bản web gọi thẳng Drive API)

Trang tĩnh, không cần server. Nhận diện mặt chạy trong trình duyệt (YuNet + SFace (OpenCV Zoo, chạy bằng onnxruntime-web)),
ảnh lấy bằng thumbnail 1600px của Drive.

## 1. Đưa trang lên mạng (chọn 1 cách)

**Netlify Drop (nhanh nhất, ~1 phút)**
Vào https://app.netlify.com/drop, kéo cả thư mục này vào. Nhận link dạng `https://ten-gi-do.netlify.app`.

**GitHub Pages**
Tạo repo mới, upload toàn bộ file trong thư mục này, rồi vào Settings → Pages →
Source: `Deploy from a branch`, branch `main`, thư mục `/ (root)`.
Link sẽ là `https://<tên-github>.github.io/<tên-repo>/`.

## 2. Tạo OAuth Client ID (làm 1 lần)

Vào https://console.cloud.google.com:

1. Tạo project mới → **APIs & Services → Library** → bật **Google Drive API**.
2. **OAuth consent screen** → loại *External* → điền tên app, email.
   Ở mục *Test users* thêm email của bạn và của những người sẽ dùng (tối đa 100 người).
3. **Credentials → Create credentials → OAuth client ID** → loại **Web application**.
   Ở *Authorized JavaScript origins* thêm link trang ở bước 1, chỉ phần gốc,
   ví dụ `https://ten-gi-do.netlify.app` hoặc `https://<tên-github>.github.io`
   (không có dấu `/` cuối, không có đường dẫn repo).
4. Copy Client ID.

## 3. Điền Client ID

Mở `config.js`, thay `DAN_CLIENT_ID_VAO_DAY.apps.googleusercontent.com` bằng Client ID,
rồi upload lại file này (Netlify: kéo thả lại cả thư mục; GitHub: sửa file trên web).

## Dùng

Đăng nhập Google → thêm 2–5 ảnh rõ mặt (tránh ảnh đội mũ che mặt) → dán link thư mục →
Bắt đầu quét. Kéo "Độ giống tối thiểu" để lọc lại ngay; mặc định 0,45 (kéo xuống 0,40 nếu muốn thấy nhiều ảnh hơn).
Kết quả quét được lưu trong trình duyệt nên lần sau không phải tải lại.

## Lưu ý

- Google sẽ hiện cảnh báo "Google chưa xác minh ứng dụng này" vì app đang ở chế độ thử nghiệm:
  bấm *Nâng cao → Tiếp tục*. Chỉ email trong *Test users* đăng nhập được.
- Người dùng phải có quyền xem thư mục Drive cần quét.
- Không mở trực tiếp file `index.html` bằng `file://`: phải chạy qua link http(s) đã khai báo ở bước 2.
