# 📘 Buổi 2: Các thẻ cấu trúc nội dung trong HTML5

## 🎯 Mục tiêu
- Nắm vững các thẻ tạo khung bố cục HTML5: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.  
- Hiểu rõ khi nào nên dùng thẻ nào, tránh lạm dụng `div`.  
- Biết cách tổ chức trang web đúng chuẩn semantic HTML.

---

## 🧩 1. Tổng quan
HTML5 giới thiệu nhóm thẻ **Semantic Elements** – giúp **trình duyệt, công cụ tìm kiếm và lập trình viên hiểu rõ cấu trúc nội dung**.  
Khác với việc chỉ dùng `<div>` bừa bãi, các thẻ này mô tả **ý nghĩa nội dung**.

Ví dụ:
- `<header>` → phần đầu trang hoặc đầu mục.

- `<nav>` → nhóm liên kết điều hướng. Nó không chỉ là “nhóm liên kết”, mà còn giúp trình duyệt, công cụ tìm kiếm và screen reader biết đây là menu điều hướng.

- `<main>` → phần nội dung chính của tài liệu.

- `<article>` → nội dung độc lập có thể tách riêng (bài viết, post...).
Ý nghĩa: Chứa nội dung độc lập, có thể tách ra mà vẫn hiểu được (bài viết, post, comment, news item…).

Bắt buộc không? Không.
Trang đơn giản hoặc chỉ có 1 nội dung chính → có thể dùng <section> hoặc <div> thay thế.
Lợi ích của <article>: SEO, feed RSS, screen reader sẽ hiểu đây là “một đơn vị nội dung”.


- `<section>` → nhóm nội dung có chủ đề liên quan.
Ý nghĩa: Nhóm các nội dung có chủ đề chung, tạo thành một phần logic trong trang.

Bắt buộc không? Không.
Nếu trang cực nhỏ, chỉ 1 vài đoạn → không cần.
Lợi ích: dễ tổ chức layout, heading <h1>-<h6> theo thứ tự hợp lý, screen reader hiểu rõ.


- `<aside>` → phần bên lề (thông tin phụ, quảng cáo...).
Ý nghĩa: Phần nội dung phụ, không phải nội dung chính — ví dụ: quảng cáo, bài viết liên quan, note.
Bắt buộc không? Không.
Nếu không có sidebar hoặc thông tin phụ → không cần.
Lợi ích: SEO, screen reader biết “đây là nội dung phụ, không phải chính”.

- `<footer>` → phần cuối trang hoặc cuối khối.


***`Chú ý:` 
Screen reader là phần mềm đọc màn hình, giúp người khiếm thị hoặc suy giảm thị lực “nghe” được nội dung trên máy tính hoặc thiết bị.
Nó chuyển văn bản, các yếu tố HTML, thông báo, form… thành âm thanh hoặc braille để người dùng tương tác.
---

## 🧱 2. Ví dụ cấu trúc trang chuẩn

```html
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Buổi 2 – Cấu trúc nội dung HTML5</title>
  </head>
  <body>
    <header>
      <h1>MapStudy Blog</h1>
      <nav>
        <a href="/">Trang chủ</a>
        <a href="/about">Giới thiệu</a>
        <a href="/contact">Liên hệ</a>
      </nav>
    </header>

    <main>
      <article>
        <header>
          <h2>Học HTML5 từ cơ bản đến nâng cao</h2>
          <p>Đăng ngày: <time datetime="2025-10-07">07/10/2025</time></p>
        </header>
        <section>
          <p>HTML5 mang lại nhiều cải tiến giúp việc xây dựng website dễ dàng hơn...</p>
        </section>
        <footer>
          <p>Tác giả: Sếp</p>
        </footer>
      </article>

      <aside>
        <h3>Bài viết liên quan</h3>
        <ul>
          <li><a href="#">HTML5 vs HTML4</a></li>
          <li><a href="#">Cấu trúc DOM là gì?</a></li>
        </ul>
      </aside>
    </main>

    <footer>
      <p>© 2025 MapStudy. All rights reserved.</p>
    </footer>
  </body>
</html>



3. Ghi nhớ nhanh
Thẻ	Vai trò	Có thể nằm trong
<header>	Phần đầu của trang hoặc phần nội dung	<body>, <article>, <section>
<nav>	Thanh điều hướng	<header>, <body>
<main>	Nội dung chính (chỉ 1 trên trang)	<body>
<section>	Nhóm nội dung có chủ đề	<article>, <main>
<article>	Nội dung độc lập (bài viết, tin tức...)	<main>, <section>
<aside>	Nội dung phụ, không thuộc dòng chính	<body>, <main>
<footer>	Phần cuối trang hoặc phần nội dung	<body>, <article>, <section>



🧪 4. Bài thực hành nhỏ

Tạo file index.html gồm:

Header có tiêu đề và menu.

Main gồm 2 <article>: “HTML cơ bản” và “CSS cơ bản”.

Mỗi <article> có <header>, <section> và <footer>.

Footer toàn trang có © của sếp 😎

Mở trang và quan sát cấu trúc bằng DevTools → tab Elements → thấy bố cục semantic rõ ràng.




🎯 5. Mini Test (ôn lại)

Thẻ <main> có thể xuất hiện nhiều lần trong 1 trang không?

Sự khác nhau giữa <section> và <article> là gì?

<aside> thường dùng cho mục đích gì?

Trong thẻ <header> có thể chứa <nav> không?

Nếu bỏ toàn bộ thẻ semantic và thay bằng <div> thì hậu quả gì về SEO?