# Retry single-flight — kế hoạch theo Superpowers local

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> Header trên được giữ từ mẫu. Đây là artifact thử nghiệm; không phải lệnh thực thi hay duyệt triển khai.

**Goal:** retry chỉ nhận tin nhắn Failed của mình, bỏ qua lời gọi chồng lấn cùng ID và giải phóng quyền xử lý trong mọi nhánh.
**Architecture:** thêm tập ID thread-safe thuộc instance repository. Atomic add trước lần suspend đầu tiên, loại bỏ ID bằng finally; tái sử dụng DAO transaction và helper ACK hiện có.
**Tech Stack:** Kotlin/JVM, ConcurrentHashMap của JDK, Room, coroutine-test, MockK, JUnit Jupiter. Không thêm dependency.
**Spec:** [đề bài đóng băng](2026-12-14-planning-eval-spec.md), R1–R8.
**Nguồn:** local writing-plans/SKILL.md; không áp dụng yêu cầu bổ sung chỉ có ở upstream.

## Global Constraints

- Giữ `ChatRepository.retryFailedMessage(messageId: String): Unit`.
- Giữ message ID, nội dung, metadata và hành vi ACK/error; không sửa schema, UI, DI, use case hoặc worker.
- Single-flight chỉ bảo vệ cùng một instance repository. Không bảo vệ process/instance khác, Realtime, send mới hoặc worker.
- Không sửa nguồn để làm probe xanh trong thí nghiệm này. Mọi checkbox dưới đây là việc đề xuất chưa thực hiện.

## Cấu trúc file

Đường dẫn tính từ repo root:

- Sửa `feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImpl.kt`: eligibility + ownership.
- Tạo `feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRetryContractTest.kt`: hợp đồng retry có fixture riêng.
- Giữ test ACK hiện có trong `feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImplTest.kt`.
- Cập nhật `docs/plans/DIU_TECHNIQUES_LEARNING_MAP.md`: T07/T09/T10 theo thay đổi thực tế.

## Task 1 — Eligibility và single-flight theo ID

**Interfaces**
- Consumes: `MessageDao.getMessage(id: String): MessageEntity?`, `retryMessageWithOutbox(messageId: String, status: String, outbox: OutboxOperationEntity): Unit`.
- Produces: public `suspend fun retryFailedMessage(messageId: String): Unit` giữ nguyên; private `retryingMessageIds` không expose ra domain.
- Dùng lại private `createOutboxEntity`, `syncMessageWithOutboxAck`, `database?.withTransaction`; không tạo RetryCoordinator.

- [ ] **Bước 1: tạo test contract** ở file mới như sau:

