# TEAM · Track 5 · Day 10

- **Tên nhóm**
- **Lớp**
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub       | Họ và tên       | MSSV        | Phân công                                                                                      |
| --: | ---------------- | --------------- | ----------- | ---------------------------------------------------------------------------------------------- |
|   1 | @SonVinUni       |                 |             | Chu trình 1–2: biến đại diện và tính tay; Phần B mục 1 (giao thoa) và 4 (thiếu nhân khẩu học)  |
|   2 | @chesschillchill | Nguyễn Tiến Đạt | 2A202603752 | Mô hình gốc v1, chọn DI/ngưỡng; Phần B mục 2 (Rashomon) và 3 (đường khiếu nại)                 |
|   3 | @anhphongtrng    | Trần Nguyễn Anh Phong | 2A202603629 | Giảm thiểu v2, kiểm định/giải thích và thư từ chối; Phần B mục 5 (fairness theatre)            |
|   4 | tqhungdl         |                 |             | Phần B mục 0 và 6; tích hợp Checkpoint 2, model card, sổ đăng ký, đánh giá tác động và Charter |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`). Với nhóm 4 người, người thứ tư soát chéo; luân phiên vai sau mỗi phần. Ô cuối ghi người soát chéo, riêng Checkpoint 2 ghi người trình bày nếu được gọi.

| Phần                                        | Người gõ         | Người đọc        | Người chạy       | Người soát chéo / trình bày |
| ------------------------------------------- | ---------------- | ---------------- | ---------------- | --------------------------- |
| Chu trình 1 · Biến đại diện                 | @SonVinUni       | @chesschillchill | @anhphongtrng    | tqhungdl                    |
| Chu trình 2 · Đo công bằng                  | @chesschillchill | @anhphongtrng    | tqhungdl         | @SonVinUni                  |
| Chu trình 3 · Thư từ chối                   | @anhphongtrng    | tqhungdl         | @SonVinUni       | @chesschillchill            |
| Lab 10                                      | tqhungdl         | @SonVinUni       | @chesschillchill | @anhphongtrng               |
| Checkpoint 2 · người trình bày nếu được gọi | —                | —                | —                | tqhungdl                    |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @SonVinUni

- Việc đã làm: Soát 10 đặc trưng đề xuất và tính tay tỷ lệ duyệt, TPR trên 20 hồ sơ.
- Điều học được: Cùng tỷ lệ duyệt 0.50 vẫn có thể khác cơ hội; trong mẫu này TPR của nữ thấp hơn nam.

### @tqhungdl

- Việc đã làm: Tích hợp kết quả Phần B và hoàn thiện model card, sổ đăng ký/chính sách AI, đánh giá tác động, phiếu Checkpoint 2 và mục Charter Ngày 9–10.
- Điều học được: DI đạt ngưỡng chưa đủ chứng minh công bằng; cần xem thêm TPR, PPV, giao thoa, dữ liệu thiếu và cách ứng viên yêu cầu người xem xét lại.

### @chesschillchill

- Việc đã làm: Chạy và đọc kết quả mô hình gốc v1, chọn DI với ngưỡng 0,80 làm chỉ số chính, và đo đường khiếu nại ở v1.
- Điều học được: Một mô hình có thể trông công bằng theo thước đo này mà bất công theo thước đo khác. Nhãn là quyết định cũ của nhân viên, nên phải hỏi nhãn đo điều gì trước khi chọn chỉ số.

### @anhphongtrng

- Việc đã làm: Cấu hình và huấn luyện DriverFast v2, đối chiếu kết quả với v1, giải thích một quyết định từ chối, soạn thư cho ứng viên và rà báo cáo nhà cung cấp ở Phần B.
- Điều học được: Tỷ lệ duyệt giữa các nhóm có thể cân bằng hơn trong khi chênh lệch TPR hoặc PPV tăng. Cần đọc các chỉ số cùng nhau và cân nhắc giới hạn của nhãn tuyển dụng lịch sử.
