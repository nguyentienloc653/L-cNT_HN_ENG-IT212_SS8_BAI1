# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, dữ liệu JSON đầu vào thường tồn tại nhiều lỗi định dạng và lỗi nghiệp vụ. Các trường hợp biên cần xem xét:

### 1.1 Lỗi cấu trúc JSON

* JSON không đúng cú pháp:

```json
[
   {"id":"TX001","amount":1000,
```

Hậu quả:

* Jackson không parse được.
* Phát sinh JsonParseException.

Giải pháp:

* Bắt Exception tổng quát khi parse.
* Ghi log lỗi.
* Trả về danh sách rỗng.

---

### 1.2 Trường ID bị thiếu hoặc rỗng

Ví dụ:

```json
{
   "id":"",
   "amount":1000,
   "status":"SUCCESS"
}
```

hoặc:

```json
{
   "amount":1000,
   "status":"SUCCESS"
}
```

Hậu quả:

* Không thể định danh giao dịch.

Giải pháp:

* Kiểm tra:

```java
id == null || id.isBlank()
```

* Bỏ qua bản ghi.
* Ghi log.

---

### 1.3 amount không phải số

Ví dụ:

```json
{
   "id":"TX001",
   "amount":"abc"
}
```

hoặc:

```json
{
   "id":"TX002",
   "amount":"1000abc"
}
```

Hậu quả:

* NumberFormatException

Giải pháp:

* Parse bằng:

```java
BigDecimal
```

* Dùng try-catch.
* Log lỗi.

---

### 1.4 amount âm hoặc bằng 0

Ví dụ:

```json
{
   "id":"TX001",
   "amount":-500
}
```

hoặc:

```json
{
   "id":"TX002",
   "amount":0
}
```

Hậu quả:

* Vi phạm nghiệp vụ.

Giải pháp:

```java
amount.compareTo(BigDecimal.ZERO) <=0
```

→ bỏ qua.

---

### 1.5 status không hợp lệ

Yêu cầu chỉ chấp nhận:

* SUCCESS
* FAILED

Ví dụ lỗi:

```json
{
   "status":"PENDING"
}
```

hoặc:

```json
{
   "status":"DONE"
}
```

Giải pháp:

Sử dụng:

```java
Set.of("SUCCESS","FAILED")
```

Nếu không thuộc tập trên:

* bỏ qua
* ghi log

---

### 1.6 transactionDate sai định dạng

Ví dụ:

```json
{
   "transactionDate":"2026/10/20"
}
```

hoặc:

```json
{
   "transactionDate":"abc"
}
```

Hậu quả:

* DateTimeParseException

Giải pháp:

Sử dụng:

```java
LocalDateTime.parse()
```

kèm:

```java
DateTimeFormatter
```

và bắt exception.

---

### 1.7 Một phần dữ liệu lỗi nhưng không được làm dừng toàn bộ hệ thống

Ví dụ:

Input:

```json
[
 {"id":"TX001","amount":1000,"status":"SUCCESS"},
 {"id":"","amount":500,"status":"SUCCESS"},
 {"id":"TX003","amount":"abc","status":"FAILED"}
]
```

Yêu cầu:

* TX001 được đọc thành công
* TX002 bị bỏ qua
* TX003 bị bỏ qua
* Chương trình vẫn tiếp tục

---

## 2. Prompt tối ưu thiết kế cho AI sinh mã

### Prompt

Bạn là Senior Java Developer của SecureBank.

Mục tiêu:

Sinh mã Java 17 cho class TransactionParser dùng trong Spring Boot để import dữ liệu giao dịch từ hệ thống Core Banking cũ.

### Input

Một Raw JSON String chứa danh sách giao dịch:

Mỗi object có:

* id
* amount
* status
* transactionDate

Ví dụ dữ liệu:

```json
[
{
"id":"TX001",
"amount":"1000.50",
"status":"SUCCESS",
"transactionDate":"2026-06-25T10:20:30"
},
{
"id":"",
"amount":"abc",
"status":"INVALID",
"transactionDate":"wrong-date"
}
]
```

Có thể xuất hiện dữ liệu lỗi:

* thiếu id
* id rỗng
* amount chứa chữ
* amount âm
* amount =0
* status không hợp lệ
* transactionDate sai định dạng
* JSON lỗi cú pháp

### Output

Trả về:

```java
List<TransactionDTO>
```

TransactionDTO phải dùng Java record:

```java
public record TransactionDTO(
String id,
BigDecimal amount,
String status,
LocalDateTime localDateTime
){}
```

### Technical constraints

1. Dùng Java 17

