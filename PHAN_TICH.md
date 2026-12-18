# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Khởi tạo: `groups = {"Ba Đình": L, "Cầu Giấy": L, "Hai Bà Trưng": L}` với `L = []` là một list duy nhất.

| Chuyến | groups sau chuyến |
|---|---|
| CX101 (Ba Đình) | 3 quận cùng trỏ L = [CX101] |
| CX102 (Cầu Giấy) | L = [CX101, CX102] |
| CX103 (Ba Đình) | L = [CX101, CX102, CX103] |
| CX104 (Long Biên) | thêm "Khác" = [CX104] (list K1) |
| CX105 (Cầu Giấy) | L = [CX101, CX102, CX103, CX105] |
| CX106 (Ba Đình) | L = [CX101, CX102, CX103, CX105, CX106] |
| CX107 (Gia Lâm) | "Khác" = [CX107] (list mới K2, ghi đè K1, mất CX104) |

Cuối cùng có **2 đối tượng list khác nhau**: L (dùng chung cho 3 quận) và K2.
Kiểm chứng: `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` là `True`.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` chỉ tạo biểu thức `[]` một lần, rồi gán cùng một tham chiếu cho mọi khóa. `append` vào list của quận này cũng là append vào list của quận khác.
Sửa: `groups = {district: [] for district in districts}`. Mỗi vòng lặp của comprehension tạo một list mới.

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` gán lại một list mới mỗi lần, thay vì thêm vào list đang có, nên chỉ còn chuyến cuối.
Sửa bằng `groups.setdefault("Khác", []).append(code)`, hoặc:

    if "Khác" not in groups:
        groups["Khác"] = []
    groups["Khác"].append(code)

Hai cách cùng độ phức tạp O(1) mỗi chuyến. `setdefault` chỉ ngắn gọn hơn.

## 4. max(groups, key=len) so sánh gì

`max` duyệt các **khóa** (tên quận) nên `len` là độ dài chuỗi tên quận, không phải số chuyến.
Trong kịch bản: "Ba Đình" = 7, "Cầu Giấy" = 8, "Hai Bà Trưng" = 12, "Khác" = 4 ký tự, nên chọn "Hai Bà Trưng" dù quận này không có chuyến nào.
Sửa: duyệt từng quận, so `len(groups[district])` (số chuyến) với số chuyến lớn nhất đang giữ, chỉ cập nhật khi **lớn hơn hẳn** (`>`).

## 5. Quy tắc khi bằng nhau

Đổi `>` thành `>=` thì quận đứng **sau** ghi đè quận đứng trước, nên khi hai quận bằng số chuyến sẽ chọn quận đứng sau, ngược đặc tả.
Đặc tả cần quy tắc rõ để kết quả xác định: cùng dữ liệu thì mọi cách cài đặt đều trả cùng một quận, tránh điều xe dự phòng tới quận khác nhau tùy người viết code.

## 6. Độ phức tạp

- Khởi tạo: O(k).
- Vòng lặp n chuyến, mỗi chuyến kiểm tra khóa + append: O(1) trung bình.
- Tổng: **O(n + k)**.
- `district in groups`: tra khóa dict (bảng băm), O(1) trung bình.
- `district in districts`: tìm tuần tự trong list, O(k), làm tổng thành O(n·k). Ngoài ra, nếu kiểm tra theo `districts` thì chuyến "Khác" đã được thêm vào `groups` không được nhận diện đúng.

## 7. Thứ tự khóa

Dict giữ thứ tự chèn (Python 3.7+). Các quận trong `districts` được chèn trước, theo đúng thứ tự. "Khác" chỉ được tạo khi gặp chuyến đầu tiên ở quận ngoài danh sách, tức luôn sau các khóa khởi tạo, nên luôn đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| trips = [], districts = [A, B] | {A: [], B: []}; busiest = A | Đúng |
| mọi chuyến ngoài danh sách: [(T1, X), (T2, Y)], districts = [A] | {A: [], Khác: [T1, T2]}; busiest = Khác | Đúng (mã cũ chỉ giữ T2) |
| districts = [], trips = [(T1, A)] | {Khác: [T1]}; busiest = Khác | Đúng |
| bằng nhau: [(T1, A), (T2, B)], districts = [A, B] | A: [T1], B: [T2]; busiest = A | Đúng (mã cũ dùng chung list nên A, B cùng [T1, T2]) |
| tên dài nhất nhưng ít chuyến nhất: districts = [An, Hai Bà Trưng], trips = [(T1, An), (T2, An)] | An: [T1, T2], Hai Bà Trưng: []; busiest = An | Đúng (mã cũ chọn Hai Bà Trưng) |