---
title: "Sliding window: một ranh giới cho ngắn nhất, dài nhất và đếm số đoạn"
description: "Chọn tính chất P mà nới đoạn ra vẫn giữ. Đầu trái lớn nhất có P, gọi là L(r), không bao giờ lùi. Bài ngắn nhất, dài nhất và đếm số đoạn đều đọc đáp án từ nó."
categories: [algorithm]
tags: [leetcode, sliding-window, two-pointers]
pin: false
toc: true
comments: true
math: true
mermaid: false
---

Mình từng nhớ sliding window thành hai mẹo: tìm ngắn nhất thì co khi đoạn còn hợp lệ, tìm dài nhất thì co khi đoạn đang hỏng. Dùng được, nhưng khó giải thích vì sao đúng, và gặp bài lạ thì không biết chọn mẹo nào.

Thật ra cả hai cùng tìm một vị trí: với mỗi đầu phải $r$, đầu trái lớn nhất mà đoạn có một tính chất $P$. Chỉ cần chứng minh một lần, sau đó mỗi bài chỉ việc chọn $P$.

## Ý tưởng 

### Tính chất P 

Chọn tính chất $P$ sao cho **nới đoạn ra vẫn giữ $P$**, tức là nếu $[l, r]$ có $P$ thì mọi đoạn chứa $[l, r]$ cũng có $P$. Ví dụ: 

- "Chứa đủ các ký tự của `t`": thêm ký tự thì vẫn đủ. 
- "Có ký tự lặp": đã lặp thì thêm ký tự vẫn lặp. 

### Ranh giới L(r)

Cố định $r$. Gọi $L(r)$ là **đầu trái $l$ lớn nhất** ($0 \le l \le r$) mà $[l, r]$ có $P$. Nếu không có $l$ nào thì $L(r) = -1$.

- Với $l \le L(r)$: $[l, r]$ chứa $[L(r), r]$ nên có $P$.
- Với $l > L(r)$: $[l, r]$ không có $P$, vì $L(r)$ là lớn nhất.

Viết `P` nếu $[l, r]$ có $P$, `x` nếu không. Cho $l$ chạy từ $0$ tới $r$, dãy chỉ đổi một lần: 

```
l:  0  1  ...  L(r)  L(r)+1  ...  r
    P  P  ...  P     x       ...  x
```

### L(r) không lùi 

$$
L(r+1) \ge L(r)
$$ 

- Nếu $L(r) = -1$ thì hiển nhiên.
- Nếu không, $[L(r), r]$ có $P$, nên $[L(r), r + 1]$ cũng có $P$. Vậy $L(r)$ là một ứng viên cho $L(r+1)$, mà $L(r+1)$ là ứng viên lớn nhất. 

Giả thiết "Nới ra vẫn giữ $P$" được dùng hai lần, mỗi lần một phía: 

| Nới sang | Suy ra                  | Nhờ đó                                       |
| -------- | ----------------------- | -------------------------------------------- |
| Phải     | $L(r+1) \ge L(r)$       | **bắt đầu** tìm từ chỗ cũ, không quay về $0$ |
| Trái     | dãy có dạng `P P P x x` | **dừng** được ở `x` đầu tiên                 |

## Khung 

``` java 
int l = 0;

for(int r = 0; r < n; r ++){
    // step 1:  thêm a[r]


    // step 2: bỏ a[l]
    while (l <= r && /* [l, r] có P */){
        // bỏ a[l] 
        l++;
    }

    // l = L(r) + 1 -> L(r) = l - 1 
    // cập nhật đáp án
}
```

Đầu mỗi vòng, `l` bằng $L(r - 1) + 1$ (quy ước $L(-1) = -1$). Mọi vị trí trước `l` đều $\le L(r-1) \le L(r)$ nên không cần xét lại, chỉ việc đi tiếp tới `x` đầu tiên. Vậy sau `while`, `l` luôn bằng $L(r) + 1$.

