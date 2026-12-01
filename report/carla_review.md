# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh chập tối nhưng không thấy hạt mưa rơi, mặt đường khô ráo (chưa đạt thông số mưa 42 của S-01); xe buýt đỗ chắn ngang cách khoảng 10–12m nhưng đầu xe chạm sát tường bên phải khiến bánh trước nhấc lơ lửng khỏi mặt đường, một người đi bộ đứng ngay trước hông xe và không có xe con nào khác trong khung hình.
- Nhận xét nhãn: Box và mask của xe buýt (vàng) và người đi bộ (đỏ) ôm sát biên vật thể; tuy nhiên box xe buýt tính cả phần gầm lơ lửng không tiếp xúc mặt đường.
- Cần cải thiện kịch bản: Chỉnh lại tọa độ spawn xe buýt lùi sang trái để tránh va chạm vỉa hè làm lơ lửng bánh trước, tăng thông số wetness/precipitation để thấy rõ đường ướt và bổ sung xe con theo đúng S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời chập tối nhưng không thấy mưa, mặt đường hơi bóng nhẹ; phần đuôi xe buýt đâm xuyên qua tán cây ven đường bên trái và đầu xe chạm sát tường bên phải, người đi bộ đứng sát đầu xe buýt và thiếu xe con phía trước.
- Nhận xét nhãn: Mask vàng của xe buýt bị tán cây che khuất một phần ở góc trên bên trái nhưng box vẫn bao trọn chiều dài xe; nhãn người đi bộ ôm sát người.
- Cần cải thiện kịch bản: Đặt điều kiện kiểm tra khoảng trống (collision/clearance check) khi spawn xe buýt để không đâm xuyên cây xanh và tường chắn, đồng thời thêm xe con lưu thông tự do.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường phố rộng ban đêm có vạch kẻ rõ, mặt đường có độ bóng nhẹ nhưng thiếu hạt mưa rơi và sương mù; xe buýt đỗ ngang đúng khoảng cách 10–12m với người đi bộ băng qua trước thân xe nhưng thiếu xe con phía trước.
- Nhận xét nhãn: Cả hai nhãn `bus` và `person` đều có mask và bounding box chính xác, không bị lẹm hay dư thừa.
- Cần cải thiện kịch bản: Bổ sung thêm các phương tiện khác (xe con chạy ngược/xuôi chiều) và người đi bộ thứ hai khuất sau xe buýt để tăng độ phức tạp thay vì đường quá trống.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đạt gần đúng kịch bản S-01 khi có đủ xe buýt chắn ngang, người đi bộ băng ngang trước đuôi xe buýt và 1 xe con màu tối xuất hiện bên phải; tuy nhiên đuôi xe buýt bị thân cây ven đường che/xuyên qua và không thấy hạt mưa.
- Nhận xét nhãn: Nhãn `person` (đỏ), `bus` (vàng) và `car` (xanh dương) ở bên phải đều khít vật thể, xử lý tốt phần thân cây che ngang đuôi xe buýt.
- Cần cải thiện kịch bản: Dịch chuyển điểm spawn xe buýt ra khỏi gốc cây bên trái để tránh lỗi đâm xuyên vật thể (clipping) và tăng mật độ mưa hiển thị.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bánh trước xe buýt leo lên vỉa hè lát gạch bên phải khiến thân xe nghiêng và bánh trước lơ lửng; người đi bộ đứng ngay trước giữa thân xe buýt; mặt đường khô và không thấy rõ mưa rơi.
- Nhận xét nhãn: Xuất hiện một nhãn `car` (xanh dương) rất nhỏ ở gầm giữa xe buýt do xe con phía sau bị che khuất tới >90% chỉ lộ phần gầm/bánh, dễ gây nhiễu khi train detector.
- Cần cải thiện kịch bản: Lọc bỏ các ground-truth box có mức độ che khuất (occlusion) quá cao (>85%) hoặc diện tích dưới ngưỡng tối thiểu, đồng thời sửa vị trí spawn xe buýt tránh vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khung cảnh ngã tư chập tối khá tự nhiên, xe buýt nằm ngang đường không bị va chạm vật cản, người đi bộ băng qua trước đầu xe buýt; tuy nhiên đường vẫn khá khô so với thông số mưa 42 và vắng xe con.
- Nhận xét nhãn: Box và mask cho xe buýt và người đi bộ rất chuẩn xác, ôm sát bánh xe, gương chiếu hậu và dáng người.
- Cần cải thiện kịch bản: Tăng hiệu ứng phản xạ vũng nước trên mặt đường nhựa để thể hiện đúng điều kiện đêm mưa của kịch bản S-01 và thêm xe con di chuyển ở làn bên cạnh.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Khung hình có đủ xe buýt chắn ngang, người đi bộ phía trước xe buýt và một xe con đỗ/chạy bên trái đúng bố cục S-01; tuy nhiên hạt mưa và sương mù chưa rõ rệt trên không gian ảnh.
- Nhận xét nhãn: Nhãn `car` bên trái, `bus` ở giữa và `person` đều bám sát biên; có một mảnh nhãn `car` nhỏ lộ ra dưới gầm xe buýt do xe phía sau bị che gần hết.
- Cần cải thiện kịch bản: Bổ sung bộ lọc visibility tối thiểu để loại bỏ phần mảnh xe bị che khuất dưới gầm xe buýt, đồng thời tăng cường hiệu ứng mưa rơi.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt bị spawn ngay trong hầm chui/gầm cầu hẹp, đầu xe sát tường phải và đuôi xe sát cột bê tông trái; ánh sáng đèn hầm phản chiếu mặt đường ướt khá tốt nhưng người đi bộ đứng trong vùng tối góc trái khó quan sát.
- Nhận xét nhãn: Nhãn `bus` và `person` ôm sát vật thể; tuy nhiên lại lọt một mảnh mask `car` siêu nhỏ dưới gầm đuôi xe buýt do xe bị che khuất gần hoàn toàn.
- Cần cải thiện kịch bản: Giới hạn khu vực spawn kịch bản S-01 ở đường ngoài trời thay vì trong hầm hẹp gây kẹt đầu/đuôi xe buýt, và lọc bỏ nhãn bị che khuất quá 85%.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm ngang đường trước dãy nhà trắng, người đi bộ băng ngang trước mũi xe; tuy nhiên đầu xe buýt chạm sát trụ gạch bên phải, mặt đường khô và hoàn toàn thiếu xe con.
- Nhận xét nhãn: Box và mask của `bus` và `person` rõ ràng, chính xác, không có nhãn rác đi kèm.
- Cần cải thiện kịch bản: Tăng mật độ giao thông xung quanh (thêm xe con và người đi bộ trên vỉa hè) và điều chỉnh độ ướt mặt đường để phản ánh đúng thời tiết mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong có nhiều cây xanh hai bên, xe buýt đỗ ngang đường và người đi bộ băng qua sát bánh sau; mặt đường chỉ hơi ẩm nhẹ, thiếu hạt mưa và thiếu xe con phía trước.
- Nhận xét nhãn: Mask và box của xe buýt và người đi bộ ôm sát đối tượng, tách bạch rõ phần người chồng lên bánh sau xe buýt.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ đang lấp ló phía sau đuôi xe buýt (ca khuất tầm nhìn nguy hiểm) và tăng thông số mưa/sương mù.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bối cảnh đường thẳng có cột đèn hai bên, xe buýt nằm ngang đúng khoảng cách 10–12m với người đi bộ phía trước, nhưng mặt đường vẫn quá khô so với thông số mưa 42 và không có xe con nào.
- Nhận xét nhãn: Nhãn `bus` và `person` rất sạch, khung bao vừa khít chiều cao và chiều rộng vật thể.
- Cần cải thiện kịch bản: Thêm ít nhất 1–2 xe con ở làn đối diện hoặc phía sau xe buýt, đồng thời bật hiệu ứng hạt mưa rơi trước đèn pha xe ego.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm ngang đường trước khu nhà cao tầng, người đi bộ băng qua ngay trước bánh sau xe buýt; ánh sáng chập tối hợp lý nhưng thiếu mưa rơi và thiếu xe con theo kịch bản.
- Nhận xét nhãn: Box và mask cho xe buýt và người đi bộ chính xác, phần bóng đổ dưới gầm xe không bị nhận nhầm vào mask.
- Cần cải thiện kịch bản: Đa dạng hóa ngoại hình và tư thế người đi bộ (thay vì lặp lại cùng một mẫu nhân vật mặc đồ nâu) và bổ sung xe con.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Có ánh đèn pha rọi mạnh lên tường đá bên phải tạo độ chân thực ban đêm, mặt đường có phản chiếu ẩm ướt nhẹ; tuy nhiên đầu xe buýt đâm sát bức tường đá và không thấy hạt mưa.
- Nhận xét nhãn: Ngoài nhãn `bus` và `person` chính xác, xuất hiện mảnh nhãn `car` rất nhỏ ở dưới gầm đuôi xe buýt do xe phía sau bị che khuất gần hết.
- Cần cải thiện kịch bản: Lọc bỏ nhãn xe bị che khuất quá 85% dưới gầm xe buýt và đặt xe buýt ở vị trí lòng đường rộng hơn để tránh đâm sát tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Khung hình đạt đầy đủ các thành phần chính của S-01 gồm xe buýt chắn ngang, người đi bộ băng qua trước xe buýt và một xe con màu đỏ phía bên phải; tuy nhiên hiệu ứng mưa và sương mù còn mờ nhạt.
- Nhận xét nhãn: Cả 3 nhãn `bus`, `person` và `car` (xanh dương bên phải) đều có box và mask rất chuẩn, rõ nét.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng mưa rơi và mặt đường ướt phản chiếu đèn hậu xe con đỏ để tăng độ khó sát thực tế đêm mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đầu xe buýt chạm sát tường đá bên phải làm bánh trước hơi nhấc nhẹ, người đi bộ đứng sát ngay mũi xe buýt (vị trí điểm mù nguy hiểm); mặt đường khô và thiếu xe con.
- Nhận xét nhãn: Nhãn `person` chồng lên vùng đầu xe buýt được tách mask và box khá tốt, không bị gộp nhầm với `bus`.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa đầu xe buýt và tường vỉa hè khi sinh kịch bản, đồng thời thêm xe con chạy tự do trên bản đồ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khung hình có tới 2 người đi bộ (1 người băng qua trước mũi xe buýt, 1 người đứng trên vỉa hè bên phải) giúp tăng tính tự nhiên; tuy nhiên mặt đường vẫn khô, thiếu mưa và thiếu xe con.
- Nhận xét nhãn: Cả 2 nhãn `person` (đỏ) và 1 nhãn `bus` (vàng) đều có mask và box ôm khít, nhận diện tốt người đứng trên vỉa hè.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ bị che khuất một phần phía sau xe buýt và tăng hiệu ứng mưa/đường ướt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt nằm ngang đường trước khu dân cư tối đèn, người đi bộ băng qua sát đuôi xe buýt; không thấy hạt mưa rơi, mặt đường khô và không có xe con nào xuất hiện.
- Nhận xét nhãn: Box và mask cho xe buýt và người đi bộ bám sát biên, không bị lỗi nhiễu.
- Cần cải thiện kịch bản: Tăng mật độ xe lưu thông xung quanh (thêm xe con phía trước hoặc làn đối diện) và điều chỉnh tham số thời tiết để mặt đường có độ ướt rõ rệt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt đỗ ngang đúng vị trí trung tâm, người đi bộ băng qua trước nửa đầu xe buýt; ánh sáng chập tối ổn nhưng hoàn toàn thiếu mưa, sương mù và xe con phía trước.
- Nhận xét nhãn: Nhãn `bus` và `person` chuẩn xác, box bao gọn gương chiếu hậu xe buýt và toàn thân người đi bộ.
- Cần cải thiện kịch bản: Bổ sung thêm tình huống người đi bộ bước ra từ sau đuôi xe buýt và tăng độ phản xạ mặt đường khi mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Khung cảnh ngã tư rộng ban đêm, mặt đường có độ bóng ẩm phản chiếu ánh đèn khá tốt nhưng vẫn thiếu hạt mưa rơi; xe buýt đỗ ngang đúng cự ly nhưng vắng xe con.
- Nhận xét nhãn: Box và mask của xe buýt và người đi bộ ôm sát đối tượng, chất lượng ground-truth tốt.
- Cần cải thiện kịch bản: Tận dụng bối cảnh ngã tư rộng này để bổ sung thêm xe con rẽ ngang hoặc dừng chờ đèn đỏ nhằm tăng mật độ giao thông đúng S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt spawn dưới gầm cầu vượt có nhiều trụ bê tông, đầu xe buýt bị trụ cầu bên phải che khuất/chạm sát; mặt đường khô và thiếu xe con.
- Nhận xét nhãn: Box `bus` kéo dài bao trọn cả phần đầu xe bị trụ bê tông che khuất trong khi mask vàng chỉ tô phần nhìn thấy, đúng chuẩn modal/amodal nhưng dễ gây khó cho detector.
- Cần cải thiện kịch bản: Tránh đặt xe buýt ngang qua các vị trí có trụ cầu vượt sát lòng đường gây che khuất/va chạm đầu xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Khung hình có đủ xe buýt, người đi bộ băng qua phía đuôi xe và 1 xe con màu tối phía bên trái đạt bố cục S-01; tuy nhiên hạt mưa chưa rõ và người đi bộ vẫn lặp lại đúng một mẫu nhân vật.
- Nhận xét nhãn: Các nhãn `bus`, `person` và `car` bên trái đều ôm sát vật thể, không bị nhiễu hay sót nhãn.
- Cần cải thiện kịch bản: Thay đổi đa dạng trang phục, chiều cao người đi bộ (thêm trẻ em, người mặc áo tối màu khó thấy ban đêm) và tăng hiệu ứng mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt nằm trong đường hầm tối, phần đuôi xe đâm xuyên hẳn vào khối trụ bê tông lớn bên trái (lỗi vật lý/va chạm nghiêm trọng); mặt đường hầm bóng ướt nhưng không phù hợp kịch bản ngoài trời.
- Nhận xét nhãn: Mask vàng bị cắt cụt bởi trụ bê tông nhưng box `bus` vẫn kéo dài xuyên qua khối bê tông để bao phần đuôi xe bị che; nhãn `person` ôm sát người.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm có trụ giữa đường và kiểm tra va chạm trước khi lưu frame.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt nằm ngang trên đường phố rộng, người đi bộ băng qua trước thân xe; mặt đường khô ráo chưa thể hiện được thông số mưa 42 và thiếu xe con phía trước.
- Nhận xét nhãn: Nhãn `bus` và `person` sạch sẽ, ôm khít biên vật thể và không có mảnh nhãn rác.
- Cần cải thiện kịch bản: Tăng tham số mưa/độ ướt mặt đường và bổ sung xe con di chuyển trên các làn lân cận.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi bố cục nghiêm trọng nhất lô: một trụ bê tông lớn trong hầm chắn ngay giữa thân xe buýt, cắt đôi xe buýt và che gần như hoàn toàn người đi bộ đứng nấp sát chân trụ trong vùng tối.
- Nhận xét nhãn: Box `bus` bao trọn cả 2 phần xe bị trụ cắt đôi; nhãn `person` gán cho người đứng trong bóng tối sát trụ rất khó nhận diện bằng mắt thường.
- Cần cải thiện kịch bản: Cấm spawn kịch bản S-01 tại khu vực hầm có cột chống giữa làn đường để tránh vật cản khổng lồ chắn ngang tâm camera.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Khung cảnh có vạch qua đường (zebra crossing) và sương mù nhẹ khá hợp lý cho kịch bản người sang đường, có xe buýt, người đi bộ và xe con phía trước; tuy nhiên ánh sáng hơi tối và thiếu hạt mưa.
- Nhận xét nhãn: Box `car` (xanh dương) phía trước mũi xe buýt bị che khuất phần lớn chỉ lộ đầu xe nhưng vẫn được gán nhãn; nhãn `bus` và `person` chuẩn xác.
- Cần cải thiện kịch bản: Tận dụng thêm các vị trí có vạch sang đường như frame này nhưng tăng nhẹ ánh sáng đèn đường và hiệu ứng mưa ướt mặt đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt nằm ngang dưới gầm cầu vượt, người đi bộ băng qua trước thân xe; mặt đường khô và không có xe con nào xuất hiện trong khung hình.
- Nhận xét nhãn: Nhãn `bus` và `person` ôm sát biên vật thể, không phát sinh nhãn nhiễu.
- Cần cải thiện kịch bản: Bổ sung xe con và người đi bộ thứ hai khuất sau xe buýt, đồng thời làm rõ hiệu ứng mưa và vũng nước trên mặt đường.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khung hình quá tối trong đường hầm hẹp, toàn bộ nửa đuôi xe buýt và người đi bộ bị bức tường tối bên trái che khuất/đâm xuyên, chỉ thấy lờ mờ phần chân người đi bộ.
- Nhận xét nhãn: Box `bus` chỉ bao phần nửa đầu xe lộ ra khỏi tường, còn nhãn `person` phải gán cho người chìm trong mảng tối bên trái có visibility cực thấp.
- Cần cải thiện kịch bản: Loại bỏ các frame bị tường/vật cản che khuất gần hết đối tượng và không spawn kịch bản ở đoạn đường hầm quá tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khung hình tốt với 2 người đi bộ (1 người băng qua trước mũi xe buýt, 1 người đứng trên vỉa hè bên phải), đường rộng thoáng; tuy nhiên mặt đường vẫn khô và thiếu xe con phía trước.
- Nhận xét nhãn: Cả 2 nhãn `person` và 1 nhãn `bus` đều rất khít và chính xác.
- Cần cải thiện kịch bản: Thêm xe con lưu thông ở làn đối diện hoặc phía sau xe buýt và tăng hiệu ứng mưa rơi ban đêm.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bối cảnh ngã tư chập tối có đèn tín hiệu ở xa, mặt đường hơi bóng nhẹ nhưng chưa thấy hạt mưa; xe buýt đỗ ngang đúng cự ly với người đi bộ băng qua trước bánh sau, thiếu xe con.
- Nhận xét nhãn: Box và mask của `bus` và `person` chuẩn xác, không bị lẹm hay sót đối tượng.
- Cần cải thiện kịch bản: Bổ sung các phương tiện khác tại ngã tư (xe con dừng đèn đỏ/rẽ) và tăng mật độ mưa/sương mù theo thông số S-01.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ngang đường trước dãy tường đá sáng đèn, người đi bộ băng qua trước mũi xe buýt; mặt đường có độ bóng nhẹ nhưng thiếu mưa rơi và đầu xe buýt hơi sát tường phải.
- Nhận xét nhãn: Ngoài nhãn `bus` và `person` chính xác, xuất hiện mảnh nhãn `car` nhỏ dưới gầm đuôi xe buýt do xe phía sau bị che khuất gần hết.
- Cần cải thiện kịch bản: Lọc bỏ nhãn các xe bị che khuất quá 85% dưới gầm xe buýt và tăng hiệu ứng mưa rơi để đúng với điều kiện thời tiết S-01.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thời tiết chưa khớp kịch bản S-01:** Dù cấu hình yêu cầu `Mưa 42, sương 12`, phần lớn khung hình không thấy rõ hạt mưa rơi, sương mù mờ nhạt và mặt đường ở nhiều ảnh ngoài trời vẫn khô ráo, thiếu vũng nước phản chiếu ánh đèn ban đêm.
  2. **Lỗi va chạm hình học & vật cản che khuất bất hợp lý khi spawn:** Nhiều frame đặt xe buýt đâm xuyên vào gốc cây (ảnh 02, 04), leo vỉa hè làm lơ lửng bánh trước (ảnh 01, 05), hoặc spawn trong đường hầm có trụ bê tông cắt đôi thân xe buýt và che kín người đi bộ (ảnh 22, 24, 27).
  3. **Thiếu đa dạng đối tượng & nhiễu nhãn che khuất sâu:** Mật độ giao thông quá thưa (nhiều frame chỉ có đúng 1 xe buýt và 1 người đi bộ mặc cùng một kiểu trang phục nâu, thiếu xe con phía trước như S-01 mô tả), đồng thời pipeline xuất nhãn tự động vẫn giữ lại các mảnh `car` nhỏ xíu lộ ra dưới gầm xe buýt bị che khuất trên 90% (ảnh 05, 07, 08, 13, 30).
