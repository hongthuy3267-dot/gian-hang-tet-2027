# Landing page "Tết cùng Hồng Thủy" — Xuân 2027

Học theo trang mẫu https://gian-hang-tet-cung-ty.shadyagate32.chatgpt.site/ (18/12/2026): đủ 120 sản phẩm, 11 món gợi ý, 17 danh mục, tìm kiếm/lọc/sắp xếp, mục cách mua + minh bạch affiliate.

## Thư mục
- `index.html` — trang chính
- `products.js` — 120 sản phẩm (tên, danh mục, giá tham khảo, sao, lượt bán, shop, mô tả, ảnh)
- `images/` — 120 ảnh sản phẩm giữ nguyên từ trang mẫu

## Việc còn lại
1. **Ảnh đại diện**: chép ảnh chị vào `images/chan-dung.jpg` (ảnh dọc) → tự hiện ở khung bên phải đầu trang.
2. **Link affiliate**: mở `products.js`, mỗi món có `"link": ""` → dán link Shopee của chị vào giữa hai dấu nháy. Món chưa có link hiện nút xám "Link sắp cập nhật".
3. Giá là giá tham khảo ngày chép, cần kiểm lại trước khi đăng.

## Xem thử trên máy
Mở PowerShell tại thư mục này: `python -m http.server 8765` rồi vào http://127.0.0.1:8765

## Cập nhật 18/12/2026
- Ảnh đại diện: đã gắn ảnh cổng Gia Phước + đội ngũ (`images/chan-dung.jpg`).
- Link: 107/120 món đã có link Shopee GỐC (dạng https://shopee.vn/product/shop/item, đã bỏ mã affiliate của trang mẫu). Link gốc CHƯA tính hoa hồng cho chị — cần đổi qua Shopee Affiliate (Công cụ → Link tùy chỉnh) rồi dán đè.
- 13 món chưa có link (link trang mẫu đã hỏng, Shopee chặn tìm khi chưa đăng nhập): sp024 Thiều Hoa, sp027 PH Healthy Food, sp029 Cozy trái cây, sp035 Hũ Glasslock, sp047 Chin-su, sp052 Nấm hương Thiên Thảo, sp065 TANU NUTS, sp070 Việt Thái An Lành, sp075 LED đom đóm Nam Việt, sp083 Set 4 món Tân Thanh, sp088 Áo dài Amee, sp105 Khăn ướt TopGia, sp119 Ehon Mogu.

## Cập nhật 18/12/2026 (lần 2) — đủ 120/120 link
Theo lời chị: món nào không tìm được link thì thay bằng món Tết bán chạy nhất trên Shopee, giá khoảng 300.000đ, cùng danh mục. Đã thay 13 món (ảnh `images/thay-spXXX.jpg`, nhãn "Bán chạy trên Shopee"):
sp024 kẹo POPIT 6 hộp · sp027 mix hạt sấy 500g · sp029 trà sen Tây Hồ · sp035 bộ ấm chén Bạch Ngọc · sp047 nước mắm Tĩn 41N · sp052 nước mắm Làng Chài Xưa thùng 6 chai · sp065 combo 2 hộp Orion Xuân Vẹn Tròn · sp070 hộp quà Vạn Phúc · sp075 đèn lồng điện xoay · sp083 cặp đèn lồng xoay · sp088 áo dài Như Ý · sp105 áo dài bé gái LALUMI · sp119 bàn xếp hình Hagykidhn.
Tất cả vẫn là link GỐC, chưa tính hoa hồng — cần đổi qua Shopee Affiliate.

## Cập nhật 18/12/2026 (lần 3)
- Link affiliate: 110/120 món đã là link hoa hồng của chị (s.shopee.vn, tạo bằng Custom Link trong tài khoản Shopee Affiliate của chị; em đã kiểm tra từng link trỏ đúng món). 10 món còn link gốc vì Shopee tự đăng xuất giữa chừng: 1049923817/19094143072, 1732050972/53405648274, 1340437388/28258985812, 240812823/42519647685, 1175585681/51461245064, 39637719/28412576477, 76957929/9638189922, 1292702687/51600554581, 804807324/25780513521, 1796015519/57760307848.
- Mục "Yến sào Gia Tường" (file `yen.js`, ảnh `images/yen/`): 13 sản phẩm, giá và ảnh lấy đúng từ yensaogiatuong.com (bảng giá tháng 10/2026). Nút "Mua ngay" mở https://yensaogiatuong.com/#san-pham.
- Mã nguồn: https://github.com/hongthuy3267-dot/gian-hang-tet-2027

## Cập nhật 22/12/2026 – Trang đã lên mạng
- Link trang cho khách: https://hongthuy3267-dot.github.io/gian-hang-tet-2027/ (GitHub Pages, tự cập nhật mỗi lần đẩy code mới lên nhánh main).
- Vercel: chưa xuất bản (mã đăng nhập Vercel hết hạn 2 lần vì Chrome chậm).
- 22/12/2026: đã đổi nốt 10 link còn lại → 120/120 sản phẩm đều là link hoa hồng của chị (đã kiểm tra từng link trỏ đúng món).
- 22/12/2026: đã xuất bản lên Vercel: https://gian-hang-tet-2027.vercel.app (đăng tay bằng `npx vercel deploy --prod` từ thư mục này; chưa nối GitHub nên đẩy GitHub KHÔNG tự cập nhật Vercel — sửa xong phải chạy lại lệnh deploy).
