# limdim.softie — Vietnamese floral handicrafts

Website tĩnh (HTML + ảnh), không cần build.

## Cấu trúc
- `index.html`: toàn bộ trang (giao diện, sản phẩm, danh mục, đặt hàng qua Instagram)
- `images/`: toàn bộ ảnh
- `.nojekyll`: để GitHub Pages phục vụ file đúng nguyên bản

## Đưa lên GitHub Pages
1. Tạo repository mới trên GitHub.
2. Add file → Upload files, kéo thả toàn bộ nội dung thư mục này (giữ thư mục `images` cạnh `index.html`) rồi Commit.
3. Settings → Pages → Deploy from a branch → `main` / root → Save.

## Sửa sản phẩm / danh mục
Nút "Chỉnh sửa shop" chỉ chạy trong claude.ai. Trên GitHub/Netlify: sửa trực tiếp `index.html` (tìm `let S0=` cho sản phẩm, `let CD=` cho danh mục; sản phẩm có `"soldout"` ở vị trí thứ 11 là hết hàng) hoặc nhờ Claude sửa rồi tải bản mới.
