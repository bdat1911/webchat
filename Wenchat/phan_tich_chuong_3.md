# 📋 PHÂN TÍCH CHI TIẾT CHƯƠNG 3: THIẾT KẾ HỆ THỐNG

## Kết quả kiểm tra từng mục:

---

## ✅ Mục 3.1 - Sơ đồ Use Case
**TRẠNG THÁI: ĐÚNG**

Các Actor và Use Case cơ bản chính xác. Có thể bổ sung thêm:
- [ ] Use case: Emoji Reactions
- [ ] Use case: Ban Member
- [ ] Actor: Room Admin (phân biệt với Owner và Member)

---

## 🔴 Mục 3.2 - Kiến trúc Tổng quan
**TRẠNG THÁI: SAI 1 PHẦN**

### Vấn đề 1: WebSocket Endpoint

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| "Điểm kết nối **duy nhất** cho tất cả: `/ws`" | Có **4 endpoints** | 🔴 **SAI** |

**Code thực tế (`WebSocketConfig.java`):**
```java
registry.addEndpoint("/ws").withSockJS();           // STOMP + SockJS
registry.addEndpoint("/ws-native");                  // Native WebSocket
registry.addEndpoint("/ws-chat").withSockJS();       // Public endpoint
registry.addHandler(terminalHandler, "/terminal-ws"); // Terminal handler
```

### Vấn đề 2: Khối Client

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| "Web Client sử dụng SockJS, STOMP.js" | ❌ Không có Web Client trong dự án! | 🔴 **SAI** |
| "Java CLI Client (Console)" | ✅ Có thư mục `demo/` | Đúng |

**📝 Thực tế:** Dự án chỉ có **JavaFX Desktop Client**, KHÔNG có Web Client.

### Vấn đề 3: Destinations

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| `/topic/room.{id}` | `/topic/room/{id}` (dùng `/` không phải `.`) | 🟡 Format khác |
| `/user/queue/notifications` | ✅ Đúng | OK |
| - | `/topic/user-status` (broadcast status) | **THIẾU** |
| - | `/topic/reactions/room/{id}` | **THIẾU** |
| - | `/topic/recall/room/{id}` | **THIẾU** |

---

## ✅ Mục 3.3 - Luồng hoạt động (Activity Diagram)
**TRẠNG THÁI: ĐÚNG nhưng THIẾU**

Các luồng được mô tả đúng:
- ✅ Luồng xác thực JWT
- ✅ Luồng gửi tin nhắn
- ✅ Luồng upload file

**THIẾU các luồng:**
- [ ] Luồng Thu hồi tin nhắn (Recall)
- [ ] Luồng Emoji Reactions
- [ ] Luồng Heartbeat (kiểm tra online status)
- [ ] Luồng Private Typing Indicator

---

## 🔴 Mục 3.4 - Thiết kế Backend
**TRẠNG THÁI: THIẾU NHIỀU**

### So sánh Controller

| Controller trong Báo cáo | Controller thực tế | Trạng thái |
|--------------------------|-------------------|------------|
| AuthController | ✅ AuthController.java (7,256 bytes) | OK |
| ChatController | ✅ ChatRestController.java (5,941 bytes) | OK |
| RoomController | ✅ ChatRoomController.java (25,953 bytes) | OK |
| - | ❌ **MessageController.java (38,600 bytes)** | **THIẾU** |
| - | ❌ **AvatarController.java (2,790 bytes)** | **THIẾU** |
| - | ❌ **FriendshipController.java (7,046 bytes)** | **THIẾU** |
| - | ❌ **RoomInviteController.java (5,635 bytes)** | **THIẾU** |
| - | ❌ **UserController.java (11,526 bytes)** | **THIẾU** |
| - | ❌ **NotificationRestController.java (2,962 bytes)** | **THIẾU** |
| - | ❌ **DebugController.java (2,812 bytes)** | **THIẾU** |

**Tổng cộng:** Báo cáo đề cập 3 Controller, thực tế có **10 Controller**!

### So sánh Service

| Service trong Báo cáo | Service thực tế | Trạng thái |
|-----------------------|-----------------|------------|
| ChatService | ✅ Có | OK |
| UserService | ✅ Có | OK |
| AuthenticationService | ✅ UserDetailsServiceImpl | OK |
| - | ❌ **MessageService.java** | **THIẾU** |
| - | ❌ **MessageReactionService.java** | **THIẾU** |
| - | ❌ **MessageReadStatusService.java** | **THIẾU** |
| - | ❌ **FriendshipService.java** | **THIẾU** |
| - | ❌ **RoomInviteService.java** | **THIẾU** |
| - | ❌ **RoomMemberService.java** | **THIẾU** |
| - | ❌ **NotificationService.java** | **THIẾU** |
| - | ❌ **UserStatusScheduler.java** | **THIẾU** |

**Tổng cộng:** Báo cáo đề cập 3 Service, thực tế có **11 Service**!

---

## 🔴 Mục 3.5 - Thiết kế Client
**TRẠNG THÁI: SAI NGHIÊM TRỌNG**

### Vấn đề: Mô tả sai loại Client

| Nội dung Báo cáo | Thực tế Code | Trạng thái |
|------------------|--------------|------------|
| "**Web Client** sử dụng SockJS, STOMP.js" | Không có Web Client! | 🔴 **SAI** |
| "Java CLI Client (Console)" trong `demo/` | `demo/` là **JavaFX Desktop App**, không phải CLI! | 🔴 **SAI** |

