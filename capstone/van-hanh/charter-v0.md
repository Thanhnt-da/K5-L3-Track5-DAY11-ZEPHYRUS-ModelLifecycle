# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–10 từ fork Ngày 10. Ngày 11 điền mục "Vòng đời mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Điền ở Ngày 8.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>

## Bộ máy quản trị AI

Điền ở Ngày 9.

> Thay dòng "Điền ở Ngày 9." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Ủy ban Quản trị AI: ai chủ trì, thành viên, nhịp họp, và cách nối với Hội đồng quản trị dữ liệu (Ngày 2): <...>
> - Ba tuyến cho AI: ai ở tuyến 1, 2, 3, và người kiểm định báo cáo cho ai: <link ngay-09/ba-tuyen.csv>
> - Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất: <link capstone/khung-ai/chinh-sach-ai.md>
> - Sổ đăng ký AI: số hệ thống theo từng cấp nội bộ, ai giữ sổ, nhịp cập nhật: <link capstone/khung-ai/so-dang-ky-ai.csv>
> - Quy trình tiếp nhận: cấp nào ai phê duyệt, cần bằng chứng gì: <...>
> - Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, và phần nào dùng lại từ DPIA Ngày 6: <link capstone/khung-ai/danh-gia-tac-dong.md>

## Công bằng và minh bạch của mô hình

Điền ở Ngày 10.

> Thay dòng "Điền ở Ngày 10." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: <...>
> - Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: <...>
> - Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: <link ngay-10/kiem-dinh.md>
> - Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: <...>
> - Model card: ai sở hữu, cập nhật khi nào: <link capstone/khung-ai/model-card.md>

## Vòng đời mô hình

- Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: năm cổng, mỗi cổng một người ký và một bằng chứng gọi được tên (chi tiết ở [ma trận kiểm soát](../khung-ai/ma-tran-kiem-soat.csv)). G1 Duyệt thiết kế: Trưởng phòng Rủi ro AI (`RR_AI`), bằng chứng `EV-AIIA`. G2 Duyệt dữ liệu: Chủ dữ liệu, Giám đốc Vận hành (`CHU_DL`), đồng duyệt với `DPO` khi có dữ liệu cá nhân, bằng chứng `EV-DS`, `EV-DPIA`. G3 Kiểm định độc lập: Nhóm Kiểm định (`KD`), bằng chứng `EV-KD`; `KD` chỉ ký báo cáo, không phê duyệt. G4 Duyệt triển khai: Ủy ban Quản trị AI (`UB_AI`), bằng chứng `EV-GS`, `EV-CN`. G5 Rà soát sau triển khai: `RR_AI` và `UB_AI`, bằng chứng `EV-RS`, lặp ít nhất 12 tháng một lần và mỗi khi ngưỡng dừng bật. Người xây không kiểm định, người kiểm định không phê duyệt, người phê duyệt không tự vận hành.
- Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: ai giữ, giữ bao lâu, ai được xem: Sổ đăng ký mô hình do Trưởng phòng Rủi ro AI (`RR_AI`) giữ, ghi cả lần bị từ chối và không ghi đè phiên bản đã đăng ký. Nhật ký quyết định do Chủ hệ thống, Trưởng phòng Tuyển dụng tài xế (`CHU_HT`), giữ. Nhật ký thay đổi do `RR_AI` giữ, mỗi thay đổi có người đề xuất và người duyệt. Cả ba giữ ít nhất 24 tháng, dài hơn mức tối thiểu sáu tháng vì một khiếu nại có thể đến sau tám tháng và phải tái hiện được. Được xem: `RR_AI`, `UB_AI`, `KD` và Kiểm toán nội bộ (`KT_NB`) xem toàn bộ; nhân viên tuyển dụng (`VH`) xem quyết định của chính mình; nhóm phát triển xem, không sửa.
- Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: PSI đầu vào cảnh báo 0.10, dừng 0.25. Tỷ lệ khớp với quyết định cuối của nhân viên cảnh báo dưới 0.65, dừng dưới 0.55. DI giới tính cảnh báo dưới 0.85, dừng dưới 0.80. Lệch tỷ lệ duyệt so với lúc kiểm định cảnh báo trên 0.10, dừng trên 0.20. Cảnh báo gửi cho `RR_AI` và `CHU_HT`; chạm cảnh báo thì điều tra trong 5 ngày làm việc, chạm dừng thì làm theo ý dưới và báo `UB_AI`.
- Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: nhân viên tuyển dụng (`VH`) được đảo mọi đề xuất của mô hình và ghi lý do (giám sát trong vòng, TRONG_VONG). Chủ hệ thống (`CHU_HT`) tạm dừng hoặc khôi phục mô hình trong tối đa 24 giờ kể từ khi chạm ngưỡng dừng; `RR_AI` được yêu cầu dừng ngay và báo `UB_AI` nếu quá 24 giờ chưa dừng; `UB_AI` quyết định khôi phục hoặc ngừng dùng, họp bất thường trong 5 ngày làm việc. IT, Kỹ thuật dữ liệu và nhóm phát triển không có quyền dừng.
- Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: đổi mô hình hoặc cấu hình thì đi lại G3 và G4 (`UB_AI`) và ký lại cấu hình. Đổi ngưỡng duyệt, như từ 0.50 lên 0.58 mà không ai duyệt ở tháng 6, phải do `UB_AI` duyệt và ghi nhật ký thay đổi trước khi áp. Đổi dữ liệu nguồn (bộ đề, mẫu đơn, cách tính một trường) phải báo trước cho chủ mô hình, thay đổi nhỏ do `RR_AI` duyệt, thay đổi lớn do `UB_AI` duyệt. Huấn luyện lại khi chỉ số ở mức cảnh báo hoặc dừng từ 2 tháng liên tiếp, nguyên nhân là trôi thật chứ không phải thay đổi chưa qua duyệt, và đã có nhãn mới; phiên bản mới đi lại từ G2. Ngừng dùng (`UB_AI` quyết định) khi mục đích tuyển dụng không còn, dữ liệu không còn được phép dùng, hoặc DI giới tính vẫn dưới 0.80 sau 60 ngày kể từ lúc tạm dừng mà không sửa được.
