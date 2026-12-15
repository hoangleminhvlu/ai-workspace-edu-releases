# iThunder AI Workspace EDU – bản phát hành

Kho này chỉ chứa **bản phát hành** (Releases) của ứng dụng **iThunder AI Workspace EDU**, giao diện của
**iThunder AI OS Bản Giáo dục** do AI-TECH Center, Trường Đại học Văn Lang phát triển. Mã nguồn không nằm ở đây.

iThunder AI Workspace EDU là ứng dụng riêng, **cài song song** được với iThunder AI Workspace 6.12.x (bản Doanh nghiệp,
kho [ai-workspace](https://github.com/hoangleminhvlu/ai-workspace)).

## Tải về

[Releases mới nhất](https://github.com/hoangleminhvlu/ai-workspace-edu-releases/releases/latest): Windows 11, Linux,
Android (bản dùng thử; bộ cài Windows chưa ký số; iOS, iPadOS, macOS chưa phát hành). Mỗi gói kèm tài liệu TL1 (bản 0.39) và TL3 (bản 0.16),
hướng dẫn cài đặt và `SHA256SUMS.txt` để kiểm tra tệp tải về.

> Bản mới nhất: **6.12.15** (15/12/2026, dùng thử): thiết bị tin cậy cho điện thoại Android. Sau một lần quét FaceID, điện thoại
> được tin cậy 30 ngày, lần sau chỉ cần PassCode; thao tác quan trọng (quản trị, tải về hoặc xuất tệp, nộp bài thi...) hiện hộp
> **Xác nhận PassCode**. Cần AI Platform của Tổ chức đã cập nhật; với AI Gateway chưa cập nhật, ứng dụng vẫn đăng nhập bằng FaceID
> như trước. Máy tính (Windows, Linux) không đổi.
> 6.12.14 (14/12/2026): giao diện gọn cho điện thoại (thanh tab AI, Trao đổi, Tra cứu, Lớp học, Tôi; các chức năng quản trị dùng
> trên máy tính hoặc máy tính bảng). Bản đầu tiên 6.12.13 (13/12/2026).

## Dùng ứng dụng

1. Cài ứng dụng theo hướng dẫn kèm bản phát hành.
2. Mở ứng dụng, nhập địa chỉ AI Gateway do Quản trị viên của Tổ chức (trường, khoa) cung cấp, dạng
   `https://<IP_AI_GATEWAY>` hoặc tên miền của Tổ chức. Ứng dụng không có sẵn danh sách AI Gateway hay Tổ chức.
3. Đăng nhập bằng PassCode gửi qua Email, rồi xác nhận khuôn mặt (FaceID) theo hướng dẫn trên màn hình. Lần đầu trên mỗi
   thiết bị, nhập thêm mã xác nhận gửi tới Email đăng ký.
4. Trên điện thoại (từ 6.12.15, khi AI Platform của Tổ chức đã cập nhật): sau lần quét FaceID thành công, những lần đăng nhập
   sau trong 30 ngày chỉ cần PassCode. Xem hoặc bỏ tin cậy ở tab **Tôi**, mục "Thiết bị FaceID"; mất điện thoại thì bấm
   "Thu hồi" từ thiết bị khác và báo Quản trị viên cấp lại PassCode.

## Tài liệu và hỗ trợ

- Tài liệu iThunder AI OS (TL1 Hướng dẫn sử dụng, TL2 Cài đặt và Vận hành, TL3 Bản Giáo dục):
  [ai-os-reference](https://github.com/hoangleminhvlu/ai-os-reference/tree/main/aios-docs). Thiết bị tin cậy: TL1 bản 0.39,
  mục 2.5 và 9.1; trên điện thoại với Lớp Học phần: TL3 bản 0.16, mục 1.4.
- [Issues](https://github.com/hoangleminhvlu/ai-workspace-edu-releases/issues): báo lỗi công khai. **Không đăng** PassCode,
  mã truy cập, khóa Trợ lý AI (`ith_...`), địa chỉ AI Gateway nội bộ hay ảnh có thông tin cá nhân.
- Vấn đề tài khoản, quyền: liên hệ Quản trị viên của Tổ chức bạn.
