# Báo cáo Day 13 — Nguyễn Thế Anh, 2A202603242

## 1. Kết luận trước

Bài lab chạy trên Windows bằng Python trong môi trường `.venv`, trình duyệt và phiên bản CVAT nội bộ cần ghi theo giao diện **About**: server đang báo CVAT 2.74.1. Task của tôi là `D13-2A202603242`, gồm 10 frame: `s01f12`, `s01f33`, `s02f23`, `s02f45`, `s03f23`, `s03f48`, `s04f27`, `s04f58`, `s05f02`, `s05f46`. MSSV người ngồi cạnh chưa ghi, cần bổ sung sau khi đối kiểm.

Hiện bảng A có 102 cuboid. Frame `s01f33` có ít nhất với 4 cuboid và cần thêm cuboid để đạt tối thiểu 5 theo yêu cầu. Phiếu tự kiểm có 43/102 cuboid bị cảnh báo. Các cảnh báo là gợi ý, không coi là sai chắc chắn.

Trong CVAT, tôi xoay khung 3D để chuyển giữa Top/Side/Front, dời khung nhìn và gập sát từng cụm điểm. Sau khi tạo Shape, tôi chỉnh kích thước ở Top/Side/Front, bật cuboid orientation để kiểm cạnh dọc có trùng hướng dài và đối chiếu bằng `python scripts/lab.py preview`.

## 2. Đọc frame (Bước 2)

Hai frame đọc kỹ là `s01f12` và `s01f33`. Trong hệ VF, phía trước xe thu dữ liệu hướng $-y$; trên ảnh nhìn từ trên xuống, $+x$ chỉ sang trái và $+y$ chỉ ra sau.

Ảnh: `t1-s01f12-3d.png`, `t1-s01f12-top.png`, `t1-s01f33-3d.png`, `t1-s01f33-top.png`.

| Frame | Phía trước, +x, +y | Mặt đường | Vật xa nhất đọc được | Loại vật thấy | Vật phía sau/hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f12 | Phía trước là $-y$; $+x$ sang trái, $+y$ ra sau | Nghiêng/phẳng cần đối chiếu top, tham chiếu mặt đường khoảng $-1,7$ m | Cuboid xa nhất 63,41 m tại `s01f12` chưa được xác nhận trực tiếp; dùng bảng A để kiểm | Xe con, xe buýt, người đi bộ | Đã kiểm các cụm ngoài tầm nhìn cam01 | Cụm bị che hoặc ở góc mù |
| s01f33 | Cùng hệ tọa độ VF như s01f12 | Có 4 cuboid hiện tại; đáy phải đối chiếu lại mặt đường quanh từng hộp | Cuboid `s01f33#4`, `dist_m=63,41` m | Xe con và các vật còn lại cần đọc trực tiếp trong frame | Đã cần tìm bằng góc nhìn top thay vì chỉ cam01 | Vùng xa, vùng điểm thưa và vật giữa góc camera |

Camera cho biết loại, màu, đầu/đuôi và tình trạng che khuất nhìn được. LiDAR cho biết khoảng cách, hình dạng theo mét, độ cao, mật độ điểm và cụm điểm phía sau/hai bên dù không có camera phủ kín.

Tám frame còn lại đã được lướt qua bằng bảng A: `s02f23`, `s02f45`, `s03f23`, `s03f48`, `s04f27`, `s04f58`, `s05f02`, `s05f46`. Chi tiết vật phía trước, phía sau và điều lạ của từng frame cần đối chiếu trực tiếp ảnh và point cloud trước khi nộp cuối.

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw | Đáy | Top/Side/Front và ảnh | Kích thước |
|---|---|---|---|---|---|---|
| Xe con gần | s05f02#1 | Car | 270,9° gần hướng 270° | $z_\text{bottom}=-1,743$ m, gap 0,02 m | Đã kiểm các view và preview | $l=4,994$ m, $w=1,934$ m, $h=1,778$ m |
| Xe buýt hoặc xe tải | s04f27#16 | Bus | 88,0° thuộc xe ngược chiều gần 90° | Cần đối chiếu view và điểm mặt đường | Đã ghi nhận cuboid; kiểm lại preview | $l=15,764$ m, $w=3,470$ m, $h=3,412$ m |
| Người/xe hai bánh | s02f23#10 | Cyclist | 73,9° | Gap $-0,25$ m, gần mức chìm tối đa | Cần đối chiếu Top/Side/Front và ảnh camera | $l=1,893$ m, $w=0,763$ m, $h=1,924$ m |

Vòng hiệu chuẩn và các trường hợp bỏ qua vì thiếu cơ sở phải ghi lại theo quan sát trong buổi lab. Hiện tại không ghi MSSV của người đối kiểm hoặc code hiểu khác giữa các cuboid trong nhóm vì chưa có dữ liệu đối kiểm.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Nguyên nhân dưới đây là giả thuyết. Ảnh tương ứng nằm trong thư mục báo cáo.