Nếu đoạn rỗng không có $P$ thì bỏ được `l <= r`, vì `while` tự dừng muộn nhất ở `l = r + 1`.

`l` chỉ tăng, tối đa $n$ lần trong cả chương trình. Nếu thêm, bỏ và kiểm tra $P$ đều tốn trung bình $O(1)$ thì tổng là $O(n)$.

Đáp án đọc từ `l` sau `while`: 

| Đề hỏi                           | Với mỗi $r$    | Theo `l`                | Gộp  |
| -------------------------------- | -------------- | ----------------------- | ---- |
| độ dài **ngắn nhất** có $P$      | $r - L(r) + 1$ | `r - l + 2`, khi `l > 0` | min  |
| độ dài **dài nhất** không có $P$ | $r - L(r)$     | `r - l + 1`             | max  |
| **số đoạn** có $P$               | $L(r) + 1$     | `l`                     | tổng |
| **số đoạn** không có $P$         | $r - L(r)$     | `r - l + 1`             | tổng |


Đoạn ngắn nhất có $P$ bắt đầu tại $L(r)$, đoạn dài nhất không có $P$ bắt đầu ngay sau đó, tại $L(r) + 1$. Hai mẹo ở đầu bài chỉ khác nhau ở chỗ đó.

## Chọn P 
Gọi $Q$ là điều kiện của đề. Hỏi lần lượt:

1. Đoạn đang có $Q$, **nới ra** có chắc vẫn có $Q$ không? Có thì lấy $P=Q$. 
2. Nếu không: đoạn đang có $Q$, **co lại** có chắc vẫn có $Q$ không? Có thì lấy $P = \neg Q$ (phủ định của $Q$).

Câu 2 lật được sang $\neg Q$ vì:

$$
\text{co lại vẫn giữ } Q \iff \text{nới ra vẫn giữ } \neg Q
$$

Lấy hai đoạn $A \subseteq B$ bất kỳ. Vế trái nói: $B$ có $Q$ thì $A$ có $Q$. Vế phải nói: $A$ không có $Q$ thì $B$ không có $Q$. Hai mệnh đề này là phản đảo của nhau.

Đổi $Q$ thành $\neg Q$ thì đáp án không đổi, chỉ đổi cách gọi: "dài nhất có $Q$" thành "dài nhất không có $P$". 


| Bài  | $Q$                         | Nới giữ $Q$ | Co giữ $Q$ | $P$                 | Cần tìm               |
| ---- | --------------------------- | ----------- | ---------- | ------------------- | --------------------- |
| 76   | chứa đủ `t`                 | có          |            | chứa đủ `t`         | ngắn nhất có $P$      |
| 209  | tổng $\ge$ target, số dương | có          |            | tổng $\ge$ target   | ngắn nhất có $P$      |
| 1358 | có đủ `a`, `b`, `c`         | có          |            | có đủ `a`, `b`, `c` | số đoạn có $P$        |
| 3    | không lặp ký tự             | không       | có         | có lặp              | dài nhất không có $P$ |
| 1004 | tối đa $K$ số 0             | không       | có         | hơn $K$ số 0        | dài nhất không có $P$ |
| 713  | tích $< K$, số nguyên dương | không       | có         | tích $\ge K$        | số đoạn không có $P$  |

Mỗi bài có hai việc: chọn $P$ và tìm cách kiểm tra $P$ thật nhanh.

## Bốn kiểu đề 

### Ngắn nhất có P: 76. Minimum Window Substring

$P$ = "chứa đủ `t`". Biến `missing` đếm số ký tự còn thiếu, đoạn có $P$ khi `missing == 0`.

