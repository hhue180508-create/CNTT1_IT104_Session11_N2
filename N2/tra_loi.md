## chiều cao phần đầu trang ở 390, 768, 1024, 1280 px; 
390:167.2px
768:112.8px
1024:71.2px
1280:71.2px
## Bề rộng nhỏ nhất (từ 768 px, kéo dần bằng chế độ thiết bị) mà ba khối nằm gọn một hàng, và vì sao số đó khác 768.
Chiều rộng nhỏ nhất để ba khối nằm trong một hàng
807 px (làm trên Chrome, Linux). Ở 806 px, menu vẫn nằm ở hàng thứ hai.
Số này khác 768 vì flex-wrap xuống dòng theo nội dung rộng, không theo điểm ngắt. Một hàng cần thiết:
Tên: khoảng 92,6 px Ô tìm sân: khoảng 357,7 px Menu (cách nhau 1rem): khoảng 292,1 px Hai khoảng cách của .site-header: 32 px đệm trái và phải: 32 px
Tổng khoảng 806,4 px, cần ít nhất 807 px. Ở 768 px chưa đủ chỗ nên menu xuống dòng.
Điểm ngắt 768 px chỉ quyết định khi nào thay đổi theo chiều ngang, còn việc làm vừa phải một hàng hay không phụ thuộc vào nội dung.