```kotlin
package com.uzuu.diuchat.feature.chat.data.repository

import com.uzuu.diuchat.feature.chat.data.datasource.api.model.MessageDto
import com.uzuu.diuchat.feature.chat.data.datasource.api.service.ChatSupabaseService
import com.uzuu.diuchat.feature.chat.data.datasource.database.dao.ConversationDao
import com.uzuu.diuchat.feature.chat.data.datasource.database.dao.MessageDao
import com.uzuu.diuchat.feature.chat.data.datasource.database.dao.OutboxDao
import com.uzuu.diuchat.feature.chat.data.datasource.database.entity.MessageEntity
import com.uzuu.diuchat.feature.chat.domain.model.MessageStatus
import com.uzuu.diuchat.feature.chat.domain.model.MoodType
import io.mockk.coEvery
import io.mockk.coVerify
import io.mockk.mockk
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.awaitCancellation
import kotlinx.coroutines.cancelAndJoin
import kotlinx.coroutines.launch
import kotlinx.coroutines.test.runCurrent
import kotlinx.coroutines.test.runTest
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.api.Test

@OptIn(ExperimentalCoroutinesApi::class)
class ChatRetryContractTest {
    private val messageDao = mockk<MessageDao>(relaxed = true)
    private val outboxDao = mockk<OutboxDao>(relaxed = true)
    private val service = mockk<ChatSupabaseService>(relaxed = true) {
        coEvery { upsertMessage(any()) } returns Result.success(Unit)
    }
    private val sut = ChatRepositoryImpl(
        conversationDao = mockk<ConversationDao>(relaxed = true),
        messageDao = messageDao,
        outboxDao = outboxDao,
        supabaseService = service,
    )

    private fun entity(
        id: String = "probe_message",
        status: String = MessageStatus.FAILED.value,
        mine: Boolean = true,
    ) = MessageEntity(
        id = id,
        conversationId = "probe_conversation",
        senderId = "probe_sender",
        senderName = "Synthetic",
        content = "Synthetic retry fixture",
        mood = MoodType.BINHYEN.id,
        status = status,
        createdAtEpochMs = 100L,
        isFromMe = mine,
    )

    private fun verifyNoWritesOrNetwork() {
        coVerify(exactly = 0) {
            messageDao.retryMessageWithOutbox(any(), any(), any())
            messageDao.updateStatus(any(), any())
            outboxDao.updateStatus(any(), any())
            outboxDao.delete(any())
            service.upsertMessage(any())
        }
    }

    @Test
    fun `missing message is a no-op`() = runTest {
        coEvery { messageDao.getMessage("missing") } returns null
        sut.retryFailedMessage("missing")
        verifyNoWritesOrNetwork()
    }

    @Test
    fun `all non failed and unknown statuses are no-op`() = runTest {
        val statuses = MessageStatus.entries.filter { it != MessageStatus.FAILED }.map { it.value } + "Unknown"
        statuses.forEach { status ->
            coEvery { messageDao.getMessage("probe_message") } returns entity(status = status)
            sut.retryFailedMessage("probe_message")
        }
        verifyNoWritesOrNetwork()
    }

    @Test
    fun `incoming failed message is a no-op`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns entity(mine = false)
        sut.retryFailedMessage("probe_message")
        verifyNoWritesOrNetwork()
    }

    @Test
    fun `overlapping same id returns immediately with one attempt`() = runTest {
        val release = CompletableDeferred<Unit>()
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        coEvery { service.upsertMessage(any()) } coAnswers {
            release.await()
            Result.success(Unit)
        }
        val first = launch { sut.retryFailedMessage("probe_message") }
        runCurrent()
        coVerify(exactly = 1) { service.upsertMessage(any()) }
        val duplicate = launch { sut.retryFailedMessage("probe_message") }
        runCurrent()
        try {
            assertTrue(duplicate.isCompleted, "duplicate must not wait behind first")
            coVerify(exactly = 1) { messageDao.getMessage("probe_message") }
            coVerify(exactly = 1) { service.upsertMessage(any()) }
            coVerify(exactly = 1) { messageDao.retryMessageWithOutbox(any(), any(), any()) }
        } finally {
            release.complete(Unit)
            first.join()
            duplicate.join()
        }
    }

    @Test
    fun `different ids reach network concurrently`() = runTest {
        val release = CompletableDeferred<Unit>()
        val started = mutableSetOf<String>()
        coEvery { messageDao.getMessage(any()) } answers { entity(id = firstArg()) }
        coEvery { service.upsertMessage(any()) } coAnswers {
            started.add(firstArg<MessageDto>().id)
            release.await()
            Result.success(Unit)
        }
        val first = launch { sut.retryFailedMessage("probe_a") }
        val second = launch { sut.retryFailedMessage("probe_b") }
        runCurrent()
        try {
            assertEquals(setOf("probe_a", "probe_b"), started)
        } finally {
            release.complete(Unit)
            first.join()
            second.join()
        }
    }

    @Test
    fun `failed result releases ownership for later retry`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        coEvery { service.upsertMessage(any()) } returnsMany listOf(
            Result.failure(IllegalStateException("Synthetic network failure")),
            Result.success(Unit),
        )
        sut.retryFailedMessage("probe_message")
        sut.retryFailedMessage("probe_message")
        coVerify(exactly = 2) { service.upsertMessage(match { it.id == "probe_message" }) }
        coVerify(exactly = 1) { outboxDao.updateStatus(any(), MessageStatus.FAILED.value) }
        coVerify(exactly = 1) { outboxDao.delete(any()) }
    }

    @Test
    fun `thrown exception releases ownership`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        val expected = IllegalStateException("Synthetic persistence failure")
        coEvery { messageDao.retryMessageWithOutbox(any(), any(), any()) } throws expected
        var caught: Throwable? = null
        try {
            sut.retryFailedMessage("probe_message")
        } catch (failure: IllegalStateException) {
            caught = failure
        }
        assertTrue(caught === expected)
        coEvery { messageDao.retryMessageWithOutbox(any(), any(), any()) } returns Unit
        sut.retryFailedMessage("probe_message")
        coVerify(exactly = 1) { service.upsertMessage(any()) }
    }

    @Test
    fun `cancellation propagates and releases ownership`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        val entered = CompletableDeferred<Unit>()
        coEvery { service.upsertMessage(any()) } coAnswers {
            entered.complete(Unit)
            awaitCancellation()
        }
        val first = launch { sut.retryFailedMessage("probe_message") }
        runCurrent()
        assertTrue(entered.isCompleted)
        first.cancelAndJoin()
        assertTrue(first.isCancelled)
        coEvery { service.upsertMessage(any()) } returns Result.success(Unit)
        sut.retryFailedMessage("probe_message")
        coVerify(exactly = 2) { service.upsertMessage(any()) }
    }

    @Test
    fun `early return releases ownership`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns null
        sut.retryFailedMessage("probe_message")
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        sut.retryFailedMessage("probe_message")
        coVerify(exactly = 1) { service.upsertMessage(any()) }
    }

    @Test
    fun `success releases ownership without changing message identity`() = runTest {
        coEvery { messageDao.getMessage("probe_message") } returns entity()
        sut.retryFailedMessage("probe_message")
        sut.retryFailedMessage("probe_message")
        coVerify(exactly = 2) {
            service.upsertMessage(match {
                it.id == "probe_message" && it.content == "Synthetic retry fixture"
            })
        }
    }
}
```

