# Hướng dẫn build và chạy game trên Android

## 1. Cài công cụ (làm một lần)

1. Mở **Unity Hub > Installs**, bấm biểu tượng bánh răng của bản Unity 2022.3, chọn **Add modules**.
2. Tick **Android Build Support** cùng hai mục con **Android SDK & NDK Tools** và **OpenJDK**, rồi cài.

## 2. Chuẩn bị điện thoại

1. Vào **Cài đặt > Giới thiệu điện thoại**, bấm 7 lần vào **Số bản dựng (Build number)** để bật chế độ nhà phát triển.
2. Vào **Cài đặt > Tùy chọn nhà phát triển**, bật **USB debugging**.
3. Cắm cáp USB (loại có truyền dữ liệu) vào máy tính. Khi điện thoại hỏi "Cho phép gỡ lỗi USB", bấm **Cho phép**.

## 3. Chuẩn bị project

1. Mở scene mới (Basic), chạy menu dựng màn:
   - **Ctvn > Map > Generate Hanoi 1946 Level**, hoặc
   - **Ctvn > Map > Generate Dong Khe Level**.
2. Nếu scene dựng từ trước, chọn **Ctvn > Mobile > Add Touch Controls To Player**. Menu dựng màn mới đã tự thêm điều khiển cảm ứng.
3. Chọn **Ctvn > Mobile > Configure Android Build Settings**. Menu này đặt:
   - chạy màn hình ngang,
   - IL2CPP và ARM64,
   - minSdk 24,
   - package `com.ctvn.fps`,
   - thêm hai shader `PosterToon`, `InkOutline` vào **Always Included Shaders**.
4. Lưu scene (Ctrl+S) vào `Assets/_Project/Scenes`, ví dụ `Hanoi1946.unity`.

## 4. Build và chạy

1. Vào **File > Build Settings**, bấm **Add Open Scenes** để thêm scene hiện tại.
2. Chọn **Android** ở cột Platform, bấm **Switch Platform** (lần đầu mất vài phút).
3. Ở **Run Device**, chọn điện thoại của bạn (bấm Refresh nếu chưa thấy).
4. Bấm **Build And Run**, đặt tên file `.apk`. Unity build rồi tự cài và mở game trên điện thoại.

Lần build đầu mất vài phút đến hơn chục phút vì dùng IL2CPP.

## Điều khiển trên điện thoại

- Chạm nửa trái màn hình để dùng joystick thả nổi. Đẩy hết cỡ về phía trước thì chạy.
- Vuốt phần còn lại để nhìn.
- Nút bên phải: **BẮN**, **NGẮM** (bấm để bật hoặc tắt), **NẠP**, **NHẢY**.
- Các nút **1 đến 6** ở góc trái trên đổi vũ khí: súng trường, bộc phá, gươm, đao, súng hỏa mai, bom ba càng.
- Khi hy sinh, chạm màn hình để hồi sinh.

Độ nhạy vuốt chỉnh bằng `TouchInput.LookScale` trong `Assets/_Project/Scripts/Player/TouchInput.cs`.

## Lưu ý về hiệu năng

- Màn Hà Nội có khoảng 1.400 vật thể và màn Đông Khê có 650 cây, nên khung hình trên máy tầm trung có thể thấp.
- NavMesh dựng lúc vào game, nên có vài giây đứng hình khi vào màn. Chưa bake sẵn.
- Giao diện vẽ bằng `OnGUI` và có lớp giấy phủ màn hình, cả hai tốn hiệu năng trên mobile.
- Menu **Ctvn > Enemies** (thử xe thiết giáp, không kích) chỉ dùng được trong editor.

## Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| Không thấy điện thoại trong Run Device | Thử cáp hoặc cổng USB khác, chọn chế độ "Truyền tệp" khi cắm cáp, cài driver USB của hãng điện thoại. |
| Lỗi thiếu SDK, NDK hoặc JDK | Vào **Edit > Preferences > External Tools**, tick các ô dùng bản đi kèm Unity. |
| Vật thể bị hồng hoặc trắng | Shader chưa vào bản build. Chạy lại **Configure Android Build Settings** rồi build lại. |
| Điều khiển cảm ứng không hiện | Kiểm tra người chơi có component `TouchControls`, hoặc chạy **Add Touch Controls To Player**. |
| Lỗi biên dịch trong Console | Gửi nội dung lỗi để được sửa. |

## Xem thử bố cục cảm ứng trong editor

Dùng **Device Simulator** (cửa sổ Game, đổi sang Simulator), rồi chọn **Ctvn > Mobile > Toggle Touch Preview In Editor**. Khi bật, phím và chuột không điều khiển được, cần thiết bị thật hoặc simulator có cảm ứng.
