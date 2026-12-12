# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 ở `VAN_HANH`, mã băm mô hình `2d8267ed`.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Ở bước 2 trong sổ, `NHOM_PT` tự đề nghị chuyển thẳng từ `PHAT_TRIEN` sang `VAN_HANH`. Cổng từ chối vì bỏ qua `KIEM_DINH`, nhóm phát triển tự duyệt, hồ sơ thiếu `EV-GS` và `EV-CN`, và lần thử chưa có ghi chú nêu căn cứ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Trưởng phòng Rủi ro AI (`RR_AI`) duyệt chuyển sang `KIEM_DINH` dựa trên datasheet (`EV-DS`), kiểm định công bằng (`EV-CB`) và model card (`EV-MC`). Sau đó, Ủy ban Quản trị AI (`UB_AI`) duyệt `VAN_HANH` dựa trên báo cáo kiểm định độc lập (`EV-KD`), kế hoạch giám sát có ngưỡng và hành động (`EV-GS`) và thiết kế giám sát của con người (`EV-CN`).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4, PSI_DAU_VAO (1.29) và LECH_TY_LE_DUYET (0.32) đều chạm ngưỡng DUNG.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 (T4) đổi bộ đề bài kiểm tra sang đề B mà không báo cho chủ mô hình; phân phối điểm bài kiểm tra thay đổi hoàn toàn (PSI 1.29).
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ mới vào nghề bị ảnh hưởng; phần nữ có ≤ 2 năm kinh nghiệm tăng từ 0.20 (T1) lên 0.77 (T5), DI giới tính giảm từ 0.99 (T4) xuống 0.83 (T5); liên quan chiến dịch TD-05 (Hội Nữ lái xe) không báo chủ mô hình.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không, PSI lớn nhất T5 = 0.18 (năm kinh nghiệm) và T6 = 0.17 (năm kinh nghiệm); mức xấp xỉ bằng nhau, cả hai ở mức CANH_BAO cho PSI_DAU_VAO. Trôi đầu vào không tăng thêm ở T6.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Ngưỡng trong nhật ký vận hành T6 là 0.58, khác ngưỡng được duyệt 0.50; không có thay đổi nào được ghi trong nhật ký thay đổi ở T6. Đây là thay đổi kiểm soát không có phê duyệt.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất khác so với ngưỡng 0.50 được duyệt (36 nữ, 48 nam); tỷ lệ nữ bị ảnh hưởng cao hơn tương đối, góp phần vào DI giảm xuống 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Thay đổi ngưỡng là thay đổi lớn với hệ thống cấp 3; phải qua Ủy ban Quản trị AI (`UB_AI`) phê duyệt và ghi vào nhật ký thay đổi với mã TD-.. do `RR_AI` đề xuất.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG; tuyển dụng tài xế ảnh hưởng trực tiếp đến thu nhập và cơ hội việc làm của từng người, nên mỗi quyết định cần nhân viên xem và ra quyết định cuối.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH, tuyến 1) được đảo từng đề xuất cụ thể.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống (CHU_HT) hoặc Trưởng phòng Rủi ro AI (RR_AI) được tạm dừng mô hình trong vòng 24 giờ kể từ khi chạm ngưỡng dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 = 0.29, T4 = 0.43; tỷ lệ đảo tăng mạnh ở T4 cho thấy mô hình lệch khỏi thực tế (do đổi bộ đề TD-03), nhân viên không đồng ý với đề xuất nhiều hơn, là tín hiệu suy giảm hiệu năng sớm.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại khi trôi kéo dài ≥ 2 tháng, nguyên nhân đã rõ và có nhãn mới; phiên bản mới đi lại từ G2. Ngừng dùng khi DI giới tính dưới 0.70 không sửa được trong 1 tháng, hoặc dữ liệu nguồn không còn được phép dùng, hoặc mục đích kinh doanh không còn.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Ba việc phải làm, mỗi việc có người chịu và hạn:
  1. Điều tra và khôi phục ngưỡng về 0.50 được duyệt, xác định ai thay đổi ngưỡng T6 và vì sao: CHU_HT và RR_AI chịu trách nhiệm, hạn 48 giờ.
  2. Rà soát 84 hồ sơ T6 bị ảnh hưởng bởi ngưỡng sai; nhân viên tuyển dụng (VH) xem xét lại từng trường hợp cần thiết: CHU_HT điều phối, hạn 7 ngày.
  3. Bổ sung bắt buộc thông báo cho chủ mô hình (CHU_HT và RR_AI) khi thay đổi bất kỳ đặc trưng đầu vào hay ngưỡng vận hành; cập nhật hợp đồng dữ liệu với Phòng Đào tạo và Phòng Đối ngoại: RR_AI soạn thảo, UB_AI ký duyệt, hạn 14 ngày.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: Loại THAY_DOI_KHONG_KIEM_SOAT; giống tháng 6 nhất (ngưỡng bị thay đổi mà không qua cổng phê duyệt, không có vết kiểm toán).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: Theo lệnh SEC (đoạn 46), hệ thống gửi 97 email cảnh báo trước 09:30. Không ai dừng vì không có quy trình ứng phó được viết trước và không ai được chỉ định có quyền dừng hệ thống.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): NYDFS phân tích hơn 400.000 hồ sơ ở New York; kết luận KHONG_VI_PHAM luật cho vay công bằng New York, nhưng khuyến nghị tăng cường minh bạch và giải thích.
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá và kiểm tra khái niệm và phương pháp luận; (2) đánh giá và kiểm tra dữ liệu và quá trình xử lý; (3) phân tích kết quả và theo dõi hiệu năng liên tục (ongoing monitoring/outcomes analysis).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP (tỷ lệ đề xuất mô hình khớp quyết định cuối nhân viên) gần nhất với phân tích kết quả. Giới hạn: nhãn thật (tài xế có lái an toàn không) chỉ có sau nhiều tháng và chỉ cho người được nhận; TY_LE_KHOP dùng quyết định nhân viên làm proxy, nhưng nhân viên nhìn thấy đề xuất trước nên khớp cao có thể phản ánh thiên lệch tự động hóa chứ không phải độ chính xác thật.
