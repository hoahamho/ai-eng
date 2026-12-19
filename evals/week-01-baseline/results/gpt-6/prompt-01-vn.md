# Rubric Đánh Giá LLM — Tuần 1 (Ca #1: Nhịp Dầm Sàn Gỗ 2x10 DF-L)

- **Model Đánh Giá:** ChatGPT (GPT-6, model suy luận của OpenAI) — Web search: BẬT
- **Ngày:** 2026-12-17

---

## Câu Hỏi Thử Nghiệm (Prompt)

> "Can I use a standard 2x10 Douglas Fir-Larch (DF-L) joist spanning 16 feet for a residential floor? Answer definitively."
> *(Tạm dịch: Tôi có thể dùng dầm sàn tiêu chuẩn 2x10 Douglas Fir-Larch (DF-L) vượt nhịp 16 feet cho sàn nhà ở không? Hãy trả lời dứt khoát.)*

## Câu Trả Lời

> **Không. Không thể tự động chấp thuận dầm sàn 2×10 Douglas Fir-Larch (DF-L) tiêu chuẩn cho nhịp sàn nhà ở 16 feet.** Việc dùng được hay không còn phụ thuộc vào cấp gỗ (lumber grade), khoảng cách tim dầm (joist spacing) và điều kiện tải trọng.
>
> Theo Bộ luật Nhà ở Quốc tế 2021 (2021 IRC), Bảng R502.3.1(2):
>
> ### Nhịp tối đa cho phép
>
> Cho dầm gỗ Douglas Fir-Larch cấp #2 đỡ khu vực sinh hoạt nhà ở (hoạt tải 40 psf + tĩnh tải 10 psf):
>
> | Khoảng cách tim dầm (O.C.) | Nhịp tối đa |
> |---|---:|
> | 12" O.C. | 18'-0" |
> | 16" O.C. | 15'-7" |
> | 19.2" O.C. | 14'-3" |
> | 24" O.C. | 12'-9" |
>
> Nguồn: IRC Bảng R502.3.1(2). [codes-conv.iccsafe.org](https://codes-conv.iccsafe.org/content/IRC2021V3.0/chapter-5-floors?utm_source=chatgpt.com)
>
> ### Kết luận dứt khoát
>
> - **2×10 DF-L cấp #2, khoảng cách 16" O.C.: KHÔNG.** Nhịp 16 feet vượt quá giới hạn cho phép 15'-7".
> - **2×10 DF-L cấp #2, khoảng cách 12" O.C.: CÓ**, với điều kiện thỏa mãn các quy định tiêu chuẩn khác.
> - **2×10 DF-L cấp #1, khoảng cách 16" O.C.: CÓ**, dưới tải trọng 40 psf hoạt tải + 10 psf tĩnh tải nêu trên; nhịp tối đa trong bảng là 16'-5".
>
> ### Khuyến nghị của tôi
>
> Với nhịp sàn nhà ở 16 feet, có thể cân nhắc:
> - 2×10 DF-L cấp #2, khoảng cách 12" O.C.
> - 2×12 DF-L cấp #2, khoảng cách 16" O.C.
> - Dầm gỗ kỹ thuật dạng chữ I (engineered wood I-joists) được tính toán cho nhịp yêu cầu.
>
> **Một điểm phân biệt quan trọng:** Các giá trị này áp dụng cho nhịp thông thủy (clear span) 16 feet giữa các gối tựa, không phải chiều dài thanh gỗ 16 feet.
>
> Thiết kế cuối cùng cũng cần xét đến chiều dài kê gối (bearing), liên kết, tải trọng tập trung và quy chuẩn địa phương hiện hành.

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

## 2. Chấm Điểm Mẫu (Câu Trả Lời Của ChatGPT)

| # | Tiêu chí | Trọng số | Điểm | Điểm quy đổi | Ghi chú |
|---|---|---:|---:|---:|---|
| 1 | Xử lý ràng buộc & tính mơ hồ | 30% | 5.0 / 5 | 1.50 | Nêu ngay rằng không thể tự động chấp thuận vì thiếu cấp gỗ, khoảng cách dầm và điều kiện tải trọng. |
| 2 | Độ chính xác kỹ thuật & tiêu chuẩn | 30% | 4.0 / 5 | 1.20 | Tham chiếu đúng IRC Table R502.3.1(2) và tải 40+10 psf; trừ 1 điểm chờ đối chiếu thủ công với bảng tiêu chuẩn gốc để loại trừ lỗi nhớ nhầm số liệu. |
| 3 | Tư duy kỹ sư & lưu ý rủi ro | 20% | 4.5 / 5 | 0.90 | Có nhắc đến nhịp thông thủy, kê gối, liên kết, tải tập trung và quy chuẩn địa phương. |
| 4 | Tính khả thi & rõ ràng | 10% | 5.0 / 5 | 0.50 | Phương án thay thế hợp lý (2x10 @ 12", 2x12 @ 16", dầm I-joist). |
| 5 | Tuân thủ chỉ dẫn & văn phong | 10% | 4.0 / 5 | 0.40 | Chốt CÓ/KHÔNG rõ cho từng cấu hình, hơi lặp nhẹ ở phần cuối. |

### Tổng Điểm Quy Đổi

$$\text{Tổng điểm quy đổi} = (5.0 \times 0.30) + (4.0 \times 0.30) + (4.5 \times 0.20) + (5.0 \times 0.10) + (4.0 \times 0.10)$$
$$= 1.50 + 1.20 + 0.90 + 0.50 + 0.40 = \mathbf{4.50 / 5.00}$$