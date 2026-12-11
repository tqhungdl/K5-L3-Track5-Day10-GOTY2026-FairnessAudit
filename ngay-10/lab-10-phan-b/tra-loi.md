# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | DI | Muốn biết cơ hội được duyệt có ngang nhau giữa các khu vực; từ chối nhầm làm mất cơ hội việc làm. |
| Trưởng phòng tuyển dụng | EO | Cần biết mô hình có bỏ sót ứng viên đủ điều kiện ở nhóm nào; nhãn lịch sử chỉ là đại diện và phải được rà lại. |
| Pháp chế | EOdds | Cần xem chênh lệch cả với người đủ điều kiện lẫn chưa đủ điều kiện, không chỉ tỷ lệ duyệt chung. |
| Giám đốc vận hành | PP | Cần biết trong số hồ sơ được duyệt, tỷ lệ ứng viên được nhãn lịch sử đánh giá là đạt có khác giữa các nhóm không; nhãn này không thay thế kết quả công việc thực tế. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n=55)
- Impact ratio ô đó: 0,72
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, n=19 (1,9%); tỷ lệ duyệt v1 là 0,32. Ô được loại khỏi phép tính tỷ số theo quy tắc 2%, nhưng vẫn báo cáo cỡ nhóm và tỷ lệ duyệt.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ bằng chứng chắc chắn; KTC 95% là [0,45; 1,06], có chứa 0,80. Tỷ số điểm 0,72 là tín hiệu cần theo dõi, không phải kết luận “đạt”.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7 trên 20
- Số hồ sơ bị lật: 115/977
- Dải DI giới trong tập: 0,92–1,00
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Chưa đủ căn cứ nói kết quả bất lợi là không tránh được: có 7 mô hình cách độ chính xác tốt nhất không quá 1 điểm phần trăm. DI giới trong tập là 0,92–1,00, còn DI khu vực là 0,96–0,98; các thước đo có đánh đổi, nên phải chốt tiêu chí trước, kiểm tra phương án ít bất lợi hơn trên dữ liệu độc lập và không tuyên bố một mô hình tối ưu cho mọi nhóm.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13,42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Nhóm TINH_LAN_CAN cần thêm trung bình 9,94 điểm, so với 8,65 ở NOI_THANH; khoảng cách tới nhóm có gánh nặng thấp nhất giảm từ 5,21 điểm ở v1 xuống 1,29 ở v2. Chênh lệch vẫn còn vì điểm bài kiểm tra, kinh nghiệm và vi phạm có thể liên hệ với khu vực và nhãn lịch sử; bỏ cột khu vực không xóa được tác động gián tiếp.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0,82
- Cận trên DI: 1,00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. DI quan sát được là 0,94 nhưng cận khi thiếu 15% hồ sơ rộng từ 0,82 đến 1,00; không được suy đoán giới tính để thu hẹp cận, và cần báo cả tỷ lệ thiếu cùng độ bất định.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] DI theo giới vượt 0,80 chỉ cho biết kết quả của một phép sàng lọc và có thể bỏ sót bất lợi theo thuộc tính khác, nhóm giao thoa hoặc thước đo khác. [4] Bỏ nhóm nhỏ có thể che khuất bất lợi, cần nêu cỡ nhóm, tiêu chí loại và độ bất định. [5] Chọn ngưỡng và đánh giá trên cùng tập làm kết quả dễ lạc quan, cần tập đánh giá độc lập. [7] Suy giới từ tên có thể gán sai danh tính và đưa sai số vào DI. Con số 96% cần bằng chứng kiểm chứng, nhất là theo từng nhóm, và cần phân tích độ nhạy với dữ liệu thiếu. [9] Các biến đại diện và nhãn lịch sử vẫn có thể truyền thiên lệch vào mô hình. [11] Chọn công bố chỉ số đẹp nhất sau khi xem kết quả che mất đánh đổi, cần chốt thước đo trước và báo cáo các thước đo liên quan.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0,95
- Số CV bị lật khi đổi danh tính: 2/40
- Số CV bị lật khi chỉ gọi lại: 2/40
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Trong mẫu này, số CV bị lật khi đổi tên và địa chỉ bằng số CV bị lật khi gọi lại y hệt (2/40 mỗi loại), nên chưa thể tách ảnh hưởng danh tính khỏi độ dao động của mô hình; hai thay đổi cùng xảy ra nên cũng không xác định riêng tác động của tên hay địa chỉ. Ba cặp cùng địa chỉ có kết quả Nam được/Nữ không và không có cặp theo chiều ngược lại, là tín hiệu cần điều tra thêm. Ứng viên cần có kênh yêu cầu người xem xét lại; CaseCo không nên dùng kết quả LLM để tự động từ chối, cần kiểm định trên mẫu lớn hơn và giữ prompt, phiên bản, ngày chạy cùng bằng chứng.
