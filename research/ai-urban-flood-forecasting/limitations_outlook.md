# HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN — CÁC DỰ ÁN DỰ BÁO NGẬP ĐÔ THỊ BẰNG AI

*Trích từ 9 tài liệu trong `docs/`. Locator `{Sxx: p.N, §...}` dùng số trang PDF. Đã kiểm chứng với bản gốc (xem `verification_lo_*.md`). Mục 3 là phần tổng hợp/suy luận của người phân tích, tách riêng khỏi nội dung tài liệu.*

## 1. Các hạn chế được tài liệu nêu ra

### 1.1 Aachen — ISRV (S01)
**Mô hình và dữ liệu dự báo**
- Chất lượng dự báo phụ thuộc mạnh vào chất lượng và độ kịp thời của dữ liệu mưa {S01: p.47, §2.2}.
- Với mưa lớn cục bộ, quy mô nhỏ, kiểm định trên toàn vùng chỉ làm được hạn chế vì thiếu quan trắc hoặc chỉ có quan trắc cục bộ {S01: p.47, §2.2}.
- Mô hình chỉ được huấn luyện cho kịch bản mưa 1 giờ, nên hạn chế khi dự báo sự kiện dài hơn hoặc phức tạp hơn {S01: p.47, §2.2}.
- Không mô hình hóa tường minh mạng cống nên khó tính đúng lượng nước thoát đi, gây bất định trong dự báo {S01: p.47, §2.2}.

**Dữ liệu và hệ thống giao thông**
- Dữ liệu giao thông trong mưa lớn không đủ (lỗi cảm biến, quá ít sự kiện), ảnh hưởng tiêu cực tới hiệu chỉnh mô hình và chiến lược điều hướng {S01: p.47–48, §2.2}.
- Hộp cảm biến giao thông gặp sự cố cấp điện nghiêm trọng (không có nguồn cố định tại cột đèn), dữ liệu thu rất rời rạc; nguyên nhân chưa rõ, nghi do phá hoại {S01: p.19, AP2; p.27, §2.1.3 b)}.
- Do chậm lắp đặt và phối hợp cảm biến 4traffic, dữ liệu không thể tích hợp và kiểm thử vận hành trong datasphere {S01: p.14, Table 1 AP4}.
- Phối hợp với TP Aachen bị chậm nên dữ liệu chưa tích hợp được vào hệ thống "Critical Event Management" hiện có {S01: p.15, Table 1 AP6}.
- Sự kiện 02.05.2024: hộp cảm biến tạm ngừng, phải bù bằng FCD; tỷ lệ FCD thấp (2–8%), không có số liệu tỷ lệ thâm nhập, nên chỉ có quan sát, không rút ra kết luận {S01: p.40–41, §2.1.3 e)}.
- Phân tích hành trình FCD không nhận diện được mẫu hành vi cụ thể {S01: p.41, §2.1.3 e)}.
- Hệ thống phản hồi giao thông vẫn ở giai đoạn nguyên mẫu, chưa phù hợp dùng thực tế {S01: p.20, §2.1.1 AP4}.
- Chưa tìm được giải pháp tốt để tự động hóa vòng phản hồi vào nền tảng Smart City {S01: p.31, §2.1.3 d)}.
- TP Aachen chưa đánh giá được bộ khuyến nghị do hạn chế năng lực ("Kapazitätsengpässe") {S01: p.31, §2.1.3 d)}.
- Đo khoảng cách tới mặt nước bằng siêu âm là thách thức kỹ thuật (đã được khắc phục) {S01: p.27–28, §2.1.3 b)}.

### 1.2 Dorsten — PuwaSTAR (S04, S05, S06)
**Độ chính xác mô hình AI**
- Ở pha lũ rút, đôi khi sai số lớn hơn rõ rệt (ví dụ kịch bản 5), do giá trị tích lũy tiếp tục tăng trong khi lưu lượng giảm; với phần lớn kịch bản, chất lượng ở pha này vẫn có ý nghĩa {S06: p.20, §4.2.2}.
  - Tài liệu nhận định sai số ở pha này ít quan trọng với chính quyền vì các biện pháp đã được triển khai {S06: p.20}.
