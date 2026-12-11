# Đánh giá tác động · DriverFast · bản làm việc

> Bản đánh giá dựa trên dữ liệu giả lập và hồ sơ hiện có trong repo. DPIA Ngày 6 của nhóm chưa được cung cấp trong workspace; mục 2 ghi rõ phần cần đối chiếu, không khẳng định căn cứ pháp lý hay kết quả DPIA đã được phê duyệt.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: DriverFast v2 xếp hạng và đề xuất duyệt hoặc từ chối hồ sơ ứng tuyển tài xế; bản đang đánh giá chỉ nên hỗ trợ sắp xếp hồ sơ, không tự động từ chối.
- Ai dùng kết quả, có người duyệt trước không: Nhân viên tuyển dụng tài xế xem gợi ý và phải tự xem xét hồ sơ, quyết định cuối cùng, ghi lý do.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Ứng viên tài xế; bộ dữ liệu giả lập có 977 hồ sơ giai đoạn 2025–2026, gồm các nhóm giới tính, tuổi và khu vực. Không suy rộng cỡ mẫu này thành quy mô tuyển dụng thật.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 không có trong workspace nên chưa thể xác nhận hoặc chép lại luồng dữ liệu, căn cứ xử lý, thời hạn lưu giữ hay biện pháp đã được duyệt. Tạm dùng mô tả dữ liệu trong `du-lieu/ho-so-huan-luyen.csv` và `capstone/khung-ai/danh-muc-ai.csv` để nhận diện hồ sơ ứng tuyển cùng dữ liệu tuổi, giới tính, khu vực, thiết bị và kinh nghiệm; cần đối chiếu với DPIA gốc trước khi nộp.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Tính phù hợp của nhãn tuyển dụng lịch sử, tác động của biến đại diện, chênh lệch giữa nhóm, mức độ giải thích được quyết định, gánh nặng khiếu nại và việc dùng kết quả để từ chối việc làm.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Ứng viên đủ năng lực bị loại nhầm, mất cơ hội việc làm và thu nhập | Ứng viên bị từ chối | 3 | 3 | MOT_PHAN |
| Nhãn lịch sử và biến đại diện duy trì chênh lệch tuyển dụng theo giới, tuổi hoặc khu vực | Ứng viên thuộc nhóm chịu bất lợi | 3 | 3 | MOT_PHAN |
| Hồ sơ hoặc thuộc tính nhạy cảm dùng cho kiểm định bị truy cập sai mục đích hay lộ | Ứng viên | 3 | 2 | MOT_PHAN |
| Lý do từ chối không đầy đủ hoặc khiếu nại không được xem xét kịp thời | Ứng viên | 2 | 2 | MOT_PHAN |

## 4. Quyền và lợi ích bị chạm tới

- Cơ hội tiếp cận việc làm và thu nhập công bằng; quyền được xem xét bởi con người; quyền nhận thông tin dễ hiểu, sửa dữ liệu sai và yêu cầu xem xét lại; quyền riêng tư và kiểm soát việc dùng dữ liệu cá nhân. Đây là phân tích tác động nội bộ, không phải kết luận về căn cứ pháp lý.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Bị loại nhầm, mất cơ hội việc làm | Không tự động từ chối; nhân viên kiểm tra hồ sơ và bằng chứng nghề nghiệp; cho phép xem xét lại bởi người khác với quyết định ban đầu | Trưởng phòng Tuyển dụng tài xế |
| Chênh lệch giữa nhóm hoặc do nhãn lịch sử | Kiểm định DI, TPR, PPV theo giới, tuổi, khu vực và giao thoa; báo cáo cỡ mẫu/KTC; rà tiêu chí tạo nhãn; kiểm định độc lập trước triển khai và sau thay đổi | Trưởng phòng Rủi ro AI |
| Dùng sai hoặc lộ dữ liệu kiểm định | Tách thuộc tính dùng để kiểm định khỏi đầu vào, giới hạn truy cập theo nhiệm vụ, ghi nhật ký truy cập và chỉ chia sẻ kết quả tổng hợp | Cán bộ bảo vệ dữ liệu cá nhân |
| Thiếu giải thích hoặc xử lý khiếu nại chậm | Gửi lý do bằng lời thường, nêu kênh liên hệ tuyển dụng, giao một người phụ trách và theo dõi thời hạn phản hồi nội bộ | Trưởng phòng Tuyển dụng tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: V2 vẫn có chênh TPR theo giới 0,12 và theo tuổi 0,16; chênh PPV theo khu vực 0,21. Nhãn lịch sử không đo trực tiếp năng lực làm việc; nhóm từ 50 tuổi trở lên chỉ có 40 hồ sơ; chưa có DPIA gốc hoặc tập đánh giá độc lập ngoài mẫu giả lập.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chỉ thử nghiệm ở chế độ đối chiếu; cấm tự động từ chối; bổ sung và đối chiếu DPIA Ngày 6, rà nhãn, xác minh tính liên quan công việc của đặc trưng, kiểm định độc lập trên dữ liệu mới, có quy trình xem xét lại và để Ủy ban Quản trị AI phê duyệt trước mọi triển khai.
