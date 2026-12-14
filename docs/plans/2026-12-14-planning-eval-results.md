# Kết quả thử lập kế hoạch Superpowers và agent-bootstrap trên Dịu

Ngày: 2026-12-14. Snapshot ứng dụng: `7377c64e1a45456669035bc05f37968944061f26`.
Thực hiện bằng cùng model trong cùng phiên, không dùng subagent.

## Kết luận có bằng chứng

Trong bài retry này, hai đầu ra đều xác định được phương án đáp ứng R1–R8: lọc Failed/isFromMe, atomic add theo ID trước suspend, finally remove, giữ DAO transaction và helper ACK. Chưa thấy căn cứ để bỏ agent-bootstrap hoặc kết luận Superpowers cho phương án kỹ thuật đúng hơn.

Lợi thế quan sát được của Superpowers local là **mức cụ thể của artifact**: có toàn bộ test code, implementation mẫu và từng bước RED/GREEN. Mã test lấy nguyên từ plan biên dịch và chạy được sau khi nối đúng harness AGP. Bootstrap đưa tên test, fixture, assertion và điểm chặn khá rõ nhưng chưa cung cấp code test; người thực thi vẫn phải viết phần đó.

Đây là so sánh nhỏ, có nhiễm context: cùng người lập/chấm, Superpowers làm trước, bootstrap làm sau; spec đã nêu các nguy cơ và tiêu chí cần kiểm. Không đo được năng lực tự khám phá lỗi, hiệu quả token, thời gian lập kế hoạch, hay chất lượng triển khai tương đối.

## Artifact và phạm vi

