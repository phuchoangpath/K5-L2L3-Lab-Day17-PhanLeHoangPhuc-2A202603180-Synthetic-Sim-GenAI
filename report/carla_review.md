# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường hơi bóng ẩm nhưng không thấy hạt mưa rơi dù kịch bản S-01 đặt mức mưa 42. Xe buýt nằm chắn ngang qua cả vạch vàng đôi, bóng dưới gầm yếu nên bánh xe nhìn hơi lơ lửng. Người đi bộ đi ngay trước giữa thân xe, lộ toàn thân, còn xung quanh hoàn toàn vắng xe con hay người khác.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều ôm sát, đúng lớp, không sót vật nào. Mép phải box xe buýt hơi rộng ra một chút vì bao cả gương chiếu hậu, chấp nhận được nên giữ cả hai nhãn.
- Cần cải thiện kịch bản: Tăng mức mưa lên khoảng 70–80 để thấy rõ hạt mưa; đặt xe buýt đỗ đúng làn bên phải thay vì chắn ngang đường; thêm xe con và người đi bộ trong tầm nhìn camera, có thêm góc người mới ló ra từ mép xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ảnh bị lỗi vật lý khá nặng: thân cây trên dải phân cách bên trái mọc xuyên thẳng qua đuôi xe buýt, tán lá trồi cả lên nóc. Bánh sau xe buýt lún vào mép dải phân cách, đầu xe lại dí sát tường bê tông bên phải. Mặt đường bóng nhưng không thấy mưa; người đi bộ vẫn giống hệt mẫu ở ảnh 01 và xung quanh không có xe nào khác.
- Nhận xét nhãn: Mask xe buýt bị tán cây cắt mất một mảng ở góc trên bên trái (visibility còn khoảng 0,94), còn nhãn người đi bộ ôm sát và đúng. Dù nhãn vẽ đúng theo ảnh nhưng nên loại bỏ hẳn frame này vì lỗi cây xuyên xe không có thật.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm khi đặt xe buýt để không đâm vào cây, tường hay dải phân cách; xoay xe buýt xuôi theo làn đường và thay đổi ngoại hình người đi bộ cho đỡ lặp.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư buổi tối có đèn đường và đèn đỏ ở phía xa bên phải, mặt đường ẩm nhưng không thấy mưa rơi. Xe buýt nằm chắn ngang vạch vàng đôi ngay giữa giao lộ nên nhìn khá giả. Vẫn là cùng một người đi bộ đi trước thân xe, không bị che khuất, còn cả ngã tư lại trống trơn không có chiếc xe con nào.
- Nhận xét nhãn: Cả hai nhãn xe buýt và người đi bộ đều khớp sát đường viền, đúng lớp và không sót vật thể nào trong ảnh, nên giữ lại.
- Cần cải thiện kịch bản: Thêm vài xe con dừng chờ đèn đỏ hoặc đi qua ngã tư trong khung hình; tăng mưa để thấy vệt nước và ánh đèn phản chiếu rõ hơn; cho người băng qua gần đầu hoặc đuôi xe buýt để có độ che khuất.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bối cảnh trùng đoạn đường với ảnh 02 nhưng camera lùi xa hơn một chút. Thân cây bên trái che mất phần đuôi xe buýt, bánh sau xe vẫn leo lên dải phân cách. Người đi bộ đi ngay trên dải phân cách sát bánh sau. Điểm khá hơn là có thêm một xe con màu đỏ chạy trên nhánh đường bên phải; tuy nhiên vẫn không thấy hạt mưa.
- Nhận xét nhãn: Cả ba nhãn (xe buýt, người đi bộ và xe con bên phải) đều ôm sát, đúng lớp. Thân cây che một phần đuôi xe buýt được tách mask rất gọn, nên giữ đủ cả ba nhãn.
- Cần cải thiện kịch bản: Giảm lặp lại cùng một đoạn đường; giữ xe buýt dưới lòng đường không leo lên dải phân cách; đặt người đi bộ bước từ sau xe buýt xuống đường thay vì đi trên dải phân cách.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm khá gần camera nên chiếm gần hết chiều ngang ảnh, chắn ngang vạch vàng đôi và bánh trước chạm sát vỉa hè lát gạch cùng bồn hoa bên phải. Mặt đường hơi ướt nhưng không có hạt mưa. Người đi bộ đi ngay giữa đường trước thân xe; phía sau xe buýt có xe con bị che gần hết, chỉ hắt ánh đèn đỏ mờ xuống đường.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều chuẩn. Tuy nhiên có một nhãn xe con lấp ló dưới gầm xe buýt chỉ mỏng khoảng 5 pixel (visibility 0,01), mắt thường không thể nhận ra đó là ô tô — nên lọc bỏ nhãn này để tránh gây nhiễu.
- Cần cải thiện kịch bản: Đặt quy tắc lọc bỏ nhãn có độ che khuất quá cao hoặc kích thước quá bé; giữ khoảng cách xe buýt đúng 10–12 m như S-01 và không để mũi xe đâm sát vỉa hè, bồn hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong có vạch trắng đứt bên trái, nhà dân và hàng rào bên phải. Xe buýt đặt chắn ngang lòng đường, mũi xe sát vỉa hè. Trời tối hơi có sương nhẹ ở phía xa bên trái nhưng vẫn không thấy mưa rơi. Chỉ có một người đi bộ đi ngang trước nửa đầu xe buýt, không có phương tiện nào khác.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều bám sát vật thể, đúng lớp, không bỏ sót gì nên giữ cả hai.
- Cần cải thiện kịch bản: Đặt xe buýt xuôi theo hướng đường cong thay vì chắn ngang sát hàng rào; thêm xe chạy cùng chiều và ngược chiều trong tầm nhìn; tăng hiệu ứng mưa rõ hơn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường có dải phân cách bên trái và tòa nhà gạch đỏ bên phải. Có thêm một xe con màu xanh đậm ở làn đối diện bên trái (bị cắt nhẹ ở mép ảnh) nên cảnh đỡ trống hơn. Xe buýt vẫn chắn ngang với đuôi nhô sang dải phân cách, người đi bộ đi giữa làn trước thân xe. Dưới gầm xe buýt có một xe con khác bị che gần hết, chỉ lộ phần gầm và hắt ánh đèn đỏ. Vẫn không thấy hạt mưa.
- Nhận xét nhãn: Nhãn xe buýt, người đi bộ và xe con màu xanh bên trái đều rõ và sát, nên giữ. Riêng xe con dưới gầm xe buýt chỉ lộ một dải dẹt cao khoảng 18 pixel (visibility 0,18), nhìn không rõ hình dáng xe nên lọc bỏ.
- Cần cải thiện kịch bản: Bổ sung bộ lọc các vật thể chỉ lộ phần gầm dưới xe buýt; xoay góc xe buýt tự nhiên hơn để xe phía sau lộ thân rõ hơn thay vì bị che gần kín.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh lại chụp bên trong hầm chui (có tường gạch trắng, trụ bê tông và đèn trần), sai hẳn bối cảnh đêm mưa ngoài trời của S-01. Dù ở trong hầm kín nhưng mặt đường vẫn bóng loáng như mới mưa xong. Xe buýt chắn kín bề rộng từ trụ bê tông đến tường hầm, rất phi thực tế; người đi bộ đứng gần bánh sau và không bị che.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều khớp sát. Dưới đuôi xe buýt có một nhãn xe con chỉ cao khoảng 9 pixel (visibility 0,03), gần như chỉ là vệt đen không nhận dạng được — cần lọc bỏ.
- Cần cải thiện kịch bản: Loại các điểm đặt trong hầm chui khỏi kịch bản đêm mưa; không đặt xe buýt chắn ngang đường hầm; lọc bỏ các nhãn bị che khuất gần hết.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường cạnh tòa nhà trắng có nhiều cục nóng điều hòa bên phải. Xe buýt nằm chắn ngang làn đường, bánh trước bên phải hơi leo lên mép vỉa hè. Mặt đường ẩm bóng phản chiếu đèn nhưng không thấy mưa. Người đi bộ đi ngang trước thân xe, lộ toàn thân; không thấy xe con hay người nào khác.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều sạch, sát vật thể, không sót nhãn nào nên giữ lại.
- Cần cải thiện kịch bản: Giữ xe buýt gọn trong lòng đường không leo vỉa hè; bổ sung thêm xe con ở làn bên trái và người đi bộ trên vỉa hè; làm rõ hiệu ứng hạt mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư có nhà và bãi cỏ ven đường bên phải. Bánh trước xe buýt lún hẳn vào bãi cỏ, thân xe chắn ngang khúc cua. Góc dưới bên trái mặt đường bị lộ rõ vết ghép bề mặt đa giác khá giả. Trời tối, không thấy hạt mưa; người đi bộ đi sát bánh sau xe buýt, xung quanh không có xe nào khác.
- Nhận xét nhãn: Cả hai nhãn xe buýt và người đi bộ đều ôm sát, đúng lớp, không bỏ sót gì nên giữ lại.
- Cần cải thiện kịch bản: Không đặt xe buýt cắt ngang khúc cua và đâm vào bãi cỏ; kiểm tra lại chất lượng bề mặt đường ở khu dân cư; thêm xe lưu thông và tăng mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai chiều có tường gạch và dải cỏ hai bên, thêm cây lá vàng cạnh mũi xe buýt. Mặt đường ướt ở góc dưới bên trái lộ rõ các ô vuông lặp lại khá thô, không thấy hạt mưa rơi. Xe buýt chắn ngang vạch vàng đôi, đầu xe chạm mép cỏ; chỉ có một người đi bộ đi trước thân xe, không có xe con nào khác.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều gọn và chính xác, không sót vật thể nào nên giữ cả hai.
- Cần cải thiện kịch bản: Xử lý lỗi lặp ô vuông trên mặt đường ướt; tăng cường hiệu ứng mưa rơi thật; thêm xe con ở làn đối diện và thay đổi trang phục người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở khá gần camera, chắn ngang vạch vàng đôi trước tòa chung cư màu be bên phải, lốp trước nhìn hơi lún nhẹ xuống mặt đường. Người đi bộ đứng ngay trước bánh sau xe buýt, lộ hoàn toàn. Mặt đường ẩm bóng nhưng không thấy hạt mưa và không có thêm xe hay người nào khác trong khung hình.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều ôm sát, đúng lớp, không bị lệch hay sót nên giữ lại.
- Cần cải thiện kịch bản: Đẩy xe buýt ra đúng khoảng 10–12 m để không che kín hậu cảnh; chỉnh lại độ cao bánh xe tránh lún mặt đường; thêm xe đỗ hoặc chạy dọc khu chung cư.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường chắn bê tông bên phải và dải phân cách bên trái giống ảnh 02 và 04. Mũi xe buýt dí sát tường đến mức đèn pha rọi thành một vòng tròn trắng gắt ngay trên mặt tường, trông rất thiếu tự nhiên. Phía sau đuôi xe buýt bên trái có một xe con tối màu ló phần đầu bật đèn, còn dưới gầm đuôi xe có thêm một xe nữa bị che gần kín. Người đi bộ đi giữa đường trước thân xe; không thấy hạt mưa.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều chuẩn. Xe con ló đầu bên trái (visibility 0,27) tuy nhỏ nhưng vẫn thấy đèn pha và đầu xe nên có thể giữ làm ca che khuất khó. Còn nhãn xe con dưới gầm đuôi xe buýt chỉ mỏng 6 pixel (visibility 0,03), không nhìn rõ gì nên cần lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt quay đầu sát tường chắn gây chói đèn bất thường; giảm lặp lại đoạn đường này; lọc bỏ các nhãn bị che khuất quá nặng.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Góc chụp gần như trùng hệt ảnh 04 (cùng tường bê tông, dải phân cách có cột đèn và cả chiếc xe thể thao màu đỏ ở nhánh đường bên phải). Xe buýt vẫn chắn ngang đường, đuôi nhô sang dải phân cách. Người đi bộ bước ngang gần bánh sau, bàn chân hơi có cảm giác lơ lửng do bóng mờ. Mặt đường bóng nhưng không thấy hạt mưa.
- Nhận xét nhãn: Cả ba nhãn (xe buýt, người đi bộ và xe đỏ bên phải bị cắt nhẹ ở mép ảnh) đều ôm sát, đúng lớp, không bỏ sót gì nên giữ đủ cả ba.
- Cần cải thiện kịch bản: Giãn khoảng cách lấy mẫu hoặc đổi vị trí chụp để tránh hai ảnh gần như trùng nhau (ảnh 04 và 14); cải thiện bóng tiếp xúc dưới chân người đi bộ và tăng độ rõ của mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại thêm một ảnh lặp đoạn đường tường bê tông và dải phân cách giống ảnh 02, 04, 13, 14. Lần này không bị cây xuyên qua, nhưng bánh sau xe buýt bị lún sâu vào dải phân cách bên trái và mũi xe sát tường bên phải. Người đi bộ đi sát bánh trước xe buýt, lộ toàn thân; khung hình hoàn toàn vắng xe cộ khác và không thấy hạt mưa.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều sát và đúng lớp, không sót vật thể nào nên giữ lại (chỉ lưu ý lỗi bánh sau bị lún).
- Cần cải thiện kịch bản: Hạn chế chụp lặp đi lặp lại trên đoạn đường tường chắn này; bật kiểm tra mép vỉa hè để bánh xe không bị lún; đặt xe cộ xung quanh nằm trong tầm nhìn camera thay vì toàn bộ bị khuất phía sau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Con phố nhỏ có nhà đá bên trái, vỉa hè bên phải có ghế đá, thùng rác nghiêng và hàng rào cây. Điểm tốt là ảnh có thêm một người đi bộ nữ mặc áo xanh đứng trên vỉa hè phải nên đỡ đơn điệu. Tuy vậy xe buýt vẫn chắn kín hết bề rộng lòng đường, mũi sát vỉa hè; người đi bộ chính đi trước bánh trước; không có xe con nào và không thấy hạt mưa.
- Nhận xét nhãn: Cả ba nhãn (xe buýt và hai người đi bộ) đều ôm sát, đúng lớp. Box xe buýt hơi chồng nhẹ sang người đứng trên vỉa hè do gương chiếu hậu, hoàn toàn bình thường nên giữ cả ba.
- Cần cải thiện kịch bản: Tiếp tục đa dạng thêm nhiều người đi bộ khác nhau như ảnh này, nhưng thêm trường hợp người mới ló ra từ sau xe buýt; đặt xe buýt đỗ gọn một bên lề đường hẹp.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng có cầu vượt ở phía xa bên trái và tường gạch bên phải. Xe buýt ở gần camera, chắn ngang vạch vàng đôi; người đi bộ đi về phía trái ngay cạnh bánh sau. Mặt đường ướt ở tiền cảnh tiếp tục lộ rõ các ô vuông ghép bề mặt như ảnh 11; không thấy mưa rơi và không có xe con nào khác.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều bám sát vật thể, đúng lớp, không sót gì nên giữ cả hai.
- Cần cải thiện kịch bản: Khắc phục lỗi ô vuông trên mặt đường ướt; tăng mật độ xe chạy trên đoạn đường rộng này; đổi mẫu người đi bộ và tạo tình huống bị che khuất một phần.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường có mũi tên rẽ trái, vỉa hè cao bên trái và hàng rào gỗ trắng cùng cây xanh bên phải. Xe buýt đứng rất gần camera, chắn ngang kín mặt đường với đuôi xe chồm lên vỉa hè trái và đầu xe sát hàng rào phải. Người đi bộ đi ngang trước giữa thân xe, lộ 100%; không thấy xe con nào khác và không thấy hạt mưa.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều chuẩn xác, ôm gọn vật thể nên giữ cả hai.
- Cần cải thiện kịch bản: Giữ xe buýt ở khoảng cách 10–12 m và xoay xuôi theo làn đường; tăng mưa rơi rõ hơn và bổ sung thêm xe lưu thông ở làn bên cạnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn có đèn đỏ hai bên và các tòa nhà gạch sáng đèn phía sau. Xe buýt đỗ chắn ngang ngay trên vạch dừng và vạch vàng đôi. Người đi bộ đi ngang ở giữa thân xe, lộ toàn thân. Mặt đường có vài mảng bóng ướt ở góc phải nhưng không thấy mưa rơi; cả ngã tư rộng hoàn toàn không có chiếc xe con nào.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ (dáng nghiêng hẹp) đều ôm sát, đúng lớp, không bỏ sót gì nên giữ lại.
- Cần cải thiện kịch bản: Cho thêm xe con dừng chờ đèn đỏ ở các làn cắt ngang và ngược chiều; tăng lượng mưa để mặt đường phản chiếu ánh đèn giao thông rõ hơn; thêm người qua đường ở hai bên.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường ngay dưới gầm cầu vượt. Đầu xe buýt và gương chiếu hậu dí sát, gần như chạm thẳng vào trụ bê tông lớn bên phải, còn thân xe chắn ngang vạch vàng đôi nên nhìn khá vô lý. Mặt đường vẫn bóng ướt dù đang ở dưới gầm cầu có mái che, và không thấy mưa; chỉ có một người đi bộ gần bánh trước, không có xe nào khác.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều sát và đúng lớp, có thể giữ (nhưng cần lưu ý lỗi xe đỗ sát trụ cầu thiếu tự nhiên).
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn với trụ cầu khi đặt xe buýt; hạn chế chọn khu vực dưới gầm cầu cho kịch bản trời mưa; thêm xe chạy phía xa dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư có cầu vượt ở hậu cảnh và đèn đỏ bên phải. Điểm tốt là có một xe con màu xanh đậm bật đèn pha đi ngược chiều ló ra từ sau đuôi xe buýt bên trái, tạo tình huống che khuất tự nhiên. Tuy nhiên xe buýt vẫn chắn ngang vạch vàng đôi, người đi bộ đi ngay trước bánh sau (lộ toàn thân) và vẫn không thấy hạt mưa.
- Nhận xét nhãn: Nhãn xe buýt, người đi bộ và xe con xanh bên trái (visibility 0,58) đều chính xác, nên giữ. Riêng nhãn xe con thứ hai ngay sát chân người đi bộ dưới gầm xe buýt chỉ là một chấm siêu nhỏ 6×2 pixel (visibility 0,00), mắt thường hoàn toàn không thấy — bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ nhãn nhiễu quá nhỏ/visibility gần 0; giữ các ca xe con ló ra từ sau xe buýt như ảnh này và áp dụng cách che khuất tương tự cho người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại chụp bên trong hầm chui giống ảnh 08, có trụ bê tông lớn ở góc trái che mất phần đuôi xe buýt. Xe buýt nằm chắn ngang gần hết bề rộng đường hầm; người đi bộ đi trước bánh trước, lộ toàn thân. Vì ở trong hầm nên không có mưa và cũng không có xe nào khác xung quanh.
- Nhận xét nhãn: Xe buýt bị trụ hầm che mất một phần đuôi (visibility 0,86) nhưng mask cắt theo mép trụ rất gọn, box bám sát phần nhìn thấy; nhãn người đi bộ cũng chuẩn. Nhãn sạch nhưng bối cảnh hầm chui sai với kịch bản đêm mưa S-01.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi tập điểm chụp của kịch bản S-01; đặt xe đi xuôi làn thay vì chắn ngang đường hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường hẹp dưới gầm cầu vượt khung thép vàng, có ghế công viên và hàng rào cây bên trái, nhà gạch đỏ cửa xanh bên phải. Xe buýt ở gần camera, chắn ngang vạch vàng đôi và bánh trước bị lún vào mép vỉa hè phải. Người đi bộ đi giữa đường trước thân xe, lộ 100%; không có xe con nào khác và không thấy hạt mưa.
- Nhận xét nhãn: Cả hai nhãn xe buýt và người đi bộ đều bám sát vật thể, đúng lớp, không sót gì nên giữ lại.
- Cần cải thiện kịch bản: Sửa lỗi bánh xe buýt leo/lún vỉa hè; giảm tần suất chụp dưới gầm cầu vượt (lặp với ảnh 20, 26); thêm xe đỗ ven đường và người đi bộ từ vỉa hè bước ra.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nặng nhất cả lô: ảnh chụp trong hầm chui và một trụ bê tông lớn cắt xuyên thẳng qua giữa thân xe buýt, chia xe thành hai nửa rời nhau. Người đi bộ đứng ngay trước mảng tối của trụ bê tông nên rất khó nhìn thấy. Cảnh này vừa sai bối cảnh đêm mưa S-01 vừa phi vật lý hoàn toàn.
- Nhận xét nhãn: Dù mask vẫn tách đúng hai phần xe buýt (visibility 0,66) và ôm sát người đi bộ, nên loại bỏ hoàn toàn frame này khỏi tập huấn luyện vì lỗi trụ xuyên xe sẽ làm sai lệch hình dạng mà mô hình học được.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm khi đặt xe buýt và loại toàn bộ điểm chụp trong hầm chui có trụ giữa đường; bổ sung ánh sáng đèn pha/đèn đường hợp lý cho vùng tối.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch sang đường rõ ở tiền cảnh, tổng thể tối hơn nhiều ảnh khác nên người đi bộ hơi chìm vào dải đen trên thân xe buýt — ca thiếu sáng này khá sát thực tế ban đêm. Phía bên phải có xe con màu đỏ bật đèn pha ló đầu từ sau mũi xe buýt rất tự nhiên. Tuy nhiên xe buýt vẫn chắn ngang đường và vẫn không thấy hạt mưa rơi.
- Nhận xét nhãn: Nhãn xe buýt, người đi bộ và xe đỏ bên phải (visibility 0,46) đều tốt và nên giữ. Tuy nhiên sau bánh sau xe buýt có một nhãn xe con chỉ là dấu chấm 3×3 pixel (visibility 0,00), hoàn toàn không nhìn thấy gì — bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc sạch các nhãn chấm nhỏ như xe con sau bánh xe; giữ thêm các cảnh tối có vạch sang đường như ảnh này nhưng bổ sung hạt mưa và người bị che khuất một phần.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt khung thép vàng (rất giống ảnh 20 và 23), mặt đường ướt lộ rõ lỗi ô vuông ghép bề mặt ở giữa ảnh. Xe buýt chắn ngang vạch vàng đôi, đầu xe sát vỉa hè phải; người đi bộ đi trước giữa thân xe. Tít phía xa dưới gầm cầu bên trái có một chiếc xe con nhỏ xíu gần như hòa vào bóng tối; không thấy hạt mưa.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều chuẩn, nên giữ. Riêng chiếc xe con ở tít xa bên trái tuy không bị che (visibility 1,00) nhưng kích thước chỉ 9×4 pixel, quá nhỏ để nhận diện — cần lọc bỏ theo kích thước tối thiểu chứ không chỉ dựa vào visibility.
- Cần cải thiện kịch bản: Lọc nhãn kết hợp cả visibility lẫn kích thước tối thiểu (dưới khoảng 20×20 pixel); tránh lặp bối cảnh gầm cầu vượt và sửa lỗi bề mặt đường ướt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào hoặc ra hầm chui, có bức tường tối lớn bên trái che mất khoảng 20% phần đuôi xe buýt (nhìn như đuôi xe cắm vào tường). Toàn ảnh rất tối, người đi bộ đứng ngay góc tối sát tường và bánh sau xe buýt nên gần như hòa vào nền, chỉ thấy lờ mờ đôi giày nhờ ánh phản chiếu dưới đường. Không thấy mưa rơi và không có xe cộ nào khác.
- Nhận xét nhãn: Nhãn xe buýt (visibility 0,80) và người đi bộ đều bám sát phần nhìn thấy, đúng lớp. Tuy nhiên nếu đuôi xe thực sự bị xuyên vào tường trái thì nên loại bỏ frame này giống ảnh 24.
- Cần cải thiện kịch bản: Tránh đặt xe tại cửa hầm nơi tường chắn cắt vào đuôi xe; giữ độ tối thực tế nhưng đảm bảo ánh sáng đèn pha hợp lý và không lỗi hình học.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại góc tòa chung cư màu be giống ảnh 12. Xe buýt chắn ngang vạch vàng đôi, bánh trước hơi lún nhẹ xuống đường; người đi bộ chính đi ngay trước đầu xe buýt. Điểm cộng là có thêm một người đi bộ nam mặc áo sơ mi kẻ caro đứng trên vỉa hè bên phải. Xung quanh không có xe con nào trong khung hình và không thấy hạt mưa.
- Nhận xét nhãn: Cả ba nhãn (xe buýt và hai người đi bộ) đều ôm sát, đúng lớp, không bỏ sót gì nên giữ đủ cả ba.
- Cần cải thiện kịch bản: Tránh lặp cùng góc phố với ảnh 12; tiếp tục bổ sung nhiều người đi bộ đa dạng trang phục như ảnh này; đặt xe buýt đúng làn và thêm xe con di chuyển trên đường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn xanh bên trái, đèn đỏ bên phải và dải phân cách thấp bên trái. Xe buýt chắn ngang làn đường, mũi xe dí sát cột đèn tín hiệu màu trắng trên vỉa hè phải. Người đi bộ đi gần bánh sau, lộ toàn thân. Sau bánh sau xe buýt có ánh đèn đỏ phản chiếu dưới mặt đường từ một xe bị che kín. Không thấy hạt mưa và không có xe con nào hiện rõ.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ đều sát và đúng lớp, không bỏ sót vật thể nhìn thấy nên giữ lại.
- Cần cải thiện kịch bản: Đặt xe buýt cách xa cột đèn và đúng hướng làn đường; thêm xe con đi qua ngã tư theo hướng đèn xanh; tăng mưa rơi và thêm người bị che khuất một phần.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ 6 lặp lại đoạn đường có tường chắn bê tông bên phải và dải phân cách bên trái (trùng ảnh 02, 04, 13, 14, 15). Mũi xe buýt dí sát tường nên đèn pha tạo quầng sáng tròn chói gắt trên mặt tường giống hệt ảnh 13, đuôi xe nhô sang dải phân cách. Người đi bộ đi ngay trước bánh trước, lộ 100%; không thấy hạt mưa rơi.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều sát, nên giữ. Dưới đuôi xe buýt có một nhãn xe con chỉ lộ dải bánh và gầm cao 11 pixel (visibility 0,09), không thể nhận ra là ô tô bằng mắt thường nên lọc bỏ.
- Cần cải thiện kịch bản: Không lặp đi lặp lại đoạn đường tường chắn (chiếm tới 1/5 số ảnh review); đặt xe buýt đúng làn để không chiếu đèn sát tường; lọc bỏ nhãn bị che khuất quá nhiều hoặc quá nhỏ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Xe buýt đặt chắn ngang phi thực tế và lỗi va chạm hình học (30/30 ảnh):** Cả 30 ảnh đều đặt xe buýt vuông góc chắn ngang cả vạch vàng đôi. Nhiều ảnh dính lỗi vật lý nặng như cây mọc xuyên thân xe (ảnh 02), trụ hầm cắt đôi xe buýt (ảnh 24), đầu/đuôi xe dí sát hoặc cắm vào tường, trụ cầu, cột đèn (ảnh 08, 13, 20, 22, 27, 29, 30) và bánh xe lún vào vỉa hè, dải phân cách hay bãi cỏ (ảnh 02, 05, 09, 10, 15, 23).
  2. **Lặp nhân vật, lặp bối cảnh và không có ca người đi bộ bị che khuất:** Cả 30 ảnh đều dùng đúng một mẫu người đi bộ chính mặc đồ màu be và lúc nào cũng lộ 100% phía trước thân xe, không có frame nào người mới ló ra từ sau xe buýt. Bối cảnh lặp rất nhiều: đoạn đường tường bê tông + dải phân cách xuất hiện tới 6 lần (ảnh 02, 04, 13, 14, 15, 30), hầm chui 4 lần (ảnh 08, 22, 24, 27), gầm cầu vượt 3 lần (ảnh 20, 23, 26); mặt đường ướt hay bị lộ ô vuông ghép bề mặt (ảnh 10, 11, 17, 26).
  3. **Chưa đạt kịch bản S-01 về mưa, mật độ giao thông và còn dính nhãn nhiễu quá nhỏ:** Dù S-01 đặt mưa 42 và tối đa 40 xe / 20 người, không ảnh nào thấy rõ hạt mưa rơi (thậm chí 4 ảnh ở trong hầm kín); 20/30 ảnh không có chiếc xe con nào xuất hiện trong khung hình vì phần lớn bị khuất phía sau hoặc ngoài tầm nhìn. Về nhãn, có 8 ảnh dính nhãn xe con cực nhỏ hoặc chỉ lộ một dải mỏng dưới gầm xe buýt cần lọc bỏ (ảnh 05, 07, 08, 13, 21, 25, 26, 30 — gồm cả ca chỉ 3×3 pixel ở ảnh 25 và ca không bị che nhưng chỉ 9×4 pixel ở ảnh 26).

