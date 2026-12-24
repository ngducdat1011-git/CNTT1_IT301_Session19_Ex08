# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

| Bảng | k | Cặp được so | Kết quả |
|---|---|---|---|
| Máy chủ A (len=4) | 0 | ("05:30", 250, "FT101") vs ("09:15", 250, "FT103") | a[1] >= b[1] (250 >= 250 đúng) -> trả "Sai ở vị trí 1: FT101 đứng trước FT103" |
| Tuyến một chuyến (len=1) | 0 | ranking[0] vs ranking[1] | IndexError: list index out of range |

## 2. Lỗi báo sai bảng đúng
- Dòng gây báo sai: if a[1] >= b[1]: trong check_ranking[cite: 1].
- Quy tắc bị hiểu sai: Quy tắc cho phép hai chuyến cùng giá đứng cạnh nhau nếu giờ khởi hành không vi phạm (giá tăng dần; cùng giá thì giờ sớm trước; cùng giá và cùng giờ được giữ thứ tự bất kỳ). So sánh >= coi mọi cặp bằng giá đều là vi phạm, bỏ qua tiêu chí phụ là giờ khởi hành.

## 3. Lỗi IndexError
- Dòng gây lỗi: a, b = ranking[k], ranking[k + 1] khi k chạy tới len(ranking) - 1[cite: 1].
- Vì sao máy chủ B, C không chạm IndexError: Cả hai đều có cặp vi phạm ở ngay trong phạm vi 0 .. len(ranking) - 2 (k = 0 ở máy chủ B, k = 1 ở máy chủ C) nên hàm return sớm trước khi vòng lặp chạm tới chỉ số cuối cùng. Với bảng rỗng (len = 0), vòng lặp không chạy lần nào nên không lỗi.

## 4. Điều kiện còn thiếu
- Sau khi đổi >= thành >, máy chủ B không còn bị phát hiện vì hai chuyến đều có giá 250 nên a[1] > b[1] (250 > 250) là False.
- Điều kiện còn thiếu: Khi giá bằng nhau (a[1] == b[1]), cần kiểm tra tiếp giờ khởi hành a[0] > b[0] (giờ muộn đứng trước giờ sớm là sai).

## 5. Điều kiện đúng hai cách
- So sánh tuple: (a[1], a[0]) > (b[1], b[0])
- If lồng nhau:
  if a[1] > b[1] or (a[1] == b[1] and a[0] > b[0]):