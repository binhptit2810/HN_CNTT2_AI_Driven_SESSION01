# Bài C4 — Quay lui mà giữ dòng của mình

## 1. Dựng repo luyện tập

Trong thư mục `C4/starter`, chạy lệnh dựng repo:

```bash
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Repo `C4/todo-c4` được tạo với 1 commit gốc và 3 tệp đang có thay đổi chưa commit.

---

## 2. Kiểm tra hiện trạng và xác định các tệp agent đã sửa

Chuyển vào thư mục `C4/todo-c4` và chạy lần lượt các lệnh kiểm tra:

### 2.1. Xem lịch sử commit và danh sách tệp thay đổi

```bash
git log --oneline
```

Kết quả:

```text
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```

Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

### 2.2. Đọc chi tiết thay đổi bằng `git diff`

```bash
git diff
```

Kết quả:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

### 2.3. Chạy test để xem lỗi hiện tại

```bash
npm test
```

Kết quả (tóm tắt các dòng chính):

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✖ 06:30 ngày 08/12: T1 và T2 quá hạn
  Expected values to be strictly equal: '' !== 'T1,T2'
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  actual: 'Việc của nhóm · 0 quá hạn'
  expected: 'Việc của nhóm · 1 quá hạn'
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 2
ℹ fail 2
```

### 2.4. Phân loại từng tệp đã đổi và lý do không chạy `git restore .`

- **`src/app.js`** *(của Nam — giữ lại)*: thêm đúng một dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` để in thời điểm cập nhật.
- **`src/tasks.js`** *(của agent — bỏ)*: đổi tên thuộc tính `due` thành `dueDate` ở cả 3 việc `T1`, `T2`, `T3`, nhưng không cập nhật `src/filters.js` (vẫn dùng `t.due`), khiến `overdue()` luôn trả về mảng rỗng.
- **`test/filters.test.js`** *(của agent — bỏ)*: sửa giá trị mong đợi của test 1 từ `'T1'` thành `''` để test 1 "qua giả" thay vì sửa lỗi thật.

**Vì sao không dùng `git restore .`?**  
Lệnh `git restore .` hoàn tác toàn bộ thay đổi chưa commit trong cả thư mục làm việc, nên sẽ xóa luôn dòng Nam vừa thêm trong `src/app.js`. Vì vậy cần chỉ rõ đúng 2 tệp do agent sửa khi chạy `git restore`.

---

## 3. Bỏ phần agent sửa và kiểm tra lại trước khi commit

### 3.1. Khôi phục riêng 2 tệp của agent về commit gốc

```bash
git restore src/tasks.js test/filters.test.js
```

Lệnh chạy thành công (không in lỗi).

### 3.2. Kiểm tra lại trạng thái, diff và bộ test

```bash
git status --short
```

Kết quả:

```text
 M src/app.js
```

```bash
git diff
```

Kết quả:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

```bash
npm test
```

Kết quả:

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```

Chỉ còn đúng dòng in thời điểm cập nhật của Nam trong `src/app.js` và cả 4/4 test đều đã qua.

---

## 4. Commit dòng của Nam

Đưa `src/app.js` vào vùng chờ (staging) và tạo đúng một commit mới với thông điệp theo yêu cầu:

```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:

```text
[main 0244fff] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

---

## 5. Kiểm chứng kết quả cuối cùng

### 5.1. Kiểm tra bằng các lệnh yêu cầu trong đề

```bash
git log --oneline
```

Kết quả:

```text
0244fff (HEAD -> main) In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```

Kết quả:

```text
(không in gì — working tree sạch)
```

```bash
git show HEAD
```

Kết quả:

```diff
commit 0244fff145b0a3cbb6c30eaa6d3c35a22a6e8231 (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Mon Dec 7 18:01:20 2026 +0700

    In thời điểm cập nhật

diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

```bash
npm test
```

Kết quả:

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
```

### 5.2. Chạy script tự kiểm trong thư mục `C4`

```bash
node kiem_tra.js
```

Kết quả:

```text
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```

---

## 6. Rút kinh nghiệm (Lesson 04 — Commit trước khi giao việc)

- Luôn kiểm tra `git status --short` sạch và **commit phần việc mình đã làm xong trước khi giao việc cho agent**.
- Khi đã có commit làm mốc an toàn, mọi thay đổi xuất hiện trong `git diff` sau đó đều rõ ràng là của agent; nếu agent làm hỏng (kể cả tự ý sửa test), ta có thể quay lui an toàn bằng `git restore .` mà không làm mất công việc trước đó của mình.
