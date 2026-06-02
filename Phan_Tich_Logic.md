# Phần 1 - Phân tích logic

## Tại sao JWT không hợp lệ trong mã nguồn ban đầu?

Trong mã nguồn ban đầu, lỗi "Invalid JWT" xảy ra do sự không khớp về **Secret Key** trong quá trình ký (Signing) và xác minh (Verification) token:

1.  **Quy trình tạo (Ký):** Token được ký bằng một khóa bí mật được khởi tạo ngẫu nhiên (`key`). Chữ ký này được tạo ra dựa trên nội dung của Header, Payload và khóa bí mật này.
2.  **Quy trình xác minh:** Mã nguồn ban đầu lại tạo ra một khóa bí mật **mới** (`differentKey`) bằng lệnh `Keys.secretKeyFor(SignatureAlgorithm.HS256)`. Mặc dù cùng sử dụng thuật toán HS256, nhưng vì được tạo ngẫu nhiên nên `differentKey` hoàn toàn khác với `key` ban đầu.
3.  **Hệ quả:** Khi thư viện JJWT thực hiện `parseClaimsJws(jwtToken)` với `differentKey`, nó sẽ tính toán lại chữ ký và thấy rằng nó không khớp với chữ ký đính kèm trong `jwtToken`. Điều này dẫn đến ngoại lệ xác thực (SignatureException), và chương trình nhảy vào khối `catch` in ra thông báo "Invalid JWT".

## Nguyên lý bảo mật của JWT
JWT dựa trên nguyên tắc: Chỉ những bên sở hữu Khóa Bí mật hợp lệ mới có thể tạo ra hoặc xác minh tính toàn vẹn của token. Nếu khóa dùng để xác minh khác với khóa dùng để ký, hệ thống sẽ coi token đó là giả mạo hoặc đã bị can thiệp, từ đó từ chối truy cập.

