# 1. Phân tích các lỗi logic và điểm yếu

Đoạn mã nguồn ban đầu có nhiều điểm yếu khi được sử dụng làm Tool cho Spring AI. Nguyên nhân chính là phương thức đang **tin tưởng tuyệt đối dữ liệu do LLM truyền vào**, trong khi dữ liệu từ LLM phải được xem là dữ liệu đầu vào không đáng tin cậy.

## 1.1. Sử dụng tham số `String` đơn lẻ

Phương thức ban đầu:

```java
public String getRoomAvailability(
        String checkIn,
        String checkOut,
        String roomType)
```

có ba tham số `String` rời rạc.

Cách thiết kế này khiến schema mà Spring AI cung cấp cho LLM ít thể hiện được cấu trúc nghiệp vụ của request. LLM phải tự hiểu ý nghĩa của từng tham số dựa chủ yếu vào tên và description.

Ví dụ:

```text
checkIn
checkOut
roomType
```

không thể hiện rõ:

* ngày phải có định dạng nào;
* tham số nào bắt buộc;
* loại phòng được phép là gì;
* quan hệ giữa `checkIn` và `checkOut`.

Với Tool Calling, việc đóng gói thành một `Record` giúp Spring AI có thể biểu diễn request dưới dạng một object JSON có cấu trúc rõ ràng hơn.

---

## 1.2. Không kiểm tra `null` trước khi xử lý

Đoạn code:

```java
LocalDate start = LocalDate.parse(checkIn);
LocalDate end = LocalDate.parse(checkOut);
```

giả định rằng `checkIn` và `checkOut` luôn khác `null`.

Nếu LLM gọi Tool với:

```json
{
  "checkIn": "2026-08-20",
  "checkOut": null,
  "roomType": "Deluxe"
}
```

thì:

```java
LocalDate.parse(null);
```

có thể phát sinh exception.

Tương tự, việc xử lý `roomType` cũng cần kiểm tra dữ liệu trước khi sử dụng.

Trong lập trình phòng thủ, nguyên tắc quan trọng là:

> Không bao giờ giả định dữ liệu đầu vào từ bên ngoài là hợp lệ.

LLM cũng phải được xem là một nguồn dữ liệu bên ngoài.

---

## 1.3. Không kiểm tra định dạng ngày trước khi `LocalDate.parse()`

Code hiện tại gọi trực tiếp:

```java
LocalDate.parse(checkIn);
```

Trong khi LLM có thể trả về:

```text
15-07-2026
```

thay vì:

```text
2026-07-15
```

`LocalDate.parse()` sử dụng ISO-8601 mặc định nên chuỗi `15-07-2026` không phù hợp với định dạng mong đợi.

Điều này có thể dẫn đến:

```text
DateTimeParseException
```

và nếu exception thoát khỏi tầng Tool thì request có nguy cơ bị chuyển thành lỗi HTTP 500.

---

## 1.4. Kiểm tra logic ngày chưa đầy đủ

Code hiện tại chỉ kiểm tra:

```java
if (start.isAfter(end)) {
    throw new IllegalArgumentException(
        "Ngày nhận phòng không thể sau ngày trả phòng."
    );
}
```

Điều này mới xử lý trường hợp:

```text
checkIn > checkOut
```

nhưng chưa xử lý trường hợp:

```text
checkIn == checkOut
```

Trong nghiệp vụ đặt phòng, thông thường ngày nhận phòng phải **trước** ngày trả phòng.

Do đó nên sử dụng:

```java
if (!start.isBefore(end))
```

để bao phủ cả hai trường hợp:

```text
checkIn > checkOut
checkIn == checkOut
```

---

## 1.5. Ném `IllegalArgumentException` từ Tool

Đoạn code:

```java
throw new IllegalArgumentException(
    "Ngày nhận phòng không thể sau ngày trả phòng."
);
```

không phù hợp với yêu cầu của AI Agent trong trường hợp này.

Với ứng dụng thông thường, exception có thể được sử dụng để báo lỗi. Tuy nhiên, với Tool của AI Agent, lỗi tham số có thể chỉ đơn giản là **người dùng chưa cung cấp đủ thông tin**.

Ví dụ:

> "Tôi muốn đặt phòng Deluxe từ ngày 20/08."

AI hoàn toàn có thể hỏi tiếp:

> "Bạn muốn trả phòng vào ngày nào?"

Nếu Tool ném exception và exception không được xử lý đúng ở tầng Agent, luồng Function Calling có thể bị gián đoạn.