```java
class Solution {
    public String minWindow(String s, String t) {
        int[] need = new int[128];       // > 0: còn thiếu, < 0: đang dư
        for (char c : t.toCharArray()) need[c]++;
        int missing = t.length(), l = 0, start = 0, best = Integer.MAX_VALUE;
        for (int r = 0; r < s.length(); r++) {
            if (need[s.charAt(r)]-- > 0) missing--;
            while (missing == 0) {
                if (++need[s.charAt(l)] > 0) missing++;
                l++;
            }
            if (l > 0 && r - l + 2 < best) { // L(r) = l - 1
                best = r - l + 2;
                start = l - 1;
            }
        }
        return best == Integer.MAX_VALUE ? "" : s.substring(start, start + best);
    }
}
```

`s = "ADOBECODEBANC"`, `t = "ABC"`:

| $r$ | 0..4 | 5..9 | 10, 11 | 12 |
| --- | :---: | :---: | :---: | :---: |
| $L(r)$ | $-1$ | 0 | 5 | 9 |
| độ dài $r - L(r) + 1$ | không có | 6..10 | 6, 7 | **4** (`BANC`) |

Nhiều lời giải cập nhật đáp án ngay **trong** `while`, trước khi bỏ `s[l]`. Cách đó cũng đúng. Nếu `while` có chạy, lần cập nhật cuối là tại $l = L(r)$. Nếu không chạy, $L(r) = L(r-1)$ nên đoạn tại $r$ dài hơn đoạn tại $r-1$, bỏ qua được.

### Dài nhất không có P: 3. Longest Substring Without Repeating Characters

