<a id="top"></a>

<div align="center">

<img src="src/app/icon.png" width="96" alt="Amazoo">

<h1>Amazoo</h1>

<p><b>Cửa hàng demo đầy đủ, nơi thử NoosGuard</b></p>

<p>Từ xem sản phẩm, giỏ hàng, thanh toán tới quản trị và theo dõi vận hành.<br>Dự án học tập, không liên quan tới Amazon.</p>

<p>
<img src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15">
<img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19">
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5">
<img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3">
<img src="https://img.shields.io/badge/Drizzle-ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black" alt="Drizzle ORM">
<img src="https://img.shields.io/badge/PostgreSQL-or_PGlite-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL or PGlite">
<img src="https://img.shields.io/badge/Playwright-E2E-2EAD33?style=flat-square" alt="Playwright E2E">
<img src="https://img.shields.io/badge/payments-sandbox-F5A623?style=flat-square" alt="payments sandbox">
</p>

<p>
<a href="#cài-đặt"><b>Cài đặt</b></a> · <a href="#cách-dùng"><b>Cách dùng</b></a> · <a href="#kiến-trúc"><b>Kiến trúc</b></a> · <a href="https://github.com/Noosforge-Laboratory/noosguard"><b>NoosGuard</b></a> · <a href="#tài-liệu"><b>Tài liệu</b></a> · <a href="README.md"><b>English</b></a>
</p>

</div>

---

> **Trạng thái:** v1.0. Chỉ dùng thanh toán thử nghiệm.

