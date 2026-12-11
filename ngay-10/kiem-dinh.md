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

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): …
- Lệnh đã chạy: …
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: …
- Độ chính xác v2: …
- Đánh đổi: …

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): …
- Hai lý do chính, viết cho ứng viên: …
- Điều gì sẽ đổi kết quả: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): …
- Điều kiện hoặc việc còn phải làm: …
