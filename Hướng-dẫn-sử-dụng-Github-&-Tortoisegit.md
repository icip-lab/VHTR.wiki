# 1. Mô tả về branch (nhánh)
https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell

Mô hình hoạt động của git, mỗi phiên bản của project được xem như 1 node (màu xám). Hình 11 (Figure 11. A branch and its commit history).

Mỗi khi một branch được tạo ra, chính là tạo ra một con trỏ (pointer) màu đỏ cam.  Mặc định git luôn có con trỏ master. Hay còn được gọi là master branch.

Nếu chỉ dùng master branch, mỗi khi một node mới được cập nhật từ một máy local, có thể xung đột với nội dung trong máy local khác.
(khi có nhiều người cùng tham gia phát triển phần mềm)

Trường hợp nhiều người cùng phát triển phần mềm, có thể xây dựng các branch nhỏ từ master branch. Ví dụ testing branch trong hình 17 (Figure 17. Divergent history).

Thực hành --> Tạo dev branch (an-dev / nhi-dev) trên github để phát triển riêng mà không tạo xung đột. (xem hướng dẫn ở phần 2)

Ví dụ: xây dựng sub-branch như trong hình 23 (Figure 23. Work continues on iss53).

Sau khi hoàn tất một function/một task trong sub-branch, có thể cập nhật master branch theo sub-branch. Hình 24 và 25 (Figure 24. Three snapshots used in a typical merge và Figure 25. A merge commit)

Do đó, trong project này, mỗi một task sẽ tạo một sub-branch (task1a-dev), sau khi hoàn thành một task, anh sẽ merge sub-branch vào master branch. 
Chú ý: không thực hiện commit/push vào master branch.

# 2. Các lệnh cơ bản của tortoisegit
- chọn branch trên github: nhấn vào tab code, ngay trên danh sách file, có nút branch, nhấn chọn branch. (để chuyển đến các branch khác nhau)

- tạo branch: mỗi branch được tạo mới sẽ cần một branch làm cơ sở (base branch).
Ví dụ: để tạo an-dev branch từ **master branch**, chọn branch là **master branch** (base branch)
nhấn nút branch lần nữa, nhập tên branch cần tạo "an-dev" vào ô create branch ngay trên cùng.

- clone git (download) : trong một folder bất kì, nhấn chuột phải, chọn "git clone" --> nhập URL là link đến project trên github [https://github.com/icip-lab/VHTR]

- sau khi clone, nhấn chuột phải vào thư mục VHTR chọn git sync --> remote branch (branch trên github) chọn an-dev hoặc nhi-dev hoặc task1-dev hoặc taskX-dev --> thư mục VHTR khi này sẽ cập nhật theo nội dung trên github

- thay đổi nội dung file. Ví dụ file README.

- commit (ghi chú những thay đổi của các file trong project - bước này vẫn chưa upload file lên github) nhấn chuột phải vào thư mục VHTR chọn git commit. Hộp thoại hiển thị những thay đổi trong tất cả file của project. Kiểm tra remote branch, yêu cầu không dùng remote branch là master branch. Trước khi nhấn Commit, ghi những nội dung đã thay đổi trong phần message (Updated file ... / Updated function ABC / Added function ABC, ...)

- push file (upload file lên github) sau khi nhấn nút Commit, hộp thoại Push hiển thị, nhấn nút Push để upload file lên github.

