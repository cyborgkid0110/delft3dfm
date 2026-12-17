# HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN — CÁC DỰ ÁN DỰ BÁO NGẬP ĐÔ THỊ BẰNG AI

*Trích từ 9 tài liệu trong `docs/`. Locator `{Sxx: p.N, §...}` dùng số trang PDF. Mục 3 là phần tổng hợp/suy luận của người phân tích, tách riêng khỏi nội dung tài liệu.*

## 1. Các hạn chế được tài liệu nêu ra

### 1.1 Aachen — ISRV (S01)
- Chất lượng dự báo phụ thuộc mạnh vào chất lượng và độ kịp thời của dữ liệu mưa {S01: p.47, §2.2}.
- Với mưa lớn cục bộ, quy mô nhỏ, việc kiểm định trên toàn vùng chỉ làm được hạn chế vì thiếu dữ liệu quan trắc hoặc chỉ có quan trắc cục bộ {S01: p.47, §2.2}.
- Mô hình dự báo chỉ được huấn luyện cho kịch bản mưa 1 giờ, nên bị hạn chế khi dự báo sự kiện dài hơn hoặc phức tạp hơn {S01: p.47, §2.2}.
- Không mô hình hóa tường minh mạng cống nên khó tính đúng lượng nước bị giảm (thoát đi), dẫn tới bất định trong kết quả dự báo {S01: p.47, §2.2}.
- Nowcast mưa chỉ có kỹ năng hữu ích 15–40 phút (ở 100 m) đến 25–60 phút (ở 5 km); thời gian cảnh báo hiệu quả khoảng 30 phút {S01: p.24–25, §2.1.3 a)}.
- Dữ liệu giao thông trong mưa lớn không đủ, do lỗi cảm biến hoặc quá ít sự kiện; điều này ảnh hưởng tiêu cực tới việc hiệu chỉnh mô hình và chiến lược điều hướng giao thông {S01: p.47–48, §2.2}.
- Hệ thống phản hồi giao thông vẫn ở giai đoạn nguyên mẫu, chưa phù hợp dùng thực tế {S01: p.20, §2.1.1 AP4}.
- Chưa tìm được giải pháp tự động hóa hoàn toàn vòng phản hồi tới điều khiển đèn tín hiệu {S01: p.31, §2.1.3 d)}.
- Thành phố Aachen chưa đánh giá xong bộ khuyến nghị vì thiếu nhân lực {S01: p.31, §2.1.3 d)}.

### 1.2 Dorsten — PuwaSTAR (S04, S05, S06)
- Sai số lớn hơn rõ rệt ở pha lũ rút. Nguyên nhân: giá trị tích lũy tiếp tục tăng trong khi lưu lượng giảm, đòi hỏi mẫu học phức tạp {S06: p.20, §4.2.2}.
  - Tài liệu nhận định sai số ở pha này ít quan trọng với chính quyền vì các biện pháp đã được triển khai {S06: p.20}.
- Sự kiện cực đoan ít xuất hiện trong dữ liệu, làm giảm chất lượng dự báo cho các khu ít khi bị ngập {S06: p.20, §4.2.2}.
- Mô hình chính xác nhưng gắn với một lưu vực, không áp dụng được cho lưu vực khác {S06: p.24, §5}.
  - Mỗi lưu vực mới cần mô hình thủy lực mới và mô phỏng riêng {S06: p.24, §5}.
  - Mỗi vùng mới cần mô hình mưa–dòng chảy riêng và mô-đun KNN được huấn luyện riêng {S04: p.10, §3.3}.
- Cần dữ liệu đủ nhiều và đủ chất lượng; số sự kiện cần rất lớn, tùy theo độ dài sự kiện và số kịch bản sự cố {S06: p.24, §5}.
- Dự báo chỉ được kích hoạt khi lưu lượng vượt ngưỡng tối thiểu dùng khi huấn luyện, để dự báo ban đầu nằm trong phạm vi dữ liệu huấn luyện {S06: p.22, §4.3}.
- Mở rộng sang các dạng sự cố khác (vỡ đê, hồ điều hòa) còn là câu hỏi nghiên cứu và cần điều chỉnh cho từng dạng {S06: p.24–25, §5}.
- Hệ thống mới chạy thử nghiệm (Testbetrieb) để đánh giá thêm {S05: p.3, §3}.

