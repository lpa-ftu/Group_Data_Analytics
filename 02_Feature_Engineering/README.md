# Tiền xử lý và khai phá dữ liệu khảo sát hướng nghiệp

Thư mục này thuộc dự án phân tích nhu cầu thị trường và dự báo mức sẵn sàng chi trả cho dịch vụ hướng nghiệp THPT. Hai notebook chuyển dữ liệu khảo sát đã làm sạch sang dạng số, phân tích đặc điểm người trả lời và chuẩn bị dữ liệu cho mô hình dự báo mức chi trả tối đa cho lộ trình hướng nghiệp 3 tháng.

## Dữ liệu và cấu trúc thư mục

Dữ liệu hiện tại gồm 225 phản hồi: 183 người thuộc nhóm học sinh/sinh viên (HS/SV) và 42 phụ huynh (PH). Nhóm HS/SV gộp hai nhãn vai trò `HS` và `HS_SV1`; cấp học thực tế được xác định từ cột `khoi`, không chỉ từ nhãn vai trò. Sau khi mã hóa, bảng dữ liệu có 225 dòng và 163 cột, bao gồm biến mục tiêu `Y`.

| Tệp | Nội dung |
|---|---|
| [`02_feature_engineering.ipynb`](02_feature_engineering.ipynb) | Mã hóa dữ liệu và kiểm tra kết quả. |
| [`03_eda_hocsinh.ipynb`](03_eda_hocsinh.ipynb) | Thống kê học sinh, so sánh HS/SV với PH và phân tích tương quan. |
| [`processed.csv`](processed.csv) | Dữ liệu dạng số dùng cho phân tích và mô hình hóa. |
| [`feature_dictionary.csv`](feature_dictionary.csv) | Từ điển biến: cột mã hóa, cột nguồn, nhóm, ý nghĩa và phương pháp mã hóa. |
| [`feature_groups.json`](feature_groups.json) | Danh sách biến theo chức năng và cấu hình đầu vào đề xuất cho hai mô hình. |
| [`eda_hocsinh.csv`](eda_hocsinh.csv) | Tần suất và tỷ lệ lựa chọn của nhóm HS/SV. |
| [`eda_crosstab.csv`](eda_crosstab.csv) | Bảng so sánh các câu hỏi chung theo nhóm. |
| [`eda_correlation_pearson.csv`](eda_correlation_pearson.csv), [`eda_correlation_spearman.csv`](eda_correlation_spearman.csv) | Ma trận tương quan Pearson và Spearman. |
| [`eda_insights.md`](eda_insights.md) | Kết quả phân tích chính, hàm ý và giới hạn. |

## Cách chạy

Yêu cầu: Python 3, Pandas và Jupyter Notebook. Có thể dùng Google Colab với các tệp được đặt theo cùng cấu trúc. Cài thư viện nếu môi trường chưa có:

```bash
pip install pandas notebook
```

1. Sử dụng `clean.csv` được tạo từ notebook làm sạch dữ liệu. Notebook mã hóa tìm tệp này tại `../01_Data_Cleaning/clean.csv` hoặc trong thư mục làm việc hiện tại.
2. Mở `02_feature_engineering.ipynb` trong thư mục này và chạy toàn bộ các ô theo thứ tự. Notebook tạo `processed.csv`, `feature_dictionary.csv` và `feature_groups.json`.
3. Chạy toàn bộ `03_eda_hocsinh.ipynb` để tạo bốn bảng CSV thống kê và tương quan. Các tệp kết quả được lưu trong thư mục làm việc hiện tại.

Dữ liệu khảo sát thô không được cung cấp trong thư mục này. Chỉ sử dụng dữ liệu được cấp quyền truy cập; không công khai phản hồi từng người khi chưa có quyền chia sẻ.

## Phương pháp xử lý

- Mã hóa thứ bậc (`map`) cho các câu trả lời có thứ tự; `Y` có mã 0–6 và mức giá cân nhắc cho buổi mentoring 1-1 có mã 0–5.
- Mã hóa phân loại bằng `get_dummies()`. Với câu nhiều lựa chọn, nhận diện nguyên văn phương án trước khi tách và gộp lại theo từng phản hồi để tránh nhầm dấu phẩy trong nội dung đáp án.
- Phân biệt câu hỏi không áp dụng và câu hỏi chưa trả lời. Các khoảng chi phí học thêm chồng lấn được gộp lại thành nhóm chi phí cao, không quy đổi thành số tiền cụ thể.
- Kiểm tra số dòng, cột, kiểu dữ liệu và tính hợp lệ của các mã trước khi xuất. Dữ liệu mã hóa giữ nguyên số phản hồi.
- Thống kê tần suất, tỷ lệ theo nhóm, bảng chéo và tương quan giữa các biến.