- Tình huống còn thiếu:
  - **Người đi bộ bị che khuất một phần:** Người lớn hoặc trẻ em mới ló đầu/nửa thân từ mép đầu hoặc đuôi xe buýt đang đỗ, người mặc áo tối màu, cầm ô hoặc mặc áo mưa.
  - **Góc xe buýt và phương tiện đa dạng hơn:** Xe buýt đỗ gọn sát lề phải hoặc đi xiên góc tự nhiên thay vì luôn chắn ngang 90°; thêm nhiều kiểu xe buýt, xe tải, xe con ở cự ly gần và nhiều mẫu người đi bộ khác nhau (lô hiện tại chỉ có ảnh 16 và 28 có thêm người thứ hai).
  - **Thời tiết và ánh sáng khó thực sự:** Mưa to thấy rõ hạt mưa và vệt nước bắn, đèn pha chói phản chiếu mặt đường ướt, sương mù dày, ngược sáng.
  - **Bối cảnh đường phố Việt Nam:** Ngõ hẹp có nhiều xe đỗ và người đi bộ, giờ tan tầm đông đúc có xe máy và người lái xe hai bánh.

- Đề xuất kịch bản cho lần chạy sau:
  - **Thời tiết và địa điểm:** Tăng mưa từ 42 lên 65–80, tăng vũng nước và độ ướt mặt đường để thấy rõ hạt mưa và ánh phản chiếu; thêm biến thể sương mù dày (35–50) và ngược sáng. Loại hoàn toàn điểm chụp trong hầm chui và dưới gầm cầu vượt cho kịch bản đêm mưa.
  - **Đặt xe buýt và kiểm tra va chạm:** Cho xe buýt đỗ đúng làn bên phải hoặc nghiêng tự nhiên 0°–30°, giữ khoảng cách 10–15 m, bật kiểm tra va chạm với cây, tường, trụ cầu và vỉa hè trước khi lưu ảnh.
  - **Người đi bộ và mức độ che khuất:** Đổi ngẫu nhiên nhiều mẫu người đi bộ (cả người lớn lẫn trẻ em, nhiều màu áo), đặt lộ trình bước ra từ phía sau đầu hoặc đuôi xe buýt để thu được chuỗi ảnh có mức che khuất tăng dần (từ khoảng 0,3 đến 1,0).
  - **Mật độ và chống lặp cảnh:** Chủ động đặt 2–5 xe con và 2–4 người đi bộ ngay trong tầm nhìn camera; trải đều điểm chụp qua nhiều tuyến đường và bản đồ khác nhau (như Town03, Town05, Town10) để tránh lặp bối cảnh.
  - **Lọc nhãn sau khi sinh:** Tự động lọc bỏ nhãn có visibility dưới 0,20 hoặc kích thước nhỏ hơn 20×20 pixel (xử lý được cả ca bị che gần hết như ảnh 21, 25 lẫn ca ở quá xa như ảnh 26), đồng thời bỏ hẳn các frame bị lỗi xuyên vật cản như ảnh 02 và 24.
