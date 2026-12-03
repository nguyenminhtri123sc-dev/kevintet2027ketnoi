# Tết 2027

Trang web Tết 2027: kho game, phòng chúc Tết (gọi nhóm), lì xì Admin, lưu giữ & khoe kỷ niệm Tết.

## Đăng lên GitHub Pages
1. Tạo repository mới trên GitHub (ví dụ `tet2027`), tải toàn bộ các file trong thư mục này lên nhánh `main`.
2. Vào **Settings → Pages** → mục *Build and deployment* chọn **Deploy from a branch** → Branch `main`, thư mục `/ (root)` → **Save**.
3. Đợi 1–2 phút, trang có địa chỉ `https://<tên-github>.github.io/<tên-repo>/` (https nên dùng được camera/micro).
4. Vào Firebase Console → **Authentication → Settings → Authorized domains** → thêm `<tên-github>.github.io`. Nếu bỏ qua bước này, đăng nhập sẽ báo lỗi.

## Luật bảo mật Firebase (bắt buộc)
Thư mục `firebase/` chứa `firestore.rules` và `storage.rules`. Dán nội dung vào Firebase Console (Firestore → Rules, Storage → Rules) rồi bấm Publish. Admin: `nguyenminhtri123@gmail.com`.
