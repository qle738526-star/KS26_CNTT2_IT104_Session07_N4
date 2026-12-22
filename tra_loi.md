
Câu 1. Phần tử được chọn là thẻ p có class site-name chứa tên phòng khám Nha khoa Răng Xinh. Vì header có z-index bằng 10, còn .overlay chưa được đặt z-index nên header nằm trên lớp phủ và nhận thao tác chuột.

Câu 2. Nếu bỏ position: relative của .dialog, nút "Đóng" sẽ lấy .overlay làm điểm tựa vì đây là phần tử tổ tiên gần nhất có position khác static, cụ thể là position: fixed.