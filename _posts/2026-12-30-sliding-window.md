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

Thật ra cả hai cùng tìm một vị trí: với mỗi đầu phải $r$, đầu trái lớn nhất mà đoạn có một tính chất $P$. Chỉ cần chứng minh một lần, sau đó mỗi bài chỉ còn chọn $P$ và tìm cách kiểm tra $P$ thật nhanh.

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

for (int r = 0; r < n; r++) {
    // bước 1: thêm a[r]

    // bước 2: bỏ a[l]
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
3. Cả hai đều không: xem phần "Khi chưa chọn được P".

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

Không chắc hai câu trả lời thì dùng brute force để in dãy đúng/sai của $Q$ theo $l$, với từng $r$. Chọn được $P$ khi và chỉ khi đủ hai điều:

- Mọi dãy đều có dạng `Q Q Q x x x`, hoặc mọi dãy đều có dạng `x x Q Q Q`. 
- Ranh giới không lùi khi $r$ tăng.

Thiếu một điều là khung có thể sai. Ví dụ `[3, -1]` với $Q$ = "tổng $\ge 3$": dãy tại $r = 0$ là `Q`, tại $r = 1$ là `x x`, đều đúng dạng, nhưng $L$ lùi từ $0$ về $-1$. `l` không lùi theo nên khung đếm ra 2 đoạn có $Q$, thực tế chỉ có 1.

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

Khung giữ nguyên, chỉ đổi cấu trúc dữ liệu lưu trạng thái của đoạn. Câu cần hỏi: **khi `l` rời đi thì cập nhật thế nào?** Cập nhật đúng nghĩa là trạng thái mới phải bằng trạng thái tính lại từ đầu trên $[l+1, r]$.

| $P$ dựa trên | Lưu | Khi `l` rời đi | Bài |
| --- | --- | --- | --- |
| tổng, số lượng | biến đếm | `sum -= a[l]` | 209, 1004 |
| tần số | mảng tần số | `cnt[a[l]]--` | 76, 3 |
| số giá trị khác nhau | mảng tần số (hoặc hash map) và biến đếm | `if (--cnt[a[l]] == 0) distinct--` | 904, 992 |
| OR | số phần tử bật từng bit | với mỗi bit `b` mà `a[l]` bật: `if (--bits[b] == 0) or -= 1 << b` | 3097 |
| min, max | monotonic deque chứa vị trí | với mỗi deque: `if (q.peekFirst() == l) q.pollFirst()` | 1438 |

Hai dòng đầu trừ thẳng được. Ba dòng sau thì không, nên phải lưu thêm thông tin để biết ai còn lại sau khi `l` rời đi: số giá trị khác nhau và OR cần số đếm, min và max cần deque.

Với OR: `[6, 6]` và `[6]` đều có OR bằng 6. Bỏ một số 6, đoạn đầu còn 6, đoạn sau còn 0. Chỉ biết OR và số bị bỏ thì chưa đủ để tính kết quả mới, nên phải đếm số phần tử bật từng bit. Một bit còn trong OR khi và chỉ khi còn ít nhất một phần tử bật nó, nên số đếm về 0 thì tắt bit đó.

**1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit.** $P$ = "max $-$ min $>$ limit". Nới ra thì max không giảm, min không tăng nên $P$ được giữ. Hai deque lưu chỉ số, đầu deque là vị trí của max và min. Với max, trước khi thêm $r$ ta bỏ ở đuôi mọi phần tử không lớn hơn `nums[r]`: chúng rời đoạn trước $r$ nên không còn cần để làm max: 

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

**Vì sao bỏ `l` xong, đầu deque vẫn là max?** Deque `max` chỉ chứa các vị trí trong đoạn, $l \le q_0 < q_1 < \dots < q_m = r$, với giá trị giảm dần. Ta có:

$$
\begin{aligned}
a[q_0] &\text{ là max của } [l, r] \\
a[q_i] &\text{ là max của } [q_{i-1} + 1, r], \quad i \ge 1
\end{aligned}
\qquad (1)
$$

Lấy một vị trí $j$ trong khoảng đang xét mà không có trong deque. $j$ từng được thêm vào, và chỉ có hai đường ra: ở đầu, khi `l` đi qua nó, hoặc ở đuôi, khi một phần tử đứng sau và không nhỏ hơn đẩy nó ra. Vì $j \ge l$ nên `l` chưa đi qua, vậy $j$ đã bị đẩy ra ở đuôi. Phần tử đẩy nó cũng đứng sau $l$, nên cứ lần tiếp như vậy sẽ tới một phần tử còn trong deque, từ $q_i$ trở đi, nên không lớn hơn $a[q_i]$.

Khi bỏ $l$, ta cần max của $[l+1, r]$:

- $q_0 = l$: bỏ $q_0$. Theo (1), $a[q_1]$ là max của $[q_0 + 1, r]$, chính là $[l+1, r]$. Lúc này chắc chắn có $q_1$: vì `limit` $\ge 0$, `while` chỉ chạy khi max khác min, nên $l < r$, mà $r$ luôn ở trong deque.
- $q_0 > l$: không bỏ ai. $a[q_0]$ là max của $[l, r]$ và vẫn nằm trong $[l+1, r]$, nên vẫn là max.

Mỗi vị trí vào deque một lần, ra tối đa một lần, nên cả mảng tốn $O(n)$. Deque `min` chứng minh tương tự.

### Khi không cần bỏ chính xác

**424. Longest Repeating Character Replacement.** Được thay tối đa $K$ ký tự để cả đoạn giống nhau, nên $P$ = "độ dài $-$ tần số lớn nhất $> K$". Nới thêm một ký tự thì độ dài tăng 1, tần số lớn nhất tăng tối đa 1, nên $P$ được giữ.

Tần số lớn nhất khó cập nhật khi `l` rời đi, nhưng vì chỉ tìm **dài nhất**, ta được giữ giá trị lớn nhất từng gặp, không cần giảm.

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] cnt = new int[26];
        int l = 0, maxFreq = 0, best = 0;
        for (int r = 0; r < s.length(); r++) {
            maxFreq = Math.max(maxFreq, ++cnt[s.charAt(r) - 'A']);
            while (r - l + 1 - maxFreq > k) {
                cnt[s.charAt(l) - 'A']--; // không giảm maxFreq
                l++;
            }
            best = Math.max(best, r - l + 1);
        }
        return best;
    }
}
```

- **Không bị thiếu:** `maxFreq` không nhỏ hơn tần số thật, nên `while` dừng sớm hơn hoặc đúng lúc. Đoạn giữ lại không ngắn hơn đoạn đúng.
- **Không bị thừa:** đoạn giữ lại dài tối đa `maxFreq + K`. Lúc `maxFreq` đạt được, có một đoạn thật chứa `maxFreq` ký tự giống nhau và dài không quá `maxFreq + K`: `maxFreq` mỗi lần chỉ tăng 1, trước khi thêm `s[r]` đoạn dài tối đa `(maxFreq - 1) + K`, thêm một ký tự thì tối đa `maxFreq + K`. Nới đoạn đó tới độ dài `maxFreq + K` (hoặc hết chuỗi) vẫn chỉ phải thay tối đa $K$ ký tự, nên độ dài này đạt được thật.

Cách này **không** dùng được để đếm số đoạn, vì `l` có thể không còn bằng $L(r) + 1$.

### Đoạn có độ dài cố định

Khi đề cho sẵn độ dài $K$ (567, 1343, 239) thì $l = r - K + 1$ (từ $r \ge K - 1$), không phải tìm ranh giới và cũng không cần $P$. Chỉ còn câu hỏi ở trên: thêm `a[r]`, bỏ `a[r - K]` thì cập nhật thế nào. Ví dụ 239 cần max nên dùng deque.

## Khi chưa chọn được P

Nhiều khi chỉ cần biến đổi đề một bước là lại dùng được khung: trừ hai lần đếm, cố định thêm một tham số, xét phần ngoài đoạn, hoặc chạy trên dãy khác.

### Đúng K: trừ hai lần đếm

**992. Subarrays with K Different Integers.** Với "đúng $K$ giá trị khác nhau", nới hay co đều có thể hỏng. Dãy theo $l$ có dạng `x x Q Q x x`: phần đúng nằm giữa **hai** ranh giới.

Khung không đếm thẳng được "đúng $K$", nhưng đếm được "ít nhất $k$": đặt $P_k$ = "có ít nhất $k$ giá trị khác nhau" thì nới ra vẫn giữ, đếm số đoạn có $P_k$ như bài 1358.

Vậy ta tìm "đúng $K$" bên trong "ít nhất $K$". Một đoạn có ít nhất $K$ giá trị khác nhau thì rơi vào đúng một trong hai loại:

- có đúng $K$ giá trị,
- có từ $K+1$ giá trị trở lên, tức là có $P_{K+1}$.

Nên:

$$
(\text{số đoạn có } P_K) = (\text{số đoạn đúng } K) + (\text{số đoạn có } P_{K+1})
$$

Chuyển vế:

$$
(\text{số đoạn đúng } K) = (\text{số đoạn có } P_K) - (\text{số đoạn có } P_{K+1})
$$

Ví dụ `[1, 2, 1, 2, 3]`, $K = 2$: có 10 đoạn chứa ít nhất 2 giá trị khác nhau, trong đó 3 đoạn chứa ít nhất 3. Còn lại $10 - 3 = 7$ đoạn có đúng 2.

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

Công thức quen thuộc `atMost(K) - atMost(K - 1)` cũng tách như vậy, nhưng theo chiều "tối đa": đoạn có tối đa $K$ giá trị thì hoặc có đúng $K$, hoặc có tối đa $K-1$. Với ví dụ trên là $12 - 5 = 7$.

| Đếm kiểu | Loại cần bỏ | Công thức | `while` | Cộng vào `count` |
| --- | --- | --- | --- | --- |
| ít nhất $K$ | ít nhất $K+1$ | `atLeast(K) - atLeast(K + 1)` | `distinct >= k` | `l` |
| tối đa $K$ | tối đa $K-1$ | `atMost(K) - atMost(K - 1)` | `distinct > k` | `r - l + 1` |

1248 (đúng $K$ số lẻ) và 930 (tổng đúng bằng $K$, mảng 0/1) làm y hệt. Ở bài 930, $K$ có thể bằng $0$ nên `while` cần thêm `l <= r`.

### Cố định thêm một tham số 

**395. Longest Substring with At Least K Repeating Characters.** Với "mọi ký tự trong đoạn xuất hiện ít nhất $K$ lần", nới hay co đều có thể hỏng.

Cố định $d$, số ký tự khác nhau, rồi chạy khung với $P$ = "có hơn $d$ ký tự khác nhau", lần lượt $d = 1..26$. Tại mỗi $r$, chỉ cần xét đoạn dài nhất không có $P$: nếu một đoạn có đúng $d$ ký tự khác nhau thỏa đề, đoạn dài nhất kia chứa nó và có cùng tập ký tự, nên tần số không giảm và cũng thỏa đề.

Giữ hai biến đếm: số ký tự khác nhau, và số ký tự đã xuất hiện ít nhất $K$ lần. Đoạn thỏa đề khi hai số này bằng nhau, kiểm tra trong $O(1)$.

### P nói về phần ngoài đoạn

Có đề đặt điều kiện lên phần **còn lại** của mảng. Nới đoạn ra thì phần ngoài co lại, nên câu hỏi chọn $P$ thành: phần ngoài co lại thì điều kiện có chắc vẫn giữ không? Khi cập nhật cũng ngược lại: thêm `a[r]` là lấy nó khỏi phần ngoài, còn `l` rời đi là **trả** `a[l]` về phần ngoài.

**1658. Minimum Operations to Reduce X to Zero.** Bỏ ít phần tử nhất ở hai đầu sao cho tổng bỏ đi bằng `x`, tức là giữ đoạn giữa dài nhất mà tổng phần ngoài bằng `x`. Các số đều dương, nên lấy $P$ = "tổng phần ngoài $<$ `x`".

```java
class Solution {
    public int minOperations(int[] nums, int x) {
        int out = 0, l = 0, best = -1;
        for (int v : nums) out += v;
        if (out < x) return -1;
        for (int r = 0; r < nums.length; r++) {
            out -= nums[r];
            while (out < x) {
                out += nums[l]; // trả a[l] về phần ngoài
                l++;
            }
            if (out == x) best = Math.max(best, r - l + 1);
        }
        return best < 0 ? -1 : nums.length - best;
    }
}
```

Nhờ dòng `if (out < x)`, đoạn rỗng không có $P$ nên `while` không cần `l <= r`.

Với mỗi $r$, `l` càng tăng thì tổng ngoài càng lớn, nên chỉ có tối đa một `l` cho tổng ngoài đúng bằng `x`. Nếu có thì đó là `l` đầu tiên không còn $P$, chính là `l` sau `while`.

### Chạy khung trên dãy tự dựng

`l` và `r` không nhất thiết chạy trên mảng của đề. Dựng một dãy $b$ mới rồi chạy khung trên $b$, `l` rời đi thì bỏ `b[l]`. Ba cách dựng hay gặp:

| Dựng $b$ | Dùng khi |
| --- | --- |
| sắp xếp mảng | thứ tự ban đầu không quan trọng, chỉ quan tâm các giá trị gần nhau |
| gộp nhiều dãy rồi sắp xếp, mỗi phần tử kèm nhãn dãy gốc | cần chọn từ nhiều dãy cùng lúc |
| với mỗi giá trị, danh sách các vị trí của nó | mỗi lần chỉ quan tâm một giá trị |

Độ dài cần tìm có khi là hiệu $b[r] - b[l]$ thay vì số phần tử. $b$ không giảm nên với mỗi $r$, đoạn ngắn nhất có $P$ vẫn bắt đầu tại $L(r)$. Sau `while`, độ dài đó là `b[r] - b[l - 1]`, khi `l > 0`.

**1838. Frequency of the Most Frequent Element.** Được tăng tổng cộng tối đa `k` đơn vị, hỏi nhiều nhất bao nhiêu phần tử bằng nhau. Rẻ nhất là nâng các phần tử gần nhau nhất lên bằng phần tử lớn nhất trong nhóm. Vì vậy sắp xếp trước, nhóm đó sẽ là một đoạn liền nhau. $P$ = "chi phí nâng cả đoạn lên $b[r]$ lớn hơn `k`": nới ra thì chi phí không giảm.

```java
class Solution {
    public int maxFrequency(int[] nums, int k) {
        Arrays.sort(nums);
        long sum = 0;
        int l = 0, best = 0;
        for (int r = 0; r < nums.length; r++) {
            sum += nums[r];
            while ((long) nums[r] * (r - l + 1) - sum > k) {
                sum -= nums[l];
                l++;
            }
            best = Math.max(best, r - l + 1);
        }
        return best;
    }
}
```

### Vẫn không được: đổi cách làm

| Trường hợp                                                         | Dùng                                                 |
| ------------------------------------------------------------------ | ---------------------------------------------------- |
| Tổng mà mảng có số âm (560, 862)                                   | prefix sum, với hash map (560) hoặc deque (862)      |
| $n$ nhỏ (3713: mọi ký tự xuất hiện số lần bằng nhau, $n \le 1000$) | cố định $l$, nới $r$, cập nhật $O(1)$: tổng $O(n^2)$ |