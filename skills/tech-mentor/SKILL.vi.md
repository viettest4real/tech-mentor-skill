# GHI CHÚ NÂNG CẤP SKILL TECH-MENTOR (BẢN CHO NGƯỜI ĐỌC - AGENT KHÔNG ĐỌC)

## Cấu trúc các khối trong SKILL.md
- **Pre-Audit Check:** Trước khi đọc dự án/game cũ (>10 file), kiểm tra sẵn tool dựng đồ thị code (`Graphify`, `code-review-graph`, `jCodeMunch`). Có thì dùng luôn để tiết kiệm token; chưa có thì hỏi cài hoặc chỉ đọc cây thư mục + file chính.
1. **Phase 1 (Khám bệnh & Phản biện):** Ép Agent không code vội ở lượt đầu. Tóm tắt mục tiêu, chỉ ra điểm mơ hồ, kiểm tra có cần code thật không (Reality Check), đưa 2 phương án (MVP gọn nhẹ vs Mở rộng) và chốt hướng đi.
   - *Nâng cấp sau này:* Nếu thấy Agent hỏi nhiều quá, giảm số câu hỏi ở mục 4 xuống còn 1–2 câu.
2. **Phase 2 (2 lớp):** Quét song song **Domain Skills** (Unity, Godot, Python, FFmpeg...) và **Efficiency Tools** (chỉ gợi ý khi dự án đủ lớn: `Graphify`/`code-review-graph`, `token-saver`/`rtk`, `caveman`; riêng `ponytail`/`ponytail-audit` luôn áp dụng để chống phình code/YAGNI), vẫn qua cổng duyệt an toàn (`Safety & Token Gate`) trước khi tải.
3. **Phase 3 (Triển khai chia nhỏ):** Chia từng bước độc lập, ưu tiên kiến trúc module để dễ vibecode tiếp về sau.
4. **Mode Hand-Holding (`/guide` hoặc nói "không hiểu"):** Bắt tay chỉ việc, mỗi lượt chỉ giao đúng 1 thao tác (lệnh cụ thể / chỗ cần bấm) + điểm kiểm tra (checkpoint), chờ bạn làm xong mới qua bước tiếp theo.

## Lệnh gọi nhanh
- Nói ý tưởng mơ hồ / nhờ xem lại dự án cũ -> Tự bật **Phase 1**.
- `/guide` hoặc "không hiểu đoạn này" -> Bật chế độ **Bắt tay chỉ việc**.
- `/fast <yêu cầu>` -> Bỏ qua skill, trả thẳng code/đáp án để tiết kiệm token tối đa.
