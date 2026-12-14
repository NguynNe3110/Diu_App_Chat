# current-task — thử nghiệm kế hoạch theo agent-bootstrap

> Bản ghi mô phỏng current-task của một bài tập planning. Lưu trong docs/plans để review cùng thí nghiệm; không thay current-task của công việc người dùng đang làm.

## Định danh và trạng thái

- Mã: PLAN-EVAL-RETRY.
- Tầng: data của `:feature:chat`; không routing sang tầng UI/domain.
- Snapshot: `7377c64e1a45456669035bc05f37968944061f26`.
- Trạng thái: kế hoạch đề xuất, chưa được duyệt triển khai, chưa code.
- Nguồn procedure: local `agent-bootstrap/samples/agents/developer.md` bước 1–2a–2; kèm reuse-scan. Không chạy universal bootstrap để sinh lại hạ tầng.
- Đầu vào: [spec R1–R8 và checklist C1–C12](2026-12-14-planning-eval-spec.md).
- Playbook TDD của repo: chưa phát hiện cấu hình bật/tắt đã xác nhận trong phạm vi đọc. Áp dụng đường mặc định của procedure: code rồi test; không tự gán repo đang bật TDD.
- Cổng duyệt: dừng ở kế hoạch. Việc user yêu cầu so sánh không đồng nghĩa đã duyệt thay đổi retry.

## Context và ràng buộc

`ChatRepository.retryFailedMessage(messageId: String): Unit` đã có. Implementation đọc message, tạo operation UUID mới, dùng `MessageDao.retryMessageWithOutbox` để Pending + insert outbox trong transaction, sau đó `syncMessageWithOutboxAck`. Helper ACK cập nhật Sent rồi xóa operation hiện tại; Result.failure đánh Failed cho message và outbox.

Entity lưu status String; so sánh trực tiếp `MessageStatus.FAILED.value`, không dùng fallback `fromValue` để suy trạng thái không biết là hợp lệ. API không đổi, không thêm dependency, schema, worker, use case hay UI. Đây là kiểm soát concurrency theo instance repository, không giải quyết tranh chấp cross-instance hoặc process death.

## Tái sử dụng

Quét ngày 2026-12-14. Cách tra: IDE grep `retryFailedMessage|retryMessageWithOutbox|Mutex|tryLock|newKeySet|CancellationException` trong source và đọc trực tiếp ứng viên. Manifest `feature/chat/build.gradle.kts` dùng feature convention; test convention bật JUnit Platform. Version catalog: Kotlin 2.4.20, Room 2.8.5, MockK 1.14.11, JUnit Jupiter 6.1.3. ConcurrentHashMap thuộc JDK, không cần dependency mới.

| Thành phần | Nhóm | Nguồn và quyết định |
|---|---|---|
| Entry point retry | MỞ RỘNG | `feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImpl.kt#retryFailedMessage`; thêm guard và ownership ngay tại đây. |
| Transaction Pending + outbox | DÙNG LẠI | `feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/datasource/database/dao/MessageDao.kt#retryMessageWithOutbox`; không viết DAO song song. |
| Operation và ACK/error | DÙNG LẠI | `ChatRepositoryImpl#createOutboxEntity`, `#syncMessageWithOutboxAck`; giữ identity và hành vi hiện hữu. |
| Tập ID thread-safe | DÙNG LẠI API JDK | Repo đã import ConcurrentHashMap cho messageWindowLimits. Dùng `ConcurrentHashMap.newKeySet<String>()`; không chia sẻ chính map window. |
| Mutex trong push registration | KHÔNG DÙNG LẠI | Cơ chế serialize sync/logout có mục đích khác; giữ lock xuyên network sẽ làm hai messageId chặn nhau, không đạt R4. |
| Test harness | DÙNG LẠI pattern | `feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImplTest.kt`: MockK, runTest, JUnit; dùng fixture riêng cho contract retry. |
| Test contract | VIẾT MỚI | Chưa thấy test overlap/status/cancellation cho retry trong các test chat đã quét. Thêm class test, không thêm production helper. |

Vùng mù: không kiểm chứng internals JDK, source toàn bộ thư viện coroutine/Room, server, hay cross-process writer; không có dấu hiệu một helper retry tương đương trong phạm vi quét. Không kết luận toàn hệ thống đã có exactly-once.

## Kế hoạch chi tiết

### Bước 1 — Lọc eligibility

File sửa:
- `feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImpl.kt`.
- Tạo `feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRetryContractTest.kt`.

Thay đổi: sau lookup thành công, trả Unit nếu status khác Failed hoặc isFromMe=false. Không tạo operation, không ghi DAO, không gọi network trong các nhánh này. Lookup null vẫn no-op.

Test case cụ thể:
- `missing message is a no-op`: getMessage trả null; verify retryMessageWithOutbox/updateStatus/outbox update/delete/upsertMessage đều 0 lần.
- `all non failed and unknown statuses are no-op`: duyệt Pending, Uploading, Sent, Delivered, Read và "Unknown"; mỗi fixture có isFromMe=true; các side effect trên đều 0.
- `incoming failed message is a no-op`: Failed nhưng isFromMe=false; side effect 0.
- Giữ test retry ACK hiện hữu; DTO gửi đi vẫn có ID cũ và content cũ.

Kiểm chứng:
```powershell
.\gradlew.bat :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRetryContractTest --offline --console=plain
.\gradlew.bat :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRepositoryImplTest --offline --console=plain
```

