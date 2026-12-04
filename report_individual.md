# Report C-M1 — Vũ Đình Huy-2A202603985

Frozen at `2026-12-04T21:56:42+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `9c44ad16d24c` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.14.4)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak was 12.0 min (<= 15.0 min) and spend $0.00 <= $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).
>
> - **Checker-Bug (`traj_058`, task `retail_002`):** Agent xử lý sai phương thức hoàn tiền (hoặc trạng thái DB sau khi replay cho hash `6d63fd6cda` khác với golden hash `dbc2b1fe0a`), nên `strict_status` là `fail`. Tuy nhiên, legacy checker `0.2.4-legacy-projection` chỉ chiếu một phần trạng thái nên bỏ qua sai khác này và chấm `reward = 1` (`pass`). Với các ca golden answer hợp lệ nhưng legacy checker chấm sai (như `traj_058`), action là `Patch Checker` (dùng strict checker v0.3.1); còn với task có golden answer sai bản chất như `traj_027` (`retail_006`, thiếu golden action cho đơn `#W3100642`), action là `Exclude`.
> - **Simulator-Drift (`traj_005`, task `retail_016`):** Đề bài yêu cầu đổi Yoga Mat trong đơn `#W4296482` của `mei_chen_2439`, nhưng user simulator lại tự bịa ra mã đơn `#W2144641` không tồn tại trong tài khoản (`"The order number is #W2144641"` / `"I'm sure it's #W2144641."`), khiến `get_order_details` báo lỗi và agent buộc phải `transfer_to_human_agents`. Đây là lỗi của user simulator, không phải lỗi năng lực agent, nên được gắn nhãn `Simulator-Drift` (action `Flag`).

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 | 47 | 0.47 | 47 | 0.47 | Total Gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Residual |

![waterfall](reports/waterfall_gap.png)

Run 0 (Local) achieved pass^1 = 0.4300 compared to Run 3 (Ref) pass^1 = 0.9000, a total gap of +47.0 pp (+47 passes). By layer: Δ_Harness = +24.0 pp (+24 passes, 51.1% of gap), Δ_Simulator = +7.0 pp (+7 passes, 14.9% of gap), Δ_Model = +16.0 pp (+16 passes, 34.0% of gap). The largest contributor is Harness (|24| passes), so fixing Harness is priority #1. Against the GV reference (0.9000), the replication residual is +0.0 pp (+0 passes).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.
>
> 1. **Harness / Infra Error (70/95 failures = 73.68%, priority_score = 0.6631):** Nguyên nhân chính là output tool bị truncate (`[truncated by harness]`) làm agent mất thông tin đơn hàng/sản phẩm, dẫn đến kẹt vòng lặp hoặc chạm `max_turns`, cộng với lỗi `429`/infra. Trong N21, sẽ sửa harness (nâng ngưỡng truncation hoặc tóm tắt có cấu trúc giữ nguyên `order_id`/`item_id`/`status`, đồng thời thêm exponential backoff + jitter cho retry). Kỳ vọng giảm mạnh nhóm lỗi này, qua đó kéo `pass^1` (từ `0.4722`) và `pass^4` (từ `0.3333`) tăng lên đáng kể, đồng thời giảm `latency_per_solved_task_sec` (`25.89 s`).
> 2. **Tool Schema / Arg Error (9/95 failures = 9.47%, priority_score = 0.0663):** Agent truyền sai kiểu/thiếu trường khi gọi write tool (ví dụ format `address` dict hoặc `item_ids` 10 chữ số) và không tự phục hồi sau thông báo `"Error: ..."`. Trong N21, sẽ bổ sung ví dụ JSON schema rõ ràng trong `system_prompt_team.md` và thêm hướng dẫn tự sửa tham số khi tool trả về `"Error:"`. Kỳ vọng giảm tỷ lệ lỗi schema về gần 0% và cải thiện `pass^1`, `pass^4` cũng như `cost_per_solved_task_usd` (`$0.0160`).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