- Sự kiện cực đoan ít xuất hiện trong dữ liệu, làm giảm chất lượng dự báo cho các khu ít khi bị ngập {S06: p.20, §4.2.2}.
- Sai số tập trung tại trạm bơm (điểm thấp nhất) và lòng sông: RMSE theo ô 0,20–0,25 m (một vùng nhỏ > 0,25 m ở kịch bản 3), trong khi phần lớn lưu vực < 0,05 m {S06: p.18, §4.2.2}.
- RMSE tăng nhẹ khi thời gian dự báo dài hơn (cực đại cục bộ ở 144–192 h); CSI ở bước đầu thấp hơn (0,93) {S06: p.18, §4.2.2}.

**Khả năng chuyển giao và dữ liệu**
- Mô hình chính xác nhưng gắn với một lưu vực, không áp dụng được cho lưu vực khác {S06: p.24, §5}.
  - Mỗi lưu vực mới cần mô hình thủy lực mới và mô phỏng riêng {S06: p.24, §5}.
  - Mỗi vùng mới cần mô hình mưa–dòng chảy riêng và mô-đun KNN huấn luyện riêng {S04: p.10, §3.3}.
- Cần dữ liệu đủ nhiều và đủ chất lượng; số sự kiện cần rất lớn, tùy độ dài sự kiện và số kịch bản sự cố {S06: p.24, §5}.
- Vùng mô hình bị thu hẹp về khu đô thị chính để giảm chi phí tính toán {S06: p.15, §4.2.1}.
- Mở rộng sang dạng sự cố khác (vỡ đê, hồ điều hòa) còn là câu hỏi nghiên cứu và cần điều chỉnh cho từng dạng {S06: p.24–25, §5}.

**Ràng buộc vận hành và kỹ thuật**
- Vì mô hình luôn được huấn luyện với sự kiện hoàn chỉnh, dự báo chỉ khởi tạo khi lưu lượng tích lũy vượt mức tối thiểu dùng cho cửa sổ dự báo đầu tiên khi huấn luyện {S06: p.22, §4.3}.
- Huấn luyện đòi hỏi năng lực tính toán cao, phải mua máy tính mới {S06: p.24, §5}.
- Yêu cầu phiên bản Python/thư viện của mô-đun KNN buộc phải tách adapter ra container Docker trên máy chủ Linux riêng {S04: p.7, §2.4}.

### 1.3 Gelsenkirchen — KIWaSuS / GE-warnt (S07)
**Phạm vi và kỹ thuật**
- Hệ thống chỉ xây dựng cho một phần thành phố {S07: p.24, §5}.
- Người dùng mong muốn thông tin dễ thấy về chất lượng mô hình và dự báo, nhưng demonstrator chưa có {S07: p.12, §3.2}.
- Dịch vụ WMS cho cứu hỏa và các bên quan tâm chỉ hiển thị thông tin thiết yếu nhất {S07: p.16, §3.3.1.2}.

**Tổ chức và ứng dụng**
- Thời gian cảnh báo khoảng 60 phút quá ngắn cho biện pháp phòng ngừa; sơ tán cần ít nhất 6 giờ {S07: p.18, §3.3.1.3}.
- Chỉ lực lượng cứu hỏa trực tiếp tham gia phòng chống lũ quét. Mục tiêu để các phòng ban khác chủ động phản ứng theo dự báo không thực hiện được; ví dụ phòng 60 (Untere Wasserbehörde) tham gia ứng phó lũ sông nhưng không tham gia lũ quét đô thị {S07: p.18, §3.3.1.3}.
- Cứu hỏa chỉ phản ứng theo cuộc gọi khẩn cấp, không thực hiện biện pháp phòng ngừa {S07: p.19, §3.3.1.3}.
- Rào cản khi đóng đường phòng ngừa: giấy phép, hậu cần, nhân lực, vật tư, giờ làm việc, không có trực ca {S07: p.18, §3.3.1.3}.
- Tích hợp với điều khiển đèn giao thông mới chỉ được thảo luận, chưa thử nghiệm; việc này đòi hỏi rà soát sâu quy trình điều tiết giao thông và phải thuê đơn vị bên ngoài {S07: p.18, §3.3.1.3}.
- Trung tâm điều phối cứu hỏa nhận quá nhiều tin báo, khó rà soát và nắm tổng quan; thông tin điểm ngập cần được báo trực tiếp qua điện thoại {S07: p.21, §3.3.2}.

