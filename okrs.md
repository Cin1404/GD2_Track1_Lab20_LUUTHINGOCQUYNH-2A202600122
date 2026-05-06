# Workshop 3 - OKRs cho cột NOW

**Student:** Lưu Thị Ngọc Quỳnh  
**Product:** StockFlowAI  
**Quarter focus:** NOW stage trong roadmap

---

## 1. Nguyên tắc viết OKR

OKR này được thiết kế cho một quý đầu tiên của giai đoạn NOW. Objective không dùng từ kỹ thuật như model, API hay latency, mà tập trung vào vấn đề người dùng và tác động vận hành. Key Results có số cụ thể, gồm ba nhóm:

- **KR1 - Leading metric:** đo hành vi sớm của user.
- **KR2 - Lagging metric:** đo outcome vận hành hoặc kinh doanh.
- **KR3 - Quality metric:** đo trust, satisfaction hoặc chất lượng recommendation.

Mục tiêu của quý này không phải build nhiều tính năng, mà chứng minh user thật sự thấy sản phẩm hữu ích trong workflow hằng ngày.

---

# OKR - Quarter 1

## Objective

### Giúp nhân viên vận hành chuỗi bán lẻ phát hiện và xử lý vấn đề tồn kho nhanh hơn, tự tin hơn, không còn phụ thuộc chủ yếu vào Excel và kiểm tra thủ công.

Objective này tập trung vào pain lớn nhất của giai đoạn NOW: user đang mất nhiều thời gian để phát hiện SKU rủi ro, so sánh tồn kho giữa các cửa hàng và tự suy luận nên làm gì tiếp theo. StockFlowAI cần chứng minh rằng một AI decision copilot có thể giảm độ trễ ra quyết định, giúp user hiểu lý do recommendation và tạo đủ trust để họ hành động.

Objective này không nói “xây model forecast”, “tạo dashboard” hay “launch recommendation engine”, vì đó chỉ là output. Điều cần chứng minh là user thật sự ra quyết định nhanh hơn và tự tin hơn.

---

## Key Result 1 - Leading Metric: User Behavior

### KR1: Ít nhất 40% user pilot sử dụng hệ thống tối thiểu 3 ngày mỗi tuần và accept ít nhất 2 recommendation trong vòng 7 ngày.

**Vì sao chọn KR này:**  
Đây là chỉ số hành vi sớm cho thấy sản phẩm có khả năng đi vào workflow thật. Một user chỉ mở dashboard một lần chưa chứng minh được gì. Nhưng nếu user quay lại nhiều ngày trong tuần và accept recommendation lặp lại, điều đó cho thấy họ bắt đầu coi StockFlowAI như một công cụ hỗ trợ quyết định.

**Cách đo:**

```text
Activated user rate = số user accept >= 2 recommendations trong 7 ngày / tổng số user active trong pilot
```

**Định nghĩa user active:**
- Có quyền truy cập pilot.
- Có ít nhất 1 phiên xem recommendation.
- Thuộc nhóm có quyền đề xuất hoặc phê duyệt điều chuyển.

**Tín hiệu tốt:**
- User mở recommendation nhiều hơn một lần.
- User accept hoặc edit rồi accept.
- User không chỉ xem cảnh báo mà có hành động tiếp theo.

**Tín hiệu xấu:**
- User chỉ mở dashboard rồi thoát.
- User luôn quay lại Excel để phân tích lại từ đầu.
- User ignore phần lớn recommendation.

---

## Key Result 2 - Lagging Metric: Operational / Business Outcome

### KR2: Giảm ít nhất 25% median time-to-decision khi xử lý vấn đề tồn kho so với workflow Excel hiện tại.

**Vì sao chọn KR này:**  
Pain hiện tại của user là mất nhiều thời gian để tổng hợp dữ liệu, so sánh giữa các cửa hàng và đưa ra phương án. Nếu StockFlowAI không giảm thời gian ra quyết định, sản phẩm chưa đủ giá trị dù có tạo ra nhiều cảnh báo.

**Cách đo:**
- Đo baseline thời gian xử lý một case tồn kho bằng quy trình cũ.
- Đo thời gian từ lúc user mở recommendation đến lúc Accept / Reject / Edit.
- So sánh median time-to-decision trước và sau pilot.

**Ví dụ baseline:**
- Quy trình cũ: 30 phút để mở file, lọc SKU, so sánh tồn kho, hỏi thêm cửa hàng.
- Với StockFlowAI: 20 phút hoặc ít hơn để review recommendation, đọc explanation và ra quyết định.