> **Tác giả:** Nguyễn Huỳnh Đăng Nhựt ([@nhdnhut](https://github.com/nhdnhut)) · Hoàng Lê Khiêm ([@hoanglekhiem1-lab](https://github.com/hoanglekhiem1-lab))

> **Vì sao làm**
>
> Muốn thử [NoosGuard](https://github.com/Noosforge-Laboratory/noosguard) cho đúng thì cần một cửa hàng thật sự có giỏ hàng, tồn kho, đơn hàng và thanh toán. Amazoo là cửa hàng đó, và cũng là nơi nhóm học cách làm một hệ thống bán hàng trọn vẹn.

![Trang chủ cửa hàng](docs/images/amazoo-home.jpg)

| Sản phẩm | Thanh toán | Quản trị |
|---|---|---|
| ![Trang sản phẩm](docs/images/amazoo-product.jpg) | ![Thanh toán](docs/images/amazoo-checkout.jpg) | ![Trang quản trị](docs/images/amazoo-admin.jpg) |

Ảnh chụp với dữ liệu demo. Amazoo là dự án học tập, không liên quan tới Amazon.

## Tính năng

| Phần | Làm được gì |
|---|---|
| **Cửa hàng** | Xem sản phẩm, gộp giỏ hàng khi đăng nhập, mã giảm giá, danh sách yêu thích |
| **Thanh toán** | Máy chủ tự tính giá; bấm hai lần vẫn chỉ tạo một đơn |
| **Tồn kho** | Giữ hàng theo SKU trong một giao dịch, để không bán quá số lượng |
| **Phương thức** | Stripe, cổng thẻ (Visa, Mastercard, Napas) và PayQR |
| **Quản trị** | Sản phẩm, đơn hàng, khách hàng, khuyến mãi, phân quyền theo vai trò |
| **Vận hành** | Sự kiện trực tiếp và nhật ký thao tác |

## Kiến trúc

```mermaid
flowchart LR
  shop["Khách mua"] --> app["Next.js 15<br/>App Router · API"]
  admin["Quản trị"] --> app
  app --> db[("PostgreSQL<br/>PGlite khi phát triển")]
  app -- "SDK" --> ng["NoosGuard"]
  app --> pay["Stripe · CARD · PayQR"]
  pay -- "webhook có chữ ký" --> app
```

| Lớp | Cách làm |
|---|---|
| Giao diện và API | Next.js 15 App Router, React 19, Tailwind CSS |
| Dữ liệu | Drizzle ORM; PGlite trên máy, PostgreSQL khi triển khai |
| Đăng nhập | Session token lưu dạng hash, mật khẩu dùng `scrypt` |
| Thanh toán | Mỗi phương thức một adapter, webhook được kiểm tra chữ ký |
| Vận hành | Server-sent events |

Chi tiết ở [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (tiếng Anh).

## Cài đặt

Cần Node.js `>= 20.18.0`. Không cần cài PostgreSQL: khi phát triển, Amazoo dùng PostgreSQL nhúng (PGlite) lưu
ở `./.data/postgres`, và chuyển sang PostgreSQL thật khi bạn đặt `DATABASE_URL=postgresql://...`.

```bash
git clone https://github.com/Noosforge-Laboratory/amazoo.git
cd amazoo
cp .env.example .env
npm install
npm run db:setup     # tạo bảng và nạp dữ liệu mẫu
```

## Cách dùng

```bash
npm run dev
```

- **Cửa hàng**: `http://localhost:3000`
- **Quản trị**: `http://localhost:3000/admin`
- **Kiểm tra sức khoẻ**: `http://localhost:3000/api/health`

### Tài khoản phát triển

Chỉ dùng trên máy của bạn. Đừng dùng các mật khẩu này ở bất kỳ đâu khác.

| Vai trò | Email | Mật khẩu | Quyền |
|---|---|---|---|
| `SUPER_ADMIN` | `superadmin@amazoo.local` | `AmazooAdmin!2026` | Toàn quyền |
| `ADMIN` | `admin@amazoo.local` | `AmazooOps!2026` | Vận hành cửa hàng, sản phẩm, đơn hàng, khách hàng |
| `ORDER_MANAGER` | `orders@amazoo.local` | `AmazooOrder!2026` | Đơn hàng, giao hàng, trả hàng |
| `PRODUCT_MANAGER` | `catalog@amazoo.local` | `AmazooProd!2026` | Sản phẩm, danh mục, thương hiệu, tồn kho |
| `FINANCE` | `finance@amazoo.local` | `AmazooFin!2026` | Thanh toán, đối soát chuyển khoản, hoàn tiền |
| `CUSTOMER` | `alex.customer@amazoo.local` | `AmazooShop!2026` | Mua hàng, địa chỉ, lịch sử đơn |
| `CUSTOMER` | `maria.customer@amazoo.local` | `AmazooShop!2026` | Khách thứ hai, để kiểm tra tách biệt dữ liệu |

Mã giảm giá mẫu: `WELCOME10` (10% cho đơn từ $50), `SAVE25` ($25 cho đơn từ $150), `AUDIO15` (15% nhóm âm thanh).

### Thanh toán

Đăng nhập `SUPER_ADMIN` và mở `/admin/settings/payments`.

- **Thẻ (`CARD`)**: nhập Merchant ID, Access Key và Webhook Secret. Khoá được mã hoá AES-256-GCM
  (`SECRETS_ENCRYPTION_KEY`) và không gửi ra trình duyệt. Chế độ sandbox có thẻ thử và webhook ký HMAC-SHA256;
  chế độ production yêu cầu thông tin merchant hợp lệ.
- **PayQR (`PAYQR`)**: thêm tài khoản ngân hàng nhận tiền. Khi thanh toán, Amazoo tạo mã QR chuẩn EMVCo/Napas247
  kèm mã tham chiếu riêng. Giao dịch ở trạng thái `PENDING` cho tới khi có webhook hợp lệ hoặc nhân sự
  `FINANCE`/`SUPER_ADMIN` đối soát.

### Kiểm thử

```bash
npm run typecheck
npm test              # PGlite trong bộ nhớ
npm run build
npm run test:e2e      # Playwright, cần build trước
```

### Triển khai (Docker và PostgreSQL)

1. Tạo khoá mạnh bằng `openssl rand -hex 32` cho `SESSION_SECRET` và `SECRETS_ENCRYPTION_KEY`.
2. Đặt `APP_MODE=production`, `DATABASE_URL`, `NEXT_PUBLIC_APP_URL`.
3. Chạy PostgreSQL và Amazoo. Container tự chạy migration khi khởi động.

   ```bash
   docker compose up -d --build
   ```

4. Tạo quyền và cài đặt ban đầu. Khi `APP_MODE=production` sẽ không có đơn hàng demo.

   ```bash
   docker compose exec amazoo npm run db:seed
   ```

5. Cấu hình tài khoản ngân hàng và cổng thanh toán thật trước khi chuyển nhà cung cấp sang `PRODUCTION`.

## Giới hạn

- Dự án học tập và demo. Đừng dùng để thu tiền thật khi chưa tự kiểm tra kỹ.
- Các tài khoản và mật khẩu ở trên là công khai. Đừng dùng chúng trên máy chủ có người khác vào được.

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Bảng dữ liệu, tồn kho, đơn hàng, thanh toán, bảo mật (tiếng Anh) |
| [Nhật ký thay đổi](CHANGELOG.md) | Thay đổi ở từng phiên bản (tiếng Anh) |

## Đóng góp

Đọc [hướng dẫn đóng góp](https://github.com/Noosforge-Laboratory/.github/blob/main/CONTRIBUTING.vi.md).

## Bảo mật

Vui lòng không mở issue công khai cho lỗi bảo mật. Đọc [chính sách bảo mật](https://github.com/Noosforge-Laboratory/.github/blob/main/SECURITY.md) (tiếng Anh).

## Giấy phép

Repo chưa có giấy phép. Nhóm đang xin ý kiến mọi tác giả để dùng Apache-2.0 ở [pull request #10](https://github.com/Noosforge-Laboratory/amazoo/pull/10).

---

<p align="center"><sub>Thực hiện bởi <b><a href="https://github.com/Noosforge-Laboratory">Noosforge</a></b> · <a href="#top">Về đầu trang ↑</a></sub></p>
