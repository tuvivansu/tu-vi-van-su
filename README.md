# Tử Vi Vạn Sự: mã nhúng và dữ liệu mở

[Tiếng Việt](#dùng-nhanh) · [English](#english)

Kho này dành cho người làm web, blog và người cần dữ liệu Việt Nam có cấu trúc. Trong kho có:

- **Mã nhúng** lịch âm, xem ngày, tra tỉnh thành và các công cụ khác của [Tử Vi Vạn Sự](https://tuvivansu.com/).
- **Dữ liệu mở**: 34 tỉnh thành mới, 63 tỉnh thành cũ, 696 đơn vị cấp huyện cũ, bảng 60 can chi và nạp âm. Có cả CSV và JSON.

![Thẻ Hôm nay âm lịch và khung tra cứu](hinh/xem-truoc.png)

## Dùng nhanh

### Thẻ âm lịch nhỏ cho chân trang, thanh bên

```html
<iframe src="https://tuvivansu.com/nhung/the/am-lich/?nen=sang" title="Hôm nay âm lịch – Tử Vi Vạn Sự" width="100%" height="180" style="display:block;width:100%;max-width:100%;border:0;color-scheme:normal;background:transparent" loading="lazy" data-tvnhung></iframe>
<script async src="https://tuvivansu.com/wp-content/plugins/tuvi-nhung/assets/gan.js"></script>
```

| Tham số | Giá trị | Ý nghĩa |
|---|---|---|
| `nen` | `toi`, `sang`, `trong` | nền thẻ, `trong` là trong suốt |
| `chu` | mã màu, ví dụ `ffffff` | màu chữ, viết không có dấu # |
| `nhan` | mã màu | màu số ngày âm |
| `gio` | `1` | thêm giờ hoàng đạo |

### Một công cụ đầy đủ

```html
<iframe src="https://tuvivansu.com/nhung/lich-am/" title="Lịch âm hôm nay – Tử Vi Vạn Sự" width="100%" height="760" style="display:block;width:100%;max-width:100%;border:0" loading="lazy" data-tvnhung></iframe>
<p style="margin:6px 0 0;font-size:13px">Nguồn: <a href="https://tuvivansu.com/lich-am/" target="_blank" rel="nofollow noopener">Lịch âm hôm nay – Tử Vi Vạn Sự</a></p>
<script async src="https://tuvivansu.com/wp-content/plugins/tuvi-nhung/assets/gan.js"></script>
```

Đổi `lich-am` thành công cụ khác trong [danh sách công cụ](DANH-SACH-CONG-CU.md). Dòng `<script>` giúp khung tự cao theo nội dung. Trang nào không cho chèn script thì bỏ dòng ấy, khung vẫn chạy với chiều cao cố định.

Dán vào WordPress bằng khối **HTML tùy chỉnh**, vào Blogger bằng tiện ích **HTML/JavaScript**. Trang mẫu nằm ở [`vi-du/`](vi-du/).

## Dữ liệu

| Tệp | Số dòng | Nội dung |
|---|---|---|
| `34-tinh-thanh-moi` | 34 | tỉnh thành sau sắp xếp, gộp từ đâu, diện tích, dân số, số xã phường, biển số |
| `63-tinh-thanh-cu` | 63 | tỉnh thành trước 01/07/2025 và nay thuộc đâu |
| `696-quan-huyen-cu` | 696 | quận, huyện, thị xã, thành phố cấp huyện cũ và tỉnh hiện nay |
| `60-can-chi-nap-am` | 60 | can chi, âm dương, ngũ hành, nạp âm, năm tương ứng 1924–2043 |

Giải thích từng cột, nguồn và những chỗ cần lưu ý: [du-lieu/README.md](du-lieu/README.md).

```python
import csv

with open("du-lieu/63-tinh-thanh-cu.csv", encoding="utf-8") as f:
    nay = {r["ten"]: r["nay_thuoc"] for r in csv.DictReader(f)}

print(nay["Bến Tre"])  # Vĩnh Long
```

## Kho này không có gì

Mã nguồn của website và lời luận không nằm ở đây. Công cụ nhúng chạy trên máy chủ của Tử Vi Vạn Sự, nên có bản mới thì khung đã gắn tự cập nhật.

Các công cụ dựa trên lịch pháp và quan niệm truyền thống, dùng để tham khảo.

## Điều kiện dùng

- Mã nhúng: miễn phí, không cần đăng ký. Giữ dòng ghi nguồn dưới khung.
- Dữ liệu: dùng lại tự do, kể cả cho việc kinh doanh, miễn là ghi nguồn. Xem [LICENSE.md](LICENSE.md).
- Tên, logo và hình ảnh của Tử Vi Vạn Sự không thuộc phạm vi giấy phép ấy.

Thấy số liệu sai, anh chị mở một [issue](../../issues) và kèm nguồn đối chiếu.

## English

Embeddable widgets and open data from [Tử Vi Vạn Sự](https://tuvivansu.com/), a Vietnamese site for the lunar calendar and traditional astrology.

- **Widgets**: paste the HTML above to show today's Vietnamese lunar date or a full tool. No sign-up. Interface in Vietnamese.
- **Data** (CSV and JSON, UTF-8): the 34 provinces and cities of Vietnam since 1 July 2025, the 63 former ones, the 696 former districts mapped to their current province, and the 60-year sexagenary cycle with nạp âm (nayin) elements.
- **Licence**: data under CC BY 4.0. The website's source code is not published here.
