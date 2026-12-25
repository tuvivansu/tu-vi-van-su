# Dữ liệu

Mỗi bảng có hai bản cùng nội dung: `.csv` và `.json`, mã hóa UTF-8. Trong CSV, ô có nhiều giá trị ngăn nhau bằng ` | `; trong JSON là một mảng.

Mở CSV bằng Excel: chọn **Data → From Text/CSV**, mã hóa **65001: Unicode (UTF-8)**. Bấm đúp vào tệp dễ bị lỗi dấu và mất số 0 ở đầu mã vùng.

## `34-tinh-thanh-moi`

| Cột | Ý nghĩa |
|---|---|
| `ma` | tên viết không dấu, dùng làm khóa |
| `loai_hien_nay` | loại đơn vị tính đến tháng 12/2026 |
| `loai_01_07_2025` | loại đơn vị vào ngày 01/07/2025 |
| `gop_tu` | các tỉnh thành cũ hợp thành |
| `dien_tich_km2` | theo nghị quyết hoặc đề án sắp xếp |
| `dan_so_tb_2024` | tổng dân số trung bình năm 2024 của các tỉnh cũ |
| `so_xa`, `so_phuong`, `so_dac_khu` | số đơn vị cấp xã vào ngày 01/07/2025, cả nước 3.321 |
| `bien_so` | đầu biển số xe |

## `63-tinh-thanh-cu`

Tỉnh thành đến hết ngày 30/06/2025: tỉnh lỵ, diện tích, dân số trung bình 2024, biển số, mã vùng điện thoại, số đơn vị cấp huyện và tỉnh thành hiện nay.

## `696-quan-huyen-cu`

Đơn vị cấp huyện có ngay trước ngày 01/07/2025, kèm loại, tỉnh cũ và tỉnh hiện nay. Cấp huyện đã bỏ từ ngày này. Một huyện cũ thường được chia thành nhiều xã, phường, bảng này không ghi đến cấp xã.

## `60-can-chi-nap-am`

`nam_am_lich` là năm âm lịch. Người sinh trước Tết thuộc can chi của năm âm trước đó. Tên nạp âm theo cách gọi quen ở Việt Nam; có sách chép "Đại Dịch Thổ" thay cho "Đại Trạch Thổ".

## Nguồn

- Nghị quyết 202/2025/QH15 về sắp xếp đơn vị hành chính cấp tỉnh và các đề án kèm theo.
- Niên giám thống kê 2024 và 2025 của Cục Thống kê: diện tích và dân số tỉnh cũ, dân số tỉnh mới tính bằng cách cộng các tỉnh cũ.
- Bảng can chi, ngũ hành, nạp âm: tính theo lịch pháp truyền thống.

## Lưu ý

- `dien_tich_km2` của tỉnh mới và tổng diện tích các tỉnh cũ có thể lệch nhau chút ít vì lấy từ hai loại văn bản.
- Bảng do Tử Vi Vạn Sự tổng hợp, không phải tài liệu của cơ quan nhà nước. Việc cần giá trị pháp lý thì đối chiếu văn bản gốc.
- Từ 01/07/2025 có tỉnh lên thành phố và lập thêm phường, nên số xã, phường hiện nay có thể khác bảng.
