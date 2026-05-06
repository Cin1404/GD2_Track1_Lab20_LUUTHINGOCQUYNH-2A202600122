# Workshop 1 - RICE Matrix

**Student:** Lưu Thị Ngọc Quỳnh  
**Product:** StockFlowAI - AI decision copilot hỗ trợ điều phối tồn kho đa kho cho chuỗi bán lẻ  
**Scope:** Chấm 5 tính năng cốt lõi lấy từ PRD Day 17 và MVP boundary.

---

## 1. Bối cảnh sản phẩm

StockFlowAI giải quyết bài toán nhân viên vận hành chuỗi bán lẻ phải ra quyết định điều chuyển hàng hóa hằng ngày trong điều kiện dữ liệu phân tán, tồn kho biến động và nhu cầu không chắc chắn. Điểm đau chính không phải là thiếu dữ liệu, mà là thiếu một hệ thống chuyển dữ liệu bán hàng, tồn kho và dự báo nhu cầu thành quyết định cụ thể: chuyển sản phẩm nào, từ đâu, sang đâu, bao nhiêu và trước thời điểm nào.

Trong MVP, giả định rủi ro nhất là người vận hành có tin, hiểu và thật sự hành động theo gợi ý của AI hay không. Vì vậy, các tính năng được chấm RICE không chỉ xoay quanh model, mà tập trung vào hành vi ra quyết định, trust, explanation và feedback loop.

---

## 2. 5 tính năng cốt lõi

### Feature 1 - Phát hiện sớm nguy cơ thiếu hàng / dư hàng

Hệ thống phát hiện SKU có nguy cơ stockout hoặc overstock trong 3-7 ngày tới dựa trên lịch sử bán hàng, tồn kho hiện tại, tốc độ bán trung bình, forecast demand và ngưỡng tồn kho an toàn.

**Output tối thiểu:** danh sách SKU rủi ro theo cửa hàng, loại rủi ro, mức độ ưu tiên, số ngày còn hàng, lý do cảnh báo.

**Giá trị:** giúp user biết vấn đề nào cần xử lý trước, giảm thời gian kiểm tra Excel và tạo aha moment sớm.

### Feature 2 - Gợi ý điều chuyển tồn kho giữa cửa hàng

Hệ thống đề xuất cụ thể: chuyển từ cửa hàng nào, đến cửa hàng nào, số lượng bao nhiêu và trước ngày nào. Đây là core feature vì nó biến cảnh báo thành hành động vận hành.

**Output tối thiểu:** recommendation có lý do rõ ràng, ví dụ: Store B sắp thiếu trong 2 ngày, Store A dư và vẫn đủ hàng sau khi chuyển.

**Giá trị:** giảm stockout, giảm overstock và tạo business impact trực tiếp.

### Feature 3 - Decision Interface: Accept / Reject / Edit

Giao diện cho phép user chấp nhận, từ chối, chỉnh sửa hoặc bỏ qua từng recommendation, kèm lý do và ghi chú vận hành.

**Output tối thiểu:** event log cho từng recommendation với trạng thái Accepted, Rejected, Edited hoặc Ignored.

**Giá trị:** đo hành vi thật, kiểm chứng trust và tạo feedback loop để cải thiện recommendation.

### Feature 4 - Confidence Score + Explanation

Mỗi recommendation hiển thị mức độ tin cậy, lý do đề xuất và expected impact. Ví dụ: Store B chỉ còn 2.1 ngày tồn kho, Store A còn đủ 18 ngày sau khi chuyển.

**Output tối thiểu:** confidence level, explanation dễ hiểu và tác động dự kiến nếu hành động hoặc không hành động.

**Giá trị:** giúp user hiểu AI, giảm cảm giác black box và tăng khả năng accept.

### Feature 5 - Fallback UX khi dữ liệu thiếu / bất thường

Khi dữ liệu thiếu, tồn kho âm, SKU mới, sales spike hoặc confidence thấp, hệ thống không đưa ra gợi ý quá tự tin mà chuyển sang warning hoặc manual review.

**Output tối thiểu:** trạng thái Low confidence, cảnh báo cần kiểm tra và không ép user hành động.

**Giá trị:** bảo vệ trust, tránh AI im lặng sai và giảm rủi ro vận hành.

---

## 3. Công thức RICE

```text
RICE Score = (Reach x Impact x Confidence) / Effort
```

Trong đó:

- **Reach:** số lượng user hoặc workflow có khả năng dùng trong giai đoạn pilot.
- **Impact:** mức độ tác động lên value cốt lõi, dùng thang 0.25 / 0.5 / 1 / 2 / 3.
- **Confidence:** mức độ chắc chắn với giả định chấm điểm.
- **Effort:** effort triển khai tính theo person-month.

---

## 4. Bảng RICE 5 dòng