**Kinh phí**
- Lắp đặt, bảo trì cảm biến phải do đội GELSENKANAL thực hiện; vì lý do tổ chức không giải ngân được kinh phí dự án cho phần này, và không dùng hết kinh phí {S07: p.22, §4.1}.
- Kinh phí xây dựng, duy trì cảm biến và hỗ trợ CNTT phải được thành phố giải quyết trước; tiểu dự án chưa xem xét {S07: p.24, §5}.
- Chưa kết luận được có nên gộp kịch bản cảnh báo mưa lớn với kế hoạch ứng phó lũ sông hay không {S07: p.26, §5}.

**Bối cảnh (hạn chế của cách làm truyền thống)**
- Dự báo mưa lớn không chính xác nên khó cảnh báo có mục tiêu; cảnh báo DWD phủ vùng rộng gây báo động giả; lập kế hoạch ứng phó chỉ dựa trên kịch bản tĩnh {S07: p.7, §2.1; p.10, §2.2}.

### 1.4 Bangkok, Brisbane, Hong Kong (S02, S03, S08, S09)
Bốn tài liệu (ba dự án) không mô tả cụ thể hạn chế của chính hệ thống AI. Chúng chủ yếu nêu hạn chế của cách làm truyền thống mà AI được đưa vào để khắc phục.
- **Bangkok:** mưa nhiệt đới cường độ cao và rất cục bộ; ứng phó vận hành mang tính bị động {S02: p.4}. ML được dùng "để khắc phục giới hạn của mô hình thủy lực" {S02: p.5}.
- **Brisbane:**
  - "Biết sẽ ngập nhưng không ứng phó hiệu quả nếu không biết ở ĐÂU" — thiếu dữ liệu tác động cục bộ {S03: p.3}.
  - Riêng mạng cảm biến không cung cấp được nhận thức tình huống toàn thành phố (trích lời khách hàng) {S03: p.38}.
  - Giao diện NowCast có dòng cảnh báo người dùng cần hiểu "một số hạn chế" của NowCast, nhưng tài liệu không nêu chi tiết {S03: p.15}.
- **Hong Kong:** M³ được phát triển để vượt qua giới hạn thời gian tính toán dài của mô hình thủy lực truyền thống {S08: p.2; S09: p.2}.

## 2. Các hướng phát triển được tài liệu đề xuất

### 2.1 Aachen (S01)
**Mô hình và dữ liệu**
- Mở rộng chân trời dự báo vượt ngoài các kịch bản đã huấn luyện và xử lý bất định dự báo ngắn hạn {S01: p.48, §2.2}.
- Tăng thu thập dữ liệu để bao phủ nhiều loại sự kiện và tình huống giao thông; vận hành cảm biến ổn định lâu dài {S01: p.48, §2.2}.
- Dùng synRainGAN/floodGAN làm nền cho dự án tiếp theo: mở rộng RNN/LSTM cho động lực thời gian của ngập, ghép với mô hình mạng cống {S01: p.49, §2.5}.

**Giao thông và ứng dụng**
- Mở rộng chiến lược quản lý giao thông để phản ứng động theo từng kịch bản mưa lớn {S01: p.48, §2.2}.
- Tăng khả năng thích ứng động khi vận hành; chuyển giao sang các đô thị khác {S01: p.48, §2.2}.
- Sản phẩm dữ liệu từ mô hình có thể dùng trong tương lai làm khuyến nghị chỉ thị cho máy tính trung tâm điều khiển đèn tín hiệu Aachen {S01: p.31, §2.1.3 d)}.

