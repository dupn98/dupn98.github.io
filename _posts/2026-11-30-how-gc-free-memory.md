---
title: "GC giải phóng bộ nhớ như thế nào"
description: Mark and sweep, young và old collection, và vì sao tốc độ cấp phát (allocation) quyết định chi phí của GC
date: 2026-11-30 14:50:52 +0700
categories: [Java] # e.g. [Blogging, Tutorial] — max 2 levels
tags: [java, jvm, gc, performance, book-notes] # e.g. [jekyll, docker] — lowercase
pin: false # true to pin on the home page
toc: true # table of contents
comments: true
math: false # true to enable MathJax
mermaid: false # true to enable Mermaid diagrams
# author: <id> # needs an entry in _data/authors.yml (default: social.name)
# image:
#   path: /assets/img/posts/2026-11-30-how-gc-free-memory/cover.png # recommended 1200x630
#   alt: Cover image description
---

Ghi chú phần cuối chương 4 của *Optimizing Cloud Native Java*. Ở [phần trước]({% post_url 2026-11-26-how-object-live-in-memory %}), ta đã thấy object sống trong bộ nhớ như thế nào: Eden, survivor space, old generation và giả thuyết weak generational đứng sau chúng. Giờ đến lượt chính garbage collector, với ba câu hỏi:

- GC quyết định thế nào là rác?
- Vì sao có lần GC dừng rất ngắn, có lần lại dừng rất lâu?
- Vì sao cách ứng dụng **cấp phát (allocate)** bộ nhớ lại quan trọng hơn gần như mọi thứ khác?

## Mark and sweep: ý tưởng cơ bản

- Mọi collector dùng trong production đều bắt đầu từ "mark and sweep". Sách đưa ra một phiên bản đơn giản: collector giữ danh sách mọi object đã được cấp phát, rồi:

1. **Clear:** xoá dấu đánh dấu trên mọi object.
2. **Mark:** bắt đầu từ GC roots, đi theo mọi tham chiếu và đánh dấu mọi object đi tới được.
3. **Sweep:** duyệt lại danh sách. Object nào **không** được đánh dấu là rác; trả vùng nhớ của nó về free list.

