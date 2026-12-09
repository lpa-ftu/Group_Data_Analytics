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
| `01_Data_Cleaning/01_cleaning.ipynb` | `survey_raw.csv` (225 × 43, lưu nội bộ) → [`clean.csv`](01_Data_Cleaning/clean.csv) (225 × 25), [`cleaning_log.md`](01_Data_Cleaning/cleaning_log.md) | Bỏ 14 cột định danh / tự luận, gộp 4 cặp câu hỏi HS/PH, xử lý ô trống | Biện Hà Uyên |
| `02_Feature_Engineering/02_feature_engineering.ipynb` | `../01_Data_Cleaning/clean.csv` (225 × 25) → [`processed.csv`](02_Feature_Engineering/processed.csv) (225 × 163), [`feature_dictionary.csv`](02_Feature_Engineering/feature_dictionary.csv), [`feature_groups.json`](02_Feature_Engineering/feature_groups.json) | Câu nhiều lựa chọn tách thành các cột 0/1; `Y` mã hóa các khoảng giá gói 3 tháng theo thứ tự 0-6; từ điển biến và danh sách biến cho từng mô hình | Phạm Minh Châu |
| `02_Feature_Engineering/03_eda_hocsinh.ipynb` | `processed.csv`, `feature_dictionary.csv` → `eda_hocsinh.csv`, `eda_crosstab.csv`, `eda_correlation_*.csv`, [`eda_insights.md`](02_Feature_Engineering/eda_insights.md) | Tần suất nhóm HS/SV, crosstab HS vs PH, tương quan Pearson/Spearman | Phạm Minh Châu |
| `03_EDA_PhuHuynh/01b_eda_phuhuynh.ipynb` | `../02_Feature_Engineering/processed.csv`, `feature_dictionary.csv` → bảng & biểu đồ nhóm PH | EDA riêng 42 phụ huynh: mức lo lắng, người quyết định, chi phí học thêm/tháng | Biện Hà Uyên |
| `04_Model/04_model.ipynb` | `processed.csv`, `feature_groups.json` → R², MSE, `model_predictions.csv` | Trả lời câu hỏi 3. **Model A** chỉ dùng 11 biến nền (vai trò HS/PH, khối lớp, loại trường, môi trường ĐH mong muốn). **Model B** dùng đúng 11 biến đó và thêm mức giá người trả lời chấp nhận cho một buổi mentor 1-1. Hai mô hình dùng cùng tập train/test 80/20 | Lương Phương Anh |
| `05_Visualization/05_viz.ipynb` | `processed.csv`, `model_predictions.csv` → biểu đồ PNG | Heatmap tương quan, bar chart HS vs PH, residual plot Model A vs B | Ngô Minh Nhi |
| `06_Slides/` | - | Slide pitching (.pptx / .pdf) | Ngô Minh Nhi |
| `Master_Pipeline.ipynb` | `survey_raw.csv` (nội bộ) hoặc `clean.csv` → toàn bộ output ở trên | *(Đang hoàn thiện.)* Gộp các bước theo thứ tự: làm sạch (01) → mã hóa (02) → EDA HS/SV và PH (03, 01b) → mô hình A/B (04) → biểu đồ (05) | Biện Hà Uyên |

## Quy trình xử lý (Data Pipeline)
1. **Đọc dữ liệu** (Lecture 5): `pd.read_csv()`
2. **Làm sạch & lọc dữ liệu cá nhân** (Lecture 6): bỏ 14 cột định danh / tự luận, gộp 4 cặp câu hỏi HS-PH, `fillna()`
3. **Mã hóa biến** (Lecture 6): mã hóa thứ bậc cho `Y` và giá buổi 1-1, `get_dummies()` cho câu một lựa chọn, tách đáp án cho câu nhiều lựa chọn
4. **Khai phá dữ liệu** (Lecture 7): `value_counts`, `pd.crosstab()`, tương quan Pearson/Spearman
5. **Mô hình & trực quan hóa** (Lecture 8-9): `train_test_split` 80/20, `LinearRegression`, R² và MSE, biểu đồ bằng Matplotlib/Seaborn

## Cách chạy
Mở notebook bằng Jupyter hoặc Google Colab và **giữ nguyên cấu trúc thư mục**, vì các notebook đọc file của bước trước qua đường dẫn `../<thư mục>/`. Thứ tự chạy theo notebook:

`01_cleaning` → `02_feature_engineering` → `03_eda_hocsinh` và `01b_eda_phuhuynh` → `04_model` → `05_viz`

Thư viện cần có: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`.

Repo không chứa dữ liệu thô. Vì vậy người ngoài nhóm bắt đầu từ `02_feature_engineering`, dùng file `01_Data_Cleaning/clean.csv` có sẵn trên repo.

## Đạo đức dữ liệu

- **Thu thập:** Người trả lời có thể bỏ qua câu hỏi để lại thông tin liên hệ.
- **Làm sạch:** Trước khi phân tích, nhóm loại 14 cột, gồm các trường như thông tin liên hệ, tên trường, câu trả lời mở và thành tích. Chi tiết xem trong [Cleaning Log](01_Data_Cleaning/cleaning_log.md).
- **Lưu trữ và báo cáo:** Nhóm lưu dữ liệu thô nội bộ. Slide trình bày kết quả ở dạng tổng hợp, như số lượng và tỷ lệ phản hồi theo nhóm.

**Giới hạn nghiên cứu:** Khảo sát dùng mẫu thuận tiện nên kết quả chỉ mô tả nhóm đã tham gia. Mức sẵn sàng chi trả được ghi nhận từ câu trả lời tự khai.

## Thành viên nhóm
- Lương Phương Anh
- Ngô Minh Nhi
- Phạm Minh Châu
- Biện Hà Uyên
