<div align="center">

# CS:GO Legacy Skin Changer

[English](README.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)

**Mang trọn bộ skin Valorant 3D (âm thanh, kill banner, finisher) cùng Skin Changer CS:GO, 82 Charm 3D CS2 và âm thanh dao / bom CS2 vào CS:GO legacy 1.38.8.1.**

![Platform](https://img.shields.io/badge/platform-Windows%20x86-0078D6?logo=windows)
![Game](https://img.shields.io/badge/CS%3AGO-1.38.8.1%20(legacy)-F7A31C)
![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)

</div>

> [!WARNING]
> Dự án chỉ dành cho **CS:GO legacy offline / máy chủ riêng có `-insecure`**. Tuyệt đối không sử dụng trên server có VAC. Bạn tự chịu trách nhiệm khi sử dụng.

---

## Các phiên bản phát hành

| Phiên bản | Nội dung |
| --- | --- |
| **CS:GO + Valorant Skin Changer AIO** (`all_skins`) | Đầy đủ Skin Changer CS:GO (súng, dao, bao tay, Agent), **82 Charm 3D CS2**, âm thanh dao/lựu đạn/C4 CS2 và toàn bộ gói skin **Valorant 3D** (`mods/*`). Có bản cài `Setup.exe` và bản `.zip` portable. |
| **CS:GO Skin Changer** (`csgo_skins`) | Skin súng, dao, bao tay và Agent. Dùng tiếng CS:GO gốc khi giải nén mới. **82 Charm 3D CS2** và tiếng dao/lựu đạn/C4 CS2 có trong hai ZIP addon tùy chọn. |
| **Valorant Skin Changer AIO** (`valo_skins`) | Chỉ gồm hệ thống skin **Valorant 3D**, âm thanh, VFX tia lửa/xoay lõi, kill banner HUD và finisher (tối giản, nạp động theo thư mục `mods/`). |
| **Valorant Single-Skin** (`Standalone` & `Addon`) | Gói lẻ từng bộ skin Valorant để tải nhẹ hoặc cài ghép thêm vào thư mục sẵn có. |

> [!TIP]
> **Cộng gộp skin tự động qua `mods/<skin_id>/`:** Cả bản `CS:GO + Valorant AIO` và `Valorant Standalone` đều tự quét mọi gói nằm trong thư mục `mods/` khi khởi chạy. Bạn có thể tải thêm các gói `Addon` rồi giải nén ghép chung vào thư mục `mods/` để dùng song song nhiều skin ngay lập tức.

---

## Tính năng chính

### 1. Bộ skin Valorant 3D (`mods/<skin_id>/`)
- **8 gói dựng sẵn**: Champions 2021 Vandal, Gaia's Vengeance Vandal (4 biến thể màu), Champions 2023 Vandal, Prelude to Chaos Operator (4 biến thể màu), Ion Operator, Champions 2024 Phantom (kèm biến thể M4A4 + hiệu ứng xoay lõi), Singularity Sheriff (4 biến thể màu + lõi hư không), Onimaru Kunitsuna.
- **Tài nguyên tách theo gói**: viewmodel 3D, tia lửa muzzle flash và lõi VFX theo variant màu, tiếng bắn / rút / thay đạn / inspect, chuỗi kill 1–6, Kill Banner HUD có animation + dấu X headshot, và finisher cuối round.
- **Random mỗi round**: hỗ trợ chọn riêng từng khẩu, bật **Random tất cả** (shuffle-bag quay vòng đủ skin không lặp), và chỉnh **tỉ lệ % ra mặc định CS:GO**.

### 2. Skin Changer CS:GO (có trong AIO & CS:GO Skin Changer)
- **34 vũ khí & 19 loại dao CS:GO**: đầy đủ paint kit chuẩn CS:GO legacy 1.38.8.1, tự đồng bộ animation dao và icon killfeed, có ảnh preview ngay trong menu in-game và cửa sổ chọn skin.
- **Bao tay & Agent (CT / T)**: đổi găng tay theo bộ xương chuẩn `Bip01*` khớp với model vũ khí, tự tạo `CEconWearable` client-side, kèm đổi Agent CT/T với tay áo đồng bộ theo bao tay (bật `Random` mỗi round nếu muốn).

### 3. Phụ kiện Charm 3D & Âm thanh CS2 (có trong AIO & CS:GO Skin Changer)
- **82 Charm 3D CS2** (`charms/`): đầy đủ 5 bộ sưu tập với vật lý con lắc kép 240 Hz, lấy ánh sáng map theo thời gian thực và 5 vùng gắn chuẩn trên từng khẩu súng. Có sẵn trong bản AIO, cài qua addon với bản CS:GO Skin Changer.
- **Âm thanh CS2 3D** (`sounds/cs2_knives/`): thay âm thanh dao, lựu đạn (HE, Flashbang, Smoke, Molotov, Incendiary, Decoy) và C4 từ CS2 theo khoảng cách/hướng stereo. Bản **CS:GO + Valorant AIO** có sẵn bộ âm thanh này. Bản **CS:GO Skin Changer** dùng ZIP addon nếu bạn muốn cài thêm.

---

## Showcase trong game

Hình quay trực tiếp trong trận offline bằng bản **CS:GO + Valorant Skin Changer AIO**. Mỗi bản tải riêng có thể dùng phần tính năng tương ứng trong các cảnh dưới đây.

### Skin Valorant 3D

| Gaia Vandal · đổi chroma | Ion Operator · model trong game |
| --- | --- |
| <img src="images/gaia-vandal.gif" alt="Gaia Vandal inspect và đổi chroma" width="410"> | <img src="images/capture-ion-operator.jpg" alt="Ion Operator với model và lõi xanh" width="410"> |

| Chọn skin và chroma | Kill banner Champions 2024 |
| --- | --- |
| <img src="images/menu-valorant-chroma_variants.jpg" alt="Menu chọn chroma Valorant" width="410"> | <img src="images/capture-champions-2024-banner.jpg" alt="Kill banner Champions 2024 xuất hiện trong trận" width="410"> |

### Skin Changer CS:GO

| Đổi agent và tay áo | Charm CS2 trong trận |
| --- | --- |
| <img src="images/menu-agents.jpg" alt="Menu chọn agent cho hai phe CT và T" width="410"> | <img src="images/change-charm-cs2.gif" alt="Đổi Charm CS2 trên súng" width="410"> |

[**Xem đủ 8 skin, 6 chuỗi kill banner K1–K6 và các cảnh đổi dao, bao tay, agent, charm**](SHOWCASE.vi.md).

---

## Hướng dẫn cài đặt & sử dụng

1. Tải bản `Setup.exe` (cài vào `%LOCALAPPDATA%`, không cần quyền Administrator, giữ nguyên `config.json` khi nâng cấp) hoặc giải nén bản `.zip` vào một thư mục riêng.
   - Đảm bảo `loader.exe`, `module.dll` nằm cùng thư mục với các thư mục tài nguyên (`mods/`, `charms/`, `sounds/`, `skins/` tùy phiên bản).
2. Mở CS:GO legacy với tham số **`-insecure`** và vào map offline / LAN riêng.
3. Chạy `loader.exe` → bấm **INJECT** để nạp `module.dll` (chạy quyền Administrator nếu hệ thống chặn inject).
4. Vào game, bấm phím **`P`** để mở menu tùy chỉnh; thay đổi có hiệu lực ngay và có thể lưu lại bằng nút **Lưu cấu hình** (`config.json`).

**Addon của bản CS:GO Skin Changer.** Giải nén addon bạn chọn vào thư mục chứa `loader.exe`, rồi mở lại mod nếu đang chạy.

- `CSGO-SkinChanger-CS2-Audio-Addon-v<phiên-bản>.zip` thêm `sounds/cs2_knives/`. Trong menu `P`, bật hoặc tắt **Âm thanh dao / bom / C4 CS2** để chọn tiếng CS2 hoặc tiếng CS:GO gốc.
- `CSGO-SkinChanger-CS2-Charms-Addon-v<phiên-bản>.zip` thêm `charms/` cùng icon preview. Mở tab **Charm CS2** trong menu `P` để chọn charm.

Nếu muốn dùng gói chính nguyên bản, giải nén vào một thư mục trống. Giải nén đè lên một bản đã cài addon sẽ giữ các file addon cũ.

---

## Phím tắt trong game

| Phím | Chức năng |
| --- | --- |
| `P` | Mở / đóng menu overlay in-game (`Esc` cũng đóng) |
| `F6` | Bật / tắt âm thanh mod Valorant & kill sound |
| `F7` | Phát thử Kill Banner HUD của súng đang cầm |
| `F8` | Bật / tắt Skin Changer CS:GO |
| `F9` | Chụp ảnh menu overlay (lưu JPEG vào `csgo/screenshots/`) |
| `END` | Gỡ an toàn `module.dll` khỏi tiến trình game |

---

## Xử lý sự cố

- **Mở game chưa thấy skin / charm / icon**: kiểm tra lại xem đã giải nén đủ thư mục `mods/`, `charms/`, `sounds/`, `skins/icons/` nằm chung cấp với `module.dll` chưa.
- **Inject báo lỗi hoặc game văng**: bấm nút **Xem log** trên Loader để mở `module_log.txt` (nằm cạnh `module.dll`) kiểm tra dòng log cuối cùng và gửi kèm khi báo lỗi.
