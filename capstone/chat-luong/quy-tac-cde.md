# Quy tắc chất lượng cho CDE · Nhóm NguyenTanDung

> **Cuối buổi (phần capstone 2:25–2:45):** dùng skill `caseco-dq-rule` nháp ít nhất hai quy tắc cho mỗi CDE
> `chuyen_di.gia_cuoc_vnd`, `chuyen_di.trang_thai`, `chuyen_di.tai_xe_id`. Nhóm quyết ngưỡng và owner.
> Dòng **Nguồn:** ghi `Nhóm` nếu nhóm tự viết. Nếu dùng AI, ghi tên công cụ thực tế và phần nhóm chỉnh, ví dụ `Codex, nhóm sửa cách đo`. Đây là thói quen minh bạch về đóng góp của AI, dùng lại ở Ngày 13.
>
> **Trước buổi Ngày 5:** thêm thẻ tới ít nhất 12 quy tắc (DQ-R07 trở đi), phủ đủ sáu chiều, có `chuyen_di.kenh`
> và `thanh_toan.so_tien`/`thanh_toan.don_vi`, ít nhất một quy tắc đối chiếu hai bảng. Mỗi thẻ có
> **Hành động khi trượt:** `chặn`, `cảnh báo` hoặc `cách ly`, và một câu SQL cùng mã trong `dq_rules.sql`.
>
> Owner phải trùng `capstone/skills/caseco-dq-rule/references/owners.md`. Ngưỡng là con số.
> "Khi trượt" ghi "Mở sự cố mức 1/2/3, báo <ai>". Cách viết theo `capstone/skills/caseco-dq-rule/assets/the-quy-tac.md`.

### DQ-R01 · Chuyến hoàn thành phải có giá cước

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · mọi chuyến có `trang_thai` = `hoan_thanh` |
| Ngưỡng | 0 chuyến hoàn thành trống `gia_cuoc_vnd` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R01 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Trưởng khối Tài chính |
| Khi trượt | Mở sự cố mức 2, báo Trưởng khối Tài chính |
| Phục vụ quyết định | Tài chính đối soát từng chuyến hoàn thành giữa giá cước và tiền thanh toán, và quyết định chuyến nào cần điều chỉnh; chuyến trống giá không đối soát được và bị bỏ khỏi giá trung bình `gia_tb_vnd` ở bước 4 của pipeline |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên e7e7c0e2); sửa lại: ngưỡng từ 0,5% thành 0 chuyến, người báo từ Kế toán doanh thu thành Trưởng khối Tài chính (owner theo owners.md), viết lại ô Phục vụ quyết định theo bước 4 của pipeline, thêm cách chạy hằng ngày; mức 2 và câu SELECT giữ như bản nháp; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** cảnh báo

### DQ-R02 · Giá cước dương nhưng quá nhỏ so với chuyến

| Trường | Giá trị |
|---|---|
| Chiều | Chính xác |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · chuyến `hoan_thanh` có giá lớn hơn 0; giá 0 có `ma_khuyen_mai` là chuyến miễn phí hợp lệ nên không tính |
| Ngưỡng | 0 chuyến có giá lớn hơn 0 và dưới 5.000 VND mỗi ngày (sàn 5.000 VND là đề xuất, chờ owner xác nhận) |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R02 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Trưởng khối Tài chính |
| Khi trượt | Mở sự cố mức 1, báo Trưởng khối Tài chính |
| Phục vụ quyết định | Nhóm Khoa học dữ liệu chấm điểm tài xế để xếp chuyến ưu tiên và thưởng tuần từ giá trung bình ở bước 4; giá nghi nhập theo nghìn đồng kéo giá trung bình xuống và chạm thưởng tuần, và Tài chính cần biết nguồn nào ghi sai đơn vị |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên e7e7c0e2); sửa lại: chiều từ Hợp lệ thành Chính xác, điều kiện từ không lớn hơn 0 hoặc dưới 5.000 thành lớn hơn 0 và dưới 5.000 (giá 0 có mã khuyến mãi là hợp lệ, giá âm là loại lỗi khác), ngưỡng từ 0,5% thành 0 chuyến, mức từ 2 thành 1, viết lại ô Phục vụ quyết định; câu SELECT của bản nháp đếm cả giá 0 và giá âm nên không dùng; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** cách ly