Thiết kế tốt hơn là trả về một response có cấu trúc:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày trả phòng không được để trống."
}
```

LLM có thể đọc `message`, hiểu nguyên nhân và tiếp tục hội thoại với người dùng.

---

## 1.6. Logic kiểm tra phòng còn quá đơn giản

Code:

```java
boolean isAvailable =
        "Deluxe".equalsIgnoreCase(roomType);
```

chỉ coi phòng `Deluxe` là còn phòng.

Đây chỉ có thể xem là logic giả lập. Trong hệ thống thực tế, Tool phải sử dụng:

* `checkIn`;
* `checkOut`;
* `roomType`;

để truy vấn dữ liệu phòng thực tế trong database.

Tuy nhiên, trong phạm vi bài tập, có thể giữ logic giả lập nhưng phải đặt nó **sau toàn bộ bước validation**.

---

# 2. Giải trình giải pháp Validate dữ liệu phòng thủ

Giải pháp refactor được thiết kế theo nguyên tắc:

```text
LLM Input
    ↓
RoomCheckRequest
    ↓
Null Validation
    ↓
Format Validation
    ↓
Date Parsing
    ↓
Business Validation
    ↓
Database / Business Logic
    ↓
RoomCheckResponse
```

Không thực hiện logic nghiệp vụ trước khi dữ liệu được xác thực.

## 2.1. Đóng gói request bằng `RoomCheckRequest`

Thay vì:

```java
getRoomAvailability(
    String checkIn,
    String checkOut,
    String roomType
)
```

sử dụng:

```java
public record RoomCheckRequest(
    String checkIn,
    String checkOut,
    String roomType
) {}
```

Tool sẽ nhận một object có cấu trúc:

```json
{
  "checkIn": "2026-08-20",
  "checkOut": "2026-08-23",
  "roomType": "Deluxe"
}
```

Cách này giúp Spring AI tạo Tool schema rõ ràng hơn và giúp LLM hiểu rằng các tham số thuộc cùng một request nghiệp vụ.

---

## 2.2. Kiểm tra `null` và chuỗi rỗng

Trước khi parse ngày cần kiểm tra:

```java
if (request.checkIn() == null ||
    request.checkIn().isBlank())
```

Tương tự với `checkOut` và `roomType`.

Điều này giúp tránh việc đưa dữ liệu không hợp lệ xuống các API xử lý tiếp theo.

---

## 2.3. Kiểm tra Regex trước khi parse

Ngày yêu cầu định dạng:

```text
yyyy-MM-dd
```

Regex:

```java
\\d{4}-\\d{2}-\\d{2}
```

chỉ cho phép cấu trúc:

```text
2026-07-15
```

và loại bỏ các chuỗi như:

```text
15-07-2026
15/07/2026
July 15 2026
tomorrow
```

Tuy nhiên Regex chỉ kiểm tra **hình thức**, không đảm bảo ngày thực sự tồn tại.

Ví dụ:

```text
2026-99-99
```

có thể phù hợp cấu trúc Regex nhưng không phải ngày hợp lệ.

Vì vậy cần kết hợp:

```text
Regex
+
LocalDate.parse()
```

---

## 2.4. Bắt lỗi parse một cách an toàn

Sau khi Regex hợp lệ mới thực hiện:

```java
LocalDate.parse(request.checkIn());
```

Việc parse vẫn được đặt trong `try-catch` để đảm bảo dữ liệu bất thường không làm crash Tool.

Ví dụ:

```text
2026-02-30
```

đúng format nhưng không tồn tại.

Thay vì để exception thoát ra ngoài, Tool trả về:

```text
isSuccess = false
message = "Ngày nhận phòng không hợp lệ: 2026-02-30."
```

---

## 2.5. Kiểm tra nghiệp vụ ngày

Sau khi parse thành công:

```java
if (!start.isBefore(end))
```

đảm bảo:

```text
checkIn < checkOut
```

Ví dụ:

```text
20/08 → 23/08
```

hợp lệ.

Trong khi:

```text
23/08 → 20/08
```

không hợp lệ.

Và:

```text
20/08 → 20/08
```

cũng không hợp lệ nếu hệ thống yêu cầu tối thiểu một đêm.

---

## 2.6. Structured Response giúp AI tiếp tục hội thoại

Thay vì trả về một `String` đơn giản:

```text
Còn phòng trống
```

sử dụng:

```java
public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    double pricePerNight,
    String message
) {}
```

Ví dụ thành công:

```json
{
  "isSuccess": true,
  "isAvailable": true,
  "pricePerNight": 1500000,
  "message": "Phòng Deluxe còn trống."
}
```

Ví dụ dữ liệu không hợp lệ:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày trả phòng không được để trống."
}
```

LLM có thể dựa vào `isSuccess` và `message` để quyết định bước tiếp theo.

