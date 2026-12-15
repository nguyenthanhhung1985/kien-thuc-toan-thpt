# Mạch Thống kê và Xác suất lớp 12 (Chương III & Chương VI — GDPT 2018)

## Chương III: Các số đặc trưng đo mức độ phân tán của mẫu số liệu ghép nhóm
- **Bài 9 — Khoảng biến thiên và Khoảng tứ phân vị:**
  - Khoảng biến thiên R = đầu mút phải nhóm cuối - đầu mút trái nhóm đầu (có chứa dữ liệu).
  - Khoảng tứ phân vị delta_Q = Q_3 - Q_1 (cách tính Q_1, Q_3 kế thừa từ mẫu số liệu ghép nhóm lớp 11).
  - Ý nghĩa: đo độ phân tán dữ liệu; delta_Q không bị ảnh hưởng bởi các giá trị ngoại lệ bất thường ở hai đầu dãy.
- **Bài 10 — Phương sai và Độ lệch chuẩn:**
  - Tính số trung bình cộng (dùng giá trị đại diện c_i của mỗi nhóm), phương sai s^2 và độ lệch chuẩn s = căn(s^2).
  - Ý nghĩa: phương sai và độ lệch chuẩn càng nhỏ thì dữ liệu càng tập trung quanh giá trị trung bình (ổn định hơn, ít rủi ro/biến động hơn).
- **Bẫy hay gặp:**
  - Nhầm công thức chia cho `n` (cỡ mẫu) trong chương trình phổ thông thành `n - 1` (chỉ dùng trong thống kê mẫu hiệu chỉnh chuyên sâu, SGK GDPT 2018 tính phương sai mẫu ghép nhóm chia cho `n`).
  - Quên hiệu chỉnh đầu mút nhóm khi bảng ghép nhóm viết rời rạc kiểu số nguyên (nếu đề bài dùng quy ước liên tục).
  - Kết luận ngược ý nghĩa độ lệch chuẩn: độ lệch chuẩn lớn hơn là phân tán mạnh hơn (kém ổn định hơn), không phải tốt hơn.

## Chương VI: Xác suất có điều kiện
- **Bài 18 — Xác suất có điều kiện:**
  - Định nghĩa P(A|B) = P(AB) / P(B) (với P(B) > 0), công thức nhân xác suất P(AB) = P(B).P(A|B) và sơ đồ hình cây.
- **Bài 19 — Công thức xác suất toàn phần và Công thức Bayes:**
  - Phân hoạch không gian mẫu thành B và B ngang (biến cố đối):
    - Công thức xác suất toàn phần: P(A) = P(B).P(A|B) + P(B ngang).P(A|B ngang).
    - Công thức Bayes: P(B|A) = [P(B).P(A|B)] / P(A).
- **Bẫy hay gặp:**
  - Đọc ngược giữa P(A|B) và P(B|A) trong đề bài chữ dài (ví dụ: nhầm giữa "tỉ lệ xét nghiệm dương tính khi đã mắc bệnh" với "xác suất mắc bệnh khi xét nghiệm dương tính").
  - Vẽ sơ đồ cây quên kiểm tra tổng xác suất hai nhánh rẽ ra từ cùng một nút phải bằng 1.
  - Quên trừ P(B) để tìm P(B ngang) = 1 - P(B) khi lập nhánh thứ hai của công thức xác suất toàn phần.
