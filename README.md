# Lộ Trình AI — Human-Centered AI Design (Day 18 · Track 1)

**Học viên thực hiện:** Cao Thị Thu Hà
**Mã học viên:** 2A202600765

Prototype trực quan, có thể bấm, cho lát cắt **"AI tạo & điều chỉnh lịch trình một chuyến đi"** (AI Travel Planner).

`index.html` chỉ chứa **các màn hình** của prototype. Toàn bộ **giải thích thiết kế (rationale)** nằm trong thư mục `docs/`.

## Chạy thử
Mở `index.html` bằng trình duyệt (double-click). Không cần cài đặt, không cần API/model thật.
Có thể publish bằng GitHub Pages để lấy "liên kết prototype" nộp bài.

## Cấu trúc
```
index.html              # Các màn hình prototype (trang 00–07)
docs/design-rationale.md# Rationale 6 kịch bản + bảng Act/Ask/Don't Act + checklist
docs/feedback-2x2.md    # Lập luận chi tiết 4 ô ma trận feedback (mục 9)
```

| Trang trong prototype | Nội dung |
|------|----------|
| 00 | Flow map & phạm vi |
| 01 | Onboarding (T0) |
| 02 | Trong hành động — T2 (Ask) |
| 03 | Review · Agency — T3 (explainability), T9 (Act/Ask/Don't Act) |
| 04 | Failure & Recovery — T6 (vòng đầy đủ), T7 (dữ liệu cũ + bằng chứng) |
| 05 | Feedback loop 2×2 (đủ 4 loại tín hiệu) |
| 06 | Design rationale → trỏ tới `docs/*.md` |
| 07 | Demo path 5 phút |

> Mỗi màn hình ở trang 01–05 có dòng **"📄 Rationale →"** trỏ tới đúng mục trong `docs/`, để đối chiếu flow ↔ rationale.

## Đáp ứng điều kiện tối thiểu (mục 19)
- ✅ Onboarding lần đầu · ✅ 5 kịch bản ngoài onboarding (T2,T3,T6,T7,T9)
- ✅ Lát cắt xuyên suốt Onboarding → During → After → Feedback
- ✅ Đủ **Act / Ask / Don't Act** · ✅ 1 vòng feedback + recovery hoàn chỉnh (T6)
- ✅ Đủ 4 loại feedback 2×2 · ✅ ≥1 lớp bằng chứng (T3, T7) · ✅ Rationale gắn với flow

## Hướng dẫn nộp bài
1. **Tên repo đề xuất:** `Day18-Track1-2A202600765-CaoThiThuHa`
2. (Tuỳ chọn) Cấp quyền xem & lấy link GitHub Pages để nộp.
