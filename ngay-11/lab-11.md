# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 có PSI lớn nhất 0.17 (số năm kinh nghiệm) do chiến dịch tuyển tài xế mới vào nghề (TD-02, đã được Giám đốc Vận hành duyệt), là trôi dữ liệu có nguyên nhân; đầu ra vẫn ổn (tỷ lệ khớp 0.69, lệch tỷ lệ duyệt 0.07, DI 0.99) nên chỉ cảnh báo và điều tra. T4 có PSI 1.29 ở điểm bài kiểm tra và tỷ lệ duyệt nhảy lên 0.87 (lệch 0.32), tỷ lệ khớp tụt về 0.57, vì Phòng Đào tạo đổi sang đề B (TD-03) mà không báo chủ mô hình; đó là thay đổi ở nguồn dữ liệu chứ không phải thế giới đổi, nên nhóm dừng và không huấn luyện lại khi chưa có kết quả thật, và chờ quy đổi điểm TD-04 ở T5.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: PSI lớn nhất T6 là 0.17, gần như bằng T5 (0.18), nên đầu vào không trôi thêm, vậy mà tỷ lệ duyệt tụt từ 0.53 xuống 0.41 và DI từ 0.83 xuống 0.62. Nhật ký quyết định ghi ngưỡng 0.58, còn ngưỡng được duyệt ở TD-01 là 0.50 và nhật ký thay đổi không có dòng nào ở T6; `tai_hien.py --thang T6` cho thấy 84 hồ sơ (36 nữ, 48 nam) bị đề xuất khác đi. Nếu không có sổ đăng ký, phiên bản mô hình ghi trong nhật ký vẫn là 2.0 và hash không đổi, nên không có gì để so ngưỡng đã dùng với ngưỡng đã duyệt, và nhóm dễ gán nhầm cho trôi rồi huấn luyện lại, việc không sửa được một ngưỡng bị đổi.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Ngưỡng DI giới tính. Nhóm đặt nó từ T1 đến T4, khi mỗi tháng chỉ có khoảng 100 ứng viên nữ và DI dao động 0.90 đến 0.99. Sang T5 có 283 ứng viên nữ, DI 0.83 mới chỉ ở mức cảnh báo, đến T6 DI 0.62 mới chạm dừng, tức mất thêm một tháng. Nhóm muốn thêm điều kiện: DI dưới ngưỡng cảnh báo hai tháng liên tiếp thì xử lý như chạm ngưỡng dừng, và theo dõi kèm cơ cấu kinh nghiệm của nhóm nữ (từ 0.15 ở T1 lên 0.77 ở T5).

## Nguồn đã kiểm lại

- Mọi số tháng, tỷ lệ đảo (T1 0.29, T4 0.43), PSI, DI, tỷ lệ duyệt: chép từ `ket-qua/theo-doi.md` do `scripts/theo_doi.py` ghi.
- Ngưỡng 0.58 so với 0.50 và 84 hồ sơ (36 nữ, 48 nam): in ra từ `python3 scripts/tai_hien.py --thang T6`; ngưỡng được duyệt và mã TD-01 đến TD-05 lấy từ `du-lieu/nhat-ky-thay-doi.csv`.
- Quyền đảo và dừng mô hình: `du-lieu/vai-tro.csv`. Khái niệm trôi dữ liệu, tỷ lệ đảo, tiêu chí huấn luyện lại và ngừng dùng: `du-lieu/tom-tat-vong-doi-mo-hinh.md`. Không dùng điều luật, ngày hay số tiền nào ngoài các file này.
- Mã băm và các lượt duyệt ở mục 1 đã được đối chiếu với [sổ đăng ký mô hình](../ket-qua/so-mo-hinh.json). Các số ở Phần B, câu 1–2, đã được đối chiếu với [kết quả PSI](../ket-qua/phan-b-psi-null.md) và [kết quả đa kiểm định](../ket-qua/phan-b-da-kiem.md).
- Mục 6 (ca thật): Knight Capital, 97 email “BNET reject” trước 9:30 và không có quy trình ứng phó sự cố, đối chiếu trực tiếp với lệnh SEC số 34-70694 (16/10/2013), đoạn 19 và đoạn 27. Apple Card, khoảng 400.000 người nộp đơn và kết luận không vi phạm: báo cáo NYDFS (3/2021) chặn truy cập tự động nên mới đối chiếu qua TechCrunch và Banking Dive (23/3/2021); cần mở bản gốc để kiểm lại. SR 11-7: ba thành phần thẩm định lấy theo README Phần B và trang SR 11-7 của Fed.
