# Bàn giao phần B – Châu

## 1. Các tệp kết quả

- `02_feature_engineering.ipynb`: đọc, mã hóa và kiểm tra dữ liệu.
- `processed.csv`: 225 dòng, 163 cột số; gồm biến mục tiêu Y và các cột có thể phục vụ EDA hoặc mô hình.
- `feature_dictionary.csv`: tên cột, cột nguồn, nhóm biến, ý nghĩa và cách mã hóa.
- `feature_groups.json`: danh sách nhóm biến để phần C lựa chọn.
- `03_eda_hocsinh.ipynb`: phân tích học sinh, so sánh học sinh và phụ huynh, tương quan.
- Các tệp `eda_*.csv` và `eda_insights.md`: số liệu và nhận xét để phần D làm biểu đồ.

Chạy notebook 02 trước, notebook 03 sau. Đặt `clean.csv` của A cạnh notebook 02 hoặc tại `../01_Data_Cleaning/clean.csv`. Cần Python, Pandas và Jupyter/Colab. Bản ZIP bàn giao không chứa dữ liệu đầu vào của A; dùng đúng bản clean.csv nhóm đã chốt. Các tệp kết quả của B được xuất vào thư mục làm việc hiện tại.

## 2. Phần C – Chọn dữ liệu cho hai mô hình

Theo hướng nhóm thống nhất ngày 09/12, dùng cùng một file `processed.csv`, cùng tập train/test (80/20) và cùng các biến nền. Model A chưa biết mức giá buổi 1-1; Model B đã biết mức giá mà người trả lời cân nhắc chi trả cho buổi này. Hai mô hình chỉ khác đúng một cột `gia_buoi_mentor`. Đây là thông tin khảo sát, không phải giá đã báo cho khách hoặc giao dịch thực tế.

Không đưa chi phí học thêm, câu hỏi riêng HS/PH, đánh giá sự cần thiết của chương trình, phản ứng khi ra mắt hoặc yếu tố do dự vào hai mô hình hiện tại. Các cột này vẫn được giữ để làm EDA và để nhóm có thể thay đổi quyết định về sau.

| Nhóm biến | Ý nghĩa |
|---|---|
| `baseline_X`, `model_A_X` (11 cột đề xuất) | Vai trò PH hay HS/SV, khối lớp, loại trường và môi trường đại học mong muốn. |
| `package1_X` (1 cột) | Mức giá người trả lời cân nhắc chi trả cho buổi mentoring 1-1, mã 0–5. |
| `model_B_X` (12 cột đề xuất) | Tập X của Model A và thêm `package1_X`. |
| `common_available`, `student_available`, `parent_available`, `cost_available` | Danh sách cột đầy đủ để tra cứu, làm EDA hoặc điều chỉnh sau khi nhóm thống nhất. Không phải danh sách X mặc định. |
| `cost_optional_X` | Giữ tên khóa cũ để tra cứu các nhóm chi phí đã mã hóa; không thêm vào X của hai mô hình hiện tại. |
| `target` | Y: mức sẵn sàng chi trả tối đa cho lộ trình 3 tháng, mã 0–6. |

Ví dụ lấy dữ liệu cho C:

```python
import pandas as pd
import json

df = pd.read_csv('processed.csv')
with open('feature_groups.json', encoding='utf-8') as f:
    groups = json.load(f)

y = df[groups['target']]
X_A = df[groups['model_A_X']]
X_B = df[groups['model_B_X']]
```

Nếu C đã viết code theo hướng cũ, cần bỏ phép cộng `cost_optional_X` vào X và sử dụng danh sách mới. Phanh có thể thay đổi danh sách biến nền, miễn là giữ đúng nguyên tắc trên, không cần mã hóa lại các cột đã có. Tập 11/12 cột là đề xuất để bắt đầu, không phải tập X tối ưu đã được chứng minh. Một cột `vai_tro__ph` phân biệt PH (1) với HS/SV (0). Lớp 10 là nhóm tham chiếu; sinh viên năm nhất chỉ có 4 mẫu nên hệ số riêng cần thận trọng. Với loại trường, nhóm tham chiếu gồm công lập, quốc tế và hỗn hợp (hai nhóm cuối rất ít mẫu). Không thay đổi nhãn gốc trong dữ liệu. Môi trường đại học là câu chọn nhiều phương án nên giữ các cột 0/1 tương ứng. Chỉ chọn X có thể thu thập tại thời điểm dự báo. Không cần thêm biến chỉ để đủ số lượng.

Chi phí học thêm chỉ hỏi 42 phụ huynh; 183 HS/SV không được hỏi, không có nghĩa là chi 0 đồng. Dùng các cột chi phí để phân tích riêng PH, không đưa vào hai mô hình hiện tại. Giữ cả cột nhóm chi phí và cờ không áp dụng để tra cứu khi cần.

Y là thang thứ bậc, không phải số tiền; MSE và R² được tính trên mã này. Hồi quy tuyến tính có thể dự báo ngoài 0–6. Hai mức Y cao nhất chỉ có một phản hồi mỗi mức. Hai mô hình chỉ đánh giá giá trị dự báo bổ sung của giá gói 1, không tự động chứng minh có hay không có rò rỉ dữ liệu. Dùng cùng các dòng train/test, tránh lựa chọn X bằng tương quan trên toàn mẫu rồi coi test là độc lập. Không đưa Y vào X. Với dữ liệu ít và nhóm hiếm, kết quả cần diễn giải thận trọng.

## 3. Phần D – Lấy bảng số liệu

- `eda_hocsinh.csv`: số người chọn và tỷ lệ (%) trong nhóm HS/SV theo câu hỏi.
- `eda_crosstab.csv`: cột `question`, `group`, `option`, `count`, `n_valid`, `pct`; dùng `pct` để so sánh các nhóm 183 HS/SV và 42 PH.
- `eda_correlation_pearson.csv`: ma trận tương quan để vẽ biểu đồ nhiệt; `eda_correlation_spearman.csv` là kết quả đối chiếu.
- `eda_insights.md`: nhận xét, hàm ý và giới hạn.

HS/SV là nhóm không phải phụ huynh; không phải tất cả 34 người chọn nhãn HS_SV1 đều đang học đại học. Bảng tỷ lệ giá buổi 1-1 được hiển thị thêm trong notebook 03, không thay đổi cấu trúc CSV bàn giao. Câu hỏi nhiều lựa chọn có tổng tỷ lệ có thể vượt 100%. Đánh giá sự cần thiết của chương trình không đồng nghĩa với ý định mua; mức sẵn sàng chi trả không đồng nghĩa với khả năng tài chính. Không suy rộng kết quả khảo sát thành giá tối ưu hoặc quan hệ nhân quả. Các biểu đồ và chỉ số đánh giá mô hình lấy từ C.

## 4. Luồng thực hiện

Đọc và kiểm tra dữ liệu → mã hóa có thứ tự → mã hóa phân loại 0/1 → nhận diện câu nhiều lựa chọn → kiểm tra câu hỏi riêng HS/PH → xuất dữ liệu → thống kê, so sánh theo tỷ lệ và tương quan → bàn giao.

Notebook dùng get_dummies() cho cả câu nhiều lựa chọn theo phân công. Bản cập nhật 09/12 chỉ thay danh sách X và hướng dẫn theo trao đổi nhóm; giữ nguyên cách mã hóa, processed.csv và các bảng EDA. Phần C cần dùng danh sách X mới nếu đã lấy theo hướng cũ. Cần tự chạy lại, đọc và hiểu từng phần trước khi nộp; xác nhận với giảng viên quy định sử dụng AI.
