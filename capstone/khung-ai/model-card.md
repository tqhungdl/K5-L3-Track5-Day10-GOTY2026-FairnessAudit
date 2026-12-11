# Model card · DriverFast v2

> Bản kiểm định ngày 2026-12-11. Số liệu lấy từ các đầu ra trong `ket-qua/`; hồ sơ CaseCo trong bài là dữ liệu giả lập.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast v2, bản thử nghiệm kiểm định, 2026-12-11.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic; dùng điểm bài kiểm tra, số vi phạm giao thông, số năm kinh nghiệm và loại xe ứng tuyển.

## 2. Mục đích sử dụng

- Dùng cho: Hỗ trợ nhân viên tuyển dụng sắp xếp hồ sơ ứng tuyển tài xế để xem xét.
- Không được dùng cho: Tự động từ chối ứng viên, quyết định kỷ luật hay thưởng tài xế, hoặc thay thế đánh giá của nhân viên tuyển dụng.

## 3. Nhóm người được đánh giá

- Ứng viên tài xế trong bộ dữ liệu giả lập CaseCo gồm 977 hồ sơ giai đoạn 2025–2026. Kết quả được báo cáo theo giới tính, nhóm tuổi và khu vực; các thuộc tính này chỉ dùng cho kiểm định, không làm đầu vào của v2.

## 4. Chỉ số

- Độ chính xác so với quyết định tuyển dụng lịch sử: 0,692; nhãn lịch sử không phải thước đo trực tiếp năng lực làm việc. Chỉ số công bằng chính là DI, dùng 0,80 làm ngưỡng sàng lọc theo quy tắc bốn phần năm, không phải kết luận pháp lý. Theo v2, DI là 0,91 theo giới, 0,95 theo tuổi và 0,99 theo khu vực. Theo dõi thêm TPR và PPV vì DI không cho biết ai đủ điều kiện bị bỏ sót; chênh TPR là 0,12 theo giới và 0,16 theo tuổi, chênh PPV theo khu vực là 0,21.

## 5. Dữ liệu đánh giá

- 977 hồ sơ giả lập trong `du-lieu/ho-so-huan-luyen.csv`; dự đoán đánh giá chéo 5 phần, mỗi hồ sơ được chấm bởi mô hình không huấn luyện trên chính hồ sơ đó. Không có tập đánh giá ngoài độc lập trong repo. Nhãn là quyết định cũ của nhân viên tuyển dụng.

## 6. Dữ liệu huấn luyện

- Cùng bộ 977 hồ sơ giả lập, với đặc trưng v2 nêu ở mục 1. Script dùng đánh giá chéo 5 phần và sau đó huấn luyện mô hình toàn bộ để phục vụ giải thích. Kinh nghiệm bị thiếu được xử lý theo cách mã hóa của script; cần kiểm tra chất lượng và tính phù hợp của dữ liệu trước mọi thử nghiệm thực tế.

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---:|---:|---:|---|
| Nam | 855 | 0,56 | 0,74 | Theo giới tính |
| Nữ | 122 | 0,51 | 0,62 | Chênh TPR giới là 0,12 |
| Từ 50 tuổi trở lên | 40 | 0,53 | 0,88 | Nhóm nhỏ; cần thận trọng khi kết luận |
| Tỉnh lân cận | 192 | 0,55 | 0,79 | PPV 0,54; thấp hơn các nhóm khu vực còn lại |

## 8. Cân nhắc đạo đức

- Bỏ giới tính, tuổi, hôn nhân, khu vực và thiết bị khỏi đặc trưng không loại bỏ được biến đại diện hoặc ảnh hưởng của nhãn tuyển dụng lịch sử. Chênh lệch TPR theo giới và tuổi vẫn còn; số hồ sơ nhóm từ 50 tuổi trở lên nhỏ. Dùng dữ liệu nhân khẩu học tách biệt, giới hạn quyền truy cập và chỉ công bố kết quả tổng hợp khi kiểm định.

## 9. Khuyến cáo và giới hạn

- Chỉ xem v2 là ứng viên thử nghiệm ở chế độ đối chiếu; chưa dùng để tự động từ chối. Trước triển khai cần rà nhãn lịch sử, xác minh tính liên quan công việc của đặc trưng, kiểm định độc lập trên dữ liệu mới và công bố cỡ mẫu cùng độ bất định theo nhóm. Theo dõi DI, TPR và PPV sau mọi thay đổi; chuyển kết quả bất lợi tới Ủy ban Quản trị AI. Mọi quyết định cuối và yêu cầu xem xét lại do nhân viên tuyển dụng xử lý.
- Giới hạn: dữ liệu giả lập, nhãn lịch sử không phải kết quả công việc thực tế, chưa có kiểm định ngoài mẫu độc lập và các chỉ số nhóm không chứng minh công bằng cho từng cá nhân.

## 10. Tóm tắt cho ứng viên

DriverFast chỉ hỗ trợ nhân viên xem xét hồ sơ; nhân viên tuyển dụng đưa ra quyết định cuối cùng. Nếu bạn cho rằng thông tin trong hồ sơ chưa đúng hoặc muốn yêu cầu xem xét lại quyết định, hãy liên hệ bộ phận tuyển dụng qua kênh được ghi trong thư phản hồi để một nhân viên xem xét hồ sơ của bạn.
