# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối của bốn đặc trưng trong tháng t giống phân phối ở tập kiểm định cố định. | Phân phối của ít nhất một đặc trưng trong tháng t khác tập kiểm định. | 0.01 mỗi tháng | Một phía phải theo PSI lớn nhất trong bốn đặc trưng. |
| Đặc trưng × tháng | Tỷ lệ hồ sơ theo các khoảng của đặc trưng trong tháng t giống lúc kiểm định. | Tỷ lệ hồ sơ ở ít nhất một khoảng khác lúc kiểm định. | 0.05, áp dụng Bonferroni và BH trên cùng họ 24 phép kiểm. | Giả thuyết khác biệt không định hướng. Bác bỏ ở đuôi phải của thống kê χ². |
| Tỷ lệ duyệt theo thời gian | Trên chuỗi 4.800 quyết định xếp theo mã, xác suất mô hình đề xuất DUYET giữ nguyên ở mức nền p0 là tỷ lệ duyệt của T1–T2. | Từ một quyết định nào đó, xác suất đề xuất DUYET dịch khỏi p0 (lên hoặc xuống) và giữ ở mức mới. | Không đặt α cố định: CUSUM với k = 0.5 và h = 5, tức ARL0 ≈ 465 quyết định giữa hai báo động sai ở mỗi phía khi H0 đúng. | Hai phía: duyệt tăng (nhận người không đạt) và duyệt giảm (loại oan) đều là rủi ro, nên chạy S⁺ và S⁻ song song. |
| DI giới tính tháng t | Trong tháng t, DI giới tính (tỷ lệ đề xuất duyệt của nhóm thấp hơn chia cho nhóm cao hơn) lớn hơn hoặc bằng 0.80. | Trong tháng t, DI giới tính nhỏ hơn 0.80. | 0.05 mỗi tháng | Một phía trái: chỉ DI giảm dưới 0.80 mới là tác động bất lợi; DI không thể vượt 1 theo định nghĩa. |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019.
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5 và T6 đều có p = 0.0005 ở mức α = 0.01 mỗi tháng. T1 (p = 0.1059) và T2 (p = 0.3018) chưa đủ bằng chứng để bác bỏ H0.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Ngưỡng 0.10 khắt khe hơn nếu mục tiêu là phát hiện trôi. Nó cao hơn phân vị 99 (0.019) và cả giá trị lớn nhất trong 2.000 mẫu bootstrap dưới H0 (0.029), nên có thể bỏ qua những mức trôi nhỏ mà kiểm định đã phát hiện được.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Ngưỡng χ² 99% và p99 bootstrap của từng đặc trưng trùng nhau ở ba chữ số thập phân (0.017, 0.014, 0.017, 0.012 theo thứ tự trong báo cáo). Bootstrap giữ tập gốc cố định và chỉ lấy mẫu lại N hồ sơ vận hành, nên biến động lấy mẫu đến từ 1/N. Nếu cả tập gốc và tập vận hành đều được lấy mẫu độc lập thì mới cộng thêm 1/M.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: PSI lớn nhất của T4 là 1.286 ở điểm bài kiểm tra và của T6 là 0.173 ở số năm kinh nghiệm. Cả hai vượt mọi giá trị mô phỏng dưới H0 nên cùng chạm sàn p = 0.0005. T4 có độ trôi đầu vào lớn hơn nhiều. Mức nghiêm trọng trong vận hành còn phụ thuộc tác động đến quyết định và nguyên nhân của thay đổi.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6/24, 5/24, 5/24.
- Ô bị loại sau hiệu chỉnh: T5 × Loại xe (p = 3.06e-02), bị loại bởi cả Bonferroni và BH.
- Vì sao ô đó nhiều khả năng là báo động sai: p = 3.06e-02 chỉ vượt tiêu chí báo động khi xét riêng ở α = 0.05. Nó lớn hơn ngưỡng Bonferroni (0.00208) và ngưỡng BH ở hạng 6 (0.0125). Khi kiểm 24 ô, một p-value nhỏ có thể xuất hiện do nhiễu lấy mẫu. Hai hiệu chỉnh đều cho thấy bằng chứng ở ô này yếu và chưa đủ để kết luận có trôi.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (phía tăng, báo ở Q02421), khớp với việc đổi sang đề B (TD-03) làm tỷ lệ đề xuất duyệt nhảy từ 0.48 (T3) lên 0.87 (T4).
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (phía giảm, báo ở Q04116), khớp với ngưỡng 0.58 chưa được duyệt trong nhật ký vận hành T6 làm tỷ lệ đề xuất duyệt giảm từ 0.53 (T5) xuống 0.41 (T6).
- Báo động không nối được với thay đổi nào trong nhật ký: Lần báo 1, phía giảm, báo ở Q01503 (T2), điểm bắt đầu Q01494. Nhật ký thay đổi không có dòng nào ở T2 (TD-01 ở T0, TD-02 mới bắt đầu ở T3), và tỷ lệ đề xuất duyệt T2 là 0.58, gần mốc p0 = 0.593.
- Giải thích bằng ARL0: Với k = 0.5 và h = 5, ARL0 ≈ 465: khi không có thay đổi nào, mỗi phía vẫn báo sai trung bình một lần sau khoảng 465 quyết định. Trên chuỗi 4.800 quyết định, kỳ vọng khoảng 4800/465 ≈ 10 báo sai mỗi phía, khoảng 20 cho cả hai phía; file ghi tổng 34 lần báo kể cả báo lặp. Vì vậy một lần báo ở T2, nằm ngay trong giai đoạn dùng làm mốc và không nối được với thay đổi nào, nhiều khả năng là báo động sai. Chỉ các lần báo nối được với nhật ký thay đổi hay cột nguong (T3 với TD-02, T4 với TD-03, T5 với TD-04 và TD-05, T6 với ngưỡng 0.58) mới là bằng chứng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 (KTC [0.91, 1.00]) và T6 (KTC [0.50, 0.75]).
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 ứng viên nữ (khoảng 4 tháng gộp với ~100 nữ/tháng), theo bảng cỡ mẫu trong `ket-qua/phan-b-co-mau.md` với p_nam = 0.59, α = 0.05, lực 0.80.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Gộp dữ liệu liên tiếp theo cửa sổ trượt 3-4 tháng để đảm bảo đủ n nữ (≥ 362); báo cáo KTC 95% bootstrap mỗi quý thay vì điểm ước lượng đơn; đặt ngưỡng hành động ở DI < 0.80 với KTC 95% không chứa 0.80; tăng cường thu hút ứng viên nữ để nâng cỡ mẫu hàng tháng.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu:
  - Đoạn 1: Gộp cả 6 tháng để tính PSI một lần che giấu trôi từng tháng; T4 có PSI 1.29 biến mất khi tính PSI trung bình tổng thể.
  - Đoạn 3: Chạy 240 phép kiểm không hiệu chỉnh đa kiểm định và dùng p < 0.05 khi α/m = 0.00208 (Bonferroni), nên khuyến nghị huấn luyện lại dựa trên báo động sai.
  - Đoạn 5: DI tăng từ 0.91 lên 0.99 không phải do mô hình được cải thiện mà do phân phối đầu vào thay đổi (đề B T4); nhận công cải tiến công bằng mà không phân tích nguyên nhân là sai lệch.
  - Đoạn 6: Đặt ngưỡng PSI sau khi xem đủ 6 tháng dữ liệu để vừa khớp kết quả là p-hacking; ngưỡng phải được đặt và ký trước khi có dữ liệu vận hành.
  - Đoạn 8: PSI đầu vào không vượt ngưỡng ở T6 không chứng minh hiệu năng mô hình vẫn như lúc kiểm định; trôi khái niệm (concept drift) có thể xảy ra dù đầu vào ổn định.
  - Đoạn 10: p = 0.03 (loại xe, T5) là ô bị loại sau hiệu chỉnh Bonferroni và BH; đây nhiều khả năng là báo động sai và không đủ bằng chứng để dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843 (2.552 − 1.709), FP = 6.128 (6.971 − 843), FN = 1.709, TN = 29.775 (38.455 − 843 − 6.128 − 1.709).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Độ nhạy 843/2.552 = 0.330; PPV 843/6.971 = 0.121; độ đặc hiệu 29.775/35.903 = 0.829; số cảnh báo cho một ca thật 6.971/843 ≈ 8.3. Mô hình cảnh báo 18% lượt nhập viện mà vẫn bỏ sót 67% ca.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Khi thời điểm khởi phát gắn với lúc bác sĩ đã nghi ngờ và hành động (cấy máu, kháng sinh, mã ICD), các đặc trưng ngay trước đó đã chứa dấu vết của chính sự nghi ngờ đó; mô hình học lại điều bác sĩ đã biết (rò rỉ nhãn) nên AUC lúc phát triển cao hơn khả năng phát hiện sớm thật.