$P$ = "có lặp". Trước khi thêm `s[r]`, đoạn không có lặp, nên nếu giờ có lặp thì chỉ có thể do `s[r]`.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] have = new int[128];
        int l = 0, best = 0;
        for (int r = 0; r < s.length(); r++) {
            have[s.charAt(r)]++;
            while (have[s.charAt(r)] > 1) {
                have[s.charAt(l)]--;
                l++;
            }
            best = Math.max(best, r - l + 1);
        }
        return best;
    }
}
```

`s = "abcb"`:

| $r$     | $l$ làm $[l, r]$ có lặp | $L(r)$ | Đoạn dài nhất không lặp | $r - L(r)$ |
| ------- | ----------------------- | :----: | ----------------------- | :--------: |
| 0 (`a`) | không có                |  $-1$  | `a`                     |     1      |
| 1 (`b`) | không có                |  $-1$  | `ab`                    |     2      |
| 2 (`c`) | không có                |  $-1$  | `abc`                   |   **3**    |
| 3 (`b`) | 0, 1                    |   1    | `cb`                    |     2      |

### Số đoạn có P: 1358. Number of Substrings Containing All Three Characters

$P$ = "có đủ `a`, `b`, `c`". Với mỗi $r$, các đầu trái từ $0$ tới $L(r)$ đều được, tức có `l` đoạn.

```java
class Solution {
    public int numberOfSubstrings(String s) {
        int[] have = new int[3];
        int l = 0, count = 0;
        for (int r = 0; r < s.length(); r++) {
            have[s.charAt(r) - 'a']++;
            while (have[0] > 0 && have[1] > 0 && have[2] > 0) {
                have[s.charAt(l) - 'a']--;
                l++;
            }
            count += l;
        }
        return count;
    }
}
```

`"abcabc"`: $0 + 0 + 1 + 2 + 3 + 4 = 10$.

### Số đoạn không có P: 713. Subarray Product Less Than K

$P$ = "tích $\ge K$". Các số đều $\ge 1$ nên nới ra thì tích không giảm.

```java
class Solution {
    public int numSubarrayProductLessThanK(int[] nums, int k) {
        int l = 0, count = 0, product = 1;
        for (int r = 0; r < nums.length; r++) {
            product *= nums[r];
            while (l <= r && product >= k) {
                product /= nums[l];
                l++;
            }
            count += r - l + 1;
        }
        return count;
    }
}
```

Ở đây bắt buộc phải có `l <= r`: khi $K \le 1$, đoạn rỗng (tích bằng $1$) cũng có $P$ nên `while` không tự dừng.

`product` không tràn `int`: trước khi nhân, tích nhỏ hơn $K \le 10^6$ (hoặc bằng $1$), mà mỗi số tối đa $1000$.

## Kiểm tra P thật nhanh 

Khung giữ nguyên, chỉ đổi cấu trúc dữ liệu lưu trạng thái của đoạn. Câu cần hỏi: **bỏ `a[l]` thì cập nhật thế nào?**

| $P$ dựa trên           | Bỏ `a[l]`                   | Lưu bằng                                | Bài              |
| ---------------------- | --------------------------- | --------------------------------------- | ---------------- |
| tổng, số lượng, tần số | trừ đi                      | biến đếm, mảng tần số                   | 76, 3, 209, 1004 |
| số giá trị khác nhau   | giảm tần số, về 0 thì bớt 1 | mảng tần số (hoặc hash map) và biến đếm | 904, 992         |
| OR                     | không trừ thẳng được        | số phần tử bật từng bit                 | 3097             |
| min, max               | không trừ thẳng được        | monotonic deque                       | 1438             |

Với OR: `[6, 6]` và `[6]` đều có OR bằng 6. Bỏ một số 6, đoạn đầu còn 6, đoạn sau còn 0. Chỉ biết OR và số bị bỏ thì chưa đủ để tính kết quả mới, nên phải đếm số phần tử bật từng bit.

**1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit.** $P$ = "max $-$ min $>$ limit". Nới ra thì max không giảm, min không tăng nên $P$ được giữ. Hai deque lưu chỉ số, đầu deque là vị trí của max và min: 

```java
class Solution {
    public int longestSubarray(int[] nums, int limit) {
        Deque<Integer> max = new ArrayDeque<>(), min = new ArrayDeque<>();
        int l = 0, best = 0;
        for (int r = 0; r < nums.length; r++) {
            while (!max.isEmpty() && nums[max.peekLast()] <= nums[r]) max.pollLast();
            while (!min.isEmpty() && nums[min.peekLast()] >= nums[r]) min.pollLast();
            max.addLast(r);
            min.addLast(r);
            while (nums[max.peekFirst()] - nums[min.peekFirst()] > limit) {
                if (max.peekFirst() == l) max.pollFirst();
                if (min.peekFirst() == l) min.pollFirst();
                l++;
            }
            best = Math.max(best, r - l + 1);
        }
        return best;
    }
}
```

### Đoạn có độ dài cố định

Khi đề cho sẵn độ dài $K$ (567, 1343, 239) thì $l = r - K + 1$ (từ $r \ge K - 1$), không phải tìm ranh giới và cũng không cần $P$. Chỉ còn câu hỏi ở trên: thêm `a[r]`, bỏ `a[r - K]` thì cập nhật thế nào. Ví dụ 239 cần max nên dùng deque.

## Khi không chọn được P 

Dùng brute force in dãy đúng/sai của $Q$ theo $l$, với từng $r$. Khung cần đủ hai điều:

- Mọi dãy đều có dạng `Q Q Q x x x`, hoặc mọi dãy đều có dạng `x x Q Q Q`. 
- Ranh giới không lùi khi $r$ tăng.

Thiếu một điều là khung có thể sai. Ví dụ `[3, -1]` với $Q$ = "tổng $\ge 3$": dãy tại $r = 0$ là `Q`, tại $r = 1$ là `x x`, đều đúng dạng, nhưng $L$ lùi từ $0$ về $-1$. `l` không lùi theo nên khung đếm ra 2 đoạn có $Q$, thực tế chỉ có 1.
  
Nhiều khi chỉ cần biến đổi đề một bước là lại dùng được khung.

### Đúng K: trừ hai lần đếm

**992. Subarrays with K Different Integers.** Với "đúng $K$ giá trị khác nhau", nới hay co đều có thể hỏng. Dãy theo $l$ có dạng `x x Q Q x x`: phần đúng nằm giữa **hai** ranh giới.

Đặt $P_k$ = "có ít nhất $k$ giá trị khác nhau", nới ra vẫn giữ. "Đúng $K$" là có $P_K$ nhưng không có $P_{K+1}$, mà đoạn nào có $P_{K+1}$ thì cũng có $P_K$, nên: 

$$
\text{đúng } K = (\text{số đoạn có } P_K) - (\text{số đoạn có } P_{K+1})
$$

```java
class Solution {
    public int subarraysWithKDistinct(int[] nums, int k) {
        return atLeast(nums, k) - atLeast(nums, k + 1);
    }

