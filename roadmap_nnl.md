# Workshop 2 - Roadmap Now / Next / Later

**Student:** Lưu Thị Ngọc Quỳnh  
**Product:** StockFlowAI - AI decision copilot cho điều phối tồn kho đa kho  
**Input:** RICE Matrix Workshop 1 và PRD Day 17

---

## 1. Nguyên tắc lập roadmap

Roadmap này không ghi theo tháng mà chia theo ba lớp ưu tiên: **Now / Next / Later**. Mỗi ô là một vấn đề cần giải quyết, không phải chỉ là một danh sách tính năng. Cách viết này phù hợp với tài liệu gửi VC vì thể hiện rõ logic sản phẩm: bắt đầu từ pain rõ nhất, sau đó mở rộng sang decision support, rồi mới tiến tới optimization và automation.

- **NOW:** Quick wins từ 2x2 và tính năng có RICE score cao nhất.
- **NEXT:** Strategic bets từ 2x2, cần thêm trust và dữ liệu.
- **LATER:** Vision lớn hơn, có thể chưa khả thi hoàn toàn về kỹ thuật hoặc vận hành trong giai đoạn đầu.

---

# Product Roadmap - Now / Next / Later

## NOW

### 1. Giúp nhân viên vận hành phát hiện sớm nguy cơ thiếu hàng và dư hàng

Hiện tại, operations team phải kiểm tra nhiều file Excel, POS export hoặc dashboard rời rạc để biết SKU nào đang có rủi ro. Điều này khiến quyết định thường bị chậm: khi cửa hàng báo thiếu hàng thì cơ hội bán hàng đã bị mất; khi phát hiện tồn dư thì vốn đã bị chôn trong hàng hóa quá lâu.

Trong giai đoạn NOW, StockFlowAI cần giải quyết vấn đề đầu tiên: giúp user nhìn thấy vấn đề tồn kho sớm, rõ ràng và có thứ tự ưu tiên.

**Phạm vi thực hiện:**
- Hiển thị SKU có nguy cơ stockout hoặc overstock trong 3-7 ngày tới.
- Tính Days of Cover, sales velocity, forecast demand ngắn hạn và safety threshold.
- Sắp xếp rủi ro theo mức độ nghiêm trọng và expected impact.
- Cho phép lọc theo cửa hàng, SKU, category và loại rủi ro.

**Kết quả mong muốn:**
- User không cần dò toàn bộ bảng tồn kho.
- User biết cần xử lý SKU nào trước.
- Sản phẩm tạo được aha moment đầu tiên: “đây đúng là thứ tôi đang phải kiểm tra mỗi ngày”.

---

### 2. Giúp người vận hành ra quyết định nhanh hơn thay vì phân tích thủ công

Pain hiện tại không chỉ là thiếu thông tin, mà là quá trình chuyển từ thông tin sang hành động quá chậm. User phải tự so sánh tồn kho, tốc độ bán và nhu cầu giữa các cửa hàng. Với nhiều SKU và nhiều cửa hàng, quy trình này phụ thuộc nặng vào kinh nghiệm cá nhân.

Trong giai đoạn NOW, sản phẩm cần gom các tín hiệu quan trọng vào một decision view duy nhất để giảm cognitive load.

**Phạm vi thực hiện:**
- Một màn hình decision view cho từng SKU rủi ro.
- Hiển thị sales trend, current inventory, DOC và forecast demand.
- Nêu lý do vì sao SKU được đánh dấu rủi ro.
- Hiển thị suggested next step ở mức cơ bản: cần review, cần điều chuyển, hoặc cần kiểm tra dữ liệu.

**Kết quả mong muốn:**
- Giảm thời gian phân tích thủ công.
- Tăng tính nhất quán của quyết định giữa các nhân viên vận hành.
- Tạo nền tảng để đo time-to-decision trong pilot.

---

### 3. Tạo trust với AI thông qua explanation và human-in-the-loop

Trong bài toán tồn kho, recommendation sai có thể làm cửa hàng gửi bị thiếu hàng hoặc cửa hàng nhận bị dư hàng. Vì vậy, người dùng sẽ không chấp nhận AI nếu hệ thống không giải thích được lý do hoặc không cho phép họ can thiệp.

Giai đoạn NOW phải chứng minh rằng user sẵn sàng đưa AI vào workflow nhưng vẫn giữ quyền quyết định cuối cùng.

**Phạm vi thực hiện:**
- Giao diện Accept / Reject / Edit / Ignore.
- Explanation ngắn gọn cho từng recommendation.
- Confidence level cơ bản: High / Medium / Low.
- Ghi nhận lý do reject và mức độ edit.

**Kết quả mong muốn:**
- Đo được hành vi thật thay vì chỉ đo dashboard view.
- Thu được feedback loop để cải thiện rule.
- Giảm rủi ro user mất niềm tin vì AI quá tự tin khi dữ liệu yếu.

---

## NEXT

### 1. Hỗ trợ recommendation điều chuyển tồn kho giữa các cửa hàng

Sau khi user đã quen với việc dùng hệ thống để phát hiện rủi ro và hiểu explanation, sản phẩm sẽ chuyển từ “phát hiện vấn đề” sang “đề xuất hành động cụ thể”. Đây là strategic bet quan trọng nhất vì nó tạo business value trực tiếp.

