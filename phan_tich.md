# Phần 1 - Phân tích logic

Nguyên nhân JWT không hợp lệ nằm ở đoạn mã sau:

```java
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

JWT được tạo và ký bằng `key`.

Nhưng khi xác thực lại sử dụng:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Jwts.parserBuilder()
    .setSigningKey(differentKey)
    .build()
    .parseClaimsJws(jwtToken);
```

`differentKey` là một Secret Key hoàn toàn mới và khác với `key`.

## Quy trình JWT hoạt động như thế nào?

### Bước 1: Tạo JWT

Server tạo JWT và ký bằng Secret Key:

```java
.signWith(key, SignatureAlgorithm.HS256)
```

Quá trình này sinh ra chữ ký (signature) dựa trên:

* Header
* Payload
* Secret Key

### Bước 2: Xác minh JWT

Khi nhận JWT từ client, server sẽ:

1. Tách Header, Payload, Signature.
2. Dùng Secret Key để tính lại Signature.
3. So sánh Signature mới với Signature trong token.

Nếu:

```text
Signature tính lại == Signature trong token
```

→ Token hợp lệ.

Ngược lại:

```text
Signature tính lại != Signature trong token
```

→ Token không hợp lệ.

---

Trong chương trình:

```java
key
```

và

```java
differentKey
```

là hai khóa khác nhau.

Do đó Signature được tạo bằng:

```java
key
```

không thể được xác minh bằng:

```java
differentKey
```

nên JJWT ném ra ngoại lệ kiểu:

```text
SignatureException
```

hoặc

```text
JWT signature does not match locally computed signature
```

và in:

```text
Invalid JWT: ...
```

---

## Sai lầm phổ biến trong thực tế

Nhiều người viết:

```java
Keys.secretKeyFor(SignatureAlgorithm.HS256)
```

ở cả nơi tạo token và nơi xác thực token.

Điều này luôn sinh ra khóa mới mỗi lần chạy nên token sẽ không bao giờ xác thực được.

Trong ứng dụng thực tế, Secret Key phải được:

* Lưu trong cấu hình (`application.properties`)
* Hoặc biến môi trường
* Hoặc kho bí mật (Vault)

và dùng chung cho cả tạo lẫn xác minh JWT.