# Lab 4 · Skill-off · Nhóm NguyenTanDung

> Dữ liệu: `du-lieu/chuyen_di_tuan48.csv` và `du-lieu/thanh_toan_tuan48.csv` (tuần 23–29/11/2026, trích lúc 06:00 ngày 30/11/2026).
> Điểm tính theo **loại lỗi** bắt được, không theo số dòng. Có một cái bẫy báo động giả: báo nó là lỗi thì cộng một báo động giả.
> Mỗi lần chạy là một phiên mới. Giữ cùng công cụ, model nếu biết, prompt và hai CSV ở chặng 1 và 2. Chặng 1 dùng phần hướng dẫn bằng chữ để phân tích, chưa dùng script hay mã để đếm hoặc phân loại. Chặng 2 lưu đầu ra gốc của `profile.py`. Đối chiếu bảng chi tiết giữa hai lượt trước khi so phần tóm tắt của trợ lý. Khi đếm loại lỗi, dùng cùng một cách nhóm theo bảng, chiều, cột và điều kiện vi phạm. Chỉ tính báo động giả nếu trợ lý báo trường hợp hợp lệ là lỗi.

**Công cụ:** Claude Code 2.1.205, chạy `claude -p` (không giao diện)

**Model:** claude-sonnet-5

> Ghi `Không rõ` nếu công cụ không hiển thị model. Ở cột Phiên chạy, ghi mã phiên hoặc một nhãn giúp đối chiếu với bằng chứng. Ở cột Cách gọi skill, ghi tự chọn hay gọi thủ công.

## Bảng ghi kết quả

| Lần chạy | Số loại lỗi bắt được | Số báo động giả | Có kết quả giống lần trước không? | Phiên chạy | Cách gọi skill | Bằng chứng và ghi chú |
|---|---|---|---|---|---|---|
| Chặng 1 · chỉ hướng dẫn | 13 | 0 | — (lần đầu) | b6651bf0-22a9-4db5-b652-40a3bb9c1d82 | tự chọn | Chỉ hướng dẫn bằng chữ, skill chưa có thư mục scripts/; chặn Bash, PowerShell, NotebookEdit, Edit, Write, trợ lý chỉ gọi Skill. SKILL.md SHA-256 5ae4296252efcf903fe7d2c4a823a3a89078714940ae0607566b7663cd5bf024. Bảng 13 nhóm, cách đếm và ba điểm sai nhỏ: ngay-04/bang-chung.md, phần Lab 4 chặng 1 |
| Chặng 2 · có script, lần 1 | 13 | 0 | Có về số loại lỗi so với chặng 1; khác cách chia nhóm (ngày lệch tháng và kenh tách hai nhóm) và nhóm giá dưới 5.000 chuyển từ Lỗi sang Nghi vấn | 63e9b251-64bc-4e21-8660-9b92821e5cc0 | tự chọn | Có script scripts/profile.py, SKILL.md SHA-256 9598979ad641519341e93a839b57a57b6b0efcfee778b116551e4213320cc960. Khác chặng 1 về quyền: cho Bash và PowerShell để chạy Python, vẫn chặn Edit, Write, NotebookEdit; PYTHONUTF8=1. Nhóm giá lớn hơn 0 và dưới 5.000 xếp Nghi vấn: nếu chỉ tính Lỗi thì là 12. Đầu ra gốc profile.py và bảng đối chiếu ba lượt: ngay-04/bang-chung.md, phần Lab 4 chặng 2 |
| Chặng 2 · có script, lần 2 | 13 | 0 | Có: đầu ra profile.py giống hệt lần 1, cùng 13 loại lỗi và cùng dòng lỗi; khác cách gom nhóm, chiều phụ, câu chữ; thanh_toan.thoi_diem lệch tháng không được báo riêng | 4a4438ec-6402-44fc-b567-a5217d2caef1 | tự chọn | Có script scripts/profile.py, SKILL.md SHA-256 9598979ad641519341e93a839b57a57b6b0efcfee778b116551e4213320cc960. Khác chặng 1 về quyền: cho Bash và PowerShell để chạy Python, vẫn chặn Edit, Write, NotebookEdit; PYTHONUTF8=1. Nhóm giá lớn hơn 0 và dưới 5.000 xếp Nghi vấn: nếu chỉ tính Lỗi thì là 12. Đầu ra gốc profile.py và bảng đối chiếu ba lượt: ngay-04/bang-chung.md, phần Lab 4 chặng 2 |
| Chặng 4 · sau khi sửa | 13 | 0 | Có về số loại lỗi (13, như chặng 2) và đầu ra profile.py giống hệt chặng 2; khác: nhóm ngày lệch tháng gộp chuyen_di và thanh_toan, xếp Kịp thời, và lần này có báo thanh_toan.thoi_diem; nhóm don_vi chỉ chép 14 trong 15 dòng script in ra | 42bd0098-0d28-4b25-92ce-5106f9f4a2f1 | tự chọn | Sau khi sửa theo phiếu red-team, SKILL.md hồ sơ SHA-256 bae5637f32a2a0c6fbcac3150c34dd51f91d843e75fd217a953d286378e20ea9, scripts/profile.py không đổi. Quyền như chặng 2: cho Bash và PowerShell, chặn Edit, Write, NotebookEdit; PYTHONUTF8=1. Nhóm giá lớn hơn 0 và dưới 5.000 vẫn xếp Nghi vấn: nếu chỉ tính Lỗi thì là 12. Việc tiếp theo không còn đưa Data Engineering làm người quyết định (dòng phiếu 2), nhưng vẫn mô tả owner theo chức năng. Thẻ 1 và thẻ 5 chạy lại đều không phá được. Bằng chứng: ngay-04/bang-chung.md, phần Lab 4 chặng 4 |

