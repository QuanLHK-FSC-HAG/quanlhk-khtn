# Tổ KHTN

Trung tâm hồ sơ của Tổ Khoa học tự nhiên — Trường TH, THCS & THPT FPT Hậu Giang.

Trang chủ chỉ có menu (Trang chủ · Các cuộc thi · Hồ sơ giáo viên) + hero hệ hành tinh (mặt trời Tổ KHTN + 2 hành tinh là 2 mục con, bấm để mở mục đó) + 2 thẻ tóm tắt; bấm vào mở trang riêng từng mục. Bản hiển thị công khai (chỉ xem).

## Các node

- **Các cuộc thi** (`index.html`): bản hiển thị công khai (chỉ xem) của Không gian Điều phối kế hoạch — FAnRoC vòng loại nội bộ (25 việc) và STEMPETITION cấp trường (36 việc). 2 cuộc thi là 2 hành tinh 3D — bấm hành tinh/chip tên để xem checklist chỉ đọc của cuộc thi đó phía dưới. Mọi việc, hạn, người phụ trách/hỗ trợ, link Drive và khối tham khảo HO giữ nguyên như bản trong Muse. Có 3 tab Tổng quan / Theo kế hoạch / Theo người, bộ lọc và tìm kiếm không dấu.
- **Hồ sơ giáo viên** (`index.html`): 8 giáo viên Tổ KHTN — QuanLHK (Tin), PhướcTH11 (Sinh/KHTN/CN), ĐăngPH25 (Toán), HuyLHN4 (Vật lí/CN/Robotics), ThưPHA4 (Hóa), NhưLTQ17 (Toán), LiemLT2 (Vật lí/CN/SMART), LuomTV (Hóa). 8 giáo viên là 8 hành tinh 3D — bấm hành tinh/chip tên để hiện hồ sơ phía dưới; mỗi hồ sơ có nút Link thư mục Drive và link từng file hồ sơ (syllabus, KHBD, phụ lục), mở trực tiếp trên Drive. Cuối node có dải tài liệu chung: báo cáo nhiệm vụ GV, phân công GV cuối HK1, KHBD tích hợp NLS/NL AI.

## Cách cập nhật tiến độ

- Trang này chỉ xem, không tick được, không lưu gì ở trình duyệt.
- Tiến độ nằm trong `ticks.json`: object phẳng map id việc → `{"by": "<tên người báo xong>", "at": "<thời gian ISO 8601>"}`. Ví dụ: `{"fanroc-1": {"by": "PhướcTH11", "at": "2026-12-06T08:30:00+07:00"}}`.
- ID việc giữ đúng như bản Muse: `fanroc-1`…`fanroc-25`, `stempetition-1`…`stempetition-36`, `stempetition-nopbai`.
- Thầy tick trong Muse, bấm Lưu tiến độ để lấy mã đồng bộ, rồi commit `ticks.json` mới lên repo — trang tự hiển thị tiến độ mới (mỗi việc đã xong hiện thêm tên người báo xong và giờ tick). Nếu `ticks.json` chưa có hoặc tải lỗi, trang hiện 0% kèm dòng "Chưa có dữ liệu tiến độ".

## Thêm node mới

Mỗi node là một mục lớn trong trung tâm hồ sơ này; thêm node mới bằng cách thêm mục tương ứng vào `index.html` (và cập nhật danh sách node ở trên).
