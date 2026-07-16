# BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Tình huống nghiệp vụ

Nhóm dự án TechShop cần viết một class Java (`PaymentValidator`) để kiểm tra tính hợp lệ của số thẻ tín dụng (thuật toán Luhn) trước khi gửi API thanh toán. Có 3 phương án prompt được đề xuất (A, B, C) — cần lựa chọn phương án tối ưu và phân tích rủi ro của các phương án còn lại.

---

## 2. Đáp án lựa chọn

> ✅ **Phương án tối ưu: Phương án B**

```text
Đóng vai Senior Java Developer. Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng.
Ngữ cảnh: Hệ thống E-commerce, cần validate trước khi gửi API thanh toán.
Ràng buộc: Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái.
Định dạng: Chỉ trả về mã nguồn Java trong một code block, không giải thích.
```

---

## 3. Phân tích lý do chọn Phương án B (theo cấu trúc 5 thành phần của Prompt)

* **Vai trò (Role) — "Đóng vai Senior Java Developer":**
  * Định hình văn phong và chất lượng code theo chuẩn của một lập trình viên có kinh nghiệm (đặt tên biến rõ ràng, xử lý edge case, tuân thủ coding convention), thay vì một đoạn code sinh viên tùy tiện.
  * Giúp AI ưu tiên các best practice của Java hiện đại thay vì cách viết code tối giản, thiếu kiểm soát lỗi.

* **Mục tiêu (Goal) — "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng":**
  * Xác định rõ ràng đối tượng cần tạo ra là MỘT class cụ thể với MỘT chức năng duy nhất (Single Responsibility), tránh AI lan man sang các chức năng không liên quan.

* **Ngữ cảnh (Context) — "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán":**
  * Giúp AI hiểu class này nằm ở tầng nào trong luồng nghiệp vụ (validate trước khi gọi API bên thứ 3), từ đó thiết kế method trả về đúng kiểu dữ liệu phù hợp để tích hợp (ví dụ `boolean` hoặc `void` + exception) thay vì đoán mò mục đích sử dụng.

* **Ràng buộc (Constraints) — "Java 17, thuật toán Luhn, ném IllegalArgumentException khi thẻ rỗng hoặc chứa chữ cái":**
  * Đây là thành phần quan trọng nhất giúp loại bỏ tối đa hallucination: AI không cần tự suy đoán thuật toán kiểm tra thẻ nào (MD5, checksum tự chế...) mà buộc phải dùng đúng Luhn — thuật toán chuẩn ngành cho việc validate số thẻ.
  * Việc chỉ định rõ loại Exception và điều kiện ném lỗi giúp code sinh ra khớp với coding convention xử lý lỗi sẵn có của dự án (ví dụ dự án đã có `@RestControllerAdvice` bắt `IllegalArgumentException` → trả về `400 Bad Request`), đảm bảo tính nhất quán khi tích hợp.
  * Chỉ định phiên bản Java 17 giúp AI được phép dùng các cú pháp mới (record, pattern matching, text block...) nếu phù hợp, tránh code lỗi thời hoặc không tương thích.

* **Định dạng (Format) — "Chỉ trả về mã nguồn Java trong một code block, không giải thích":**
  * Đảm bảo output sạch, có thể copy-paste trực tiếp vào IDE mà không cần lọc bỏ phần văn bản giải thích xen kẽ — tối ưu cho workflow thực tế của lập trình viên khi làm việc với AI trong IDE (Copilot-style).

**Kết luận:** Phương án B hội tụ đủ 5 thành phần (Role – Goal – Context – Constraints – Format), là dạng prompt có tính xác định (deterministic) cao nhất, giảm thiểu tối đa khả năng AI tự suy diễn sai hoặc sinh ra thứ không cần thiết.

---

## 4. Phân tích lỗ hổng, rủi ro của Phương án A và C

### Phương án A — "Viết cho tôi một class Java... Code ngắn gọn thôi nhé."

* **Thiếu Ngữ cảnh (Context):** Không nêu đây là hệ thống E-commerce hay mục đích dùng để validate trước khi gọi API thanh toán → AI không biết cần thiết kế method trả về kiểu dữ liệu nào để tích hợp, có thể chỉ `System.out.println` kết quả thay vì trả về `boolean`/ném exception.
* **Thiếu Ràng buộc (Constraints):**
  * Không chỉ định version Java → rủi ro AI dùng cú pháp cũ (Java 8) hoặc quá mới không tương thích với dự án.
  * Không yêu cầu cụ thể "thuật toán Luhn" → AI có thể tự chọn cách kiểm tra khác (ví dụ chỉ kiểm tra độ dài chuỗi số, hoặc bịa ra một công thức không đúng chuẩn) — đây chính là dạng **hallucination về logic nghiệp vụ**, rất nguy hiểm vì lỗi sẽ không lộ ra ngay mà chỉ phát hiện khi có giao dịch thẻ không hợp lệ lọt qua.
  * Không yêu cầu xử lý lỗi đầu vào (thẻ rỗng, chứa chữ cái) → dễ phát sinh `NumberFormatException` không kiểm soát khi chạy thực tế.
* **"Code ngắn gọn thôi nhé":** Yêu cầu mơ hồ, có thể khiến AI cắt bỏ luôn phần xử lý ngoại lệ hoặc validate input để "cho gọn", làm giảm chất lượng và độ an toàn của code trong môi trường production.
* **Thiếu Định dạng (Format):** Không giới hạn output → AI có thể trả về kèm giải thích dài dòng, phải tốn công lọc lại trước khi đưa vào codebase.

### Phương án C — "...sinh thêm cả database SQL... hướng dẫn cài đặt database và kết nối JDBC luôn nhé."

* **Sai lệch ngữ cảnh nghiêm trọng (Scope Creep):** Yêu cầu ban đầu chỉ cần MỘT class validate logic (không trạng thái, không cần lưu trữ), nhưng prompt lại yêu cầu thêm database SQL để "lưu thông tin thẻ" — đây là một **rủi ro bảo mật nghiêm trọng** vì lưu trữ số thẻ tín dụng (PAN) trực tiếp trong DB nội bộ vi phạm chuẩn PCI-DSS; một AI thiếu kiểm soát có thể tạo ra schema lưu plain-text số thẻ, dẫn đến lỗ hổng bảo mật thực sự nếu bị copy vào dự án.
* **Không có Vai trò (Role) và Ràng buộc kỹ thuật:** Không chỉ định vai trò Senior Developer hay yêu cầu tuân thủ chuẩn bảo mật, nên AI không có "bộ lọc" để cảnh báo hoặc từ chối đề xuất lưu trữ dữ liệu nhạy cảm sai cách.
* **Lan man mục tiêu (Goal bị pha loãng):** Yêu cầu đồng thời 3 việc không liên quan chặt chẽ (validate logic + thiết kế DB + hướng dẫn cài đặt/kết nối JDBC) khiến AI phải chia nhỏ sự tập trung, dễ sinh ra từng phần hời hợt, thiếu chiều sâu, thay vì một class `PaymentValidator` chất lượng cao đúng như nhu cầu gốc.
* **Rủi ro hallucination về hướng dẫn cài đặt:** Việc yêu cầu "hướng dẫn cài đặt database" mà không nêu rõ hệ quản trị CSDL, phiên bản, môi trường (Docker/local) dễ khiến AI tự bịa ra các bước cài đặt chung chung, không khớp với hạ tầng thực tế của dự án TechShop.
