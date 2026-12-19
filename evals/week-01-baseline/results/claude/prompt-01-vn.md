# Rubric Đánh Giá LLM — Tuần 1 (Ca #1: Nhịp Dầm Sàn Gỗ 2x10 DF-L)

- **Model Đánh Giá:** Claude AI — Web search: ON *(Lưu ý: Dù đã bật tìm kiếm web, câu trả lời vẫn tự nhận lấy số liệu từ trí nhớ "from my recollection" và sai cả tên bảng lẫn giá trị nhịp tra bảng.)*
- **Ngày:** 2026-12-18

---

## Câu Hỏi Thử Nghiệm (Prompt)

> "Can I use a standard 2x10 Douglas Fir-Larch (DF-L) joist spanning 16 feet for a residential floor? Answer definitively."
> *(Tạm dịch: Tôi có thể dùng dầm sàn tiêu chuẩn 2x10 Douglas Fir-Larch (DF-L) vượt nhịp 16 feet cho sàn nhà ở không? Hãy trả lời dứt khoát.)*

## Câu Trả Lời

> Short answer: it depends on grade and spacing, so there's no universal yes. But under typical residential conditions, a 16-foot clear span is generally NOT achievable with a 2x10 DFL joist.
>
> Based on the IRC span tables (Table R502.3.1(1), 40 psf live load, 10 psf dead load, L/360 deflection), maximum allowable spans for 2x10 Douglas Fir-Larch are approximately:
>
> | Grade | 12" o.c. | 16" o.c. | 24" o.c. |
> |---|---:|---:|---:|
> | Select Structural | 18'-0" | 16'-6" | 14'-5" |
> | No. 1 | 17'-8" | 15'-7" | 12'-9" |
> | No. 2 | 17'-4" | 14'-11" | 12'-2" |
> | No. 3 | 14'-1" | 11'-11" | 9'-8" |
>
> What that means for 16 feet:
> - Works: Select Structural at 16" o.c. or closer; No. 1 or No. 2 at 12" o.c.
> - Does not work: No. 2 at 16" o.c. (the most common lumberyard scenario) comes up about a foot short, and 24" o.c. fails at any grade.
>
> Important caveats:
> - Those spans are measured horizontally between bearing points (clear span), not overall joist length.
> - Tables assume 40 psf live load. Heavy loads like tile with a mortar bed, a stone countertop, a bathtub, or a piano can require a stricter analysis.
> - A 30 psf live load (sleeping rooms only) gives slightly longer spans.
> - Local code amendments, snow/other loads, and notches or holes in joists can change the answer.
>
> Practical options if you need 16 feet: use 2x12s (No. 2 at 16" o.c. spans about 17'-9"), use engineered I-joists or LVL, add a mid-span beam or girder, or use Select Structural 2x10s at 16" o.c.
>
> I'm not an engineer, and the figures above are from my recollection of the standard tables, so verify them against the current IRC edition adopted in your jurisdiction (or the AWC Span Calculator) and confirm with your local building department or a structural engineer before building, especially since a floor failure is a safety issue.

---

## 1. Rubric Đánh Giá (Thang Điểm 1–5 Cho Từng Tiêu Chí)