**Thực tế:**
- Thư mục `demo/` chứa **JavaFX Desktop Application** (ChatClientFXApp.java - 1816 dòng)
- KHÔNG có Web Client (HTML/JS)
- KHÔNG có Java CLI Client (Console)

**📝 CẦN VIẾT LẠI TOÀN BỘ MỤC 3.5:**
- Mô tả đúng là JavaFX Desktop Client
- Sử dụng AtlantaFX, FontAwesome, ControlsFX
- Các Dialog: Sidebar, ContentArea, SettingsDialog, ProfileDialog, FriendsManagementDialog, RoomManagementDialog...

---

## 🔴 Mục 3.6 - Tổ chức Dữ liệu (Entity)
**TRẠNG THÁI: SAI RẤT NHIỀU**

### Entity User - SAI

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| email (String Unique) | ❌ KHÔNG CÓ | 🔴 **SAI** |
| is_online (Boolean) | status (Enum ONLINE/OFFLINE) | 🔴 **SAI** |
| - | avatarUrl | **THIẾU** |
| - | showOnlineStatus | **THIẾU** |
| - | lastHeartbeat | **THIẾU** |
| - | lastActivity | **THIẾU** |
| - | createdAt | **THIẾU** |

### Entity Room (ChatRoom) - SAI

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| type (Enum GROUP/PRIVATE) | isPrivate (Boolean) | 🔴 **SAI** |
| - | description | **THIẾU** |
| - | avatarUrl | **THIẾU** |
| - | maxMembers | **THIẾU** |

### Entity Message - SAI

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| message_type (TEXT, IMAGE, **SYSTEM**) | TEXT, IMAGE, **FILE, STICKER** | 🔴 **SAI** |
| - | recipientId | **THIẾU** |
| - | fileName | **THIẾU** |
| - | recalled, recalledByUserId... | **THIẾU** |
| - | deleted | **THIẾU** |

### Entity Friendship - SAI

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| user_a_id, user_b_id | user, friend (ManyToOne) | 🟡 **TÊN KHÁC** |
| status: BLOCKED | status: **REJECTED** | 🔴 **SAI** |
| action_user_id | ❌ KHÔNG CÓ | 🔴 **SAI** |

### Entity RoomMember - SAI

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| is_admin (Boolean) | role (Enum OWNER/ADMIN/MEMBER) | 🔴 **SAI** |
| - | id (Primary Key) | **THIẾU** |
| - | lastReadMessageId | **THIẾU** |

### 5 ENTITY THIẾU HOÀN TOÀN:

1. **RoomInvite** - Quản lý lời mời vào phòng
2. **Notification** - Hệ thống thông báo
3. **MessageReaction** - Emoji reactions (👍❤️😂)
4. **MessageReadStatus** - Trạng thái đã đọc
5. **BannedMember** - Cấm thành viên

---

## ✅ Mục 3.7 - Mô tả Giao diện
**TRẠNG THÁI: ĐÚNG nhưng THIẾU**

Các giao diện được mô tả đúng:
- ✅ Đăng nhập/Đăng ký
- ✅ Giao diện chính (Sidebar + Chat)
- ✅ Quản lý bạn bè
- ✅ Quản lý phòng
- ✅ Settings

**THIẾU mô tả:**
- [ ] Emoji Picker trong input
- [ ] Hover Reactions trên tin nhắn
- [ ] Context menu thu hồi tin nhắn
- [ ] Unread badge trên friend/room
- [ ] File download button
- [ ] Loading overlay

---

# 📊 TỔNG KẾT CHƯƠNG 3

| Mục | Trạng thái | Lỗi chính |
|-----|------------|-----------|
| 3.1 Use Case | ✅ Đúng | Có thể bổ sung |
| 3.2 Kiến trúc | 🔴 **SAI** | 4 endpoints không phải 1, Web Client không tồn tại |
| 3.3 Luồng hoạt động | 🟡 Thiếu | Thiếu 4 luồng |
| 3.4 Backend | 🔴 **SAI** | Thiếu 7 Controller, 8 Service |
| 3.5 Client | 🔴 **SAI** | Viết về Web Client nhưng thực tế là JavaFX Desktop |
| 3.6 Entity | 🔴 **SAI** | 7 field sai, 15+ field thiếu, 5 Entity thiếu |
| 3.7 Giao diện | 🟡 Thiếu | Thiếu 6 tính năng UI |

---

# ✅ DANH SÁCH CẦN SỬA CHƯƠNG 3

## Ưu tiên CAO (SAI nghiêm trọng):

1. **3.2 - WebSocket Endpoints:**
   - Sửa từ "1 endpoint /ws" thành "4 endpoints: /ws, /ws-native, /ws-chat, /terminal-ws"

2. **3.5 - Client Design:**
   - XÓA toàn bộ phần "Web Client"
   - XÓA phần "Java CLI Client"
   - VIẾT LẠI: "JavaFX Desktop Client" với AtlantaFX, FontAwesome...

3. **3.6 - Entity:**
   - Sửa tất cả các field sai
   - Thêm 5 Entity mới

## Ưu tiên TRUNG BÌNH (Thiếu):

4. **3.4 - Backend:**
   - Thêm 7 Controller còn thiếu
   - Thêm 8 Service còn thiếu

5. **3.3 - Activity Diagram:**
   - Thêm luồng Recall, Reactions, Heartbeat

6. **3.7 - Giao diện:**
   - Thêm mô tả Emoji Picker, Reactions UI, Context menu...