## Sử dụng dữ liệu cho mô hình

Hai cấu hình hồi quy đề xuất dùng chung thông tin nền: vai trò người trả lời, khối lớp, loại trường và môi trường đại học mong muốn. Mục tiêu là đánh giá việc bổ sung mức giá cân nhắc cho buổi 1-1 có cải thiện dự báo mức sẵn sàng chi trả cho lộ trình 3 tháng hay không.

| Cấu hình | Biến đầu vào |
|---|---|
| Model A – Chưa có thông tin giá buổi 1-1 | `model_A_X`: 11 cột nền đề xuất. |
| Model B – Có thông tin giá buổi 1-1 | `model_B_X`: 11 cột trên và `gia_buoi_mentor`. |

Cả hai cấu hình không sử dụng chi phí học thêm, câu hỏi riêng của HS/PH, đánh giá sự cần thiết của chương trình, phản ứng khi ra mắt và yếu tố do dự. Những biến này vẫn có trong bảng mã hóa để phục vụ phân tích mô tả. Các khóa `*_available` và `cost_optional_X` trong JSON là danh sách tra cứu, không phải tập X mặc định. `baseline_X` tương ứng với `model_A_X`.

Ví dụ đọc dữ liệu trong thư mục này:

```python
import json
import pandas as pd

df = pd.read_csv("processed.csv")
with open("feature_groups.json", encoding="utf-8") as f:
    groups = json.load(f)

y = df[groups["target"]]
X_A = df[groups["model_A_X"]]
X_B = df[groups["model_B_X"]]
```

Tập biến nền là cấu hình đề xuất, không phải kết quả tối ưu hóa. Khi so sánh hai mô hình, cần dùng cùng các dòng huấn luyện/kiểm tra (80/20), cùng phương pháp đánh giá và chỉ thay đổi thông tin giá buổi 1-1. Chỉ sử dụng thông tin có sẵn tại thời điểm dự báo; không chọn biến bằng tương quan trên toàn mẫu rồi coi tập kiểm tra là độc lập.

## Đọc kết quả và lưu ý

- `eda_hocsinh.csv` và `eda_crosstab.csv`: `count` là số người chọn, `n_valid` là số phản hồi hợp lệ của câu hỏi trong nhóm, `pct` là tỷ lệ phần trăm. Câu nhiều lựa chọn có thể có tổng tỷ lệ lớn hơn 100%. Hai nhóm không phải các cặp cha mẹ – con được ghép nối. Bảng giá buổi 1-1 còn được hiển thị trực tiếp trong notebook EDA.
- `feature_dictionary.csv`: mã 0 tạm thời của một số câu riêng cần đọc cùng các cột `__missing` và `__not_applicable`. Chi phí học thêm chỉ được hỏi 42 PH; 183 HS/SV không được hỏi, không có nghĩa là chi 0 đồng.
- `Y` là mã khoảng mức sẵn sàng chi trả tối đa, không phải số tiền theo VNĐ; khoảng giá không cách đều. Hồi quy tuyến tính có thể cho dự báo ngoài 0–6. R² và MSE được tính trên mã số này.
- Nhóm năm nhất chỉ có 4 phản hồi; nhóm trường quốc tế và hỗn hợp có ít mẫu. Trong cấu hình đề xuất, nhóm tham chiếu khối lớp là lớp 10; nhóm tham chiếu loại trường gồm công lập, quốc tế và hỗn hợp. Không diễn giải hệ số như quan hệ nhân quả.
- Dữ liệu phản ánh mức chi trả tự khai và đánh giá trong khảo sát, không chứng minh hành vi mua, giá bán tối ưu hoặc tính đại diện cho toàn thị trường. Tương quan Pearson và Spearman là phân tích mô tả; tương quan cao không tự chứng minh rò rỉ dữ liệu.

Xem [`eda_insights.md`](eda_insights.md) để biết các kết quả chính của mẫu hiện tại.