Lưu ý fixture: các test gọi lại sau success/cancellation cố tình cho DAO trả Failed lần nữa, để kiểm tra ownership. Chúng không giả vờ chứng minh dữ liệu thật tự trở về Failed sau cancellation. Test trạng thái loop có assertion tổng hợp; nếu cần báo cáo chi tiết từng enum, có thể chuyển sang parameterized test khi triển khai.

- [ ] **Bước 2: chạy RED**

```powershell
.\gradlew.bat :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRetryContractTest --offline --console=plain
```

Kỳ vọng trước sửa: test non-Failed, incoming và same-ID overlap thất bại vì hiện chưa có guard. Các test baseline khác có thể đã xanh. Lỗi compile/environment không phải RED hợp lệ; xử lý fixture trước khi sửa production.

- [ ] **Bước 3: thêm field và thay body retry**, không đặt field trong companion object:

```kotlin
private val retryingMessageIds = ConcurrentHashMap.newKeySet<String>()

override suspend fun retryFailedMessage(messageId: String) {
    if (!retryingMessageIds.add(messageId)) return
    try {
        val message = messageDao.getMessage(messageId) ?: return
        if (message.status != MessageStatus.FAILED.value || !message.isFromMe) return
        val opId = UUID.randomUUID().toString()
        val outbox = createOutboxEntity(opId, message.conversationId, messageId, System.currentTimeMillis())

        suspend fun persistRetry() {
            messageDao.retryMessageWithOutbox(messageId, MessageStatus.PENDING.value, outbox)
        }

        database?.withTransaction {
            persistRetry()
        } ?: persistRetry()

        syncMessageWithOutboxAck(message.copy(status = MessageStatus.PENDING.value), opId)
    } finally {
        retryingMessageIds.remove(messageId)
    }
}
```

Set dùng atomic add để lời gọi trùng kết thúc ngay. Không dùng `withLock` cho toàn bộ network vì sẽ xếp hàng và chặn các ID khác. Giữ finally bao quanh cả lookup và guard để return sớm không làm rò ID. Không catch CancellationException.

- [ ] **Bước 4: chạy GREEN** bằng lệnh bước 2. Kỳ vọng 10/10 contract tests pass, đồng thời không còn RED do ba guard thiếu.
- [ ] **Bước 5: chạy regression**:

```powershell
.\gradlew.bat :feature:chat:testDebugUnitTest --tests com.uzuu.diuchat.feature.chat.data.repository.ChatRepositoryImplTest --offline --console=plain
```

Kỳ vọng test ACK cũ và các test repository khác vẫn xanh. MockK chỉ chứng minh tương tác; không chứng minh Room rollback hoặc server idempotency.

- [ ] **Bước 6: review và commit** đúng hai file Kotlin sau khi các bước trên thực sự pass:

```powershell
git add feature/chat/src/main/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRepositoryImpl.kt feature/chat/src/test/kotlin/com/uzuu/diuchat/feature/chat/data/repository/ChatRetryContractTest.kt
git diff --cached --check
git commit -m "fix(chat): guard overlapping retries per message"
```

## Task 2 — Tài liệu và kiểm chứng cuối

**Interfaces:** không thay public API; nhận kết quả test Task 1 để ghi vào T07/T09/T10.

- [ ] Ghi T10: atomic add/remove theo instance, bỏ duplicate ngay, hai ID độc lập; giải thích vì sao không phải exactly-once.
- [ ] Ghi T07: finally chỉ giải phóng tài nguyên RAM; cancellation propagate, không tự sửa dữ liệu Pending hoặc dọn outbox.
- [ ] Đối chiếu T09 với code: ACK xóa operation hiện tại; failure giữ Failed; outbox cũ sau nhiều retry và phục hồi process-death nằm ngoài R8.
- [ ] Chạy `.\gradlew.bat :feature:chat:testDebugUnitTest --offline --console=plain`. Chỉ báo toàn module pass nếu lệnh này thực sự xanh.
- [ ] Review diff, commit bản đồ kỹ thuật rồi push/tạo PR theo AGENTS.md; không merge.
- [ ] Bàn giao ghi branch, commit, PR, số test và phần chưa kiểm chứng. Khi tiếp tục, đọc spec + plan, đối chiếu git log với checkbox; không coi artifact này là feature đã hoàn thành.

## Tự review kế hoạch

- R1–R2: missing, all non-Failed/unknown, incoming no-op.
- R3–R4: deferred gate + runCurrent; luôn release trong finally để test RED không treo; hai ID phải cùng đến network.
- R5–R6: body giữ helper/transaction; regression ACK và test failure; ID được assert trong network DTO.
- R7: null early-return, exception, cancellation, failure, success đều có probe kiểm gọi lại.
- R8: không dependency/schema; giới hạn nêu rõ ở Global Constraints.
- Tên symbol và đường dẫn đối chiếu snapshot; không thêm signature ngoài plan.
- Chưa chạy implementation ở trên. Test result thực tế của thí nghiệm nằm trong báo cáo kết quả, không dùng kỳ vọng RED/GREEN làm bằng chứng pass.
