# Cleaning Log

## Kết quả

| Giai đoạn | Số phản hồi | Số cột |
| --- | ---: | ---: |
| Trước khi làm sạch | 225 | 43 |
| Sau khi làm sạch | 225 | 25 |

Log lấy từ lần chạy notebook trên dữ liệu trích từ PDF. Số phản hồi không tính dòng tiêu đề.

## Các bước xử lý

1. Bỏ 14 cột, gồm các cột nhận diện, câu trả lời mở và hai cột thành tích của học sinh và phụ huynh.
2. Gộp bốn cặp câu hỏi trùng nội dung theo nhóm trả lời: khối lớp, loại trường, nhóm ngành và môi trường đại học mong muốn.
3. Chuẩn hóa ba cách ghi năm nhất trong cột `khoi` về “Sinh viên năm nhất” (4 phản hồi).
4. Ghi “Không áp dụng” cho câu ngoài nhóm và “Chưa trả lời” cho câu phân loại bị bỏ trống. Giữ ô trống ở các cột chi phí và điểm đánh giá khi thiếu dữ liệu.
5. Lưu kết quả vào `clean.csv`. Giữ đủ 225 phản hồi.
