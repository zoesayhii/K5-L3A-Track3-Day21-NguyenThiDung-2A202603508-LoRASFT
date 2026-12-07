# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ quyết định cuối của dòng (`<tool_call>` gọi `assign_vehicle` cùng `<|im_end|>`) được tính loss, tức 37/1194 token (3.1%). System prompt, câu hỏi của người dùng, các lượt gọi tool trước đó và mọi tool result đều chỉ là context.
Tool result bị loại khỏi loss vì đó là dữ liệu do thế giới (database) trả về, không phải do model sinh ra. Nếu train lên phần này, model sẽ học cách tự bịa observation thay vì gọi tool rồi đọc kết quả thật.
Nếu dùng mode `everything` (1194/1194 token), phần lớn gradient sẽ dồn vào việc học thuộc system prompt, schema tool và các tool response. Tín hiệu từ quyết định cần học chỉ còn khoảng 3%, nên model dễ "nói thay" cho môi trường khi chạy thật.
Prompt lúc inference là prefix của text lúc train (True), nên train và eval nhìn thấy cùng một định dạng. Ngược lại, nếu render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng, vì chat template của Qwen3 xử lý khối `<think></think>` ở các lượt cũ khác với lượt đang sinh. Đó là lý do pipeline tách mỗi quyết định thành một dòng riêng.