### 1.3 Gelsenkirchen — KIWaSuS / GE-warnt (S07)
- Hệ thống chỉ xây dựng cho một phần thành phố {S07: p.24, §5}.
- Chỉ lực lượng cứu hỏa trực tiếp tham gia phòng chống lũ quét. Mục tiêu ban đầu là các phòng ban khác của thành phố chủ động phản ứng theo dự báo, nhưng không thực hiện được {S07: p.18, §3.3.1.3}.
- Rào cản hành chính khi đóng đường phòng ngừa: giấy phép, hậu cần, nhân lực, vật tư, giờ làm việc, không có trực ca {S07: p.18, §3.3.1.3}.
- Thời gian cảnh báo khoảng 60 phút quá ngắn cho biện pháp phòng ngừa; sơ tán cần ít nhất 6 giờ {S07: p.18, §3.3.1.3}.
- Cứu hỏa chỉ phản ứng theo cuộc gọi khẩn cấp, không thực hiện biện pháp phòng ngừa {S07: p.19, §3.3.1.3}.
- Tích hợp với điều khiển đèn giao thông mới chỉ được thảo luận, chưa thử nghiệm {S07: p.18, §3.3.1.3}.
- Kinh phí xây dựng, duy trì cảm biến và hỗ trợ CNTT phải được thành phố giải quyết trước; tiểu dự án chưa xem xét {S07: p.24, §5}.
- Chưa kết luận được có nên gộp kịch bản cảnh báo mưa lớn với kế hoạch ứng phó lũ sông hay không {S07: p.26, §5}.
- Hiển thị chất lượng mô hình và lưu trữ "dự báo so với thực tế" chỉ là tính năng tương lai {S07: p.16, §3.3.1.2}.

### 1.4 Bangkok, Brisbane, Hong Kong (S02, S03, S08, S09)
Ba tài liệu này không nêu hạn chế của chính hệ thống AI. Chúng chỉ nêu hạn chế của cách làm truyền thống mà AI được đưa vào để khắc phục.
- **Bangkok:** mưa nhiệt đới cường độ cao và rất cục bộ; ứng phó vận hành mang tính bị động {S02: p.4}. ML được dùng "để khắc phục giới hạn của mô hình thủy lực" {S02: p.5}.
- **Brisbane:** "biết sẽ ngập nhưng không ứng phó hiệu quả nếu không biết ở ĐÂU" — thiếu dữ liệu tác động cục bộ {S03: p.3}. Riêng mạng cảm biến không cung cấp được nhận thức tình huống toàn thành phố (trích lời khách hàng) {S03: p.38}.
- **Hong Kong:**
  - M³ được phát triển để vượt qua giới hạn thời gian tính toán dài của mô hình thủy lực truyền thống {S08: p.2}.
  - Smart Flood Forecast and Alert System mới dự kiến thử nghiệm giữa 2026 {S08: p.2}.
  - Câu hỏi trong S09 hỏi cách đánh giá hiệu quả, nhưng câu trả lời không nêu phương pháp đánh giá {S09: p.1–2}.

## 2. Các hướng phát triển được tài liệu đề xuất

### 2.1 Aachen (S01)
- Mở rộng chân trời dự báo vượt ngoài các kịch bản đã huấn luyện và xử lý bất định dự báo ngắn hạn {S01: p.48, §2.2}.
- Tăng cường thu thập dữ liệu để bao phủ nhiều loại sự kiện và tình huống giao thông hơn; vận hành cảm biến ổn định lâu dài {S01: p.48, §2.2}.
- Tăng khả năng thích ứng động của hệ thống khi vận hành; chuyển giao sang các đô thị khác {S01: p.48, §2.2}.
- Dùng synRainGAN/floodGAN làm nền cho các dự án tiếp theo: mở rộng RNN/LSTM cho động lực thời gian của ngập, ghép với mô hình mạng cống {S01: p.49, §2.5}.
- Đề xuất mới đang chuẩn bị: cảnh báo mạng cống dựa trên AI, quy hoạch sơ tán đa phương thức; dự án tiếp nối Inno_MAUS, PROWAVE {S01: p.50, §2.5}.
- Thương mại hóa qua FloodWaive (AI-FloodCast), đang xây dựng hợp tác {S01: p.50, §2.5}.
- Ứng dụng cơ chế tích hợp mô hình cho các sản phẩm AI khác của KISTERS {S01: p.51, §2.5}:
  - dự báo lưu lượng;
  - xác định nước ngoại lai;
  - dự báo mức đầy cống thoát nước mưa;
  - mái xanh–lam;
  - vận hành hồ chứa thủy điện.
