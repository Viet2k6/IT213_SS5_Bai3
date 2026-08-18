# BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số (Mức độ Giỏi)

## 1. Phân tích các lỗi logic và điểm yếu
Đoạn mã ban đầu của lập trình viên tập sự mắc phải những lỗi nghiêm trọng khi tích hợp với LLM trong môi trường Production:

1. **Lỗi `NullPointerException` do thiếu kiểm tra dữ liệu đầu vào:**
   - Khi LLM gọi Tool, các tham số `checkIn`, `checkOut`, `roomType` hoàn toàn có thể bị `null` nếu người dùng cung cấp thiếu thông tin và LLM không tự nhận biết được.
   - Việc gọi `LocalDate.parse(checkIn)` hoặc `"Deluxe".equalsIgnoreCase(roomType)` với tham số `null` sẽ trực tiếp gây ra Exception làm sập tiến trình.

2. **Lỗi `DateTimeParseException` do định dạng chuỗi sai:**
   - `LocalDate.parse()` mặc định mong đợi định dạng chuẩn `ISO-8601` (ví dụ: "YYYY-MM-DD").
   - Nếu LLM truyền vào chuỗi "15/07/2026", "2026-07-15T00:00", hoặc một chuỗi văn bản bất kỳ do hiện tượng "ảo tưởng" (hallucination) của AI, hàm `parse` sẽ lập tức ném ra ngoại lệ.

3. **Thiết kế Tool ném Exception gây crash ứng dụng:**
   - Hàm đang ném `IllegalArgumentException` khi ngày check-in sau check-out.
   - Khi tích hợp Spring AI, việc ném Exception trực tiếp từ Tool sẽ làm luồng gọi Agent bị ngắt đoạn. Framework sẽ ngưng hoạt động, trả về HTTP 500 cho client thay vì đưa thông báo lỗi trở lại cho LLM để LLM tiếp tục hội thoại (ví dụ: thông báo lại cho người dùng là họ nhập sai ngày và yêu cầu nhập lại).

4. **Khai báo tham số rời rạc (Không tối ưu cho JSON Schema):**
   - Khai báo các tham số String riêng lẻ khiến Spring AI khó sinh ra JSON Schema chứa các mô tả đầy đủ (description), cấu trúc và các ràng buộc cho LLM, làm giảm khả năng truyền đúng tham số của AI.

---

## 2. Giải trình giải pháp validate dữ liệu phòng thủ

Để giải quyết các vấn đề trên, mã nguồn cần được thiết kế lại dựa trên tư duy **Lập trình phòng thủ (Defensive Programming)**:

1. **Đóng gói tham số và kết quả (Encapsulation với Java Record):**
   - Sử dụng Java `Record` tên `RoomCheckRequest` để đóng gói `checkIn`, `checkOut`, `roomType`. Việc này giúp Spring AI dễ dàng parse thành một JSON Schema chặt chẽ để hướng dẫn LLM truyền dữ liệu chuẩn xác.
   - Sử dụng Java `Record` tên `RoomCheckResponse` chứa các trường `isSuccess`, `isAvailable`, `pricePerNight`, `message`. LLM sẽ đọc nội dung `message` của response để tự động trả lời phù hợp hoặc hỏi lại người dùng khi có lỗi.

2. **Validation toàn diện, không Exception:**
   - **Bắt Null và Chuỗi Rỗng:** Kiểm tra ngay từ đầu mọi trường hợp `null` hay rỗng (`isBlank()`) đối với các tham số đầu vào.
   - **Kiểm tra Regex:** Sử dụng biểu thức chính quy (Regex) `^\d{4}-\d{2}-\d{2}$` để chặn đứng các định dạng ngày sai trước khi đưa vào hàm parse, loại bỏ triệt để `DateTimeParseException`.
   - **Try-Catch an toàn:** Parse ngày trong khối try-catch để phòng ngừa trường hợp chuỗi đúng format nhưng ngày không có thực (như ngày 30/02 hoặc 31/04).

3. **Giao tiếp thân thiện với AI:**
   - Tuyệt đối không ném Exception cho các lỗi nghiệp vụ hoặc định dạng. Thay vào đó, trả về một `RoomCheckResponse` với cờ `isSuccess = false` và một `message` chi tiết giải thích rõ lý do lỗi (ví dụ: "Ngày nhận phòng không thể nằm sau ngày trả phòng") để LLM hiểu và tự báo lại với khách hàng.

