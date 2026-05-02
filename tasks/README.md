# 🚀 Music Streaming Platform - Product Backlog

## 🎯 Tầm nhìn Sản phẩm (Product Vision)
Xây dựng một nền tảng nghe nhạc trực tuyến hiện đại, kết nối nghệ sĩ và người nghe. Hệ thống cung cấp trải nghiệm âm nhạc liền mạch với khả năng quản lý thư viện cá nhân thông minh, tương tác cộng đồng sôi nổi và hệ thống gợi ý dựa trên xu hướng thực tế.

---

## 🏗️ Danh sách Epic

1.  **Identity & UX Core**: Hệ thống quản lý tài khoản và khung giao diện người dùng tối ưu.
2.  **Music Content Engine**: Quản lý ngân hàng bài hát, nghệ sĩ và các tính năng phát nhạc.
3.  **Library & Playlists**: Công cụ quản lý thư viện cá nhân và danh sách phát tùy chỉnh.
4.  **Social & Engagement**: Hệ thống tương tác (Like/Comment) và thông báo thời gian thực.

---

## 📋 Chi tiết Product Backlog

### 🔐 Epic 1: Danh tính & Giao diện Core (Identity & UX)
*Quản lý tài khoản và trải nghiệm giao diện người dùng.*

| ID | User Story | Priority | Trạng thái | Acceptance Criteria (AC) |
| :--- | :--- | :---: | :---: | :--- |
| **US01** | **Đăng ký tài khoản** | P0 | 📝 To Do | - Form: Email (Unique), Tên, Mật khẩu (6-32 ký tự), SĐT.<br>- Validation: Đúng định dạng email, mật khẩu đủ độ dài. |
| **US02** | **Đăng nhập hệ thống** | P0 | 📝 To Do | - Input: Email, Password.<br>- Tính năng: Xem lại mật khẩu (Show password). |
| **US03** | **Đăng nhập Social** | P1 | 📝 To Do | - Nút đăng nhập Google/Facebook tại trang Auth. |
| **US04** | **Cập nhật Profile** | P2 | 📝 To Do | - Form: Avatar, Tên hiển thị, Ngày sinh, Giới tính, SĐT.<br>- Khóa trường Username mặc định. |
| **US05** | **Thay đổi mật khẩu** | P1 | 📝 To Do | - Form: Mật khẩu cũ, mới, xác nhận.<br>- Flow: Đăng xuất sau khi đổi thành công. |
| **US07** | **Quản lý người dùng (Admin)** | P2 | 📝 To Do | - Bảng DS phân trang: Tên, Email, SĐT. |
| **US09** | **Trang chủ (Dashboard)** | P0 | 📝 To Do | - Hiển thị: Music Player (Sticky), Top Playlist, Bài hát mới, Bài hát xu hướng. |
| **US10** | **Header & Navigation** | P0 | 📝 To Do | - Thành phần: Logo, Search bar, Notification icon, User Menu. |

### 🎧 Epic 2: Quản lý Nội dung âm nhạc (Content Engine)
*Xử lý ngân hàng bài hát, ca sĩ và trình phát nhạc.*

