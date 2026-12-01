# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang các làn, người lộ toàn thân trước hông xe, vạch đường và vệt sáng trên mặt nhựa rõ hơn hạt mưa.
- Nhận xét nhãn: Box xe còn bao gương bên phải. Mask người kết thúc ở bàn chân. Tỷ lệ nhìn thấy của xe buýt 98,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Lấy thêm thời điểm ngay trước khi người đi ra khỏi mép xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Vòm lá tiền cảnh lấn xuống nóc xe phía trái, người đã đi tới đầu xe gần bức tường. Vệt đèn phản trên làn bên phải gợi mặt đường ướt, còn vùng tán lá làm khó đọc vệt mưa.
- Nhận xét nhãn: Mask xe khuyết theo tán lá, trong khi người ở phía dưới vẫn nguyên vẹn. Tỷ lệ nhìn thấy của xe buýt 93,8%, người chính 100,0%.
- Cần cải thiện kịch bản: Dịch điểm dừng xe dọc lề để thay đổi phần thân xe bị cây che.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Hai đèn đường hai bên và tòa nhà sáng phía xa làm nổi đường viền xe, người đứng gần giữa làn.
- Nhận xét nhãn: Người nhỏ hơn bánh xe về bề ngang nhưng box vẫn bao được cả hai chân. Tỷ lệ nhìn thấy của xe buýt 98,7%, người chính 99,9%.
- Cần cải thiện kịch bản: Giảm cường độ đèn nền ở một lượt để kiểm tra tương phản của người.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây chắn đuôi xe bên trái, bên phải còn một xe con đỏ chạy trên đường cắt ngang. Người hiện rõ phía trước bánh sau; thân cây che xe buýt thay vì xe buýt che người.
- Nhận xét nhãn: Box xe con tách riêng khỏi xe buýt. Phần xe buýt sau thân cây không được tô. Tỷ lệ nhìn thấy của xe buýt 92,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Cho xe con đi qua giao lộ ở nhiều thời điểm để thay tỷ lệ chồng lấp.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt áp sát mép trái ảnh, người đi ngang trước dải sọc xanh, bên phải có vỉa hè và bồn cây.
- Nhận xét nhãn: Xe con số 4 chỉ còn một dải cao 5 px dưới gầm. Nên lọc khi đánh giá box xe dễ nhận dạng. Tỷ lệ nhìn thấy của xe buýt 98,7%, người chính 99,9%.
- Cần cải thiện kịch bản: Tăng khoảng cách ngang giữa hai xe để thu cả lúc xe con vừa ló ra.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe nằm ngang trước một nhà mái đỏ, người ở nửa phải khung, nền đường rộng và khá trống.
- Nhận xét nhãn: Box người nằm trước thân xe, mask chân kéo xuống nền đường. Hai lớp phân biệt được ở chỗ giao nhau. Tỷ lệ nhìn thấy của xe buýt 98,5%, người chính 100,0%.
- Cần cải thiện kịch bản: Dịch người xuất phát về phía đầu xe để tạo thời điểm thân xe che chân.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngoài xe buýt giữa đường còn có một xe con bị cắt ở biên trái và một phần xe sau gầm.
- Nhận xét nhãn: Giữ xe số 12 sát biên như ca cắt khung. Xe số 7 chỉ lộ một dải cao 18 px. Tỷ lệ nhìn thấy của xe buýt 98,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Dịch camera sang trái để ghi cả lúc xe số 12 hiện trọn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trần thấp và tường hắt sáng mạnh, người đi trước bánh sau xe buýt, cảnh có mái che khó thể hiện mưa.
- Nhận xét nhãn: Người có viền rõ. Xe số 2 chỉ lộ vùng 38×9 px nên tách khỏi tập xe dễ nhìn. Tỷ lệ nhìn thấy của xe buýt 98,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Đặt xe sát cửa ra khỏi đoạn có mái để lấy vùng đường chịu mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Mặt tiền trắng bên phải khá sáng, chân người nằm sát vạch trắng chéo dưới thân xe.
- Nhận xét nhãn: Mask đỏ vẫn tách được chân người ở nơi vạch trắng đi qua box. Tỷ lệ nhìn thấy của xe buýt 98,8%, người chính 100,0%.
- Cần cải thiện kịch bản: Đổi phía đèn đường để tạo mẫu người có độ tương phản thấp trên cùng nền sáng.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong sang trái, người đi ngang trùng vị trí bánh sau trên ảnh.
- Nhận xét nhãn: Mask người nằm phía trước bánh. Phần thân tối có thể hòa màu với lốp khi nhìn RGB. Tỷ lệ nhìn thấy của xe buýt 98,0%, người chính 100,0%.
- Cần cải thiện kịch bản: Đổi màu áo giữa sáng và tối ở cùng vị trí bánh xe.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt ở xa hơn, người nằm giữa hai vạch đường, hai bên có cây, tường và cột đèn.
- Nhận xét nhãn: Box người cao 115 px. Vẫn đủ chi tiết để giữ dù nhỏ hơn xe nhiều. Tỷ lệ nhìn thấy của xe buýt 98,9%, người chính 100,0%.
- Cần cải thiện kịch bản: Lùi camera thêm một khoảng để tạo nhiều kích thước người hơn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe chiếm phần lớn chiều ngang, người đi sát hình chiếu bánh sau và vạch vàng đôi.
- Nhận xét nhãn: Box chân người vượt xuống dưới mép gầm đúng theo RGB. Phần áo và lốp có màu gần nhau. Tỷ lệ nhìn thấy của xe buýt 97,8%, người chính 100,0%.
- Cần cải thiện kịch bản: Lấy chuỗi trước và sau lúc người đi qua bánh sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Hai đèn đường sáng, một quầng sáng lớn trên tường phải, người rõ hơn hai mảnh xe ở trái. Quầng sáng trên tường giúp thấy xe nhưng không đủ để suy ra lượng mưa.
- Nhận xét nhãn: Xe số 2 chỉ cao 6 px, xe số 17 còn vùng 23×29 px. Nên rà hai mức che riêng. Tỷ lệ nhìn thấy của xe buýt 98,9%, người chính 100,0%.
- Cần cải thiện kịch bản: Dịch xe con số 17 ra khỏi đường viền xe buýt để tăng diện tích thấy được.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường bên phải xuất hiện xe đỏ bị cắt bởi mép ảnh, người chính ở nửa trái xe buýt. Khung này đáp ứng cả bố trí người trước xe buýt và sự hiện diện của xe khác trong S-01.
- Nhận xét nhãn: Box xe đỏ dừng đúng biên phải, người vẫn có box riêng. Tỷ lệ nhìn thấy của xe buýt 98,7%, người chính 100,0%.
- Cần cải thiện kịch bản: Mở rộng khoảng nhìn sang phải để thu cả xe trước khi nó ra ngoài khung.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người xuất hiện sát bánh trước, ngay phía tường phải, nền đường dưới đèn có vệt phản sáng.
- Nhận xét nhãn: Dù người và bánh trước trùng trên ảnh, người đứng phía camera nên vẫn thấy gần như toàn thân. Tỷ lệ nhìn thấy của xe buýt 98,1%, người chính 99,9%.
- Cần cải thiện kịch bản: Cho người xuất phát phía bên kia xe và chụp lúc vừa ló qua đầu xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người ở bên phải, một người đi trước xe, một người gần vỉa hè và lớn hơn trên ảnh. Đây là biến thể có người thứ hai của S-01, song cả hai người đều gần như lộ toàn thân.
- Nhận xét nhãn: Hai box người riêng biệt, người số 7 cao 187 px. Không gộp hai người thành một nhãn. Tỷ lệ nhìn thấy của xe buýt 97,8%, người chính 99,9%.
- Cần cải thiện kịch bản: Điều chỉnh thời điểm để hai quỹ đạo chồng lấp một phần trong ảnh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi qua phía bánh sau, chân nằm trên vạch vàng, bên phải xe là tường gạch thấp.
- Nhận xét nhãn: Box bao cả sải chân, mask đỏ kết thúc trước vùng lốp phía sau. Tỷ lệ nhìn thấy của xe buýt 98,4%, người chính 100,0%.
- Cần cải thiện kịch bản: Giữ vị trí xe và đổi hướng đi của người để có tư thế ngược lại.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt lớn gần kín đường, người ở gần giữa hai vạch trắng, bên phải có mũi tên trên mặt đường. Ánh đèn phản dưới chân người rõ hơn dấu hiệu mưa trong không khí.
- Nhận xét nhãn: Box người cao 163 px. Khoảng trống giữa hai chân thuộc box nhưng không thuộc mask. Tỷ lệ nhìn thấy của xe buýt 98,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Tăng khoảng cách từ camera đến xe để đa dạng tỷ lệ gần–xa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Trên nền những căn nhà sáng đèn, người hiện thành một dáng hẹp trước hông xe.
- Nhận xét nhãn: Box người rộng 27 px và cao 126 px. Hình dạng hẹp phù hợp tư thế nhìn nghiêng. Tỷ lệ nhìn thấy của xe buýt 98,8%, người chính 100,0%.
- Cần cải thiện kịch bản: Đổi góc giữa hướng đi và trục camera để thu người ở tư thế chéo.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe nằm ngang dưới kết cấu trên cao, người ở ngay trước bánh phía phải, nền có ánh đèn vàng.
- Nhận xét nhãn: Mask người tách được khỏi bánh và vạch trắng. Giữ trường hợp màu áo gần màu nền. Tỷ lệ nhìn thấy của xe buýt 98,6%, người chính 100,0%.
- Cần cải thiện kịch bản: Dời điểm chụp ra mép kết cấu để so sánh người trong và ngoài bóng che.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Một xe con xuất hiện bên trái đuôi xe buýt, người chính đi ngay trước bánh sau.
- Nhận xét nhãn: Xe số 4 lộ 58% nên giữ. Mảnh 6×2 px của xe số 2 khó xác nhận qua RGB. Tỷ lệ nhìn thấy của xe buýt 98,5%, người chính 100,0%.
- Cần cải thiện kịch bản: Cho xe con bên trái tiến ra thêm nửa thân ở lượt chụp sau.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong đoạn có trần, cột tiền cảnh che phần đuôi bên trái của xe, người ở phía sáng.
- Nhận xét nhãn: Box xe bắt đầu sát cột, mask dừng ở đường biên che. Người vẫn nhìn rõ cả chân. Tỷ lệ nhìn thấy của xe buýt 86,2%, người chính 100,0%.
- Cần cải thiện kịch bản: Đổi độ lệch ngang camera để cột lần lượt che xe rồi che một phần người.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ánh sáng từ công trình trên cao vàng và mạnh, người ở giữa xe, vỉa hè phải sát đầu xe.
- Nhận xét nhãn: Box đỏ kéo đến chân trên nền đường. Chỉ có hai vật thể có pixel nhãn. Tỷ lệ nhìn thấy của xe buýt 98,4%, người chính 100,0%.
- Cần cải thiện kịch bản: Chuyển một điểm chụp sang đoạn đường trống có mưa cùng thời điểm.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột tối giữa khung chia xe buýt thành hai phần, người gần như hòa vào mặt cột tối. Ở vị trí có mái, khung này kiểm tra tương phản tốt hơn điều kiện mưa ngoài trời.
- Nhận xét nhãn: Một box xe bao hai mảng mask rời. Người có mask trước nền cột và vis=1 dù rất khó nhìn trong RGB. Tỷ lệ nhìn thấy của xe buýt 66,0%, người chính 100,0%.
- Cần cải thiện kịch bản: Giữ ca tương phản thấp, thêm đèn hắt bên để so sánh khả năng phát hiện.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Trên vạch qua đường, người và xe buýt đều rất tối, bên phải đầu xe ló ra một xe khác.
- Nhận xét nhãn: Xe số 6 có vùng 57×36 px còn dùng được. Xe số 2 chỉ có vùng 3×3 px nên lọc. Tỷ lệ nhìn thấy của xe buýt 98,7%, người chính 100,0%.
- Cần cải thiện kịch bản: Tăng nhẹ chiếu sáng tại vạch qua đường, giữ góc xe để so sánh cùng cảnh.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới sàn công trình sáng, người bước qua giữa thân xe, phía xa trái có một vật thể rất nhỏ.
- Nhận xét nhãn: Xe số 4 có vis=1 nhưng chỉ 9×4 px. Khoảng cách làm xe quá nhỏ dù không bị che. Tỷ lệ nhìn thấy của xe buýt 98,7%, người chính 100,0%.
- Cần cải thiện kịch bản: Đưa xe nền lại gần cho tới khi đường viền đủ kiểm tra bằng mắt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Vật cản tối tiền cảnh chiếm phần lớn bên trái, nửa phải của xe lộ ra trước vùng tường sáng.
- Nhận xét nhãn: Mask xe bị cắt mạnh phía trái. Người vẫn có box cao 131 px ở sát đường biên tối. Tỷ lệ nhìn thấy của xe buýt 79,7%, người chính 100,0%.
- Cần cải thiện kịch bản: Dịch camera ngang theo từng bước nhỏ để thu người lúc mới ló khỏi vật cản.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính ở sát đầu xe, có thêm một người nhỏ hơn trên vỉa hè ở biên phải. Người thứ hai đứng bên phải đầu xe và hiện gần trọn thân, nên chưa thể dùng làm mẫu người khuất sau xe.
- Nhận xét nhãn: Người số 29 cao 92 px và có nhãn riêng. Cần rà tới biên phải để không bỏ sót. Tỷ lệ nhìn thấy của xe buýt 98,0%, người chính 100,0%.
- Cần cải thiện kịch bản: Cho người trên vỉa hè tiến gần lề để tăng đa dạng vị trí tương đối.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người gần bánh sau, một cột đèn sáng đứng gần đầu xe bên phải, mặt đường rộng và vắng.
- Nhận xét nhãn: Box người rộng 40 px, hai chân nằm phía trước bánh và được tô riêng khỏi xe. Tỷ lệ nhìn thấy của xe buýt 98,2%, người chính 100,0%.
- Cần cải thiện kịch bản: Thêm xe đi cùng chiều phía xa để cảnh có nhiều tầng khoảng cách.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Người ở trước nửa phải xe buýt, tường bên phải có quầng sáng, gầm xe rất tối.
- Nhận xét nhãn: Xe số 2 dưới gầm chỉ còn vùng 81×11 px, nên giữ thông tin che nhưng lọc khi đánh giá xe rõ. Tỷ lệ nhìn thấy của xe buýt 98,5%, người chính 100,0%.
- Cần cải thiện kịch bản: Thay vị trí xe con theo chiều ngang để thu thêm các mức lộ dưới và bên cạnh xe buýt.

