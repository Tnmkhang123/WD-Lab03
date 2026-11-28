# BÁO CÁO THỰC HÀNH WD-LAB03 — PHẦN 1 (30%)
## CÁ NHÂN HÓA ỨNG DỤNG MẪU PHOTONEST → VIETFRAME (HTML5 & CSS ONLY)

## 1. THÔNG TIN SINH VIÊN & DỰ ÁN

| Hạng mục | Thông tin |
| :--- | :--- |
| **Bài thực hành** | WD-Lab03 – Phần 1: Cá nhân hóa ứng dụng mẫu PhotoNest |
| **Họ và tên sinh viên** | Phạm Quốc Thịnh |
| **Mã số sinh viên (MSSV)** | 24110247 |
| **Lớp** | `[SINH VIÊN ĐIỀN TÊN LỚP TẠI ĐÂY]` |
| **Ứng dụng mẫu đã chọn** | PhotoNest – Quản lý ảnh (WDLab03 Instruction) |
| **Tên phiên bản cá nhân hóa** | **VietFrame** — Thư viện Ảnh Kiến trúc & Phong cảnh Việt Nam |
| **Thư mục mã nguồn** | `01-VietFrame-PhotoNest/` (kèm `PhotoNest_Before_Ref/` đối chiếu BEFORE) |
| **GitHub Repository URL** | https://github.com/PhamQuocThinhPQT/PHPLab03 |
| **Phạm vi kỹ thuật** | Chỉ dùng HTML5, CSS ngoài và 10 tệp SVG cục bộ; không JavaScript, framework, backend hay database. |

---

## 2. Ý TƯỞNG CÁ NHÂN HÓA, DỮ LIỆU MẪU & ĐỐI CHIẾU THAY ĐỔI

### 2.1. Định hướng cá nhân hóa
- **Lựa chọn ứng dụng:** PhotoNest – Quản lý ảnh.
- **Tên mới:** **VietFrame — Thư viện Ảnh Kiến trúc & Phong cảnh Việt Nam**.
- **Mục tiêu:** Lưu trữ, phân loại theo vùng miền và đối chiếu thông số 10 khung hình kiến trúc, di sản và cảnh quan Việt Nam chạy hoàn toàn ngoại tuyến.
- **Người dùng mục tiêu:** Sinh viên kiến trúc, sinh viên thiết kế và người yêu nhiếp ảnh du lịch Việt Nam.
- **Lý do chọn PhotoNest:** Phù hợp để tái thiết kế toàn diện từ bố cục (bỏ sidebar chuyển sang Top Sticky Header), hệ màu Editorial ấm, thẻ ảnh giàu metadata đến cửa sổ chi tiết 2 cột có điều hướng chuyển ảnh trước/sau thuần HTML `:target`.

### 2.2. Bộ dữ liệu 10 tác phẩm SVG tự vẽ cục bộ (`01-VietFrame-PhotoNest/assets/`)
| Mã | Tên tác phẩm | Vùng chủ đề | Địa điểm | Năm | Góc chụp | Tệp SVG |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| `VF-01` | Phố Đèn Lồng Hội An | Di sản & Phố cổ | Quảng Nam | 2025 | Chính diện phố cổ | `assets/hoi-an-lanterns.svg` |
| `VF-02` | Ngọ Môn Kinh Thành Huế | Di sản & Phố cổ | Thừa Thiên Huế | 2025 | Đối xứng toàn cảnh | `assets/hue-imperial.svg` |
| `VF-03` | Mái Ngói Phố Cổ Hà Nội | Di sản & Phố cổ | Hà Nội | 2026 | Mặt đứng kiến trúc | `assets/hanoi-oldquarter.svg` |
| `VF-04` | Đường Chân Trời Sông Sài Gòn | Kiến trúc Đô thị | TP. Hồ Chí Minh | 2026 | Hoàng hôn toàn cảnh | `assets/saigon-skyline.svg` |
| `VF-05` | Cầu Vàng Bà Nà | Kiến trúc Đô thị | Đà Nẵng | 2025 | Đường cong nhịp cầu | `assets/danang-bridge.svg` |
| `VF-06` | Nhà Thờ Đức Bà Sài Gòn | Kiến trúc Đô thị | TP. Hồ Chí Minh | 2025 | Trung cảnh trục đứng | `assets/saigon-notredame.svg` |
| `VF-07` | Vịnh Hạ Long Sương Sớm | Biển & Đảo | Quảng Ninh | 2026 | Góc rộng mặt nước | `assets/halong-bay.svg` |
| `VF-08` | Hoàng Hôn Bãi Trường | Biển & Đảo | Phú Quốc, Kiên Giang | 2025 | Đường chân trời biển | `assets/phuquoc-sunset.svg` |
| `VF-09` | Ruộng Bậc Thang Mù Cang Chải | Cao nguyên & Núi | Yên Bái | 2025 | Toàn cảnh trên cao | `assets/mucangchai-terraces.svg` |
| `VF-10` | Đồi Thông Sương Mù Đà Lạt | Cao nguyên & Núi | Lâm Đồng | 2026 | Bình minh sườn đồi | `assets/dalat-pinehills.svg` |

