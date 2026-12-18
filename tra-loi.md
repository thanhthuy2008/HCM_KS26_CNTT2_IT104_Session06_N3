
# Kết quả phân tích bộ chọn CSS

## 1. Tiêu đề
- Bộ chọn: `h1, h2`
- Số phần tử khớp: 4
- Lý do: Không dùng bộ chọn `*` vì chỉ muốn định dạng hai cấp tiêu đề, tránh ảnh hưởng các phần tử khác.

## 2. Mốc giờ
- Bộ chọn: `.schedule > li`
- Số phần tử khớp: 4
- Lý do: Không dùng `li` vì sẽ chọn cả các trận đấu và danh sách giải thưởng, lưu ý.

## 3. Các trận
- Bộ chọn: `.schedule > li > ul > li`
- Số phần tử khớp: 4
- Lý do: Không dùng `.schedule li` vì sẽ chọn rộng hơn, bao gồm cả các mục cấp 1.
