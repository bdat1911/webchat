# 📋 PHÂN TÍCH TOÀN DIỆN SAI SÓT TRONG BÁO CÁO ĐỒ ÁN

## So Sánh Báo Cáo vs Code Thực Tế

---

# 🔴 CHƯƠNG 1: CƠ SỞ LÝ THUYẾT

## 1.1 Công nghệ thiếu trong báo cáo

| Công nghệ | Trong Báo cáo | Thực tế Code | Ghi chú |
|-----------|---------------|--------------|---------|
| JavaFX | ✅ Có đề cập | ✅ Sử dụng | OK |
| Spring Boot | ✅ Có đề cập | ✅ Sử dụng | OK |
| WebSocket/STOMP | ✅ Có đề cập | ✅ Sử dụng | OK |
| MySQL | ✅ Có đề cập | ✅ Sử dụng | OK |
| **AtlantaFX** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Sử dụng (themes: PrimerLight, PrimerDark) | **THIẾU** |
| **FontAwesome Glyphs** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Sử dụng (icons) | **THIẾU** |
| **Lombok** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Sử dụng (@Data, @Builder, @Getter) | **THIẾU** |
| **SockJS** | ❌ **KHÔNG ĐỀ CẬP chi tiết** | ✅ Sử dụng (fallback WebSocket) | **THIẾU** |

**📝 Cần bổ sung mục:** "1.7. Giới thiệu thư viện AtlantaFX" và "1.8. Các thư viện hỗ trợ khác (Lombok, FontAwesome)"

---

# 🔴 CHƯƠNG 2: PHÂN TÍCH YÊU CẦU

## 2.1 Yêu cầu chức năng thiếu trong báo cáo

### Báo cáo ghi nhận vs Code thực tế:

| Chức năng | Báo cáo | Code | Trạng thái |
|-----------|---------|------|------------|
| Đăng ký/Đăng nhập | ✅ Có | ✅ Có | OK |
| Quản lý phòng chat | ✅ Có | ✅ Có | OK |
| Gửi/nhận tin nhắn | ✅ Có | ✅ Có | OK |
| Typing Indicator | ✅ Có | ✅ Có | OK |
| Thông báo tin nhắn mới | ✅ Có | ✅ Có | OK |
| Private Chat 1-1 | ✅ Có | ✅ Có | OK |
| Thu hồi tin nhắn | ✅ Có | ✅ Có | OK |
| Quản lý bạn bè | ✅ Có | ✅ Có | OK |
| **Emoji Reactions (👍❤️😂)** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có đầy đủ | **THIẾU** |
| **Đánh dấu tin nhắn đã đọc** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (ReadStatus) | **THIẾU** |
| **Cấm thành viên (Ban Member)** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (BannedMember) | **THIẾU** |
| **Heartbeat để kiểm tra Online** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (30s heartbeat) | **THIẾU** |
| **Ẩn trạng thái Online** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (showOnlineStatus) | **THIẾU** |
| **Dark/Light Theme** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (AtlantaFX themes) | **THIẾU** |
| **Emoji Picker** | ❌ **KHÔNG ĐỀ CẬP** | ✅ Có (popup) | **THIẾU** |
| **Lời mời vào phòng (Room Invite)** | ❌ **KHÔNG ĐỀ CẬP chi tiết** | ✅ Có RoomInvite entity + UI | **THIẾU** |

**📝 Cần bổ sung vào mục 2.3.1 Yêu cầu chức năng**

---

# 🔴 CHƯƠNG 3: THIẾT KẾ HỆ THỐNG

## 3.1 Sơ đồ Use Case - Thiếu Actor

| Actor trong Báo cáo | Actor thực tế | Ghi chú |
|---------------------|---------------|---------|
| Guest | ✅ Có | OK |
| User | ✅ Có | OK |
| Notification Service | ✅ Có | OK |
| **Room Owner/Admin** | ❌ THIẾU | Có phân quyền OWNER/ADMIN/MEMBER |

---

## 3.2 Kiến trúc - Sai về WebSocket Endpoints

### Báo cáo ghi:
> Điểm kết nối duy nhất cho tất cả các giao tiếp Real-time: `/ws`

### Code thực tế (WebSocketConfig.java):
```java
// 3 endpoints, KHÔNG PHẢI 1!
registry.addEndpoint("/ws")          // STOMP với SockJS
registry.addEndpoint("/ws-native")   // WebSocket native (không SockJS)
registry.addEndpoint("/ws-chat")     // Public endpoint (không auth)
registry.addHandler("/terminal-ws")  // Terminal WebSocket handler
```

