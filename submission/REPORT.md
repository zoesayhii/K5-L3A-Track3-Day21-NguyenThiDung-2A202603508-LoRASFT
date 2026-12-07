# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thị Dung (cá nhân) · Máy: Colab T4 (train, compare, export); CPU local cho mask audit · Adapter: live do tôi tự train trên Colab
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenThiDung-2A202603508-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Google Drive · lab21](https://drive.google.com/drive/folders/1HNLOYS_Cd67uSYQ24cXer5mshOx80VyX?usp=sharing) (adapter `n21-lora` + file GGUF) · Công cụ AI đã dùng: Claude Code (hỗ trợ chạy lệnh, đọc lỗi, soạn nháp báo cáo)

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) được tính loss: 37/1194 token (3.1%) ở row mẫu A-0002. System prompt, câu hỏi user, các lượt trước và mọi tool result bị loại. Tool result là lời của database chứ không phải của model; nếu train lên đó, model học cách tự bịa observation.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch (10,092,544 tham số train, 1.67%) · rows: 1040 (từ 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → mỗi quyết định một dòng; tách theo `task_id`) · thời gian: 11.1 phút trên T4.
Loss cuối xuống 0.0042, chỉ cho thấy model đã khớp gần hết dữ liệu train, không nói gì về việc làm đúng task trên dev. Vì vậy tôi không chọn adapter theo loss mà kết luận bằng pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.2667 (≈ 0.27) | 13283 |
| adapted | zero | 0.9333 (≈ 0.93) | 3447 |
| *(tham khảo: base zero)* | zero | 0.0667 | 16631 |
| regression: contract còn lại (SQL) | base → adapted | 0.1667 → 0.2333 | |

Kết luận: Trên contract A (tool-call), adapter thắng prompt tốt nhất của base (few-shot) rõ rệt: pass^3 0.2667 → 0.9333, và tốn ít token hơn khoảng 3.9 lần cho mỗi task giải được (13283 → 3447), vì adapted không cần 4 ví dụ trong prompt. Contract B (SQL, không được train) không bị hỏng: pass^3 tăng nhẹ 0.1667 → 0.2333 (+0.0666). Với số task nhỏ, mức tăng này có thể chỉ là nhiễu, nên tôi chỉ kết luận là không thấy regression.
Bước 3 chạy với `--batch 4` (mặc định 16 bị OOM trên T4). Batch chỉ ảnh hưởng tốc độ, không đổi task IDs hay k.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task đầu, tính lại từ `trials` của `adapted-tool-zero.json`) | — | 0.9667 |
| n21-f16.gguf (`results/export-n21-f16.json`, 30 task, k = 3) | 1198.2 | 0.9 |
| Q8_0 / Q4_K_M | chưa chạy lại | chưa có |

GGUF f16 chạy qua `llama-server --jinja` trên 30 task dev đầu: pass^3 0.9667 → 0.9 (pass^1 0.9667). Trên 30 task, mức giảm này tương ứng 2 task, nên chưa đủ để kết luận export làm mất điểm hay chỉ là nhiễu của temperature 0.7. Log export báo "chat template stored in GGUF: yes (4168 chars)" và bản quantize nặng 372.65 MiB. Tuy vậy, round-trip của Q8_0 / Q4_K_M chưa chạy xong vì llama-server rất chậm (f16 mất 2011 s), nên chưa có `results/export.json` tổng hợp.

## 5 · Điều chúng tôi chưa chắc
- Một seed, một lần train, k = 3, dev 60 task tool (180 episode). Khoảng tin cậy của pass^k còn rộng, nhất là mức tăng nhỏ trên SQL.
- Bước 1 chạy trên CPU local, bước 2–3 trên Colab T4. Khác máy nên token/thời gian chỉ so được trong cùng bước.
- Round-trip export mới có f16 trên 30 task (§4), chưa có Q8_0 / Q4_K_M.
- Chưa thử many-shot cho base (`--many`), nên baseline là tốt nhất trong zero/few, chưa phải trong mọi cách prompt.
