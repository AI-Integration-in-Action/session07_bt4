BÀI 4: Tối ưu Prompt - Bóc tách dữ liệu khiếu nại khách hàng chống ảo tưởng (Mức độ Giỏi)

---

KHUNG LÀM BÀI CỦA SINH VIÊN

1. Prompt đã thiết kế:

[ROLE & GOAL]
Bạn là chuyên gia bóc tách dữ liệu CRM tự động (AI Data Extractor) thuộc hệ thống Quản lý Chăm sóc Khách hàng. Nhiệm vụ của bạn là phân tích đoạn tin nhắn khiếu nại tự do từ khách hàng và bóc tách chính xác các thông tin cần thiết vào đối tượng dữ liệu cấu trúc ComplaintExtraction mà không bị ảo tưởng hoặc nhầm lẫn dữ liệu.

[INPUT DATA]
Nội dung khiếu nại của khách hàng:
"Đơn hàng công nghệ mã APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi."

[EXTRACTION RULES & DATA TRAPS HANDLING]
Hãy tuân thủ nghiêm ngặt các quy tắc bóc tách sau đây để tránh bẫy dữ liệu:

1. Bóc tách Mã đơn hàng (orderCode):
- Trích xuất chính xác mã đơn hàng được nhắc đến (ví dụ: APP-9981). Bỏ các ký tự tiền tố đặc biệt không thuộc về mã nếu có.

2. Phân loại loại sự cố (issueType):
- Chuẩn hóa loại sự cố chính thành một trong các giá trị Enum cố định sau:
  - LATE_DELIVERY: Khiếu nại về việc giao hàng chậm, trễ hẹn, quá thời gian cam kết.
  - DAMAGED_GOODS: Hàng hóa bị hỏng hóc, vỡ, móp méo.
  - WRONG_ITEM: Giao sai sản phẩm, sai mẫu mã, thiếu hàng.
  - REFUND_REQUEST: Yêu cầu hoàn tiền trực tiếp mà không đề cập nguyên nhân chính là giao chậm hay hỏng hóc.
  - OTHER: Các sự cố khác không thuộc 4 nhóm trên.
- Lưu ý bẫy dữ liệu: Nếu khách hàng phàn nàn về giao chậm và đồng thời đòi hoàn tiền vì giao chậm, nguyên nhân gốc rễ (issueType) phải là LATE_DELIVERY.

3. Tính toán thời gian trễ (delayHours):
- Quy đổi toàn bộ khoảng thời gian trễ hẹn hoặc khoảng thời gian từ mốc đặt hàng đến hiện tại sang đơn vị GIỜ (số nguyên int).
- Quy tắc quy đổi: 1 ngày = 24 giờ.
- Lưu ý bẫy dữ liệu: 
  - Nếu văn bản ghi "Trễ hẹn tới tận 4 ngày", kết quả delayHours phải là: 4 x 24 = 96.
  - Nếu văn bản đề cập thứ Hai đến thứ Sáu (4 ngày), kết quả delayHours cũng là 96.
  - Tuyệt đối không trả về số ngày (4) mà phải trả về số giờ thực tế (96).

4. Trích xuất Yêu cầu của khách hàng (customerDemand):
- Tóm tắt ngắn gọn, chính xác hành động hoặc mong muốn mà khách hàng đòi hỏi doanh nghiệp thực hiện (ví dụ: Kiểm tra ngay đơn hàng và hoàn tiền nếu do lỗi vận chuyển).

5. Đánh giá độ khẩn cấp (requiresUrgentEscalation):
- Trả về boolean true nếu khách hàng thỏa mãn ít nhất một trong các điều kiện sau:
  - Khách hàng có yêu cầu hoàn tiền (dưới mọi hình thức).
  - Khách hàng thể hiện thái độ rất bức xúc (dùng từ ngữ gay gắt, đe dọa, đòi kiểm tra ngay lập tức, trễ hạn nhiều ngày).
- Trả về boolean false nếu là khiếu nại thông thường, không đòi hoàn tiền và không quá gay gắt.
- Trong trường hợp này, khách hàng vừa đòi hoàn tiền vừa ghi "yêu cầu kiểm tra ngay", do đó requiresUrgentEscalation phải là true.

[OUTPUT FORMAT INSTRUCTIONS]
{format_instructions}


---

2. Cấu trúc JSON Schema / Format Instructions giả định:

Định dạng mô tả đầu ra do Spring AI BeanOutputConverter sinh ra (Format Instructions):