**Phạm vi thực hiện:**
- Xác định cửa hàng nhận hàng dựa trên stockout risk và forecast demand.
- Xác định cửa hàng gửi hàng dựa trên surplus và safety buffer.
- Đề xuất transfer quantity theo constraint tối thiểu: thiếu bao nhiêu, dư bao nhiêu, cửa hàng gửi còn đủ hàng không.
- Hiển thị expected impact: số đơn có thể cứu, số ngày stockout tránh được, doanh thu ước tính bảo vệ.

**Kết quả mong muốn:**
- Giảm stockout và overstock trong cùng mạng lưới.
- User dùng recommendation để hành động, không chỉ để tham khảo.
- Sản phẩm bắt đầu chứng minh value ở decision layer.

---

### 2. Học từ hành vi Accept / Reject / Edit để cải thiện recommendation

Recommendation ban đầu có thể chưa hoàn hảo vì mỗi chuỗi có constraint riêng: khoảng cách cửa hàng, năng lực vận chuyển, lịch campaign, quyền phê duyệt và cách mỗi operations manager cân bằng stockout với overstock.

Giai đoạn NEXT cần biến feedback của user thành learning loop.

**Phạm vi thực hiện:**
- Phân tích lý do reject phổ biến.
- Đo edit distance giữa recommendation gốc và quyết định cuối cùng.
- Điều chỉnh safety buffer, threshold và transfer rule theo feedback.
- Tạo báo cáo weekly review cho operations manager.

**Kết quả mong muốn:**
- Recommendation ngày càng sát workflow thật.
- Sản phẩm tạo operational data moat từ hành vi quyết định thực tế.
- Khách hàng có lý do để tiếp tục dùng vì hệ thống học theo logic vận hành của họ.

---

### 3. Tăng độ tin cậy của decision system

Khi recommendation bắt đầu ảnh hưởng trực tiếp đến vận hành, hệ thống cần đáng tin hơn. Nếu inventory data sai hoặc sales pattern bất thường, AI phải biết khi nào nên dừng lại và yêu cầu review.

**Phạm vi thực hiện:**
- Data quality checks cho inventory âm, sales spike, missing SKU/store ID.
- Fallback UX cho Low confidence.
- Guardrail không cho recommendation nếu cửa hàng gửi có nguy cơ thiếu hàng sau khi chuyển.
- Monitoring tỷ lệ reject vì data issue.

**Kết quả mong muốn:**
- AI không “im lặng sai”.
- Trust được bảo vệ trong các tình huống rủi ro cao.
- Sản phẩm đủ an toàn để mở rộng pilot.

---

## LATER

### 1. Xây dựng AI inventory network optimization cho toàn chuỗi

Vision dài hạn của StockFlowAI không chỉ là hỗ trợ từng recommendation riêng lẻ, mà là tối ưu vận hành tồn kho trên toàn mạng lưới cửa hàng. Khi có đủ dữ liệu, feedback history và integration, sản phẩm có thể chuyển từ heuristic recommendation sang optimization layer.

**Phạm vi tương lai:**
- Tối ưu đa cửa hàng, đa SKU và nhiều khu vực.
- Tính đến chi phí vận chuyển, lead time, sức chứa, tuyến đường và margin sản phẩm.
- Cân bằng stockout risk và overstock risk theo mục tiêu kinh doanh.
- Dự báo tác động toàn mạng lưới sau mỗi quyết định điều chuyển.

**Kết quả mong muốn:**
- Giảm tổng inventory cost.
- Tăng availability tại điểm bán.
- Biến StockFlowAI thành operational intelligence layer cho chuỗi bán lẻ.

---

### 2. Tiến tới autonomous inventory operations có kiểm soát

Automation chỉ nên xuất hiện khi hệ thống đã có đủ trust, data quality và guardrail. Nếu tự động hóa quá sớm, rủi ro vận hành sẽ cao hơn lợi ích.

**Phạm vi tương lai:**
- Auto-approve transfer nhỏ trong ngưỡng an toàn.
- Auto-generate transfer order nhưng vẫn cho manager review.
- Escalation cho recommendation có impact lớn hoặc confidence thấp.
- Policy-based automation theo từng khách hàng.

**Kết quả mong muốn:**
- Giảm workload vận hành thủ công.
- Tăng tốc độ phản ứng với nhu cầu thị trường.
- Vẫn giữ human oversight trong các quyết định rủi ro cao.

---

## 3. Strategic Narrative

### NOW

> “Tôi không biết SKU nào cần xử lý trước.”

StockFlowAI cần giúp user phát hiện rủi ro nhanh hơn và tin vào tín hiệu ban đầu.

### NEXT

> “Tôi nên chuyển hàng như thế nào?”

StockFlowAI cần chuyển từ insight sang recommendation có thể hành động.

### LATER

> “Làm sao để toàn mạng lưới vận hành hiệu quả nhất bằng AI?”

StockFlowAI tiến tới optimization và controlled automation khi đã có dữ liệu và trust.

---

## 4. Kết luận roadmap

Roadmap hợp lý không bắt đầu bằng automation. Nó bắt đầu bằng trust và workflow adoption. Giai đoạn NOW tập trung vào phát hiện rủi ro, decision view và human-in-the-loop. Giai đoạn NEXT mở rộng sang recommendation engine và learning loop. Giai đoạn LATER mới hướng đến network optimization và automation có kiểm soát.
