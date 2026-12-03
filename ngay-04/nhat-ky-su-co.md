# Nhật ký sự cố chất lượng dữ liệu · Nhóm NguyenTanDung

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2 và tiếp theo theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
### DQ-1 · 15 dòng thanh toán HK02 ghi đơn vị "nghin_VND" lọt vào doanh thu tuần 48

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | chưa có quy tắc (chưa có quy tắc nào kiểm `thanh_toan.don_vi`) |
| Phát hiện lúc, bởi | 2026-12-03 · hồ sơ chất lượng Lab 4 chặng 1, chạy trên hai file tuần 48 (dữ liệu trích 2026-11-30 06:00) |
| Mức độ | 1 · 15 dòng thanh toán thành công, báo cáo doanh thu cộng thẳng `so_tien` không xét đơn vị (D5), nên lỗi đã chạm doanh thu báo cáo |
| Owner | Trưởng khối Tài chính |
| SLA | 8 giờ (1 ngày làm việc) để khoanh vùng và báo owner |
| Ảnh hưởng | Doanh thu theo kênh `doi_tac` của tuần 48 trong bảng `doanh_thu_theo_kenh` (dashboard của Giám đốc Kinh doanh) thiếu khoảng 1.510.488 VND, vì 1.512 bị cộng như VND thay cho 1.512.000 VND; chưa rõ 15 dòng đã dùng để đối soát hay thanh toán với HK02 chưa |
| Trạng thái | đang xử lý |

**Dữ kiện:** D1: phát hiện ngày 2026-12-03 bởi hồ sơ chất lượng Lab 4 chặng 1 trên hai file tuần 48, chưa có quy tắc nào kiểm cột `don_vi`. D2: `thanh_toan_tuan48.csv` có 15 dòng `don_vi` = "nghin_VND" thay vì "VND", `thoi_diem` từ 2026-11-23 15:38 đến 2026-11-28 22:54, tất cả `trang_thai` = thanh_cong; tổng `so_tien` của 15 dòng ghi là 1.512 (tức 1.512.000 VND), 307 dòng còn lại ghi VND, tổng 28.953.000. D3: 15 chuyến tương ứng đều thuộc `doi_tac_id` = HK02 (`kenh` = doi_tac), là toàn bộ chuyến HK02 trong tuần, không chuyến HK02 nào có thanh toán đơn vị VND. D4: bốn trong 15 chuyến này có `gia_cuoc_vnd` trong bảng `chuyen_di` chỉ 26 đến 107, nhỏ bất thường, khớp với đơn vị nghìn đồng. D5: báo cáo doanh thu cộng `so_tien` mà không xét `don_vi` (bước 3 của pipeline, `du-lieu/sql/03_doanh_thu_theo_kenh.sql`, dòng `SUM(t.so_tien)`). D6: đối tác HK02 không có kênh nào để báo trước khi đổi đơn vị tiền (theo ví dụ HK02 ở bài giảng, người làm bài xác nhận). D7: CaseCo chưa có hợp đồng dữ liệu với đối tác HK02 (theo ví dụ HK02 ở bài giảng, người làm bài xác nhận).

**5 lần vì sao**

1. Vì sao doanh thu tuần 48 từ 15 chuyến HK02 bị tính sai? Vì báo cáo doanh thu cộng `so_tien` mà không xét `don_vi` (D5), nên 15 dòng ghi "nghin_VND" bị cộng như VND, trong khi `gia_cuoc_vnd` của 4 chuyến chỉ 26 đến 107, khớp đơn vị nghìn (D4).
2. Vì sao 15 dòng này mang đơn vị "nghin_VND" thay vì chuẩn "VND"? Vì cả 15 dòng đều thuộc đối tác HK02, là toàn bộ chuyến HK02 trong tuần và không chuyến nào ghi VND (D3), nên đây là cách đối tác gửi dữ liệu trong giai đoạn này, không phải lỗi rời rạc từng dòng (D2).
3. Vì sao hệ thống nạp nhận một đơn vị khác chuẩn từ HK02 mà không chặn hay quy đổi? Vì chưa có quy tắc nào kiểm cột `don_vi` (D1), nên giá trị "nghin_VND" đi thẳng vào kho mà không qua bước kiểm định dạng và miền giá trị.
4. Vì sao chưa có quy tắc kiểm `don_vi` và chưa có bước chuẩn hóa đơn vị cho dữ liệu đối tác? Vì CaseCo chưa có hợp đồng dữ liệu với HK02 (D7), không có cam kết ràng buộc định dạng và đơn vị đầu vào mà đối tác phải tuân theo.
5. Vì sao HK02 đổi đơn vị tiền mà CaseCo không biết trước để kịp xử lý? Vì HK02 không có kênh nào để báo trước khi đổi đơn vị tiền (D6), và chưa có hợp đồng dữ liệu (D7) ràng buộc nghĩa vụ báo trước.

**Nguyên nhân gốc:** CaseCo chưa có hợp đồng dữ liệu với đối tác HK02 quy định đơn vị tiền cố định và nghĩa vụ báo trước khi đổi, và chưa có quy tắc kiểm `don_vi` ở bước nạp, nên dòng "nghin_VND" đi thẳng vào kho và lọt vào báo cáo · **Nhánh xương cá:** quy trình

**Sửa ở nguồn:** lập hợp đồng dữ liệu với HK02 cố định đơn vị tiền là VND và có kênh báo trước nếu đổi; thêm bước kiểm định dạng hoặc quy đổi đơn vị khi nạp `thanh_toan` trước khi vào kho; sửa báo cáo doanh thu để quy đổi theo `don_vi` thay vì cộng thẳng `so_tien` · **Quy tắc mới:** chiều Hợp lệ, `thanh_toan.don_vi` chỉ nhận "VND", ngưỡng 0 dòng ngoài "VND" mỗi ngày, cảnh báo ngay khi có từ 1 dòng lệch chuẩn (thẻ đầy đủ viết ở quy-tac-cde.md) · **Cần hỏi thêm:** (1) có đồng ý chốt hướng sửa gồm hợp đồng dữ liệu HK02, bước quy đổi đơn vị khi nạp và sửa công thức báo cáo doanh thu không, hỏi Trưởng khối Tài chính; (2) ai đứng ra đàm phán hợp đồng dữ liệu và kênh báo trước thay đổi với HK02, hỏi nhóm xác nhận người phù hợp phía quản lý quan hệ đối tác; (3) 15 dòng này đã dùng để thanh toán hay đối soát với HK02 chưa, có cần điều chỉnh ngược không, hỏi Kế toán doanh thu
