So sánh Post và Put 
-Mục đích: Post là tạo dữ liệu
           Put  là cập nhật dữ liệu
-Idempotent:Post không có
            Put có
-Khi gọi nhiều lần : Post tạo nhiều kết quả mới 
                     Put kết quả vẫn vậy
-Dùng khi : Post: Server tự sinh id
            Put:Client biết trước id

=> người B đúng vì đơn hàng đang tạo mới,orderId tự sinh,người dùng không biết trước id => dùng Post /api/v1/orders