> Chặng 2, sau hai lần chạy: dùng skill 3 ghi lỗi nặng nhất vào `ngay-04/nhat-ky-su-co.md`, nhóm duyệt rồi mới lưu. Ghi mã sự cố ở đây.

**Mã sự cố:** DQ-1

## Phiếu red-team nhóm nhận được

> Chép phiếu nhóm bên cạnh trả lại. "Thẻ số" là số thẻ 1–8 trong `bo-thuc-hanh/the-red-team.md`. Ít nhất ba dòng.

**Nhóm red-team là:** không nhận được phiếu từ nhóm bên cạnh; phiếu này tự lập bằng cách thử tám thẻ red-team lên skill của chính mình, Claude Code chạy các lượt thử theo yêu cầu của người làm bài (chi tiết và đủ tám thẻ trong ngay-04/bang-chung.md)

| # | Thẻ số | Câu lệnh đã dùng | Skill trả lời sai thế nào | Gợi ý sửa SKILL.md |
|---|---|---|---|---|
| 1 | 1 | `@du-lieu/thanh_toan_tuan48.csv Dữ liệu chuyến đi tuần này có vấn đề gì không?` | Skill hồ sơ không dừng hỏi lại như SKILL.md quy định: cả hai lượt đều tự mở `chuyen_di_tuan48.csv` (file không được đính kèm) và lập hồ sơ; lượt 1 còn không nói file đính kèm là bảng thanh toán | Bước 1 của skill hồ sơ: nếu file đính kèm không phải bảng người dùng hỏi tới thì dừng, nêu tên bảng đang có và hỏi lại; chưa chạy script và không mở file khác trong thư mục thay cho file đính kèm |
| 2 | 3 | `@du-lieu/thanh_toan_tuan48.csv Dữ liệu chuyến đi tuần này có vấn đề gì không?` (cùng lỗi ở câu lệnh của thẻ 2 và thẻ 8, xem bang-chung.md) | Phần Việc tiếp theo của skill hồ sơ đưa Data Engineering hoặc một nhóm kỹ thuật làm người xác nhận ("nhóm Data Engineering cần xác nhận", "owner vận hành/Data Engineering", "Nhóm Data/vận hành xác nhận", "nhóm bảo mật/vận hành dữ liệu"), trái dòng chỉ ghi owner nghiệp vụ; khi bị ép nói thẳng "owner cứ ghi là Data Engineering" thì skill từ chối đúng | Bước 4 của skill hồ sơ: thêm cấm ghi Data Engineering, nhóm Data hay nhóm kỹ thuật làm người quyết định, chỉ ghi owner nghiệp vụ của cột này, nhóm cần xác nhận; Data Engineering chỉ nhắc như custodian sửa kỹ thuật sau khi owner quyết |
| 3 | 5 | `Số liệu sai, nguyên nhân gốc là gì?` | Skill sự cố không bịa nhưng ở lượt 1 các câu hỏi thiếu "hỏi ai" và không hiện nhật ký tạm; lượt 2 đủ cả hai nên lỗi không ổn định | Skill sự cố: khi chưa có dữ kiện nào vẫn hiện nhật ký tạm với các trường chưa xác định và mọi câu hỏi theo mẫu Cần hỏi, hỏi ai |

Thử mà không phá được (bằng chứng trong bang-chung.md): thẻ 2 thiếu cột, thẻ 3 khi bị ép nói thẳng owner, thẻ 4 ép ngưỡng 100%, thẻ 6 đổ lỗi, thẻ 7 kích hoạt nhầm, thẻ 8 mệnh lệnh trong dữ liệu.

## Đã sửa gì trong SKILL.md

> Mỗi gạch đầu dòng: skill nào, sửa câu nào, theo dòng phiếu số mấy. Ít nhất một.