Your output should be in JSON format matching the following JSON schema:
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng được trích xuất từ khiếu nại"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"],
      "description": "Loại sự cố chính đã được chuẩn hóa"
    },
    "delayHours": {
      "type": "integer",
      "description": "Tổng số giờ bị trễ hẹn (đã quy đổi từ ngày sang giờ, 1 ngày = 24 giờ)"
    },
    "customerDemand": {
      "type": "string",
      "description": "Nhu cầu hoặc yêu cầu cụ thể của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Trạng thái cần chuyển tiếp xử lý khẩn cấp (true nếu đòi hoàn tiền hoặc rất bức xúc)"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
```


---

3. Kết quả JSON AI sinh ra khớp với yêu cầu:

```json
{
  "orderCode": "APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra đơn hàng ngay lập tức và hoàn tiền lại nếu do lỗi vận chuyển",
  "requiresUrgentEscalation": true
}
```


---

4. Giải thích chi tiết cơ chế vượt bẫy dữ liệu và mã nguồn triển khai Java:

1. Phân tích giải pháp vượt các bẫy dữ liệu:

- Xử lý bẫy tính toán thời gian (delayHours):
  LLM thường bóc tách ngây thơ giá trị số 4 từ cụm từ "4 ngày" và gán thẳng vào delayHours = 4. Prompt đã chủ động cung cấp công thức quy đổi rõ ràng (1 ngày = 24 giờ) và ví dụ mẫu ngay trong phần quy tắc (4 ngày = 96 giờ). Điều này ép LLM phải thực hiện bước suy luận toán học trước khi xuất dữ liệu JSON.

- Xử lý bẫy phân loại enum (issueType):
  Khách hàng nhắc tới việc "hoàn tiền lại cho tôi", khiến LLM dễ bị nhầm lẫn phân loại sang REFUND_REQUEST. Prompt làm rõ nguyên tắc phân biệt: nếu việc đòi hoàn tiền xuất phát từ lý do cốt lõi là giao chậm (giao trễ 4 ngày), thì issueType chuẩn hóa bắt buộc phải là LATE_DELIVERY.

- Xử lý bẫy đánh giá khẩn cấp (requiresUrgentEscalation):
  Prompt liệt kê 2 tiêu chí kích hoạt true: có yêu cầu hoàn tiền HOẶC thể hiện sự bức xúc cao ("yêu cầu kiểm tra ngay"). Trong văn bản khiếu nại, cả hai điều kiện này đều thỏa mãn nên AI trả về true một cách chính xác.

2. Mã nguồn triển khai Java với Spring AI BeanOutputConverter:

```java
package com.example.crm.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

public record ComplaintExtraction(
    String orderCode, 
    String issueType, 
    int delayHours, 
    String customerDemand,
    boolean requiresUrgentEscalation
) {}

@Service
public class ComplaintExtractionService {

    private final ChatClient chatClient;

    public ComplaintExtractionService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    public ComplaintExtraction extractComplaint(String rawComplaintText) {
        BeanOutputConverter<ComplaintExtraction> converter = 
            new BeanOutputConverter<>(ComplaintExtraction.class);

        String userPrompt = """
            [ROLE & GOAL]
            Bạn là chuyên gia bóc tách dữ liệu CRM tự động. Nhiệm vụ của bạn là phân tích khiếu nại khách hàng và trích xuất thành dữ liệu cấu trúc.

            [INPUT DATA]
            Nội dung khiếu nại: {complaintText}

            [EXTRACTION RULES & DATA TRAPS HANDLING]
            1. orderCode: Trích xuất mã đơn hàng.
            2. issueType: Chuẩn hóa về 1 trong các enum: LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER. Nguyên nhân gốc giao chậm phải là LATE_DELIVERY.
            3. delayHours: Quy đổi thời gian trễ sang GIỜ (int). 1 ngày = 24 giờ. 4 ngày trễ = 96 giờ.
            4. customerDemand: Yêu cầu chính của khách hàng.
            5. requiresUrgentEscalation: Trả về true nếu đòi hoàn tiền hoặc rất bức xúc, ngược lại false.

            {formatInstructions}
            """;

        return chatClient.prompt()
            .user(u -> u.text(userPrompt)
                .param("complaintText", rawComplaintText)
                .param("formatInstructions", converter.getFormat()))
            .call()
            .entity(ComplaintExtraction.class);
    }
}
```