- Tình huống còn thiếu:
  - Bối cảnh giao thông đặc trưng tại Việt Nam như ngõ hẹp nhiều xe đỗ hai bên, mật độ xe hai bánh (xe máy/xe đạp) dày đặc vào giờ tan tầm.
  - Tình huống biên nguy hiểm thực tế như trẻ em bất ngờ chạy ra từ sau xe buýt đang đỗ.
  - Điều kiện thời tiết/ánh sáng khắc nghiệt rõ nét hơn như mưa lớn ban đêm phản chiếu mạnh trên mặt đường ướt, sương mù dày đặc hoặc chói sáng ngược chiều.
- Đề xuất kịch bản cho lần chạy sau:
  - Thêm bước kiểm tra va chạm (collision/clearance check) và loại bỏ các waypoint trong hầm hẹp/gần trụ cầu trước khi spawn xe buýt ngang đường.
  - Tăng tham số `precipitation`, `precipitation_deposits` (độ đọng nước mặt đường) và `fog_density`, đồng thời ngẫu nhiên hóa blueprint/trang phục/chiều cao của người đi bộ và tăng số lượng xe con chạy tự do.
  - Thiết lập ngưỡng lọc hậu xử lý ground-truth: loại bỏ các bounding box có tỷ lệ che khuất `occlusion > 85%` hoặc kích thước nhỏ hơn `20×20 px` để tránh nhãn nhiễu dưới gầm xe.