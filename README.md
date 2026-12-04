# Piano giấy · starter một ngón

Mục tiêu của bài thực hành là phát C4 đúng một lần khi gõ, giữ nốt và nhả khi ngón rời giấy. Web app chạy trên máy người chơi. Chuỗi mô phỏng, tiếng thử và tờ in dùng được ngay. Phần nhận dạng camera cần thêm SDK và model.

## Mở bài thực hành trên Windows

Giải nén, mở PowerShell trong thư mục có package.json. Dùng Node.js 24 trở lên để kiểm thử và dựng lại source, Python 3 để phục vụ web. Bản site/ đã được dựng sẵn.

```powershell
npm.cmd test
py -m http.server 8000 --bind 127.0.0.1 --directory site
```

Mở `http://localhost:8000` trên laptop. Bấm **Giữ để phát C4**, sau đó **Phát chuỗi mẫu**. Mỗi chuỗi hoàn chỉnh thêm đúng một NoteOn và một NoteOff vào bộ đếm và log. Nút giữ dùng để nghe riêng đường audio. Starter tạo một tiếng thử tổng hợp với cao độ C4. Để nghe piano, chọn file sample C4 của bạn, đã cắt im lặng ở đầu.

## Thêm nhận dạng bàn tay

```powershell
npm.cmd install
npm.cmd run assets
```

Lần cài đầu cần internet. Lệnh assets sao chép SDK và WASM của cùng phiên bản rồi tải Hand Landmarker float16 phiên bản 1 từ kho model chính thức của Google. Trong trường hợp bạn đã có model hợp lệ, chạy `npm.cmd run assets -- C:\Models\hand_landmarker.task`. SHA-256 của bytes đã tải được ghi vào `site/vendor/versions.json` để so giữa các đợt đo. Giữ package-lock.json sau khi cài. Đặt toàn bộ `site/` lên HTTPS mà iPhone truy cập được. Ngay sau khi cài, mọi yêu cầu phục vụ suy luận đi tới chính máy chủ chứa trang. Không gửi frame lên máy chủ. Bản này không có service worker để mở lại website lần đầu khi mất mạng.

Một cách dùng trên Windows là mở Vercel, tạo một static project của riêng bạn và triển khai **nội dung** site/ làm thư mục gốc, gồm cả vendor/ sau khi chạy assets. Kiểm tra Network để thấy `.wasm` và `.task` trả HTTP 200. Một lựa chọn khi ở cùng Wi-Fi là dùng HTTPS cục bộ với chứng thư mà iPhone tin cậy. HTTP ở IP LAN và localhost của laptop không mở được camera của iPhone theo cách trên. Bản app không cần tài khoản người chơi.

## Chạy bằng camera

1. Mở tờ in từ liên kết trên trang, in ngang khổ A4 ở 100%. Dùng thước kiểm tra khung rộng 140 mm và cao 80 mm. Cố định tờ và giá đỡ. Đặt góc thử đầu 45–60 độ so với mặt bàn.
2. Mở camera, so với ảnh 0.5× và 1× cùng tỷ lệ khung hình của app Camera hệ thống. Sau khi đã cấp quyền, chọn lại camera theo danh sách rồi bấm **Mở camera đã chọn**. Ghi **chưa xác nhận 0.5×** nếu không phân biệt được. Bản starter hiển thị dải zoom nếu trình duyệt công bố. Kết luận FOV dựa trên cảnh thực.
3. Chọn bốn góc của **khung phím**, theo chiều kim đồng hồ bắt đầu ở trên trái của đàn. Kiểm tra tại các điểm rời góc. Khi thay input hoặc xoay đổi kích thước video, hiệu chỉnh lại. Nếu dịch tờ hoặc giá, bấm **Chọn lại góc**. Starter tính homography trực tiếp trên ảnh camera. Khi rìa lệch nhiều, bài tập kế tiếp là khử méo trước khi khớp H.
4. Bật landmark, đưa **một bàn tay** vào ảnh. Bấm lấy mẫu ngón nâng, giữ tư thế cho tới khi xong. Đặt đầu ngón trỏ trên C4, giữ và lấy nhóm mẫu còn lại. Nâng ngón tới khi hệ thống sẵn sàng, rồi gõ. Chấm đầu ngón đổi màu khi giữ phím. Hai nhóm 12 frame chỉ là hiệu chỉnh nhanh cho starter, có thể thay bằng nhiều lần gõ như trong bài.
5. Thử một lần gõ, giữ hai giây, lần suýt chạm và rút tay khỏi ảnh. Âm thử có đuôi khoảng 1,2 giây. Quan sát cặp sự kiện trong log để đánh giá giữ/nhả lâu hơn đuôi sample. Tải log trước khi đóng trang.

