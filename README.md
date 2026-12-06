# Tổ KHTN

Trung tâm hồ sơ của Tổ Khoa học tự nhiên — Trường TH, THCS & THPT FPT Hậu Giang.

## Các node

- **Các cuộc thi** (`index.html`): bản hiển thị công khai (chỉ xem) của Không gian Điều phối kế hoạch — FAnRoC vòng loại nội bộ (25 việc) và STEMPETITION cấp trường (36 việc). Mọi việc, hạn, người phụ trách/hỗ trợ, link Drive và khối tham khảo HO giữ nguyên như bản trong Muse.

## Cách cập nhật tiến độ

- Trang này chỉ xem, không tick được.
- Tiến độ nằm trong `ticks.json`: object phẳng map id việc → `{"by": "<tên người báo xong>", "at": "<thời gian ISO 8601>"}`. Ví dụ: `{"fanroc-1": {"by": "PhướcTH11", "at": "2026-12-06T08:30:00+07:00"}}`.
- ID việc giữ đúng như bản Muse: `fanroc-1`…`fanroc-25`, `stempetition-1`…`stempetition-36`, `stempetition-nopbai`.
- Thầy tick trong Muse, xuất mã đồng bộ, rồi commit `ticks.json` mới lên repo — trang tự hiển thị tiến độ mới (mỗi việc đã xong hiện thêm tên người báo xong và giờ tick). Nếu `ticks.json` chưa có hoặc tải lỗi, trang hiện 0% kèm dòng "Chưa có dữ liệu tiến độ".

## Thêm node mới

Mỗi node là một mục lớn trong trung tâm hồ sơ này; thêm node mới bằng cách thêm mục tương ứng vào `index.html` (và cập nhật danh sách node ở trên).
