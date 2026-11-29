<div align="center">

# CS:GO Legacy Skin Changer

**Mang trọn bộ skin Valorant 3D, kill banner động, Skin Changer CS:GO (súng, dao, bao tay, Agent), 82 Charm 3D CS2 và âm thanh dao / bom CS2 vào CS:GO Legacy 1.38.8.1.**

[![Platform](https://img.shields.io/badge/platform-Windows%20x86-0078D6?logo=windows)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)
[![Game](https://img.shields.io/badge/CS%3AGO-1.38.8.1%20(legacy)-F7A31C)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/quynhtien1977/csgo-legacy-assistant)
[![Release](https://img.shields.io/github/v/release/quynhtien1977/csgo-legacy-assistant)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/quynhtien1977/csgo-legacy-assistant/total)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)

[English](README.md) · [Tải về](https://github.com/quynhtien1977/csgo-legacy-assistant/releases) · [Nhật ký thay đổi](CHANGELOG.vi.md) · [Album Showcase](SHOWCASE.vi.md)

<img src="images/kill-banners.png" alt="Kill banner của các bộ skin Valorant" width="820">

</div>

> [!WARNING]
> Dự án chỉ dành cho **CS:GO Legacy 1.38.8.1 offline hoặc máy chủ LAN riêng khởi chạy với tham số `-insecure`**.
> Tuyệt đối không inject trên server có VAC — việc dùng mod DLL trên server chính thức vi phạm Điều khoản của Valve và có thể dẫn đến khóa tài khoản vĩnh viễn. Bạn tự chịu trách nhiệm khi sử dụng.

## Mục lục

- [Các phiên bản phát hành](#các-phiên-bản-phát-hành)
- [Tính năng chính](#tính-năng-chính)
- [Showcase trong game](#showcase-trong-game)
- [Hướng dẫn cài đặt & sử dụng](#hướng-dẫn-cài-đặt--sử-dụng)
- [Phím tắt trong game](#phím-tắt-trong-game)
- [Xử lý sự cố](#xử-lý-sự-cố)

---

## Các phiên bản phát hành

| Phiên bản / Gói tải | Nội dung đi kèm | Định dạng |
| --- | --- | --- |
| **CS:GO + Valorant Skin Changer AIO** | Đầy đủ **Skin Changer CS:GO** (súng, dao, bao tay, Agent), **trọn bộ 8 skin Valorant 3D**, **82 Charm 3D CS2** và **âm thanh CS2** cho dao, lựu đạn & C4. | `Setup.exe` & `.zip` portable |
| **CS:GO Skin Changer** | Skin súng & dao CS:GO, bao tay, Agent và ảnh preview icon. Giữ tiếng CS:GO gốc khi cài mới. | `.zip` portable |
| **CS2 Audio Addon** *(tùy chọn)* | Bổ sung bộ âm thanh CS2 3D (21 dao, 6 loại lựu đạn, C4) cho **CS:GO Skin Changer**. | Addon `.zip` |
| **CS2 Charms Addon** *(tùy chọn)* | Bổ sung trọn bộ **82 Charm 3D CS2** cùng icon kho đồ cho **CS:GO Skin Changer**. | Addon `.zip` |
| **Valorant Skin Changer AIO** | Bản tinh gọn chỉ gồm **8 gói Valorant 3D**: model, chroma variant, hiệu ứng VFX, âm thanh, kill banner & finisher. | `.zip` portable |
| **Valorant Single-Skin** | Gói xuất lẻ cho từng bộ skin Valorant: **Standalone** (chạy độc lập) hoặc **Addon** (giải nén ghép chung). | Standalone / Addon `.zip` |

> [!TIP]
> **Tự động nhận diện gói trong `mods/<skin_id>/`:** Cả **CS:GO + Valorant AIO**, **Valorant AIO** và **Valorant Standalone** đều tự quét mọi thư mục con trong `mods/` khi khởi chạy. Bạn có thể tải thêm gói **Addon** rồi giải nén chung vào thư mục chứa `loader.exe` để dùng song song nhiều skin ngay lập tức.

---

## Tính năng chính

### 1. Bộ skin Valorant 3D (`mods/<skin_id>/`)

Cả 8 bộ skin hoạt động song song trong ván chơi, mỗi khẩu giữ model 3D, màu sắc, hiệu ứng và bộ âm thanh riêng:

| Súng CS:GO | Các gói Valorant có sẵn | Điểm nổi bật |
| --- | --- | --- |
| **AK-47** | **Champions 2021 Vandal**, **Gaia's Vengeance Vandal**, **Champions 2023 Vandal** | Viewmodel Source MDL gốc, tia lửa muzzle flash theo màu, 4 biến thể chroma trên Gaia, full bộ âm & finisher |
| **AWP** | **Prelude to Chaos Operator**, **Ion Operator** | Lõi năng lượng xoay & hiệu ứng Ion Orb, nhịp lên đạn / inspect khớp tay, kill banner động |
| **M4A1-S / M4A4** | **Champions 2024 Phantom** | Tự nhận cả **M4A1-S** lẫn **M4A4**, lõi turbine xoay kèm VFX & chuỗi banner tiến hóa (`K1`–`K6`) |
| **Desert Eagle** | **Singularity Sheriff** | Lõi hố đen Singularity xoay liên tục, 4 biến thể màu (đồng bộ tia lửa + banner), âm kill 1–6 & finisher |
| **Dao (Knife)** | **Onimaru Kunitsuna** | Model katana 3D đầy đủ chuyển động inspect/chém và bộ âm thanh rút/chém riêng |

- **Random mỗi round & chống lặp:** Cho phép chọn riêng từng khẩu hoặc bật **Random tất cả** (quay vòng shuffle-bag qua hết mọi skin của súng đó không kẹt lặp), kèm tùy chỉnh **tỉ lệ % ra mặc định CS:GO** (mặc định 25%).
- **Âm thanh sạch chống chồng tiếng:** Tùy chọn **Chỉ tiếng bắn** hoặc **Full Skin** (bắn, thay đạn, rút súng, inspect, kéo chốt). Đổi súng hoặc bắn sẽ ngắt gọn âm foley cũ mà không cắt đuôi tiếng bắn và kill sound.
- **Kill Banner HUD & Finisher đọc từ đĩa:** 6 mức streak kèm dấu X headshot, tự khớp theo skin vừa kết liễu (hoặc chọn finisher cố định).

### 2. Skin Changer CS:GO *(AIO & CS:GO Skin Changer)*

<img src="images/menu-weapons_gun.jpg" alt="Tab Súng và Dao trong menu Skin Changer" width="760">

- **34 vũ khí (1.147 skin) & 19 loại dao (35 finish):** Lọc chuẩn xác theo dữ liệu CS:GO Legacy 1.38.8.1 (không lẫn skin CS2), áp dụng ngay lập tức qua `FrameStageNotify` (chạy tốt cả offline lẫn LAN `-insecure`).
- **Ảnh preview, ID tùy chọn & đồng bộ dao:** Hiển thị preview ngay trong menu `P`, hỗ trợ tìm kiếm nhanh hoặc nhập Paint Kit ID bất kỳ, tự đồng bộ animation inspect/chém và **icon killfeed** theo loại dao đã đổi.
- **Bao tay & Nhân vật (Agent CT / T):** Dựng `CEconWearable` client-side theo bộ xương chuẩn `Bip01*` giúp găng tay ôm khít cả súng CS:GO lẫn súng/dao 3D Valorant, tự đồng bộ tay áo (`sleeves`) theo Agent và hỗ trợ random mỗi round.

### 3. Phụ kiện 82 Charm 3D & Âm thanh CS2 *(có sẵn trong AIO · Addon tùy chọn cho CS:GO Skin Changer)*

- **Đầy đủ 82/82 Charm CS2 (`charms/`):** Thuộc cả 5 bộ sưu tập (*Missing Link*, *Small Arms*, *Missing Link Community*, *Dr. Boom*, *Major Trophy / Sticker Slab*), nạp on-demand khi dùng kèm icon Panorama.
- **Vật lý con lắc kép 240 Hz & ánh sáng map trực tiếp:** Phản ứng theo chạy bộ, xoay chuột, giật bắn, rút súng và inspect không rung giật 64-tick; nhận ánh sáng 6 hướng theo map (`IDirect3DDevice9`) và lọc mipmap anisotropic.
- **5 vùng gắn chuẩn trên 34 súng:** Chuyển trực tiếp giữa **Sát đầu nòng**, **Đầu thân / Slide**, **Thân giữa**, **Ống ngắm / Ray** và **Đuôi súng** (tự lùi vị trí khi tháo giảm thanh USP-S / M4A1-S), lọc theo bộ sưu tập, chỉnh kích thước/lệch X-Y và random mỗi round.
- **Âm thanh CS2 3D (`sounds/cs2_knives/`):** Đồng bộ clip cho **21 loại dao** và **6 loại lựu đạn** (HE, Flashbang, Smoke, Molotov, Incendiary, Decoy) cùng sự kiện thế giới `IEngineSoundServer003` (HE nổ trầm xa/gần, Smoke bung + tan khói `SmokeGrenade.Clear`, tách chất âm Molotov vs Incendiary, tiếng đứng trên lửa `Player.BurnDamage`, nảy lon, rút/nhặt C4, bíp 10s site A/B và tiếng nổ C4 nhiều lớp).

---

## Showcase trong game

Ghi hình trực tiếp trong ván offline bằng bản **CS:GO + Valorant AIO**. Các cảnh Valorant dùng chung cho **Valorant AIO**, còn phần súng/dao/bao tay/Agent áp dụng tương ứng cho **CS:GO Skin Changer** (cài thêm addon khi cần Charm & âm thanh CS2).

| Loader mới (`all_skins`) | Menu Skin & Chroma Valorant (`P`) |
| --- | --- |
| <img src="images/allskin_loader_injected.png" alt="Loader bản All Skins đã inject thành công" width="410"> | <img src="images/menu-valorant-chroma_variants.jpg" alt="Menu chọn skin và chroma Valorant" width="410"> |

| Gaia Vandal · đổi chroma & inspect | Ion Operator · model & lõi VFX |
| --- | --- |
| <img src="images/gaia-vandal.gif" alt="Gaia Vandal inspect và đổi chroma" width="410"> | <img src="images/capture-ion-operator.jpg" alt="Ion Operator với lõi năng lượng xanh" width="410"> |

| Agent CT/T & đồng bộ tay áo | Gắn 82 Charm CS2 lên súng |
| --- | --- |
| <img src="images/menu-agents.jpg" alt="Menu chọn Agent cho hai phe CT và T" width="410"> | <img src="images/change-charm-cs2.gif" alt="Đổi Charm CS2 trực tiếp trong game" width="410"> |

[**Mở đầy đủ Album Showcase (`SHOWCASE.vi.md`)**](SHOWCASE.vi.md) — xem toàn bộ 8 model Valorant, 6 chuỗi kill banner `K1`–`K6`, clip đổi dao/bao tay/Agent/random và trọn bộ ảnh menu.

---

## Hướng dẫn cài đặt & sử dụng

1. Tải bản mới nhất tại **[Releases](https://github.com/quynhtien1977/csgo-legacy-assistant/releases/latest)**:
   - Chạy **`CSGO-Valorant-SkinChanger-AIO-Setup-<phiên-bản>.exe`** (cài theo user vào `%LOCALAPPDATA%`, không cần quyền Admin, giữ nguyên `config.json` khi nâng cấp, có shortcut & trình gỡ), **HOẶC** giải nén file **`.zip`** portable vào một thư mục riêng.
   - Đảm bảo `loader.exe`, `module.dll` nằm cùng cấp với các thư mục tài nguyên (`mods/`, `charms/`, `sounds/`, `skins/` tùy phiên bản).
2. Mở **CS:GO Legacy 1.38.8.1** với tham số **`-insecure`** và vào map offline / LAN riêng.
3. Chạy **`loader.exe`** → bấm **INJECT** (chạy bằng quyền Administrator nếu hệ thống chặn).
4. Vào game, nhấn phím **`P`** để mở menu; mọi thay đổi có tác dụng ngay và bấm **Lưu cấu hình** để lưu vào `config.json`.

### Cài thêm Addon tùy chọn

Giải nén file `.zip` addon trực tiếp vào thư mục đang chứa `loader.exe` (mở lại mod nếu đang chạy):

- **`CSGO-SkinChanger-CS2-Audio-Addon-v<phiên-bản>.zip`** → thêm `sounds/cs2_knives/` cho **CS:GO Skin Changer** (bật/tắt tùy ý qua công tắc **Âm thanh dao / bom / C4 CS2** trong menu `P`).
- **`CSGO-SkinChanger-CS2-Charms-Addon-v<phiên-bản>.zip`** → thêm `charms/` và icon preview cho **CS:GO Skin Changer** (mở thêm tab **Charm CS2** trong menu `P`).
- **`Valorant-<TênSkin>-Addon-v<phiên-bản>.zip`** → thêm `mods/<skin_id>/` vào **CS:GO + Valorant AIO**, **Valorant AIO** hoặc **Valorant Standalone**.

---

## Phím tắt trong game

| Phím | Chức năng |
| --- | --- |
| `P` | Mở / đóng menu overlay (`Esc` cũng đóng) |
| `F6` | Bật / tắt âm thanh súng, kill sound & finisher Valorant |
| `F7` | Phát thử Kill Banner HUD (`K1` → `K6`) cho súng đang cầm |
| `F8` | Bật / tắt Skin Changer CS:GO (trên AIO & CS:GO Skin Changer) |
| `F9` | Chụp ảnh menu overlay (lưu JPG vào `csgo/screenshots/`) |
| `END` | Gỡ an toàn `module.dll` khỏi CS:GO |

---

## Xử lý sự cố

| Triệu chứng | Cách khắc phục |
| --- | --- |
| **Bấm INJECT báo lỗi** | Chạy `loader.exe` với quyền **Administrator**, kiểm tra CS:GO là bản Legacy 32-bit `1.38.8.1` chạy kèm `-insecure` và kiểm tra antivirus không chặn `module.dll`. |
| **Thiếu skin Valorant / Charm / icon** | Kiểm tra lại xem `mods/`, `charms/`, `sounds/cs2_knives/`, `skins/icons/` đã nằm ngang hàng với `loader.exe` và `module.dll` chưa (tránh giải nén lồng thêm 1 lớp thư mục). |
| **Game văng hoặc lỗi khởi tạo** | Bấm nút **Xem log** trên Loader để mở `module_log.txt` (cạnh `module.dll`) và kiểm tra các dòng cuối cùng. |
| **Nâng cấp từ bản cũ** | Tắt hẳn CS:GO trước khi mở `loader.exe` / `module.dll` mới để tạo lại shared memory (`CSGO_Assistant_Config_v14`); các lựa chọn trong `config.json` được tự động chuyển đổi. |
