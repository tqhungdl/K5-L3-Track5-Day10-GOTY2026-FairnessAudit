# Chính sách AI của CaseCo · bản phác thảo

> Bản làm việc dựa trên danh mục và quy tắc phân cấp có trong repo. Chủ hệ thống và Ủy ban cần xác nhận trạng thái, bằng chứng và mốc thẩm định trước khi coi đây là chính sách đã phê duyệt.

## 1. Mục đích và phạm vi

- Áp dụng cho đề xuất, mua sắm, xây dựng, sử dụng, giám sát và ngừng mọi hệ thống AI của CaseCo, kể cả hệ thống của nhà cung cấp.
- Áp dụng khi hệ thống ảnh hưởng khách hàng, tài xế, nhân viên, ứng viên, thu nhập, việc làm, quyền dùng dịch vụ hoặc dữ liệu cá nhân.
- Hệ thống AI chỉ hỗ trợ quyết định; người có thẩm quyền chịu trách nhiệm về quyết định ảnh hưởng một cá nhân.

## 2. Nguyên tắc

- Xác định mục đích và nhóm bị ảnh hưởng trước khi phát triển hoặc mua hệ thống; không dùng dữ liệu hay mô hình ngoài mục đích đã duyệt.
- Đánh giá rủi ro, quyền riêng tư và chênh lệch theo nhóm trước khi phát hành; công bố cả chỉ số chưa đạt và độ bất định.
- Bảo đảm có người chịu trách nhiệm, giải thích phù hợp với người bị ảnh hưởng, cơ chế sửa dữ liệu và yêu cầu xem xét lại.
- Thu thập tối thiểu dữ liệu cần thiết; thuộc tính nhạy cảm dùng để kiểm định phải tách khỏi đầu vào và giới hạn quyền truy cập.
- Lưu phiên bản, dữ liệu, ngưỡng, phê duyệt, sự cố và kết quả giám sát để có thể kiểm tra lại.

## 3. Vai trò

- Chủ hệ thống thuộc nghiệp vụ là tuyến 1: nêu mục đích, bảo đảm chất lượng dữ liệu, vận hành kiểm soát và xử lý yêu cầu của người bị ảnh hưởng.
- Trưởng phòng Rủi ro AI và Cán bộ bảo vệ dữ liệu cá nhân là tuyến 2: sàng lọc, thách thức phân cấp, rà quyền riêng tư và theo dõi khắc phục.
- Nhóm Kiểm định mô hình thực hiện kiểm định độc lập và báo cáo cho Giám đốc Rủi ro; nhóm này không phê duyệt hệ thống.
- Ủy ban Quản trị AI do Giám đốc Rủi ro chủ trì, quyết định đối với cấp 3 sau khi có báo cáo kiểm định; tuyến 3 (Kiểm toán nội bộ) đánh giá độc lập và báo cáo Ủy ban Kiểm toán/Hội đồng quản trị.
- Với hệ thống A05 do Trưởng phòng Quản lý rủi ro sở hữu, Trưởng phòng Rủi ro AI và Nhóm Kiểm định mô hình phải là người rà soát khác với owner; quyết định cấp 3 do Ủy ban Quản trị AI đưa ra.

## 4. Phân cấp rủi ro

- Trưởng phòng Rủi ro AI sàng lọc sử dụng bị cấm trước, rồi phân cấp theo quy tắc R0–R3 trong `du-lieu/quy-tac-phan-cap.md`; áp dụng cấp nội bộ cao nhất khi một quy tắc cao hơn khớp.
- Hệ thống tác động đến việc làm, thu nhập, kỷ luật, khóa tài khoản, quyền dùng dịch vụ hoặc xử lý dữ liệu sinh trắc phải được đưa lên cấp 3 theo quy tắc tương ứng.
- Phân loại pháp luật trong `capstone/khung-ai/xep-loai-rui-ro.csv` là bản tham khảo lớp; Pháp chế cần xác nhận luật và nghĩa vụ áp dụng cho từng hoạt động thực tế.

## 5. Phê duyệt và bằng chứng

