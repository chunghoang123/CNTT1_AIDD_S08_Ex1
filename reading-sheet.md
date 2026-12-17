# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Hoàng Văn Chung
Lớp: CNTT1_AIDD

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua (lờ đi) tham số nó không biết, không báo lỗi và vẫn trả HTTP 200 đủ cả danh sách như chưa truyền tham số đó.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Spec: tìm theo tên việc (`title`) dạng chứa một phần, gõ vài chữ trong tên là việc phải khớp được tìm thấy. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Spec: chuẩn hoá trước khi so — bỏ dấu tiếng Việt, không phân biệt hoa thường, cắt và gộp khoảng trắng thừa ở đầu, cuối và giữa các chữ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ô tìm | Spec: ô tìm chỉ so trong `title`, còn tìm theo tên người phụ trách ghi một dòng Ngoài phạm vi (để lần sau). |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Spec: thêm lọc theo người phụ trách và theo hạn từ ngày đến ngày, giữ lọc xong/chưa xong đã có, kết hợp AND — kết quả phải thỏa mọi nút đang bật cùng lúc. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Spec: khi lọc theo khoảng hạn, việc có `due_date` là `null` (chưa đặt hạn) không bao giờ khớp, dù khoảng đó rộng thế nào. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Spec: tham số tìm rỗng (sau khi cắt khoảng trắng) coi như không tìm, hiện cả danh sách như chưa tìm. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Spec: không có việc nào khớp thì trả HTTP 200 với mảng rỗng `[]`, app tự hiện chữ "Không tìm thấy việc nào". |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Spec: tham số server không hiểu (ví dụ gõ nhầm tên) phải trả lỗi theo mã lỗi như hiện nay (400 `INVALID_QUERY`) thay vì bị lờ đi như hôm nay. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Spec: giữ nguyên dạng phản hồi 200 là mảng việc, mỗi việc đủ các trường như hiện nay, không bọc thêm cấu trúc mới. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Spec: ghi một dòng Ngoài phạm vi — lần này không sắp xếp, không chia trang, thứ tự giữ như danh sách hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Spec: bỏ qua, vì đây là việc riêng ngoài tính năng tìm kiếm và lọc, không thành yêu cầu kỹ thuật nào. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên tham số chính xác là gì — tìm dùng `q` hay `search`, lọc người phụ trách dùng `assignee_id` hay `assignee`, lọc hạn dùng cặp tên nào cho "từ ngày" và "đến ngày" — và tên đã chốt có phải ghi vào bảng trong `docs/api.md` không?
- Lọc theo người phụ trách với giá trị không phải số nguyên dương, hoặc là số của thành viên không tồn tại, thì trả lỗi 400 `INVALID_QUERY` hay trả mảng rỗng?
- Chỉ gửi một đầu của khoảng hạn (chỉ từ ngày hoặc chỉ đến ngày), hay gửi `from` lớn hơn `to`, hay ngày sai định dạng hoặc không có thật như 2026-02-30 thì xử lý và mã lỗi thế nào?
- Tìm không dấu có gồm cả chữ `đ`/`Đ` không, và có cần chuẩn hoá cả dấu tổ hợp Unicode ngoài việc bỏ dấu, Caps Lock và khoảng trắng không?
- Tham số lạ phải báo lỗi bằng mã nào — dùng lại `INVALID_QUERY` sẵn có hay mã mới (mã mới phải hỏi Bình theo quy ước repo) — và `message` có cần nêu tên tham số lạ không?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Không áp dụng (chưa cài Antigravity).

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
