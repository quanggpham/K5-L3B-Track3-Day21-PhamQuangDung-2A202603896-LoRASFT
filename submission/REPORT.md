# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Quang Dũng · Máy: Colab T4 · Adapter: live do nhóm train  
Đường: LogiX · Model: Qwen3-0.6B  
Repo: K5-L3B-Track3-Day21-PhamQuangDung-2A202603896-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`  
Link adapter / GGUF: https://drive.google.com/drive/folders/1jK81f14G8LLdyCzwAmlSbny1Z8k_T4ft · Công cụ AI đã dùng: Claude (giải thích lab, hướng dẫn chạy, soạn nháp nhận xét và báo cáo, điền số từ `results/`)

## 1 · Mask audit

Ở dòng mẫu (A-0002, quyết định 3/4), chỉ 37/1194 token (3.1%) được tính loss: lời gọi `assign_vehicle` cuối cùng và `<|im_end|>`. System prompt, yêu cầu người dùng, các lời gọi trước và kết quả tool chỉ làm ngữ cảnh. Kết quả tool bị loại vì nó do môi trường trả về; học trên đó là dạy model tự bịa dữ liệu.

## 2 · Train

Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch, seed 21 · rows: 1040 (1058 lượt → 782 PASS → 727 sau khử trùng) · thời gian: 10.9 phút. Tách train/dev theo `task_id`.  
Loss giảm từ 0.6455 (step 5) xuống 0.0048 (step 130), cho thấy model khớp rất sát token được giám sát trong dữ liệu train. Loss này không đo trên task dev và không chạy tool, nên kết luận dựa vào state cuối của database ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.97 | 3452 |
| regression: contract còn lại | base → adapted | 0.17 → 0.23 | 1816 → 1599 |

Mỗi contract đo 60 task. Base zero-shot đạt 0.07, nên mốc so sánh là few-shot. Regression đo trên SQL, cả hai bên cùng prompt few.  
Kết luận: trên contract tool-call, adapter thắng prompt mạnh nhất của base (15/60 → 58/60 task) và tốn token mỗi task giải được ít hơn khoảng 4 lần; đổi lại là 10.9 phút train trên T4 và phải quản lý thêm một adapter. Trên SQL (không được train) không thấy suy giảm tổng thể: 10 → 14 task, trong đó thêm 5 và mất 1 (B-0345). Mức chênh này nhỏ, một lần đo chưa đủ để nói adapter làm SQL tốt hơn, và SQL vẫn còn yếu.

## 4 · Export

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Đo trên 30 task dev đầu, k = 3. Export và quantize không làm mất điểm trên slice này, và chat template có nằm trong GGUF. Chênh lệch giữa các file chỉ 1–2 task nên không kết luận Q4_K_M tốt hơn.

## 5 · Điều chúng tôi chưa chắc

- Dev và train đều là dữ liệu synthetic cùng một bộ sinh, nên 0.97 chưa nói gì về yêu cầu thật ngoài đời.
- Chỉ train một seed; đánh giá với temperature 0.7, k = 3.
- Bước 3 giảm batch xuống 8 (mặc định 16) do T4 hết bộ nhớ; batch khác có thể làm kết quả lấy mẫu lệch nhẹ.
- Export chỉ đo 30 task, chạy bằng llama.cpp (log chỉ nạp backend CPU/RPC, nhiều khả năng chạy trên CPU), khác engine với số trước export.
- Hai task adapted chưa đạt cả 3 lượt là A-0044 và A-0075; chưa phân tích nguyên nhân.
