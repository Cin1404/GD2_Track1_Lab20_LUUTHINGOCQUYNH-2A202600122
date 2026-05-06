# Workshop 4 - Dependency Map + Critical Path

**Student:** Lưu Thị Ngọc Quỳnh  
**Product:** StockFlowAI  
**Scope:** Dependencies cho cột NOW trong roadmap

---

## 1. Bối cảnh dependency

Giai đoạn NOW của StockFlowAI tập trung vào phát hiện sớm nguy cơ thiếu/dư hàng, tạo decision view, xây trust với explanation và đo hành vi Accept / Reject / Edit. Trong giai đoạn này, rủi ro lớn nhất không nằm ở việc chọn model AI nào, mà nằm ở những yếu tố bên ngoài có thể làm dự án bị chậm hoặc không validate được.

Vì đây là sản phẩm B2B vận hành tồn kho, các dependency quan trọng nhất là: access dữ liệu, sự tham gia của user pilot, và độ tin cậy của dữ liệu tồn kho. Nếu ba dependency này thất bại, team có thể vẫn build được prototype đẹp, nhưng không chứng minh được giá trị thật.

---

# Dependency 1 - Access dữ liệu bán hàng và tồn kho từ doanh nghiệp

## Dependency

Hệ thống cần dữ liệu tối thiểu để chạy pilot:

- Sales history theo SKU, cửa hàng và ngày.
- Inventory snapshot hiện tại theo SKU và cửa hàng.
- Store ID và SKU ID nhất quán.
- Product master data như category, giá bán hoặc lead time nếu có.
- Dữ liệu tối thiểu 3-6 tháng để tính sales velocity và forecast ngắn hạn.

Nếu không có dữ liệu, StockFlowAI không thể tạo risk detection, không thể tính Days of Cover và không thể đưa recommendation có ý nghĩa.

## Worst-case scenario

Doanh nghiệp mất nhiều tuần để approve data access, hoặc dữ liệu export từ ERP/POS bị sai format, thiếu SKU mapping, thiếu inventory snapshot, không đủ lịch sử bán hàng hoặc không đồng bộ giữa các cửa hàng. Khi đó, team không thể triển khai pilot đúng timeline và không có dữ liệu đủ tin cậy để tạo recommendation.

## Plan B có thể deploy trong 7 ngày

Nếu chưa access được hệ thống thật:

- Dùng CSV export thủ công từ Excel thay vì integration.
- Chạy pilot với snapshot dữ liệu theo ngày.
- Chọn phạm vi nhỏ: 1 category, 5-10 SKU, 3-5 cửa hàng.
- Dùng Wizard-of-Oz: team chuẩn bị recommendation bằng rule/manual nhưng hiển thị trong giao diện như decision copilot.
- Chỉ kiểm chứng trust và decision behavior trước, chưa cần integration hoàn chỉnh.

## Cost của Plan B

**Tiền:** thấp, chủ yếu là chi phí nhân công làm sạch dữ liệu thủ công.  
**Thời gian:** 3-5 ngày để chuẩn hóa CSV, tạo mapping SKU/store và setup pilot nhỏ.  
**Trade-off:** không scale được ngay, nhưng đủ để validate hành vi user và giảm rủi ro build sai.

---

# Dependency 2 - User participation từ operations team

## Dependency

MVP chỉ có giá trị nếu operations team thật sự tham gia pilot:

- User mở hệ thống đều đặn.
- User xem recommendation.
- User Accept / Reject / Edit.
- User giải thích lý do reject hoặc edit.
- Operations manager review tính hợp lý của recommendation.

Nếu user không dùng, team không thể kiểm chứng riskiest assumption: người vận hành có tin và hành động theo AI hay không.

## Worst-case scenario

Operations manager đồng ý pilot nhưng nhân viên vận hành không sử dụng thường xuyên vì workflow quá bận, không muốn thay đổi quy trình, chưa tin AI hoặc vẫn tin Excel hơn. Kết quả là hệ thống có dữ liệu nhưng không có đủ hành vi thật để đánh giá adoption.

## Plan B có thể deploy trong 7 ngày

Nếu không có đủ user pilot:

- Tổ chức usability session 1:1 với từng operations staff.
- Chạy shadow mode: AI tạo recommendation nhưng user chưa cần hành động thật.
- Làm concierge workflow: gửi recommendation qua Google Sheet/Slack/Zalo và yêu cầu user đánh giá.
- Interview trực tiếp sau mỗi phiên: recommendation có hữu ích không, thiếu dữ liệu gì, có đủ trust không.
- Mời operations manager review weekly thay vì chờ adoption tự nhiên.

## Cost của Plan B

**Tiền:** gần như không tăng đáng kể.  
**Thời gian:** 5-7 ngày để tổ chức session, thu feedback và tổng hợp insight.  
**Trade-off:** ít đo được hành vi tự nhiên, nhưng vẫn thu được insight về trust, workflow friction và decision criteria.

---

# Dependency 3 - Độ chính xác và độ tin cậy của dữ liệu tồn kho

## Dependency

Recommendation phụ thuộc mạnh vào inventory accuracy. Nếu tồn kho trên hệ thống sai so với thực tế, AI có thể đề xuất chuyển hàng từ một cửa hàng không thật sự dư hàng, hoặc bỏ sót cửa hàng sắp thiếu hàng.

Các rủi ro phổ biến:

- Inventory snapshot không cập nhật kịp.
- Tồn kho âm hoặc tồn kho ảo.
- POS chưa sync giao dịch mới nhất.
- SKU ID không đồng nhất.
- Sales bằng 0 do stockout nhưng bị hiểu nhầm là không có nhu cầu.
- Dữ liệu promotion hoặc campaign không có trong hệ thống.

## Worst-case scenario

Inventory snapshot giữa ERP/POS và thực tế lệch lớn. User nhận vài recommendation sai trong những ngày đầu, reject vì “dữ liệu không đúng”, mất niềm tin và quay lại Excel. Khi trust đã mất, việc cải thiện model sau đó cũng khó kéo user quay lại.

## Plan B có thể deploy trong 7 ngày

Nếu data quality chưa tốt:

- Chỉ recommend cho SKU có dữ liệu ổn định và confidence cao.
- Gắn nhãn “Needs manual review” cho SKU có tồn kho bất thường.
- Không đưa transfer quantity nếu inventory snapshot không đáng tin.
- Hiển thị warning thay vì recommendation chắc chắn.
- Thêm manual review step của operations manager trước khi user accept.
- Cho phép user đánh dấu “data issue” để tách lỗi dữ liệu khỏi lỗi recommendation logic.

## Cost của Plan B

**Tiền:** thấp.  
**Thời gian:** 2-4 ngày để thêm validation rule, confidence flag và fallback copy.  
**Trade-off:** số recommendation ít hơn, nhưng giữ trust tốt hơn và tránh đưa gợi ý nguy hiểm.

---

# 2. Critical Path cho cột NOW

## Goal của NOW

Kiểm chứng rằng user có thể phát hiện vấn đề tồn kho sớm hơn, hiểu recommendation và bắt đầu hành động dựa trên AI decision copilot.

---

## Task 1 - Thu thập dữ liệu sales và inventory

**Output:** sales history, inventory snapshot, SKU/store mapping.  
**Blocking:** nếu không có data, không thể build risk detection hay recommendation.

---

## Task 2 - Làm sạch và chuẩn hóa dữ liệu

**Output:** dữ liệu usable cho pilot, mapping nhất quán, loại bỏ inventory bất thường, flag missing values.  
**Blocking:** recommendation phụ thuộc hoàn toàn vào chất lượng dữ liệu sạch.

---

## Task 3 - Build risk detection logic

**Output:** phát hiện stockout/overstock risk dựa trên DOC, sales velocity, forecast demand và safety threshold.  
**Blocking:** không có risk detection thì user chưa thấy value NOW.

---

## Task 4 - Build decision interface

**Output:** màn hình recommendation, explanation, confidence, Accept / Reject / Edit / Ignore, feedback logging.  
**Blocking:** không có interaction layer thì không đo được behavior metric và OKR KR1.

---

## Task 5 - Chạy pilot với operations team

**Output:** usage data, accept/reject/edit behavior, time-to-decision, qualitative feedback, trust signals.  
**Blocking:** không có pilot thì không validate được MVP.

---

# 3. Critical Path Map

```text
Data access
  -> Data cleaning
    -> Risk detection logic
      -> Decision interface
        -> Pilot testing
```

---

## 4. Blocking Relationship

| Task | Blocked by | Vì sao quan trọng |
|---|---|---|
| Data cleaning | Data access | Không có raw data thì không thể chuẩn hóa. |
| Risk detection logic | Cleaned data | Logic cần dữ liệu sales và inventory đáng tin. |
| Decision interface | Risk detection logic | UI cần có recommendation/cảnh báo để hiển thị. |
| Pilot testing | Decision interface | User cần có flow để tương tác và tạo feedback. |

---

## 5. Chuỗi dài nhất = Critical Path

Chuỗi dài nhất và rủi ro nhất là:

```text
Access dữ liệu doanh nghiệp
-> Chuẩn hóa dữ liệu
-> Tạo risk detection/recommendation cơ bản
-> Xây decision interface
-> Chạy pilot và thu hành vi user
```

Nếu bất kỳ bước nào trong chuỗi này bị chậm, toàn bộ khả năng validate MVP cũng bị chậm. Đặc biệt, data access và data quality là hai điểm nghẽn nguy hiểm nhất vì chúng nằm ở đầu chuỗi và có thể block mọi bước sau.

---

## 6. Dependency risk summary

| Dependency | Risk level | Plan B | Cost |
|---|---|---|---|
| Data access | High | CSV export + Wizard-of-Oz pilot | 3-5 ngày manual setup |
| User participation | High | 1:1 usability + shadow mode | 5-7 ngày interview/observation |
| Data quality | High | Confidence gating + manual review | 2-4 ngày validation/fallback |

---

## 7. Final Interpretation

Roadmap NOW của StockFlowAI không bị giới hạn chủ yếu bởi model AI, mà bởi operational readiness: dữ liệu có sẵn không, user có tham gia không, và dữ liệu tồn kho có đủ đáng tin không.

Vì vậy, chiến lược đúng cho MVP là:

1. Giảm phụ thuộc vào integration bằng CSV/manual export.
2. Giảm rủi ro adoption bằng pilot nhỏ và human-in-the-loop.
3. Giảm rủi ro trust bằng confidence gating và fallback UX.
4. Không cố automation trước khi có dữ liệu hành vi thật.

Nếu team xử lý tốt ba dependency này, StockFlowAI có thể validate được giả định quan trọng nhất: người vận hành có thật sự dùng AI để ra quyết định tồn kho hay không.
