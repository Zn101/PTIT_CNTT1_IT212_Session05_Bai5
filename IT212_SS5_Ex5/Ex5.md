# Xây dựng Fraud Transaction Detector cho SmartCheck

## 1. Ý đồ thiết kế quy trình 2 bước

Quy trình gồm hai bước:

* Bước 1: Sử dụng AI để sinh mã nguồn Java cho lớp FraudDetector theo đúng nghiệp vụ phát hiện giao dịch đáng ngờ.
* Bước 2: Dùng AI ở vai trò chuyên gia tối ưu thuật toán để kiểm toán lại hiệu năng, tìm điểm nghẽn của lời giải ban đầu và cải tiến thuật toán khi số lượng giao dịch lớn (10,000 phần tử trở lên).

Mục tiêu là vừa đảm bảo đúng nghiệp vụ, vừa đảm bảo hiệu năng.

---

# Bước 1 - Prompt sinh mã nguồn

```text
Role:
Bạn là Senior Java Developer.

Task:
Viết lớp FraudDetector với phương thức:

detectFraud(List<Transaction> transactions)

Context:
Ứng dụng SmartCheck cần phát hiện giao dịch đáng ngờ.

Business Rules:

1. Nếu amount > 100000000 thì giao dịch đó bị đánh dấu đáng ngờ.

2. Nếu hai giao dịch liên tiếp của cùng cardId xảy ra tại hai địa điểm khác nhau và khoảng cách thời gian nhỏ hơn 10 phút thì cả hai giao dịch đều bị đánh dấu đáng ngờ.

Ví dụ:

Hanoi 10:00
Saigon 10:08

=> cả hai giao dịch đều bị đánh dấu.

Constraints:

- Sử dụng Java 8.
- Sử dụng LocalDateTime.
- Input là List<Transaction>.
- Output là List<Transaction>.
- Nếu transactions = null thì trả về danh sách rỗng.
- Nếu danh sách rỗng thì trả về danh sách rỗng.
- Nếu location bị null hoặc rỗng thì bỏ qua giao dịch đó.
- Giữ nguyên dữ liệu gốc.
- Viết code dễ đọc.
- Không dùng thư viện ngoài.

Output Format:

- Code Java hoàn chỉnh.
- Có giải thích ngắn.
```

---

# Bước 2 - Prompt kiểm chứng chéo hiệu năng

```text
Role:
Bạn là Software Performance Engineer và Algorithm Expert.

Context:

Đây là mã nguồn FraudDetector được tạo ở bước trước.

Task:

1. Phân tích độ phức tạp thời gian của thuật toán hiện tại.

2. Tìm điểm nghẽn hiệu năng khi số lượng giao dịch đạt 10000 phần tử.

3. Nếu tồn tại vòng lặp lồng nhau O(N²), hãy tối ưu lại.

4. Đề xuất cách:

- Gom nhóm theo cardId.
- Sắp xếp theo LocalDateTime.
- Chỉ so sánh các giao dịch lân cận.

5. Mục tiêu đạt độ phức tạp O(NlogN).

Constraints:

- Không thay đổi nghiệp vụ.
- Sử dụng Java 8.
- Không dùng thư viện ngoài.
- Giải thích Big-O trước và sau khi tối ưu.

Output Format:

1. Bottleneck
2. Complexity Analysis
3. Optimized Code
4. Giải thích
```

---

# Minh chứng thực tế

## Chat lần 1

### User

```text
Role:
Senior Java Developer

Viết lớp FraudDetector với phương thức:

detectFraud(List<Transaction> transactions)

Business Rules:

- amount > 100000000 => suspicious
- Cùng cardId, location khác nhau và thời gian cách nhau dưới 10 phút => cả hai giao dịch đều suspicious

Sử dụng LocalDateTime.
```

### AI

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> suspicious = new ArrayList<>();

        for (Transaction t : transactions) {

            if (t.getAmount() > 100000000) {
                suspicious.add(t);
            }

            for (Transaction other : transactions) {

                if (t == other)
                    continue;

                if (t.getCardId().equals(other.getCardId())
                        && !t.getLocation().equals(other.getLocation())
                        && Duration.between(t.getTime(), other.getTime())
                        .abs()
                        .toMinutes() < 10) {

                    suspicious.add(t);
                    suspicious.add(other);
                }

            }

        }

        return suspicious;
    }

}
```

Nhận xét:

Thuật toán dùng hai vòng lặp lồng nhau.

Độ phức tạp:

```text
O(N²)
```

Khi số lượng giao dịch đạt 10,000 phần tử, hiệu năng sẽ giảm mạnh.

---

## Chat lần 2

### User

```text
Bạn là Algorithm Expert.

Phân tích hiệu năng đoạn code trên.

Nếu có O(N²), hãy tối ưu bằng cách:

- Gom nhóm theo cardId
- Sắp xếp theo thời gian
- Chỉ so sánh các giao dịch lân cận

Mục tiêu O(NlogN).
```

### AI

```text
Bottleneck

Hai vòng lặp lồng nhau tạo ra O(N²).

Với 10000 giao dịch:

10000 x 10000 = 100 triệu phép so sánh.

Giải pháp:

1. Group theo cardId bằng HashMap.

2. Sort từng nhóm theo LocalDateTime.

3. Chỉ so sánh transaction hiện tại với transaction trước đó.

Complexity:

Before:
O(N²)

After:
O(NlogN)
```

### AI - Optimized Code

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Transaction> suspicious = new HashSet<>();

        Map<String, List<Transaction>> groups =
                transactions.stream()
                        .filter(t -> t.getLocation() != null)
                        .collect(Collectors.groupingBy(Transaction::getCardId));

        for (List<Transaction> list : groups.values()) {

            list.sort(Comparator.comparing(Transaction::getTime));

            for (int i = 1; i < list.size(); i++) {

                Transaction prev = list.get(i - 1);
                Transaction curr = list.get(i);

                if (curr.getAmount() > 100000000) {
                    suspicious.add(curr);
                }

                long minutes =
                        Duration.between(prev.getTime(), curr.getTime())
                                .abs()
                                .toMinutes();

                if (!prev.getLocation().equals(curr.getLocation())
                        && minutes < 10) {

                    suspicious.add(prev);
                    suspicious.add(curr);
                }
            }
        }

        return new ArrayList<>(suspicious);
    }

}
```

## Kết luận

Quy trình 2 bước giúp tách biệt:

* Sinh mã nghiệp vụ.
* Kiểm toán hiệu năng.

Lời giải ban đầu có độ phức tạp O(N²) do duyệt lồng nhau.

Sau khi kiểm chứng chéo bằng AI, thuật toán được tối ưu bằng cách:

* Group theo cardId.
* Sort theo thời gian.
* Chỉ so sánh giao dịch liền kề.

Độ phức tạp giảm từ:

```text
O(N²)
```

xuống:

```text
O(NlogN)
```

giúp hệ thống SmartCheck xử lý hiệu quả với dữ liệu lớn.