---

# 3. Mã nguồn Java sau khi refactor

```java
package com.rhotel.booking.service;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.Locale;
import java.util.Set;

@Service
public class BookingService {

    private static final String DATE_REGEX =
            "\\d{4}-\\d{2}-\\d{2}";

    private static final Set<String> SUPPORTED_ROOM_TYPES = Set.of(
            "deluxe",
            "standard"
    );

    @Tool(
        description = """
            Kiểm tra tình trạng phòng trống của khách sạn.
            Input phải có checkIn và checkOut theo định dạng yyyy-MM-dd
            và roomType là loại phòng cần kiểm tra.
            Tool không ném exception cho dữ liệu không hợp lệ mà trả về
            RoomCheckResponse với isSuccess=false và message mô tả lỗi.
            """
    )
    public RoomCheckResponse getRoomAvailability(
            RoomCheckRequest request) {

        // =========================================================
        // 1. Kiểm tra request
        // =========================================================

        if (request == null) {
            return failure(
                    "Dữ liệu yêu cầu không được để trống."
            );
        }

        // =========================================================
        // 2. Kiểm tra checkIn
        // =========================================================

        if (request.checkIn() == null
                || request.checkIn().isBlank()) {

            return failure(
                    "Ngày nhận phòng (checkIn) không được để trống."
            );
        }

        // =========================================================
        // 3. Kiểm tra checkOut
        // =========================================================

        if (request.checkOut() == null
                || request.checkOut().isBlank()) {

            return failure(
                    "Ngày trả phòng (checkOut) không được để trống."
            );
        }

        // =========================================================
        // 4. Kiểm tra roomType
        // =========================================================

        if (request.roomType() == null
                || request.roomType().isBlank()) {

            return failure(
                    "Loại phòng (roomType) không được để trống. "
                    + "Vui lòng cung cấp Standard hoặc Deluxe."
            );
        }

        String roomType = request.roomType().trim();

        // =========================================================
        // 5. Kiểm tra format ngày bằng Regex
        // =========================================================

        if (!request.checkIn().matches(DATE_REGEX)) {

            return failure(
                    "Ngày nhận phòng không đúng định dạng yyyy-MM-dd. "
                    + "Ví dụ hợp lệ: 2026-08-20."
            );
        }

        if (!request.checkOut().matches(DATE_REGEX)) {

            return failure(
                    "Ngày trả phòng không đúng định dạng yyyy-MM-dd. "
                    + "Ví dụ hợp lệ: 2026-08-23."
            );
        }

        // =========================================================
        // 6. Parse ngày an toàn
        // =========================================================

        LocalDate start;
        LocalDate end;

        try {
            start = LocalDate.parse(request.checkIn());
            end = LocalDate.parse(request.checkOut());

        } catch (DateTimeParseException ex) {

            return failure(
                    "Ngày nhận phòng hoặc ngày trả phòng không tồn tại "
                    + "hoặc không hợp lệ. Vui lòng sử dụng định dạng "
                    + "yyyy-MM-dd."
            );
        }

        // =========================================================
        // 7. Kiểm tra logic nghiệp vụ
        // =========================================================

        if (!start.isBefore(end)) {

            return failure(
                    "Ngày nhận phòng phải trước ngày trả phòng. "
                    + "Vui lòng kiểm tra lại khoảng thời gian lưu trú."
            );
        }

        // =========================================================
        // 8. Kiểm tra loại phòng
        // =========================================================

        if (!SUPPORTED_ROOM_TYPES.contains(
                roomType.toLowerCase(Locale.ROOT))) {

            return failure(
                    "Loại phòng '" + roomType
                    + "' không được hỗ trợ. "
                    + "Các loại phòng hiện có: Standard, Deluxe."
            );
        }

        // =========================================================
        // 9. Logic nghiệp vụ / Database
        // =========================================================

        boolean isAvailable =
                "Deluxe".equalsIgnoreCase(roomType);

        double pricePerNight =
                "Deluxe".equalsIgnoreCase(roomType)
                        ? 1_500_000
                        : 800_000;

        // =========================================================
        // 10. Trả về kết quả thành công
        // =========================================================

        if (isAvailable) {

            return new RoomCheckResponse(
                    true,
                    true,
                    pricePerNight,
                    "Phòng " + roomType
                            + " còn trống từ "
                            + start
                            + " đến "
                            + end
                            + "."
            );
        }

        return new RoomCheckResponse(
                true,
                false,
                pricePerNight,
                "Phòng " + roomType
                        + " hiện không còn phòng trống trong "
                        + "khoảng thời gian đã chọn."
        );
    }

    /**
     * Tạo response lỗi thay vì throw exception.
     */
    private RoomCheckResponse failure(String message) {

        return new RoomCheckResponse(
                false,
                false,
                0,
                message
        );
    }

    /**
     * Request schema cho Tool.
     */
    public record RoomCheckRequest(
            String checkIn,
            String checkOut,
            String roomType
    ) {
    }

    /**
     * Response schema cho Tool.
     */
    public record RoomCheckResponse(
            boolean isSuccess,
            boolean isAvailable,
            double pricePerNight,
            String message
    ) {
    }
}
```

