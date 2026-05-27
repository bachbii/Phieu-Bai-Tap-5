# Bài làm PBT_05 — CSS Responsive & SCSS
**Họ tên:** Lê Duy Bách

---

## PHẦN A — ĐỌC HIỂU

### Câu A1 — Viewport & Mobile-First

**1. Thẻ `<meta viewport>` chuẩn:**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Giải thích từng thuộc tính:
- `name="viewport"` — khai báo đây là thẻ cấu hình viewport
- `content="width=device-width"` — đặt chiều rộng của "viewport ảo" bằng đúng chiều rộng màn hình thật của thiết bị. Nếu không có dòng này, trình duyệt mobile thường dùng viewport rộng mặc định 980px
- `initial-scale=1.0` — tỷ lệ zoom ban đầu là 1:1 (không phóng to, không thu nhỏ). Giá trị 1.0 = 100%

**2. Nếu thiếu thẻ viewport, iPhone sẽ hiển thị như thế nào?**

Khi thiếu thẻ viewport, trình duyệt mobile (Safari trên iPhone) sẽ giả lập viewport ảo khoảng 980px rồi thu nhỏ (zoom out) toàn bộ trang để vừa màn hình. Kết quả là:
- Chữ cực nhỏ, không đọc được
- Người dùng phải zoom in bằng tay
- Layout không responsive — hiển thị như trên desktop thu nhỏ lại

Đây là lý do tại sao responsive design BẮT BUỘC phải có thẻ này.

**3. Mobile-First vs Desktop-First:**

Mobile-First: viết CSS mặc định cho màn hình nhỏ, rồi dùng `min-width` để mở rộng lên:
```css
/* Mobile-First */
.container { width: 100%; padding: 12px; }

@media (min-width: 768px) {
    .container { width: 720px; margin: 0 auto; }
}

@media (min-width: 1024px) {
    .container { width: 960px; }
}
```

Desktop-First: viết CSS mặc định cho desktop, dùng `max-width` để thu nhỏ xuống:
```css
/* Desktop-First */
.container { width: 1200px; margin: 0 auto; }

@media (max-width: 1024px) {
    .container { width: 960px; }
}

@media (max-width: 768px) {
    .container { width: 100%; padding: 12px; }
}
```

**Tại sao Mobile-First được khuyên dùng hơn?**

- Phần lớn traffic web bây giờ là mobile (>60%), nên nên ưu tiên mobile
- CSS mặc định nhỏ = tải nhanh hơn trên mạng yếu (mobile thường 4G/3G)
- Dễ "progressive enhancement" — bắt đầu từ nền tảng đơn giản rồi thêm tính năng dần
- Tránh phải viết CSS override — khi dùng Desktop-First, hay phải dùng `display: none` để ẩn thứ trên mobile, tốn băng thông hơn

---

### Câu A2 — Breakpoints chuẩn

| Breakpoint | Kích thước | Thiết bị đại diện | Lưới sản phẩm nên dùng |
|------------|-----------|-------------------|------------------------|
| xs | < 576px | iPhone SE, điện thoại nhỏ | 1 cột |
| sm | ≥ 576px | iPhone 14, Galaxy S | 1 - 2 cột |
| md | ≥ 768px | iPad, tablet dọc | 2 cột |
| lg | ≥ 992px | iPad ngang, laptop nhỏ | 3 cột |
| xl | ≥ 1200px | Desktop 1080p | 4 cột |
| xxl | ≥ 1400px | Desktop 1440p, 4K | 4-5 cột |

---

### Câu A3 — Đọc Media Queries

| Chiều rộng màn hình | `.container` width |
|---------------------|---------------------|
| 375px (iPhone SE) | 100% (không khớp min-width nào) |
| 600px | 540px (khớp `min-width: 576px`) |
| 800px | 720px (khớp `min-width: 768px`) |
| 1000px | 960px (khớp `min-width: 992px`) |
| 1400px | 1140px (khớp `min-width: 1200px`) |

Lý do: CSS đọc từ trên xuống, áp dụng rule cuối cùng khớp. Ở 1400px, cả 4 rules đều khớp, nhưng rule cuối (`1140px`) thắng.

---

### Câu A4 — SCSS Basics

**1. Variables (`$primary-color`):**
```scss
$primary-color: #e94560;
$font-size-base: 16px;

.btn {
    background: $primary-color; /* dùng biến */
    font-size: $font-size-base;
}
```
Thay vì lặp màu sắc ở nhiều chỗ, chỉ cần thay 1 biến là đổi toàn bộ.

**2. Nesting:**
```scss
.nav {
    display: flex;

    .nav-item {         /* tương đương .nav .nav-item */
        padding: 8px;
        
        a {             /* .nav .nav-item a */
            color: #fff;
            
            &:hover {   /* & = parent selector, tức .nav .nav-item a:hover */
                color: $primary-color;
            }
        }
    }
}
```

**3. Mixins:**
```scss
@mixin flex-center {
    display: flex;
    align-items: center;
    justify-content: center;
}

@mixin respond-to($bp) {
    @media (min-width: $bp) {
        @content; /* nội dung truyền vào */
    }
}

/* Dùng mixin: */
.hero {
    @include flex-center;
    height: 100vh;
}

.card {
    width: 100%;
    
    @include respond-to(768px) {
        width: 50%;
    }
}
```

