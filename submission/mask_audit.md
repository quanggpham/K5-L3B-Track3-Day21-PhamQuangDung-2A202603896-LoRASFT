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

Chỉ 37/1194 token (3.1%) mang loss, đúng bằng lời gọi `assign_vehicle` ở quyết định 3/4 và `<|im_end|>`, nên model học cả việc chọn tool lẫn lúc dừng. Kết quả của `find_vehicles` (XL-89, XL-87) bị loại vì đó là dữ liệu môi trường trả về; nếu học nó, model có thể tự bịa ra xe thay vì gọi tool. Mode `all-assistant` tính 106 token, gồm cả các lời gọi trước vốn đã có dòng training riêng. Mode `everything` tính cả 1194 token, nên phần lớn loss rơi vào system prompt, lời người dùng và kết quả tool thay vì vào quyết định. Khi render cả trajectory một lần, chỉ 1/4 lượt có prompt inference đúng là prefix, vì vậy lab tách mỗi quyết định thành một dòng.
