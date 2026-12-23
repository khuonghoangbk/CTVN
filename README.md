# CTVN: FPS về chiến tranh chống ngoại xâm của Việt Nam

Game FPS góc nhìn thứ nhất trên PC, làm bằng Unity, phong cách đồ họa tranh cổ động.

## Yêu cầu

- Unity Hub và Unity 2022.3 LTS (đã ghi trong `ProjectSettings/ProjectVersion.txt`).
- Cài kèm module Windows Build Support.

## Mở dự án

1. Mở Unity Hub, chọn **Add > Add project from disk**, trỏ tới thư mục `ctvn-unity`.
2. Mở bằng Unity 2022.3 LTS. Lần đầu Unity sẽ tải package (URP, Input System, Cinemachine, Timeline) và tạo thư mục `Library`.
3. Nếu Unity báo lệch phiên bản, chọn phiên bản 2022.3 bạn đang cài.
4. Chuyển project sang URP: **Assets > Create > Rendering > URP Asset (with Universal Renderer)**, sau đó gán vào **Project Settings > Graphics** và **Quality**.
5. Tạo palette: **Assets > Create > Ctvn > Poster Palette** trong `Assets/_Project/Art/Materials`.

## Chơi thử

1. Tạo scene mới (Basic), rồi chọn menu **Ctvn > Player > Create Test Arena + Player**.
2. Bấm Play. Điều khiển: WASD đi, Shift chạy, Space nhảy, chuột trái chém, bổ hoặc bắn, chuột phải ngắm (súng), R nạp mồi, 1/2/3 hoặc lăn chuột đổi vũ khí, Esc nhả chuột (bấm chuột để quay lại).
3. Bãi thử có sẵn bộ sinh địch theo đợt. Địch đuổi và bắn bạn, máu hiện ở thanh đỏ dưới màn hình. Khi hy sinh, bấm Enter để hồi sinh.
4. Code đọc cả Input System mới lẫn Input Manager cũ nên không cần đổi Active Input Handling.

## Phong cách tranh cổ động (toon + viền mực)

- `Art/Shaders/PosterToon.shader`: toon shader chia bậc sáng tối, bóng tông ấm. Chạy cả URP lẫn Built-in, tự lấy hướng sáng từ `PosterStyleController`.
- `Art/Shaders/InkOutline.shader` và `Scripts/Style/InkOutline.cs`: viền mực dày 2 pixel cho nhân vật, vũ khí, đồn và cây.
- `Scripts/Style/PosterStyleController.cs`: phủ lớp giấy (viền tối ố vàng, hạt nhám) lên màn hình. Menu **Ctvn > Style > Add Poster Style** thêm nó vào scene (các menu tạo người chơi và màn Đông Khê tự thêm).
- Chỉnh độ dày viền: mở shader `InkOutline` và đổi `_Width`, hoặc đổi giá trị mặc định trong file shader. Chỉnh số bậc sáng tối trong `PosterToon` (`_Steps`).
- Khi build game, thêm hai shader này vào **Project Settings > Graphics > Always Included Shaders** để `Shader.Find` tìm thấy.

## Android (điều khiển cảm ứng)

Hướng dẫn cài công cụ, build, điều khiển cảm ứng và xử lý lỗi nằm trong [BUILD_ANDROID.md](BUILD_ANDROID.md).

## Màn Hà Nội 1946 (prototype phố cổ)

1. Tạo scene Basic mới, chọn menu **Ctvn > Map > Generate Hanoi 1946 Level**. Menu dựng ngã tư phố cổ với khoảng 90 nhà ống, hai chiến lũy, cây bàng, cầu Long Biên rút gọn ở phía bắc, và người chơi ở giữa phố chính quay mặt về phía nam.
2. Bấm Play. Nhiệm vụ: sau hiệu lệnh 20 giờ, giữ ngã tư qua 3 đợt tấn công của quân Pháp (từ phía nam, rồi thêm đông và tây), sau đó rút về phía bắc tới cầu Long Biên.
   - Đợt 2 có 1 xe thiết giáp tiến lên từ phía nam. Đạn và gươm đao chỉ gây 10% sát thương lên xe, phải dùng bộc phá (phím 2) hoặc bom ba càng (phím 6).
   - Đợt 3 có thêm xe thiết giáp và máy bay ném bom, thả một loạt 6 bom quanh chỗ bạn đứng, 20 giây một lần. Chạy khỏi chỗ cũ hoặc nấp sau nhà để giảm sát thương.
   - Thử nhanh khi đang Play: **Ctvn > Enemies > Spawn Armored Vehicle** hoặc **Launch Air Raid**.
3. Chạy lại menu sẽ xóa và dựng lại màn (cũng xóa màn Đông Khê và bãi thử nếu có trong scene).

## Màn Đông Khê (Chiến dịch Biên giới thu đông 1950)

1. Tạo scene Basic mới, chọn menu **Ctvn > Map > Generate Dong Khe Level**. Menu dựng địa hình núi đá vôi, đường số 4, đồn trên đồi, rừng low-poly, lính địch canh đồn, người chơi ở đầu đường phía nam.
2. Bấm Play. Lần đầu NavMesh dựng mất vài giây. Nhiệm vụ: đánh chiếm đồn, chặn quân tăng viện trên đường, rồi kéo cờ chiến thắng.
3. Vũ khí: 1 súng trường, 2 bộc phá (ném, 3 quả), 3 gươm, 4 đao, 5 súng hỏa mai, 6 bom ba càng (ném, 2 quả, bám vào bề mặt hoặc kẻ địch rồi nổ sau 3 giây).

Chạy lại menu sẽ xóa và dựng lại màn (asset địa hình ở `Assets/_Project/Scenes/DongKhe_Terrain.asset`).

## Cấu trúc

```
Assets/_Project/
  Art/        Posters (tham khảo), Models, Materials, Shaders
  Audio/
  Prefabs/
  Scenes/
  Scripts/    Style, Player, Weapons, AI, UI
  Docs/       ART_STYLE.md
```

Xem `Assets/_Project/Docs/ART_STYLE.md` để biết quy tắc đồ họa.
