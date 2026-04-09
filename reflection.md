
# Individual reflection — Huỳnh Khải Huy (2A202600082)

## 1. Role
UX + Frontend/UI.
Phụ trách thiết kế trải nghiệm người dùng, sketch UI, và triển khai giao diện chatbot trong `/app`.

## 2. Đóng góp cụ thể
- Sketch UI nhanh cho luồng chat trong `/app` (empty state -> hỏi nhu cầu -> gợi ý món -> CTA thêm vào giỏ).
- Thiết kế conversation UX cho 2 nhóm use case chính:
  (1) hỏi món theo dị ứng/khẩu vị,
  (2) gợi ý món theo ngân sách và mức cay.
- Làm frontend cho khung chatbot: message list, input box, quick suggestions, card món gợi ý, nút "Thêm vào giỏ".
- Tinh chỉnh microcopy và trạng thái giao diện (loading, low-confidence, error) để user hiểu khi nào AI "không chắc".

## 3. SPEC mạnh/yếu
- Mạnh nhất: phần failure modes rõ và thực tế, đặc biệt case nguy hiểm nhất là AI trả lời sai về nguyên liệu gây dị ứng nhưng user không nhận ra.
  Nhóm có mitigation cụ thể: grounded theo menu data, fallback "không chắc", nút "Báo sai thông tin".
- Yếu nhất: ROI 3 kịch bản còn hơi "na ná" nhau ở cấu trúc assumption.
  Nếu làm kỹ hơn nên tách bối cảnh vận hành rõ ràng hơn (pilot 1 quán, rollout cụm quán, rollout toàn khu vực) để thuyết phục hơn.

## 4. Đóng góp khác
- Handoff rõ giữa frontend và backend để map dữ liệu trả về vào UI card (tên món, giá, trạng thái còn hàng).
- Review wording trong UI/README/SPEC để tránh over-claim (AI không tự quyết định đặt món, chỉ hỗ trợ tư vấn).

## 5. Điều học được
- UX cho AI product không chỉ đẹp mà phải rõ trạng thái: chắc chắn, không chắc, và cần xác nhận thêm.
- Học được cách để trở nên mạnh mẽ hơn nhờ sức mạnh tình bạn.

## 6. Nếu làm lại
Mình sẽ sketch và prototype UI sớm hơn ngay từ đầu Day05, rồi chốt data contract trước Day06 rồi khuyên nhủ các bạn phải làm theo đó.
Nếu làm vậy, phần frontend trong `/app` sẽ giảm rework và có thêm thời gian polish responsive + empty/error state.

## 7. AI giúp gì / AI sai gì
- **Giúp:** AI hỗ trợ brainstorm layout cho chat screen, wording cho CTA, và gợi ý nhanh các biến thể card UI để test thông qua vibe coding.
- **Sai/mislead:** Một số gợi ý UI nhìn đẹp nhưng không phù hợp dữ liệu thật hoặc khó triển khai nhanh.
  Bài học rút ra: dùng AI để brainstorm ý tưởng, nhưng quyết định cuối phải dựa trên scope, thời gian, và tính khả thi trong `/app`.

