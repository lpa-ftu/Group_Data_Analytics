# Phân tích Nhu cầu & Dự báo Mức chi trả cho Dịch vụ Hướng nghiệp THPT
*Dự án nhóm môn **FDC104 - Lập trình cho phân tích dữ liệu và tính toán khoa học**.*

## Bài toán
Nhóm chúng em là một startup hướng nghiệp hiện đang có dự định ra mắt **Lộ trình Mentoring đồng hành 3 tháng** dành cho học sinh THPT. Nhóm phân tích khảo sát Học sinh/Sinh viên năm nhất (HS/SV) và Phụ huynh (PH) để trả lời 3 câu hỏi:

1. HS và PH đang gặp khó khăn gì khi chọn ngành, chọn trường?
2. Nhu cầu và mức sẵn sàng chi trả của hai nhóm khác nhau thế nào?
3. Có thể dự báo **mức chi trả tối đa cho gói 3 tháng** từ thông tin nền không, và biết thêm mức giá người đó chấp nhận cho một buổi 1-1 thì dự báo tốt hơn bao nhiêu?

## Dữ liệu
- Khảo sát Google Form: **225 phản hồi**, gồm 183 HS/SV và 42 PH.
- Biến mục tiêu `Y`: mức chi trả tối đa cho gói 3 tháng, mã hóa thứ bậc 0-6 (0 = không chi trả, 6 = trên 10 triệu VNĐ).
- Kích thước bảng qua từng bước (số dòng × số cột):
  - Dữ liệu thô: 225 × 43
  - `clean.csv`: 225 × 25
  - `processed.csv`: 225 × 163

## Cấu trúc repo
| Thư mục / file | Đầu vào → Đầu ra | Nội dung | Người phụ trách |
| :---- | :---- | :---- | :---- |
| `01_Data_Cleaning/01_cleaning.ipynb` | `survey_raw.csv` (225 × 43, chỉ lưu nội bộ) → [`clean.csv`](01_Data_Cleaning/clean.csv) (225 × 25), [`cleaning_log.md`](01_Data_Cleaning/cleaning_log.md) | Bỏ 14 cột định danh / tự luận, gộp 4 cặp câu hỏi HS/PH, xử lý ô trống | Biện Hà Uyên |
| `02_Feature_Engineering/02_feature_engineering.ipynb` | `../01_Data_Cleaning/clean.csv` (225 × 25) → [`processed.csv`](02_Feature_Engineering/processed.csv) (225 × 163), [`feature_dictionary.csv`](02_Feature_Engineering/feature_dictionary.csv), [`feature_groups.json`](02_Feature_Engineering/feature_groups.json) | Câu nhiều lựa chọn tách thành các cột 0/1; `Y` mã hóa các khoảng giá gói 3 tháng theo thứ tự 0-6; từ điển biến và danh sách biến cho từng mô hình | Phạm Minh Châu |
| `02_Feature_Engineering/03_eda_hocsinh.ipynb` | `processed.csv`, `feature_dictionary.csv` → `eda_hocsinh.csv`, `eda_crosstab.csv`, `eda_correlation_*.csv`, [`eda_insights.md`](02_Feature_Engineering/eda_insights.md) | Tần suất nhóm HS/SV, crosstab HS vs PH, tương quan Pearson/Spearman | Phạm Minh Châu |
| `03_EDA_PhuHuynh/01b_eda_phuhuynh