# 4. Luồng xử lý sau khi refactor

Khi LLM gửi dữ liệu hợp lệ:

```json
{
  "checkIn": "2026-08-20",
  "checkOut": "2026-08-23",
  "roomType": "Deluxe"
}
```

Tool thực hiện:

```text
RoomCheckRequest
       ↓
Kiểm tra null
       ↓
Kiểm tra Regex
       ↓
LocalDate.parse()
       ↓
Kiểm tra checkIn < checkOut
       ↓
Kiểm tra roomType
       ↓
Business Logic / Database
       ↓
RoomCheckResponse
```

Kết quả:

```json
{
  "isSuccess": true,
  "isAvailable": true,
  "pricePerNight": 1500000,
  "message": "Phòng Deluxe còn trống từ 2026-08-20 đến 2026-08-23."
}
```

---

# 5. Luồng xử lý khi LLM truyền tham số sai

## Trường hợp 1: Thiếu `checkOut`

Input:

```json
{
  "checkIn": "2026-08-20",
  "checkOut": null,
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày trả phòng (checkOut) không được để trống."
}
```

AI có thể tiếp tục hỏi:

> "Bạn vui lòng cho biết ngày trả phòng."

---

## Trường hợp 2: Sai định dạng

Input:

```json
{
  "checkIn": "15-07-2026",
  "checkOut": "18-07-2026",
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng không đúng định dạng yyyy-MM-dd. Ví dụ hợp lệ: 2026-08-20."
}
```

AI có thể yêu cầu người dùng cung cấp lại ngày.

---

## Trường hợp 3: Ngày không tồn tại

Input:

```json
{
  "checkIn": "2026-02-30",
  "checkOut": "2026-03-05",
  "roomType": "Deluxe"
}
```

Regex vẫn có thể nhận chuỗi này vì cấu trúc đúng `yyyy-MM-dd`.

Tuy nhiên:

```java
LocalDate.parse("2026-02-30")
```

sẽ phát hiện ngày không hợp lệ.

Do đã có `try-catch`, Tool không để exception thoát ra ngoài mà trả về:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng hoặc ngày trả phòng không tồn tại hoặc không hợp lệ. Vui lòng sử dụng định dạng yyyy-MM-dd."
}
```

---

## Trường hợp 4: Sai logic ngày

Input:

```json
{
  "checkIn": "2026-08-25",
  "checkOut": "2026-08-20",
  "roomType": "Deluxe"
}
```

Response:

```json
{
  "isSuccess": false,
  "isAvailable": false,
  "pricePerNight": 0,
  "message": "Ngày nhận phòng phải trước ngày trả phòng. Vui lòng kiểm tra lại khoảng thời gian lưu trú."
}
```

Không có `IllegalArgumentException` được ném ra.

---

# 6. Kết luận

Bản refactor áp dụng nguyên tắc **Defensive Programming** bằng cách không tin tưởng dữ liệu do LLM cung cấp và kiểm tra dữ liệu theo nhiều lớp trước khi thực hiện nghiệp vụ.

Các lớp bảo vệ gồm:

```text
1. RoomCheckRequest
        ↓
2. Null / Blank Validation
        ↓
3. Regex Validation
        ↓
4. Safe LocalDate Parsing
        ↓
5. Business Date Validation
        ↓
6. Room Type Validation
        ↓
7. Business Logic
        ↓
8. RoomCheckResponse
```

Điểm quan trọng nhất là **Tool không `throw Exception` đối với dữ liệu đầu vào không hợp lệ**. Thay vào đó, mọi lỗi được chuyển thành `RoomCheckResponse` với:

```text
isSuccess = false
isAvailable = false
pricePerNight = 0
message = mô tả nguyên nhân
```

Nhờ đó, lỗi dữ liệu từ LLM được biến thành **lỗi nghiệp vụ có cấu trúc** thay vì lỗi hệ thống. AI Agent có thể đọc `message`, giải thích cho khách hàng và yêu cầu họ đính chính thông tin, giúp duy trì liên tục hội thoại thay vì làm gián đoạn toàn bộ luồng xử lý.