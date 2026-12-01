# Ảnh giao thông Việt Nam sinh bằng AI

Dùng công cụ ImageGen tích hợp trong Codex. Công cụ không trả về mã phiên bản model hoặc seed. Trong 30 yêu cầu tạo ảnh, công cụ trả về 26 ảnh. Giữ 25 ảnh (5 ảnh mỗi nhóm), loại 1 ảnh G1 sau khi xem. Bốn yêu cầu đầu của các biến thể G1 bị dịch vụ từ chối ở bước xuất ảnh. Các lần tạo lại đặt cảnh ở điểm đón học sinh, sân trường hoặc lối đi bộ. Ảnh nộp được thu về chiều rộng 800 px, giữ tỷ lệ gốc, rồi mới gán nhãn.

## Prompt của từng ảnh

| Ảnh | Prompt đã gửi |
|---|---|
| `g1_01.png` | Realistic landscape dashcam photograph from a parked vehicle at a Vietnamese school pickup area. A parked school shuttle bus seen from directly behind fills the left half of the view, solid rear panel, both tail lights and rear bumper clearly visible. On the far sidewalk behind the right rear corner of the shuttle a schoolchild accompanied by an adult walks sideways into view. The rear silhouette of the bus occludes the child's left shoulder and half the torso; the visible shoe touches the sidewalk beyond the bumper. Quiet pedestrian-only walkway, no moving traffic. Overcast daylight, Vietnamese school frontage, documentary framing, one photograph, no captions. |
| `g1_02.png` | At a Vietnamese bus stop on a pedestrianized school plaza, a schoolchild and parent walking on the wide sidewalk come into view from behind a stationary shuttle bus. View from a parked vehicle; warm morning. |
| `g1_03.png` | Parked driver's windshield viewpoint onto a car-free Vietnamese school courtyard. A family emerges around the far end of a parked yellow school bus on a marked walkway. Cloudy daylight. |
| `g1_04.png` | Dashcam photograph from a stationary car outside a Vietnamese bus depot. On a fenced pedestrian sidewalk, a child with a parent is partially occluded by a parked cream minibus. Landscape, side view. |
| `g1_05.png` | From a parked vehicle facing a Vietnamese pedestrian plaza, a child in a school uniform appears beside the front corner of a stationary blue bus, with a teacher on the sidewalk. Realistic wide photo. |
| `g2_01.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Rainy night, pedestrian crossing in Vietnam. Hanoi amber streetlight, umbrella on left. |
| `g2_02.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Rainy night, pedestrian crossing in Vietnam. night market side street, pedestrian lit by headlights. |
| `g2_03.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Rainy night, pedestrian crossing in Vietnam. heavy rain, zebra crossing, grey raincoat. |
| `g2_04.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Rainy night, pedestrian crossing in Vietnam. puddles reflect a red signal, pedestrian in profile. |
| `g2_05.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Rainy night, pedestrian crossing in Vietnam. blue hour downpour, one pedestrian with yellow poncho. |
| `g3_01.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Narrow Vietnamese alley in daylight, pedestrians and parked cars. white sedan left, two residents on right. |
| `g3_02.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Narrow Vietnamese alley in daylight, pedestrians and parked cars. van right, shopper carrying vegetables. |
| `g3_03.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Narrow Vietnamese alley in daylight, pedestrians and parked cars. two parked hatchbacks, walkers at alley entrance. |
| `g3_04.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Narrow Vietnamese alley in daylight, pedestrians and parked cars. one pedestrian partly behind parked taxi. |
| `g3_05.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Narrow Vietnamese alley in daylight, pedestrians and parked cars. afternoon shadows, residents walking beside parked SUV. |
| `g4_01.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Vietnamese road with pedestrians and motor vehicles in fog or backlight. dense morning fog, minibus ahead. |
| `g4_02.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Vietnamese road with pedestrians and motor vehicles in fog or backlight. low sun glare, sedan and silhouetted walker. |
| `g4_03.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Vietnamese road with pedestrians and motor vehicles in fog or backlight. misty highland village, van and person at roadside. |
| `g4_04.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Vietnamese road with pedestrians and motor vehicles in fog or backlight. bus stop in bright backlight, people near bus. |
| `g4_05.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Vietnamese road with pedestrians and motor vehicles in fog or backlight. foggy provincial road, headlights and one crossing adult. |
| `g5_01.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Busy Vietnamese rush hour street with traffic and pedestrians. Hanoi junction, commuters on scooters beside bus. |
| `g5_02.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Busy Vietnamese rush hour street with traffic and pedestrians. Saigon avenue, buses and cars waiting at light. |
| `g5_03.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Busy Vietnamese rush hour street with traffic and pedestrians. workers crossing at evening shift change among traffic. |
| `g5_04.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Busy Vietnamese rush hour street with traffic and pedestrians. school pickup congestion, adults beside parked cars. |
| `g5_05.png` | One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Busy Vietnamese rush hour street with traffic and pedestrians. city bus stop at rush hour, riders filtering past taxis. |

Prompt của ảnh G1 đã sinh nhưng loại sau QC: `One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Child emerging around a parked bus in a Vietnamese residential street. bus on left, only upper body visible.`.

<details><summary>Bốn prompt G1 không trả về ảnh</summary>

- One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Child emerging around a parked bus in a Vietnamese residential street. bus on right, child halfway out.
- One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Child emerging around a parked bus in a Vietnamese residential street. child in blue just clear of the rear corner.
- One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Child emerging around a parked bus in a Vietnamese residential street. parked minibus, child stepping out with backpack.
- One realistic landscape dashcam photograph, Vietnam, forward view from driver's windshield, natural proportions, documentary road dataset, no labels or graphic overlays. Child emerging around a parked bus in a Vietnamese residential street. child partly hidden by the front edge, overcast afternoon.

</details>

## Nhận xét sau khi xem ảnh

- **G1 – mức che và vị trí.** Ở [g1_01](../ai_images/g1_01.png), mép phải của đuôi xe cắt qua đầu và thân của trẻ, còn bàn chân lộ trên vỉa hè. Ảnh ban đầu bị loại vì trẻ trông như ló ra từ cửa lên xuống. Ở `g1_04`, trẻ đã lộ gần hết phía sau người lớn gần đuôi xe. Hai ảnh dùng để đối chiếu mức che, nhưng một khung hình không đủ chứng minh hướng chuyển động.
- **G2 – dấu hiệu mưa.** Ở `g2_03`, có vệt mưa dưới đèn, áo mưa và phản chiếu trên vạch sang đường. Mưa và ánh đèn làm các vật thể xa khó phân biệt. Trong `g2_04`, màu đỏ phản chiếu rõ nhưng vùng sáng quanh đèn làm mất chi tiết.
- **G3 – che khuất trong ngõ.** Ở `g3_04`, người phía sau taxi trắng chỉ lộ đầu và vai. Các xe đỗ nối đuôi làm khuất một phần thân xe phía xa. Kính xe phản chiếu cây, dễ nhầm với người ngồi bên trong.
- **G4 – tầm nhìn.** Sương trong `g4_01` làm đường viền xe phía trước nhạt đi. Ngược sáng trong `g4_04` biến người chờ xe thành những hình tối đứng sát nhau. Cần nhìn đường viền từng người khi đặt box.
- **G5 – mật độ cao.** Ở `g5_05`, người chờ xe, người lái xe máy, taxi và xe buýt chồng lấp. Biển số và chữ nhỏ ở khoảng cách xa khó đọc; tên địa điểm hay đồng hồ vẽ trong ảnh AI không xác thực được vị trí hay thời điểm chụp.

## Nhãn và đối chiếu với CARLA

Dùng YOLO11l để gợi ý box, rà overlay từng ảnh, bỏ box trùng và các box nhận nhầm nắp ca-pô của xe gắn camera, rồi xuất CVAT 1.1 bằng công cụ của repo. Nhãn người lái xe hai bánh chỉ bao người. Box người ở sau taxi trong `g3_04` và trẻ sau đuôi xe trong `g1_01` được đánh dấu che khuất. Khi nhiều người đứng sát nhau hoặc quá xa, ranh giới của box vẫn có yếu tố phán đoán.

Ảnh CARLA `0043cbf5` có xe buýt ngang đường và người lộ toàn thân (visibility 1,00). Trong `g1_01`, phần nhìn thấy của trẻ nằm sát mép đuôi xe đưa đón học sinh; cổng trường, biển tiếng Việt và vỉa hè xác lập bối cảnh. Ảnh này bổ sung đúng giai đoạn người mới ló ra mà 30 khung CARLA còn thiếu. Một ảnh tĩnh chỉ cho biết quan hệ che khuất, không xác định được vận tốc hay hướng đi. CARLA cho phép đối chiếu box với pixel của từng instance và đo tỷ lệ nhìn thấy; ảnh AI chỉ có box và cờ che khuất do người gán suy ra từ RGB.

### Giới hạn của ảnh sinh

Trong [ảnh bến xe](../ai_images/g1_04.png), dòng chữ dưới chân ảnh mô phỏng thiết bị, thời gian và tọa độ, dù prompt chỉ yêu cầu góc nhìn từ xe đỗ. Đây là chi tiết do model tự thêm. Không dùng các ký tự, biển số hoặc thời gian do model vẽ làm metadata. Khi rà G1, ưu tiên nhìn đường biên vật che, điểm đặt chân và phần thân thực sự lộ ra. Cách này giúp phát hiện ảnh có đủ trẻ và xe buýt nhưng sai quan hệ không gian mà prompt yêu cầu.

### Phân bố nhãn trong bộ ảnh nộp

| Nhóm | Ảnh | person | car | bus | Box bị che |
|---|---:|---:|---:|---:|---:|
| G1 | 5 | 13 | 0 | 8 | 12 |
| G2 | 5 | 18 | 5 | 0 | 8 |
| G3 | 5 | 13 | 15 | 0 | 13 |
| G4 | 5 | 22 | 4 | 2 | 6 |
| G5 | 5 | 78 | 11 | 7 | 67 |
| **Tổng** | 25 | 144 | 35 | 17 | 106 |
