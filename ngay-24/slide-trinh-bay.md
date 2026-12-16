# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ ChấmNhanh với 5 trung tâm trong 3 tháng, giá 3.900.000 đồng/tháng gồm 600 bài và 5.500 đồng mỗi bài vượt mức: NPV cơ sở +3.513,1 triệu đồng nhưng kịch bản xấu −3.233,8 triệu đồng. Chỉ mở rộng sau khi có doanh thu thực thu và tỷ lệ rời bỏ của nhóm thử nghiệm.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | +3.513,1 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −3.233,8 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Doanh thu bình quân giảm 20% làm NPV giảm 2.906,2 triệu đồng, mạnh nhất trong bảng độ nhạy; đối tác có thể mặc cả và khách dùng nhiều có thể bỏ đi. Nếu chỉ còn khách thường, NPV còn −57,7 triệu đồng. Mức chia đối tác hiện 20%, trần theo mô hình 39,3%; đây là ngưỡng tính toán chứ chưa phải bằng chứng đối tác chấp nhận.

**Luật:** NẾU doanh thu bình quân dưới 3.950.400 đồng/trung tâm/tháng TRONG 2 tháng liên tiếp trên ít nhất 5 trung tâm thử nghiệm, THÌ dừng ký khách mới, phỏng vấn khách và thiết kế lại gói giá. KHÔNG THÌ không giảm giá hàng loạt hoặc mở rộng trước khi đo doanh thu thực.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