## Tổng kết cả lô

**Đối chiếu S-01.** Trong 30 khung review có 30 xe buýt, 32 người và 14 xe con có pixel nhìn thấy (đếm theo từng khung, một đối tượng có thể xuất hiện nhiều lần). Chỉ 10/30 khung có xe con nhìn thấy. Điều kiện xe buýt chắn ngang và người đi phía trước xuất hiện xuyên suốt; điều kiện người đi bộ bị xe che và mưa nhìn rõ cần được đánh giá riêng.

| Cặp khung đối chứng | Chi tiết cần kiểm tra | Kết luận cho lần sinh tiếp |
|---|---|---|
| [ba18d40f](../labels_carla/overlay/ba18d40f.png) và [0043cbf5](../labels_carla/overlay/0043cbf5.png) | Xe buýt lần lượt lộ 66,0% và 98,6%, người chính đều lộ 100%. | Lấy mẫu theo visibility của **người** để thu ca người vừa ló ra. Chọn khung theo visibility của xe buýt dễ thu nhầm tình huống cột che xe. |
| [40394169](../data/class_pack/road/qc/rgb/40394169.png) và [cac46a37](../data/class_pack/road/qc/rgb/cac46a37.png) | Khung đầu có tường và trần sáng, khung sau có vạch qua đường tối ngoài trời. Bề mặt phản chiếu ở cả hai kiểu cảnh. | Khi kiểm tra mưa, tách vị trí có mái và ngoài trời. Render cặp cùng camera với mưa 0 và 42 để nhận biết phần thay đổi do mưa. |
| [d5f2d73a](../labels_carla/overlay/d5f2d73a.png) và [f49a4e3a](../labels_carla/overlay/f49a4e3a.png) | Xe 9×4 px nhìn thấy 100%, còn xe 81×11 px chỉ lộ 9,4%. | Phân biệt vật xa và vật bị che trước khi lọc. Với vật xa, đưa xe lại gần; với vật bị che, đổi vị trí tương đối giữa hai xe. |