**Dự án tiếp nối và thương mại hóa**
- Đề xuất mới đang chuẩn bị: cảnh báo mạng cống dựa trên AI, quy hoạch sơ tán đa phương thức; dự án tiếp nối Inno_MAUS, PROWAVE {S01: p.50, §2.5}.
- Đang xây dựng hợp tác với FloodWaive để thương mại hóa mô hình dưới tên AI-FloodCast {S01: p.50, §2.5}.
- KISTERS dự kiến trong 6–12 tháng thu hút thêm hợp đồng nghiên cứu ứng dụng/tích hợp hệ thống để mở rộng datasphere {S01: p.49, §2.5}.
- 4traffic dự định triển khai hạ tầng cảm biến và nền tảng Smart City tại các đô thị khác {S01: p.49, §2.5}.
- SCHWIETERING-BUNG dùng bộ công cụ chiến lược–biện pháp để hỗ trợ thêm đô thị lập phương án điều hướng giao thông và truyền thông {S01: p.49–50, §2.5}.
- TP Aachen, StädteRegion Aachen và Wasserverband Eifel-Rur đã quan tâm tới dữ liệu thời tiết/ngập cục bộ {S01: p.50, §2.5}.

### 2.2 Dorsten (S04, S05, S06)
- Đánh giá thêm trong vận hành thử nghiệm tại Delft-FEWS của EGLV {S05: p.3, §3; S04: p.10, §3.3}.
  - Lợi ích kỳ vọng: chuyển từ dự báo tĩnh (bản đồ nguy cơ mưa lớn) sang bản đồ ngập động theo sự kiện, hỗ trợ điều phối ứng phó {S04: p.10, §3.3}.
- Nghiên cứu cách tiếp cận chuyển giao hoặc tổng quát hóa để mô hình áp dụng hiệu quả cho lưu vực khác {S06: p.24, §5}.
  - LV và FWU dự kiến phát triển một KNN tổng quát hóa, dễ chuyển giao {S04: p.10–11, §3.3}.
  - Nghiên cứu này là nền tảng để chuyển giao sang các vùng polder khác của EG/LV có cùng vấn đề {S04: p.10, §3.2}.
- Mở rộng sang các dạng sự cố khác: vỡ đê, hồ điều hòa {S06: p.24–25, §5}.
- Áp dụng cách tiếp cận AI tương tự cho dự báo ngập dọc sông Emscher qua Delft-FEWS (đang thực hiện) {S04: p.11, §3.3}.
- Tích hợp dữ liệu vận hành các trạm bơm EGLV khác, mở rộng sang các vùng polder khác {S04: p.11, §3.3}.
- Đưa phương pháp vào giảng dạy tại ĐH Siegen {S06: p.23, §4.4}.

### 2.3 Gelsenkirchen (S07)
**Mở rộng hệ thống**
- Mở rộng mô hình dự báo ra toàn thành phố và mở rộng mạng cảm biến {S07: p.24, §5}.
- Mở rộng giao diện chuyên gia với các chức năng: cấp cảnh báo dự báo, hố ga quá tải, mức sử dụng đường ống, tra cứu thuộc tính mạng lưới và dự báo ngập (độ sâu, thể tích), lưu trữ "dự báo so với thực tế", chất lượng mô hình dự báo, tìm theo số hố ga hoặc địa chỉ {S07: p.16, §3.3.1.2}.
- Tận dụng cấu trúc sẵn có hoặc gắn với các chủ đề song song: cảnh báo lũ, đô thị kết nối, cảm biến môi trường, Geoportal, lập kế hoạch tác chiến cứu hỏa {S07: p.24, §5}.
- Dùng cảm biến mưa của mạng cảm biến môi trường/khí hậu thành phố; tích hợp cảm biến giá rẻ và quản lý chất lượng dữ liệu bằng AI vào mạng này; về sau có thể đưa cả dữ liệu dự báo vào {S07: p.25, §5}.
- Tiếp tục hợp tác sau dự án với bộ phận cảm biến môi trường và "Vernetzte Stadt" (cảm biến, dashboard, quản lý chất lượng dữ liệu, nền tảng dữ liệu), có sự tham gia của cứu hỏa {S07: p.25, §5}.

**Giao thông và cảnh báo**
- Tích hợp dự báo vào hệ thống điều khiển giao thông thành phố; sau dự án tiếp tục bàn với phòng Giao thông về việc đưa dữ liệu đo mực nước hầm chui vào điều khiển {S07: p.25, §5}.
- Lắp đo mực nước cố định tại hầm chui trong khu nghiên cứu {S07: p.25, §5}.
- Cảnh báo người tham gia giao thông qua bảng thông tin; thêm bảng tại hầm chui {S07: p.24–25, §5}.
- Cảnh báo người dân qua đài địa phương, mạng xã hội, ứng dụng GE-meldet {S07: p.25, §5}.
- Ngừng công việc trong cống khi có cảnh báo cấp 1 để bảo vệ công nhân {S07: p.25, §5}.

