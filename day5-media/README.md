# 🎬 Buổi 5: Hình ảnh & Đa phương tiện (Media Elements)

## 🎯 Mục tiêu
- Hiểu cách nhúng hình ảnh, âm thanh, và video trong HTML5.
- Nắm rõ thuộc tính và hành vi của `<img>`, `<audio>`, `<video>`, `<figure>`, `<figcaption>`.
- Áp dụng thực tế với nhiều định dạng và nguồn phương tiện khác nhau.

---

## 🧩 1. Các thẻ chính

### `<img>`
- **Chức năng:** Hiển thị hình ảnh.
- **Thuộc tính chính:**
  - `src`: đường dẫn hình ảnh.
  - `alt`: văn bản thay thế (rất quan trọng cho SEO & accessibility).
  - `width`, `height`: kích thước hiển thị.
  - `loading="lazy"`: chỉ tải khi cần (giúp tăng hiệu suất).

**Ví dụ:**
```html
<img src="images/cat.jpg" alt="Một chú mèo đáng yêu" width="300" loading="lazy" />
```

---

### `<figure>` & `<figcaption>`
- Dùng để nhóm hình ảnh hoặc media có chú thích đi kèm.

**Ví dụ:**
```html
<figure>
  <img src="images/flower.jpg" alt="Hoa hướng dương" width="250" />
  <figcaption>Hình 1: Hoa hướng dương nở rộ</figcaption>
</figure>
```

---

### `<audio>`
- Dùng để phát âm thanh.

**Ví dụ:**
```html
<audio controls>
  <source src="audio/music.mp3" type="audio/mpeg" />
  Trình duyệt của bạn không hỗ trợ audio.
</audio>
```

**Thuộc tính:**  
`controls`, `autoplay`, `loop`, `muted`, `preload`.

---

### `<video>`
- Dùng để phát video.

**Ví dụ:**
```html
<video controls width="400" poster="images/preview.jpg">
  <source src="video/sample.mp4" type="video/mp4" />
  Trình duyệt của bạn không hỗ trợ video.
</video>
```

**Thuộc tính:**  
`controls`, `autoplay`, `loop`, `muted`, `poster`, `width`, `height`, `preload`.

---

### `<track>`
- Dùng để thêm phụ đề hoặc bản dịch cho video.

**Ví dụ:**
```html
<video controls>
  <source src="video/sample.mp4" type="video/mp4" />
  <track src="subs.vtt" kind="subtitles" srclang="vi" label="Tiếng Việt" default />
</video>
```

---

## 🧪 2. Mini Test

1. Thẻ nào dùng để thêm chú thích cho hình ảnh?
2. Sự khác nhau giữa `alt` và `figcaption`?
3. `autoplay` hoạt động thế nào nếu không có `muted`?
4. Tại sao nên dùng `loading="lazy"` cho `<img>`?
5. `<track>` dùng trong ngữ cảnh nào?
