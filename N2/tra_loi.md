## chiều cao phần đầu trang ở 390, 768, 1024, 1280 px; 
390:167.2px
768:112.8px
1024:71.2px
1280:71.2px
## Bề rộng nhỏ nhất (từ 768 px, kéo dần bằng chế độ thiết bị) mà ba khối nằm gọn một hàng, và vì sao số đó khác 768.
Đặt thử flex-basis: 50%ở khối 768 px thì mỗi dòng chỉ có 1 thẻ , rộng 736 px.
Giải thích thích. Danh sách .tour-listrộng 768 - 32 = 736 px, nên 50% là 368 px.
- Hai thẻ và khoảng cách cần thiết 368 + 16 + 368 = 752 px, lớn hơn 736 px, nên gắn thẻ thứ hai xuống dòng. Vì flex-growbằng 1, mỗi thẻ giãn ra hết dòng.

## Đối chiếu: 168 px ở 390 px, 113.6 px ở 768 px, 72 px ở 1024 px.
|Bảo toàn hình|Số thẻ mỗi dòng| Bề rộng thẻ|
|---|---|---|
|390 px|1|358 px|
768 px|2|360 px
1024 px|4|236 px
1280 px|4|300 px