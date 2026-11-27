Bài tập: Sửa lỗi User Flow đổi địa chỉ giao hàng
Bước 1: 3 điểm hạn chế của sơ đồ cũ
Không kiểm tra trạng thái đơn hàng – Cho phép đổi địa chỉ ngay cả khi tài xế đã lấy đồ ăn và đang đi giao.
Thiếu nút quay lại / hủy – Ở màn hình "Nhập địa chỉ mới", khách không có cách nào thoát ra nếu đổi ý muốn giữ địa chỉ cũ.
Nhánh báo lỗi bị cụt – Khi vượt quá 5km, chỉ hiện chữ đỏ "Địa chỉ không hợp lệ" rồi dừng hẳn, không giải thích và không cho nhập lại.
Bước 2: Vẽ lại User Flow (viết bằng mermaid flowchart)
Rồi
Chưa
Hủy thao tác
Xác nhận
Không
Có
Bắt đầu
Xem đơn hàng
Bấm 'Đổi địa chỉ'
Tài xế đã lấy hàng chưa?
Khóa thao tác, gợi ý gọi tàixế / tổng đài
Kết thúc
Nhập địa chỉ mới
Giữ nguyên địa chỉ cũ
Kết thúc
Khoảng cách ≤ 5km?
Hiện lỗi: nêu khoảng cách,lý do, gợi ý chọn lại
Cập nhật địa chỉ
Cập nhật thành công

Ký hiệu dùng đúng chuẩn 4 loại:

Oval (([...])): Bắt đầu / Kết thúc
Hình chữ nhật ([...]): Hành động / xử lý
Hình thoi ({...}): Điều kiện rẽ nhánh
Mũi tên (-->): Luồng di chuyển, có nhãn rõ ở mỗi nhánh rẽ

Áp dụng Heuristic:

#5 (phòng ngừa lỗi sớm): chặn ngay ở hình thoi "Tài xế đã lấy hàng chưa?"
#3 (lối thoát khẩn cấp): thêm nhánh "Hủy thao tác" ở bước nhập địa chỉ
#9 (lỗi rõ ràng, có lối ra): nhánh "Không" của hình thoi khoảng cách quay lại ô nhập địa chỉ thay vì dừng cụt
Bước 3: Thông báo lỗi khi địa chỉ cách 7,2km

"Địa chỉ cách quán 7,2km, vượt phạm vi giao 5km. Vui lòng chọn địa chỉ gần hơn."
