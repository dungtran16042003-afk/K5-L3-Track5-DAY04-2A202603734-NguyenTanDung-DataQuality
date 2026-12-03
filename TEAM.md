# TEAM · Track 5 · Day 04

- **Tên nhóm: NguyenTanDung**
- **Lớp: L3-Track5**
- **Nhóm red-team của chúng tôi trong Lab 4 (nhóm bên cạnh): hann1holic**

## Thành viên

Điền một dòng cho mỗi thành viên. Cột "Phần việc trước Ngày 5" chia bốn mảng: quy tắc SQL, SLA, lineage cột, hợp đồng và charter.

| STT | Tên GitHub          | Họ và tên (bản riêng) | MSSV (bản riêng)    | Phần việc trước Ngày 5 |
| --: | -------------------- | -------------------------- | --------------------- | --------------------------- |
|   1 | dungtran16042003-afk | Nguyễn Tấn Dũng         | **2A202603734** | Làm một mình, cả bốn mảng: quy tắc SQL, SLA, lineage cột, hợp đồng và charter |

## Vai trong ba chu trình và Lab 4

Vai đổi sau mỗi chu trình: **Người gõ** (gõ SKILL.md và nạp bản mới), **Người đọc slide** (đọc to yêu cầu, giữ giờ), **Người thử** (chạy câu lệnh kiểm thử trong cuộc trò chuyện mới, ghi kết quả và bằng chứng vào `capstone/skills/kiem-thu.md`).

| Phần                          | Người gõ | Người đọc slide | Người thử |
| ------------------------------ | ----------- | ------------------- | ------------ |
| Chu trình 1 · skill hồ sơ  | dungtran16042003-afk | dungtran16042003-afk | dungtran16042003-afk |
| Chu trình 2 · skill quy tắc | dungtran16042003-afk | dungtran16042003-afk | dungtran16042003-afk |
| Chu trình 3 · skill sự cố  | dungtran16042003-afk | dungtran16042003-afk | dungtran16042003-afk |
| Lab 4 · skill-off             | dungtran16042003-afk | dungtran16042003-afk | dungtran16042003-afk |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @dungtran16042003-afk

- **Phần tôi đã đóng góp:** Làm một mình cả bài. Viết ba skill `caseco-dq-profile` (kèm `scripts/profile.py`), `caseco-dq-rule`, `caseco-dq-incident` và thử từng skill trong workspace ngoài repo theo `capstone/skills/kiem-thu.md` (câu nào trượt thì sửa SKILL.md rồi chạy lại); làm phiếu săn lỗi 10 dòng và chấm chéo với hann1holic; chạy Lab 4 chặng 1 và chặng 2; ghi sự cố DQ-1 vào nhật ký; đưa sáu thẻ DQ-R01 đến DQ-R06 vào `capstone/chat-luong/quy-tac-cde.md`.
- **Điều tôi học được:** Ở lần thử R2 đầu tiên, câu SQL do skill quy tắc viết lọc `date(ket_thuc_luc) = :ngay_trich` nên lúc nào cũng ra 0, vì `:ngay_trich` là thời điểm có cả giờ. Tôi sửa bước 5 của SKILL.md: mặc định đếm trên toàn bộ dữ liệu đã nạp, `:ngay_trich` chỉ dùng trong phép so sánh; ở lần 2 câu SQL không còn lọc ngày. Một quy tắc trả về 0 chưa chắc là dữ liệu sạch, phải thử xem nó có bắt được loại lỗi đã biết không.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