    private int atLeast(int[] nums, int k) {
        int[] have = new int[nums.length + 1]; // 1 <= nums[i] <= n
        int l = 0, distinct = 0, count = 0;
        for (int r = 0; r < nums.length; r++) {
            if (have[nums[r]]++ == 0) distinct++;
            while (distinct >= k) {
                if (--have[nums[l]] == 0) distinct--;
                l++;
            }
            count += l;
        }
        return count;
    }
}
```

Công thức quen thuộc `atMost(K) - atMost(K - 1)` cũng là phép trừ này, nhưng đếm phần còn lại: `atMost(k)` đếm các đoạn có tối đa $k$ giá trị khác nhau, tức không có $P_{k+1}$. Khi nào trừ $K + 1$, khi nào trừ $K - 1$? Bắt đầu từ nhóm có chứa $K$, rồi trừ phần thừa (`k` là tham số của hàm):

| Đếm kiểu | Nhóm ban đầu (số giá trị khác nhau) | Phần thừa | Công thức | `while` | Cộng vào `count` |
| --- | --- | --- | --- | --- | --- |
| ít nhất | $K, K+1, \dots$ | từ $K+1$ trở lên | `atLeast(K) - atLeast(K + 1)` | `distinct >= k` | `l` |
| tối đa | $1, \dots, K$ | từ $K-1$ trở xuống | `atMost(K) - atMost(K - 1)` | `distinct > k` | `r - l + 1` |

Ví dụ `[1, 2, 1, 2, 3]`, $K = 2$. Trong 15 đoạn: 5 đoạn có 1 giá trị khác nhau; **7** đoạn có 2 giá trị; 3 đoạn có 3 giá trị.

- Ít nhất: $(7 + 3) - 3 = 7$.
- Tối đa: $(5 + 7) - 5 = 7$.

Hai cách cho cùng kết quả, chọn cách nào cũng được, miễn là `while` và phần cộng vào `count` đi đúng cặp.

### Cố định thêm một tham số 

**395. Longest Substring with At Least K Repeating Characters.** Với "mọi ký tự trong đoạn xuất hiện ít nhất $K$ lần", nới hay co đều có thể hỏng.

Cố định $d$, số ký tự khác nhau, rồi chạy khung với $P$ = "có hơn $d$ ký tự khác nhau", lần lượt $d = 1..26$. Tại mỗi $r$, chỉ cần xét đoạn dài nhất không có $P$: nếu một đoạn có đúng $d$ ký tự khác nhau thỏa đề, đoạn dài nhất kia chứa nó và có cùng tập ký tự, nên tần số không giảm và cũng thỏa đề.

Đoạn thỏa đề khi số ký tự khác nhau đạt ít nhất $K$ lần bằng số ký tự khác nhau. Giữ hai biến đếm này là kiểm tra được trong $O(1)$.

### Vẫn không được: đổi cách làm

| Trường hợp                                                         | Dùng                                                 |
| ------------------------------------------------------------------ | ---------------------------------------------------- |
| Tổng mà mảng có số âm (560, 862)                                   | prefix sum, với hash map (560) hoặc deque (862)      |
| $n$ nhỏ (3713: mọi ký tự xuất hiện số lần bằng nhau, $n \le 1000$) | cố định $l$, nới $r$, cập nhật $O(1)$: tổng $O(n^2)$ |