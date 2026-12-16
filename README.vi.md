# Amazoo: sàn thương mại điện tử full-stack

[English](README.md) · **Tiếng Việt**

Amazoo là sàn thương mại điện tử kèm hệ thống vận hành, lấy cảm hứng từ Amazon, viết bằng Next.js 15,
TypeScript, Tailwind CSS, Drizzle ORM và PostgreSQL. Dự án có đủ luồng mua hàng: xem sản phẩm, gộp giỏ hàng
khi đăng nhập, thanh toán được máy chủ kiểm tra, cổng thẻ Visa/Mastercard/Napas và PayQR, khoá tồn kho theo
SKU, phân quyền quản trị và theo dõi vận hành.

![Trang chủ cửa hàng](docs/images/amazoo-home.jpg)

| Sản phẩm | Thanh toán | Quản trị |
|---|---|---|
| ![Trang sản phẩm](docs/images/amazoo-product.jpg) | ![Thanh toán](docs/images/amazoo-checkout.jpg) | ![Trang quản trị](docs/images/amazoo-admin.jpg) |

Ảnh chụp với dữ liệu demo. Amazoo là dự án học tập, không liên quan tới Amazon.

## Chạy trên máy

Cần Node.js `>= 20.18.0`. Không cần cài PostgreSQL: khi phát triển, Amazoo dùng PostgreSQL nhúng (PGlite) lưu
ở `./.data/postgres`, và chuyển sang PostgreSQL thật khi bạn đặt `DATABASE_URL=postgresql://...`.

```bash
cp .env.example .env
npm install
npm run db:setup     # tạo bảng và nạp dữ liệu mẫu
npm run dev
```

- **Cửa hàng**: `http://localhost:3000`
- **Quản trị**: `http://localhost:3000/admin`
- **Kiểm tra sức khoẻ**: `http://localhost:3000/api/health`

## Tài khoản phát triển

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

## Thanh toán

Đăng nhập `SUPER_ADMIN` và mở `/admin/settings/payments`.

- **Thẻ (`CARD`)**: nhập Merchant ID, Access Key và Webhook Secret. Khoá được mã hoá AES-256-GCM
  (`SECRETS_ENCRYPTION_KEY`) và không gửi ra trình duyệt. Chế độ sandbox có thẻ thử và webhook ký HMAC-SHA256;
  chế độ production yêu cầu thông tin merchant hợp lệ.
- **PayQR (`PAYQR`)**: thêm tài khoản ngân hàng nhận tiền. Khi thanh toán, Amazoo tạo mã QR chuẩn EMVCo/Napas247
  kèm mã tham chiếu riêng. Giao dịch ở trạng thái `PENDING` cho tới khi có webhook hợp lệ hoặc nhân sự
  `FINANCE`/`SUPER_ADMIN` đối soát.

## Kiểm thử

```bash
npm run typecheck
npm test              # PGlite trong bộ nhớ
npm run build
npm run test:e2e      # Playwright, cần build trước
```

## Triển khai (Docker và PostgreSQL)

1. Tạo khoá mạnh bằng `openssl rand -hex 32` cho `SESSION_SECRET` và `SECRETS_ENCRYPTION_KEY`.
2. Đặt `APP_MODE=production`, `DATABASE_URL`, `NEXT_PUBLIC_APP_URL`.
3. Chạy `docker compose up -d --build`. Container tự chạy migration khi khởi động.
4. Chạy `docker compose exec amazoo npm run db:seed` để tạo quyền và cài đặt ban đầu.
5. Cấu hình tài khoản ngân hàng và cổng thanh toán thật trước khi chuyển nhà cung cấp sang `PRODUCTION`.

Kiến trúc chi tiết: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (tiếng Anh).

## Giấy phép

[Apache-2.0](LICENSE).
