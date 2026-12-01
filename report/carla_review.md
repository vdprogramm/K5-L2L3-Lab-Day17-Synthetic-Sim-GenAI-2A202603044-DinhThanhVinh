# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư ban đêm có tòa nhà gạch đỏ bên trái và nhà thấp bên phải; mặt đường phản chiếu ánh đèn ego nhưng gần như không thấy hạt mưa rơi hay sương mù (chưa đạt mưa 42, sương 12 của S-01). Xe buýt `bus#1` đỗ chắn ngang gần vuông góc toàn bộ làn đường, tắt đèn, không có tài xế và bánh trước hơi lơ lửng; `person#3` mặc đồ bảo hộ nâu đi sang trái ngay trước thân xe buýt, không có xe con hay người khuất sau xe.
- Nhận xét nhãn: `bus#1` (`579×242 px`, `vis=0.99`) và `person#3` (`42×128 px`, `vis=1.00`) có mask và box ôm sát phần nhìn thấy (góc phải box `bus#1` hơi dư khoảng trống do gương chiếu hậu). Không có vật thể nhìn thấy nào bị thiếu nhãn; `objects.json` còn 14 vật `hidden` (`vis=0`) bị che hoàn toàn ở phía sau.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng hạt mưa nhìn thấy được (`precipitation` ~65–75) và bật đèn xe buýt; đặt xe buýt đỗ chếch tự nhiên theo làn kèm kiểm tra tiếp đất của bánh xe, đồng thời thêm người đi bộ đang ló dần ra từ sau xe buýt (visibility 0.3–0.7) đúng kịch bản S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp giữa vỉa hè trái và tường bê tông cao bên phải vào buổi tối, mặt đường bóng ướt nhưng vắng hạt mưa và sương mù so với S-01. Xe buýt `bus#1` đỗ ngang đường bị thân và tán cây trên vỉa hè trái xuyên thẳng qua đuôi xe (lỗi collision/clipping), bánh sau trèo lên mép vỉa hè còn đầu xe sát tường phải; `person#3` đi sang phải ngay trước đầu xe buýt, không thấy xe khác.
- Nhận xét nhãn: `person#3` (`48×145 px`, `vis=1.00`) có mask và box rất sát; `bus#1` (`659×271 px`, `vis=0.94`) tách mask chính xác vùng tán cây che phủ (`vis=0.94`) và box vừa khít. Không thiếu nhãn vật thể nào nhìn thấy; có tới 39 vật `hidden` (`vis=0`) không hiển thị.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm (collision check) giữa xe buýt với cây, vỉa hè và tường để loại bỏ frame xuyên vật thể; đa dạng hóa trang phục/dáng người đi bộ và đặt thêm xe con chạy trong vùng tầm nhìn thoáng.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng ban đêm có đèn đường và cột đèn tín hiệu phía sau, nền tối và khá trống, mặt đường phản quang nhẹ nhưng khó nhận ra mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` nằm ngang giữa ngã tư (đèn tắt, không người lái), `person#3` đi sang trái trước giữa thân xe buýt; không thấy xe con phía trước hay phương tiện tự do nào khác.
- Nhận xét nhãn: `bus#1` (`569×240 px`, `vis=0.99`) và `person#3` (`40×120 px`, `vis=1.00`) đều có mask sạch và box sát vật (gương chiếu hậu làm cạnh phải box `bus#1` hơi rộng khoảng trống). Không sót nhãn vật thể nào; có 5 vật `hidden` bị che hoàn toàn.
- Cần cải thiện kịch bản: Giảm góc chắn ngang vuông góc của xe buýt để để lộ một phần giao thông tự do trong giao lộ đúng S-01, tăng độ rõ của vệt mưa/vũng nước và bổ sung người đi bộ băng ra từ phía sau đầu/đuôi xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ngã tư ban đêm có hàng cây bên trái, tường bê tông rọi đèn và nhánh đường rẽ bên phải; mặt đường hơi bóng nhưng thiếu hạt mưa và sương. Xe buýt `bus#1` đỗ ngang vạch vàng sát vỉa hè, bị cành cây che một phần nóc; `person#3` đi sát mép vỉa hè bên trái trước đuôi xe, đồng thời có `car#16` (xe con đỏ bật đèn pha) chạy ở nhánh phải phù hợp yêu cầu có xe khác của S-01.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (`533×230 px`, `vis=0.93`), `person#3` (`44×123 px`, `vis=1.00`) và `car#16` (`129×39 px`, `vis=1.00`) đều có mask chính xác (tách tốt phần lá cây che nóc buýt) và box ôm sát, nên giữ nguyên cả 3. Không có vật thể nhìn thấy bị sót; còn 34 vật `hidden`.
- Cần cải thiện kịch bản: Dịch xe buýt ra giữa lòng đường để tránh trèo vỉa hè và bị cây che; chuyển quỹ đạo `person#3` sang khu vực bị đầu hoặc đuôi xe buýt che một phần thay vì đi lộ hoàn toàn sát vỉa hè, và bật hiệu ứng hạt mưa rõ hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đoạn đường cạnh quảng trường lát gạch có chậu hoa và nhà cao tầng bên phải vào ban đêm, hầu như không thấy mưa rơi hay sương mù. Xe buýt `bus#1` ở cự ly rất gần camera (mũi xe lấn sát bó vỉa quảng trường và chồng vào chậu hoa, đèn xe tắt), `person#3` đi sang phải ở giữa lòng đường trước thân xe; dưới gầm xe buýt hắt ánh đèn đỏ của một xe bị che khuất phía sau.
- Nhận xét nhãn: `bus#1` (`713×316 px`, `vis=0.99`) và `person#3` (`46×156 px`, `vis=1.00`) có mask và box sát vật; riêng `car#4` chỉ lộ vệt gầm siêu mảnh `77×5 px` (`vis=0.01`, `55 px`) dưới gầm xe buýt, quá nhỏ và không nhận dạng được hình dáng xe nên **cần lọc bỏ**. Không thiếu nhãn cho vật thể nào nhìn thấy; còn 9 vật `hidden`.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu xử lý loại bỏ nhãn có `visibility < 0.10` hoặc chiều cao/rộng `< 20 px`; giữ cự ly camera–xe buýt đúng 10–12 m theo S-01 và kiểm tra khoảng trống đầu xe tránh đâm lên vỉa hè/chậu cây.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường ban đêm giữa tường bê tông cao bên trái và nhà mái đỏ có hàng rào bên phải; mặt đường hơi ẩm nhưng không thấy rõ hạt mưa rơi hay sương mù như S-01. Xe buýt `bus#1` đỗ chắn ngang đường, đầu xe sát vỉa hè/hàng rào phải, đèn tắt và không người lái; `person#3` đi sang phải trước phần đầu-giữa thân xe, không thấy xe con hay người khuất sau xe buýt.
- Nhận xét nhãn: `bus#1` (`628×255 px`, `vis=0.98`) và `person#3` (`44×138 px`, `vis=1.00`) có mask và box ôm sát vật (cạnh phải box `bus#1` hơi dư khoảng trống do gương chiếu hậu). Không có vật thể nhìn thấy nào thiếu nhãn; còn 10 vật `hidden` bị che khuất hoàn toàn.
- Cần cải thiện kịch bản: Tăng cường vệt mưa rơi và sương mù đúng mức, bật đèn pha xe buýt; đặt xe buýt đỗ chếch tự nhiên thay vì chắn ngang sát hàng rào và bổ sung thêm người đi bộ ló ra từ phía sau xe cùng xe chạy tự do xung quanh.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã tư ban đêm có tòa nhà gạch đỏ bên phải và vỉa hè rộng bên trái; mặt đường phản chiếu nhẹ nhưng thiếu hạt mưa rơi và sương mù theo S-01. Xe buýt `bus#1` đỗ ngang đường (đuôi chạm mép vỉa hè trái), `person#3` đi sang phải giữa làn; bên trái có `car#12` (sedan xanh tối) đang tới và dưới gầm xe buýt hắt ánh đèn đỏ của `car#7`.
- Nhận xét nhãn: `bus#1` (`554×228 px`, `vis=0.99`), `person#3` (`38×119 px`, `vis=1.00`) và `car#12` (`207×71 px`, `vis=0.94`, cắt mép trái) đều có mask/box chính xác, nên giữ cả 3. Riêng `car#7` chỉ lộ phần gầm/bánh rất mảnh `82×18 px` (`vis=0.18`, `885 px`) dưới gầm xe buýt và bị `person#3` cắt ngang — nên **lọc bỏ** vì chiều cao dưới 20 px và không rõ hình thái xe; còn 10 vật `hidden`.
- Cần cải thiện kịch bản: Áp dụng quy tắc lọc hậu xử lý loại bỏ box nhỏ hơn `20 px` theo một chiều như `car#7`, giữ xe buýt nằm trọn trên mặt đường không chạm vỉa hè, tăng hạt mưa rơi và thêm người khuất sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh nằm hoàn toàn **bên trong hầm đường bộ** tường gạch trắng với ánh đèn nhân tạo sáng đều, sai lệch so với cảnh đêm mưa ngoài trời của S-01 (không mưa, không sương, không bầu trời chập tối). Xe buýt `bus#1` chắn ngang gần kín bề rộng hầm (đuôi chạm cột bê tông trái, đầu sát tường phải), `person#3` đi sát phía trước đuôi xe buýt; dưới gầm đuôi xe lộ vệt đèn đỏ của `car#2`.
- Nhận xét nhãn: `bus#1` (`606×260 px`, `vis=0.99`) và `person#3` (`49×138 px`, `vis=1.00`) có mask và box sát vật; tuy nhiên `car#2` chỉ là dải mảnh `38×9 px` (`vis=0.03`, `185 px`) lọt dưới gầm xe buýt, **cần lọc bỏ** vì quá nhỏ và bị che gần hết. Không thiếu nhãn cho vật thể nào nhìn thấy; còn 18 vật `hidden`.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn trong hầm kín khỏi kịch bản S-01 (hoặc tách thành kịch bản hầm riêng), đảm bảo khoảng hở an toàn với cột/tường và lọc bỏ mọi nhãn có `visibility < 0.10` hoặc kích thước `< 20 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường ban đêm cạnh dãy nhà trắng nhiều cửa sổ và dàn nóng điều hòa bên phải, mặt đường phản quang mờ nhưng gần như không thấy mưa rơi hay sương mù như S-01. Xe buýt `bus#1` đỗ ngang qua vạch kẻ đường với bánh trước lấn lên mép vỉa hè phải và đèn tắt; `person#3` đi sang phải gần đầu xe buýt, không có xe con hay người khuất sau xe.
- Nhận xét nhãn: `bus#1` (`614×275 px`, `vis=0.99`) và `person#3` (`43×133 px`, `vis=1.00`) đều có mask chính xác và box ôm sát (cạnh phải box `bus#1` hơi rộng nhẹ do gương chiếu hậu). Không sót nhãn vật thể nào; còn 6 vật `hidden`.
- Cần cải thiện kịch bản: Đặt xe buýt lùi vào đúng phần đường xe chạy để không trèo vỉa hè, bật đèn xe buýt và hiệu ứng hạt mưa rõ hơn; bổ sung thêm xe con ở làn bên cạnh và người đi bộ ló dần từ phía sau xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ban đêm khu vực ven đô có bãi cỏ xanh, tường gạch và nhà dân thấp tầng; mặt đường ít phản quang và không thấy hạt mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` đỗ chắn ngang khúc cua khiến bánh trước trèo hẳn lên thảm cỏ lề đường bên phải; `person#3` đi sang trái trước đuôi xe buýt, không thấy phương tiện nào khác.
- Nhận xét nhãn: `bus#1` (`604×255 px`, `vis=0.98`) và `person#3` (`45×129 px`, `vis=1.00`) có mask và box khớp sát (box `bus#1` hơi dư góc phải do gương). Không thiếu nhãn cho vật thể nào nhìn thấy; còn 3 vật `hidden`.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang trên đoạn đường cong hẹp để không xảy ra lỗi xe leo lên bãi cỏ/vỉa hè; bổ sung hiệu ứng mưa/sương, xe con phía trước và người đi bộ bị che khuất một phần sau xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường rộng ban đêm có tường gạch thấp hai bên và hàng cây tối phía sau; mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi và sương mù mờ nhạt so với S-01. Xe buýt `bus#1` đỗ ngang toàn bộ mặt đường với đầu xe áp sát bãi cỏ lề phải, đèn xe tắt; `person#3` đi sang trái trước thân xe buýt, không có xe con hay người khuất sau xe.
- Nhận xét nhãn: `bus#1` (`544×239 px`, `vis=0.99`) và `person#3` (`38×115 px`, `vis=1.00`) có mask và box ôm sát phần nhìn thấy (gương chiếu hậu phải làm box `bus#1` dư nhẹ). Không sót nhãn vật thể nào; chỉ có 1 vật `hidden` (`vis=0`).
- Cần cải thiện kịch bản: Đặt xe buýt đỗ chếch theo làn và giữ khoảng cách an toàn với bãi cỏ lề phải; tăng hiệu ứng mưa rơi nhìn thấy được và bổ sung xe chạy tự do cùng người đi bộ khuất một phần sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố ban đêm cạnh tòa nhà chung cư nhiều ban công bên phải, mặt đường phản chiếu mờ nhưng gần như không thấy mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` ở cự ly gần (`680×302 px`) chắn ngang đường, đầu xe sát vỉa hè phải và bánh trước hơi lún vào mặt đường, đèn tắt; `person#3` đi sang trái gần đuôi xe buýt, không thấy xe khác.
- Nhận xét nhãn: `bus#1` (`680×302 px`, `vis=0.98`) và `person#3` (`52×146 px`, `vis=1.00`) có mask chuẩn và box sát vật (gương phải làm cạnh phải box `bus#1` rộng nhẹ). Không thiếu nhãn cho vật thể nào nhìn thấy; có tới 34 vật `hidden` bị che hoàn toàn.
- Cần cải thiện kịch bản: Giữ cự ly camera–xe buýt đúng 10–12 m theo S-01 và sửa lỗi lún bánh trước; giảm số vật bị che khuất bằng cách mở thoáng góc đường cho xe tự do xuất hiện, tăng hạt mưa và thêm người đi bộ ló ra sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đoạn đường hai làn có vỉa hè trái và tường bê tông cao bên phải vào ban đêm, có sương mờ nhẹ ở nền xa nhưng vẫn thiếu hạt mưa rơi so với S-01. Xe buýt `bus#1` đỗ ngang đường với đầu xe áp sát tường phải và bật đèn pha rọi thẳng lên tường; `person#3` đi sang trái trước đầu xe, bên đuôi trái lộ một góc đầu `car#17` và dưới gầm lộ vệt đèn `car#2`.
- Nhận xét nhãn: `bus#1` (`533×216 px`, `vis=0.99`) và `person#3` (`36×113 px`, `vis=1.00`) có mask/box sát vật; `car#17` (`23×29 px`, `vis=0.27`, `410 px`) tuy nhỏ nhưng vẫn nhận diện được đầu xe bật đèn bên đuôi buýt nên có thể **giữ** làm ca che khuất, còn `car#2` (`80×6 px`, `vis=0.03`, `144 px`) chỉ là vệt gầm siêu mảnh nên **cần lọc bỏ**. Còn 24 vật `hidden`.
- Cần cải thiện kịch bản: Lọc bỏ các box siêu mảnh `visibility < 0.10` hoặc chiều cao `< 20 px` như `car#2`; giữ khoảng cách giữa đầu xe buýt và tường bê tông, tăng hiệu ứng hạt mưa và giữ các ca xe che khuất vừa phải như `car#17` (`vis` 0.3–0.6).

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ngã tư ban đêm có tường bê tông rọi đèn bên phải và cây xanh phía sau (lặp lại bối cảnh tương tự #04), mặt đường hơi bóng nhưng thiếu vệt mưa rơi và sương mù như S-01. Xe buýt `bus#1` đỗ ngang đường với bánh sau chồm lên vỉa hè trái, `person#3` đi sang trái trước thân xe; bên nhánh đường phải có `car#14` (sedan đỏ bật đèn) chạy qua phù hợp yêu cầu có xe khác của S-01.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (`615×263 px`, `vis=0.99`), `person#3` (`48×140 px`, `vis=1.00`) và `car#14` (`181×59 px`, `vis=0.97`, cắt biên phải) đều có mask chính xác và box ôm sát, nên giữ cả 3. Không sót vật thể nhìn thấy nào; còn 30 vật `hidden`.
- Cần cải thiện kịch bản: Dịch xe buýt ra khỏi vỉa hè trái để đặt đúng trên mặt đường, bật đèn pha xe buýt và tăng hạt mưa rơi; bổ sung thêm người đi bộ đang ló ra từ phía sau xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường hẹp giữa vỉa hè trái và tường bê tông cao bên phải vào ban đêm (lặp lại đúng góc phố của #02), mặt đường bóng nhẹ nhưng không thấy hạt mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` nằm ngang đường với bánh sau lún/đè mép vỉa hè trái và đầu xe sát tường phải, đèn tắt; `person#3` đi sang trái sát đầu xe buýt, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus#1` (`564×230 px`, `vis=0.98`) và `person#3` (`38×122 px`, `vis=1.00`) có mask sạch và box vừa khít (gương phải làm cạnh phải box `bus#1` hơi rộng). Không thiếu nhãn vật thể nào; có tới 41 vật `hidden` (`vis=0`) bị che hoàn toàn sau xe buýt/tường.
- Cần cải thiện kịch bản: Hạn chế sinh trùng lặp cùng đoạn đường hẹp sát tường bê tông; kiểm tra vị trí bánh xe buýt không đè vỉa hè, đưa thêm phương tiện chạy tự do vào vùng nhìn thấy và bổ sung người đi bộ bị che một phần sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường phố khu dân cư ban đêm có nhà hai tầng bên trái và hàng rào cây, ghế đá, thùng rác trên vỉa hè phải; mặt đường phản chiếu nhẹ nhưng không thấy mưa rơi hay sương mù như S-01. Xe buýt `bus#1` chắn ngang mặt đường với đầu xe sát vỉa hè phải, đèn tắt; ngoài `person#3` đi sang phải gần đầu xe còn có `person#7` (nữ mặc áo hai dây xanh) đứng trên vỉa hè phải giúp đa dạng hóa đối tượng người nhưng vẫn chưa có người khuất sau xe buýt.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (`629×271 px`, `vis=0.98`), `person#3` (`48×145 px`, `vis=1.00`) và `person#7` (`53×187 px`, `vis=1.00`) đều có mask chính xác và box ôm sát, nên giữ nguyên cả 3. Không có vật thể nhìn thấy nào bị sót nhãn; còn 4 vật `hidden`.
- Cần cải thiện kịch bản: Chọn trang phục hợp bối cảnh đêm mưa (áo khoác, áo mưa, ô) thay cho áo hai dây mùa hè ở `person#7`; bật hiệu ứng hạt mưa và đèn xe buýt, đồng thời thêm người đi bộ đang ló dần ra từ phía sau xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng ban đêm có tường gạch thấp bên phải và cầu vượt thép mờ phía sau bên trái (gần khu vực ảnh #11); mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi và sương mù theo S-01. Xe buýt `bus#1` ở cự ly hơi gần (`656×298 px`) đỗ ngang đè hai vạch làn, đèn pha tắt; `person#3` đi sang trái trước đuôi xe buýt, không thấy xe con hay người khuất sau xe.
- Nhận xét nhãn: `bus#1` (`656×298 px`, `vis=0.98`) và `person#3` (`53×148 px`, `vis=1.00`) có mask chuẩn xác và box sát vật (gương chiếu hậu phải làm cạnh phải box `bus#1` hơi rộng nhẹ). Không thiếu nhãn vật thể nào; chỉ có 1 vật `hidden`.
- Cần cải thiện kịch bản: Đưa xe buýt ra đúng cự ly 10–12 m và xoay chếch tự nhiên theo chiều đường; bổ sung hạt mưa rơi nhìn thấy được, xe chạy tự do ở làn bên và người đi bộ bị che một phần sau xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố ban đêm có hàng rào trắng và tán cây bên phải, công viên nhỏ bên trái; mặt đường bóng nhẹ nhưng hầu như không thấy hạt mưa hay sương mù so với S-01. Xe buýt `bus#1` đỗ rất gần camera (`726×292 px`) chắn ngang đường với bánh sau lấn lên vỉa hè trái và đầu xe sát mép vỉa hè phải; `person#3` đi sang trái trước giữa thân xe buýt, không có phương tiện khác.
- Nhận xét nhãn: `bus#1` (`726×292 px`, `vis=0.99`) và `person#3` (`52×163 px`, `vis=1.00`) có mask sạch và box khớp sát (gương phải làm box `bus#1` dư nhẹ khoảng trống bên phải). Không sót vật thể nào; còn 26 vật `hidden` bị che khuất hoàn toàn.
- Cần cải thiện kịch bản: Lùi khoảng cách camera–xe buýt về 10–12 m và giữ xe buýt gọn trong lòng đường không trèo vỉa hè trái; giảm mật độ xe bị che khuất 100% sau buýt để có xe xuất hiện ở vùng thoáng, kết hợp tăng mưa và thêm người khuất sau xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn ban đêm có dãy nhà phố đèn sáng bên trái, nhà gạch bên phải và dàn đèn tín hiệu đỏ phía trên; mặt đường có mảng phản quang nhẹ nhưng vắng hạt mưa rơi và sương mù theo S-01. Xe buýt `bus#1` đỗ chắn ngang ngay trên vạch dừng giao lộ với đèn pha tắt; `person#3` đi sang trái trước thân xe buýt, không thấy xe con phía trước hay giao thông xung quanh.
- Nhận xét nhãn: `bus#1` (`582×237 px`, `vis=0.99`) và `person#3` (`27×126 px`, `vis=1.00`) có mask chính xác và box ôm sát (gương phải làm cạnh phải box `bus#1` dư nhẹ). Không thiếu nhãn vật thể nhìn thấy nào; còn 4 vật `hidden`.
- Cần cải thiện kịch bản: Tránh đặt xe buýt chắn ngang ngay trên vạch dừng ngã tư khi đèn tín hiệu đỏ đang sáng; bổ sung xe chạy tự do trên hai trục đường giao lộ theo S-01, tăng hiệu ứng mưa rơi và thêm người đi bộ ló ra sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường bên dưới cầu vượt thép vào ban đêm có dãy nhà cao tầng bên trái và nhà gạch bên phải; mặt đường hơi ẩm nhưng gần như không thấy mưa rơi hay sương mù so với S-01. Xe buýt `bus#1` đỗ chắn ngang đường với phần đầu và gương chiếu hậu phải áp sát vào trụ bê tông cầu vượt, đèn xe tắt; `person#3` đi sang trái trước đầu xe buýt, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus#1` (`594×258 px`, `vis=0.99`) và `person#3` (`41×128 px`, `vis=1.00`) có mask chuẩn xác và box khớp sát (box `bus#1` mở rộng sang phải tới sát trụ cầu do gương chiếu hậu). Không sót nhãn vật thể nào; còn 14 vật `hidden`.
- Cần cải thiện kịch bản: Giữ khoảng hở an toàn giữa đầu xe buýt và trụ bê tông cầu vượt; tăng cường hạt mưa rơi dưới ánh đèn vàng cầu vượt, đồng thời bổ sung xe con phía trước và người đi bộ bị che một phần sau xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ ban đêm có cầu vượt thép phía sau, nhà thấp tầng bên trái và đèn tín hiệu đỏ bên phải; mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi và sương mù so với S-01. Xe buýt `bus#1` (`687×271 px`) đỗ chắn ngang đường với đèn tắt, `person#3` đi sang phải gần đuôi xe; bên trái có `car#4` (xe con xanh đen bật đèn pha) bị đuôi xe buýt che một phần phù hợp S-01, còn sát bánh sau lộ vài pixel của `car#2`.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (`54×154 px`, `vis=1.00`) và `car#4` (`129×77 px`, `vis=0.58`, bị che 42%) có mask chuẩn và box sát, nên giữ cả 3; riêng `car#2` chỉ có `6×2 px` (`vis=0.00`, `9 px`) dưới gầm bánh sau là nhiễu hoàn toàn nên **cần lọc bỏ**. Còn 1 vật `hidden`.
- Cần cải thiện kịch bản: Lọc bỏ các micro-box có `visibility < 0.10` hoặc kích thước `< 20 px` như `car#2` (`6×2 px`); tăng hiệu ứng mưa rơi nhìn thấy được và bổ sung người đi bộ xuất hiện khuất một phần sau xe buýt tương tự mức che của `car#4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh nằm hoàn toàn **bên trong hầm đường bộ** tường gạch trắng chiếu đèn trần sáng đều, có trụ bê tông lớn bên trái (không phải cảnh ngoài trời đêm mưa của S-01, không mưa và không sương). Xe buýt `bus#1` đỗ ngang qua hai làn và bị trụ bê tông trái che khuất phần đuôi xe, đèn pha tắt; `person#3` đi sang phải trước đầu xe buýt, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus#1` (`552×249 px`, `vis=0.86`) tách mask chính xác phần thân xe bị trụ bê tông che khuất và `person#3` (`44×137 px`, `vis=1.00`) có mask/box ôm sát. Không sót vật thể nhìn thấy nào; có 19 vật `hidden` (`vis=0`) phía sau không hiển thị.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm kín khỏi kịch bản đêm mưa S-01 để giữ đúng điều kiện thời tiết/ánh sáng, đồng thời kiểm tra khoảng trống quanh trụ hầm tránh che/kẹt đuôi xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường ban đêm ngay cạnh cầu vượt thép phía sau, có ghế công viên bên trái và nhà gạch đỏ cửa kính xanh bên phải; mặt đường phản chiếu nhẹ nhưng không thấy hạt mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` (`683×282 px`) đỗ ngang đường với bánh trước lấn lên mép vỉa hè phải và đèn tắt; `person#3` đi sang phải giữa thân xe buýt, không có xe con hay người khuất sau xe.
- Nhận xét nhãn: `bus#1` (`683×282 px`, `vis=0.98`) và `person#3` (`49×153 px`, `vis=1.00`) có mask sạch và box khớp sát (gương chiếu hậu phải làm box `bus#1` dư nhẹ khoảng trống). Không thiếu nhãn vật thể nào; chỉ có 1 vật `hidden`.
- Cần cải thiện kịch bản: Lùi xe buýt khỏi mép vỉa hè phải và đưa về cự ly 10–12 m theo S-01; tăng cường hạt mưa rơi, bật đèn xe buýt và bổ sung xe tự do cùng người đi bộ bị che một phần sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bối cảnh nằm **bên trong hầm đường bộ** có hàng cột bê tông lớn và tường gạch trắng (sai điều kiện ngoài trời đêm mưa của S-01). Lỗi nặng nhất là **cột bê tông đâm xuyên thẳng qua giữa thân xe buýt `bus#1`** (clipping nghiêm trọng), còn `person#3` đi ngay sát vùng bóng tối chân cột trước thân xe nên rất khó quan sát trên ảnh RGB.
- Nhận xét nhãn: `bus#1` (`628×274 px`, `vis=0.66`) có mask tách đúng hai nửa hai bên cột và `person#3` (`53×150 px`, `vis=1.00`) có box/mask ôm sát dáng người trong vùng tối; tuy nhiên cả frame bị lỗi xuyên vật thể phi thực tế nên **nên loại khỏi tập dữ liệu sạch**. Không sót vật thể nào; còn 1 vật `hidden`.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn trong hầm có hàng cột giữa đường và bắt buộc chạy kiểm tra giao cắt 3D (collision check) giữa xe buýt với cột/tường trước khi kết xuất frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư ban đêm có vạch kẻ người đi bộ (zebra crossing) rõ nét và vòng xuyến cỏ bên phải, nền trời và mặt đường tối hơn nhiều frame khác nhưng vẫn khó thấy hạt mưa rơi hay sương mù rõ theo S-01. Xe buýt `bus#1` đỗ ngang ngay sau vạch qua đường, `person#3` đi sang phải sát vạch kẻ; phía đầu xe buýt có `car#6` bật đèn pha ló mũi ra rất tự nhiên, còn cạnh lốp sau xe buýt dính vài pixel của `car#2`.
- Nhận xét nhãn: `bus#1` (`547×248 px`, `vis=0.99`), `person#3` (`33×117 px`, `vis=1.00`) và `car#6` (`57×36 px`, `vis=0.46`, `1334 px`) đều có mask/box chính xác và nên giữ (`car#6` là ca xe bị che một nửa rất hữu ích); riêng `car#2` chỉ có `3×3 px` (`vis=0.00`, `7 px`) là nhiễu cực nhỏ nên **bắt buộc lọc bỏ**. Còn 13 vật `hidden`.
- Cần cải thiện kịch bản: Lọc bỏ mọi nhãn `visibility < 0.10` hoặc `< 20×20 px` như `car#2` (`3×3 px`); phát huy bối cảnh ngã tư có vạch qua đường này bằng cách tăng hạt mưa rơi và thêm người đi bộ đang ló ra từ sau xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường chạy dưới cầu vượt thép vào ban đêm có dãy trụ cầu bên trái và nhà gạch bên phải (gần vị trí ảnh #20); mặt đường phản quang nhẹ nhưng gần như không thấy mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` (`654×279 px`) đỗ ngang đường với bánh trước leo lên mép vỉa hè phải và đèn tắt; `person#3` đi sang trái trước thân xe, còn ở tít cuối đường bên trái có một chấm xe con rất xa (`car#4`).
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`48×146 px`, `vis=1.00`) có mask/box chính xác; riêng `car#4` ở rất xa chỉ kích thước `9×4 px` (`vis=1.00`, `27 px`), mắt thường trên ảnh RGB không thể nhận diện là ô tô nên **cần lọc bỏ** vì nhỏ hơn ngưỡng `20×20 px`. Còn 4 vật `hidden`.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc kích thước tối thiểu `20×20 px` để bỏ các nhãn quá xa như `car#4` (`9×4 px`); đưa xe buýt lùi khỏi vỉa hè phải về cự ly 10–12 m, bật hạt mưa rơi và bổ sung người đi bộ khuất một phần sau xe buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường tối kẹp giữa mảng tường/dốc hầm tối đen bên trái và tường bê tông cao bên phải vào ban đêm, mặt đường phản quang yếu và không thấy hạt mưa rơi hay sương mù như S-01. Xe buýt `bus#1` bị mảng tường tối bên trái che khuất khoảng 20% đuôi xe (`vis=0.80`), còn `person#3` đi ngay trong vùng bóng tối sát tường trước đuôi xe nên gần như hòa lẫn vào nền tối trên ảnh RGB; không thấy xe khác.
- Nhận xét nhãn: `bus#1` (`492×243 px`, `vis=0.80`) tách mask chính xác phần bị tường che và `person#3` (`29×131 px`, `vis=1.00`) có mask/box bám sát dáng người dù vùng RGB rất tối. Không sót nhãn vật thể nào; còn 12 vật `hidden`.
- Cần cải thiện kịch bản: Tránh spawn ngay sát mảng tường tối lớn bên trái che kín tầm nhìn; tăng ánh sáng đèn đường hoặc bật đèn pha xe ego/xe buýt để cải thiện tương phản cho `person#3`, đồng thời thêm hạt mưa và xe chạy tự do.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố ban đêm cạnh tòa chung cư nhiều ban công bên phải (trùng khu vực với ảnh #12), mặt đường ẩm nhẹ nhưng thiếu hạt mưa rơi và sương mù so với S-01. Xe buýt `bus#1` (`670×274 px`) chắn ngang đường với đèn pha tắt; ngoài `person#3` đi sang phải gần đầu xe còn có `person#29` (nam mặc áo caro đứng trên vỉa hè phải), giúp đa dạng hơn về người đi bộ nhưng vẫn chưa có người ló ra từ sau xe buýt.
- Nhận xét nhãn: Cả 3 nhãn `bus#1` (`vis=0.98`), `person#3` (`53×152 px`, `vis=1.00`) và `person#29` (`40×92 px`, `vis=1.00`) đều có mask chuẩn xác và box sát vật (gương phải làm cạnh phải box `bus#1` hơi rộng nhẹ), nên giữ cả 3. Không thiếu nhãn vật thể nhìn thấy nào; còn 35 vật `hidden`.
- Cần cải thiện kịch bản: Giữ xe buýt ở cự ly 10–12 m theo S-01, đa dạng trang phục phù hợp trời mưa (áo mưa, ô) cho người đi bộ phụ, giảm số vật `hidden` bằng cách bố trí xe con chạy ở vùng thoáng và bật hạt mưa rơi rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư ban đêm có cột đèn tín hiệu trắng bên phải và dải vỉa hè thấp bên trái, mặt đường bóng nhẹ nhưng hầu như không thấy hạt mưa rơi hay sương mù theo S-01. Xe buýt `bus#1` đỗ ngang qua toàn bộ làn đường với đầu xe sát cột đèn tín hiệu và bánh trước chạm mép bó vỉa phải, đèn pha tắt; `person#3` đi sang trái trước thân xe buýt, không có xe khác xuất hiện.
- Nhận xét nhãn: `bus#1` (`598×245 px`, `vis=0.98`) và `person#3` (`40×131 px`, `vis=1.00`) có mask sạch và box ôm sát vật (gương chiếu hậu phải mở rộng box `bus#1` sát tới trụ đèn). Không sót nhãn vật thể nào; còn 10 vật `hidden`.
- Cần cải thiện kịch bản: Giữ khoảng hở an toàn giữa đầu xe buýt với cột đèn tín hiệu và bó vỉa bên phải; tăng cường hiệu ứng hạt mưa rơi, đưa thêm xe con vào giao lộ theo S-01 và bổ sung người đi bộ khuất một phần sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường giữa vỉa hè trái và tường bê tông cao bên phải vào ban đêm (lặp lại đúng góc đường của #02, #13, #15), có sương mờ nhẹ ở xa nhưng vẫn thiếu hạt mưa rơi theo S-01. Xe buýt `bus#1` đỗ ngang đường với đầu xe áp sát tường bê tông và bật đèn pha rọi mảng tường; `person#3` đi sang phải gần đầu xe, dưới gầm đuôi xe buýt lộ một phần lốp và đèn hậu của `car#2`.
- Nhận xét nhãn: `bus#1` (`539×226 px`, `vis=0.98`) và `person#3` (`38×117 px`, `vis=1.00`) có mask/box sát vật; riêng `car#2` chỉ lộ vệt gầm/lốp rất mảnh `81×11 px` (`vis=0.09`, `428 px`) dưới gầm xe buýt, bị che 91% nên **cần lọc bỏ** để tránh nhiễu cho mô hình nhận diện. Còn 34 vật `hidden`.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.10` hoặc chiều cao `< 20 px` như `car#2`; giảm lặp lại góc tường bê tông hẹp ở Town03, giữ khoảng cách đầu xe buýt tới tường, bật mưa rơi nhìn thấy được và thêm người đi bộ ló ra sau xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) **Đặt xe buýt thiếu tự nhiên và lỗi va chạm/địa hình**: 30/30 ảnh đều đặt `bus#1` chắn ngang gần vuông góc toàn bộ lòng đường (tắt đèn ở 28/30 ảnh, không có tài xế), nhiều frame bị trèo vỉa hè/bãi cỏ (#02, #04, #05, #09, #10, #14, #15, #18, #23, #26, #29) hoặc xuyên vật thể nặng như cây xuyên thân xe (#02) và cột hầm xuyên giữa xe (#24); (2) **Sai lệch điều kiện môi trường & bối cảnh so với S-01**: dù kịch bản yêu cầu đêm mưa (`rain=42`, `fog=12`, `sun=-8°`), gần như toàn bộ 30 ảnh không thấy hạt mưa rơi, nền cảnh lặp lại nhiều góc giống nhau trên Town03 (tường bê tông #02/#13/#15/#30, cầu vượt #20/#23/#26), thậm chí 3 ảnh (#08, #22, #24) lại sinh bên trong hầm đường bộ sáng đèn không có mưa/bầu trời; (3) **Thiếu đa dạng người/xe và nhiễu nhãn siêu nhỏ**: 30/30 ảnh đều chỉ có `person#3` mặc cùng một bộ đồ nâu đi lộ thiên 100% (`vis=1.00`) trước xe buýt mà 0/30 ảnh có người khuất một phần sau xe buýt, trong khi 8/30 ảnh chứa micro-box `car` nhiễu dưới gầm buýt hoặc quá xa (`3×3` đến `82×18 px`, `vis <= 0.18` ở #05, #07, #08, #13, #21, #25, #26, #30) và phần lớn phương tiện tự do đều bị che khuất hoàn toàn (`hidden` 1–41 vật/ảnh).
- Tình huống còn thiếu: (1) Người đi bộ — đặc biệt là trẻ em — bất ngờ ló ra một phần (`visibility` 0.25–0.75) từ sau đuôi hoặc đầu xe buýt đang đỗ; (2) Mưa đêm nặng hạt nhìn thấy rõ vệt mưa, vũng nước phản chiếu mạnh, đèn pha chói/ngược sáng và người đi bộ mặc áo mưa hoặc cầm ô; (3) Ngõ hẹp và đường phố đông đúc đặc trưng Việt Nam có nhiều xe đỗ ven đường, người đi bộ xen kẽ và mật độ giao thông giờ tan tầm; (4) Điều kiện tầm nhìn hạn chế thực sự do sương mù dày đặc hoặc ánh sáng ngược chiều làm mờ ranh giới vật thể.
- Đề xuất kịch bản cho lần chạy sau: (1) Bổ sung kiểm tra va chạm 3D (bounding box/mesh clearance) với cây, cột cầu, tường và lề đường, đồng thời loại các waypoint nằm trong hầm kín khỏi kịch bản đêm mưa; (2) Điều chỉnh góc xe buýt đỗ chếch tự nhiên ven làn (`yaw` hợp lý thay vì chắn ngang 90°), bật đèn pha/đèn hông xe buýt và đặt cự ly camera 10–12 m ổn định; (3) Tăng `precipitation` (65–80), `precipitation_deposits` (60–80), `wetness` (70–90) và `fog_density` (20–35) để hạt mưa/sương thể hiện rõ trên RGB; (4) Lập trình quỹ đạo cho ít nhất 1 người đi bộ xuất hiện khuất một phần sau xe buýt (`visibility` mục tiêu 0.3–0.7), đa dạng hóa blueprint/trang phục (kể cả trẻ em, đồ tối màu/áo mưa) và phân bổ xe tự do xuất hiện trong vùng nhìn thấy hai bên xe buýt; (5) Áp dụng quy tắc hậu xử lý lọc bỏ nhãn có `visibility < 0.10` hoặc kích thước `< 20×20 px` (loại các dải `car` lọt gầm như `77×5`, `6×2`, `3×3`, `9×4 px`), đồng thời mở rộng đa dạng bản đồ (ngoài Town03) và kết hợp thêm lô ảnh AI (`G1–G5`) cho bối cảnh Việt Nam.
