# Checkpoint 2 · Khung quản trị AI v1 · Nhóm kiểm định

> Phiếu tự rà soát theo bằng chứng hiện có trong repo. Các tài liệu Ngày 9 dưới đây là bản làm việc được hoàn thiện từ danh mục/quy tắc tham khảo trong repo, chưa thay thế bản nhóm có thể đã làm ở fork trước.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | `capstone/khung-ai/danh-muc-ai.csv` | Danh mục có owner, mục đích, dữ liệu, loại quyết định và người bị ảnh hưởng; A10 được ghi là hệ thống hỗ trợ tuyển dụng có người quyết định cuối. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | `capstone/khung-ai/xep-loai-rui-ro.csv` | Bản tham khảo xếp A10 rủi ro cao theo EU AI Act và thấp theo phân loại Việt Nam trong tài liệu lớp; pháp chế cần xác nhận áp dụng thực tế. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | `capstone/khung-ai/so-dang-ky-ai.csv`, `capstone/khung-ai/chinh-sach-ai.md` | Bản làm việc ghi đủ 7 hệ thống AI, owner, quy tắc, người phê duyệt và hạn rà soát; mọi hồ sơ hiện ở trạng thái chờ phê duyệt. |
| DPIA (Ngày 6) | Fork Ngày 6 của nhóm — đường dẫn chưa có trong workspace | Chưa thể kiểm tra DPIA gốc vì chưa có tệp hoặc URL; cần bổ sung bằng chứng này trước khi nộp chính thức. |
| Đánh giá tác động AI (Ngày 9) | `capstone/khung-ai/danh-gia-tac-dong.md` | Bản làm việc nêu bốn tác hại của DriverFast, biện pháp và chủ trách nhiệm; mục dùng lại từ DPIA đang chờ đối chiếu bản gốc. |
| Kiểm định công bằng (Ngày 10) | `ngay-10/kiem-dinh.md`, `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md` | DI được chọn làm thước đo sàng lọc chính với ngưỡng 0,80; v2 cải thiện DI nhưng vẫn còn chênh TPR và PPV cần khắc phục. |
| Model card (Ngày 10) | `capstone/khung-ai/model-card.md` | Model card khớp kết quả v2, nêu hạn chế của nhãn lịch sử, nhóm mẫu nhỏ và giới hạn chưa có đánh giá ngoài mẫu. |

## Soát chéo DriverFast (A10)

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế (owner tuân thủ) | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động cao đến ứng viên | CAO theo EU; THAP theo phân loại Việt Nam của tài liệu lớp | CAO; THAP; CAP_3 | CAO theo EU; THAP theo tài liệu lớp; CAP_3 nội bộ | CAO theo EU; THAP theo tài liệu lớp; CAP_3 nội bộ | CO |
| Tác hại hay chỉ số công bằng chính | Sàng lọc hồ sơ ứng tuyển, người tuyển dụng quyết định cuối | Quyết định về việc làm; tệp phân loại không ghi chỉ số | R3a/R3b; chưa phê duyệt; xem model card/đánh giá tác động về chỉ số | Mất cơ hội việc làm; DI 0,80, theo dõi TPR và PPV | DI 0,80; theo dõi TPR và PPV theo nhóm | CO |

## Điểm yếu nhất nhóm tự thấy

DPIA Ngày 6 và hồ sơ nhóm từ fork Ngày 9 chưa được cung cấp trong workspace; vì vậy bản đăng ký/chính sách/đánh giá tác động hiện tại là bản làm việc dựa trên tài liệu tham khảo, chưa xác nhận việc phê duyệt hay căn cứ xử lý dữ liệu. Ngoài ra, v2 chưa có tập đánh giá độc lập ngoài mẫu giả lập và vẫn còn chênh TPR theo tuổi/giới cùng PPV theo khu vực.