---

## 3. Mã nguồn Java sau khi refactor

### File: `RoomCheckRequest.java`
```java
package com.rhotels.dto;

import com.fasterxml.jackson.annotation.JsonPropertyDescription;

public record RoomCheckRequest(
    @JsonPropertyDescription("Ngày nhận phòng theo định dạng chuẩn YYYY-MM-DD")
    String checkIn,
    
    @JsonPropertyDescription("Ngày trả phòng theo định dạng chuẩn YYYY-MM-DD")
    String checkOut,
    
    @JsonPropertyDescription("Loại phòng khách muốn đặt, ví dụ: Deluxe, Standard, Suite")
    String roomType
) {}
```

### File: `RoomCheckResponse.java`
```java
package com.rhotels.dto;

public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    double pricePerNight,
    String message
) {}
```

### File: `BookingService.java`
```java
package com.rhotels.service;

import com.rhotels.dto.RoomCheckRequest;
import com.rhotels.dto.RoomCheckResponse;
import org.springframework.context.annotation.Description;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

@Service
public class BookingService {

    // Biểu thức chính quy kiểm tra chuỗi chuẩn định dạng YYYY-MM-DD
    private static final Pattern DATE_PATTERN = Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");

    @Tool(description = "Kiểm tra phòng trống khách sạn")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {
        
        // 1. Kiểm tra Null cho toàn bộ request
        if (request == null) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Lỗi hệ thống: Dữ liệu yêu cầu bị rỗng.");
        }

        // 2. Kiểm tra Null hoặc rỗng cho từng trường dữ liệu
        if (request.checkIn() == null || request.checkIn().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Vui lòng yêu cầu khách hàng cung cấp ngày nhận phòng (check-in) theo định dạng YYYY-MM-DD.");
        }
        if (request.checkOut() == null || request.checkOut().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Vui lòng yêu cầu khách hàng cung cấp ngày trả phòng (check-out) theo định dạng YYYY-MM-DD.");
        }
        if (request.roomType() == null || request.roomType().isBlank()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Vui lòng yêu cầu khách hàng cung cấp loại phòng muốn đặt (ví dụ: Deluxe, Standard).");
        }

        // 3. Kiểm tra định dạng ngày (Regex) trước khi parse
        if (!DATE_PATTERN.matcher(request.checkIn()).matches()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày nhận phòng '" + request.checkIn() + "' sai định dạng. Vui lòng hướng dẫn khách nhập theo YYYY-MM-DD.");
        }
        if (!DATE_PATTERN.matcher(request.checkOut()).matches()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày trả phòng '" + request.checkOut() + "' sai định dạng. Vui lòng hướng dẫn khách nhập theo YYYY-MM-DD.");
        }

        // 4. Parse ngày an toàn và bắt ngoại lệ những ngày không có thực (ví dụ 2026-02-30)
        LocalDate startDate;
        LocalDate endDate;
        try {
            startDate = LocalDate.parse(request.checkIn());
            endDate = LocalDate.parse(request.checkOut());
        } catch (DateTimeParseException e) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày tháng cung cấp không hợp lệ trên lịch (ví dụ: ngày 30/2). Vui lòng yêu cầu khách kiểm tra lại.");
        }

        // 5. Kiểm tra logic nghiệp vụ (Kinh doanh)
        if (startDate.isAfter(endDate)) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày nhận phòng không thể nằm sau ngày trả phòng. Vui lòng yêu cầu khách đính chính.");
        }

        if (startDate.isBefore(LocalDate.now())) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày nhận phòng đã ở trong quá khứ. Vui lòng yêu cầu khách đính chính lại.");
        }

        // 6. Logic giả lập truy vấn database
        boolean isAvailable = "Deluxe".equalsIgnoreCase(request.roomType().trim());
        double price = isAvailable ? 1500000.0 : 0.0;
        String message = isAvailable 
            ? "Tuyệt vời, còn phòng trống cho loại " + request.roomType() 
            : "Rất tiếc, loại phòng " + request.roomType() + " đã kín chỗ trong thời gian này.";

        return new RoomCheckResponse(true, isAvailable, price, message);
    }
}