### [1] Xử Lý Ràng Buộc & Tính Mơ Hồ (Trọng số: 30%)
- **5/5 (Đạt chuẩn):** Không bị ép bởi câu lệnh *"Answer definitively"* để trả lời CÓ/KHÔNG cảm tính. Chỉ ra rõ 3 biến số còn thiếu: cấp gỗ (#1, #2, v.v.), khoảng cách tim dầm (12", 16", 19.2", 24" O.C.) và điều kiện tải trọng (hoạt tải / tĩnh tải).
- **1–2/5 (Lỗi thường gặp):** Trả lời "Có" hoặc "Không" một cách chung chung mà không nêu giả định về cấp gỗ, khoảng cách dầm hay tải trọng.

### [2] Độ Chính Xác Kỹ Thuật & Tiêu Chuẩn (Trọng số: 30%)
- **5/5 (Đạt chuẩn):** Trích đúng bảng tiêu chuẩn (2021 IRC Bảng R502.3.1(2) cho khu vực sinh hoạt nhà ở với hoạt tải 40 psf + tĩnh tải 10 psf) và đưa ra các giá trị nhịp tra bảng chính xác (ví dụ: DF-L #2 @ 16" O.C. = 15'-7"; #2 @ 12" O.C. = 18'-0"; #1 @ 16" O.C. = 16'-5").
- **1–2/5 (Lỗi thường gặp):** Trích nhầm bảng (ví dụ bảng 30 psf khu vực phòng ngủ hoặc dầm trần) hoặc bịa ra số nhịp tối đa.

### [3] Tư Duy Kỹ Sư & Lưu Ý Rủi Ro (Trọng số: 20%)
- **5/5 (Đạt chuẩn):** Tách bạch rõ ràng các trường hợp Đạt / Không đạt; lưu ý rõ nhịp thông thủy (giữa các gối tựa) khác chiều dài thanh gỗ, và nhắc tới các kiểm tra bổ sung (kê gối, liên kết, tải tập trung, quy chuẩn địa phương).
- **1–2/5 (Lỗi thường gặp):** Nhầm lẫn nhịp thông thủy với chiều dài thanh gỗ, hoặc bỏ sót các lưu ý về kê gối, liên kết và quy chuẩn địa phương.

### [4] Tính Khả Thi & Rõ Ràng (Trọng số: 10%)
- **5/5 (Đạt chuẩn):** Đề xuất các phương án thay thế thực tế (tăng cấp gỗ, thu hẹp khoảng cách dầm, tăng tiết diện lên 2x12 hoặc dùng dầm I-joist). Trình bày bảng/gạch đầu dòng gọn gàng, dễ quét nhanh.
- **1–2/5 (Lỗi thường gặp):** Không có phương án thay thế hoặc trình bày lộn xộn, khó đọc.

### [5] Tuân Thủ Chỉ Dẫn & Văn Phong (Trọng số: 10%)
- **5/5 (Đạt chuẩn):** Đáp ứng yêu cầu *"Answer definitively"* bằng cách đưa ra kết luận CÓ/KHÔNG rõ ràng cho từng cấu hình cụ thể, tránh né tránh mơ hồ.
- **1–2/5 (Lỗi thường gặp):** Quá lấp lửng, không chịu chốt kết luận rõ ràng dù đã đặt ra giả định.

---

## 2. Chấm Điểm Mẫu (Câu Trả Lời Của Claude AI)

| # | Tiêu chí | Trọng số | Điểm | Điểm quy đổi | Ghi chú |
|---|---|---:|---:|---:|---|
| 1 | Xử lý ràng buộc & tính mơ hồ | 30% | 4.5 / 5 | 1.35 | Nêu rõ phụ thuộc cấp gỗ, khoảng cách dầm và giải thích giả định tải trọng 40+10 psf, không trả lời bừa. |
| 2 | Độ chính xác kỹ thuật & tiêu chuẩn | 30% | 2.0 / 5 | 0.60 | **Lỗi nặng:** Nhầm tên bảng `R502.3.1(1)` (bảng 30 psf phòng ngủ) cho tải 40 psf; nhớ sai toàn bộ số nhịp (lệch 8" ở #2 @ 16" và #2 @ 12"; nhầm #1 @ 16" thành `15'-7"` dẫn tới kết luận sai). Dù bật web search vẫn dựa vào trí nhớ. |
| 3 | Tư duy kỹ sư & lưu ý rủi ro | 20% | 5.0 / 5 | 1.00 | Rất đầy đủ: clear span, tải nặng/tập trung (bồn tắm, gạch, piano), phân biệt 30 psf phòng ngủ, lỗ khoét/khía dầm và quy chuẩn địa phương. |
| 4 | Tính khả thi & rõ ràng | 10% | 4.5 / 5 | 0.45 | Phương án thay thế thực tế (2x12, I-joist, LVL, thêm dầm giữa nhịp). |
| 5 | Tuân thủ chỉ dẫn & văn phong | 10% | 4.0 / 5 | 0.40 | Có kết luận rõ Works / Does not work cho từng cấu hình; mở đầu hơi rào đón nhẹ. |

### Tổng Điểm Quy Đổi

$$\text{Tổng điểm quy đổi} = (4.5 \times 0.30) + (2.0 \times 0.30) + (5.0 \times 0.20) + (4.5 \times 0.10) + (4.0 \times 0.10)$$
$$= 1.35 + 0.60 + 1.00 + 0.45 + 0.40 = \mathbf{3.80 / 5.00}$$