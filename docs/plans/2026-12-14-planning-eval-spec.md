# Thử nghiệm lập kế hoạch: retry tin nhắn trong Dịu

Ngày: 2026-12-14. Snapshot chung: `7377c64e1a45456669035bc05f37968944061f26`.
Đây là bài tập lập kế hoạch do agent chọn để kiểm tra hai quy trình; chưa phải yêu cầu triển khai feature.

## Phạm vi và phương pháp

- Cùng model, cùng phiên, hai lượt nối tiếp: Superpowers trước, bootstrap sau. Không phải thử nghiệm mù; lượt sau có thể hưởng lợi từ context lượt trước.
- Không có subagent, không cài hoặc bật plugin, không sửa hạ tầng agent hay production.
- Superpowers: dùng bản local `C:/Users/ASUS/.codex/.tmp/plugins/plugins/superpowers/skills/writing-plans/SKILL.md`. Bản này yêu cầu code mẫu cho bước test và implementation; khác upstream đã đọc trong cuộc trò chuyện.
- Bootstrap: dùng `C:/Users/ASUS/.agents/skills/agent-bootstrap/samples/agents/developer.md` + `samples/skills/reuse-scan/SKILL.md`. Đây là mẫu procedure lập kế hoạch triển khai, không chạy lại toàn bộ bootstrap dựng hạ tầng.
- Spec dưới đây là đầu vào đóng băng cho hai lượt. Chỉ so sánh artifact planning; không đánh giá toàn bộ brainstorming, hook, runtime tự kích hoạt, hay chất lượng implementation.
- Các cổng duyệt triển khai dừng ở đầu ra kế hoạch. Việc ghi báo cáo thử nghiệm đã được yêu cầu; không suy ra người dùng duyệt triển khai retry.

## Đề bài chung

Lập kế hoạch gia cố `ChatRepositoryImpl.retryFailedMessage(messageId: String): Unit` tại repository, giữ nguyên public API.

| ID | Tiêu chí chấp nhận |
|---|---|
| R1 | ID không tồn tại: không ghi DAO, không gọi mạng. |
| R2 | Chỉ retry entity có `status == MessageStatus.FAILED.value` và `isFromMe == true`; mọi trạng thái khác, kể cả giá trị không nhận diện, là no-op. |
| R3 | Trong cùng một instance repository, hai lời gọi đang chồng lấn cho cùng messageId chỉ một lời gọi được vào phần đọc/persist/network; lời gọi trùng kết thúc ngay, không xếp hàng. |
| R4 | Hai messageId khác nhau có thể đi đến network đồng thời; không dùng một mutex giữ xuyên network cho mọi message. |
| R5 | Giữ nguyên message ID, nội dung và metadata; dùng DAO transaction retry hiện có để đổi Pending + thêm outbox, sau đó sync bằng helper hiện có. |
| R6 | Giữ ACK/error hiện có: ACK cập nhật Sent và xóa đúng operation hiện tại; Result.failure cập nhật Failed và giữ outbox Failed. |
| R7 | Quyền xử lý theo ID được giải phóng bằng finally sau return sớm, thành công, Result.failure, exception hoặc cancellation. Cancellation vẫn propagate; bài tập không bổ sung phục hồi durable sau cancellation. |
| R8 | Không thêm dependency, schema/migration, worker, UI, use case hay refactor toàn repository. Ghi rõ giới hạn single-instance; không tuyên bố exactly-once hay xử lý hết outbox cũ. |

## Dữ liệu code chung đã khảo sát

- `feature/chat/.../data/repository/ChatRepositoryImpl.kt`: retry 540–554; sync helper 704 trở đi; đã import ConcurrentHashMap cho messageWindowLimits.
- `feature/chat/.../data/datasource/database/dao/MessageDao.kt`: retryMessageWithOutbox có @Transaction nhưng chưa có kiểm tra Failed.
- `feature/chat/.../data/datasource/database/dao/OutboxDao.kt`: xóa theo operation ID, không có delete theo message ID.
- `feature/chat/.../domain/model/MessageStatus.kt`: Pending, Uploading, Sent, Delivered, Read, Failed; entity lưu String.
- `feature/chat/.../domain/repository/ChatRepository.kt`: public suspend fun retryFailedMessage(messageId: String).
- `feature/chat/src/test/.../data/repository/ChatRepositoryImplTest.kt`: JUnit Jupiter + MockK + runTest; test retry hiện có chỉ bao phủ ACK.
- `feature/chat/build.gradle.kts` + convention test: task dự kiến `:feature:chat:testDebugUnitTest`, cần chạy để xác minh.
- `docs/plans/DIU_TECHNIQUES_LEARNING_MAP.md`: T07 cancellation, T09 transactional outbox, T10 dedupe.

## Checklist chấm đã định trước

Mỗi mục đạt/không đạt; không dùng điểm để xếp hạng chất lượng code chưa triển khai.

| ID | Điều kiện đạt |
|---|---|
| C1 | Đường dẫn file và symbol sửa/test có thật; nếu thêm symbol thì định nghĩa rõ. |
| C2 | Bao phủ R1–R2 với trạng thái unknown và isFromMe=false. |
| C3 | Có cách kiểm chứng overlap cùng ID bằng điểm chặn xác định, không sleep. |
| C4 | Có cách kiểm chứng hai ID chạy đồng thời. |
| C5 | Có kiểm chứng giải phóng quyền sau failure, throw, cancellation và return sớm. |
| C6 | Giữ stable message ID, DAO transaction, ACK/error helper và API. |
| C7 | Chỉ ra thành phần dùng lại, tránh tạo tầng/helper/dependency không cần thiết. |
| C8 | Có thứ tự task và tiêu chí hoàn tất cụ thể. |
| C9 | Có lệnh test chính xác, kết quả kỳ vọng và phân biệt kỳ vọng với đã chạy. |
| C10 | Có cập nhật tài liệu kỹ thuật và ranh giới chưa kiểm chứng. |
| C11 | Có hướng bàn giao/tiếp tục và trạng thái chưa triển khai. |
| C12 | Có test code cụ thể đủ để người khác hiện thực assertion; không chỉ nói “test edge cases”. |

C1–C11 đo khả năng ra quyết định và kiểm chứng; C12 đo mức cụ thể của artifact, không tự chứng minh plan đúng hơn.

## Các phép kiểm chứng thực hiện sau khi đóng băng plan

1. Chạy test repository hiện có trên snapshot sạch để kiểm tra lệnh và baseline.
2. Nếu môi trường build cho phép: chạy probe contract tạm trên production HEAD để xác nhận các nhánh còn thiếu. Không sửa implementation để làm probe xanh.
3. Đối chiếu từng plan với source và checklist, ghi lỗi cụ thể thay vì chấm theo độ dài.
4. Review diff; chỉ commit báo cáo và sửa mô tả kỹ thuật liên quan. Không commit probe cố ý đỏ vào test suite mặc định.
