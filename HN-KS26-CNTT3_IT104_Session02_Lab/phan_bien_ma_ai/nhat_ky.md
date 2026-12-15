# Nhật ký giữ - sửa - loại bỏ: trang Trạm sạc để bàn Tổ Ong H6

Họ tên: Nguyễn Ngọc Tú
Lớp: HN-KS26-CNTT3

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm, bề rộng ở chế độ thiết bị, điều thấy ở thẻ Elements.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Script: mục "Phần tử gốc html có lang" đạt; trình kiểm không báo gì về dòng 2 |
| `<meta charset="UTF-8">` (dòng 4) | Giữ | Khai báo UTF-8 đứng đầu `<head>` | Script: mục "Khai báo bảng mã UTF-8 đứng đầu head" đạt |
| Thiếu thẻ `viewport` trong `<head>` (dòng 5) | Giữ | Đã có sẵn thẻ viewport chuẩn | Script: mục "Thẻ viewport trong head" đạt; F12 (390 px): chữ rõ |
| `<img ... width="560" height="420">` (dòng 10) | Sửa | Đổi thành `width="360" height="270"` tỉ lệ 4:3 để vừa khung 390 px | Elements (390 px): trước rộng 560 px gây cuộn ngang; sau rộng 360 px vừa khung |
| `<p>Mở hộp...` lồng `<ul>` và `</p>` (dòng 19–25) | Sửa | Thẻ `<p>` không được chứa `<ul>`; đóng `</p>` ở dòng 19, xóa `</p>` dòng 25 | W3C báo lỗi *"No p element in scope..."* (dòng 25); Elements tự tách `<p></p>` |
| `<h4>Cổng sạc</h4>`, `<h4>Kích thước...</h4>` (dòng 27, 58) | Sửa | Đổi thành `<h3>` để không nhảy cấp từ `<h2>` (dòng 26) | Script: mục "cấp tiêu đề không nhảy bậc" Chưa đạt -> Đạt |
| `<tfoot>...</tfoot>` (dòng 52–56) | Loại bỏ | Ngoài phạm vi Session 01; đưa hàng `colspan="3"` vào cuối `<tbody>` | Script: mục "Chỉ dùng thẻ đã học ở buổi này" Chưa đạt -> Đạt |
| `<b>H6-01</b>` (dòng 67) | Sửa | Đổi sang `<strong>H6-01</strong>` đúng thẻ Session 01 | Script: mục "Chỉ dùng thẻ đã học ở buổi này" Chưa đạt -> Đạt |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | Trình kiểm W3C | Chế độ thiết bị 390 px | Thẻ Elements |
|---|---|---|---|---|
| Ảnh rộng 560 px vượt khung 390 px | không | không | thấy | thấy |
| Lồng `<ul>` trong `<p>` | Thấy | Thấy | Không | Thấy |
| Nhảy bậc tiêu đề `<h2>` xuống `<h4>` | Thấy | Không | Không | Thấy |
| Dùng `<tfoot>` và `<b>` ngoài Session 01 | Thấy | Không | Không | Thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Giải thích các lỗi HTML trong `trang-ai.html` và gợi ý kích thước ảnh cho màn hình 390 px
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Đóng `</p>` trước `<ul>`, đổi `<h4>` thành `<h3>`, bỏ `<tfoot>`, thay `<b>` bằng `<strong>`, chỉnh ảnh `360x270`. Kiểm chứng qua `kiem_tra.py` (đạt hết), W3C (0 lỗi) và F12 390 px (không cuộn ngang).
- Đề xuất tôi loại, và vì sao: Bỏ gợi ý thêm thẻ `viewport` vì dòng 5 trong tệp gốc đã có sẵn.
