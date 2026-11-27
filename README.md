# Bài tập: Sửa lỗi User Flow đổi địa chỉ giao hàng

## Bước 1: 3 điểm hạn chế của sơ đồ cũ

1. **Không kiểm tra trạng thái đơn hàng** – Cho phép đổi địa chỉ ngay cả khi tài xế đã lấy đồ ăn và đang đi giao.
2. **Thiếu nút quay lại / hủy** – Ở màn hình "Nhập địa chỉ mới", khách không có cách nào thoát ra nếu đổi ý muốn giữ địa chỉ cũ.
3. **Nhánh báo lỗi bị cụt** – Khi vượt quá 5km, chỉ hiện chữ đỏ "Địa chỉ không hợp lệ" rồi dừng hẳn, không giải thích và không cho nhập lại.

## Bước 2: Vẽ lại User Flow

\`\`\`mermaid
flowchart TD
    A([Bắt đầu]) --> B[Xem đơn hàng]
    B --> C["Bấm 'Đổi địa chỉ'"]
    C --> D{Tài xế đã lấy hàng chưa?}
    D -- Rồi --> E[Khóa thao tác, gợi ý gọi tài xế / tổng đài]
    E --> F([Kết thúc])
    D -- Chưa --> G[Nhập địa chỉ mới]
    G -- Hủy thao tác --> H[Giữ nguyên địa chỉ cũ]
    H --> I([Kết thúc])
    G -- Xác nhận --> J{Khoảng cách ≤ 5km?}
    J -- Không --> K["Hiện lỗi: nêu khoảng cách, lý do, gợi ý chọn lại"]
    K --> G
    J -- Có --> L[Cập nhật địa chỉ]
    L --> M([Cập nhật thành công])
\`\`\`

Ký hiệu dùng đúng chuẩn 4 loại:
- **Oval** (`([...])`): Bắt đầu / Kết thúc
- **Hình chữ nhật** (`[...]`): Hành động / xử lý
- **Hình thoi** (`{...}`): Điều kiện rẽ nhánh
- **Mũi tên** (`-->`): Luồng di chuyển, có nhãn rõ ở mỗi nhánh rẽ

**Áp dụng Heuristic:**
- #5 (phòng ngừa lỗi sớm): chặn ngay ở hình thoi "Tài xế đã lấy hàng chưa?"
- #3 (lối thoát khẩn cấp): thêm nhánh "Hủy thao tác" ở bước nhập địa chỉ
- #9 (lỗi rõ ràng, có lối ra): nhánh "Không" của hình thoi khoảng cách quay lại ô nhập địa chỉ thay vì dừng cụt

## Bước 3: Thông báo lỗi khi địa chỉ cách 7,2km

> "Địa chỉ cách quán 7,2km, vượt phạm vi giao 5km. Vui lòng chọn địa chỉ gần hơn."

Số ký tự: **78 ký tự** (≤ 80 ký tự theo yêu cầu).
