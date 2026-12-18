# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Viết tắt BĐ = Ba Đình, CG = Cầu Giấy, HBT = Hai Bà Trưng. Ban đầu ba quận đều có list rỗng, nhưng thực chất cùng trỏ vào một list.

| Chuyến | groups sau chuyến |
|---|---|
| CX101 | BĐ: [CX101], CG: [CX101], HBT: [CX101] |
| CX102 | BĐ: [CX101, CX102], CG: [CX101, CX102], HBT: [CX101, CX102] |
| CX103 | BĐ: [CX101, CX102, CX103], CG: [CX101, CX102, CX103], HBT: [CX101, CX102, CX103] |
| CX104 | BĐ: [CX101, CX102, CX103], CG: [CX101, CX102, CX103], HBT: [CX101, CX102, CX103], Khác: [CX104] |
| CX105 | BĐ: [CX101, CX102, CX103, CX105], CG: [CX101, CX102, CX103, CX105], HBT: [CX101, CX102, CX103, CX105], Khác: [CX104] |
| CX106 | BĐ: [CX101, CX102, CX103, CX105, CX106], CG: [CX101, CX102, CX103, CX105, CX106], HBT: [CX101, CX102, CX103, CX105, CX106], Khác: [CX104] |
| CX107 | BĐ: [CX101, CX102, CX103, CX105, CX106], CG: [CX101, CX102, CX103, CX105, CX106], HBT: [CX101, CX102, CX103, CX105, CX106], Khác: [CX107] |

Ba quận cùng trỏ vào một list. Sau bảy chuyến, dict có bốn khóa nhưng chỉ có hai đối tượng list khác nhau: list chung và list của "Khác".

Kiểm chứng bằng cách chạy đoạn sau với groups của mã cũ:

```python
for district in groups:
    print(district, id(groups[district]))
print(len({id(value) for value in groups.values()}))
```

Kết quả của một lần chạy:

```text
Ba Đình 140267150288704
Cầu Giấy 140267150288704
Hai Bà Trưng 140267150288704
Khác 140267152583744
2
```

Số id có thể khác ở mỗi lần chạy, nhưng id của ba quận theo dõi sẽ giống nhau.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` chỉ tạo một list rỗng rồi gán cùng list đó cho tất cả các khóa. Vì list có thể thay đổi, append ở một khóa cũng làm các khóa còn lại thay đổi.

Sửa thành:

```python
groups = {district: [] for district in districts}
```

Mỗi lượt lặp tạo một list mới. Sau khi sửa, bốn khóa trong kịch bản có bốn list riêng.

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` tạo list mới và ghi đè list cũ mỗi khi gặp chuyến ngoài danh sách. Vì thế CX104 bị mất khi thêm CX107.

Sửa bằng:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách đều mất O(1) trung bình cho một chuyến, vì tra cứu dict trung bình O(1) và append vào cuối list có chi phí trung bình O(1).

## 4. max(groups, key=len) so sánh gì

Khi duyệt dict, Python lấy các khóa. Do đó key=len đang so số ký tự trong tên quận, không phải số chuyến. "Hai Bà Trưng" dài nhất nên được chọn dù không có chuyến.

Sửa bằng một vòng lặp:

```python
def busiest(groups):
    best = None
    max_count = -1
    for district in groups:
        count = len(groups[district])
        if count > max_count:
            best = district
            max_count = count
    return best
```

Khởi tạo max_count = -1 để quận đầu tiên vẫn được chọn khi tất cả quận đều không có chuyến. Nếu groups rỗng, hàm trả None.

## 5. Quy tắc khi bằng nhau

Điều kiện > chỉ cập nhật khi quận mới có nhiều chuyến hơn. Nếu hai quận bằng nhau, quận đứng trước được giữ lại. Nếu dùng >=, quận đứng sau cùng trong số các quận đồng hạng sẽ được chọn.

Quy tắc rõ ràng giúp kết quả nhất quán, không tùy ý đổi quận khi số chuyến bằng nhau.

## 6. Độ phức tạp

Gọi n là số chuyến, k là số quận theo dõi.

- Khởi tạo dict: O(k).
- Duyệt n chuyến: O(n) trung bình, mỗi lần tra dict và append trung bình O(1).
- Tổng thời gian: O(n + k) trung bình.
- Bộ nhớ cho dict kết quả và các list: O(n + k).

Kiểm tra district in groups là tra khóa trong dict, trung bình O(1). Nếu kiểm tra district in districts (list), có thể phải duyệt hết k quận, mất O(k) mỗi chuyến và tổng O(k + nk).

busiest duyệt mỗi khóa một lần, thời gian O(k + 1), thường viết O(k), bộ nhớ phụ O(1).

## 7. Thứ tự khóa

Dict Python giữ thứ tự thêm khóa. Các quận theo dõi được tạo trước theo thứ tự districts, kể cả quận không có chuyến.

Khi gặp chuyến ở quận ngoài danh sách lần đầu, khóa "Khác" được thêm sau tất cả các quận đang theo dõi. Những lần sau chỉ append vào list đã có. Do đó "Khác" luôn đứng cuối, không cần sắp xếp, và không xuất hiện nếu không có chuyến ngoài danh sách.

## 8. Bộ dữ liệu thử

| Dữ liệu (trips; districts) | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| []; ["Ba Đình", "Cầu Giấy"] | {"Ba Đình": [], "Cầu Giấy": []}; busiest = "Ba Đình" | Đạt |
| [("A", "Gia Lâm"), ("B", "Long Biên")]; ["Ba Đình"] | {"Ba Đình": [], "Khác": ["A", "B"]}; busiest = "Khác" | Đạt |
| [("A", "Ba Đình"), ("B", "Cầu Giấy")]; [] | {"Khác": ["A", "B"]}; busiest = "Khác". Nếu cả hai đầu vào rỗng thì {} và None | Đạt |
| [("A", "Ba Đình"), ("B", "Cầu Giấy")]; ["Ba Đình", "Cầu Giấy"] | {"Ba Đình": ["A"], "Cầu Giấy": ["B"]}; busiest = "Ba Đình" | Đạt |
| [("A", "Tây Hồ"), ("B", "Tây Hồ")]; ["Hai Bà Trưng", "Tây Hồ"] | {"Hai Bà Trưng": [], "Tây Hồ": ["A", "B"]}; busiest = "Tây Hồ" | Đạt |