2. Dùng Jackson ObjectMapper của Spring Boot

3. amount:

```java
amount >0
```

4. status chỉ nhận:

```java
SUCCESS
FAILED
```

5. Nếu record không hợp lệ:

* bỏ qua record
* ghi log bằng SLF4J

Ví dụ:

```java
log.error("Invalid transaction: {}",record);
```

6. Không được làm crash toàn bộ parser

7. Phải xử lý exception đầy đủ

8. Viết code clean code:

* method tách nhỏ
* dễ bảo trì
* comment ngắn

### Dry-run CoT Requirement

Trước khi xuất code phải trình bày:

Bước 1:

Phân tích Input

Bước 2:

Xác định các validation rule

Bước 3:

Phác thảo thuật toán xử lý

Bước 4:

Mô tả exception handling strategy

Sau đó mới sinh code hoàn chỉnh:

* TransactionDTO
* TransactionParser

---

## 3. Minh chứng chạy thực tế (Log phản hồi AI)

### Dry-run / Algorithm sketch

Bước 1: Phân tích Input

Input là Raw JSON String chứa danh sách transaction object.

Mỗi object gồm:

* id
* amount
* status
* transactionDate

Dữ liệu có thể chứa lỗi định dạng hoặc lỗi nghiệp vụ.

---

Bước 2: Validation Rules

Rule 1:

```java
id != null
id.isBlank()==false
```

Rule 2:

```java
amount >0
```

Rule 3:

```java
status ∈ {SUCCESS,FAILED}
```

Rule 4:

```java
transactionDate parse được thành LocalDateTime
```

---

Bước 3: Thuật toán

Pseudo code:

```text
Parse JSON array

for each transaction:

    validate id

    validate amount

    validate status

    validate date

    if valid:

        add TransactionDTO vào result

    else:

        log lỗi

return result
```

---

Bước 4: Exception handling strategy

* JsonProcessingException

→ log lỗi và return empty list

* NumberFormatException

→ log record lỗi

* DateTimeParseException

→ log record lỗi

* Exception khác

→ log và tiếp tục

---

### AI Generated Code

#### TransactionDTO.java

```java
package com.securebank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {}
```

---

#### TransactionParser.java

```java
package com.securebank.parser;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.*;

@Slf4j
@Component
@RequiredArgsConstructor
public class TransactionParser {

    private final ObjectMapper objectMapper;

    private static final Set<String> VALID_STATUS=
            Set.of("SUCCESS","FAILED");

    public List<TransactionDTO> parse(String rawJson){

        List<TransactionDTO> result=
                new ArrayList<>();

        try{

            List<Map<String,Object>> records=
                    objectMapper.readValue(
                            rawJson,
                            new TypeReference<>(){}
                    );

            for(Map<String,Object> record:records){

                try{

                    TransactionDTO dto=
                            convert(record);

                    if(dto!=null){
                        result.add(dto);
                    }

                }
                catch(Exception ex){

                    log.error(
                            "Invalid transaction:{}",
                            record,
                            ex
                    );

                }

            }

        }
        catch(Exception ex){

            log.error(
                    "Cannot parse JSON",
                    ex
            );

        }

        return result;
    }

    private TransactionDTO convert(
            Map<String,Object> record){

        String id=
                String.valueOf(
                        record.get("id"));

        if(id==null||id.isBlank()){

            throw new IllegalArgumentException(
                    "Invalid id");
        }

        BigDecimal amount=
                new BigDecimal(
                        String.valueOf(
                                record.get("amount")));

        if(amount.compareTo(
                BigDecimal.ZERO)<=0){

            throw new IllegalArgumentException(
                    "Invalid amount");
        }

        String status=
                String.valueOf(
                        record.get(
                                "status"));

        if(!VALID_STATUS.contains(
                status)){

            throw new IllegalArgumentException(
                    "Invalid status");
        }

        LocalDateTime date=
                LocalDateTime.parse(
                        String.valueOf(
                                record.get(
                                        "transactionDate")));

        return new TransactionDTO(
                id,
                amount,
                status,
                date
        );
    }
}
```

### Sample Runtime Log

```text
INFO Parsing started...

ERROR Invalid transaction:
{id="",amount=500,status=SUCCESS}
java.lang.IllegalArgumentException: Invalid id

ERROR Invalid transaction:
{id=TX002,amount=abc,status=FAILED}
java.lang.NumberFormatException

ERROR Invalid transaction:
{id=TX003,amount=1000,status=PENDING}
java.lang.IllegalArgumentException: Invalid status

INFO Parsing completed.

Valid records count:1
```