| ID | User Story | Priority | Trạng thái | Acceptance Criteria (AC) |
| :--- | :--- | :---: | :---: | :--- |
| **US11** | **Tìm kiếm đa năng** | P0 | 📝 To Do | - Tìm gần đúng: Tên bài hát, Playlist, Ca sĩ.<br>- Phân trang kết quả tìm kiếm. |
| **US14** | **Trình phát nhạc (Player)** | P0 | 📝 To Do | - Sticky Player: Timeline, Play/Pause, Next/Prev, Shuffle, Repeat. |
| **US16** | **Music Trends (Home)** | P1 | 📝 To Do | - Slide bài hát nghe nhiều nhất.<br>- Slide bài hát mới nhất.<br>- Slide bài hát được yêu thích nhất. |
| **US21** | **Tải lên bài hát (User)** | P0 | 📝 To Do | - Form: Tên, Chọn ca sĩ, File MP3, Ảnh bìa, Nhãn (Tags). |
| **US23** | **Chi tiết bài hát** | P0 | 📝 To Do | - Hiển thị: Ảnh bìa, Lượt nghe, Lượt like, Mô tả, Player tích hợp. |
| **US25** | **Quản lý thư viện cá nhân** | P1 | 📝 To Do | - Xem danh sách bài hát đã tạo.<br>- Sửa/Xóa bài hát (Xác nhận trước khi xóa). |
| **US37** | **Quản lý Ca sĩ (Admin)** | P1 | 📝 To Do | - Thêm mới Ca sĩ: Tên, Ảnh đại diện.<br>- Xem DS ca sĩ theo AlphaB. |
| **US40** | **Khám phá theo Ca sĩ** | P1 | 📝 To Do | - Xem toàn bộ bài hát của 1 ca sĩ cụ thể.<br>- Tính năng "Phát tất cả" nhạc của ca sĩ đó. |
| **US57** | **Hiển thị lời bài hát (Lyrics)** | P1 | 📝 To Do | - Đồng bộ lời nhạc theo thời gian thực (LRC format).<br>- Cho phép đóng/mở khung lời nhạc khi đang phát. |
| **US59** | **Hệ thống Album** | P2 | 📝 To Do | - Admin/Artist tạo Album (nhóm bài hát).<br>- Hiển thị Year of Release và Type (Single/EP/Album). |

### 💿 Epic 3: Danh sách phát (Playlist Management)
*Quản lý và tổ chức các bộ sưu tập nhạc.*

| ID | User Story | Priority | Trạng thái | Acceptance Criteria (AC) |
| :--- | :--- | :---: | :---: | :--- |
| **US29** | **Tạo Playlist mới** | P1 | 📝 To Do | - Tên Playlist, Ảnh bìa.<br>- Cho phép tìm và thêm nhanh bài hát khi tạo. |
| **US58** | **Quản lý Hàng chờ (Queue)** | P1 | 📝 To Do | - Hiển thị danh sách "Phát tiếp theo".<br>- Cho phép kéo thả để đổi thứ tự hoặc xóa khỏi hàng chờ. |
| **US30** | **Xem chi tiết Playlist** | P1 | 📝 To Do | - Hiển thị danh sách bài hát bên trong.<br>- Hiển thị tổng lượt nghe/like của playlist. |
| **US31** | **Chỉnh sửa Playlist** | P1 | 📝 To Do | - Thêm/Xóa bài hát trong playlist.<br>- Thay đổi thứ tự bài hát (nếu có). |
| **US32** | **Playlist Library** | P1 | 📝 To Do | - Danh sách các playlist cá nhân đã tạo (phân trang). |
| **US35** | **Phát Playlist** | P0 | 📝 To Do | - Nút "Play All" để nạp toàn bộ bài hát vào trình phát. |

### ❤️ Epic 4: Tương tác & Thông báo (Social)
*Tăng cường gắn kết người dùng.*

| ID | User Story | Priority | Trạng thái | Acceptance Criteria (AC) |
| :--- | :--- | :---: | :---: | :--- |
| **US43** | **Bình luận (Feedback)** | P2 | 📝 To Do | - Gửi bình luận dưới Bài hát/Playlist.<br>- Xem DS bình luận (Mới nhất lên đầu). |
| **US47** | **Quản lý bình luận** | P2 | 📝 To Do | - User có quyền xóa bình luận của mình hoặc trên nội dung do mình tạo. |
| **US60** | **Báo cáo vi phạm (Report)** | P2 | 📝 To Do | - User có thể report bài hát/bình luận.<br>- Admin có dashboard để duyệt và xử lý các report này. |
| **US49** | **Hệ thống Like (Yêu thích)** | P1 | 📝 To Do | - Like/Unlike bài hát và playlist.<br>- Cập nhật số lượt like real-time. |
| **US53** | **Trung tâm thông báo** | P2 | 📝 To Do | - Thông báo tại Quả chuông khi có Like/Comment mới trên nội dung của user. |

---
*Cập nhật lần cuối: 2026-05-02*
*Bởi: Senior Product Owner Agent*