**4. @extend / Inheritance:**
```scss
%btn-base {  /* placeholder — không tạo ra CSS trực tiếp */
    padding: 10px 20px;
    border-radius: 6px;
    border: none;
    cursor: pointer;
    font-size: 14px;
}

.btn-primary {
    @extend %btn-base;
    background: $primary-color;
    color: #fff;
}

.btn-secondary {
    @extend %btn-base;
    background: transparent;
    border: 2px solid $primary-color;
}
```

**Tại sao trình duyệt không đọc được .scss?**

SCSS là "preprocessor" — là một lớp trên CSS, cú pháp của nó không nằm trong spec của trình duyệt. Cần bước compile (biên dịch) để chuyển `.scss` → `.css`. Có thể dùng:
- CLI: `sass input.scss output.css`
- Build tool: Webpack, Vite (dùng sass-loader)
- Extension VS Code: Live Sass Compiler

---

## PHẦN C — PHÂN TÍCH

### Câu C1 — Phân tích trang web thực: Shopee

Tôi mở Shopee (shopee.vn) trên DevTools với 3 kích thước:

**Observations:**

| Kích thước | Navigation | Grid sản phẩm | Elements bị ẩn |
|-----------|-----------|----------------|----------------|
| 375px (Mobile) | Thanh tìm kiếm full width, category icons dạng scroll ngang | 2 cột | Sidebar filter bị ẩn hoàn toàn |
| 768px (Tablet) | Tương tự mobile nhưng có thêm chỉ số cart/notification | 3-4 cột | Sidebar vẫn ẩn |
| 1440px (Desktop) | Full navbar với search, categories, cart, account | 5-6 cột + sidebar bên trái | Hiển thị đủ tất cả |

**Nhận xét cá nhân:** Shopee dùng Desktop-First có vẻ, vì sidebar filter bị ẩn hoàn toàn trên mobile thay vì chuyển thành dropdown — điểm trải nghiệm mobile không tốt lắm so với Tiki.

---

### Câu C2 — Thiết kế Responsive: Trang Đặt Bàn Nhà Hàng

**Wireframe (text art):**

Mobile (< 768px):
```
┌────────────────────────┐
│ 🍜 NHÀ HÀNG  ☎️012345 │
├────────────────────────┤
│ [HERO ảnh full width]  │
├────────────────────────┤
│ Ảnh món 1  │  Ảnh 2   │
│ Ảnh 3      │  Ảnh 4   │
│ Ảnh 5      │  Ảnh 6   │
├────────────────────────┤
│ FORM ĐẶT BÀN           │
│ Ngày: [input]          │
│ Giờ: [select]          │
│ Số người: [input]      │
│ Ghi chú: [textarea]    │
│ [Đặt bàn ngay]         │
├────────────────────────┤
│ Bản đồ (iframe 100%)   │
├────────────────────────┤
│ FOOTER                 │
└────────────────────────┘
```

Tablet (768px - 1199px):
```
┌──────────────────────────────────┐
│ 🍜 NHÀ HÀNG      ☎️ 012 345 678 │
├──────────────────────────────────┤
│ [HERO image full width]           │
├──────────────────────────────────┤
│ Ảnh 1 │ Ảnh 2 │ Ảnh 3           │
│ Ảnh 4 │ Ảnh 5 │ Ảnh 6           │
├─────────────────┬────────────────┤
│ FORM ĐẶT BÀN   │ GOOGLE MAPS    │
│                 │ (embed iframe) │
└─────────────────┴────────────────┘
```

Desktop (≥ 1200px):
```
┌────────────────────────────────────────────┐
│  🍜 Nhà Hàng Việt    Menu    ☎️  Đặt bàn  │
├────────────────────────────────────────────┤
│          [HERO BANNER full width]           │
├─────────────────────────────────────────────┤
│  Ảnh 1 │ Ảnh 2 │ Ảnh 3 │ Ảnh 4 │ Ảnh 5  │
├───────────────────────┬─────────────────────┤
│    FORM ĐẶT BÀN      │   GOOGLE MAPS       │
│  (khoảng 55% width)   │  (khoảng 45%)       │
├────────────────────────────────────────────┤
│  Về chúng tôi │ Menu  │ Liên hệ │ MXH      │
└────────────────────────────────────────────┘
```

**CSS Skeleton (Mobile-First):**

```css
/* Mobile mặc định */
.header { display: flex; justify-content: space-between; align-items: center; }
.hero { height: 50vw; background-size: cover; }
.food-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.booking-section { display: block; }
.map-embed { width: 100%; height: 300px; margin-top: 20px; }

/* Tablet */
@media (min-width: 768px) {
    .food-grid { grid-template-columns: repeat(3, 1fr); }
    .booking-section { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    .map-embed { margin-top: 0; height: 100%; }
}

/* Desktop */
@media (min-width: 1200px) {
    .food-grid { grid-template-columns: repeat(5, 1fr); }
    .booking-section { grid-template-columns: 55% 1fr; gap: 40px; }
    .header nav { display: flex; } /* hiện full navigation */
}
```