**Tổ chức**
- Tháo gỡ rào cản pháp lý và tổ chức; xác định trách nhiệm, tốt nhất ở cấp bang; bổ sung nhân lực, vật tư, hậu cần, mô hình dữ liệu, ứng dụng CNTT {S07: p.24, §5}.
- Tiếp tục đàm phán gắn kết với các kế hoạch ứng phó hiện có {S07: p.23, §4.3.1}.
- AGG và thành phố dùng kết quả để ứng phó mưa lớn, kỳ vọng huy động nhân lực trực có mục tiêu hơn; không dự kiến khai thác thương mại {S07: p.23, §4.3.2}.
- AGG tiếp tục tham gia "Fachaustausch Hochwasser" của Emschergenossenschaft sau dự án; tiếp tục thảo luận việc liên kết với kế hoạch ứng phó lũ sông {S07: p.13, §3.3.1.1; p.26, §5}.

### 2.4 Hong Kong (S08, S09)
- Theo Ngân sách 2026-27 (dẫn trong câu hỏi của nghị sĩ), DSD sẽ nâng cấp hệ thống dự báo và cảnh báo ngập thông minh và phát triển mô hình AI ngôn ngữ–thị giác lớn phân tích ảnh camera đường phố {S08: p.1}.
- Phát triển Smart Flood Forecast and Alert System với South China University of Technology; thử nghiệm giữa 2026 tại 3 điểm (sông Lam Tsuen – Tai Po, Wan Chai, sông Tsui Ping – Kwun Tong); chi phí ước khoảng 1,3 triệu HK$, bao gồm vận hành 3 điểm năm 2026-27 {S08: p.2; S09: p.2}.
- DSD đã dành sẵn kinh phí cho cả hai hệ thống AI {S08: p.2}.

### 2.5 Bangkok, Brisbane (S02, S03)
- **Bangkok:** slide "Key outcomes" ghi kết quả thứ ba là "Opening opportunities" nhưng không giải thích {S02: p.16}.
- **Brisbane:** không nêu hướng phát triển cụ thể. Việc triển khai toàn bang Queensland (04/2025) là việc đã làm, không phải kế hoạch {S03: p.26}.

## 3. Tổng hợp của người phân tích (không phải nội dung tài liệu)
Các điểm dưới đây là suy luận từ mục 1–2 và từ bảng tổng hợp (`draft_clean.md`).

- **Hạn chế chung:**
  - Hai dự án có kiến trúc AI rõ (Aachen, Dorsten) đều phụ thuộc dữ liệu mô phỏng thủy lực và gắn với một khu vực.
  - Kiểm định trên ngập quan trắc thực còn định tính hoặc chưa có.
  - Thời gian cảnh báo ngập do mưa bị giới hạn bởi dự báo mưa: Aachen ≈ 30 phút (tài liệu trình bày như kết quả đánh giá FSS, không nêu là hạn chế) {S01: p.24–25}; Gelsenkirchen ≈ 60 phút {S07}.
  - Khâu tổ chức (trách nhiệm, nhân lực, thủ tục) cản trở việc chuyển dự báo thành hành động (Gelsenkirchen, Aachen).
  - Hong Kong: câu trả lời S09 không nêu phương pháp đánh giá hiệu quả, chỉ có con số "phần lớn vụ ngập được xử lý trong 1–2 giờ" năm 2025; 3 hệ thống được vận hành riêng rẽ {S09: p.1–2}.
- **Hướng phát triển chung:**
  - Ghép mạng cống 1D vào mô hình.
  - Mô hình tổng quát hóa/chuyển giao giữa các lưu vực và đô thị.
  - Mô hình hóa động lực thời gian (RNN/LSTM) và kéo dài chân trời dự báo.
  - Mở rộng dữ liệu sự kiện cực đoan và quan trắc thực để kiểm định.
  - Kết hợp giám sát thời gian thực (cảm biến, camera, mạng xã hội) với dự báo.
  - Tích hợp với điều khiển giao thông và kênh cảnh báo người dân.
  - Tháo gỡ khâu tổ chức để dự báo chuyển thành hành động.
