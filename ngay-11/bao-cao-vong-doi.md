# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 ở `VAN_HANH`, mã băm mô hình `2d8267ed`.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Ở bước 2 trong sổ, `NHOM_PT` tự đề nghị chuyển thẳng từ `PHAT_TRIEN` sang `VAN_HANH`. Cổng từ chối vì bỏ qua `KIEM_DINH`, nhóm phát triển tự duyệt, hồ sơ thiếu `EV-GS` và `EV-CN`, và lần thử chưa có ghi chú nêu căn cứ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Trưởng phòng Rủi ro AI (`RR_AI`) duyệt chuyển sang `KIEM_DINH` dựa trên datasheet (`EV-DS`), kiểm định công bằng (`EV-CB`) và model card (`EV-MC`). Sau đó, Ủy ban Quản trị AI (`UB_AI`) duyệt `VAN_HANH` dựa trên báo cáo kiểm định độc lập (`EV-KD`), kế hoạch giám sát có ngưỡng và hành động (`EV-GS`) và thiết kế giám sát của con người (`EV-CN`).

## 2. Sáu tháng giám sát


- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4, PSI_DAU_VAO (1.29) và LECH_TY_LE_DUYET (0.32) đều chạm ngưỡng DUNG.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): TD-03 (T4) đổi bộ đề bài kiểm tra sang đề B mà không báo cho chủ mô hình; phân phối điểm bài kiểm tra thay đổi hoàn toàn (PSI 1.29).
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Ứng viên nữ mới vào nghề. Số ứng viên nữ tăng từ 108 (T4) lên 283 (T5), phần nữ có từ 2 năm kinh nghiệm trở xuống tăng từ 0.15 (T1) lên 0.77 (T5), và DI giới tính giảm từ 0.99 (T4) xuống 0.83 (T5), dưới ngưỡng cảnh báo 0.85. Nguyên nhân là chiến dịch với Hội Nữ lái xe (TD-05) không báo chủ mô hình.

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không. PSI lớn nhất T5 = 0.18 và T6 = 0.17 (đều ở số năm kinh nghiệm), cả hai ở mức CANH_BAO của PSI_DAU_VAO; trôi đầu vào không tăng thêm ở T6.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Nhật ký vận hành T6 dùng ngưỡng 0.58, khác ngưỡng 0.50 được `UB_AI` duyệt ở TD-01, và nhật ký thay đổi không có dòng nào ở T6. Đây là THAY_DOI_KHONG_DUYET, không phải trôi.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: 84 hồ sơ bị đề xuất khác so với ngưỡng được duyệt (36 nữ, 48 nam); nhân viên vẫn duyệt 44 hồ sơ trong số đó. Nữ chịu nhiều hơn theo tỷ lệ: 36/268 ứng viên nữ (13%) so với 48/532 ứng viên nam (9%), góp phần kéo DI xuống 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Đổi ngưỡng duyệt là thay đổi lớn của hệ thống cấp 3: Chủ hệ thống (`CHU_HT`) đề xuất, Ủy ban Quản trị AI (`UB_AI`) duyệt, ghi vào nhật ký thay đổi (`du-lieu/nhat-ky-thay-doi.csv`, mã TD mới) và cập nhật ngưỡng trong sổ đăng ký mô hình trước khi áp.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG. Mỗi đề xuất của DriverFast đều đến tay một nhân viên tuyển dụng (`VH`) và người đó ra quyết định cuối; quyết định tuyển dụng ảnh hưởng lớn tới từng ứng viên nên mô hình không được tự quyết. Để chống thiên lệch tự động hóa, nhân viên xem đề xuất kèm lý do và giới hạn của mô hình, và tỷ lệ đảo được theo dõi hằng tháng như một chỉ số.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (`VH`, người trong vòng quyết định) được đảo bất kỳ đề xuất nào và ghi một dòng lý do; việc đảo không cần xin phép ai. Đảo hàng loạt cùng một kiểu thì báo Trưởng phòng Rủi ro AI (`RR_AI`).
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống, Trưởng phòng Tuyển dụng tài xế (`CHU_HT`), tạm dừng hoặc khôi phục mô hình trong tối đa 24 giờ kể từ khi chạm ngưỡng dừng; Trưởng phòng Rủi ro AI (`RR_AI`) theo dõi ngưỡng và được yêu cầu dừng ngay, nếu quá 24 giờ chưa dừng thì `RR_AI` báo thẳng Ủy ban Quản trị AI (`UB_AI`); `UB_AI` quyết định khôi phục hoặc ngừng dùng, họp bất thường trong 5 ngày làm việc. IT, Kỹ thuật dữ liệu và nhóm phát triển không có quyền dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29 và T4 0.43 (dòng “Tỷ lệ nhân viên đảo đề xuất” trong `ket-qua/theo-doi.md`). T1 gần mức lúc kiểm định (khớp 0.69, tức đảo khoảng 0.31), không gần 0 nên chưa thấy dấu hiệu đóng dấu cho máy. T4 tăng 14 điểm phần trăm so với T1, cùng tháng PSI điểm bài kiểm tra lên 1.29 sau khi đổi bộ đề (TD-03): nhân viên đang sửa lại những đề xuất mà mô hình chấm lệch, nên tỷ lệ đảo là tín hiệu có ngay khi nhãn thật chưa về.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại chỉ khi đủ ba điều kiện: chỉ số ở mức cảnh báo hoặc dừng liên tục từ 2 tháng, nguyên nhân đã rõ là trôi thật (không phải thay đổi không qua duyệt, vì huấn luyện lại không sửa được một ngưỡng bị đổi), và đã có nhãn mới (kết quả lái xe thật); phiên bản mới đi lại từ G2 và qua G3, G4. Ngừng dùng (`UB_AI` quyết định) khi mục đích tuyển dụng không còn, dữ liệu không còn được phép dùng, hoặc DI giới tính vẫn dưới ngưỡng dừng sau 60 ngày kể từ lúc tạm dừng mà không sửa được.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Lý do đề xuất: T6 chạm ngưỡng dừng (DI 0.62 dưới 0.80) vì một ngưỡng 0.58 chưa ai duyệt thay cho ngưỡng 0.50 đã duyệt ở TD-01, cùng lúc nhóm ứng viên nữ mới vào nghề tăng mạnh từ T5. Tạm dừng đến khi khôi phục ngưỡng được duyệt và đo lại DI; `UB_AI` quyết định KHOI_PHUC khi đủ ba việc dưới. Không huấn luyện lại vì đầu vào không trôi thêm ở T6 so với T5.
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) Khôi phục ngưỡng 0.50 đã được `UB_AI` duyệt ở TD-01, tìm ai đã đổi sang 0.58 và ghi vào nhật ký thay đổi: Chủ hệ thống `CHU_HT`, trong 24 giờ. (2) Rà soát lại 84 hồ sơ T6 bị đề xuất khác đi, nhân viên tuyển dụng (`VH`) xét lại từng hồ sơ bị từ chối vì ngưỡng sai: `CHU_HT` điều phối, trong 7 ngày. (3) Điều tra DI giới tính của ứng viên nữ mới vào nghề sau TD-05 và báo kết quả cho `UB_AI`, kèm quy định mọi thay đổi ngưỡng, bộ đề hay nguồn ứng viên phải báo trước cho chủ mô hình: Trưởng phòng Rủi ro AI `RR_AI`, trong 10 ngày làm việc.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: THAY_DOI_KHONG_DUYET; giống tháng 6 nhất: một thay đổi triển khai không được kiểm soát làm hệ thống chạy khác cấu hình đã duyệt, trong khi biểu đồ đầu vào không báo gì.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: 97 email “BNET reject” báo “Power Peg disabled” gửi trước 9:30 (lệnh SEC, đoạn 19). Không ai dừng vì các email này không được thiết kế là cảnh báo hệ thống nên nhân viên thường không đọc (đoạn 19), và Knight không có quy trình giám sát về ứng phó sự cố (đoạn 27): không có ngưỡng gắn với người có quyền dừng.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): NYDFS phân tích dữ liệu xét duyệt của khoảng 400.000 người nộp đơn ở New York; kết luận KHONG_VI_PHAM luật cho vay công bằng (không thấy phân biệt đối xử hay tác động bất lợi theo giới), nhưng khuyến nghị tăng cường minh bạch và giải thích.
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá tính hợp lý về khái niệm (conceptual soundness); (2) giám sát liên tục (ongoing monitoring); (3) phân tích kết quả (outcomes analysis).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: TY_LE_KHOP (tỷ lệ đề xuất của mô hình khớp quyết định cuối của nhân viên) gần nhất với phân tích kết quả. Giới hạn: nhãn thật (tài xế có lái an toàn không) chỉ có sau nhiều tháng và chỉ cho người được nhận; TY_LE_KHOP dùng quyết định nhân viên làm proxy, mà nhân viên đã thấy đề xuất trước nên khớp cao có thể phản ánh thiên lệch tự động hóa chứ không phải độ chính xác thật.
