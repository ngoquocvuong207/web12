# Editor 4: CSS làm nổi bật thành phần URL

## Mô tả

Trang HTML dùng `<span>` với class CSS để tô màu từng thành phần của URL: protocol, domain, path, query, fragment.

## Cấu trúc file

```
project/
└── index.html
```

## Các class CSS sử dụng

| Class | Màu | Thành phần |
|---|---|---|
| `.protocol` | Đỏ cam `#ff7b72` | `https:` |
| `.domain` | Xanh dương `#79c0ff` | `example.com` |
| `.path` | Tím `#d2a8ff` | `/products/list` |
| `.query` | Xanh lá `#56d364` | `?page=2` |
| `.fragment` | Vàng `#e3b341` | `#top` |

## Cách dùng span class

```html
<span class="protocol">https:</span>//<span class="domain">example.com</span><span class="path">/products/list</span><span class="query">?page=2</span><span class="fragment">#top</span>
```

## Cách chạy

1. Lưu file `index.html` về máy
2. Mở bằng trình duyệt (nhấp đôi hoặc kéo vào Chrome/Firefox)
3. Hoặc dán vào [CodePen](https://codepen.io) để xem online

## Đẩy lên GitHub Pages

```bash
git clone https://github.com/<username>/css-url-highlight.git
git add index.html
git commit -m "Add CSS URL highlight page"
git push origin main
# Settings > Pages > branch main > Save
# Link: https://<username>.github.io/css-url-highlight/
```

## Yêu cầu đã đáp ứng

- [x] Dùng `<span class="...">` để đánh dấu từng thành phần
- [x] CSS nội bộ định nghĩa màu cho từng class
- [x] Đủ 5 thành phần: protocol, domain, path, query, fragment
- [x] Có chú thích giải thích từng class