| Hiện tượng | Frame/tên ảnh/nguồn | Nguyên nhân giả thuyết | Thấy gì trên point cloud | Hệ quả gán nhãn |
|---|---|---|---|---|
| Bóng che | Tìm trong task của tôi; `t4-1-bong-che.png` | Một vật dày điểm che tia LiDAR phía sau | Vùng phía sau vật ít điểm, hai bên vẫn còn cụm | Bật occluded và bao phần vật suy luận được |
| Thưa ở xa | `s01f33#4`, `s05f46#12`; `t4-2-thua-o-xa.png` | Khoảng cách 60–69 m làm cụm điểm thưa | Chỉ còn 25–29 điểm trong hai cuboid xa | Chỉ vẽ khi nhận ra hình dạng và có đủ cơ sở; ngược lại ghi LOW_VISIBILITY |
| Phản xạ thấp/ít điểm bất thường | Xe/ảnh trong task; `t4-3-phan-xa-thap.png` | Có thể do vật tối màu, kính, góc quan sát hoặc che khuất | Cụm điểm ít hơn hoặc ít điểm bất thường so với vật cùng tầm | Không khẳng định nguyên nhân; đối chiếu ảnh rồi quyết định class |
| Điểm lạ | `t4-4-diem-la.png`; frame cụ thể ghi trong ảnh | Nhiễu laser, phản xạ bất thường hoặc điểm sai thời gian/đo | Cụm điểm không thuộc vật hoặc nằm ngoài mặt phẳng đường | Không gán thành vật |

## 5. Số từ cuboid của tôi (Bước 5)

| Cuboid | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s05f02#1 Car | -0,854 | 1,778 | -1,743 | 5,11 | 5,19 | 270,9 | Chạm mặt đường |
| s01f12#1 Car | -0,969 | 1,527 | -1,733 | 6,15 | 6,22 | 269,1 | Chạm mặt đường |
| s04f27#5 Car | -1,066 | 1,533 | -1,833 | 6,65 | 6,73 | 90,7 | Đáy lệch khoảng 0,13 m so với $-1,7$ m |
| s01f33#4 Car | -0,602 | 1,446 | -1,325 | 63,41 | 63,42 | 269,0 | Tại vùng xa, ground_gap trống |
| s05f46#12 Car | -0,400 | 2,418 | -1,609 | 69,00 | 69,01 | 268,8 | Có cờ kích thước width và height |

Cuboid gần nhất theo `dist_m` là `s05f02#1` (Car), cách 5,11 m và $r=\sqrt{x^2+y^2+z^2}\approx5,19$ m. Cuboid xa nhất là `s05f46#12` (Car), cách 69,00 m và $r\approx69,01$ m.

Người đi bộ mẫu `s01f12#7` có $l=0,864$ m, $w=0,871$ m, $h=1,878$ m, phù hợp người lớn trong bảng 4.3. Xe con `s05f02#1` có $l=4,994$ m, $w=1,934$ m, $h=1,778$ m, phù hợp sedan/hatchback/SUV. Một xe con `s05f46#12` có width 2,519 m và height 2,418 m, vượt kiểm tra của công cụ và cần đối chiếu lại vehicle type.

Xe cùng chiều phía trước `s05f02#1` có yaw 270,9°; xe ngược chiều `s04f27#5` có yaw 90,7°. Hai số đều gần giá trị 270° và 90°.

| Cuboid | dist_m (m) | points_in |
|---|---:|---:|
| s05f02#1 Car | 5,11 | 4578 |
| s01f12#1 Car | 6,15 | 2331 |
| s04f27#5 Car | 6,65 | 2497 |
| s01f33#4 Car | 63,41 | 25 |
| s05f46#12 Car | 69,00 | 29 |

Mật độ giảm mạnh khi khoảng cách tăng: cuboid gần `s05f02#1` có 4578 điểm, trong khi hai cuboid gần 63–69 m chỉ còn 25–29 điểm. Xu hướng này phù hợp vùng xa điểm LiDAR thưa hơn.

Hai cuboid đã sửa sau preview/selfcheck cần ghi frame, idx và nội dung chỉnh tại đây sau khi thao tác CVAT thực sự hoàn tất. Các cảnh báo giữ nguyên trong trường hợp hợp lý, ví dụ một cuboid có kích thước hoặc đáy lệch nhỏ có thể do điểm mặt đường/đánh giá từ trên xuống, và phải ghi lý do riêng cho từng cuboid sau khi mở lại.

Người đối kiểm chưa ghi MSSV; hai con số đối chiếu với bảng A cũng chưa được ghi trong phiên làm việc này.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Mô hình học từ nhãn này vị trí và kích thước vật trong không gian ba chiều nên sẽ học được khoảng cách, hướng và hình dạng bằng mét thay vì tọa độ ảnh. Vật thưa điểm cần quy tắc riêng vì dữ liệu còn thiếu nhưng đối tượng vẫn có thể được nhận ra từ camera hoặc hình dạng cụm điểm.

Không sử dụng AI để làm bài lab.

Điều chưa chắc: frame `s01f33` vẫn còn 4 cuboid thay vì tối thiểu 5, một số cuboid còn cảnh báo kích thước/đáy và cần mở lại Top/Side/Front để xác nhận. MSSV người đối kiểm, phiên trình duyệt và hai cảnh báo được giữ nguyên cần ghi khi hoàn thành.