- Nhắc lại, [GC root]({% post_url 2026-11-26-how-object-live-in-memory %}#gc-roots) là một pointer nằm **bên ngoài** heap và trỏ vào **trong** heap: local variable trong stack frame, static field, reference do native code giữ, CPU register, class metadata.
- Các object đi tới được từ roots tạo thành **live object graph** (đồ thị object còn sống) — nói chính xác thì đó là *bao đóng bắc cầu* (transitive closure) của các object đi tới được. Object không đi tới được là object đã chết, kể cả khi vẫn còn những object chết khác trỏ vào nó.

## Xem heap như thế nào

- `jmap -histo` in ra số instance và số byte mà mỗi class đang dùng:

```
num    #instances       #bytes  class name
----------------------------------------------
   1:        ...           ...   [B
   2:        ...           ...   java.lang.String
   ...
```

- Nhưng đó chỉ là một **snapshot**, nên nó không trả lời được những câu ta thật sự quan tâm: *Heap lớn đến đâu? Nó thay đổi theo thời gian ra sao? Có bị leak không?* Muốn trả lời, ta cần **JDK Flight Recorder (JFR)** và **GC log**.

## Một vài thuật ngữ về GC

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Stop-the-world (STW)** | Mọi thread của ứng dụng bị dừng trong lúc GC chạy. |
| **Concurrent** | GC chạy *cùng lúc* với các thread của ứng dụng. Khó xây dựng hơn và tốn kém hơn. |
| **Parallel** | GC dùng *nhiều thread* (nhiều core) cùng lúc. |
| **Exact** | GC biết chính xác field nào là tham chiếu, field nào là số. |
| **Conservative** (bảo thủ) | GC không phân biệt được, nên phải coi mọi thứ trông giống con trỏ là con trỏ. Tốn công vô ích. |
| **Moving** (di chuyển) | Object có thể bị chuyển sang địa chỉ mới. Java làm được điều này vì code không bao giờ nhìn thấy địa chỉ thô. |
| **Compacting** | Cuối mỗi lần GC, các object còn sống được dồn sát lại với nhau, không để lại lỗ hổng (phân mảnh). |
| **Evacuating** (di dời) | Cả một vùng được dọn trống bằng cách sao chép các object còn sống sang nơi khác. Survivor space ở phần trước hoạt động theo cách này. |

- **Parallel** không phải **concurrent**: một collector có thể dùng nhiều thread GC mà vẫn stop-the-world.

## Parallel collectors

- Sách dùng **parallel collectors** — collector mặc định trước Java 9, đến nay vẫn tốt cho throughput — để giải thích chi phí của GC. **Mọi lần thu gom đều stop-the-world hoàn toàn**, và mọi core đều dồn vào làm GC. Có hai loại: **young** và **old (full)**.

### Young collection

- Young collection xảy ra khi một thread cần [TLAB]({% post_url 2026-11-26-how-object-live-in-memory %}#nơi-object-sinh-ra-eden-và-tlab) mới (Thread-Local Allocation Buffer — vùng nhỏ trong Eden dành riêng cho mỗi thread để cấp phát object mà không phải tranh lock) mà **Eden đã hết chỗ**. Lúc đó mọi thread đều dừng, vì chẳng bao lâu nữa các thread khác cũng sẽ hết chỗ y như vậy.

1. Dừng mọi thread của ứng dụng.
2. Bắt đầu từ **GC roots** và các **dirty card** trong card table, dùng nhiều thread để đánh dấu các object còn sống trong young generation (Eden và survivor space đang dùng).
3. **Evacuate:** sao chép các object còn sống sang survivor space đang trống và tăng tuổi của chúng. Object nào đủ già thì được promote lên old generation.
4. Coi Eden và survivor space cũ là **hoàn toàn trống**.
5. Cho các thread của ứng dụng chạy tiếp.

- Collector **không bao giờ đụng đến object đã chết**: nó chỉ sao chép những object sống sót ra ngoài, rồi coi cả vùng là trống. Nếu 98% Eden là rác thì 98% đó không tốn gì cả. Khối lượng công việc phụ thuộc vào số object **sống sót**, không phụ thuộc vào kích thước Eden. Vì vậy trên một JVM hiện đại với heap 2 GB, mỗi lần dừng cho young GC thường chỉ mất vài mili giây, có khi chưa tới một mili giây.

### Old collection

- Old generation được thu gom bởi **ParallelOld**, collector này **compact** các object còn sống ngay tại chỗ. Không còn phân mảnh, nhưng tốn rất nhiều CPU, và thời gian dừng tăng lên: mặc định old generation lớn gấp khoảng **7 lần** young generation, trong khi thời gian mark tăng theo số object **còn sống** — mà old generation, theo định nghĩa, chính là nơi chứa chúng. Vì thế thời gian dừng tăng **gần như tuyến tính theo kích thước heap**.
- Chỉnh sửa mark-and-sweep để rút ngắn những lần dừng này gần như không bao giờ hiệu quả: GC đã có hơn 40 năm nghiên cứu phía sau. Lời giải thật sự là một loại collector khác — **concurrent collector**, làm phần lớn công việc trong lúc ứng dụng vẫn chạy. Đó là chủ đề của chương 5, và chúng cũng có cái giá riêng.

## Vai trò của allocation

- GC **không** chạy theo lịch. Nó chạy **khi cấp phát thất bại** — tức là khi không còn bộ nhớ trống để tạo object mới. Vì vậy:

> **Cấp phát càng nhanh, GC chạy càng thường xuyên.**

### Một ví dụ cụ thể

- Heap trong ví dụ của sách: tổng 2 GB, gồm old generation 1.5 GB và young generation 500 MB — **Eden 400 MB** cộng hai survivor space, mỗi cái **50 MB**. Tốc độ cấp phát là **100 MB/s**, object sống 200 ms, mỗi lần dừng cho young GC mất 2 ms, cho full GC mất 100 ms.
- Cứ 4 giây Eden lại đầy, nên cứ 4 giây có một lần young GC. Ở mỗi lần GC, chỉ những object được tạo trong 200 ms gần nhất còn sống: 100 MB/s × 0.2 s = **20 MB sống sót**, nằm gọn trong survivor space 50 MB. Không có gì bị promote, old generation luôn trống, và ứng dụng chỉ thấy một lần dừng 2 ms sau mỗi 4 giây — giả thuyết weak generational vận hành hoàn hảo.

### Khi allocation tăng đột biến

- Ứng dụng thật thường cấp phát theo **từng đợt (bursty)**. Giả sử 2 giây đầu ổn định ở 100 MB/s, rồi 1 giây tăng vọt lên **1 GB/s**, sau đó trở lại bình thường. Heap thay đổi qua từng lần GC như sau (trước → sau GC):

| Thời điểm | Chuyện gì xảy ra | Eden (400 MB) | S0 / S1 (50 MB) | Old (1.5 GB) |
|---|---|---|---|---|
| 0 → 2 s | Ổn định, 100 MB/s | 0 → 200 MB | 0 / 0 | 0 |
| 2.2 s — GC0 | Tăng vọt lên 1 GB/s, Eden đầy sau 0.2 s; 100 MB còn sống | 400 → 0 MB | 0 / 0 | 0 → **100 MB** |
| 2.602 s — GC1 | Vẫn 1 GB/s, Eden lại đầy sau 0.4 s; 200 MB còn sống | 400 → 0 MB | 0 / 0 | 100 → **300 MB** |
| 3.004 s — GC2 | Vẫn 1 GB/s, như trên | 400 → 0 MB | 0 / 0 | 300 → **500 MB** |
| 7.006 s — GC3 | Trở lại 100 MB/s; chỉ 20 MB còn sống | 400 → 0 MB | 0 → **20 MB** / 0 | 500 MB |

- Trong đợt tăng vọt, lượng object còn sống ở mỗi lần GC (100–200 MB) lớn hơn hẳn survivor space (**50 MB**), nên JVM **promote thẳng chúng lên Old**, bỏ qua survivor.
- Sau GC3 mọi thứ trở lại như ví dụ trước, nhưng Old vẫn đứng yên ở **500 MB**, toàn object ngắn hạn đã chết từ lâu. Young GC không bao giờ nhìn vào Old, nên chúng nằm đó cho đến lần **full GC** tiếp theo — loại GC đắt đỏ, dừng lâu.
- Đây là **premature promotion** (promote quá sớm): object bị đưa lên old generation không phải vì sống lâu, mà vì cấp phát nhanh đến mức GC chạy trước khi chúng kịp chết. Sách gọi đây là một trong những hệ quả gián tiếp quan trọng nhất của garbage collection, và là điểm xuất phát của rất nhiều bài toán tuning.

## Điều cần nhớ

- [Phần 1]({% post_url 2026-11-26-how-jvm-run-your-code %}) cho thấy JVM viết lại code của bạn lúc runtime, nên hãy đo chứ đừng đoán; [phần 2]({% post_url 2026-11-26-how-object-live-in-memory %}) cho thấy hình dạng của heap được quyết định bởi vòng đời của object. Phần này bổ sung: GC được dẫn dắt bởi allocation — young collection rẻ, old collection tăng theo kích thước heap, và cấp phát quá nhanh sẽ **promote quá sớm những object ngắn hạn**.
- Vì vậy đừng bắt đầu bằng các GC flag. Hãy bắt đầu với hai câu hỏi: **ứng dụng của mình cấp phát nhanh đến mức nào**, và **object của mình sống bao lâu**? Phần lớn vấn đề về GC thực chất là vấn đề allocation trá hình.
- Ở chương 5, sách chuyển sang các collector hiện đại — **G1** (mặc định), **Shenandoah** và **ZGC** — dùng kỹ thuật concurrent để tránh những lần dừng stop-the-world kéo dài.
