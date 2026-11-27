Bước 1: 3 điểm hạn chế của sơ đồ cũ
Không kiểm tra trạng thái đơn hàng – Sơ đồ cho phép khách bấm "Đổi địa chỉ" bất cứ lúc nào, kể cả khi tài xế đã lấy đồ ăn rồi và đang chạy đi giao. Lúc này đổi địa chỉ là vô nghĩa, dễ gây nhầm lẫn cho tài xế.
Thiếu nút quay lại / hủy – Ở màn hình "Nhập địa chỉ mới", nếu khách đổi ý muốn giữ địa chỉ cũ thì không có cách nào thoát ra, bắt buộc phải nhập xong mới được dừng.
Nhánh báo lỗi bị cụt – Khi địa chỉ mới vượt quá 5km, app chỉ hiện chữ đỏ "Địa chỉ không hợp lệ" rồi dừng luôn, không nói rõ lý do, không cho nhập lại địa chỉ khác.
Bước 2: Vẽ lại User Flow

Vì làm bằng tay trên giấy/FigJam nên em mô tả các bước và ký hiệu tương ứng như sau (Oval = Bắt đầu/Kết thúc, Hình chữ nhật = Hành động, Hình thoi = Quyết định, Mũi tên = Luồng đi):

(Oval) Bắt đầu
   |
   v
[Hình chữ nhật] Xem đơn hàng
   |
   v
[Hình chữ nhật] Bấm "Đổi địa chỉ"
   |
   v
<Hình thoi> Tài xế đã lấy hàng chưa?
   |-- Rồi --> [Hình chữ nhật] Khóa thao tác, gợi ý gọi tài xế/tổng đài --> (Oval) Kết thúc
   |
   |-- Chưa
   v
[Hình chữ nhật] Nhập địa chỉ mới
   |-- Hủy thao tác --> [Hình chữ nhật] Giữ nguyên địa chỉ cũ --> (Oval) Kết thúc
   |
   |-- Xác nhận
   v
<Hình thoi> Khoảng cách ≤ 5km?
   |-- Không --> [Hình chữ nhật] Hiện lỗi (có lý do + gợi ý chọn lại) --> quay lại ô "Nhập địa chỉ mới"
   |
   |-- Có
   v
[Hình chữ nhật] Cập nhật địa chỉ
   |
   v
(Oval) Cập nhật thành công

Giải thích nhanh:

Heuristic #5 (phòng ngừa lỗi sớm): chặn ngay từ hình thoi đầu tiên, không để khách đổi địa chỉ khi tài xế đã lấy hàng.
Heuristic #3 (lối thoát khẩn cấp): thêm nhánh "Hủy thao tác" ở bước nhập địa chỉ.
Heuristic #9 (thông báo lỗi rõ ràng, có lối ra): nhánh "Không" của hình thoi khoảng cách có mũi tên quay lại để nhập lại, không bị cụt.
Bước 3: Thông báo lỗi khi địa chỉ cách 7,2km

"Địa chỉ cách quán 7,2km, vượt phạm vi giao 5km. Vui lòng chọn địa chỉ gần hơn."

Số ký tự: 78 ký tự.
