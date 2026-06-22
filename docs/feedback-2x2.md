# Feedback hai chiều — Ma trận 2×2 (mục 9)

> Màn hình ma trận nằm ở **trang 05** của prototype. File này là **lập luận chi tiết** cho từng ô — đúng các câu hỏi rationale bắt buộc của mục 9.
>
> Nguyên tắc xuyên suốt: **Hành vi ≠ ý định ≠ sự thật chuẩn.** "Undo" có thể vì AI sai, cũng có thể vì người dùng đổi ý → hệ thống diễn giải thận trọng, ưu tiên xác nhận tường minh trước khi học.

| | Explicit — Tường minh | Implicit — Ngầm định |
|---|---|---|
| **User → System** | Chọn lý do "lịch quá dày", chỉnh trọng số khách sạn, từ chối/sửa điểm | Bỏ qua câu ngân sách, undo, thời gian dừng ở bảng so sánh |
| **System → User** | "Đang kiểm tra giờ mở cửa", nhãn độ tin cậy, nguồn, bước tiếp theo | Nút Thanh toán mờ+khoá, nhãn "BẢN NHÁP", progressive disclosure |

---

## ① User → System · EXPLICIT
*Xuất hiện ở: T3 (chỉnh trọng số), T6 (chip lý do "quá dày"), review (sửa/từ chối điểm).*

- **Thời điểm:** khi người dùng review & sửa kết quả.
- **Giúp đạt mục tiêu gì:** dạy hệ thống **tiêu chí thật** và **loại lỗi cụ thể**, không chỉ "không hữu ích".
- **Vì sao tường minh:** tín hiệu rõ, ít mơ hồ → dùng được để sửa ngay và (nếu được phép) học lâu dài.
- **Ý nghĩa khác có thể có:** "quá dày" có thể chỉ do hôm đó người dùng mệt → hệ thống **xác nhận đã hiểu** trước khi sửa.
- **Sản phẩm phản ứng ngay:** re-rank / giãn lịch + hiển thị before/after.
- **Dùng cho cá nhân hoá / cải thiện sau?** Chỉ ghi nhớ "≤4 điểm/ngày" **khi người dùng bấm đồng ý** (nút Có/Không).
- **Người dùng biết & kiểm soát?** Có — thấy & sửa được điều đã ghi nhớ trong Cài đặt.
- **Có gây gián đoạn quá mức?** Không — nằm đúng trong ngữ cảnh review.

## ② User → System · IMPLICIT
*Xuất hiện ở: T2 (bỏ qua câu ngân sách), T6 (undo), T3 (dừng lâu ở bảng so sánh).*

- **Thời điểm:** trong lúc tương tác bình thường, không có thao tác feedback riêng.
- **Giúp đạt mục tiêu gì:** suy ra sở thích nhẹ (thích trả lời nhanh / đang phân vân) để giảm ma sát.
- **Vì sao ngầm định:** không muốn ngắt lời bằng câu hỏi; quan sát rồi **đề xuất** nhẹ (cue ngầm trước khi hướng dẫn trực tiếp).
- **Ý nghĩa khác có thể có:** **undo ≠ AI sai** — có thể người dùng đổi ý. **Không** tự gán nhãn đúng/sai.
- **Sản phẩm phản ứng ngay:** hỏi ít câu hơn lần sau; **không** tự đổi lịch dựa trên tín hiệu ngầm.
- **Dùng cho cá nhân hoá / cải thiện sau?** Chỉ làm gợi ý, có chú thích "dựa trên hành vi gần đây" & cho tắt.
- **Người dùng biết & kiểm soát?** Có — mục "Vì sao tôi thấy gợi ý này?" minh bạch tín hiệu ngầm.
- **Có gây gián đoạn quá mức?** Không — hoàn toàn nền.

## ③ System → User · EXPLICIT
*Xuất hiện ở: T2 (đang xử lý), T7 (nhãn độ tin cậy + nguồn), T9 (giải thích vì sao chặn thanh toán).*

- **Thời điểm:** khi đang xử lý, khi dữ liệu không chắc, khi chặn hành động rủi ro cao.
- **Giúp đạt mục tiêu gì:** giúp người dùng hiểu AI đang làm gì, giới hạn ở đâu, bước tiếp theo là gì.
- **Vì sao tường minh:** rủi ro & giới hạn phải nói thẳng, không để người dùng đoán.
- **Ý nghĩa khác có thể có:** —
- **Sản phẩm phản ứng ngay:** hiển thị nguồn, thời điểm đồng bộ, đường thay thế.
- **Dùng cho cá nhân hoá?** Không — đây là minh bạch trạng thái.
- **Người dùng kiểm soát?** Có thể bỏ qua/đóng; không bắt buộc đọc.
- **Có gây gián đoạn quá mức?** Đặt ở điểm dừng tự nhiên (trước khi đặt chỗ), không nhảy liên tục.

## ④ System → User · IMPLICIT
*Xuất hiện xuyên suốt: nút Thanh toán mờ+khoá, nhãn "BẢN NHÁP", toggle quyền mặc định tắt, "Vì sao #1" ẩn tới khi cần.*

- **Thời điểm:** liên tục, qua chính thiết kế giao diện.
- **Giúp đạt mục tiêu gì:** truyền đạt giới hạn & quyền kiểm soát qua **affordance**, không cần đọc chữ.
- **Vì sao ngầm định:** dùng cue ngầm trước khi ngắt lời bằng hướng dẫn trực tiếp; **progressive disclosure** chi tiết nâng cao.
- **Ý nghĩa khác có thể có:** —
- **Sản phẩm phản ứng ngay:** nút khoá ⇒ không thể bấm nhầm sang hành động rủi ro cao.
- **Dùng cho cá nhân hoá?** Không.
- **Người dùng kiểm soát?** Có — mở chi tiết khi muốn; trạng thái nháp luôn rõ.
- **Có gây gián đoạn quá mức?** Tối thiểu — chỉ hiện chi tiết khi người dùng chủ động mở.

---

## Vòng feedback tốt giúp người dùng hiểu
> *Mình vừa làm gì · hệ thống vừa làm gì · bước tiếp theo nên là gì.*

Trong lát cắt này, vòng đó thể hiện rõ nhất ở **T6**: người dùng nêu lỗi (đã làm gì) → hệ thống xác nhận & sửa (hệ thống làm gì) → before/after + tùy chọn ghi nhớ (bước tiếp theo).
