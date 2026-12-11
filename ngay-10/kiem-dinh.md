# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0,708
- Nhóm và chỉ số đáng lo nhất: Khu vực, nhóm TINH_LAN_CAN (n=192): tỷ lệ duyệt 0,29 so với 0,60 ở nội thành (n=427) và ngoại thành (n=358), DI 0,47. PP theo khu vực chỉ chênh 0,01 nên nhìn riêng PP sẽ bỏ sót chênh lệch này. DI theo tuổi 0,78 cũng dưới 0,80, nhưng nhóm từ 50 tuổi chỉ có n=40 nên kết luận dè dặt.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0,80
- Vì sao chọn chỉ số này cho DriverFast: Đây là quyết định trao cơ hội việc làm, còn nhãn là quyết định cũ của nhân viên tuyển dụng, vốn duyệt ít hơn cho ứng viên tỉnh lân cận. EO, EODDS và PP đều so với nhãn này nên có thể lặp lại thiên lệch cũ; DI chỉ so tỷ lệ duyệt giữa các nhóm. Ngưỡng 0,80 theo quy tắc bốn phần năm, dùng làm mốc sàng lọc, không phải kết luận pháp lý. DI không cho biết từng quyết định có đúng không, nên nhóm theo dõi thêm EO: ở v1, giới tính đạt DI (0,85) nhưng TPR của nữ (n=122) vẫn thấp hơn nam 0,13.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lý do chọn đặc trưng v2: Giữ điểm kiểm tra, số lần vi phạm, số năm kinh nghiệm và loại xe vì liên quan tới kỹ năng, an toàn hoặc loại dịch vụ ứng tuyển. Bỏ khu vực, thiết bị, tuổi, giới tính và tình trạng hôn nhân. Sàng lọc F03 cho thấy kinh nghiệm có liên hệ với giới tính (Cramér’s V = 0,30), nên đây vẫn là biến cần kiểm định và xác minh trước khi triển khai.
- Lệnh đã chạy: `python scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt`, sau đó `python scripts/do_cong_bang.py --ten v2 --so-sanh v1`.
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI giới tính 0,85 → 0,91, nhóm tuổi 0,78 → 0,95, khu vực 0,47 → 0,99. Cả ba đạt ngưỡng 0,80.
- Độ chính xác v2: 0,692
- Đánh đổi: Mức khớp với quyết định cũ giảm từ 0,708 xuống 0,692. Chênh TPR theo giới giảm từ 0,13 xuống 0,12 và theo khu vực từ 0,21 xuống 0,08, nhưng theo tuổi tăng từ 0,03 lên 0,16. Chênh PPV tăng theo giới từ 0,10 lên 0,14 và theo khu vực từ 0,01 lên 0,21. Chênh FPR theo giới tăng từ khoảng 0,01 lên 0,07 khi đối chiếu các tỷ lệ đã làm tròn trong bảng.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H01006
- Hai lý do chính, viết cho ứng viên: Hồ sơ của bạn có ghi nhận một lần vi phạm giao thông. Kết quả bài kiểm tra lái xe của bạn cũng làm giảm kết quả đánh giá hồ sơ.
- Điều gì sẽ đổi kết quả: Với các thông tin khác giữ nguyên, nếu bạn thi lại và đạt thêm hai điểm thì hồ sơ sẽ qua bước sàng lọc.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: Chỉ thử nghiệm ở chế độ đối chiếu, chưa dùng v2 để tự động từ chối. Tuyển dụng cần xác minh kinh nghiệm từ hồ sơ và rà nhãn lịch sử theo tiêu chí năng lực lái xe thống nhất. Đội kiểm định cần đo lại DI, TPR và PPV trên dữ liệu độc lập, công bố cỡ mẫu và khoảng bất định theo nhóm. Nhân viên tuyển dụng chịu trách nhiệm quyết định cuối và tiếp nhận yêu cầu đính chính hoặc xem xét lại.
