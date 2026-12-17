[![TAH · English Learning App · Mobile learning](https://raw.githubusercontent.com/trananhhai2006/trananhhai2006/main/assets/banners/English_App_Backend-v3.svg)](https://github.com/trananhhai2006)

## English Learning App · Application prototype

Practice vocabulary and pronunciation on mobile. **Six interface captures in the project guide.**

### Problem and objective

Let learners look up unfamiliar words during practice and return to them for review.

| Project overview | Implementation |
| --- | --- |
| Dataset and inputs | Learner profiles, saved vocabulary and quiz content. No benchmark corpus is specified. |
| Method and architecture | Flutter practice screens → Flask REST routes → storage and AI dictionary services. |
| Technology stack | Flutter · Flask · SQLAlchemy |
| Repository structure | [Be](Be) · [english1/lib](english1/lib) |

### Installation and usage

Install `Be/requirements.txt` with pip and configure the backend. With the service available, run `flutter pub get` then `flutter run` inside `english1/`.

### Experimental results, limitations and next steps

The screenshots document interface behavior. Retention gains have not been measured. Compare delayed recall across practice sessions.

**Author and project context** · [Tran Anh Hai](https://github.com/trananhhai2006) · Mobile learning. See the original Vietnamese documentation below for scope and credits.

---

# 🎓 English Learning App — Hệ Sinh Thái Học Tiếng Anh Thông Minh

| Tổng quan | English Learning App |
| --- | --- |
| Kiến trúc | Ứng dụng Flutter gọi API trong `Be/` để tra từ và cá nhân hóa bài học. |
| Kết quả thực nghiệm | Sáu ảnh bên dưới minh họa giao diện. README chưa báo cáo mức cải thiện khả năng ghi nhớ. |
| Bắt đầu | Trong `english1/`, chạy `flutter pub get` rồi `flutter run` trên thiết bị đã kết nối. Các tính năng trực tuyến cần backend hoạt động. |

Ứng dụng English Learning không chỉ là một công cụ học tập mà là một lộ trình cá nhân hóa được thiết kế để giúp người dùng làm chủ tiếng Anh từ con số 0. Dự án kết hợp sức mạnh của di động (Flutter) và trí tuệ nhân tạo ở phía server để tối ưu hóa khả năng ghi nhớ.

## 📂 Cấu trúc dự án chi tiết
Dự án được tổ chức theo mô hình Monorepo để dễ dàng quản lý cả hai phía của hệ thống:

📁 Be (Backend): * Chịu trách nhiệm xử lý logic nghiệp vụ, quản lý cơ sở dữ liệu người dùng.

Cung cấp các API RESTful cho ứng dụng di động.

Tích hợp các module xử lý ngôn ngữ tự nhiên (NLP) và AI Dictionary.

📁 english1 (Frontend - Flutter):

Xây dựng giao diện đa nền tảng (Android/iOS).

Quản lý trạng thái ứng dụng, xử lý mượt mà các tương tác người dùng.

Tích hợp hệ thống nhận diện giọng nói chuẩn AI.

## ✨ Các tính năng trọng tâm
1. 🧠 Phương pháp học cá nhân hóa
Hệ thống thông minh: Ứng dụng tự động cung cấp lộ trình dựa trên trình độ hiện tại của bạn.

Tương tác sinh động: Thay vì học vẹt, người dùng ghi nhớ từ vựng thông qua các bài tập trực quan.

2. 🎤 Hệ sinh thái 4 kỹ năng (Integrated Skills)
Nghe & Nói: Cải thiện phản xạ với công nghệ AI Voice Recognition, giúp nhận diện lỗi phát âm và chỉnh sửa như giáo viên bản xứ.

Đọc & Viết: Hệ thống bài đọc phong phú đi kèm công cụ kiểm tra ngữ pháp.

3. 📖 AI Dictionary & Search
Tra cứu từ vựng ngay lập tức khi đang làm bài.

Tự động lưu từ khó vào danh sách "Yêu thích" để ôn tập sau.

4. 🎯 Quiz Challenge & Gamification
Chủ đề đa dạng: Từ đời sống (Animals, Travel) đến chuyên ngành (Business).

Phân cấp độ: Beginner, Intermediate, Advanced để phù hợp với mọi đối tượng.

Cạnh tranh: Hệ thống điểm XP và Streak hàng ngày giúp duy trì động lực học tập liên tục.

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/ec80edff-c395-4883-85e7-64c337fd7d2a" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/3d0c5503-1590-4ce6-ae0a-7f6f89aab36e" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/7350cd26-71e3-487a-86e7-593c0f8d3242" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/8cce0a72-4760-4af5-8e28-8bbab8bacdea" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/0ce190c4-4d95-46a2-bfe2-dd5af98f5119" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/655da66c-06ab-4660-9a1c-43b8d184e7e9" />
