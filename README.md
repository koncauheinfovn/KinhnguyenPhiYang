# Sră Răc Yàng data

File được xuất từ `Sră Răc Yàng.pdf`.

- `sra_rac_yang_data.js`: dùng trực tiếp với thẻ `<script>`, biến toàn cục `window.SRA_RAC_YANG_DATA`.
- `sra_rac_yang_data.min.js`: bản nén gọn để đưa lên GitHub/CDN.
- `sra_rac_yang_data.json`: JSON thuần để dùng `fetch`.
- `sra_rac_yang_unicode.txt`: bản chữ Unicode đã chuyển glyph.
- `sra_rac_yang_source_text.txt`: bản chữ gốc trích từ PDF để đối chiếu.

Thống kê: 10 mục, 65 bài, 94 trang PDF.

Lưu ý Unicode: dữ liệu `text` và `html` dùng Unicode NFC. Trường `sourceText` giữ nguyên lớp chữ gốc của PDF; trong JS/JSON dấu `\` bắt buộc được escape thành `\\` theo chuẩn chuỗi, nhưng khi app đọc ra vẫn là một dấu `\`.
