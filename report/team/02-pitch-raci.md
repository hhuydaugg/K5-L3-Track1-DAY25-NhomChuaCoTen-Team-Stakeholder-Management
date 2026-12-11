# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** TA trưởng lớp thử.
- **Mối lo chính:**
  - Học viên nộp sai format rồi nói "AI bảo Đạt", và TA là người nhận khiếu nại.
  - Ở Mức 0, TA phải duyệt mọi kết luận trong 12 giờ.
  - TA được ít (bớt đơn xin nộp lại) mà rủi ro nhiều.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:**
  - Chạy AI kiểm repo cho 2 lab đầu của một lớp thử.
  - AI chỉ soạn kết luận, và anh/chị duyệt trước khi học viên thấy.
  - AI không sửa repo, không nộp link.
- **Lý do:**
  1. Bài sai tên repo hoặc thiếu file gần như bị 0 điểm, và mỗi bài như vậy thành một đơn xin nộp lại TA phải xử lý.
  2. Mỗi kết luận đặt tên file yêu cầu cạnh tên file đang có, nên duyệt một kết luận chỉ là nhìn hai dòng.
- **Bằng chứng:**
  - **Phỏng vấn ngày 17:**
    - Một học viên đặt sai tên repo ở LP 1 và phải gửi đơn xin tạo lại repo.
    - Một học viên khác mất khoảng 2 tiếng để tự kiểm một lab.
  - **Thử ngày 19:** cả 3 tester chọn phương án AI tự kiểm, nhưng 2 trên 3 để lọt file sai tên cài sẵn. Đó là lý do 2 lab đầu cần TA duyệt.
  - **Sẽ đo ở lớp thử, trên repo thật:**
    - Số bài phải xin nộp lại, so với 2 lab trước.
    - Tỷ lệ kết luận TA phải sửa. Chỉ lên Mức 1 khi tỷ lệ này dưới 10%.
- **Việc cần quyết định:** TA trưởng chốt trước khi mở lab đầu:
  1. Nhận duyệt kết luận cho 2 lab.
  2. Cùng một TA khác ghi đáp án bộ đề.
  3. Xác nhận file yêu cầu nộp bài của 2 lab.

**Phản biện có khả năng gặp:** "Học viên nộp sai rồi bảo tại AI báo Đạt thì ai chịu?" Mối lo phía sau là trách nhiệm và khiếu nại rơi vào TA.

**Câu trả lời:** cách tiếp cận là mời tham gia: TA đặt tiêu chí và giữ quyền ký cổng.

- Ở Mức 0, không kết luận nào đến học viên khi chưa qua TA.
- Dòng kết quả ghi rõ "AI soạn, chỉ kiểm cấu trúc, không thay việc chấm".
- Chỉ lên Mức 1 khi đủ cả hai điều kiện:
  - Không có lần báo Đạt sai nào trên ít nhất 300 repo.
  - TA trưởng ký.
- Nếu có một bài bị 0 điểm vì AI báo Đạt sai, nhóm tạm dừng AI kiểm ngay trong ngày.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Soạn file yêu cầu nộp bài cho từng lab | Kiểm thử | PM | TA trưởng, Giảng viên ra đề | Ban điều phối |
| Xây bộ đề repo có đáp án (200 repo ở tầng Bây giờ) | AI Engineer, Kiểm thử | PM | TA trưởng | — |
| Theo dõi tỷ lệ TA phải sửa và số lần báo Đạt sai; báo cáo sau mỗi lab | AI Engineer | PM | TA trưởng | Ban điều phối |
| Tạm dừng hệ thống khi phát hiện báo Đạt sai | AI Engineer | PM | — | TA trưởng, Ban điều phối, học viên lớp thử |
| Cho phép dịch vụ đọc repo và xử lý dữ liệu học viên * | PM | IT và phụ trách dữ liệu | AI Engineer, Ban điều phối | — |
| Xin quyết định dùng chính thức cho cả khóa (lên Mức 2) * | PM | Ban điều phối | TA trưởng, IT và phụ trách dữ liệu | AI Engineer, Kiểm thử |

**Ghi chú:**

- Người giữ từng vai PM, AI Engineer và Kiểm thử ghi ở [Bài 3](03-ai-team.md).
- Dòng có dấu * là quyết định thuộc thẩm quyền của chương trình. PM chuẩn bị hồ sơ, và stakeholder phải xác nhận mình là A.
- Khi tạm dừng, TA chỉ được báo sau (I), không cần hỏi trước, để việc dừng không phải chờ ai.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
