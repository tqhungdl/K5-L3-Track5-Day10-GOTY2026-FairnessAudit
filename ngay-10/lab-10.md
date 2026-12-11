# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 70,8% xuống 69,2%, tức 1,6 điểm phần trăm. Chỉ số này đo mức khớp với quyết định tuyển dụng cũ, vốn có thể chứa thiên lệch.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: DI đạt ngưỡng ở cả ba thuộc tính nhưng TPR của nữ là 0,62 so với 0,74 ở nam và chênh PPV theo khu vực tăng từ 0,01 lên 0,21. Nhóm đề nghị kiểm chứng thông tin kinh nghiệm, rà lại nhãn theo tiêu chí năng lực lái xe thống nhất và kiểm định lại trên dữ liệu độc lập.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Trong mẫu này, nhóm từ 50 tuổi có tỷ lệ duyệt 0,53 và TPR 0,88, so với 0,55 và 0,72 ở nhóm dưới 50. Với 40 hồ sơ và số người từng được tuyển còn ít hơn, cần báo cáo khoảng bất định và kiểm tra trên thêm dữ liệu trước khi kết luận chênh lệch ổn định.

## Nguồn đã kiểm lại

- [Báo cáo v1](../ket-qua/v1-cong-bang.md) và [báo cáo v2](../ket-qua/v2-cong-bang.md).
- [Dự đoán v2](../ket-qua/v2-du-doan.csv) và đầu ra `python scripts/giai_thich.py --ten v2 --ho-so H01006`.
- Phần B: `ket-qua/v1-giao-thoa.json`, `ket-qua/v2-giao-thoa.json`, `ket-qua/rashomon.json`, `ket-qua/v1-khieu-nai.json`, `ket-qua/v2-khieu-nai.json`, `ket-qua/v2-thieu-nhan-khau.json` và `ket-qua/llm-kiem-dinh.json`; số trong tờ trả lời được chép từ các đầu ra này.
- Kiểm định LLM: `du-lieu/llm-phan-hoi.jsonl` ghi model Claude Sonnet 5.5 và ngày thu thập 2026-12-09 ở metadata; kết luận chỉ áp dụng cho 40 CV, prompt và phiên bản đó.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