- Cấp 1: chủ hệ thống phê duyệt sau khi có hồ sơ hệ thống và đánh giá tác động tối thiểu.
- Cấp 2: Trưởng phòng Rủi ro AI phê duyệt; Cán bộ bảo vệ dữ liệu cá nhân đồng phê duyệt nếu xử lý dữ liệu cá nhân.
- Cấp 3: Ủy ban Quản trị AI phê duyệt sau khi Nhóm Kiểm định mô hình ký báo cáo; Cán bộ bảo vệ dữ liệu cá nhân đồng phê duyệt khi có dữ liệu cá nhân. Hồ sơ gồm đánh giá tác động, dữ liệu, kiểm định, model card, giám sát, khiếu nại và kiểm soát pháp chế theo quy tắc phân cấp.
- Thiếu bằng chứng thì trả bổ sung; chưa phê duyệt thì không mở rộng hoặc dùng để tự động ra quyết định bất lợi cho cá nhân.

## 6. Sử dụng bị cấm

- Suy luận cảm xúc hoặc mức hài lòng từ khuôn mặt, giọng nói hay dữ liệu sinh trắc, trừ ngoại lệ an toàn được Ủy ban duyệt riêng theo quy tắc nội bộ.
- Dùng dân tộc, tôn giáo, quốc tịch hoặc biến đại diện như quê quán/họ để quyết định về một người.
- Chấm điểm người từ hành vi ngoài nền tảng CaseCo để quyết định họ được dùng dịch vụ hoặc được nhận việc.
- Thu thập ảnh khuôn mặt không chọn lọc từ internet/camera để xây dữ liệu nhận dạng.
- Thao túng người dùng bằng kỹ thuật họ không nhận ra để thúc đẩy hành vi có hại.

## 7. Sổ đăng ký và tiếp nhận

- Trưởng phòng Rủi ro AI giữ sổ đăng ký tập trung; mỗi đề xuất hoặc thay đổi mục đích phải có phiếu tiếp nhận, owner nghiệp vụ, mức rủi ro, quy tắc, người phê duyệt, bằng chứng, trạng thái, ngày kiểm định và hạn thẩm định lại.
- Hệ thống bị cấm được từ chối ở bước tiếp nhận; hồ sơ thiếu thông tin được trả bổ sung; hồ sơ đủ điều kiện đi vào phê duyệt theo cấp.
- Bản đăng ký hiện tại là bản làm việc, trạng thái `CHO_PHE_DUYET` phản ánh hồ sơ chưa được xác nhận trong gói bằng chứng này, không khẳng định hệ thống nào đang triển khai thực tế.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Chủ hệ thống theo dõi hiệu năng, chênh lệch nhóm, khiếu nại và sự cố; gửi kết quả định kỳ cho Trưởng phòng Rủi ro AI và Ủy ban Quản trị AI.
- Cấp 3 được thẩm định lại tối đa 12 tháng một lần; cấp 2 tối đa 24 tháng một lần; mọi thay đổi mục đích, dữ liệu, mô hình, ngưỡng, nhà cung cấp hoặc sự cố nghiêm trọng đều kích hoạt rà soát sớm.
- Khi vượt ngưỡng, thiếu dữ liệu kiểm định hoặc có khiếu nại đáng tin cậy, chủ hệ thống tạm dừng quyết định tự động/bất lợi, lưu bằng chứng và đề xuất khắc phục.
- Ngoại lệ phải có lý do, phạm vi, người chịu trách nhiệm, biện pháp giảm thiểu và ngày hết hạn; Ủy ban Quản trị AI phê duyệt ngoại lệ cấp 3.
- Các mốc `2027-12` và `2028-12` trong sổ là mốc kế hoạch tính từ tháng 12/2026; nếu hệ thống được phê duyệt hoặc đưa vào dùng ở thời điểm khác, phải tính lại từ ngày bắt đầu tương ứng.

## 9. Chủ sở hữu chính sách

- Trưởng phòng Rủi ro AI sở hữu chính sách, cập nhật ít nhất hằng năm hoặc khi danh mục/rủi ro/quy định thay đổi, và trình Ủy ban Quản trị AI phê duyệt.
