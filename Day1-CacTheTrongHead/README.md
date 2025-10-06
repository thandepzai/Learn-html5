# 📘 Buổi 1: Các thẻ trong `<head>`

## 🎯 Mục tiêu
- Hiểu vai trò của phần `<head>` trong tài liệu HTML.  
- Biết cách khai báo thông tin meta, tiêu đề, favicon, CSS nội tuyến.  
- Biết tác dụng của thẻ `<base>` và cách áp dụng thực tế.

---

## 🧩 1. Cấu trúc mẫu

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Buổi 1 – Các thẻ trong head</title>
    <link rel="icon" href="favicon.ico" />
    <style>
      body {
        font-family: sans-serif;
        background-color: #f6f6f6;
      }
    </style>
    <base href="https://example.com/docs/" />
  </head>
  <body>
    <h1>Xin chào HTML5!</h1>
  </body>
</html>
```

---

## 🧱 2. Các thẻ chính trong `<head>`

### `<title>`
**Ý nghĩa:** Tiêu đề trang hiển thị trên tab trình duyệt, bookmark, công cụ tìm kiếm.  

**Ràng buộc:**
- Chỉ được **một** thẻ `<title>` trong mỗi tài liệu.
- Nội dung ngắn gọn, ≤ 60 ký tự.

---

### `<meta>`
**Ý nghĩa:** Khai báo thông tin mô tả, charset, từ khóa, tác giả, viewport...

**Ví dụ:**
```html
<meta charset="UTF-8" />
<meta name="description" content="Khóa học HTML5 cơ bản" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

**Ràng buộc:**
- `charset` nên đặt **đầu tiên** trong `<head>`.
=> Giúp trình duyệt biết bộ mã ký tự ngay từ đầu (thường là UTF-8), tránh lỗi hiển thị tiếng Việt hoặc ký tự đặc biệt.
- `viewport` giúp trang hiển thị đúng tỷ lệ trên thiết bị di động.
=> Làm cho trang responsive (co giãn theo màn hình). Nếu thiếu, trang web sẽ bị phóng to/nhỏ sai tỉ lệ trên điện thoại.
- `description` hỗ trợ SEO, hiển thị trong kết quả tìm kiếm.
=> Dòng mô tả ngắn gọn nội dung trang, xuất hiện dưới tiêu đề trên Google.

---

### `<link>`
**Ý nghĩa:** Liên kết đến tài nguyên ngoài (CSS, favicon, font...).  

**Ví dụ:**
```html
<link rel="stylesheet" href="styles/main.css" />
<link rel="icon" href="favicon.ico" />
```

**Thuộc tính phổ biến:**
- `rel`: mô tả quan hệ (ví dụ `stylesheet`, `icon`, `preload`, `manifest`).
- `href`: đường dẫn đến tài nguyên.

---

### `<style>`
**Ý nghĩa:** Chứa CSS nội tuyến trong tài liệu HTML.

**Ví dụ:**
```html
<style>
  body {
    font-family: sans-serif;
    background-color: #f6f6f6;
  }
</style>
```

**Thuộc tính:**  
- `type="text/css"` là mặc định (có thể bỏ qua).

---

### `<base>`
**Ý nghĩa:** trong HTML có chức năng định nghĩa URL gốc (base URL) mà mọi đường dẫn tương đối trong tài liệu sẽ dựa vào đó để tính ra đường dẫn tuyệt đối.

**Ví dụ:**
```html
<base href="https://example.com/docs/" />
<link rel="stylesheet" href="styles/main.css" />
<!-- => https://example.com/docs/styles/main.css --> 
```

**Ràng buộc:**
- Chỉ được phép có **một** `<base>` trong tài liệu.
- Phải đặt **trước** các thẻ `<link>` hoặc `<script>` sử dụng đường dẫn tương đối.

---

## 🧪 3. Thực hành
1. Tạo file `index.html` theo cấu trúc trên.  
2. Mở trong trình duyệt, quan sát:
   - Tab trình duyệt hiển thị tiêu đề từ `<title>`.
   - Mô tả SEO (nếu có).
   - CSS trong `<style>` được áp dụng.
   - Hiệu ứng của `<base>` khi dùng liên kết tương đối.

---

## 🎯 4. Mini test (ôn lại)

1. Thẻ `<title>` có thể xuất hiện nhiều lần không?  
2. Viết 1 thẻ `<meta>` để khai báo UTF-8.  
3. `<base>` có tác dụng gì? Cho ví dụ.  
4. Nếu không có `<meta name="viewport">`, chuyện gì xảy ra trên mobile?  
5. `<link>` và `<style>` khác nhau ở điểm nào?

---

## 🧠 Gợi ý ôn tập
- Hãy thử xóa `<base>` và xem đường dẫn có thay đổi không.  
- So sánh `<style>` và file CSS riêng (`.css`).  
- Tự viết 3 thẻ `<meta>` khác nhau cho website học HTML5 của bạn.