**Tín hiệu tốt:**
- User tiết kiệm thời gian ở bước phát hiện vấn đề.
- User không cần mở nhiều nguồn dữ liệu.
- User dùng explanation để ra quyết định nhanh hơn.

**Tín hiệu xấu:**
- User vẫn phải kiểm tra lại toàn bộ Excel.
- Recommendation thiếu context nên không giảm được thời gian.
- Quy trình mới còn phức tạp hơn quy trình cũ.

---

## Key Result 3 - Quality Metric: Trust / Satisfaction

### KR3: Ít nhất 70% accepted recommendations được user đánh giá là “hợp lý” hoặc “hữu ích” sau khi xem explanation.

**Vì sao chọn KR này:**  
Trong bài toán vận hành, recommendation không chỉ cần đúng về mặt số liệu mà còn phải hợp lý trong thực tế. User cần hiểu vì sao AI đề xuất như vậy, liệu cửa hàng gửi còn đủ hàng sau khi chuyển không, và recommendation có phù hợp với constraint vận hành không.

**Cách đo:**
- Sau khi user accept hoặc edit recommendation, hỏi nhanh: “Recommendation này có hợp lý/hữu ích không?”
- Thu thập rating 1-5 hoặc lựa chọn: Hợp lý / Cần chỉnh nhẹ / Không hợp lý.
- Kết hợp với lý do reject/edit để phân tích sâu.

**Tín hiệu tốt:**
- User đánh giá recommendation có lý do dễ hiểu.
- User edit nhẹ thay vì reject thẳng.
- User dùng explanation để trao đổi với store manager hoặc area manager.

**Tín hiệu xấu:**
- User nói recommendation đúng số nhưng không phù hợp thực tế.
- User không hiểu explanation.
- User reject vì không tin dữ liệu hoặc không rõ lý do đề xuất.

---

## 2. Vì sao 3 KR này phù hợp với giai đoạn NOW

| KR | Nhóm metric | Điều đo được | Vì sao quan trọng |
|---|---|---|---|
| KR1 | Leading / Behavior | User có quay lại và hành động không | Chứng minh early adoption và trust ban đầu |
| KR2 | Lagging / Outcome | User có ra quyết định nhanh hơn không | Gắn sản phẩm với operational impact |
| KR3 | Quality / Trust | Recommendation có được xem là hữu ích không | Bảo vệ sản phẩm khỏi việc chỉ tối ưu click hoặc output |

Ba KR này bổ sung cho nhau. KR1 cho biết user có dùng. KR2 cho biết sản phẩm có làm workflow tốt hơn. KR3 cho biết recommendation có đủ chất lượng và đáng tin để tiếp tục mở rộng.

---

## 3. Những metric không sử dụng

Không dùng các metric sau làm KR chính:

- Số feature build xong.
- Số dòng code.
- Số API call.
- Latency model.
- Số recommendation được tạo.
- Số user đăng ký.
- Page views.
- Số dashboard views.
- Forecast accuracy trung bình nếu không gắn với hành động.

**Lý do:**  
Các metric này không chứng minh sản phẩm tạo giá trị thật. Một hệ thống có thể tạo rất nhiều recommendation, nhưng nếu user không accept, không edit hoặc không dùng để ra quyết định, sản phẩm vẫn chưa đạt mục tiêu MVP.

---

## 4. Guardrail cần theo dõi kèm OKR

Để tránh tối ưu sai, cần theo dõi thêm:

- Tỷ lệ recommendation bị reject vì “dữ liệu sai” không vượt quá 20%.
- Không tăng số trường hợp cửa hàng gửi bị thiếu hàng sau điều chuyển.
- Không tạo quá nhiều cảnh báo khiến user bị quá tải.
- Không đưa recommendation high-confidence cho SKU có dữ liệu thiếu hoặc bất thường.

Guardrail này giúp đảm bảo sản phẩm không chỉ được dùng nhiều hơn, mà còn an toàn hơn trong vận hành.

---

## 5. Final Interpretation

Nếu đạt được cả 3 KR trong quý đầu tiên, StockFlowAI có thể chứng minh ba điều quan trọng với nhà đầu tư:

1. User có pain thật và quay lại dùng sản phẩm.
2. Sản phẩm giảm được độ trễ ra quyết định so với workflow Excel.
3. Recommendation đủ hợp lý để tạo trust ban đầu.

Khi đó, team có cơ sở chuyển sang giai đoạn NEXT: xây recommendation engine đầy đủ hơn, learning loop và pilot quy mô lớn hơn.
