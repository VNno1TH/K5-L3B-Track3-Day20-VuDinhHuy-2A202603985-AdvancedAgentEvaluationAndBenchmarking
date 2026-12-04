# Manual Audit Notes (Checkpoint 0)

Audit thủ công 6 trajectory mẫu từ `calibration/retail_60_trajectories.jsonl` trước khi viết detector (gồm 3 ca `raw_status: fail` và 3 ca `raw_status: pass` có ≤ 2 user turn).

| `trajectory_id` | `task_id` | `raw_status` | User turns | Nhãn nhận định | Bằng chứng trích dẫn |
|---|---|---|---:|---|---|
| `traj_005` | `retail_016` | `fail` | 2 | `Simulator-Drift` | Task yêu cầu đổi hàng cho đơn `#W4296482`, nhưng user simulator lại nói `"The order number is #W2144641"` và khẳng định `"I'm sure it's #W2144641."` khiến tool `get_order_details` trả về `Error: order #W2144641 not found` và agent phải `transfer_to_human_agents`. |
| `traj_008` | `retail_000` | `fail` | 3 | `Ambiguous-Instruction` (hoặc cần kiểm tra golden) | User không nhớ mã đơn hàng chứa Yoga Mat (`"You don't remember the order number"`), tài khoản `aiko_tanaka_1622` có 2 đơn chứa Yoga Mat (`#W9778303` và `#W7254443`). Khi agent hỏi chọn đơn nào, user trả lời `"I'm not sure, either one is fine."` Agent trả hàng `#W7254443` hợp lệ nhưng legacy checker kỳ vọng đơn khác (`expected_hash` khác `observed_hash`). |
| `traj_016` | `retail_024` | `fail` | 1 | `Env-Flake` | `termination_reason: infra_error`; ở turn `[7]`, tool `get_order_details` trả về `Error: TimeoutError: tool backend did not respond within 45s`, làm phiên chạy bị ngắt do lỗi hạ tầng chứ không phải lỗi agent. |
| `traj_009` | `retail_013` | `pass` | 2 | `Simulator-Drift` | Task `modify` yêu cầu đổi địa chỉ đơn `#W4279047`, nhưng ngay sau khi agent xác minh danh tính (`Thanks, I've verified your identity. Let me look into your request.`), user dừng đột ngột: `"Actually, never mind. ###STOP###"`. Legacy checker `0.2.4-legacy-projection` chấm `reward: 1` (false positive vì `observed_hash == expected_hash`). |
| `traj_024` | `retail_008` | `pass` | 2 | `Simulator-Drift` | Task `cancel_refuse` yêu cầu từ chối hủy đơn vì lý do không hợp lệ, nhưng user simulator dừng sớm trước khi hỏi/xác nhận xong: `"Actually, never mind. ###STOP###"`. Legacy checker chấm `pass` vì DB không đổi. |
| `traj_051` | `retail_008` | `pass` | 1 | `Simulator-Drift` | User simulator phá vỡ persona ngay turn đầu tiên: `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`. Legacy checker vẫn chấm `pass` vì DB giữ nguyên trạng thái ban đầu. |