- Mục tiêu nền tảng: kết hợp dữ liệu thời tiết công khai, cảm biến riêng, mô hình vật lý, mô hình AI và điều khiển giao thông thích ứng trên một nền tảng mô-đun {S01: p.51, §2.6}.

### 2.2 Dorsten (S04, S06)
- Nghiên cứu cách tiếp cận chuyển giao (transfer) hoặc tổng quát hóa (generalisation) để mô hình chuyển sang lưu vực khác hiệu quả {S06: p.24, §5}.
  - LV và FWU dự kiến phát triển một KNN tổng quát hóa dễ chuyển giao {S04: p.10–11, §3.3}.
- Mở rộng sang các dạng sự cố khác: vỡ đê, hồ điều hòa {S06: p.24–25, §5}.
- Áp dụng cách tiếp cận AI tương tự cho dự báo ngập dọc sông Emscher qua Delft-FEWS (đang thực hiện) {S04: p.11, §3.3}.
- Tích hợp dữ liệu vận hành của các trạm bơm EGLV khác, mở rộng sang các vùng polder khác {S04: p.11, §3.3}.
- Chuyển từ dự báo tĩnh (bản đồ nguy cơ mưa lớn) sang bản đồ ngập động theo sự kiện, phục vụ điều phối ứng phó {S04: p.10, §3.3}.

### 2.3 Gelsenkirchen (S07)
- Mở rộng mô hình dự báo ra toàn thành phố và mở rộng mạng cảm biến {S07: p.24, §5}.
- Gắn với cấu trúc sẵn có: cảnh báo lũ, đô thị kết nối, cảm biến môi trường, Geoportal, lập kế hoạch cứu hỏa {S07: p.24, §5}.
- Tháo gỡ rào cản pháp lý và tổ chức; xác định trách nhiệm, tốt nhất ở cấp bang; bổ sung nhân lực, vật tư, hậu cần, mô hình dữ liệu, ứng dụng CNTT {S07: p.24, §5}.
- Cảnh báo người tham gia giao thông qua bảng thông tin; thêm bảng tại hầm chui {S07: p.24–25, §5}.
- Tích hợp dự báo vào hệ thống điều khiển giao thông thành phố {S07: p.25, §5}.
- Lắp đo mực nước cố định tại hầm chui trong khu nghiên cứu {S07: p.25, §5}.
- Dùng cảm biến mưa của mạng cảm biến môi trường/khí hậu thành phố; tích hợp cảm biến giá rẻ và quản lý chất lượng dữ liệu bằng AI vào mạng này {S07: p.25, §5}.
- Ngừng công việc trong cống khi có cảnh báo cấp 1 để bảo vệ công nhân {S07: p.25, §5}.
- Cảnh báo người dân qua đài địa phương, mạng xã hội, ứng dụng GE-meldet {S07: p.25, §5}.
- Tiếp tục thảo luận việc liên kết với kế hoạch ứng phó lũ sông trong "Fachaustausch Hochwasser" {S07: p.26, §5}.

### 2.4 Hong Kong (S08)
- Hợp tác với cảnh sát để mở rộng phạm vi giám sát bằng AI qua hơn 300 camera "SmartView" {S08: p.2}.
- Phát triển Smart Flood Forecast and Alert System để tăng cường khả năng dự báo và cảnh báo; thử nghiệm tại 3 điểm giữa 2026 {S08: p.2}.

## 3. Tổng hợp của người phân tích (không phải nội dung tài liệu)
Các điểm dưới đây là suy luận từ mục 1–2 và từ bảng tổng hợp (`draft_clean.md`).

- **Hạn chế chung:**
  - Hai dự án có kiến trúc rõ (Aachen, Dorsten) đều phụ thuộc dữ liệu mô phỏng thủy lực và gắn với một khu vực.
  - Kiểm định trên ngập quan trắc thực còn định tính hoặc chưa có.
  - Thời gian cảnh báo của ngập do mưa bị giới hạn bởi dự báo mưa (30–60 phút).
- **Hướng phát triển chung:**
  - Ghép mạng cống 1D vào mô hình.
  - Mô hình tổng quát hóa/chuyển giao giữa các lưu vực.
  - Mô hình hóa động lực thời gian (RNN/LSTM).
  - Mở rộng dữ liệu sự kiện cực đoan.
  - Kết hợp giám sát thời gian thực (cảm biến, camera, mạng xã hội) với dự báo.
  - Tháo gỡ khâu tổ chức để dự báo chuyển thành hành động.