1. **Thiếu giai đoạn người vừa ló ra.** Trong cả 30 khung, người chính (#3) có tỷ lệ nhìn thấy từ 99,9% đến 100%. Cột che xe trong `ba18d40f` và bóng tối trong `dc597ecd` làm cảnh khó đọc nhưng chưa tạo ra mẫu người bị che một nửa. Lần chạy sau, cho người đi từ phía xa xe buýt và lấy liên tiếp các mốc mới ló, lộ nửa người và lộ toàn thân.
2. **Đêm mưa chưa thể hiện đồng đều.** Mặt đường có vệt phản chiếu ở `0043cbf5`, trong khi mái che và đèn tường chi phối `40394169` và `aa16401a`. Từ một ảnh tĩnh khó xác nhận cường độ mưa. Giữ cố định camera, đối chiếu hai lượt ngoài trời với mưa 42 và 75, sau đó rà vệt mưa và phản chiếu.
3. **Ít biến thể về bố trí và giao thông nhìn thấy.** Thân xe buýt nằm ngang xuyên suốt. Chỉ hai khung có người thứ hai nhìn thấy được (`8a6f0943`, `e04b23dc`); một số xe con chỉ lộ vài pixel. Số xe được cấu hình trong thế giới mô phỏng không cho biết có bao nhiêu xe trong tầm camera. Nên đổi góc đỗ xe buýt, đặt xe nền đi qua vùng nhìn và lấy mẫu theo số đối tượng thực sự hiện diện.

Ưu tiên bổ sung cảnh trẻ em khuất sau xe đỗ, người qua đường trong mưa ngoài trời, ngõ hẹp, sương hoặc ngược sáng và cảnh tan tầm. Khi rà lượt mới, phân nhóm theo kích thước box và tỷ lệ nhìn thấy riêng: xe 9×4 px trong `d5f2d73a` là ví dụ vật nhỏ nhưng hoàn toàn nhìn thấy.
