# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Doanh thu từng ngày và tổng cộng dồn đều tính bằng triệu đồng. `prefix[k]` là tổng của `k` ngày đầu, còn `prefix[0] = 0` là tổng trước ngày 1.

| `k` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Doanh thu ngày `k` | — | 42 | 38 | 51 | 60 | 75 | 80 | 47 | 39 | 55 | 63 |
| `prefix[k]` | 0 | 42 | 80 | 131 | 191 | 266 | 346 | 393 | 432 | 487 | 550 |

Mảng do `build_prefix(revenue)` tạo ra là `[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`.

Với ngày 3 đến ngày 5, dòng 11 của bản gốc tính `prefix[5] - prefix[3] = 266 - 131 = 135`. Vì `prefix[3]` đã gồm ngày 3, phép trừ loại cả doanh thu ngày 3. Kết quả chỉ còn ngày 4 và 5, tức `60 + 75 = 135`. Khoản thiếu đúng bằng 51 triệu của ngày 3.

## 2. Đổi ngày sang vị trí

Ngày thứ `d` trên lịch nằm tại chỉ số `d - 1` trong danh sách. Ngày 3, 4, 5 ở các chỉ số 2, 3, 4. Lát cắt của Python lấy từ `lo` đến ngay trước `hi`, nên `lo = 2` và `hi = 5`.

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| Ngày 3 đến hết ngày 5 | `revenue[2:5]` gồm `[51, 60, 75]` | `prefix[5] - prefix[2] = 266 - 80 = 186` |
| Ngày `first_day` đến hết ngày `last_day` | `revenue[first_day - 1:last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

Công thức tổng quát lấy tổng đến hết ngày cuối rồi trừ tổng của các ngày trước ngày đầu. Số ngày được tính là `last_day - first_day + 1`.

## 3. Khoảng một ngày

Khi hai mốc cùng bằng `d`, bản cũ tính `prefix[d] - prefix[d]` nên luôn cho 0. Sau khi sửa, hiệu `prefix[d] - prefix[d - 1]` bằng đúng doanh thu ngày `d`.

| Câu hỏi | Phép trừ sau khi sửa | Doanh thu |
|---|---|---|
| Ngày 1 đến 1 | `prefix[1] - prefix[0] = 42 - 0` | 42 triệu đồng |
| Ngày 7 đến 7 | `prefix[7] - prefix[6] = 393 - 346` | 47 triệu đồng |
| Ngày 10 đến 10 | `prefix[10] - prefix[9] = 550 - 487` | 63 triệu đồng |

## 4. Không truy cập ngoài mảng

Với `n` ngày, mảng cộng dồn có `n + 1` phần tử và các chỉ số hợp lệ từ 0 đến `n`. Từ giả thiết `1 <= first_day <= last_day <= n` suy ra `0 <= first_day - 1 < last_day <= n`. Cả hai chỉ số trong phép trừ đều hợp lệ.

Khi `first_day = 1`, ta trừ `prefix[0] = 0`. Khi `last_day = n`, ta đọc được `prefix[n]`. Vì thế, tổng cả kỳ là `prefix[n] - prefix[0]`.

## 5. Vì sao chậm

Dòng 18 của bản gốc đặt `prefix = build_prefix(revenue)` bên trong vòng `for first_day, last_day in queries`. Dù doanh thu giữ nguyên, mỗi câu hỏi lại khiến chương trình duyệt toàn bộ danh sách.

Mỗi lần dựng mảng, câu lệnh `prefix.append(prefix[-1] + amount)` thực hiện đúng một phép cộng doanh thu cho mỗi ngày.

| Thao tác với 20.000 ngày và 20.000 câu hỏi | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Số lần gọi `build_prefix` | 20.000 | 1 |
| Số phép cộng khi dựng mảng | 20.000 × 20.000 = 400.000.000 | 20.000 |
| Số phép trừ hai tổng cộng dồn để trả lời | 20.000 | 20.000 |

Chuyển lệnh dựng mảng lên trước vòng lặp giúp tất cả các câu hỏi dùng chung một mảng. Số phép cộng khi dựng mảng giảm 20.000 lần. Mỗi câu hỏi chỉ cần đọc hai tổng và lấy hiệu.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu ngày `d` tăng thêm `delta`, các tổng từ `prefix[d]` đến `prefix[n]` cần tăng theo `delta`. Mảng đã dựng vẫn giữ giá trị cũ. Dùng mảng đó sẽ làm sai các câu trả lời có chứa ngày `d`. Các khoảng nằm hoàn toàn trước hoặc sau ngày này vẫn cho tổng đúng vì doanh thu trong khoảng không thay đổi.

Ví dụ, nếu ngày 7 tăng từ 47 lên 50 triệu, mảng cũ vẫn trả 47 cho ngày 7. Tổng ngày 8 đến 10 vẫn là `39 + 55 + 63 = 157` triệu. Cách đơn giản là dựng lại mảng sau khi sửa doanh thu, trước khi trả lời nhóm câu hỏi tiếp theo.

## 7. Độ phức tạp trước và sau khi sửa

Gọi `n` là số ngày và `q` là số câu hỏi. Coi chi phí định dạng một dòng trả lời là hằng số.

| Chi phí | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Dựng mảng cho cả nhóm câu hỏi | `O(n × q)` | `O(n)` |
| Trả lời một câu, tính cả việc dựng lại nếu có | `O(n)` | `O(1)` sau khi dựng mảng |
| Tổng thời gian của `answer_all` | `O(n × q)` | `O(n + q)` |
| Bộ nhớ phụ tối đa cho mảng cộng dồn | `O(n)` | `O(n)` |
| Bộ nhớ tính cả `q` dòng kết quả | `O(n + q)` | `O(n + q)` |

Bản cũ dựng lại mảng nhiều lần nhưng không giữ đồng thời tất cả các mảng. Bản mới dựng một mảng rồi duyệt `q` câu hỏi. Nếu `queries = []`, bản mới vẫn dựng mảng một lần và trả `[]`.

## 8. Bộ dữ liệu thử

Dùng chung dữ liệu `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`. Mỗi dòng là một lần gọi riêng `answer_all(revenue, queries)`.

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Ngày đầu `[(1, 1)]` | 42 triệu đồng | `['Ngày 1 đến 1: 42 triệu đồng']` |
| Ngày cuối `[(10, 10)]` | 63 triệu đồng | `['Ngày 10 đến 10: 63 triệu đồng']` |
| Cả kỳ `[(1, 10)]` | 42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550 triệu đồng | `['Ngày 1 đến 10: 550 triệu đồng']` |
| Hai ngày liền nhau `[(6, 7)]` | 80 + 47 = 127 triệu đồng | `['Ngày 6 đến 7: 127 triệu đồng']` |
| Không có câu hỏi `[]` | Không có dòng trả lời, kết quả là `[]` | `[]` |

Kết quả thực tế khi chạy `python doanh_thu_ngay.py` khớp với cả năm dòng mẫu.

```text
Ngày 1 đến 10: 550 triệu đồng
Ngày 3 đến 5: 186 triệu đồng
Ngày 7 đến 7: 47 triệu đồng
Ngày 1 đến 1: 42 triệu đồng
Ngày 10 đến 10: 63 triệu đồng
```

Chạy `pytest -q` trên tệp kiểm thử gốc được `5 passed`. Bài kiểm thử dữ liệu lớn hoàn thành trong giới hạn 2 giây. Khi kiểm tra thêm trên cùng bộ dữ liệu lớn, `build_prefix` được gọi đúng một lần và cả 20.000 câu trả lời đều khớp với cách cộng trực tiếp.