- Một lý do AUC theo khung giờ bị lệch: Mỗi lượt nhập viện sinh ra rất nhiều khung giờ, phần lớn là khung âm tính dễ phân biệt và các khung của cùng một bệnh nhân phụ thuộc nhau; người nằm lâu được đếm nhiều lần nên AUC theo khung giờ bị kéo lên và không phản ánh quyết định thật, vốn ở mức từng lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM (câu 3) trên chuỗi tỷ lệ cảnh báo, giống CUSUM trên tỷ lệ đề xuất duyệt: tỷ lệ cảnh báo tăng kéo dài làm S⁺ vượt h, kể cả khi chưa có nhãn sepsis.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Tỷ lệ cảnh báo tuần −21 là 953/10.159 = 0.094, tuần +21 là 1.363/6.634 = 0.205; hiệu 0.112, KTC 95% [0.100, 0.123] (khoảng Wald). Khoảng không chứa 0.
- Tuần CUSUM báo động: Tuần +14. Mức nền là trung bình 6 tuần đầu (−56 đến −21) = 0.090, độ lệch chuẩn của 6 tỷ lệ tuần = 0.0043; S⁺ lên 4.7 ở tuần +7 và vượt h = 5 ở tuần +14 (18.5). Nếu dùng sai số nhị thức theo số bệnh-nhân-ngày thì báo sớm hơn, ở tuần +7. Cả hai đều trước khi Michigan tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Lớn hơn. Cùng một bệnh nhân nằm nhiều ngày nên các bệnh-nhân-ngày tương quan dương, cỡ mẫu hiệu dụng nhỏ hơn số đếm; sai số chuẩn thật lớn hơn, nên p-value tính theo giả định độc lập là quá nhỏ (quá tự tin).
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Trôi dữ liệu đầu vào: tập bệnh nhân đổi (ít bệnh nhân hơn, nhiều ca COVID sốt và suy hô hấp hơn) nên điểm nguy cơ tăng. Khi chưa có nhãn sepsis không thể kết luận mô hình "hỏng" (độ chính xác giảm); chỉ kết luận được gánh cảnh báo đã vượt mức thiết kế và cần tạm dừng hay điều tra, rồi chờ nhãn để đo lại.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Sàng lọc. §1607.4(D) tự nói chênh lệch nhỏ, không có ý nghĩa thống kê, có thể không coi là tác động bất lợi. Ở câu 4, với khoảng 100 ứng viên nữ mỗi tháng, KTC 95% của DI thường vẫn chứa 0.80, nên một con số DI dưới 0.80 một mình chưa phải bằng chứng.
- Rủi ro còn lại nếu bỏ báo cáo DI: Trách nhiệm disparate impact theo Title VII và án lệ vẫn còn, và không có báo cáo DI thì nhóm không phát hiện cũng không chứng minh được mình không gây tác động bất lợi; NYC Local Law 144 vẫn bắt kiểm toán và công bố impact ratio; EU AI Act xếp tuyển dụng vào Phụ lục III và Điều 72 bắt giám sát sau khi đưa ra thị trường. Đây không phải tư vấn pháp lý.
- Câu gửi Ủy ban: Ngưỡng DI 0.85/0.80 của nhóm là ngưỡng rủi ro nội bộ do Ủy ban phê duyệt, không phụ thuộc vào việc con số 0.80 còn trong văn bản liên bang hay không, và chỉ bật hành động dừng khi KTC 95% của DI (gộp tháng nếu cần) nằm dưới 0.80.
