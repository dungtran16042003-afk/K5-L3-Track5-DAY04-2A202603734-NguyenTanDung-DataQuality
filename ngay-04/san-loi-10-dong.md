# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Nhóm NguyenTanDung

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | — | Đủ cột; dat_luc 08:02 < ket_thuc_luc 08:31 < ghi_nhan_luc 08:32; kenh = ung_dung; gia_cuoc_vnd = 64000 | — |
| 2 | CX1002 | Lỗi | Đầy đủ | gia_cuoc_vnd trống ở chuyến trang_thai = hoan_thanh | Tài chính |
| 3 | CX1003 | Lỗi | Hợp lệ | kenh = "Doi tac", ngoài miền ung_dung/doi_tac/doanh_nghiep (đúng ra doi_tac) | Marketing |
| 4 | CX1004 | Lỗi | Nhất quán | ket_thuc_luc 08:05 sớm hơn dat_luc 08:20: chuyến kết thúc trước khi bắt đầu | Data Science |
| 5 | CX1005 | Lỗi | Kịp thời | ghi_nhan_luc = 2026-11-25 10:15, trễ 3 ngày so với ket_thuc_luc 2026-11-22 09:01 (các dòng khác trễ 1 phút) | Tài chính |
| 6 | CX1005 | Lỗi | Duy nhất | chuyen_id CX1005 trùng dòng 5; hai dòng chỉ khác ghi_nhan_luc. Dãy mã nhảy từ CX1005 sang CX1007 | Tài chính |
| 7 | CX1007 | Lỗi | Chính xác | gia_cuoc_vnd = 47 cho chuyến 22 phút (08:30–08:52), dưới sàn giá 5.000 trong vi-du.md; nghi nhập nghìn đồng thay vì đồng | Tài chính |
| 8 | CX1008 | Lỗi | Hợp lệ | tai_xe_id = "TX0023-B", sai định dạng TX + 4 chữ số; giống TX0023 ở dòng 2 | Data Science |
| 9 | CX1009 | Lỗi | Chính xác | ket_thuc_luc = 2026-12-22, lệch đúng một tháng so với dat_luc 2026-11-22 (chuyến dài 30 ngày), lại sau ghi_nhan_luc 2026-11-22 09:06 | Tài chính |
| 10 | CX1010 | Lỗi | Hợp lệ | gia_cuoc_vnd = -45000, giá cước âm nằm ngoài miền giá trị (phải > 0) | Tài chính |

**Cặp chấm chéo là:** hann1holic
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** Dòng 7 (CX1007): chúng tôi ghi Lỗi, hann1holic ghi Nghi vấn; chốt Lỗi vì giá 47 VND cho chuyến 22 phút nằm dưới sàn giá 5.000 VND trong vi-du.md, tức vi phạm một quy tắc đã biết, nghi nhập theo nghìn đồng
