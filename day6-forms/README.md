# 🧮 Buổi 6: Biểu mẫu nhập liệu (Forms & Input Elements)

## 🎯 Mục tiêu
- Hiểu cấu trúc và cơ chế hoạt động của biểu mẫu HTML5.
- Nắm rõ các thẻ `<form>`, `<input>`, `<label>`, `<button>`, `<select>`, `<textarea>`.
- Biết cách sử dụng các thuộc tính kiểm tra dữ liệu (validation).

---

## 🧩 1. Thẻ & Thuộc tính chính

### `<form>`
- **Ý nghĩa:** Vùng chứa các phần tử nhập liệu.
- **Thuộc tính:**  
  - `action`: nơi gửi dữ liệu.  
  - `method`: GET hoặc POST.

```html
<form action="/submit" method="post">
  ...
</form>
```

---

### `<label>`
- Mô tả cho một input, giúp tăng khả năng truy cập (accessibility).

```html
<label for="username">Tên người dùng:</label>
<input id="username" name="username" />
```

---

### `<input>`
- Là phần tử nhập liệu cơ bản nhất.
- **Thuộc tính phổ biến:**  
  `type`, `name`, `value`, `placeholder`, `required`, `disabled`, `checked`.

**Ví dụ:**
```html
<input type="text" name="email" placeholder="Nhập email" required />
<input type="password" name="pass" placeholder="Mật khẩu" required />
```

---

### `<textarea>`
- Dùng cho nhập nội dung dài.

```html
<textarea name="message" rows="4" cols="50" placeholder="Nhập tin nhắn..."></textarea>
```

---

### `<select>` & `<option>`
- Tạo danh sách chọn.

```html
<select name="city">
  <option value="hn">Hà Nội</option>
  <option value="hcm">TP. Hồ Chí Minh</option>
</select>
```

---

### `<button>`
- Nút bấm gửi hoặc thao tác khác.

```html
<button type="submit">Gửi</button>
<button type="reset">Xóa</button>
```

---

### Validation HTML5
- Thuộc tính: `required`, `pattern`, `min`, `max`, `maxlength`, `type`.
- Trình duyệt tự hiển thị cảnh báo nếu không hợp lệ.

**Ví dụ:**
```html
<input type="email" required />
<input type="number" min="18" max="100" />
```

---

## 🧪 2. Mini Test

1. `action` và `method` trong `<form>` dùng để làm gì?
2. `<label>` có tác dụng gì đối với `<input>`?
3. Khác biệt giữa `<input type="submit">` và `<button type="submit">`?
4. Khi nào nên dùng `<textarea>`?
5. Thuộc tính nào giúp form kiểm tra dữ liệu tự động?
