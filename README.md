# (Tên ứng dụng)

- Nhóm: (số nhóm)
  - Leader: (tên)
  - FE: (tên)
  - BE: (tên)
- Chủ đề: (một câu)
- Khách hàng: (khách hàng trong danh sách chủ đề)
- Thao tác trình bày: "Bấm 〇〇 thì △△"

## Cách chạy

Nhấp đúp vào `index.html` để mở trong trình duyệt. Không cần server, Node.js hay thư viện bên ngoài. Dữ liệu được lưu trong `localStorage` của trình duyệt.

## Vai trò và file phụ trách

Mỗi vai trò chỉ sửa file của mình. Nhờ vậy, ba người có thể làm cùng lúc mà không bị xung đột.

| Vai trò | Làm gì | File phụ trách |
|---|---|---|
| Leader | Khung ứng dụng, giao ước API giữa FE và BE, kết nối các phần, kiểm tra cuối | `index.html`, `js/main.js`, `docs/api.md`, `README.md` |
| FE | Màn hình người dùng nhìn thấy và bấm vào, hiển thị kết quả và lỗi | `css/style.css`, `js/ui/*.js` |
| BE | Dữ liệu và quy tắc: lưu, đọc, kiểm tra, tính toán. Không có code màn hình | `js/api.js`, `js/store.js`, `js/rules.js` |

- FE chỉ gọi các hàm trong `App.api`. FE không đọc `localStorage` trực tiếp
- Các hàm của BE trả về `Promise`, giống như một server thật
- Tên hàm, đầu vào, đầu ra và lỗi của từng hàm được ghi trong `docs/api.md`. Muốn đổi thì FE và BE thống nhất trước, rồi Leader sửa `docs/api.md`

## Cách làm việc

1. Yêu cầu nằm ở `docs/requirements.md`, task nằm ở `docs/tasks.md` (khoảng 15 task, mỗi vai trò khoảng 5 task)
2. Dùng `/create-issues` để chuyển các task thành Issue trên GitHub
3. **Khi bắt đầu một task, dùng `/start-task <vai trò>`** (ví dụ `/start-task FE`). Bạn sẽ trở thành người phụ trách Issue đó và một nhánh mới sẽ được tạo
4. Task 1 (Leader) làm trước. Sau khi Task 1 được merge, FE và BE bắt đầu cùng lúc
5. Ghi `Closes #số` trong phần mô tả của PR. Khi PR được merge vào main, Issue sẽ tự đóng
6. **Người tạo PR không tự merge.** Một người khác trong nhóm đọc, kiểm tra "Điều kiện hoàn thành" rồi merge
