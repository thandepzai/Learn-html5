# 🧾 Buổi 4: Text & Inline Content

## 🎯 Mục tiêu
- Hiểu và sử dụng các thẻ văn bản cơ bản trong HTML5.
- Nắm được sự khác biệt giữa thẻ block và inline.
- Biết cách kết hợp các thẻ inline để tạo cấu trúc nội dung rõ ràng, dễ đọc, hỗ trợ SEO và accessibility.

---

## 🧱 1. Các thẻ văn bản phổ biến

### `<p>` — Đoạn văn
- Dùng để bao nội dung văn bản thông thường.
- Mỗi `<p>` là **một khối block riêng**.

```html
<p>Đây là một đoạn văn bản mẫu.</p>
```

---

### `<h1>` – `<h6>` — Tiêu đề
- Thể hiện cấp độ tiêu đề từ lớn nhất (`<h1>`) đến nhỏ nhất (`<h6>`).
- Hỗ trợ SEO và định hướng nội dung.

```html
<h1>Tiêu đề chính</h1>
<h2>Tiêu đề phụ</h2>
```

---

### `<a>` — Liên kết
- Dùng để dẫn tới trang khác hoặc một vị trí trong trang.

```html
<a href="https://example.com">Truy cập Example</a>
```

**Thuộc tính:**  
- `target="_blank"`: mở trong tab mới.  
- `rel="noopener noreferrer"`: bảo mật khi mở tab mới.

---

### `<em>` & `<strong>`
- `<em>`: nhấn mạnh (in nghiêng, mang nghĩa ngữ pháp).  
- `<strong>`: quan trọng hơn (in đậm, mang nghĩa trọng tâm).

```html
<p><em>Chú ý:</em> Đây là nội dung <strong>rất quan trọng</strong>.</p>
```

---

### `<span>` — Bao inline
- Không mang ý nghĩa ngữ pháp, dùng để bọc hoặc style đoạn nhỏ trong văn bản.

```html
<p>Tôi <span style="color:red;">thích màu đỏ</span>.</p>
```

---

### `<time>` — Thời gian
- Dùng để đánh dấu dữ liệu thời gian có thể máy hiểu.

```html
<time datetime="2025-10-07">07/10/2025</time>
```

---

### `<blockquote>` — Trích dẫn dài
- Dành cho đoạn trích dẫn có nguồn rõ ràng.

```html
<blockquote cite="https://example.com">
  Học HTML là nền tảng của lập trình web.
</blockquote>
```

---

## 💡 Ghi nhớ
- **Block-level:** `<p>`, `<blockquote>`, `<h1>`–`<h6>`.
- **Inline-level:** `<a>`, `<em>`, `<strong>`, `<span>`, `<time>`.
- Dùng đúng ngữ nghĩa giúp cải thiện SEO và hỗ trợ trình đọc màn hình (screen reader).

---

## 🧠 Mini Test
1. Thẻ nào dùng để nhấn mạnh về ngữ nghĩa, không chỉ về hình thức?
2. Thẻ nào thể hiện thời gian mà trình duyệt có thể hiểu?
3. `<strong>` khác gì với `<b>`?
