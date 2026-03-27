# 📋 PHÂN TÍCH CHI TIẾT CHƯƠNG 2: PHÂN TÍCH YÊU CẦU

## Kết quả kiểm tra từng mục:

---

## ✅ Mục 2.1 - Khảo sát hiện trạng và Đặt vấn đề
**TRẠNG THÁI: ĐÚNG**

Nội dung phân tích nhu cầu và bài toán hợp lý, không có vấn đề kỹ thuật.

---

## ✅ Mục 2.2 - Phân tích các hệ thống tương tự
**TRẠNG THÁI: ĐÚNG**

So sánh OTT (Zalo, Messenger) vs Enterprise (Slack, Teams) vs Dự án - logic và hợp lý.

---

## 🔴 Mục 2.3.1 - Yêu cầu chức năng
**TRẠNG THÁI: CÓ SAI SÓT**

### Phân hệ Xác thực - **SAI**

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| Đăng ký yêu cầu: Username, Password, **Email**, Họ tên | RegisterRequest.java chỉ có: username, password, displayName | 🔴 **SAI - KHÔNG CÓ EMAIL** |
| "Email phải là duy nhất" | User.java không có field email | 🔴 **SAI** |

**Code thực tế (`RegisterRequest.java`):**
```java
public class RegisterRequest {
    private String username;
    private String password;
    private String displayName;
    // KHÔNG CÓ email!
}
```

---

### Phân hệ Người dùng & Bạn bè - **SAI 1 PHẦN**

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| Trạng thái: Online, Offline | ✅ User.Status enum: ONLINE, OFFLINE | Đúng |
| Chế độ "Bận/Busy" hoặc "Ẩn/Invisible" | ❌ KHÔNG CÓ - chỉ có ONLINE/OFFLINE | 🔴 **SAI** |
| Ẩn trạng thái online | ✅ showOnlineStatus (Boolean) | Đúng |
| Trạng thái bạn bè: PENDING, ACCEPT, DECLINE | ❌ Code dùng: PENDING, ACCEPTED, **REJECTED** | 🟡 **TÊN KHÁC** |

**Code thực tế (`User.java`):**
```java
public enum Status {
    ONLINE, OFFLINE  // KHÔNG có BUSY, INVISIBLE
}
```

---

### Phân hệ Chat - **THIẾU NHIỀU TÍNH NĂNG**

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| Public/Private Room | ✅ ChatRoom.isPrivate | Đúng |
| Room Invite | ✅ RoomInvite entity | Đúng |
| Text, Image, File | ✅ MessageType: TEXT, IMAGE, FILE | Đúng |
| Thu hồi tin nhắn | ✅ Message.recalled | Đúng |
| Unread Counter | ✅ MessageReadStatus | Đúng |
| Private Chat 1-1 | ✅ recipientId trong Message | Đúng |
| Desktop Notification | ✅ NotificationService.java | Đúng |
| **Emoji Reactions (👍❤️)** | ✅ MessageReaction entity | 🔴 **THIẾU TRONG BÁO CÁO** |
| **MessageType.STICKER** | ✅ Có trong code | 🔴 **THIẾU TRONG BÁO CÁO** |
| **Cấm thành viên (Ban)** | ✅ BannedMember entity | 🔴 **THIẾU TRONG BÁO CÁO** |
| **Phân quyền OWNER/ADMIN/MEMBER** | ✅ RoomMember.Role | 🔴 **THIẾU TRONG BÁO CÁO** |
| **Dark/Light Theme** | ✅ AtlantaFX PrimerLight/Dark | 🔴 **THIẾU TRONG BÁO CÁO** |
| **Heartbeat kiểm tra online** | ✅ User.lastHeartbeat | 🔴 **THIẾU TRONG BÁO CÁO** |

---

### Hệ thống thông báo - **SAI CHI TIẾT**

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| "Browser Notification API" | Đây là ứng dụng Desktop JavaFX, không phải Web Browser! | 🔴 **SAI** |

**📝 Sửa lại:** Thay "Browser Notification API" bằng "JavaFX Desktop Notification (thông qua ControlsFX hoặc custom implementation)"

---

## ✅ Mục 2.3.2 - Yêu cầu phi chức năng
**TRẠNG THÁI: ĐÚNG**

| Yêu cầu | Thực tế Code | Trạng thái |
|---------|--------------|------------|
| WebSocket thay HTTP Polling | ✅ spring-boot-starter-websocket | Đúng |
| JWT Authentication | ✅ JwtUtil.java, jjwt library | Đúng |
| BCrypt Password | ✅ PasswordEncoder trong AuthController | Đúng |
| SockJS fallback | ✅ `.withSockJS()` trong WebSocketConfig | Đúng |
| MySQL persistence | ✅ mysql-connector-j | Đúng |

---

# 📊 TỔNG KẾT CHƯƠNG 2

| Mục | Trạng thái | Chi tiết |
|-----|------------|----------|
| 2.1 Khảo sát | ✅ Đúng | - |
| 2.2 Phân tích hệ thống tương tự | ✅ Đúng | - |
| 2.3.1 Yêu cầu chức năng | 🔴 **SAI** | Email không có, BUSY/Invisible không có, thiếu 6+ tính năng |
| 2.3.2 Yêu cầu phi chức năng | ✅ Đúng | - |

---

# ✅ DANH SÁCH CẦN SỬA CHƯƠNG 2

## Sửa ngay (SAI so với code):

1. **2.3.1 Đăng ký tài khoản:**
   - ❌ XÓA: "Email" trong danh sách thông tin bắt buộc
   - ❌ XÓA: "Email phải là duy nhất trong hệ thống"
   - ✅ Chỉ giữ: Username, Password, DisplayName

2. **2.3.1 Trạng thái hoạt động:**
   - ❌ XÓA: "chế độ Bận/Busy hoặc Ẩn/Invisible"
   - ✅ Sửa thành: "Hệ thống chỉ có 2 trạng thái: ONLINE và OFFLINE. Người dùng có thể ẩn trạng thái online thông qua cài đặt Privacy"

3. **2.3.1 Kết bạn:**
   - ❌ Sửa: DECLINE → REJECTED (hoặc giữ DECLINE và note là tên khác)

4. **2.3.1 Thông báo Desktop:**
   - ❌ XÓA: "Browser Notification API"
   - ✅ Sửa thành: "Desktop Notification thông qua JavaFX"

## Bổ sung (THIẾU trong báo cáo):

5. **Thêm vào 2.3.1 - Các tính năng tương tác tin nhắn nâng cao:**
   - Emoji Reactions (👍❤️😂)
   - MessageType.STICKER

6. **Thêm mục mới - Quản lý phòng chat nâng cao:**
   - Cấm thành viên (Ban Member)
   - Phân quyền: OWNER, ADMIN, MEMBER

7. **Thêm mục mới - Giao diện người dùng:**
   - Chế độ Dark/Light theme
   - Emoji Picker

8. **Thêm vào 2.3.2 - Yêu cầu phi chức năng:**
   - Heartbeat mechanism để kiểm tra trạng thái online (12s interval)
