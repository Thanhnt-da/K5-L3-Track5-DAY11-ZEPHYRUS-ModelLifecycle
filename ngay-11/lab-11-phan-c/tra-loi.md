# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4 (chênh +0.214).
- Độ chính xác ước lượng và thật của tháng đó: ước lượng 0.780, thật 0.566. CBPE báo yên trong khi mô hình sai nhiều nhất.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: giả định không có trôi khái niệm và dữ liệu mới không rơi vào vùng chưa thấy. TD-03 (T4) đổi sang bộ đề B nên điểm bài kiểm tra đổi phân phối (PSI 1.29) và quan hệ giữa điểm và kết quả không còn như ở T1, nơi hiệu chỉnh xác suất.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: Không. T6 ước lượng 0.698, thật 0.664, chênh +0.034, nhỏ hơn T5 (+0.071). CBPE dựa trên xác suất của mô hình, mà xác suất không đổi khi ngưỡng bị nâng từ 0.50 lên 0.58, nên chỉ vết kiểm toán (ngưỡng đã dùng so với ngưỡng đã duyệt ở TD-01) mới thấy.

## 2 · Conformal

- q̂: 0.677 (file ghi 0.6767).
- Tháng độ phủ thấp nhất và độ phủ: T4, độ phủ 0.741.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: nữ, 0.848 so với nam 0.911 ở T1; ở T4 nữ 0.657, nam 0.754.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: bảo đảm chỉ đúng khi dữ liệu mới hoán đổi được với dữ liệu hiệu chuẩn T1. Ở T4 bộ đề đổi (TD-03, PSI 1.29) nên điều kiện đó bị vi phạm; ngoài ra 90% là trung bình chung, không phải cho từng nhóm nên nữ luôn thấp hơn.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: số ca tập hai nhãn (chuyển người xét): 379 ở T1, 366 ở T6 nhưng chỉ 257 ở T4. Mô hình tự tin hơn đúng lúc nó sai nhiều hơn, nên cần đọc cùng PSI chứ không đứng một mình.

## 3 · Ký số

- Tháng bị từ chối chạy: T6 (ngưỡng trong nhật ký 0.58, khác ngưỡng đã ký 0.50).
- Số quyết định bị lật: 84.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: đổi `0.50` thành `0.58` trong `ket-qua/chu-ky-van-hanh.json` làm chữ ký trên tuyên bố thành SAI; ngưỡng đã ký thành 0.58 nên T1 đến T5 (ngưỡng 0.50) đều bị từ chối chạy, và hệ thống không nạp cấu hình. Đã khôi phục file và chạy lại, chữ ký trở lại HỢP LỆ.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: HMAC dùng một khóa bí mật chung nên ai giữ khóa cũng ký giả được. Sigstore dùng chứng thư ngắn hạn gắn với danh tính người ký và ghi vào nhật ký minh bạch Rekor, nên có thể kiểm công khai ai ký và khi nào mà không chia sẻ khóa.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: ký cấu hình (ngưỡng, hash mô hình) khi qua cổng G4 và kiểm chữ ký mỗi lần chạy, do Trưởng phòng Rủi ro AI giữ; hằng tháng chạy CBPE và conformal bên cạnh PSI, tỷ lệ khớp, DI. Giới hạn: ký số chỉ bảo đảm cấu hình đúng bản đã duyệt (chặn T6, 84 quyết định) chứ không nói bản đó tốt hay công bằng; CBPE im lặng khi có trôi khái niệm (T4: ước lượng 0.780, thật 0.566) và không thấy đổi ngưỡng; conformal chỉ giữ 90% khi dữ liệu hoán đổi được (T4 độ phủ 0.741) và thấp hơn với nữ nên cần hiệu chuẩn riêng từng nhóm. Nhãn ở đây là quyết định cuối của nhân viên, không phải kết quả lái xe thật.