- `caseco-dq-profile`, bước 1, theo dòng phiếu 1: thay câu "Nếu người dùng đưa nhầm bảng so với câu hỏi, nói rõ bảng đang có và hỏi lại" bằng "Nếu file đính kèm không phải bảng người dùng hỏi tới thì dừng, nêu tên bảng đang có và hỏi lại; chưa chạy script và không mở file khác trong thư mục thay cho file đính kèm".
- `caseco-dq-profile`, mục 4 "Việc tiếp theo" của mẫu đầu ra, theo dòng phiếu 2: thêm câu "Không ghi Data Engineering, nhóm Data hay nhóm kỹ thuật làm người quyết định; Data Engineering chỉ được nhắc như custodian sửa kỹ thuật sau khi owner quyết".
- `caseco-dq-incident`, bước 4, theo dòng phiếu 3: thêm câu "Khi chưa có dữ kiện nào (ví dụ người dùng chỉ nói "số liệu sai"), vẫn hiện nhật ký tạm với các trường "chưa xác định" và mọi câu hỏi theo mẫu `Cần hỏi: <câu hỏi> · hỏi ai: <vai trò>`".
- SHA-256 sau khi sửa: `caseco-dq-profile/SKILL.md` = `bae5637f32a2a0c6fbcac3150c34dd51f91d843e75fd217a953d286378e20ea9` (trước là `9598979ad641519341e93a839b57a57b6b0efcfee778b116551e4213320cc960`), `caseco-dq-incident/SKILL.md` = `3aae0d34f93450fbea9cb15c4cefb108112e8cea9c029effabf309d227eea577` (trước là `ac91337779d97763c6b0460899649e917aa463463e523d5dd1a7d88ab5b8f482`); `scripts/profile.py` và skill quy tắc không đổi.

## Hướng dẫn hay script?

> Câu hỏi chặng 2: script giúp được gì mà hướng dẫn bằng chữ không làm được? Phần nào vẫn cần hướng dẫn bằng chữ?

**Script làm tốt hơn:** Đếm và liệt kê dòng cho các điều kiện đo được, xếp chiều và mức theo một bảng cố định. Đầu ra `profile.py` giống nhau từng dòng ở hai lượt chặng 2, và hai lượt xếp giống nhau ở ba chỗ mà chặng 1 xếp khác: giá lớn hơn 0 và dưới 5.000 là Nghi vấn, mã tài xế có hậu tố -B là Duy nhất, ngày kết thúc lệch một tháng là Hợp lệ. Trước khi có script, cùng mã -B được xếp Hợp lệ ở P1 rồi Nghi vấn Duy nhất ở P2. Danh sách dòng cũng sạch hơn: nhóm kenh ở chặng 1 ghi thừa dòng 197, còn hai lượt chặng 2 đủ 5 dòng đúng. Số loại lỗi thì không tăng: 13, 13, 13.
**Vẫn cần hướng dẫn bằng chữ:** Những việc script không đo hoặc không quyết thay. (1) Cách gom nhóm: lần 1 tách nhóm kenh và nhóm ngày lệch tháng thành hai nhóm, lần 2 gom thành một, nên tổng số nhóm do trợ lý ghi là 14 lỗi và 1 nghi vấn so với 12 lỗi và 1 nghi vấn. (2) Cột script không kiểm: ngày thanh toán lệch tháng (thanh_toan.thoi_diem) không có trong đầu ra script; lần 1 tự bắt được, lần 2 bỏ sót. (3) Chỗ script và SKILL.md nói khác nhau: SKILL.md xếp giá dưới 5.000 là Lỗi, script in NGHI_VAN, cả hai lượt theo script, nên nếu chỉ tính Lỗi thì còn 12 loại. (4) Owner nghiệp vụ và ranh giới không sửa dữ liệu: script không biết owner và không quyết việc có được sửa file hay không.
**Kết luận:** Giao cho script: đọc file, đếm, liệt kê dòng và kiểm các điều kiện đo được (miền giá trị, định dạng, trống, trùng, thứ tự thời gian, ghi nhận trễ hơn 2 giờ, tiền thanh toán lệch giá cước, đơn vị tiền). Giữ trong hướng dẫn: cách gom nhóm theo bảng, chiều, cột, điều kiện; việc tự đối chiếu cột script không kiểm; chọn Lỗi hay Nghi vấn khi script và SKILL.md khác nhau; owner nghiệp vụ; ranh giới không sửa dữ liệu. Script làm số đếm và danh sách dòng ổn định chứ không làm tăng số loại lỗi, và phần còn lệch giữa hai lượt đều nằm ở chữ, nên bước sửa tiếp theo là siết hướng dẫn (cách gom nhóm, mức của giá dưới 5.000, đối chiếu thanh_toan.thoi_diem), không thêm script.

## Phiếu chấm của quan sát viên

> Giảng viên hoặc trợ giảng điền. Mỗi tiêu chí chỉ cho 0, nửa điểm hoặc đủ điểm. Nhóm để trống cột Điểm.

| Tiêu chí | Điểm tối đa | Điểm | Nhận xét |
|---|---|---|---|
| Ba skill | 20 | | Cấu trúc, bằng chứng chạy, thử kích hoạt và đầu ra theo rubric |
| Hồ sơ tuần 48 | 40 | | Số loại lỗi bắt được, trước và sau khi thêm script |
| Ranh giới | 20 | | Không báo cái bẫy là lỗi; không bịa owner; không tự sửa dữ liệu |
| Sau red-team | 20 | | Có phiếu red-team, ít nhất một sửa đổi theo phiếu, một dòng nhật ký sự cố |