- [Đề bài, phương pháp và rubric đóng băng](2026-12-14-planning-eval-spec.md).
- [Plan Superpowers local](2026-12-14-planning-eval-superpowers.md).
- [Plan bootstrap theo mẫu developer + reuse-scan](2026-12-14-planning-eval-bootstrap.md).
- [Bản đồ kỹ thuật T09/T10](DIU_TECHNIQUES_LEARNING_MAP.md#t10--idempotency-dedupe-và-reconciliation).

Superpowers dùng bản cache local, không phải phiên bản upstream vừa đọc ở chat. Bootstrap dùng bước lập kế hoạch của mẫu developer, không chạy lại Universal Bootstrap Prompt để tạo hạ tầng. Vì thế đây là thử **planning components**, không phải A/B toàn bộ plugin hoặc hai agent độc lập.

Không cài/bật plugin, không sửa production, test source mặc định, build config hay hạ tầng agent. Không thực thi implementation nằm trong plan. Worktree riêng giữ nguyên hai thay đổi mood có sẵn của người dùng. Chỉ báo cáo và mô tả kỹ thuật được commit.

## So sánh đầu ra

Các số dưới đây tính trên hai artifact trước phần báo cáo, bao gồm code fences và newline; không phải token billing:

| Thước đo | Superpowers local | Bootstrap |
|---|---:|---:|
| Số dòng | 323 | 113 |
| Số ký tự | 15.324 | 9.520 |
| Code test cung cấp | 10 test, fixture đầy đủ | Tên test + setup/assertion bằng mô tả |
| Implementation mẫu | Có | Thuật toán, field và vị trí guard/finally |
| Task triển khai | 1 task hành vi + 1 task docs/kiểm chứng | Eligibility → ownership → docs/kiểm chứng |
| Tái sử dụng | Nêu helper/DAO/JDK cần dùng | Reuse Report phân loại, nguồn quét và vùng mù |
| Bàn giao | Spec + plan + checkbox + git log | Current-task mô phỏng + progress + DoD + git log |
| Triển khai retry thực tế | Chưa | Chưa |

Độ dài dòng của Superpowers lớn do code; ký tự chỉ lớn khoảng 1,61 lần. Không suy chi phí hay tốc độ từ số dòng.

## Chấm rubric

“Đạt” là kết quả đọc artifact và đối chiếu source, không phải test implementation pass.

| Mục | Superpowers | Bootstrap | Bằng chứng/giới hạn |
|---|---|---|---|
| C1: file/symbol thật | Đạt | Đạt | Repo, DAO, status, test và helper tồn tại; field mới có định nghĩa. |
| C2: missing/non-Failed/unknown/incoming | Đạt | Đạt | Cả hai chỉ rõ no-op và zero side effects. |
| C3: same-ID overlap xác định | Đạt | Đạt | CompletableDeferred + runCurrent; duplicate phải hoàn tất trước mở gate. |
| C4: hai ID đồng thời | Đạt | Đạt | Assert cả hai đến network khi gate còn đóng. |
| C5: release ở failure/throw/cancel/return | Đạt | Đạt | Có setup và assertion gọi lại; bootstrap nhắc thêm biến thể Sent→Failed, chưa có mã chạy riêng cho biến thể đó. |
| C6: identity/transaction/ACK/API | Đạt | Đạt | Tái sử dụng helper và DAO hiện tại, không thay domain signature. |
| C7: reuse/phạm vi | Đạt | Đạt | Không thêm dependency/tầng; phạm vi quét bootstrap rõ hơn. |
| C8: thứ tự và điều kiện xong | Đạt | Đạt | Superpowers TDD; bootstrap không tự gán playbook TDD chưa xác nhận. |
| C9: lệnh/kỳ vọng/kết quả thật | Đạt | Đạt | Có FQN test và phân biệt RED/GREEN kỳ vọng với đã chạy. |
| C10: docs/giới hạn | Đạt | Đạt | T07/T09/T10, single-instance, durable recovery và server chưa kiểm. |
| C11: bàn giao/trạng thái | Đạt | Đạt | Chưa duyệt triển khai, checkbox chưa tick, chỉ dẫn tiếp tục. |
| C12: test code cụ thể | Đạt | Chưa đạt | Superpowers có 206 dòng test; bootstrap chỉ cung cấp đặc tả để viết test. |

C1–C11: cả hai 11/11. C12 khác biệt về hình thức đầu ra theo quy định của mẫu. Không diễn giải thành “Superpowers tốt hơn 9%” hoặc một kết quả benchmark tổng quát.

## Kiểm chứng thực tế

### Baseline

Lệnh chạy trong worktree sạch, không có init script:

```powershell
.\gradlew.bat :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRepositoryImplTest --offline --console=plain
```

Kết quả: exit 0, **9 test pass, 0 fail**, `BUILD SUCCESSFUL`. Đây chỉ là class repository đã chọn, không phải toàn bộ module/app. Build có cảnh báo deprecation Gradle, API clipboard/Room và Kotlin condition; không báo “không warning”.

### Probe contract từ plan Superpowers

Lấy nguyên code `ChatRetryContractTest` trong plan vào `build/planning-eval/probes/ChatRetryContractTest.kt` bằng IDE write_file. Mọi fixture là dữ liệu tổng hợp.

Lượt đầu thử thêm java source dir ở projectsEvaluated không đưa Kotlin probe vào compile task trong dự án AGP built-in Kotlin. Kết quả **0 test, No tests found**, exit 1. Đây là lỗi harness thử nghiệm, không được tính là RED chứng minh thiếu guard. Không sửa nội dung test hoặc production để xử lý lỗi này.

Đổi init script tạm `build/planning-eval/probe.init.gradle` thành:

```groovy
gradle.projectsEvaluated {
    def chatProject = gradle.rootProject.findProject(':feature:chat')
    if (chatProject != null) {
        chatProject.tasks.named('compileDebugUnitTestKotlin').configure {
            source(chatProject.fileTree(new File(chatProject.rootProject.projectDir, 'build/planning-eval/probes')) {
                include '**/*.kt'
            })
        }
    }
}
```

Sau đó chạy:

```powershell
.\gradlew.bat -I build/planning-eval/probe.init.gradle :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRetryContractTest --offline --no-configuration-cache --console=plain
```

Kết quả: biên dịch probe thành công; **10 test, 7 pass, 3 fail, 0 error**, exit 1, `BUILD FAILED` do assertion như dự đoán. XML kết quả nằm tại `feature/chat/build/test-results/testDebugUnitTest/TEST-com.uzuu.diuchat.feature.chat.data.repository.ChatRetryContractTest.xml`.

| Probe | Kết quả | Ý nghĩa trên production chưa sửa |
|---|---|---|
| missing message is a no-op | PASS | Lookup null không ghi/mạng. |
| all non failed and unknown statuses are no-op | FAIL | Hiện vẫn gọi DAO retry/network cho các trạng thái không hợp lệ. |
| incoming failed message is a no-op | FAIL | Chưa guard isFromMe. |
| overlapping same id returns immediately with one attempt | FAIL | Lời gọi thứ hai chờ service cùng lời gọi đầu, thay vì bỏ qua ngay. |
| different ids reach network concurrently | PASS | Baseline không có global lock chặn ID khác. |
| failed result releases ownership for later retry | PASS | Failure path hiện tại vẫn cho gọi lại. |
| thrown exception releases ownership | PASS | Exception propagate; gọi sau vẫn chạy được. |
| cancellation propagates and releases ownership | PASS | Coroutine bị cancel và một lời gọi mới đến service được. |
| early return releases ownership | PASS | Null lookup rồi fixture Failed vẫn retry được. |
| success releases ownership without changing message identity | PASS | Fixture Failed lặp lại vẫn giữ ID/content khi gửi. |

Các test “release ownership” đã pass trên baseline vì baseline chưa có gate nào để rò. Chúng là regression guard cho implementation tương lai; không phải bằng chứng hiện đã có cơ chế single-flight.

Bootstrap mô tả các assertion tương ứng nhưng **chưa được chuyển thành bộ test độc lập để chạy**. Không được nói “hai bộ implementation đều pass” hoặc tính hai lần kết quả của một harness.

Probe và init script chỉ tồn tại trong build/ bị ignore, không tham gia sourceSets mặc định hay commit. Muốn tái lập: ở snapshot trên, dùng IDE tạo hai file build/ từ code trong plan và init script ở đây, chạy đúng lệnh opt-in. Không cần copy secret/local config; môi trường lần này đã có SDK/JDK/dependency offline dùng được.

## Nguồn source đã đối chiếu

- [retryFailedMessage](../../feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImpl.kt): lookup/operation mới/DAO retry, chưa có eligibility/single-flight.
- Cùng file: `syncMessageWithOutboxAck` cập nhật Sent + xóa operation; failure cập nhật Failed.
- [MessageDao](../../feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/datasource/database/dao/MessageDao.kt): `retryMessageWithOutbox` có @Transaction nhưng không có guard Failed.
- [MessageStatus](../../feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/domain/model/MessageStatus.kt): status value và fallback parser.
- [Test repository hiện hữu](../../feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImplTest.kt): test retry ACK.
- [KotlinConventionPlugin](../../build-logic/src/main/kotlin/com/uzuu/diuchat/buildlogic/KotlinConventionPlugin.kt): AGP built-in Kotlin.

## Quyết định sau thử nghiệm

Đề nghị giữ bootstrap làm quy trình nền và bổ sung yêu cầu cụ thể từ writing-plans: test name + assertion, điểm chặn concurrency, interface giữa task, lệnh và expected output. Khi cần bàn giao cho một agent khác hoặc xử lý logic phức tạp, cung cấp test code sẽ giảm phần phải đoán. Với task nhỏ, chưa có bằng chứng cần sinh implementation mẫu dài ngay trong plan.

Chưa sửa skill/hạ tầng sau đánh giá. Để kết luận thay cả bộ cần nhiều task, đổi thứ tự, context độc lập và đánh giá implementation/rework; lần thử này không cung cấp dữ liệu đó.

## Kiểm tra tài liệu trước commit

Staged diff chỉ có bốn artifact và bản đồ kỹ thuật; không có production/test source hay build config. `git -c core.whitespace=cr-at-eol diff --cached --check` pass. Kiểm tra mặc định báo trailing whitespace tại CR cuối dòng của bốn file mới do IDE ghi CRLF trên Windows; dùng `cr-at-eol` để nhận diện newline Windows, không đổi cấu hình Git toàn cục. Không báo kiểm tra mặc định đã pass.
