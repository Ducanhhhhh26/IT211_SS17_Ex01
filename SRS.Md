Trong vai trò lập trình viên Backend của một hệ thống đặt vé rạp phim trực tuyến, bạn chịu trách nhiệm xây dựng tính năng xác thực và ủy quyền cho người dùng. Khi người dùng đăng nhập thành công, hệ thống cần cấp một "vé điện tử" hay chính là JSON Web Token (JWT) để duy trì phiên làm việc. JWT này sẽ là cơ sở để hệ thống xác định danh tính và quyền hạn của người dùng trong các giao dịch tiếp theo, ví dụ như chọn ghế, thực hiện đặt vé, hoặc xem lịch sử đặt vé. Để triển khai tính năng này một cách hiệu quả và bảo mật, thư viện JJWT đã được lựa chọn.

Quy tắc nghiệp vụ

Để đảm bảo JWT đáp ứng đúng yêu cầu của hệ thống đặt vé, các quy tắc nghiệp vụ sau cần được tuân thủ:

Thông tin người dùng: Token JWT phải chứa các thông tin định danh cần thiết như 'userId' và 'roles' để hệ thống có thể phân quyền và cá nhân hóa trải nghiệm người dùng.
Thời gian hiệu lực: Token JWT phải có thời gian hết hạn hợp lý (ví dụ: 1 giờ) để tăng cường bảo mật, tránh các cuộc tấn công replay hoặc sử dụng token cũ trong thời gian dài.
Vấn đề hiện tại

Mặc dù JWT đã được tạo thành công, nhưng hệ thống đang gặp phải một vấn đề nghiêm trọng: token không thể được giải mã hoặc xác thực chính xác bằng cùng một Secret Key. Điều này dẫn đến lỗi xác thực người dùng và việc không thể trích xuất thông tin cần thiết từ token khi người dùng cố gắng thực hiện các hành động tiếp theo trên hệ thống.

Mã nguồn

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.security.Keys;
import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;

public class MovieTicketJwtExample {

    public static void main(String[] args) {
        // (1) Tạo ra Secret Key
        Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

        // (2) Định nghĩa claims
        Map<String, Object> claims = new HashMap<>();
        claims.put("userId", 123L);
        claims.put("roles", "USER");

        // (3) Thiết lập thời gian phát hành và hết hạn
        Date now = new Date();
        Date expiration = new Date(now.getTime() + 3600 * 1000); // 1 giờ

        // (4) Xây dựng và ký JWT
        String jwtToken = Jwts.builder()
                .setClaims(claims)
                .setSubject("user@movieticket.com")
                .setIssuedAt(now)
                .setExpiration(expiration)
                .signWith(key, SignatureAlgorithm.HS256)
                .compact();

        System.out.println("Generated JWT: " + jwtToken);

        // --- Lỗi ở đây: Sử dụng một key MỚI để giải mã --- (Lỗi logic cố ý)
        Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256); 

        try {
            Jwts.parserBuilder()
                    .setSigningKey(differentKey) 
                    .build()
                    .parseClaimsJws(jwtToken);
            System.out.println("JWT is valid and verified!");

            String subject = Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().getSubject();
            Long userId = (Long) Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().get("userId");
            String roles = (String) Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().get("roles");

            System.out.println("Subject: " + subject);
            System.out.println("User ID: " + userId);
            System.out.println("Roles: " + roles);
        } catch (Exception e) {
            System.err.println("Invalid JWT: " + e.getMessage());
        }
    }
}
Yêu cầu nộp bài

Phần 1 - Phân tích logic: Dựa vào thông báo lỗi 'Invalid JWT' khi chạy 'MovieTicketJwtExample', hãy giải thích tại sao JWT lại không hợp lệ. Điều này liên quan đến quy trình tạo và xác minh JWT như thế nào?
Phần 2 - Thực thi: Chỉnh sửa mã nguồn Java ở trên để đảm bảo JWT được tạo ra và có thể giải mã/xác minh thành công. Sau khi sửa, hãy in ra các thông tin 'userId', 'roles' và 'subject' từ payload của JWT đã được xác minh.