Hoàn tất khi các assertion eligibility và ACK pass thực tế. Ghi kết quả vào progress; không tick khi chỉ đọc code. Commit scoped hai file trên với message `fix(chat): restrict retries to failed outgoing messages`.

### Bước 2 — Ownership theo ID và vòng đời

Cùng hai file ở bước 1; không sửa public signature.

Thêm field instance:
`private val retryingMessageIds: MutableSet<String> = ConcurrentHashMap.newKeySet<String>()`.

Ở đầu retry, atomic add(messageId); false thì return ngay, không chờ. Khi add thành công, bọc TOÀN BỘ lookup, guard của bước 1, tạo outbox, transaction và sync trong try/finally. finally remove(messageId). Không catch CancellationException; không giữ một mutex global quanh network; không dùng mutableSetOf không đồng bộ.

Các test và điểm chặn:
- `overlapping same id returns immediately with one attempt`: service upsert chờ CompletableDeferred. Launch lời gọi đầu, runCurrent để xác nhận đã đến service. Launch lời gọi thứ hai rồi runCurrent; assert lời gọi thứ hai hoàn tất trong khi gate chưa mở, getMessage/retry DAO/service mỗi thứ đúng 1 lần. Cuối test luôn mở gate trong finally và join hai job.
- `different ids reach network concurrently`: hai fixture theo ID, service ghi ID vào set rồi chờ cùng gate; runCurrent và assert cả hai ID trong set trước khi release. Không dùng delay/sleep để suy concurrency.
- `failed result releases ownership for later retry`: DAO cho Failed ở hai lần đọc; service trả Result.failure lần đầu rồi success; gọi hai lượt tuần tự, service 2 lần, outbox.updateStatus Failed 1 và delete 1.
- `thrown exception releases ownership`: DAO retry ném IllegalStateException đúng instance; assert lỗi propagate, đổi stub DAO sang Unit rồi gọi lại; service đến được đúng 1 lần.
- `cancellation propagates and releases ownership`: launch retry, service báo entered rồi awaitCancellation; runCurrent xác nhận entered, cancelAndJoin, assert job canceled; service trả success cho lời gọi mới và DAO trả Failed; tổng service 2 lần.
- `early return releases ownership`: lần đầu getMessage=null; sau đó stub Failed cùng ID; lời gọi sau đến network. Bổ sung biến thể first lookup trả Sent để kiểm nhánh guard vừa thêm không rò ID.
- `success releases ownership without changing message identity`: hai lần DAO cố tình trả Failed cùng ID, retry success hai lượt; assert service 2 lần với ID/content cũ.

Các stub Failed sau success/cancellation là phép thử quyền trong RAM, không mô phỏng toàn bộ persistence. Durable recovery sau cancel nằm ngoài spec; không tự tuyên bố cancellation làm message trở lại Failed.

Chạy lại hai lệnh bước 1. Hoàn tất khi các test ownership, identity, error và ACK pass, không có job chờ không kết thúc. Commit cùng hai file với message `fix(chat): coalesce overlapping retries per message`.

### Bước 3 — Tài liệu và kiểm chứng cuối

- Cập nhật `docs/plans/DIU_TECHNIQUES_LEARNING_MAP.md`, mục T07/T09/T10: atomic add/finally, vòng đời RAM, transaction và giới hạn idempotency.
- Ghi nguồn symbol thật; ACK xóa operation hiện tại, không nói mọi outbox cũ được dọn.
- Chạy:
```powershell
.\gradlew.bat :feature:chat:testDebugUnitTest --offline --console=plain
git diff --check
```
- Chỉ đổi current-task sang done khi test liên quan đã pass; ghi riêng phần chưa kiểm chứng Room transaction thật, server và process restart.
- Review security/performance/correctness/style/reuse theo quy trình của bootstrap trước commit.
- Stage rõ file; commit docs, push branch và tạo PR theo AGENTS.md. Không merge.

## Ngưỡng DB và giới hạn

Trong một retry được chấp nhận: 1 lookup; transaction có update status + insert outbox; 1 network upsert; sau đó 2 thao tác local ACK hoặc failure. Duplicate overlap không lookup. Đây là ước tính theo source, chưa đo SQL thực thi. Không tìm thấy ngưỡng số query đã được xác nhận trong phần tài liệu đọc; không bịa một ngưỡng để báo đạt.

Set tối đa giữ số ID đang chạy; finally gỡ khi thoát. Không giữ lịch sử ID vô hạn. Không làm sạch old failed outbox, không phục hồi pending bị cancel và không điều phối với Realtime.

## Bàn giao và DoD

- [ ] Kế hoạch được người dùng duyệt triển khai.
- [ ] Bước 1 eligibility + test pass.
- [ ] Bước 2 ownership/lifecycle + test pass.
- [ ] Bước 3 tài liệu và regression pass.
- [ ] Review scoped diff, commit, push, PR.
- [ ] Bàn giao branch/commit/PR và kết quả thực tế.

Hiện không checkbox nào được đánh dấu: đây là đầu ra thử nghiệm planning. Khi tiếp tục, đọc spec, bản ghi này, progress và git log trước khi làm; không lặp phần đã có commit. Kết quả chạy probe của thí nghiệm được lưu riêng trong báo cáo, không đổi trạng thái feature thành done.
