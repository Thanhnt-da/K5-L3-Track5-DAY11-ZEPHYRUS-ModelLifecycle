# TEAM · Track 5 · Day 11

- **Tên nhóm**: ZEPHYRUS
- **Lớp**
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub           | Họ và tên           | MSSV        | Phân công |
| --: | -------------------- | ------------------- | ----------- | --------- |
|   1 | hann1holic           | Lê Huy Anh          | 2A202603786 | Lab 11 bước 1 (sổ đăng ký, mục 1 báo cáo); Phần B câu 1–2 (PSI dưới H0, đa kiểm định); capstone: ma trận kiểm soát dòng 1–4 |
|   2 | aialphaproduct       | Lưu Thanh Mỹ        | 2A202603532 | Lab 11 bước 2–3 (ngưỡng dòng 4, nhật ký giám sát, mục 2); Phần B câu 4–5 (lực kiểm định DI, monitoring theatre); capstone: ma trận kiểm soát dòng 5–8 |
|   3 | thanhnt-da           | Nguyễn Trường Thành | 2A202603512 | Giữ repo: máy duy nhất chạy script và đẩy `ket-qua/`; Lab 11 bước 4 (điều tra T6, mục 3) và mục 6 ca thật; Phần B câu 0 (đăng ký trước, commit riêng) và câu 3 (CUSUM); chạy `labkit` trước khi nộp |
|   4 | dungtran16042003-afk | Nguyễn Tấn Dũng     | 2A202603734 | Lab 11 bước 5–6 (giám sát của con người, đề xuất, mục 4–5, `lab-11.md`); capstone: mục “Vòng đời mô hình” trong Charter; Phần C (điểm thưởng, không bắt buộc) |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

Nhóm có bốn người nên thêm vai thứ tư, **Người soát** (chạy `kiem_*.py`, đối chiếu luật trong `RULES.md`, kiểm nguồn).

| Phần | Người gõ | Người đọc | Người chạy | Người soát |
|---|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | @hann1holic | @aialphaproduct | @thanhnt-da | @dungtran16042003-afk |
| Chu trình 2 · Tái hiện quyết định | @dungtran16042003-afk | @hann1holic | @aialphaproduct | @thanhnt-da |
| Chu trình 3 · Ngưỡng | @thanhnt-da | @dungtran16042003-afk | @hann1holic | @aialphaproduct |
| Lab 11 | @aialphaproduct | @dungtran16042003-afk | @thanhnt-da (máy giữ `ket-qua/`) | @hann1holic |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @thanhnt-da

- Việc đã làm: Giữ repo và máy chạy script: huấn luyện v2, chạy `theo_doi.py`, `ap_nguong.py`, `kiem_dinh.py`, `nang_cao.py` và đẩy `ket-qua/`. Ghép hai PR của nhóm, sửa ngưỡng DI cho khớp ngưỡng Ngày 10 và cho Charter khớp `nguong.csv`. Điền cổng G1–G5 (chu trình 1), tám vật V1–V8 (chu trình 2), đăng ký trước dòng 3–4 và câu 3 CUSUM của Phần B.
- Điều học được: Muốn tái hiện một quyết định cũ phải giữ đúng phiên bản code tính đặc trưng chứ không chỉ mô hình, vì cùng một hồ sơ tính theo quy tắc mới (như quy đổi đề B ở TD-04) có thể ra số khác. CUSUM bắt được điểm bắt đầu của thay đổi ở T4 và T6, nhưng một báo động không nối được với nhật ký thay đổi (T2) chỉ là nhiễu đúng như ARL0 ≈ 465 dự báo.

### @aialphaproduct
- Việc đã làm: Đặt ngưỡng cho 4 chỉ số (PSI, TY_LE_KHOP, DI, LECH_TY_LE_DUYET), điền nhật ký giám sát 6 tháng, và tìm ra 6 đoạn lỗi trong báo cáo nhà cung cấp.
- Điều học được: Ngưỡng cần ba thứ — con số, người có quyền hành động, và hành động cụ thể; thiếu một trong ba thì cảnh báo bị bỏ qua.ví dụ: đặt ngưỡng cho LECH_TY_LE_DUYET, điền nhật ký giám sát 6 tháng, hay phân tích monitoring theatre).
- Điều học được: Một điều bạn hiểu ra từ bài này.
  
### @dungtran16042003-afk

- Việc đã làm: Điền mục 4 (giám sát của con người) và mục 5 (đề xuất, ba việc có người chịu và hạn) của báo cáo vòng đời, `lab-11.md`, mục “Vòng đời mô hình” của Charter và Phần C (CBPE, conformal, ký số), lấy số từ `ket-qua/`.
- Điều học được: Tỷ lệ đảo đề xuất của nhân viên tăng từ 0.29 ở T1 lên 0.43 ở T4 trước khi nhãn thật về, nên đó là tín hiệu sớm. Tháng 6 chỉ thấy được qua vết kiểm toán (ngưỡng 0.58 so với 0.50 đã duyệt, 84 hồ sơ), vì PSI không đổi và CBPE không bắt được.

### @hann1holic

- Việc đã làm: Thử cổng tự duyệt, đưa DriverFast 2.0 qua hai bước chuyển hợp lệ và đối chiếu mã băm với báo cáo. Chạy các bài PSI và đa kiểm định, rồi điền bốn dòng G1–G4 của ma trận kiểm soát.
- Điều học được: Sổ đăng ký lưu cả lần bị từ chối nên mình có thể truy lại ai đã thử chuyển phiên bản và vì sao cổng chặn. Khi so 24 cặp đặc trưng–tháng, một p-value dưới 0,05 vẫn có thể chưa đủ để báo động sau hiệu chỉnh.