## Đọc mã nguồn

| File | Bài học |
| --- | --- |
| src/camera.ts | Yêu cầu stream, lọc frame trùng và dừng mọi track |
| src/tracker.ts | Nạp Hand Landmarker ở chế độ VIDEO và dùng model cùng origin |
| src/geometry.ts | Ánh xạ 4 điểm sang mm, nhận phím trắng/đen, từ chối biên mơ hồ |
| src/press.ts | Quy chiếu ngón theo lòng bàn tay, EMA nhân quả, hysteresis, watchdog |
| src/audio.ts | Buffer C4 tái dùng, source riêng cho từng lần phát, fade khi nhả |
| src/main.ts | Ghép các module, vòng đời camera, hiệu chỉnh, bộ đếm và log |
| test/core.test.mjs | Các tình huống đã biết kết quả, chạy lại sau mỗi thay đổi |

Sửa src/ hoặc public/ rồi chạy `npm.cmd run build` và nạp lại trang. Lệnh build dùng tính năng xóa type của Node 24, không chạy type-check. site/vendor/ vẫn được giữ giữa các lần build.

## Cách đọc log

`frame.media_ms` theo thời gian của media. `infer_begin_ms`, `infer_end_ms`, `wall_ms` dùng performance.now() của trang. `event` có trường `clock` cho biết đồng hồ nguồn. Chỉ trừ timestamp cùng gốc, hoặc đồng bộ chúng trước. Frame log có tip, vector r, phím dự đoán, q thô, q lọc và trạng thái. Một session tối đa ghi trong bộ nhớ chung 45.000 dòng cho lượt mở trang, sau đó tăng droppedLogs. Sau khi xuất, tải lại trang cho phiên dài tiếp theo. Log nút mô phỏng có source=trace. Dùng source=camera để chấm thao tác thật và source=lost để tìm nốt nhả do mất dấu. Cần video đối chứng hoặc mic để đo cú chạm vật lý và tiếng ra loa.

## Bài tập nối tiếp

Để chấm onset, chuẩn bị hai CSV có tiêu đề `t_ms,note`, mỗi dòng là một lần nhấn, gồm cả nốt thừa. Căn thời gian của hai file vào cùng mốc bằng tín hiệu đồng bộ trước. Chạy `py tools/score.py nhan-that.csv du-doan.csv --window-ms 50`. Script ghép một–một theo đúng cao độ, tối đa hóa số cặp rồi tối thiểu hóa tổng sai lệch tuyệt đối. Kết quả là precision, recall, F1 và sai số thời gian của các cặp ghép. Tính độ trễ vật lý ra loa bằng bản ghi âm riêng.

1. Thay cặp tham số 0.75/0.35 và đo precision, recall trên cùng clip có cả động tác suýt chạm.
2. Đo sai số tại mép ảnh trước và sau phép khử méo, dùng điểm kiểm tra độc lập.
3. Bỏ điều kiện một nốt trong main.ts khi mapping đủ chính xác. Sau đó mới thêm hiệu chỉnh từng ngón, ID ổn định cho hai tay và bảng người giữ từng phím.
4. Đưa suy luận sang worker khi backend trên điện thoại cho phép. Chỉ giữ một frame mới nhất đang chờ, giải phóng bitmap cũ. Phân biệt số frame có kết quả với số lần giao diện vẽ.
