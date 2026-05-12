Phân tích
Tại sao thiếu CascadeType.ALL gây lỗi? Khi bạn lưu Prescription (Đơn thuốc) mà các PrescriptionDetail bên trong chưa được lưu, Hibernate sẽ báo lỗi vì nó thấy một đối tượng "vô danh" (transient). CascadeType.ALL ra lệnh: "Nếu tôi lưu Đơn thuốc, hãy tự động lưu luôn các chi tiết bên trong nó".

Tại sao dùng FetchType.LAZY? Để tối ưu hiệu năng. Bạn chỉ muốn tải danh sách chi tiết thuốc khi thực sự cần dùng đến (gọi hàm getDetails()). Nếu dùng EAGER, mỗi khi truy vấn 1 đơn thuốc, nó sẽ kéo theo hàng chục dòng chi tiết làm chậm hệ thống.