**📝 Cần sửa: Có 4 endpoint, không phải 1**

---

## 3.3 Luồng hoạt động - Thiếu nhiều luồng

| Luồng trong Báo cáo | Thực tế Code | Trạng thái |
|---------------------|--------------|------------|
| Xác thực JWT | ✅ Có | OK |
| Gửi tin nhắn Room | ✅ Có | OK |
| Upload File | ✅ Có | OK |
| **Thu hồi tin nhắn** | ❌ THIẾU diagram | Có code: `handleRecallMessage`, `handlePrivateMessageRecall` |
| **Emoji Reaction** | ❌ THIẾU diagram | Có code: `addReaction`, `removeReaction`, `getReactions` |
| **Private Typing** | ❌ THIẾU diagram | Có code: `handlePrivateTypingIndicator` |
| **Heartbeat** | ❌ THIẾU diagram | Có code: `handleHeartbeat` (30s interval) |
| **User Status Broadcast** | ❌ THIẾU diagram | Có code: broadcast `/topic/user-status` |

---

## 3.4 Module Backend - Thiếu nhiều Controller/Service

### Báo cáo đề cập vs Code thực tế:

| Controller | Báo cáo | Code | Ghi chú |
|------------|---------|------|---------|
| AuthController | ✅ Có | ✅ 134 dòng | OK |
| ChatController | ✅ Có | ✅ 847 dòng (ChatMessageController) | OK |
| RoomController | ✅ Có | ✅ 25953 bytes | OK |
| **MessageController** | ❌ THIẾU | ✅ 820 dòng, 27 hàm | **THIẾU** |
| **AvatarController** | ❌ THIẾU | ✅ 2790 bytes | **THIẾU** |
| **DebugController** | ❌ THIẾU | ✅ 2812 bytes | **THIẾU** |
| **NotificationRestController** | ❌ THIẾU | ✅ 2962 bytes | **THIẾU** |

### Thiếu mô tả các WebSocket Handler:
- `WebSocketEventListener.java` - Xử lý connect/disconnect events
- `TerminalWebSocketHandler.java` - CLI terminal handler
- 17 file WebSocket/DTO trong thư mục `websocket/`

---

## 3.5 Module Client - Thiếu mô tả chi tiết

### Báo cáo thiếu mô tả các Dialog:

| Dialog | Trong Báo cáo | Lines of Code | Ghi chú |
|--------|---------------|---------------|---------|
| Sidebar | ❌ Sơ sài | 1480 dòng | Có 69 method |
| ContentArea | ❌ Sơ sài | 1827 dòng | Có 46 method |
| **SettingsDialog** | ❌ THIẾU | 22917 bytes | Dark/Light theme, notification settings |
| **ProfileDialog** | ❌ THIẾU | 8925 bytes | User profile management |
| **FriendsManagementDialog** | ❌ THIẾU | 32396 bytes | Full friend management |
| **RoomManagementDialog** | ❌ THIẾU | 51966 bytes | Room CRUD, invites, bans |
| **RoomInviteDialog** | ❌ THIẾU | 12448 bytes | Room invitations |
| **MessageHistoryDialog** | ❌ THIẾU | 8342 bytes | Message history |
| **PrivateChatDialog** | ❌ THIẾU | 30108 bytes | Private chat UI |

---

## 3.6 Tổ Chức Dữ liệu (Entity) - SAI NHIỀU

### Entity User

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| email | ❌ KHÔNG CÓ | **SAI** |
| is_online (Boolean) | status (Enum ONLINE/OFFLINE) | **SAI** |
| - | avatarUrl, showOnlineStatus, lastHeartbeat, lastActivity, createdAt | **THIẾU** |

### Entity ChatRoom

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| type (Enum GROUP/PRIVATE) | isPrivate (Boolean) | **SAI** |
| - | description, avatarUrl, maxMembers | **THIẾU** |

### Entity Message

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| message_type (TEXT/IMAGE/SYSTEM) | messageType (TEXT/IMAGE/FILE/STICKER) | **SAI** |
| - | recipientId, fileName, deleted, recalled, recalledBy... | **THIẾU** |

### Entity Friendship

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| user_a_id, user_b_id | user, friend (ManyToOne) | **TÊN KHÁC** |
| status: BLOCKED | status: REJECTED | **SAI** |
| action_user_id | ❌ KHÔNG CÓ | **SAI** |

### Entity RoomMember

