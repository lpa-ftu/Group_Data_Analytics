# Bàn giao phần B – Châu

## 1. Các tệp kết quả

- `02_feature_engineering.ipynb`: đọc, mã hóa và kiểm tra dữ liệu.
- `processed.csv`: 225 dòng, 163 cột số; gồm biến mục tiêu Y và các cột có thể phục vụ EDA hoặc mô hình.
- `feature_dictionary.csv`: tên cột, cột nguồn, nhóm biến, ý nghĩa và cách mã hóa.
- `feature_groups.json`: danh sách nhóm biến để phần C lựa chọn.
- `03_eda_hocsinh.ipynb`: phân tích học sinh, so sánh học sinh và phụ huynh, tương quan.
- Các tệp `eda_*.csv` và `eda_insights.md`: số liệu và nhận xét để phần D làm biểu đồ.

Chạy notebook 02 trước, notebook 03 sau. Đặt `clean.csv` của A cạnh notebook 02 hoặc tại `../01_Data_Cleaning/clean.csv`. Cần Python, Pandas và Jupyter/Colab. Bản ZIP bàn giao không chứa dữ liệu đầu vào của A; dùng đúng bản clean.csv nhóm đã chốt. Các tệp kết quả của B được xuất vào thư mục làm việc hiện tại.

## 2. Phần C – Chọn dữ liệu cho mô hình

Dùng cùng một file `processed.csv`. Không lấy tất cả 162 cột còn lại làm X một cách tự động. Các danh sách dưới đây là gợi ý chọn biến, không phải kết quả chọn mô hình tối ưu. Theo phân công ban đầu, giữ nhóm chi phí học thêm trong cả hai mô hình; Phanh chốt chính xác nhóm biến khác nhau giữa hai phiên bản.

| Nhóm biến | Ý nghĩa |
|---|---|
| `baseline_X` (10 cột) | Vai trò, khối lớp, loại trường, đánh giá sự cần thiết của chương trình được đề xuất. |
| `package1_X` (1 cột) | Mức giá được người trả lời cho là hợp lý và có thể cân nhắc chi trả cho buổi mentoring 1-1. |
| `cost_optional_X` (3 cột) | Nhóm chi phí học thêm và phát triển kỹ năng của phụ huynh. Mặc định giữ trong cả hai mô hình theo phân công; tên khóa được giữ để tương thích với dữ liệu V2. |
| `common_available`, `student_available`, `parent_available`, `cost_available` | Các cột đã chuẩn bị thêm, để lựa chọn khi cần. |
| `target` | Y: mức sẵn sàng chi trả tối đa cho lộ trình 3 tháng, mã từ 0 đến 6. |

Ví dụ đọc dữ liệu và chọn X nếu Phanh chốt phương án chỉ thêm/bớt giá gói 1:

```python
import pandas as pd
import json

df = pd.read_csv('processed.csv')
with open('feature_groups.json', encoding='utf-8') as f:
    groups = json.load(f)

y = df['Y']
X_chung = groups['baseline_X'] + groups['cost_optional_X']
X_co_so = df[X_chung]
X_co_goi1 = df[X_chung + groups['package1_X']]
```

Nếu Phanh muốn so sánh đặc trưng nền với nhóm biến mở rộng (ví dụ thêm đánh giá sự cần thiết, yếu tố do dự), cần thống nhất lại danh sách X trước khi chạy. Giữ cùng các dòng train/test khi so sánh hai model. Chỉ thay đổi biến giá gói 1 nếu mục đích là đánh giá đóng góp của biến này. Model có giá gói 1 chỉ phù hợp khi đã biết thông tin đó lúc dự báo. Nếu muốn thử thêm nhiều tập biến, dùng dữ liệu huấn luyện để lựa chọn, giữ tập test để đánh giá cuối cùng.

Chi phí học thêm chỉ được hỏi ở 42 phụ huynh. Các khoảng chi phí cao chồng lấn được gộp lại, không quy đổi thành số tiền. 183 người thuộc nhóm HS/SV (gộp hai nhãn vai trò HS và HS_SV1) có cờ không áp dụng riêng; số 0 trong cột dummy không phải số tiền đã chi. Khi dùng nhóm `cost_optional_X`, giữ vai trò PH và lấy nhóm PH dưới 1 triệu làm nhóm tham chiếu. Không thêm cờ không áp dụng trùng với vai trò. Cân nhắc loại các cột toàn 0, tránh giữ đầy đủ dummy dư thừa khi chạy hồi quy có hệ số chặn. Một số nhóm trường có rất ít phản hồi.

Y là thang thứ bậc, không phải số tiền; MSE và R² được tính trên mã này. Hồi quy tuyến tính có thể cho giá trị ngoài 0–6. Hai mức Y cao nhất có một phản hồi mỗi mức, vì vậy cần diễn giải thận trọng. Không đưa Y vào X hoặc dùng tương quan toàn mẫu để chọn X rồi coi test là độc lập.

## 3. Phần D – Lấy bảng số liệu

- `eda_hocsinh.csv`: số người chọn và tỷ lệ (%) trong nhóm HS/SV theo câu hỏi.
- `eda_crosstab.csv`: cột `question`, `group`, `option`, `count`, `n_valid`, `pct`; dùng `pct` để so sánh các nhóm 183 HS/SV và 42 PH.
- `eda_correlation_pearson.csv`: ma trận tương quan để vẽ biểu đồ nhiệt; `eda_correlation_spearman.csv` là kết quả đối chiếu.
- `eda_insights.md`: nhận xét, hàm ý và giới hạn.

HS/SV là nhóm không phải phụ huynh; không phải tất cả 34 người chọn nhãn HS_SV1 đều đang học đại học. Bảng tỷ lệ giá buổi 1-1 được hiển thị thêm trong notebook 03, không thay đổi cấu trúc CSV bàn giao. Câu hỏi nhiều lựa chọn có tổng tỷ lệ có thể vượt 100%. Đánh giá sự cần thiết của chương trình không đồng nghĩa với ý định mua; mức sẵn sàng chi trả không đồng nghĩa với khả năng tài chính. Không suy rộng kết quả khảo sát thành giá tối ưu hoặc quan hệ nhân quả. Các biểu đồ và chỉ số đánh giá mô hình lấy từ C.

## 4. Luồng thực hiện

Đọc và kiểm tra dữ liệu → mã hóa có thứ tự → mã hóa phân loại 0/1 → nhận diện câu nhiều lựa chọn → kiểm tra câu hỏi riêng HS/PH → xuất dữ liệu → thống kê, so sánh theo tỷ lệ và tương quan → bàn giao.

Bản V3 dùng get_dummies() cho cả câu nhiều lựa chọn theo phân công. Hai notebook đã được chạy lại từ bản clean.csv đã chốt. Các tệp CSV/JSON tạo lại giống bản trước, do đó không cần thay đổi code C chỉ vì sửa notebook B. Cần tự chạy lại, đọc và hiểu từng phần trước khi nộp; xác nhận với giảng viên quy định sử dụng AI.
