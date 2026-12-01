# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đường sáng, mặt đường ướt có phản chiếu nhưng không thấy hạt hay vệt mưa. Xe buýt CARLA đỗ ngang đường, chiếm khoảng 60% bề ngang ảnh; người đi bộ (đồ kaki) đi ngang trước xe buýt, giữa hai bánh. Nền nhà gạch đỏ hai bên, không có xe nào khác lọt vào khung (mô phỏng có 11 xe, 4 người nhưng đều bị che hoặc ngoài khung). Đúng bố cục S-01 nhưng chưa thấy mưa và xe buýt gần hơn yêu cầu: người cao 128 px, ước tính cách camera khoảng 6–7 m (yêu cầu 10–12 m).
- Nhận xét nhãn: bus#1 (579×242, vis 0,99) và person#3 (42×128, vis 1,00) ôm sát, mask khớp viền xe và người. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation` lên khoảng 80 và `precipitation_deposits` để thấy vệt mưa, vũng nước; lùi xe buýt ra 10–12 m đúng kịch bản.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp giữa tường đá bên phải và hàng cây bên trái; tán cây phía trước che góc trên đuôi xe buýt. Mặt đường có vệt phản chiếu đèn. Người đi bộ đứng sát bánh trước, gần chạm thân xe. Đuôi xe buýt chờm lên mép lề trái, đầu xe gần sát tường: vị trí đặt xe khó gặp ngoài thực tế.
- Nhận xét nhãn: bus#1 659×271, vis 0,94: mask đã trừ đúng phần lá cây che, box vẫn sát phần nhìn thấy. person#3 48×145 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc điểm đặt xe buýt nằm trong làn (cách lề, tường ít nhất 1 m) và không trùng gốc cây; tăng mưa.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, nhiều cột đèn, sương nhẹ làm mờ nhà ở xa (đúng sương 12). Xe buýt nằm ngang giữa ngã tư, người đi bộ đi giữa hai bánh. Không thấy "xe con phía trước" như kịch bản (5 xe trong mô phỏng đều bị che hoặc ngoài khung). Mặt đường ướt nhẹ, không thấy mưa rơi.
- Nhận xét nhãn: bus#1 569×240 và person#3 40×120 sát, mask sạch. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe con phía trước lệch làn hoặc xa hơn để camera thấy một phần; tăng số xe quanh ngã tư vì mật độ thấy được gần bằng 0.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn phần lớn lô (độ sáng trung bình 72/255). Cây to bên trái che đuôi xe buýt; người đi bộ đứng sát gốc cây ở phía đuôi xe, quần áo tối lẫn vào thân cây. Đuôi xe buýt nằm trên vỉa hè cạnh gốc cây (đặt sai chỗ). Xe con đỏ đậu phía sau bên phải.
- Nhận xét nhãn: bus#1 533×230, vis 0,93 (trừ phần thân cây che) hợp lý; person#3 44×123 đúng vị trí dù khó thấy bằng mắt, giữ làm ca khó; car#16 129×39 sát xe đỏ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra điểm đặt để xe buýt không lên vỉa hè; giữ ca cây che người và thêm vài frame người bước ra khỏi gốc cây.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt gần nhất lô (box 713×316, đầu xe sát mép trái ảnh); người cao 156 px, ước tính chỉ cách khoảng 5–6 m. Đuôi xe buýt nằm trên quảng trường lát gạch có chậu hoa, không phải lòng đường. Phía sau đầu xe có một xe màu đỏ ở xa (khoảng x 700–730, y 213–243) không có nhãn. Không thấy mưa.
- Nhận xét nhãn: bus#1 và person#3 sát. car#4 77×5 (vis 0,01) chỉ là vệt mỏng dưới gầm xe buýt, nên lọc. Thiếu nhãn xe đỏ (khoảng 30 px) nếu đó là xe thật; nếu là vật trang trí tĩnh thì cần ghi chú để không bị coi là bỏ sót.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách xe buýt 10–12 m và chỉ đặt trên làn đường; xuất cả xe đỗ tĩnh vào nhãn instance.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã ba, nhà trắng mái đỏ bên phải, tường xám bên trái, độ sáng 73. Xe buýt ngang đường, người đi bộ đi giữa hai bánh. Mặt đường khô hơn các ảnh khác, gần như không có phản chiếu, nên không giống đêm mưa.
- Nhận xét nhãn: bus#1 628×255 (vis 0,98) và person#3 44×138 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `wetness` và mưa; thêm xe chạy trên đường nhánh phía sau để có mật độ giao thông.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đèn đường, mặt đường ướt có vệt đèn đỏ phản chiếu dưới gầm xe buýt; xe con tối màu đậu bên trái, tòa nhà gạch đỏ bên phải. Người đi bộ đi trước xe buýt gần đầu xe. Đây là ảnh có mặt đường ướt rõ nhất lô.
- Nhận xét nhãn: car#12 207×71 (vis 0,94) sát xe tối màu bên trái; bus#1, person#3 sát. car#7 82×18 (vis 0,18) chỉ là phần xe nhìn qua gầm xe buýt, nên lọc vì không đủ hình dạng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ xe đỗ bên lề; tăng mưa rơi để thấy hạt mưa trong vùng đèn đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm hoặc đường dưới cầu: cột bê tông bên trái, tường gạch men trắng bên phải, đèn trần rất sáng (độ sáng 102). Trong hầm không có mưa nên ảnh không đúng điều kiện "đêm mưa". Người đi bộ đứng ở phía đuôi xe gần bánh sau, đèn đỏ hắt lên cột.
- Nhận xét nhãn: bus#1 606×260 và person#3 49×138 sát. car#2 38×9 (vis 0,03) là vệt dưới gầm, nên lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại các vị trí trong hầm khỏi kịch bản mưa (lọc điểm đặt theo vùng có mái che), hoặc gắn riêng điều kiện "trong hầm".

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ngã tư, nhà trắng nhiều tầng bên phải, khá sáng (độ sáng 103). Xe buýt nằm hơi chéo qua vạch kẻ đường; người đi bộ đi giữa hai bánh. Đường ướt nhẹ, không thấy mưa, không có xe nào khác.
- Nhận xét nhãn: bus#1 614×275 và person#3 43×133 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giảm độ sáng đèn đường hoặc tăng mây để đúng chập tối; thêm xe khác trong khung.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong trong khu dân cư, cây lá kim, đèn đường, độ sáng 70. Đầu xe buýt (phía phải ảnh) chờm lên dải cỏ ven đường. Người đi bộ đi ngang ở phía đuôi xe, gần bánh sau. Mặt đường gần như khô.
- Nhận xét nhãn: bus#1 604×255 (vis 0,98) và person#3 45×129 sát, mask khớp. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm trọn trên làn; thêm mưa và `wetness`.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai chiều rộng, cột đèn lớn, tường gạch và cỏ bên phải; sương mờ ở xa. Người đi bộ đi trước xe buýt gần bánh trước. Mô phỏng chỉ có 1 xe và 1 người nên cảnh rất thưa, xa mức 40 xe, 20 người của kịch bản.
- Nhận xét nhãn: bus#1 544×239 và person#3 38×115 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe và người thực sự sinh ra quanh xe ego (frame này gần như trống).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư nhiều ban công bên phải; xe buýt rất gần (680×302), đuôi xe cắt sát mép trái. Người đi bộ đứng trước bánh sau, che một phần bánh. Mặt đường ướt, phản chiếu đèn.
- Nhận xét nhãn: bus#1 vis 0,98 (phần bị người che đã trừ khỏi mask), person#3 52×146 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa để thấy trọn xe và có chỗ cho xe con phía trước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn pha của một xe khuất sau xe buýt rọi chói lên tường đá bên phải; nhà mái đỏ bên trái. Người đi bộ đi trước xe buýt ở khoảng giữa thân xe. Mặt đường ướt.
- Nhận xét nhãn: car#17 23×29 (vis 0,27) ở mép trái thân xe buýt chỉ còn thấy góc đầu xe: giữ với cờ occluded nếu chấp nhận vật khoảng 20 px, nếu không thì lọc. car#2 80×6 (vis 0,03) nên lọc. bus#1, person#3 sát.
- Cần cải thiện kịch bản: Giữ ca chói đèn pha; sinh thêm frame xe phía sau lộ ra khoảng một nửa.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Phố có tường cao bên phải, cột đèn bên trái; xe thể thao đỏ đậu phía sau bên phải xe buýt. Người đi bộ bước ngang trước nửa sau xe buýt. Đường ướt, phản chiếu nhẹ.
- Nhận xét nhãn: car#14 181×59 (vis 0,97) sát, bị cắt ở mép phải ảnh; bus#1 615×263 và person#3 48×140 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ xe đỗ bên lề; thêm người đi bộ khuất sau xe buýt như kịch bản yêu cầu.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường một bên là tường đá, xe buýt đỗ sát tường; người đi bộ đứng ở đầu xe, kẹt giữa đầu xe buýt và tường, chỗ rất hẹp và ít khả năng xảy ra. Vạch vàng, mặt đường ướt.
- Nhận xét nhãn: bus#1 564×230 và person#3 38×122 sát; người chồng lên đầu xe, mask đúng thứ tự (người ở trước). Không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt người băng ngang ở giữa lòng đường thay vì kẹt giữa xe và tường.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có bụi cây, ghế đá bên phải. Có hai người: người chính (đồ kaki) ở đầu xe buýt và một phụ nữ áo xanh đứng trên vỉa hè bên phải. Đây là một trong hai ảnh có người thứ hai với ngoại hình khác. Mặt đường ướt.
- Nhận xét nhãn: person#3 48×145 và person#7 53×187 đều sát; bus#1 629×271 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số người đi bộ với ngoại hình khác nhau ở các frame khác (lô gần như chỉ dùng một mẫu người).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng, tường gạch bên phải, cây tối phía sau. Người đi bộ đứng ở phía đuôi xe gần bánh sau, trên vạch vàng. Xe buýt gần (656×298). Mặt đường ướt nhẹ, không thấy mưa.
- Nhận xét nhãn: bus#1 và person#3 53×148 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt ra 10–12 m; thêm xe chạy ở làn đối diện.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ, hàng rào gỗ và cây bên phải; người đi bộ đứng giữa hai bánh, gần giữa ảnh. Đèn đường sáng (độ sáng 97), mặt đường có vệt sáng phản chiếu.
- Nhận xét nhãn: bus#1 726×292 (box rộng nhất lô) và person#3 52×163 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Xe buýt chiếm gần 3/4 bề ngang ảnh và che hết phía sau; lùi xa để thấy làn bên kia.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đỏ, dãy nhà gạch đỏ có cửa sổ sáng đèn; người đi bộ đi giữa xe buýt, gần vạch dừng. Ánh sáng gần đúng chập tối.
- Nhận xét nhãn: bus#1 582×237 và person#3 27×126 (box hẹp vì người nhìn nghiêng) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư có đèn đỏ là bối cảnh tốt; thêm xe dừng chờ đèn ở hai bên.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu cạn: dầm bê tông trên đầu, trụ cầu bên phải sát đầu xe buýt, tường gạch đỏ. Có mái che nên vùng này không thể có mưa. Người đi bộ đứng ở đầu xe.
- Nhận xét nhãn: bus#1 594×258 (vis 0,99) và person#3 41×128 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại vị trí dưới cầu khỏi kịch bản mưa, hoặc tách thành kịch bản riêng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, cầu vượt phía sau; xe con tối màu bật đèn pha ở phía sau bên trái xe buýt. Người đi bộ đi ở phía đuôi xe, ngay trước xe con.
- Nhận xét nhãn: car#4 129×77 (vis 0,58) sát phần nhìn thấy, nên bật occluded; car#2 6×2 (vis 0,00) chỉ là vệt 2 px, nên lọc. bus#1, person#3 sát.
- Cần cải thiện kịch bản: Giữ ca xe con bị che một phần; thêm mưa để có đèn pha nhòe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm: trụ bê tông lớn bên trái che đuôi xe buýt (vis 0,86), đèn trần, tường men trắng. Trong hầm không có mưa. Người đi bộ đứng ở đầu xe.
- Nhận xét nhãn: bus#1 552×249 trừ đúng phần trụ che; person#3 44×137 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Như ảnh 08: loại vị trí trong hầm khỏi điều kiện mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Khu công nghiệp, ánh sáng vàng ấm rất sáng (độ sáng 114, cao nhất lô), trông như ban ngày hơn là chập tối; bụi cây và ghế bên trái. Người đi bộ đi trước khoảng giữa xe buýt. Mặt đường bóng nhưng không thấy mưa.
- Nhận xét nhãn: bus#1 683×282 và person#3 49×153 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giảm đèn hoặc ánh sáng môi trường, đổi vị trí để đúng mặt trời −8°.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm hoặc đường hầm nhiều trụ; trụ lớn che giữa thân xe buýt (vis 0,66, thấp nhất lô). Người đi bộ đứng trong bóng trụ, quần áo tối, gần như không thấy bằng mắt.
- Nhận xét nhãn: person#3 53×150 có vis 1,00 vì không bị vật che, nhưng độ tương phản rất thấp: giữ làm ca khó và gắn thêm cờ "khó thấy", vì visibility không phản ánh bóng tối. bus#1 628×274 bao cả hai phần thân xe hai bên trụ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ca che khuất tốt nhưng ở trong hầm (không mưa); tạo ca tương tự ngoài trời với cột cầu hoặc cột điện.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối, đúng không khí "đêm" nhất lô (độ sáng 40): có vạch qua đường, xe buýt dừng ngay trên vạch; người đi bộ tối màu ở giữa; một xe con bật đèn pha lộ ra một phần ở đầu xe buýt (phải). Gần kịch bản S-01 nhất.
- Nhận xét nhãn: car#6 57×36 (vis 0,46) giữ với cờ occluded; car#2 3×3 (vis 0) nên lọc. bus#1 547×248 và person#3 33×117 sát.
- Cần cải thiện kịch bản: Lấy ảnh này làm mẫu chuẩn của lô; thêm mưa rơi và mặt đường ướt hơn.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới mái che kiểu nhà kho khung gỗ, đèn vàng, trụ bên trái; có mái nên không thể có mưa. Một xe ở rất xa bên trái. Người đi bộ đi trước khoảng giữa xe buýt.
- Nhận xét nhãn: car#4 9×4 (vis 1,00) ở xa, nên lọc vì nhỏ hơn 20 px; bus#1 654×279 và person#3 48×146 sát.
- Cần cải thiện kịch bản: Loại vị trí có mái che; nếu giữ thì ghi điều kiện "có mái che" riêng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối (độ sáng 31, tối nhất lô), xe buýt kẹt giữa tường tối bên trái và tường bên phải; tường trái che đuôi xe (vis 0,80). Người đi bộ đứng ở đuôi xe, gần như hòa vào nền tối.
- Nhận xét nhãn: person#3 29×131 có vis 1,00 nhưng gần như không thấy bằng mắt: giữ làm ca khó, gắn cờ độ sáng thấp. bus#1 492×243 đúng phần nhìn thấy.
- Cần cải thiện kịch bản: Ca tối là tốt nhưng nên đặt trên đường thật thay vì khe giữa hai bức tường; bật đèn pha xe ego để người hiện ra một phần.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư; người chính đứng ở đầu xe buýt, một người thứ hai (áo kẻ) đứng trên vỉa hè xa bên phải. Đường ướt, khá sáng (độ sáng 96).
- Nhận xét nhãn: person#3 53×152 và person#29 40×92 sát; bus#1 670×274 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tốt cho đa dạng người; thêm người băng ngang phía sau xe buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu, cột đèn lớn sát đầu xe buýt; người đi bộ đi ở nửa sau xe buýt, bóng người đổ xuống đường. Mặt đường khô hơn, không mưa.
- Nhận xét nhãn: bus#1 598×245 và person#3 40×131 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `wetness` và mưa; tránh đặt xe buýt chạm cột đèn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn pha của xe phía sau rọi chói lên tường đá bên phải; cột đèn bên trái. Người đi bộ đứng trước đầu xe buýt gần bánh trước.
- Nhận xét nhãn: car#2 81×11 (vis 0,09) dưới gầm xe buýt nên lọc; bus#1 539×226 và person#3 38×117 sát.
- Cần cải thiện kịch bản: Giống ảnh 13: thêm frame xe phía sau lộ ra một phần.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Bố cục gần như giống hệt nhau: cả 30 ảnh dùng cùng một xe buýt Fuso Rosa đặt ngang đường, nhìn thẳng vào hông xe, và quá gần (người cao 113–163 px, ước tính cách camera khoảng 5–7 m trong khi yêu cầu 10–12 m), nên xe buýt che gần hết phía sau. Người chính dùng cùng một mẫu (đồ kaki) ở cả 30 ảnh và luôn thấy trọn (visibility 1,00 ở 30/30), chỉ ảnh 16 và 28 có thêm người khác. Vì vậy không có ca "người khuất sau xe buýt" như kịch bản. (2) Thời tiết và ánh sáng không đạt: không ảnh nào thấy hạt hay vệt mưa, chỉ có mặt đường ướt; 5 ảnh nằm ở nơi có mái che nên mưa không có nghĩa (08, 20, 22, 24, 26); độ sáng trung bình dao động 31–114/255, nhiều ảnh sáng như đầu tối, ảnh 23 trông như ban ngày. (3) Mật độ và nhãn: mô phỏng sinh tới 30 xe, 15 người nhưng mỗi ảnh chỉ thấy 0–2 vật ngoài xe buýt và người chính; xe con phía trước gần như luôn bị che hoàn toàn. Có 8 box chỉ là vệt nhỏ hoặc visibility dưới 0,2 cần lọc (05 car#4, 07 car#7, 08 car#2, 13 car#2, 21 car#2, 25 car#2, 26 car#4, 30 car#2). Xe buýt đặt sai chỗ ở 02, 04, 05, 10 (lên lề, cỏ, sát cây hoặc tường). Visibility không phản ánh bóng tối (24, 27 có vis 1,00 nhưng người gần như không thấy).
- Tình huống còn thiếu: Người đi bộ khuất sau xe buýt rồi bước ra (che một phần); trẻ em và nhóm nhiều người; xe máy và xe đạp có người lái (rất phổ biến ở Việt Nam); xe buýt ở góc chéo, đang chạy, hoặc loại xe buýt lớn khác; mưa rơi thấy rõ và giọt nước trên ống kính; ngược sáng đèn pha; xe con phía trước thấy được; giao thông đông đúc.
- Đề xuất kịch bản cho lần chạy sau: Đặt `sun_altitude_angle` khoảng −15°, `precipitation` 80, `precipitation_deposits` 60, `wetness` 80, `fog_density` 20. Đặt xe buýt cách 10–15 m, góc 60–90° so với hướng xe ego, chỉ trên làn đường ngoài trời (lọc hầm và vùng có mái che). Dùng 3–5 mẫu người khác nhau (có trẻ em), vị trí ngẫu nhiên trước hoặc sau xe buýt, khoảng 30–40% frame có người bị che một phần. Thêm xe máy, đặt xe con phía trước lệch làn. Chạy nhiều bản đồ (Town05, Town10HD) và nhiều seed. Tự động lọc box nhỏ hơn 20 px hoặc visibility dưới 0,2, và thêm cờ độ sáng cho vật quá tối.