| Field Báo cáo | Field Code | Trạng thái |
|---------------|------------|------------|
| is_admin (Boolean) | role (Enum OWNER/ADMIN/MEMBER) | **SAI** |
| - | id (PK), lastReadMessageId | **THIẾU** |

### 5 Entity THIẾU HOÀN TOÀN trong báo cáo:

1. **RoomInvite** - room, inviter, invitee, type (INVITE/REQUEST), status
2. **Notification** - user, fromUser, type (MESSAGE/INVITE/FRIEND_REQUEST), content, link, isRead
3. **MessageReaction** - message, user, emoji (👍❤️😂)
4. **MessageReadStatus** - message, user, isRead, readAt
5. **BannedMember** - room, user, bannedBy, reason, bannedAt

---

## 3.7 Mô tả Giao diện - Thiếu nhiều tính năng

| Tính năng UI | Báo cáo | Code | Ghi chú |
|--------------|---------|------|---------|
| Login/Register | ✅ Có | ✅ Có | OK |
| Sidebar tabs | ✅ Có | ✅ Có | OK |
| Chat area | ✅ Có | ✅ Có | OK |
| **Emoji Picker trong input** | ❌ THIẾU | ✅ Có (showEmojiPicker) | **THIẾU** |
| **Message Reactions UI** | ❌ THIẾU | ✅ Có (hover reactions) | **THIẾU** |
| **Recall message context menu** | ❌ THIẾU | ✅ Có | **THIẾU** |
| **File download button** | ❌ THIẾU | ✅ Có (downloadFile) | **THIẾU** |
| **Loading overlay** | ❌ THIẾU | ✅ Có (createLoadingOverlay) | **THIẾU** |
| **Toast notifications** | ❌ THIẾU | ✅ Có (NotificationService) | **THIẾU** |

---

# 🟡 PHẦN PHÂN CHIA CÔNG VIỆC

**⚠️ TRỐNG HOÀN TOÀN - Cần điền thông tin:**

| Thành viên | Công việc |
|------------|-----------|
| Trần Văn Khải (Nhóm trưởng) | ??? |
| Bùi Văn Đạt | ??? |
| Đinh Văn Nhân Đức | ??? |
| Triệu Xuân Huy | ??? |

---

# 📊 TỔNG KẾT SAI SÓT

| Chương | Số lỗi SAI | Số mục THIẾU |
|--------|------------|--------------|
| Chương 1 - Lý thuyết | 0 | 4 công nghệ |
| Chương 2 - Phân tích | 0 | 8+ chức năng |
| Chương 3.2 - Kiến trúc | 1 (số endpoint) | - |
| Chương 3.3 - Luồng hoạt động | 0 | 5 luồng |
| Chương 3.4 - Backend | 0 | 4 Controller |
| Chương 3.5 - Client | 0 | 7 Dialog |
| Chương 3.6 - Entity | 7 field sai | 15+ field, 5 Entity |
| Chương 3.7 - Giao diện | 0 | 6 tính năng |
| Phân công công việc | - | **TRỐNG** |

---

# ✅ DANH SÁCH HÀNH ĐỘNG CẦN LÀM

## Ưu tiên cao (SAI so với code):
1. [ ] **Sửa Entity User** - bỏ email, đổi is_online → status enum
2. [ ] **Sửa Entity ChatRoom** - đổi type enum → isPrivate boolean
3. [ ] **Sửa Entity Message** - đổi message_type enum (bỏ SYSTEM, thêm FILE/STICKER)
4. [ ] **Sửa Entity Friendship** - đổi tên field, đổi BLOCKED → REJECTED, bỏ action_user_id
5. [ ] **Sửa Entity RoomMember** - đổi is_admin → role enum
6. [ ] **Sửa WebSocket Endpoint** - có 4 endpoint, không phải 1

## Ưu tiên trung bình (THIẾU trong báo cáo):
7. [ ] Thêm 5 Entity mới: RoomInvite, Notification, MessageReaction, MessageReadStatus, BannedMember
8. [ ] Thêm mục 1.7 về AtlantaFX, Lombok, FontAwesome
9. [ ] Cập nhật mục 2.3.1 với các chức năng mới (Reactions, Read Status, Ban, Theme...)
10. [ ] Thêm Activity Diagram cho: Recall, Reactions, Heartbeat
11. [ ] Mô tả các Dialog client mới

## Bắt buộc:
12. [ ] **ĐIỀN PHẦN PHÂN CHIA CÔNG VIỆC**
