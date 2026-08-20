# BÀI 4: Tối ưu Prompt - Bóc tách dữ liệu khiếu nại khách hàng chống ảo tưởng

**Sinh viên thực hiện:** Đào Trọng Trí (Mã SV: PTIT062)

## 1. Prompt đã thiết kế

```text
Bạn là một hệ thống Trích xuất Dữ liệu (Data Extraction System) siêu việt của Rikkei Retail. 
Nhiệm vụ của bạn là đọc đoạn văn khiếu nại của khách hàng dưới đây và bóc tách các thông tin chính xác theo định dạng JSON được yêu cầu.

=== KHIẾU NẠI KHÁCH HÀNG ===
{customer_complaint}

=== HƯỚNG DẪN BÓC TÁCH & BẪY DỮ LIỆU ===
1. orderCode: Trích xuất chính xác mã đơn hàng (bao gồm cả dấu # nếu có).
2. issueType: PHẢI phân loại sự cố về ĐÚNG MỘT TRONG CÁC ENUM SAU: [LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER]. Tuyệt đối không tự chế ra loại khác.
3. delayHours: Tính toán số GIỜ trễ hẹn. Nếu văn bản nhắc đến "Trễ hẹn X ngày", hãy nhân X với 24. (Ví dụ: Trễ 4 ngày = 96 giờ). Chỉ trả về số nguyên.
4. customerDemand: Tóm tắt yêu cầu của khách hàng trong 1 câu ngắn gọn.
5. requiresUrgentEscalation: Trả về giá trị boolean `true` NẾU khách hàng yêu cầu hoàn tiền (refund) HOẶC thể hiện thái độ bức xúc, tức giận, đe dọa. Ngược lại trả về `false`.

=== ĐỊNH DẠNG ĐẦU RA ===
{format_instructions}
```

## 2. Cấu trúc JSON Schema / Format Instructions giả định

*(Được sinh tự động bởi Spring AI `BeanOutputConverter<ComplaintExtraction>`)*

```json
Vui lòng trả về một chuỗi JSON hợp lệ tuân theo schema sau:
{
  "type": "object",
  "properties": {
    "orderCode": { "type": "string" },
    "issueType": { "type": "string" },
    "delayHours": { "type": "integer" },
    "customerDemand": { "type": "string" },
    "requiresUrgentEscalation": { "type": "boolean" }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
```

## 3. Kết quả JSON AI sinh ra khớp với yêu cầu

```json
{
  "orderCode": "#APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra ngay tình trạng đơn hàng và hoàn tiền nếu do lỗi vận chuyển.",
  "requiresUrgentEscalation": true
}
```
