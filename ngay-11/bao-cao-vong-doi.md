# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 ở `VAN_HANH`, mã băm mô hình `2d8267ed`.
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Ở bước 2 trong sổ, `NHOM_PT` tự đề nghị chuyển thẳng từ `PHAT_TRIEN` sang `VAN_HANH`. Cổng từ chối vì bỏ qua `KIEM_DINH`, nhóm phát triển tự duyệt, hồ sơ thiếu `EV-GS` và `EV-CN`, và lần thử chưa có ghi chú nêu căn cứ.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Trưởng phòng Rủi ro AI (`RR_AI`) duyệt chuyển sang `KIEM_DINH` dựa trên datasheet (`EV-DS`), kiểm định công bằng (`EV-CB`) và model card (`EV-MC`). Sau đó, Ủy ban Quản trị AI (`UB_AI`) duyệt `VAN_HANH` dựa trên báo cáo kiểm định độc lập (`EV-KD`), kế hoạch giám sát có ngưỡng và hành động (`EV-GS`) và thiết kế giám sát của con người (`EV-CN`).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: …
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): …
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: …

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): …
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: …
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: …
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: …

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG. Mỗi đề xuất của DriverFast đều đến tay một nhân viên tuyển dụng (`VH`) và người đó ra quyết định cuối; quyết định tuyển dụng ảnh hưởng lớn tới từng ứng viên nên mô hình không được tự quyết. Để chống thiên lệch tự động hóa, nhân viên xem đề xuất kèm lý do và giới hạn của mô hình, và tỷ lệ đảo được theo dõi hằng tháng như một chỉ số.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (`VH`, người trong vòng quyết định) được đảo bất kỳ đề xuất nào và ghi một dòng lý do; việc đảo không cần xin phép ai. Đảo hàng loạt cùng một kiểu thì báo Trưởng phòng Rủi ro AI (`RR_AI`).
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống, Trưởng phòng Tuyển dụng tài xế (`CHU_HT`), tạm dừng hoặc khôi phục mô hình trong tối đa 24 giờ kể từ khi chạm ngưỡng dừng; Trưởng phòng Rủi ro AI (`RR_AI`) theo dõi ngưỡng và được yêu cầu dừng ngay, nếu quá 24 giờ chưa dừng thì `RR_AI` báo thẳng Ủy ban Quản trị AI (`UB_AI`); `UB_AI` quyết định khôi phục hoặc ngừng dùng, họp bất thường trong 5 ngày làm việc. IT, Kỹ thuật dữ liệu và nhóm phát triển không có quyền dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: T1 0.29 và T4 0.43 (dòng “Tỷ lệ nhân viên đảo đề xuất” trong `ket-qua/theo-doi.md`). T1 gần mức lúc kiểm định (khớp 0.69, tức đảo khoảng 0.31), không gần 0 nên chưa thấy dấu hiệu đóng dấu cho máy. T4 tăng 14 điểm phần trăm so với T1, cùng tháng PSI điểm bài kiểm tra lên 1.29 sau khi đổi bộ đề (TD-03): nhân viên đang sửa lại những đề xuất mà mô hình chấm lệch, nên tỷ lệ đảo là tín hiệu có ngay khi nhãn thật chưa về.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Huấn luyện lại chỉ khi đủ ba điều kiện: chỉ số ở mức cảnh báo hoặc dừng liên tục từ 2 tháng, nguyên nhân đã rõ là trôi thật (không phải thay đổi không qua duyệt, vì huấn luyện lại không sửa được một ngưỡng bị đổi), và đã có nhãn mới (kết quả lái xe thật); phiên bản mới đi lại từ G2 và qua G3, G4. Ngừng dùng (`UB_AI` quyết định) khi mục đích tuyển dụng không còn, dữ liệu không còn được phép dùng, hoặc DI giới tính vẫn dưới ngưỡng dừng sau 60 ngày kể từ lúc tạm dừng mà không sửa được.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TIEP_TUC_CO_DIEU_KIEN
- Lý do đề xuất: Tháng 6 đang chạy ngưỡng 0.58 chưa ai duyệt trong khi ngưỡng được duyệt là 0.50 (TD-01), nên điều kiện đầu tiên là khôi phục ngưỡng được duyệt; mô hình chưa cần ngừng dùng vì đầu vào không trôi thêm ở T6 so với T5.
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) Khôi phục ngưỡng duyệt 0.50 đã được `UB_AI` duyệt ở TD-01 và ghi vào nhật ký thay đổi: Chủ hệ thống `CHU_HT`, trong 24 giờ; (2) Điều tra DI giới tính của ứng viên nữ mới (DI T5 0.83, T6 0.62; phần nữ có từ 2 năm kinh nghiệm trở xuống tăng từ 0.15 lên 0.77) và báo kết quả cho `UB_AI`: Trưởng phòng Rủi ro AI `RR_AI`, trong 10 ngày làm việc; (3) Mọi thay đổi ngưỡng, bộ đề hay nguồn dữ liệu phải qua cổng và ghi nhật ký thay đổi, có báo trước cho chủ mô hình, nếu không thì không được áp: `UB_AI` ban hành quy trình, trong 30 ngày.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: …
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: …
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): …
- SR 11-7: ba thành phần của thẩm định mô hình: …
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: …