### 2.3. Bảng 07 thay đổi thực chất Before → After (Vượt chuẩn tối thiểu 6 thay đổi)
| STT | Hạng mục thay đổi | Phiên bản gốc (PhotoNest Instruction) | Phiên bản cá nhân hóa (VietFrame) | Lý do & giá trị cải thiện |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Khung ứng dụng & Điều hướng (App Shell)** | Bố cục 2 cột cố định với aside.sidebar trái rộng 252px + header.topbar phụ bên phải. | Chuyển hoàn toàn sang Top Sticky Header ngang (header.site-header, position: sticky; z-index: 30) dùng Flexbox căn giữa container 1220px, bỏ sidebar để mở rộng diện tích trưng bày ảnh. | Tạo cảm giác tạp chí/portfolio kiến trúc thoáng rộng; dùng Flexbox justify-content: space-between và menu trượt ngang trên mobile. |
| 2 | **Hệ thống màu sắc & Typography** | Bảng màu tím lavender sáng (--blue: #5b4df5, nền #f8f9fc), đồng nhất 1 phông sans-serif. | Hệ thống màu Editorial ấm kiến trúc (--bg: #f6f3ee, --accent: #b45309, --pine: #2d5a4c, --ink: #1e2320) kết hợp tiêu đề serif (Georgia) và thân chữ sans-serif. | Phù hợp chủ đề di sản và kiến trúc Việt Nam, tăng độ tương phản đọc và phân cấp tiêu đề rõ ràng. |
| 3 | **Vùng Hero & Dải thống kê tổng quan** | Hero 1 khối bo góc nền gradient tím kèm 2 ảnh nghiêng trang trí (position: absolute), 1 nút CTA và 3 thẻ summary. | Hero lưới 2 cột bất đối xứng (1.2fr 1fr): trái là thông điệp + 2 nút CTA, phải là figure ảnh tiêu điểm VF-01 có figcaption dán nhãn nổi; bên dưới là dải 4 thẻ KPI tích hợp mã số 01–04. | Làm nổi bật ngay tác phẩm tiêu điểm và mở rộng thông tin kho lưu trữ (10 tác phẩm, 04 vùng, 04 bộ sưu tập, SVG 100%). |
| 4 | **Gallery, Thẻ ảnh & Bộ lọc CSS thuần** | Lưới 4 cột (.gallery-grid), 12 ảnh mẫu nước ngoài, card tối giản không có mã/địa điểm; bộ lọc dùng class .category-* không hiện số lượng. | Lưới 3 cột thoáng rộng (repeat(3, minmax(0, 1fr))), 10 ảnh kiến trúc/phong cảnh Việt Nam SVG tự vẽ; mỗi card nổi badge mã VF-xx + nhãn vùng chủ đề, địa điểm · năm chụp, nút Chi tiết ↗; bộ lọc :checked dùng attribute selector [data-region] kèm số lượng. | Giúp đối chiếu thông tin vị trí/năm chụp ngay trên thẻ và chuẩn hóa dữ liệu lọc bằng attribute selector. |
| 5 | **Cửa sổ Chi tiết ảnh (:target Modal)** | Modal xếp dọc đơn giản max-width 680px: ảnh trên, tiêu đề và nút tải ngắn gọn ở dưới, không có thông số chi tiết hay chuyển ảnh. | Modal 2 cột ngang max-width 920px (1.3fr 1fr): ảnh lớn bên trái, bảng thông số ngữ nghĩa <dl>/<dt>/<dd> (Địa điểm, Vùng, Thời điểm, Góc chụp, Định dạng), mô tả, nút tải SVG và nút ← Ảnh trước / Ảnh tiếp → thuần HTML. | Cho phép người dùng xem đủ thông số ảnh và duyệt liên tục qua cả 10 tác phẩm ngay trong modal mà không cần JavaScript. |
| 6 | **Bộ sưu tập & Biểu mẫu đóng góp ảnh** | 4 tile bộ sưu tập dạng hộp chữ không có ảnh; form xếp dọc kèm hộp ghi chú nhỏ bên phải. | Bộ sưu tập lưới 2×2 dạng thẻ ngang có ảnh đại diện từng vùng miền; khu Form chia 2 cột gồm cột Quy chuẩn lưu trữ bên trái (aside.guide-panel) và form 2 cột bên phải thêm Địa điểm chụp và Góc máy. | Trực quan hóa từng bộ sưu tập bằng ảnh thật và hướng dẫn người dùng điền hồ sơ đúng quy chuẩn. |
| 7 | **Responsive Breakpoints & Mobile UX** | 3 breakpoint 1250px / 1000px (thu sidebar thành cột icon 75px) / 720px. | 2 breakpoint trọng tâm 1024px (hero/form/modal 1 cột, gallery 2 cột) và 680px (menu xuống hàng cuộn ngang gọn, gallery/collection/spec-list 1 cột), dùng minmax(0, 1fr) và min-width: 0 chống tràn ngang. | Đảm bảo màn hình 390px hiển thị sắc nét, vùng chạm thoải mái và không có thanh cuộn ngang bất thường. |

### 2.4. Bảng bắt buộc đối chiếu thay đổi giao diện (Mục 1.3 Requirement)
| Thành phần | Phiên bản Instruction | Phiên bản của em (VietFrame) | Lý do / CSS đã thay đổi |
| :--- | :--- | :--- | :--- |
| **Header / Sidebar** | Sidebar cố định trái 252px (.sidebar) + topbar phụ chứa breadcrumb và trạng thái offline. | [Đối chiếu Hình S1] Bỏ sidebar, dùng Top Sticky Header ngang (.site-header) chứa logo VietFrame, 4 link điều hướng, nhãn ngoại tuyến và CTA Gửi ảnh. | Selector: .site-header, .header-inner, .top-nav; Layout: Flexbox + position: sticky; Màu nền trắng mờ viền ấm #dfd6c7, điểm nhấn xanh thông #2d5a4c. |
| **Cards / Gallery** | Lưới 4 cột (.gallery-grid), 12 ảnh mẫu, mỗi card chỉ có ảnh, tên, chủ đề và nút tải; lọc qua class .category-*. | [Đối chiếu Hình S2] Lưới 3 cột thoáng rộng, 10 ảnh kiến trúc/phong cảnh Việt Nam SVG tự vẽ; thẻ có badge VF-xx, nhãn vùng, địa điểm/năm; lọc qua [data-region] kèm bộ đếm. | CSS Grid repeat(3, minmax(0, 1fr)), gap: 22px; position: relative/absolute cho badge; #reg-*:checked ~ .gallery-grid .photo-card:not([data-region=...]). |
| **Details / Modal** | Cửa sổ .modal:target xếp dọc hẹp (680px), chỉ hiện ảnh, tên và nút tải. | [Đối chiếu Hình S3] Modal 2 cột ngang (920px, grid 1.3fr 1fr) gồm ảnh lớn trái, bảng thông số <dl> phải, mô tả và cặp nút ← Ảnh trước / Ảnh tiếp → thuần HTML. | position: fixed, inset: 0, z-index: 60; Typography Georgia serif cho tiêu đề; CSS Grid 2 cột trong .modal-window và .spec-list. |
| **Form / Responsive** | Form xếp dọc có file/tên/tác giả/chủ đề/ngày/radio/mô tả; breakpoint 1250/1000/720 thu gọn sidebar. | [Đối chiếu Hình S3] Khu Form 2 cột (aside quy chuẩn trái + form lưới 2 cột phải thêm Địa điểm và Góc máy); Media queries 1024px & 680px dùng minmax(0, 1fr) sạch tràn ngang ở 390px. | HTML5 validation (required, minlength, accept), .field-grid về 1 cột tại 680px, .top-nav order: 3 + overflow-x: auto. |

---

## 3. BEFORE / AFTER & MINH CHỨNG CHẠY THẬT (S1–S3)

> **[CHÈN ẢNH MINH CHỨNG S1 TẠI ĐÂY — Cặp 1: BEFORE vs AFTER vùng Header/Sidebar, Hero & Tổng quan]**
> - **Cần chụp BEFORE:** Mở `PhotoNest_Before_Ref/index.html` trên trình duyệt desktop `1440px`, chụp vùng đầu trang (Sidebar tím bên trái, Topbar, Hero tím và 3 thẻ thống kê).
> - **Cần chụp AFTER:** Mở `01-VietFrame-PhotoNest/index.html` (cùng desktop `1440px`), chụp vùng đầu trang (Top Sticky Header ngang, Hero 2 cột có ảnh tiêu điểm VF-01 và 4 thẻ KPI).
> - **Caption chuẩn:** *Hình S1 – So sánh BEFORE (PhotoNest gốc) và AFTER (VietFrame) tại khu vực Header/Sidebar, Hero và Tổng quan.*

> **[CHÈN ẢNH MINH CHỨNG S2 TẠI ĐÂY — Cặp 2: BEFORE vs AFTER vùng Gallery & Bộ lọc CSS]**
> - **Cần chụp BEFORE:** Cuộn xuống `#gallery` ở `PhotoNest_Before_Ref/index.html` chụp lưới 4 cột (và thử chọn lọc `Thiên nhiên`).
> - **Cần chụp AFTER:** Cuộn xuống `#gallery` ở `01-VietFrame-PhotoNest/index.html` chụp lưới 3 cột 10 ảnh Việt Nam (kèm trạng thái đã bấm lọc `Di sản & Phố cổ` chỉ hiện đúng 03 tác phẩm `VF-01`, `VF-02`, `VF-03`).
> - **Caption chuẩn:** *Hình S2 – So sánh BEFORE (lưới 4 cột PhotoNest) và AFTER (lưới 3 cột VietFrame và bộ lọc :checked theo vùng chủ đề).*

> **[CHÈN ẢNH MINH CHỨNG S3 TẠI ĐÂY — Chi tiết Modal `:target`, Form đóng góp & Mobile 390px của VietFrame]**
> - **Cần chụp:**
>   1. Click vào `VF-01 Phố Đèn Lồng Hội An` chụp cửa sổ modal 2 cột `#photo-1` (ảnh trái, bảng thông số `<dl>` phải, nút tải SVG và nút `← Ảnh trước` / `Ảnh tiếp →`).
>   2. Cuộn xuống `#add-photo` chụp khu Form 2 cột (kèm ảnh validation hoặc trang `form-result.html` sau submit hợp lệ).
>   3. Mở DevTools `F12` → `390 × 844 px` chụp trạng thái responsive mobile không tràn ngang.
> - **Caption chuẩn:** *Hình S3 – Cửa sổ chi tiết ảnh 2 cột (:target), biểu mẫu đóng góp và giao diện mobile (390px) ở phiên bản VietFrame.*

---

## 4. GIẢI THÍCH SOURCE CODE VIETFRAME (10 TRÍCH ĐOẠN TIÊU BIỂU)

### Đoạn 01 — Blueprint & Semantic: Khai báo HTML5 document và Top Sticky Header thay Sidebar
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/index.html` (Dòng 11–30)
```html
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="index.html">
        <span class="brand-mark" aria-hidden="true">◈</span>
        <span class="brand-text">
          <strong>VietFrame</strong>
          <small>ARCHIVAL PHOTO LIBRARY</small>
        </span>
      </a>

      <nav class="top-nav" aria-label="Điều hướng chính">
        <a class="nav-item active" href="#overview">Tổng quan</a>
        <a class="nav-item" href="#gallery">Thư viện (10)</a>
        <a class="nav-item" href="#collections">Bộ sưu tập</a>
        <a class="nav-item" href="#add-photo">Đóng góp ảnh</a>
      </nav>

      <div class="header-meta">
        <span class="offline-pill"><span class="status-dot" aria-hidden="true"></span>Ngoại tuyến</span>
        <a class="btn btn-primary btn-sm" href="#add-photo">＋ Gửi ảnh</a>
```
- **Giải thích thuộc tính & nguyên lý:** Thay vì chia khung 2 cột bằng <aside class="sidebar"> cố định 252px như PhotoNest gốc, VietFrame dùng thẻ <header class="site-header"> kết hợp <nav class="top-nav"> để chuyển toàn bộ điều hướng lên thanh ngang dính đỉnh trang. Cách tổ chức này giữ đúng ngữ nghĩa HTML5 đồng thời mở rộng chiều ngang không gian hiển thị hình ảnh trên màn hình desktop.
- **Kết quả hiển thị:** Thanh điều hướng ngang bám cố định trên đỉnh màn hình, chứa logo VietFrame, 4 mục chuyển vùng (#overview, #gallery, #collections, #add-photo), trạng thái Ngoại tuyến và nút ＋ Gửi ảnh.

### Đoạn 02 — Visual Design & CSS: Hệ thống biến màu Editorial Kiến trúc và Typography Serif/Sans
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/styles.css` (Dòng 1–20)
```css
:root {
  --bg: #f6f3ee;
  --surface: #ffffff;
  --surface-alt: #ede7dd;
  --line: #dfd6c7;
  --ink: #1e2320;
  --muted: #5a635d;
  --accent: #b45309;
  --accent-dark: #92400e;
  --accent-soft: #fef3c7;
  --pine: #2d5a4c;
  --pine-soft: #e3efe9;
  --radius: 16px;
  --shadow: 0 12px 30px rgba(30, 35, 32, 0.07);
}

* {
  box-sizing: border-box;
}

```
- **Giải thích thuộc tính & nguyên lý:** Bộ biến màu trong :root thay hoàn toàn tông tím lavender của PhotoNest gốc bằng bảng màu ấm lấy cảm hứng từ vật liệu kiến trúc và di sản Việt Nam (nền kem #f6f3ee, điểm nhấn đất nung #b45309, xanh thông #2d5a4c, chữ than #1e2320). Kết hợp quy tắc * { box-sizing: border-box; } giúp mọi thẻ và trường nhập liệu tính kích thước chuẩn xác không tràn khung.
- **Kết quả hiển thị:** Toàn bộ giao diện VietFrame chuyển sang nhận diện ấm áp, tương phản cao và đồng nhất trên mọi thành phần nút, viền, thẻ và nhãn.

### Đoạn 03 — Layout & Position: Hero Split 2 cột bất đối xứng và nhãn tiêu điểm position: absolute
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/styles.css` (Dòng 219–238)
```css
.hero-editorial {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
  gap: 28px;
  align-items: center;
  padding: 36px;
  border-radius: 22px;
  background: linear-gradient(125deg, #ffffff 0%, #f3ece0 100%);
  border: 1px solid var(--line);
  box-shadow: var(--shadow);
}

.hero-copy,
.hero-feature {
  min-width: 0;
}

.hero-copy h1 {
  margin: 0 0 14px;
  font-size: clamp(28px, 3.4vw, 44px);
```
- **Giải thích thuộc tính & nguyên lý:** Vùng giới thiệu .hero-editorial dùng CSS Grid chia 2 cột bất đối xứng minmax(0, 1.2fr) minmax(0, 1fr): cột trái trình bày thông điệp cùng 2 nút CTA, cột phải trưng bày <figure class="hero-feature"> là tác phẩm tiêu điểm VF-01. Khung ảnh đặt position: relative để <figcaption class="hero-tag"> định vị nổi ở mép dưới bằng position: absolute.
- **Kết quả hiển thị:** Tác phẩm tiêu điểm Phố Đèn Lồng Hội An xuất hiện nổi bật ngay đầu trang kèm thẻ chú thích mã VF-01 và địa danh Quảng Nam.

### Đoạn 04 — Navigation & Assets: Thẻ tác phẩm article.photo-card với data-region và tải file SVG
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/index.html` (Dòng 102–119)
```html
          <article class="photo-card" data-region="heritage">
            <a class="photo-thumb" href="#photo-1" aria-label="Xem chi tiết Phố Đèn Lồng Hội An">
              <img src="assets/hoi-an-lanterns.svg" alt="Phố Đèn Lồng Hội An với dãy nhà mái ngói vàng và đèn lồng" width="800" height="600" loading="lazy" />
              <span class="badge-code">VF-01</span>
              <span class="badge-region">Di sản &amp; Phố cổ</span>
            </a>
            <div class="card-body">
              <div class="card-meta">
                <h3>Phố Đèn Lồng Hội An</h3>
                <p>Quảng Nam · 2025</p>
              </div>
              <div class="card-actions">
                <a class="detail-btn" href="#photo-1">Chi tiết ↗</a>
                <a class="dl-btn" href="assets/hoi-an-lanterns.svg" download="hoi-an-lanterns.svg" aria-label="Tải ảnh Phố Đèn Lồng Hội An" title="Tải file SVG">↓</a>
              </div>
            </div>
          </article>
          <article class="photo-card" data-region="heritage">
```
- **Giải thích thuộc tính & nguyên lý:** Mỗi tác phẩm được gói trong <article class="photo-card"> độc lập mang thuộc tính data-region="heritage" để lọc bằng CSS attribute selector. Ảnh SVG cục bộ dùng đường dẫn tương đối assets/hoi-an-lanterns.svg có mô tả alt đầy đủ, liên kết href="#photo-1" mở cửa sổ chi tiết :target và liên kết <a download> cho phép tải tệp SVG ngay khi ngoại tuyến.
- **Kết quả hiển thị:** Thẻ ảnh hiển thị sắc nét tỷ lệ 4:3, nổi mã VF-01 và nhãn Di sản & Phố cổ ở hai góc trên, kèm địa điểm · năm chụp, nút Chi tiết ↗ và nút tải ↓.

### Đoạn 05 — Responsive & States: Bộ lọc CSS thuần bằng :checked, ~ và attribute selector [data-region]
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/styles.css` (Dòng 433–452)
```css
#reg-all:checked ~ .filter-tabs label[for="reg-all"],
#reg-heritage:checked ~ .filter-tabs label[for="reg-heritage"],
#reg-urban:checked ~ .filter-tabs label[for="reg-urban"],
#reg-coastal:checked ~ .filter-tabs label[for="reg-coastal"],
#reg-highland:checked ~ .filter-tabs label[for="reg-highland"] {
  background: var(--pine);
  border-color: var(--pine);
  color: #ffffff;
}

#reg-all:checked ~ .filter-tabs label[for="reg-all"] span,
#reg-heritage:checked ~ .filter-tabs label[for="reg-heritage"] span,
#reg-urban:checked ~ .filter-tabs label[for="reg-urban"] span,
#reg-coastal:checked ~ .filter-tabs label[for="reg-coastal"] span,
#reg-highland:checked ~ .filter-tabs label[for="reg-highland"] span {
  background: rgba(255, 255, 255, 0.2);
  color: #ffffff;
}

#reg-heritage:checked ~ .gallery-grid .photo-card:not([data-region="heritage"]),
```
- **Giải thích thuộc tính & nguyên lý:** Năm thẻ <input type="radio" name="region-filter"> đảm bảo chỉ chọn duy nhất một vùng chủ đề tại một thời điểm. Khi radio được kích hoạt (:checked), combinator anh em (~) đổi màu tab lọc tương ứng sang xanh thông --pine, đồng thời ẩn toàn bộ thẻ .photo-card:not([data-region="..."]) bằng display: none mà không cần JavaScript.
- **Kết quả hiển thị:** Chọn "Di sản & Phố cổ" chỉ hiển thị 03 tác phẩm (VF-01..VF-03); chọn "Biển & Đảo" chỉ hiển thị 02 tác phẩm (VF-07..VF-08); chọn "Tất cả" hiện lại đủ 10 ảnh.

### Đoạn 06 — Layout & Position: Cửa sổ chi tiết 2 cột :target kèm bảng <dl> và điều hướng trước/sau
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/index.html` (Dòng 432–451)
```html
  <section class="modal" id="photo-1" aria-label="Chi tiết Phố Đèn Lồng Hội An">
    <a class="modal-shade" href="#gallery" aria-label="Đóng cửa sổ"></a>
    <div class="modal-window">
      <a class="modal-close" href="#gallery" aria-label="Đóng">×</a>
      <div class="modal-media"><img src="assets/hoi-an-lanterns.svg" alt="Phố Đèn Lồng Hội An" /></div>
      <div class="modal-info">
        <span class="overline">HỒ SƠ TÁC PHẨM · VF-01</span>
        <h2>Phố Đèn Lồng Hội An</h2>
        <p class="modal-desc">Dãy nhà phố cổ tường vàng, mái ngói nâu trầm và hàng đèn lồng đỏ cam tạo nhịp điệu ấm áp đặc trưng của thương cảng cổ miền Trung.</p>
        <dl class="spec-list">
          <dt>Địa điểm</dt><dd>Quảng Nam</dd>
          <dt>Vùng chủ đề</dt><dd>Di sản &amp; Phố cổ</dd>
          <dt>Thời điểm</dt><dd>2025</dd>
          <dt>Góc chụp</dt><dd>Chính diện phố cổ</dd>
          <dt>Định dạng</dt><dd>SVG cục bộ (800 × 600)</dd>
        </dl>
        <div class="modal-actions">
          <a class="btn btn-primary" href="assets/hoi-an-lanterns.svg" download="hoi-an-lanterns.svg">↓ Tải file SVG</a>
          <div class="modal-pager">
            <a class="pager-link" href="#photo-10">← Ảnh trước</a>
```
- **Giải thích thuộc tính & nguyên lý:** Khác với modal xếp dọc đơn giản của PhotoNest gốc, cửa sổ chi tiết VietFrame chia 2 cột ngang: ảnh lớn bên trái và hồ sơ tác phẩm bên phải gồm bảng thông số ngữ nghĩa <dl>/<dt>/<dd> (Địa điểm, Vùng chủ đề, Thời điểm, Góc chụp, Định dạng). Cặp liên kết ← Ảnh trước (#photo-10) và Ảnh tiếp → (#photo-2) cho phép duyệt liên tục qua toàn bộ 10 tác phẩm hoàn toàn bằng HTML fragment và CSS :target.
- **Kết quả hiển thị:** Khi nhấn vào VF-01, popup 2 cột mở căn giữa màn hình trên nền tối mờ, xem đủ thông số nhiếp ảnh và chuyển liền mạch sang ảnh kế tiếp hoặc quay lại ảnh trước.

### Đoạn 07 — Layout & Position: Quy tắc Overlay fixed, z-index và bố cục 2 cột trong Modal
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/styles.css` (Dòng 784–803)
```css
.modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 60;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal:target {
  display: flex;
}

.modal-shade {
  position: absolute;
  inset: 0;
  background: rgba(20, 24, 21, 0.72);
}

```
- **Giải thích thuộc tính & nguyên lý:** Cửa sổ .modal mặc định ẩn bằng display: none và dùng position: fixed; inset: 0; z-index: 60 để phủ kín viewport và nằm trên thanh header (z-index: 30). Khi URL hash khớp ID (#photo-1..#photo-10), bộ chọn .modal:target chuyển sang display: flex. Khung .modal-window dùng Grid 2 cột minmax(0, 1.3fr) minmax(0, 1fr) và max-height: 92vh; overflow: auto để không bị cắt nội dung trên màn hình thấp.
- **Kết quả hiển thị:** Popup chi tiết nổi trên toàn bộ trang, bấm vùng nền mờ (.modal-shade) hoặc nút × sẽ quay về #gallery và đóng cửa sổ.

### Đoạn 08 — Forms & Validation: Biểu mẫu đóng góp 2 cột với HTML5 validation (GET)
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/index.html` (Dòng 352–371)
```html
        <form class="contribute-form" action="form-result.html" method="get">
          <div class="field">
            <label for="vf-file">Tệp hình ảnh <span>*</span></label>
            <div class="file-drop">
              <span class="file-mark" aria-hidden="true">↥</span>
              <div>
                <strong>Chọn tệp ảnh từ thiết bị</strong>
                <small>Hỗ trợ SVG, PNG, JPG, WEBP (chỉ kiểm tra trên trình duyệt)</small>
              </div>
              <input id="vf-file" name="photo_file" type="file" accept="image/*" required />
            </div>
          </div>

          <div class="field-grid">
            <div class="field">
              <label for="vf-title">Tên tác phẩm <span>*</span></label>
              <input id="vf-title" name="title" type="text" placeholder="VD: Chợ Nổi Cái Răng" minlength="3" maxlength="90" required />
            </div>
            <div class="field">
              <label for="vf-location">Địa điểm chụp <span>*</span></label>
```
- **Giải thích thuộc tính & nguyên lý:** Biểu mẫu đóng góp giữ cơ chế tĩnh action="form-result.html" method="get" nhưng bổ sung các trường chuyên biệt cho chủ đề kiến trúc/du lịch như Địa điểm chụp (location) và Góc máy (angle). Mọi nhãn <label for="..."> đều khớp chính xác id ô nhập, gắn thuộc tính name cho query string và các ràng buộc required, minlength, maxlength, accept="image/*".
- **Kết quả hiển thị:** Khi bỏ trống tệp ảnh, tên tác phẩm, địa điểm hoặc tác giả rồi nhấn gửi, trình duyệt tự động chặn submit và báo lỗi hợp lệ.

### Đoạn 09 — Forms & Validation: Trang xác nhận tĩnh form-result.html
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/form-result.html` (Dòng 10–29)
```html
  <main class="result-card">
    <a class="brand result-brand" href="index.html">
      <span class="brand-mark" aria-hidden="true">◈</span>
      <span class="brand-text">
        <strong>VietFrame</strong>
        <small>ARCHIVAL PHOTO LIBRARY</small>
      </span>
    </a>

    <div class="result-badge" aria-hidden="true">✓</div>
    <span class="overline">XÁC NHẬN BIỂU MẪU</span>
    <h1>Đã ghi nhận thông tin!</h1>
    <p>Thông tin tác phẩm của bạn đã vượt qua kiểm tra HTML5 và được chuyển sang trang xác nhận tĩnh.</p>
    <p class="result-note">
      Lưu ý: Ứng dụng VietFrame chỉ sử dụng HTML5 và CSS thuần (không có JavaScript, backend hay cơ sở dữ liệu). Tệp ảnh không được tải lên máy chủ và thư viện vẫn giữ nguyên 10 tác phẩm ban đầu.
    </p>

    <div class="result-actions">
      <a class="btn btn-primary" href="index.html#gallery">← Quay lại thư viện ảnh</a>
      <a class="btn btn-outline" href="index.html#add-photo">Gửi thông tin khác</a>
```
- **Giải thích thuộc tính & nguyên lý:** Trang form-result.html dùng chung styles.css của VietFrame (không dùng inline style) để đồng bộ nhận diện thương hiệu. Trang hiển thị dấu ✓ cùng thông báo "Đã ghi nhận thông tin!" và hộp .result-note nêu rõ giới hạn kỹ thuật: vì chỉ dùng HTML5 & CSS thuần nên ảnh không tải lên máy chủ và thư viện giữ nguyên 10 tác phẩm ban đầu.
- **Kết quả hiển thị:** Submit biểu mẫu hợp lệ chuyển tới trang xác nhận sạch đẹp với 2 nút điều hướng quay về #gallery hoặc #add-photo.

### Đoạn 10 — Responsive & States: Media Queries tại 1024px và 680px chống tràn ngang 390px
- **Tệp nguồn & vị trí:** `01-VietFrame-PhotoNest/styles.css` (Dòng 1004–1027)
```css
@media (max-width: 1024px) {
  .hero-editorial {
    grid-template-columns: minmax(0, 1fr);
    padding: 26px;
  }

  .kpi-strip {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .gallery-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .collection-grid,
  .form-split,
  .modal-window {
    grid-template-columns: minmax(0, 1fr);
  }
}

@media (max-width: 680px) {
  .container {
    padding-inline: 16px;
```
- **Giải thích thuộc tính & nguyên lý:** Hai breakpoint 1024px và 680px chuyển đổi mượt từ desktop sang tablet và mobile: tại 1024px, Hero, Bộ sưu tập, Form và Modal xếp về 1 cột minmax(0, 1fr) còn Gallery về 2 cột; tại 680px, thanh menu .top-nav tự chuyển xuống hàng thứ 3 với overflow-x: auto và Gallery/Form/Spec-list về 1 cột. Mọi track Grid dùng minmax(0, 1fr) và min-width: 0 nên viewport 390px hoàn toàn không tràn ngang.
- **Kết quả hiển thị:** Trên màn hình điện thoại 390px, chữ rõ, ảnh co giãn vừa khung, thanh nav vuộn ngang mượt và không phát sinh thanh cuộn ngang của trang.

---

## 5. KIỂM THỬ & DEBUG (OFFLINE / LOCALHOST)

| Mã | Phạm vi kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng | Kết quả thực tế | Đánh giá |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **VF01** | Offline (file://) & Localhost | Mở 01-VietFrame-PhotoNest/index.html | Top Sticky Header, Hero 2 cột (ảnh tiêu điểm VF-01), 4 KPI, đủ 10 ảnh SVG Việt Nam rõ nét. | Hiển thị đầy đủ 10 ảnh SVG, 0 đường dẫn lỗi. | **PASS** |
| **VF02** | Bộ lọc CSS thuần (:checked) | Click lần lượt Di sản & Phố cổ / Kiến trúc Đô thị / Biển & Đảo / Cao nguyên & Núi / Tất cả | Hiển thị đúng số tác phẩm tương ứng: 3 / 3 / 2 / 2 / 10; tab đang chọn đổi nền xanh thông. | Selector #reg-*:checked ~ hoạt động chính xác không cần JS. | **PASS** |
| **VF03** | Cửa sổ Chi tiết (:target) | Click vào thẻ VF-01 → bấm Ảnh tiếp → bấm Ảnh trước → bấm Đóng (×) | Mở modal 2 cột #photo-1 đầy đủ bảng <dl>, chuyển mượt sang #photo-2 rồi quay lại #photo-1 và đóng về #gallery. | Modal :target và điều hướng trước/sau thuần HTML hoạt động trơn tru. | **PASS** |
| **VF04** | Tải ảnh SVG cục bộ | Click nút tải ↓ trên thẻ ảnh hoặc nút ↓ Tải file SVG trong modal | Trình duyệt tải tệp .svg cục bộ đúng tên file (VD: hoi-an-lanterns.svg). | Thuộc tính download hoạt động chuẩn với đường dẫn tương đối. | **PASS** |
| **VF05** | Bộ sưu tập 2×2 | Click vào một trong 4 thẻ bộ sưu tập ở #collections | Cuộn mượt lên khu vực #gallery để duyệt các tác phẩm. | Liên kết fragment #gallery hoạt động đúng. | **PASS** |
| **VF06** | Form Validation (Lỗi) | Tại #add-photo, bỏ trống tệp ảnh hoặc tên tác phẩm rồi bấm Gửi thông tin ↗ | Trình duyệt chặn gửi và hiện thông báo kiểm tra hợp lệ của HTML5. | Chặn submit chính xác tại các trường required / minlength. | **PASS** |
| **VF07** | Form Submit (Hợp lệ) | Chọn 1 tệp ảnh, điền đủ tên, địa điểm, tác giả, vùng chủ đề rồi bấm Gửi thông tin ↗ | Mở form-result.html hiển thị "Đã ghi nhận thông tin!" kèm query string GET; quay lại vẫn 10 ảnh. | Chuyển trang GET đúng, thông báo trung thực không lưu vào thư viện. | **PASS** |
| **R01** | Responsive Tablet (1024px / 768px) | Mở DevTools đặt độ rộng 768px | Hero, Bộ sưu tập, Form và Modal xếp về 1 cột; KPI 2×2; Gallery 2 cột. | Bố cục cân đối, chữ và ảnh rõ ràng. | **PASS** |
| **R02** | Responsive Mobile (390px) | Mở DevTools đặt độ rộng 390 × 844px | Menu .top-nav cuộn ngang gọn không vỡ dòng; Gallery/Form/Spec-list 1 cột; không tràn ngang viewport. | scrollWidth nằm gọn trong viewport 390px, không tràn ngang. | **PASS** |

---

## 6. CẤU TRÚC THƯ MỤC & MINH CHỨNG VS CODE / GITHUB (S8–S9)

```text
01-VietFrame-PhotoNest/
├── index.html          # 10 tác phẩm SVG, bộ lọc :checked [data-region], modal 2 cột :target, form 2 cột
├── styles.css          # CSS thuần Editorial ấm, Top Sticky Header, responsive 1024px & 680px
├── form-result.html    # Trang xác nhận tĩnh sau submit GET
└── assets/             # 10 ảnh SVG kiến trúc & phong cảnh Việt Nam cục bộ
```

> **[CHÈN ẢNH MINH CHỨNG S8–S9 TẠI ĐÂY — VS Code Explorer & GitHub]**
> - **Cần chụp S8:** Mở thư mục `01-VietFrame-PhotoNest` trong VS Code Explorer thấy đủ `index.html`, `styles.css`, `form-result.html` và 10 ảnh `.svg` trong `assets/`.
> - **Cần chụp S9:** Chụp trang repository `https://github.com/PhamQuocThinhPQT/PHPLab03` và lịch sử commit sau khi bạn đẩy mã nguồn lên GitHub.
> - **Caption chuẩn:** *Hình S8–S9 – Cây thư mục mã nguồn VietFrame trong VS Code Explorer và minh chứng GitHub.*

---

## 7. PHẦN 3 — INTERVIEW QUESTIONS & CODE DEBUG (15%)

### 7.1. Trả lời 20 câu hỏi lý thuyết HTML5 & CSS (kèm ví dụ từ VietFrame)

**Câu 1. Vai trò của DOCTYPE, lang, charset và viewport trong HTML5 là gì?**
- *Trả lời:* `<!DOCTYPE html>` kích hoạt chế độ chuẩn HTML5 (Standard Mode). `lang="vi"` khai báo ngôn ngữ tiếng Việt cho trình đọc màn hình và công cụ tìm kiếm. `<meta charset="utf-8">` đảm bảo giải mã tiếng Việt có dấu không lỗi ký tự. `<meta name="viewport" content="width=device-width, initial-scale=1">` giúp chiều rộng trang khớp màn hình di động để media queries hoạt động chuẩn.
- *Ví dụ thực tế:* Trích `01-VietFrame-PhotoNest/index.html` (dòng 1–5): `<!DOCTYPE html>`, `<html lang="vi">`, `<meta charset="utf-8" />`, `<meta name="viewport" content="width=device-width, initial-scale=1" />`.

**Câu 2. Phân biệt semantic tags header, nav, main, section, article và div; khi nào dùng từng loại?**
- *Trả lời:* `header` chứa vùng đầu trang/khối; `nav` chứa cụm liên kết điều hướng chính; `main` bao bọc nội dung trọng tâm duy nhất của trang; `section` phân vùng theo chủ đề rõ ràng; `article` biểu diễn một mục nội dung độc lập (thẻ tác phẩm ảnh). `div` không mang ngữ nghĩa, chỉ dùng khi cần gom nhóm hỗ trợ dàn trang CSS.
- *Ví dụ thực tế:* Trong `VietFrame`: `<header class="site-header">`, `<nav class="top-nav">`, `<main class="container page-main">`, `<section id="gallery">`, `<article class="photo-card">`, và `<div class="gallery-grid">` dùng để chia lưới Grid.

**Câu 3. class và id khác nhau thế nào? href="#id" hoạt động ra sao?**
- *Trả lời:* `id` là duy nhất trong toàn trang HTML (dùng làm đích cuộn, liên kết label–input hoặc modal `:target`), còn `class` tái sử dụng được cho nhiều phần tử và một thẻ có thể dùng nhiều class. Khi bấm `href="#id"`, trình duyệt cập nhật phần hash `#id` trên URL, cuộn đến phần tử khớp và kích hoạt `:target`.
- *Ví dụ thực tế:* Trong `VietFrame`: class `.photo-card` áp dụng cho cả 10 ảnh, còn `id="photo-1"` là duy nhất; nhấn `<a href="#photo-1">` kích hoạt `.modal:target { display: flex; }`.

**Câu 4. Vì sao ảnh cần src và alt? Relative path khác absolute path như thế nào?**
- *Trả lời:* `src` chỉ đường dẫn tệp ảnh cần tải, còn `alt` cung cấp mô tả thay thế khi ảnh lỗi và phục vụ trình đọc màn hình. Đường dẫn tương đối (`assets/hoi-an-lanterns.svg`) tính từ thư mục chứa HTML nên chạy ổn định cả khi mở ngoại tuyến (`file://`) hay đưa lên máy chủ khác; đường dẫn tuyệt đối (`C:\...`) dễ gãy khi đổi máy.
- *Ví dụ thực tế:* Trong `VietFrame`: `<img src="assets/hoi-an-lanterns.svg" alt="Phố Đèn Lồng Hội An với dãy nhà mái ngói vàng và đèn lồng" />` chạy ổn định hoàn toàn ngoại tuyến.

**Câu 5. Phân biệt selector element, class, id, descendant, child và attribute.**
- *Trả lời:* Element (`h2`) chọn theo tên thẻ; Class (`.photo-card`) chọn theo `class`; ID (`#gallery`) chọn theo `id` duy nhất. Descendant (`A B`) chọn mọi `B` nằm trong `A`; Child (`A > B`) chỉ chọn con trực tiếp bậc 1 của `A`; Attribute (`[data-region="heritage"]`, `label[for="reg-all"]`) chọn theo thuộc tính HTML.
- *Ví dụ thực tế:* Trong `01-VietFrame-PhotoNest/styles.css`: `.photo-card:not([data-region="heritage"])` kết hợp class, pseudo-class `:not()` và attribute selector để lọc nhóm Di sản.

**Câu 6. CSS cascade, inheritance và specificity là gì? Ví dụ hai rule cùng áp dụng một thẻ.**
- *Trả lời:* Cascade xác định quy tắc thắng khi xung đột (nguồn gốc → specificity → quy tắc viết sau thắng). Inheritance là cơ chế các thuộc tính chữ (`color`, `font-family`, `line-height`) tự kế thừa từ cha xuống con (còn `border`, `margin`, `padding` không kế thừa). Specificity tính theo bộ trọng số `(inline, ID, class/attr/pseudo-class, element)`.
- *Ví dụ thực tế:* Trong `VietFrame`: `.btn { padding: 11px 20px; }` (0,0,1,0) và `.btn-sm { padding: 8px 14px; }` (0,0,1,0) cùng áp dụng lên `<a class="btn btn-primary btn-sm">`; vì `.btn-sm` viết sau nên thắng theo cascade.

**Câu 7. :hover, :focus-visible, :checked và :target khác nhau về thời điểm kích hoạt?**
- *Trả lời:* `:hover` kích hoạt khi di chuột lên phần tử; `:focus-visible` kích hoạt khi phần tử nhận tiêu điểm điều hướng bằng phím Tab; `:checked` kích hoạt khi radio/checkbox đang được chọn; `:target` kích hoạt khi `id` phần tử trùng với `#fragment` hiện tại của URL.
- *Ví dụ thực tế:* Trong `VietFrame`: `.photo-card:hover` nâng thẻ ảnh; `a:focus-visible` hiện viền cam; `#reg-urban:checked` lọc nhóm Đô thị; `.modal:target` mở hồ sơ ảnh `#photo-4`.

**Câu 8. CSS variables khai báo và tái sử dụng thế nào? Lợi ích khi đổi theme?**
- *Trả lời:* Biến CSS khai báo bằng `--` trong `:root` (VD `--accent: #b45309;`) và gọi lại bằng `var(--accent)`. Lợi ích lớn nhất khi đổi theme là chỉ sửa một bảng biến tập trung tại `:root` thay vì sửa rải rác hàng chục chỗ, tránh lệch màu.
- *Ví dụ thực tế:* Khi cá nhân hóa `PhotoNest` sang `VietFrame`, chỉ cần thay bộ biến `--bg`, `--accent`, `--pine`, `--line` trong `:root` của `styles.css` là toàn bộ giao diện chuyển sang tông Editorial ấm đồng bộ.

**Câu 9. Giải thích content, padding, border, margin và box-sizing: border-box.**
- *Trả lời:* Box Model gồm 4 lớp từ trong ra ngoài: `content` (nội dung), `padding` (đệm trong), `border` (viền) và `margin` (lề ngoài). Mặc định `content-box` cộng thêm padding/border vào `width` dễ gây tràn; `box-sizing: border-box` tính tổng `width` đã gồm padding và border.
- *Ví dụ thực tế:* Trong `01-VietFrame-PhotoNest/styles.css`: `* { box-sizing: border-box; }` đảm bảo mọi ô `<input>` có `width: 100%` kèm padding/border nằm gọn trong `.contribute-form`.

**Câu 10. display: block, inline, inline-block, none khác nhau thế nào?**
- *Trả lời:* `block` chiếm toàn bộ bề ngang dòng, tự xuống dòng và đặt được `width`/`height`; `inline` rộng vừa nội dung, nằm cùng dòng và không đặt được `width`/`height`; `inline-block` nằm cùng dòng nhưng chỉnh được `width`/`height`/padding đầy đủ; `none` ẩn hoàn toàn khỏi hiển thị và không chiếm chỗ.
- *Ví dụ thực tế:* Trong `VietFrame`: `.overline` dùng `display: inline-block` để đặt `margin-bottom`; `.modal` mặc định `display: none` và các thẻ ảnh không khớp bộ lọc bị ẩn bằng `display: none`.

**Câu 11. position: relative, absolute, fixed, sticky khác nhau như thế nào?**
- *Trả lời:* `relative` giữ vị trí gốc và làm khung tham chiếu cho phần tử con; `absolute` tách khỏi luồng và định vị theo tổ tiên gần nhất có `position` khác `static`; `fixed` cố định theo viewport khi cuộn; `sticky` cuộn bình thường tới ngưỡng `top` thì bám dính.
- *Ví dụ thực tế:* Trong `VietFrame`: `.site-header` dùng `position: sticky`; `.photo-thumb` (`relative`) làm khung cho `.badge-code`/`.badge-region` (`absolute`); `.modal` dùng `position: fixed; inset: 0;`.

**Câu 12. z-index và stacking context ảnh hưởng ra sao đến popup/overlay?**
- *Trả lời:* `z-index` điều khiển thứ tự xếp chồng theo trục Z nhưng chỉ có hiệu lực trong cùng một stacking context. Stacking context mới được tạo bởi phần tử có `position` khác `static` + `z-index`, hoặc `opacity < 1`, `transform`, `filter`. Nếu popup nằm trong phần tử cha có stacking context thấp hơn header thì popup sẽ bị header đè.
- *Ví dụ thực tế:* Trong `VietFrame`, các `<section class="modal">` đặt trực tiếp làm con của `<body>` với `position: fixed; z-index: 60`, cao hơn `.site-header` (`z-index: 30`), nên luôn phủ hoàn toàn lên trên header.

**Câu 13. Flexbox là bố cục một chiều như thế nào? justify-content khác align-items?**
- *Trả lời:* Flexbox sắp xếp phần tử con theo một trục chính duy nhất (`row` hoặc `column`). `justify-content` căn chỉnh phân bố khoảng trống dọc trục chính (main axis), còn `align-items` căn chỉnh theo trục vuông góc (cross axis).
- *Ví dụ thực tế:* Trong `VietFrame`: `.header-inner { display: flex; align-items: center; justify-content: space-between; }` tách logo, thanh menu và nút gửi ảnh theo hàng ngang đồng thời căn giữa theo chiều dọc.

**Câu 14. flex-wrap, gap và flex: 1 có ý nghĩa gì trong thanh công cụ?**
- *Trả lời:* `flex-wrap: wrap` cho phép mục tự xuống hàng khi thiếu chỗ thay vì tràn khung; `gap` tạo khoảng trống đều giữa các mục; `flex: 1` giúp phần tử co giãn đều để chiếm khoảng trống dư trên trục chính.
- *Ví dụ thực tế:* Trong `VietFrame`: `.filter-tabs { display: flex; flex-wrap: wrap; gap: 10px; }` giúp 5 nút lọc xuống dòng đẹp trên mobile; `.pager-link { flex: 1; }` chia đều độ rộng cho 2 nút `← Ảnh trước` và `Ảnh tiếp →`.

**Câu 15. CSS Grid khác Flexbox ở đâu? Giải thích repeat(), minmax() và auto-fit.**
- *Trả lời:* Flexbox bố trí một chiều (hàng hoặc cột), còn CSS Grid bố trí hai chiều quản lý đồng thời cả hàng và cột. `repeat()` rút gọn khai báo cột lặp; `minmax(min, max)` chặn kích thước tối thiểu/tối đa; `auto-fit` tự tính số cột vừa khung và kéo giãn lấp đầy khoảng trống.
- *Ví dụ thực tế:* Trong `VietFrame`: `.gallery-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 22px; }` chia 3 cột đều nhau và dùng `minmax(0, 1fr)` ngăn nội dung kéo bung cột.

**Câu 16. Responsive layout và media query là gì? Làm sao kiểm thử màn hình nhỏ?**
- *Trả lời:* Responsive layout giúp giao diện tự thích nghi bố cục, cỡ chữ và hình ảnh trên mọi thiết bị. `@media (max-width: ...)` kích hoạt quy tắc CSS khi viewport chạm breakpoint. Kiểm thử bằng DevTools (`F12` → `Ctrl+Shift+M`), đặt `390px` và `768px` kiểm tra tràn ngang và thao tác chạm.
- *Ví dụ thực tế:* Trong `01-VietFrame-PhotoNest/styles.css`: `@media (max-width: 1024px)` chuyển gallery về 2 cột và modal/form về 1 cột; `@media (max-width: 680px)` chuyển gallery về 1 cột và cho `.top-nav` cuộn ngang mượt.

**Câu 17. label/for/id/name/required trong HTML form có vai trò gì?**
- *Trả lời:* `<label>` mô tả ô nhập; `for` khớp `id` giúp bấm vào nhãn tự focus vào ô và hỗ trợ truy cập; `name` là khóa dữ liệu gửi lên query string GET/payload POST; `required` buộc điền/chọn hợp lệ trước khi submit.
- *Ví dụ thực tế:* Trong `VietFrame`: `<label for="vf-title">Tên tác phẩm</label>` liên kết `<input id="vf-title" name="title" required />`; khi gửi hợp lệ, URL nhận tham số `?title=...`.

**Câu 18. Tại sao submit form tới trang xác nhận KHÔNG đồng nghĩa dữ liệu được lưu?**
- *Trả lời:* `action="form-result.html"` chỉ chuyển trình duyệt sang trang HTML tĩnh kèm query string GET. Để lưu dữ liệu thật cần backend (PHP/Node/...) xử lý lưu vào database/tệp hoặc JavaScript lưu vào bộ nhớ; bài Lab thuần HTML5 + CSS nên thư viện ảnh là dữ liệu tĩnh.
- *Ví dụ thực tế:* Trong `01-VietFrame-PhotoNest/form-result.html`, hộp `.result-note` ghi rõ tệp ảnh không được tải lên máy chủ và thư viện vẫn giữ nguyên 10 tác phẩm ban đầu.

**Câu 19. Vì sao <audio controls> phát được nhạc dù không có JavaScript?**
- *Trả lời:* Thẻ `<audio>` là phần tử đa phương tiện gốc (native media element) của HTML5, có sẵn bộ giải mã (codec) và thanh điều khiển Play/Pause/Tua/Âm lượng do trình duyệt dựng khi có thuộc tính `controls`. Trình duyệt tự phát tệp từ `<source src="..." type="audio/wav">` không cần JS.
- *Ví dụ thực tế:* Đối chiếu theo mẫu MelodyBox trong tài liệu WDLab03 Instruction (Bước 28): `<audio controls preload="none"><source src="assets/audio/binh-minh.wav" type="audio/wav" /></audio>` phát được file WAV ngoại tuyến.

**Câu 20. Git add/commit/push khác nhau thế nào? Vì sao cần commit history?**
- *Trả lời:* `git add` đưa thay đổi vào Staging Area; `git commit` lưu ảnh chụp phiên bản vào kho cục bộ kèm thông điệp; `git push` đẩy các commit lên GitHub. Commit history giúp truy vết tiến trình chỉnh sửa từ bản PhotoNest gốc sang VietFrame, dễ quay lui khi có lỗi và chứng minh quá trình làm bài.
- *Ví dụ thực tế:* Quy trình chuẩn gồm `git status`, `git add .`, `git commit -m "feat: personalize PhotoNest into VietFrame"`, `git push -u origin main`.

### 7.2. Code Interview — Tìm lỗi, giải thích và sửa (Bài A – Bài F)

#### Bài A — Missing image / accessibility
```html
<img src="image/photo01.svg">
```
- **Phân tích nguyên nhân:** 1) Sai đường dẫn tương đối: file thực tế nằm tại `assets/images/photo01.svg` nhưng `src` ghi `image/photo01.svg` nên không tải được ảnh. 2) Thiếu thuộc tính `alt` phục vụ accessibility và hiển thị văn bản thay thế.
```html
<img src="assets/images/photo01.svg" alt="Mô tả nội dung ảnh photo01" />
```

#### Bài B — CSS selector mismatch
```html
<div class="photo-card">...</div>
<style>#photo-card { background: #eef; }</style>
```
- **Phân tích nguyên nhân:** Phần tử HTML dùng `class="photo-card"` nhưng CSS lại dùng ID selector `#photo-card` nên rule không khớp. Về specificity: `#photo-card` là `(0,1,0,0)` còn `.photo-card` là `(0,0,1,0)`; cần sửa `#` thành `.` cho đúng class.
```html
<div class="photo-card">...</div>
<style>.photo-card { background: #eef; }</style>
```

#### Bài C — Grid overflow
```html
.gallery { display: grid; grid-template-columns: repeat(4, 300px); gap: 20px; }
```
- **Phân tích nguyên nhân:** Tổng chiều rộng cố định là `4 × 300px + 3 × 20px = 1260px`, lớn hơn nhiều so với chiều rộng mobile (`390px`) nên tràn ngang. Sửa bằng `repeat(auto-fit, minmax(min(260px, 100%), 1fr))` hoặc dùng `minmax(0, 1fr)` kết hợp `@media`.
```html
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
  gap: 20px;
}
/* Hoặc kết hợp media query: */
@media (max-width: 720px) {
  .gallery { grid-template-columns: minmax(0, 1fr); }
}
```

#### Bài D — Incorrect label / missing name
```html
<label for="song">Tên bài hát</label>
<input id="song-title" type="text" required>
```
- **Phân tích nguyên nhân:** 1) Thuộc tính `for="song"` không khớp `id="song-title"` nên bấm vào nhãn không focus vào input. 2) Thẻ `<input>` thiếu thuộc tính `name` nên giá trị nhập sẽ bị bỏ qua khi submit form.
```html
<label for="song-title">Tên bài hát</label>
<input id="song-title" name="song_title" type="text" required />
```

#### Bài E — Overlay stacking bug
```html
.modal { position: absolute; z-index: 1; }
.header { position: relative; z-index: 10; }
```
- **Phân tích nguyên nhân:** Vì `.header` có `z-index: 10 > 1` của `.modal` nên header đè lên popup. Hơn nữa, nếu `.modal` nằm trong phần tử cha tạo stacking context riêng (`position` + `z-index`, `opacity < 1`, `transform`, `filter`) nhỏ hơn `10` thì tăng `z-index` con cũng không vượt được header. Cách sửa: kiểm tra bằng DevTools, đưa `.modal` làm con trực tiếp của `<body>`, đổi sang `position: fixed; inset: 0;` và gán `z-index: 60` cao hơn header.
```html
.header { position: sticky; top: 0; z-index: 10; }
.modal { position: fixed; inset: 0; z-index: 60; }
```

#### Bài F — Broken audio path
```html
<audio controls src="audio/song01.mp3"></audio>
```
- **Phân tích nguyên nhân:** Sai thư mục và sai phần mở rộng tệp: tệp thực tế nằm tại `assets/audio/song01.wav`. Cần sửa đường dẫn tương đối, dùng `<source src="assets/audio/song01.wav" type="audio/wav" />` và thêm văn bản dự phòng.
```html
<audio controls preload="none">
  <source src="assets/audio/song01.wav" type="audio/wav" />
  Trình duyệt không hỗ trợ phát audio.
</audio>
```

---

## 8. SELF-ASSESSMENT & CHECKLIST TRƯỚC KHI NỘP

- **Điểm mạnh:** Tái thiết kế sâu PhotoNest thành VietFrame với 7 thay đổi thực chất về bố cục (bỏ sidebar sang Top Sticky Header), hệ màu Editorial ấm, 10 ảnh SVG kiến trúc/phong cảnh Việt Nam tự vẽ, bộ lọc `:checked` dùng `[data-region]` kèm bộ đếm và cửa sổ chi tiết 2 cột `:target` có nút chuyển ảnh trước/sau thuần HTML.
- **Phần chưa làm được / giới hạn kỹ thuật:** Do chỉ sử dụng HTML5 và CSS thuần (không dùng JavaScript, backend hay database), biểu mẫu đóng góp chỉ kiểm tra hợp lệ và mở trang xác nhận tĩnh `form-result.html`, chưa thể upload tệp ảnh thật hay tăng số lượng ảnh trong thư viện.
- **Mức độ cá nhân hóa:** Thay đổi sâu cả bố cục khung trang, typography, hệ màu, bộ dữ liệu và trải nghiệm xem chi tiết (không chỉ thay tên/logo/màu).

- [x] Đã chọn đúng 1 mẫu PhotoNest và đặt tên/định hướng cá nhân là VietFrame.
- [x] Đã có 07 thay đổi Before/After thực chất kèm bảng đối chiếu 4 thành phần mục 1.3.
- [x] Đã giữ nguyên hoạt động cốt lõi (xem gallery, lọc :checked, modal :target, tải SVG, form + trang xác nhận tĩnh).
- [x] Chỉ sử dụng HTML5 + CSS thuần và 10 ảnh SVG cục bộ; không JS, không framework, không tài nguyên ngoài.
- [x] Đã kiểm tra chạy offline (file://) và responsive 1024px / 680px / 390px không tràn ngang.
- [x] Đã giải thích 10 trích đoạn code thực tế, 20 câu lý thuyết và 6 bài debug A–F.
- [ ] Chèn ảnh chụp thật S1–S3 (BEFORE/AFTER) và S8–S9 vào các khung trong file Word rồi xuất PDF *(Sinh viên hoàn thiện)*.
