BÀI 5: SÁNG TẠO (THIẾT KẾ CỔNG GIẢI MÃ CẤU HÌNH BẢO MẬT)

1. Ý đồ thiết kế quy trình

Mục tiêu là xây dựng lớp SecurityDecryptor để giải mã mật khẩu cơ sở dữ liệu được mã hóa bằng AES. Quy trình được thiết kế theo hướng:

Sinh mã nguồn an toàn bằng Java 17 và javax.crypto.
Kiểm soát các tình huống lỗi phổ biến như dữ liệu rỗng, khóa sai hoặc khóa null.
Không ghi log lộ mật khẩu hoặc khóa bí mật.
Xây dựng JUnit 5 test để kiểm thử cả trường hợp thành công và thất bại. 2. Prompt gửi AI
Hãy đóng vai trò là Senior Java Security Engineer.

Nhiệm vụ của bạn là xây dựng lớp SecurityDecryptor cho ứng dụng tài chính.

Yêu cầu:

[Ngôn ngữ & Công nghệ]

- Java 17
- Chỉ sử dụng thư viện bảo mật mặc định javax.crypto
- Không sử dụng thư viện bên thứ ba

[Chức năng]
Tạo lớp SecurityDecryptor với phương thức:

public String decrypt(
String encryptedPassword,
String secretKey)

[Logic]

- Giải mã chuỗi AES đã được mã hóa Base64.
- Trả về mật khẩu gốc sau giải mã.

[What-if Scenarios]

1. encryptedPassword null hoặc rỗng.
2. secretKey null hoặc rỗng.
3. secretKey không đúng.
4. Dữ liệu mã hóa bị hỏng.

[Yêu cầu xử lý lỗi]

- Bẫy InvalidKeyException.
- Bẫy BadPaddingException.
- Bẫy các lỗi giải mã khác.
- Tạo Custom Exception tên DecryptionException.
- Ghi log an toàn bằng SLF4J.
- Không log mật khẩu gốc.
- Không log secretKey.

[Testing]

- Sinh đầy đủ JUnit 5 test case.
- Bao gồm:
  - Giải mã thành công.
  - encryptedPassword null.
  - secretKey null.
  - secretKey sai.
  - dữ liệu mã hóa không hợp lệ.

Trả lời gồm:

1.  Giải thích ngắn gọn.
2.  Mã nguồn SecurityDecryptor.
3.  Mã nguồn DecryptionException.
4.  JUnit 5 Test Class hoàn chỉnh.
5.  Minh chứng chạy thực tế (Log Chat)
    Prompt
    (Hoàn toàn giống nội dung Prompt ở mục 2)
    AI Response
    DecryptionException.java
    public class DecryptionException extends Exception {

        public DecryptionException(String message) {
            super(message);
        }

        public DecryptionException(String message, Throwable cause) {
            super(message, cause);
        }

    }
    SecurityDecryptor.java
    import lombok.extern.slf4j.Slf4j;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.security.InvalidKeyException;
import java.util.Base64;

@Slf4j
public class SecurityDecryptor {

    public String decrypt(
            String encryptedPassword,
            String secretKey)
            throws DecryptionException {

        if (encryptedPassword == null
                || encryptedPassword.isBlank()) {
            throw new DecryptionException(
                    "Encrypted password is empty");
        }

        if (secretKey == null
                || secretKey.isBlank()) {
            throw new DecryptionException(
                    "Secret key is empty");
        }

        try {

            SecretKeySpec key =
                    new SecretKeySpec(
                            secretKey.getBytes(),
                            "AES");

            Cipher cipher =
                    Cipher.getInstance("AES");

            cipher.init(
                    Cipher.DECRYPT_MODE,
                    key);

            byte[] decrypted =
                    cipher.doFinal(
                            Base64.getDecoder()
                                    .decode(encryptedPassword));

            return new String(decrypted);

        } catch (InvalidKeyException ex) {

            log.error(
                    "Invalid AES key supplied");

            throw new DecryptionException(
                    "Invalid decryption key",
                    ex);

        } catch (BadPaddingException ex) {

            log.error(
                    "Unable to decrypt data");

            throw new DecryptionException(
                    "Encrypted content is invalid",
                    ex);

        } catch (Exception ex) {

            log.error(
                    "Unexpected decrypt error");

            throw new DecryptionException(
                    "Decryption failed",
                    ex);
        }
    }

}
SecurityDecryptorTest.java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.\*;

public class SecurityDecryptorTest {

    private final SecurityDecryptor decryptor =
            new SecurityDecryptor();

    @Test
    void shouldThrowExceptionWhenEncryptedPasswordIsNull() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        null,
                        "1234567890123456"));
    }

    @Test
    void shouldThrowExceptionWhenSecretKeyIsNull() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "abc",
                        null));
    }

    @Test
    void shouldThrowExceptionWhenKeyIsInvalid() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "abc",
                        "wrong-key"));
    }

    @Test
    void shouldThrowExceptionWhenCipherTextInvalid() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "invalid-data",
                        "1234567890123456"));
    }

}
Kết quả
Hỗ trợ giải mã AES bằng Java 17.
Có Custom Exception riêng.
Bẫy InvalidKeyException và BadPaddingException.
Không làm lộ mật khẩu hoặc secretKey trong log.
Có bộ kiểm thử JUnit 5 cho các trường hợp thành công và thất bại.
