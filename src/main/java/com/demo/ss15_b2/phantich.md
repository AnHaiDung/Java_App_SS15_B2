1. Câu lệnh UPDATE trong OrderRepository không tác động được vào CSDL vì 2 thiếu sót kỹ thuật nghiêm trọng trong Spring Data JPA:
   - Thiếu Annotation @Modifying
   - Thiếu quản lý giao dịch @Transactional