# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ trong 6 tháng với 15 trung tâm, giá 3.900.000 đồng/tháng gồm 600 bài, phí vượt 5.500 đồng/bài, bán qua đối tác (chia 20%), vì kịch bản cơ sở có NPV 3.513 triệu và biên gộp 68,9%, nhưng kịch bản xấu hết tiền tháng 17 nên cần kiểm chứng tỷ lệ rời bỏ trước khi mở rộng. Điều kiện mở rộng: sau 6 tháng, churn thực tế dưới 5% và biên gộp trên 60%.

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
| NPV 24 tháng | 3.513,1 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.233,8 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 tháng | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất: **doanh thu bình quân giảm** — khi giảm 20%, NPV giảm 2.906 triệu (mạnh nhất trong bảng độ nhạy). Doanh thu hiện 5,21 triệu/khách/tháng, mức hoà vốn 3,95 triệu (cách -24,2%). Đặc biệt nếu khách dùng nhiều (trung tâm lớn) bỏ đi, NPV giảm 3.571 triệu vì 55% doanh thu phụ thuộc nhóm này.

Luật xử lý: NẾU tỷ lệ rời bỏ vượt 6%/tháng TRONG 2 tháng liên tiếp trên ít nhất 10 trung tâm, THÌ dừng mở rộng, tập trung giữ chân khách hiện tại. KHÔNG THÌ không giảm giá gói cố định để kéo thêm khách mới.

Mức cảnh báo theo dõi: doanh thu bình quân hoà vốn 3.950.400 đồng (cách -24,2%); biên gộp hoà vốn 44,7%; chi phí có khách tối đa 16,45 triệu (+135%); khách mới tối thiểu 5,3 (-47,4%).

## Link slide của nhóm (nếu có)