### DQ-R03 · Trạng thái chuyến nằm trong hai giá trị cho phép

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.trang_thai` · mọi chuyến đã nạp, so khớp đúng từng ký tự (không cắt khoảng trắng) |
| Ngưỡng | 0 chuyến có `trang_thai` trống hoặc khác `hoan_thanh` và `huy` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R03 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Giám đốc Vận hành |
| Phục vụ quyết định | Bước 1 của pipeline chỉ giữ chuyến có `trang_thai` = `hoan_thanh` đúng từng ký tự; giá trị lệch (ví dụ dấu cách thay cho gạch dưới) làm chuyến rơi khỏi `stg_chuyen_di`, nên số chuyến và doanh thu theo kênh trên dashboard của Giám đốc Kinh doanh bị thiếu |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên 17918a74); sửa lại: bỏ hàm cắt khoảng trắng khỏi điều kiện vì bước 1 so khớp đúng từng ký tự, thêm trường hợp trống, ngưỡng từ không quá 0% thành 0 chuyến, mức từ 2 thành 1, người báo từ Điều phối viên vận hành thành Giám đốc Vận hành, viết lại ô Phục vụ quyết định theo bước 1 và 3 của pipeline; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** chặn

### DQ-R04 · Chuyến hủy không có thanh toán thành công

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` đối chiếu `thanh_toan.trang_thai` qua `chuyen_id` · chuyến có `trang_thai` = `huy` |
| Ngưỡng | 0 chuyến hủy có thanh toán `thanh_cong` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R04 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Giám đốc Vận hành và Trưởng khối Tài chính |
| Phục vụ quyết định | Tài chính quyết định hoàn tiền hay giữ khoản thanh toán của chuyến hủy; bước 3 chỉ cộng thanh toán của chuyến hoàn thành nên khoản này nằm ngoài doanh thu theo kênh |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên 17918a74); điều kiện của thẻ này được viết lại hẳn: bản nháp kiểm trạng thái so với ket_thuc_luc, trộn lỗi Đầy đủ (chuyến hoàn thành thiếu giờ kết thúc) với một quy ước về chuyến hủy chưa được xác nhận, nên thay bằng kiểm chuyến hủy so với thanh toán theo mục Nhất quán của skill hồ sơ; ngưỡng 0 chuyến, mức 1, người báo và ô Phục vụ quyết định cũng do chỉnh lại; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** cảnh báo

### DQ-R05 · Chuyến hoàn thành phải có mã tài xế

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · mọi chuyến có `trang_thai` = `hoan_thanh` |
| Ngưỡng | 0 chuyến hoàn thành trống `tai_xe_id` mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R05 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Giám đốc Vận hành |
| Phục vụ quyết định | Bước 4 bỏ dòng trống `tai_xe_id` (điều kiện `tai_xe_id IS NOT NULL`), nên chuyến đó không được tính cho tài xế nào trong mô hình chấm điểm dùng để xếp chuyến ưu tiên và thưởng tuần; Vận hành cần biết chuyến nào chưa gán tài xế để xử lý trước lần chạy 07:00 thứ Hai của bước 4 |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên b70120c5); sửa lại: ngưỡng từ 0,5% thành 0 chuyến, mức từ 2 thành 1, người báo từ Điều phối viên vận hành thành Giám đốc Vận hành, viết lại ô Phục vụ quyết định theo bước 4 của pipeline (bản nháp nói chấm công và thu nhập tài xế, repo không có căn cứ); câu SELECT giữ như bản nháp; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** cảnh báo

### DQ-R06 · Mã tài xế đúng mẫu TX và 4 chữ số

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · mọi chuyến có `tai_xe_id` không trống |
| Ngưỡng | 0 chuyến có `tai_xe_id` không đúng mẫu `TX` + 4 chữ số mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R06 · chạy lúc 06:00 hằng ngày, trên bản trích trước khi chạy bước 1 của pipeline |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Giám đốc Vận hành |
| Phục vụ quyết định | Bước 4 gom theo `tai_xe_id`; mã sai mẫu (ví dụ có hậu tố), nếu là cùng một tài xế, tách thành hai mã và làm số chuyến, giá trung bình, tỷ lệ hủy của từng mã lệch trong mô hình chấm điểm xếp chuyến ưu tiên và thưởng tuần |

**Nguồn:** Claude Code, skill caseco-dq-rule nháp (phiên b70120c5); sửa lại: ngưỡng từ 0,5% thành 0 chuyến, mức từ 3 thành 1 vì bước 4 gom theo mã, người báo từ Điều phối viên vận hành thành Giám đốc Vận hành, viết lại ô Phục vụ quyết định (bản nháp nói đối soát với hệ thống chấm công bên ngoài, repo không có căn cứ); câu SELECT giữ như bản nháp; ngưỡng, mức, người báo và hành động khi trượt do người làm bài đọc và đồng ý ngày 2026-12-03 · **Hành động khi trượt:** cách ly
