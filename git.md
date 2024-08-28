Tài Liệu Về Git
## 1. Git là gì?
Git là một hệ thống quản lý phiên bản phân tán (Distributed Version Control System - DVCS) được sử dụng để theo dõi các thay đổi trong mã nguồn trong quá trình phát triển phần mềm. Git cho phép nhiều nhà phát triển cùng làm việc trên một dự án mà không lo lắng về việc ghi đè lên công việc của nhau. Mọi thay đổi đều được ghi lại và có thể quay lại bất kỳ trạng thái nào của dự án một cách dễ dàng.

## 2. Các khái niệm cơ bản

Repository (Repo): Là nơi lưu trữ toàn bộ mã nguồn của dự án, bao gồm cả lịch sử các thay đổi. Repo có thể là một thư mục trên máy tính cá nhân hoặc trên máy chủ từ xa (như GitHub, GitLab).

Commit: Là một snapshot của toàn bộ mã nguồn tại một thời điểm. Mỗi commit đều có một mã hash duy nhất và được sử dụng để theo dõi các thay đổi trong repo.

Branch: Là một nhánh của mã nguồn cho phép bạn phát triển một tính năng riêng biệt mà không ảnh hưởng đến các phần còn lại của dự án. Branch mặc định khi tạo repo là main hoặc master.

Merge: Là quá trình tích hợp các thay đổi từ một nhánh khác vào nhánh hiện tại. Khi thực hiện merge, Git sẽ kết hợp mã nguồn từ hai nhánh lại với nhau.

Pull Request (PR) hoặc Merge Request (MR): Là yêu cầu hợp nhất mã từ một nhánh vào nhánh khác, thường được sử dụng trong các hệ thống Git từ xa như GitHub hoặc GitLab.

## 3. Các lệnh Git cơ bản

3.1. Thiết lập ban đầu
```
# Thiết lập tên người dùng và email
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"

# Kiểm tra cấu hình hiện tại
git config --list
```
3.2. Khởi tạo và clone repository
```
# Khởi tạo một repository mới
git init

# Clone một repository từ xa về máy tính
git clone <url>
```
3.3. Thêm, commit và push thay đổi
```
# Kiểm tra trạng thái của repo (file nào đã thay đổi)
git status

# Thêm file mới hoặc thay đổi vào staging area
git add <file_name>

# Commit thay đổi với một thông điệp
git commit -m "commit message"

# Push các thay đổi lên repository từ xa
git push origin <branch_name>
```
3.4. Làm việc với branch
```
# Tạo một branch mới
git branch <branch_name>

# Chuyển sang branch mới
git checkout <branch_name>

# Tạo và chuyển ngay sang branch mới
git checkout -b <branch_name>

# Merge branch khác vào branch hiện tại
git merge <branch_name>

# Xóa branch (sau khi đã merge)
git branch -d <branch_name>
```
3.5. Cập nhật từ repository từ xa
```
# Lấy về các thay đổi từ repository từ xa
git fetch

# Cập nhật branch hiện tại với thay đổi từ repository từ xa
git pull origin <branch_name>
```
3.6. Kiểm tra lịch sử và revert
```
# Xem lịch sử các commit
git log

# Xem sự khác biệt giữa các commit
git diff

# Revert lại commit trước đó
git revert <commit_id>

# Reset lại về một trạng thái trước đó (cẩn thận khi sử dụng)
git reset --hard <commit_id>
```
## 4. Sử dụng Git trong làm việc nhóm
Khi làm việc nhóm, Git giúp quản lý mã nguồn dễ dàng hơn bằng cách chia công việc thành các branch riêng biệt. Một quy trình làm việc thông thường là:

Clone repository từ xa về máy.
Tạo branch mới để phát triển tính năng mới.
Commit và push các thay đổi lên repository từ xa.
Tạo pull request để yêu cầu hợp nhất mã vào nhánh chính.
Review mã và thực hiện merge khi mọi thứ đã sẵn sàng.

Một số [git command khác](https://docs.google.com/spreadsheets/d/1r961V9d8WKuavK7ID5jeFpPxr9x-pI42DM5508a23Qs/edit?usp=sharing)