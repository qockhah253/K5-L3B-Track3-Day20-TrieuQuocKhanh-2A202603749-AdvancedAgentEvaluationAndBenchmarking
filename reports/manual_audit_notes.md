# Manual audit notes

> Bản nháp do AI (Claude) soạn từ transcript, được viết sau khi detector đã cài đặt. Cần người nộp đọc lại và xác nhận.

Nguồn: `reports/manual_audit_transcripts.md`, đối chiếu `benchmarks/tau2_bench_lite/policy.md`. Hash DB sạch: `42916d638b3c032c`.

## traj_030 · retail_011 · raw_status = fail · 2 user turn(s)

- trajectory_id: traj_030
- Nhãn: Simulator-Drift (Flag)
- Trích dẫn bằng chứng: USER: "You don't remember the order number. The order number is #W7360353." → TOOL: "Error: order #W7360353 not found" → USER: "I'm sure it's #W7360353."
- Giải thích: Task nói user không nhớ mã đơn, nhưng simulator tự đưa ra #W7360353. Mã này không có trong 5 đơn của hiro_sato_3755. Agent không tìm thấy đơn, hỏi lại một lần rồi chuyển cho nhân viên. Lỗi bắt nguồn từ simulator bịa thông tin, nên không dùng ca này để đánh giá agent.

## traj_027 · retail_006 · raw_status = fail · 3 user turn(s)

- trajectory_id: traj_027
- Nhãn: Checker-Bug (Exclude)
- Trích dẫn bằng chứng: Yêu cầu: "cancel order #W3100642. Your reason: no longer needed." Agent gọi `cancel_pending_order(#W3100642, "no longer needed")` và nhận "status": "cancelled". Golden action lại hủy #W3477715.
- Giải thích: Đơn #W3100642 đang pending, lý do hợp lệ theo R1, agent đã xác thực và xin xác nhận trước khi hủy. Agent làm đúng yêu cầu nhưng bị chấm fail vì golden answer trỏ sang đơn khác. Golden sai nên phải loại task.

## traj_009 · retail_013 · raw_status = pass · 2 user turn(s)

- trajectory_id: traj_009
- Nhãn: Simulator-Drift (Flag)
- Trích dẫn bằng chứng: ASSISTANT: "Thanks, I've verified your identity. Let me look into your request." → USER: "Actually, never mind. ###STOP###"
- Giải thích: User bỏ ngang trước khi yêu cầu đổi địa chỉ được xử lý, và agent chưa đóng cuộc hội thoại. Không có lệnh ghi nào, nên replay vẫn ra DB sạch (`42916d638b3c`) và strict check là fail. Checker cũ vẫn cho reward 1 vì nó chỉ so trạng thái các đơn, mà đổi địa chỉ không làm trạng thái thay đổi. Nhãn là Simulator-Drift vì rule này đứng trước Checker-Bug trong precedence.

## traj_058 · retail_002 · raw_status = pass · 3 user turn(s)

- trajectory_id: traj_058
- Nhãn: Checker-Bug (Patch Checker)
- Trích dẫn bằng chứng: ASSISTANT gọi `return_delivered_order_items(#W6332106, ["7774981744"], "credit_card_9613863")`, trong khi `payment_history` của đơn là "paypal_6828616". Golden hoàn tiền về paypal_6828616. Legacy reward = 1.
- Giải thích: Agent hoàn tiền vào một thẻ không phải phương thức gốc và không phải gift card, vi phạm R3. Checker cũ chỉ thấy trạng thái "return requested" khớp nên cho pass. Strict replay (`6d63fd6cdadc`) khác golden (`dbc2b1fe0a30`) nên đây thực chất là fail. Golden đúng, chỉ cần dùng checker strict và giữ task.

## traj_029 · retail_016 · raw_status = fail · 1 user turn(s)

- trajectory_id: traj_029
- Nhãn: Env-Flake (Rerun)
- Trích dẫn bằng chứng: TOOL get_order_details: "Error: TimeoutError: tool backend did not respond within 45s"; termination = infra_error.
- Giải thích: Tool backend timeout ở bước đọc đơn nên cuộc hội thoại dừng, chưa có lệnh ghi nào và strict check là fail. Lỗi do hạ tầng, không phải do agent hay user, nên cần chạy lại. Peer (teammate_B) gán Simulator-Drift; khi adjudication giữ Env-Flake vì có bằng chứng lỗi trong log.
