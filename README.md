# Khôi Phục Kiệt Tác Số (Image Puzzle Reconstruction) - Trích từ đề thì của Kỳ thi VOAI
link đề thi: https://drive.google.com/file/d/19wqHZ6dBiwzAV-Am5B2KzBib3hf7Y-Va/view

Dự án triển khai thuật toán tự động giải quyết bài toán khôi phục ảnh gốc bị xáo trộn các mảnh ghép từ hệ thống số hóa của Công ty X. Hệ thống sử dụng thuật toán tối ưu dựa trên nội dung pixel để ghép các mảnh rời rạc thành một bức ảnh hoàn chỉnh mà không phụ thuộc vào mật mã vị trí bị thất lạc.

---

## Tổng Quan Bài Toán

* **Bối cảnh:** Các bức ảnh số hóa kiệt tác nghệ thuật được phân tách thành $n = 15$ mảnh ghép mã hóa để truyền tin qua mạng. Do lỗi truyền thông tin mã hóa, thứ tự các mảnh bị xáo trộn ngẫu nhiên.
* **Mục tiêu:** Sử dụng dữ liệu pixel từ nội dung của các mảnh ghép nhằm tính toán độ tương đồng cạnh và sắp xếp lại toàn bộ 15 mảnh ghép về đúng vị trí nguyên bản.

---

## Dữ Liệu Đầu Vào (Input)

* **Định dạng ảnh:** `PNG` nằm ngang.
* **Kích thước tổng:** $600 \times 360$ pixels.
* **Cấu trúc lưới:** Gồm $n = 15$ mảnh ghép xếp theo lưới chữ nhật $3 \text{ hàng} \times 5 \text{ cột}$ (mỗi mảnh có kích thước $120 \times 120$ pixels).
* **Định danh mảnh ghép:** Đánh chỉ số từ `0` đến `14` theo thứ tự từ trái sang phải, từ trên xuống dưới (Row-major order) từ ảnh đã xáo trộn.

---

## 🚀 Nhiệm Vụ Triển Khai

###  Khôi phục không có thông tin vị trí ban đầu
* **Đầu vào:** Chỉ có ảnh bị xáo trộn ngẫu nhiên, hoàn toàn không có gợi ý vị trí của bất kỳ mảnh nào.
* **Nhiệm vụ:** Tìm thuật toán tối ưu tự động định vị và sắp xếp toàn bộ $15$ mảnh ghép từ đầu.