| # | Feature | Reach | Impact | Confidence | Effort | RICE Score | Nhận định |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | Phát hiện sớm nguy cơ thiếu/dư hàng | 80 | 2 | 80% | 2 | 64 | Quick win rõ nhất, value cao, effort thấp. |
| 2 | Gợi ý điều chuyển tồn kho giữa cửa hàng | 60 | 3 | 80% | 4 | 36 | Core value dài hạn, impact cao nhưng effort lớn. |
| 3 | Decision Interface: Accept / Reject / Edit | 70 | 2 | 80% | 2 | 56 | Cần để đo hành vi thật và tạo learning loop. |
| 4 | Confidence Score + Explanation | 60 | 2 | 80% | 2 | 48 | Tăng trust, giúp user hiểu recommendation. |
| 5 | Fallback UX khi dữ liệu thiếu / bất thường | 40 | 1 | 80% | 2 | 16 | Guardrail quan trọng nhưng chưa tạo adoption chính. |

---

## 5. Giải thích điểm số

### 5.1. Phát hiện sớm nguy cơ thiếu/dư hàng - Score 64

**Reach = 80** vì gần như mọi nhân viên vận hành đều cần biết SKU nào có nguy cơ thiếu hoặc dư hàng.  
**Impact = 2** vì tính năng này giúp giảm thời gian phân tích và tạo giá trị ngay, nhưng chưa trực tiếp đưa ra phương án điều chuyển đầy đủ.  
**Confidence = 80%** vì pain point Excel thủ công và khó ưu tiên SKU là rất rõ.  
**Effort = 2** vì có thể bắt đầu bằng rule đơn giản như Days of Cover, sales velocity và safety threshold.

### 5.2. Gợi ý điều chuyển tồn kho - Score 36

**Reach = 60** vì không phải user nào cũng đủ quyền ra quyết định điều chuyển, nhưng đây là workflow lõi của operations team.  
**Impact = 3** vì đây là tính năng có business value mạnh nhất: giảm thiếu hàng, giảm tồn dư và bảo vệ doanh thu.  
**Confidence = 80%** vì user có nhu cầu thật, nhưng vẫn có trust risk.  
**Effort = 4** vì cần recommendation logic, rule an toàn cho cửa hàng gửi, ranking và giải thích.

### 5.3. Decision Interface - Score 56

**Reach = 70** vì mọi user pilot cần tương tác với recommendation thông qua Accept / Reject / Edit.  
**Impact = 2** vì tính năng này không tự tạo optimization, nhưng là điều kiện bắt buộc để đo adoption thật.  
**Confidence = 80%** vì workflow human-in-the-loop là phù hợp với giai đoạn MVP.  
**Effort = 2** vì UI và event logging có thể triển khai tương đối nhanh.

### 5.4. Confidence Score + Explanation - Score 48

**Reach = 60** vì phần lớn user sẽ cần explanation trước khi accept.  
**Impact = 2** vì trust là rào cản lớn nhất với AI recommendation trong vận hành.  
**Confidence = 80%** vì explanation giúp user hiểu và kiểm tra nhanh.  
**Effort = 2** vì MVP có thể dùng template explanation và confidence rules đơn giản.

### 5.5. Fallback UX - Score 16

**Reach = 40** vì chỉ một phần recommendation rơi vào trạng thái dữ liệu thiếu hoặc confidence thấp.  
**Impact = 1** vì đây là guardrail, không phải nguồn adoption chính.  
**Confidence = 80%** vì AI system cần biết khi nào không nên trả lời chắc chắn.  
**Effort = 2** vì cần validation rules, warning states và UX copy.

---

## 6. Xếp hạng ưu tiên

| Rank | Feature | Score | Ý nghĩa |
|---:|---|---:|---|
| 1 | Phát hiện sớm nguy cơ thiếu/dư hàng | 64 | Làm trước để tạo aha moment. |
| 2 | Decision Interface | 56 | Cần để đo accept/reject/edit. |
| 3 | Confidence Score + Explanation | 48 | Cần để xây trust. |
| 4 | Gợi ý điều chuyển tồn kho | 36 | Strategic bet có impact cao. |
| 5 | Fallback UX | 16 | Nên tích hợp nhẹ như guardrail. |

---

## 7. 2x2 Value-Effort Matrix

| Nhóm | Tính năng | Lý do |
|---|---|---|
| **Quick Win** | Phát hiện sớm nguy cơ thiếu/dư hàng | Value cao, effort thấp, user thấy lợi ích nhanh hơn Excel. |
| **Quick Win phụ trợ** | Decision Interface | Effort thấp, giúp kiểm chứng hành vi và learning loop. |
| **Strategic Bet** | Gợi ý điều chuyển tồn kho | Impact cao nhất, nhưng cần trust, data quality và logic tốt hơn. |
| **Strategic Bet phụ trợ** | Confidence Score + Explanation | Không phải core engine nhưng rất quan trọng để recommendation được dùng. |
| **Non-starter standalone** | Fallback UX nếu làm như feature riêng | Không nên làm thành initiative độc lập, chỉ nên gắn vào recommendation flow. |

---

## 8. Kết luận ưu tiên

MVP nên bắt đầu bằng **phát hiện sớm nguy cơ thiếu/dư hàng**, kết hợp **decision interface** và **explanation cơ bản**. Sau khi user đã bắt đầu tin, hiểu và có hành vi Accept / Edit, team mới nên đầu tư sâu hơn vào **gợi ý điều chuyển tồn kho** như strategic bet.

Điểm quan trọng là không nên build automation hay optimization phức tạp trước khi chứng minh được rằng user thật sự dùng AI trong workflow vận hành hằng ngày.
