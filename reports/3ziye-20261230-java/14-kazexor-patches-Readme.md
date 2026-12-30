<a id="kazexor-patches"></a>

<div align="center">

![KazeXor Patches](.github/brand/banner.png)

**Bản vá Android qua Morphe, không cần root**<br>
**Morphe patches for Android, no root required**

[![Add to Morphe](https://img.shields.io/badge/ADD_TO_MORPHE-FFB000?style=for-the-badge&logo=android&logoColor=111111)](https://morphe.software/add-source?github=k4z3x0r/kazexor-patches)
[![GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-1F6FEB?style=for-the-badge)](LICENSE)

[Tiếng Việt](#tieng-viet) · [English](#english) · [Tra cứu / Search](https://k4z3x0r.github.io/#android) · [Danh mục / Catalog](PATCHES.md) · [KazeXor tự phát triển](#kazexor-work) · [Ghi công](#credits) · [GitHub Releases](https://github.com/k4z3x0r/kazexor-patches/releases)

</div>

<a id="tieng-viet"></a>

## Tiếng Việt

KazeXor bổ sung các tính năng như kho tin nhắn đã thu hồi cho Zalo, chỉnh ảnh cho Locket Widget, xóa thông tin vị trí khi chia sẻ ảnh từ Google Photos và tùy chỉnh phụ đề cho Netflix. Nếu chọn bản vá có công tắc trong Morphe, bạn có thể bật hoặc tắt tính năng trong **Aurora X0R** của ứng dụng.

<a id="huong-dan-cai-dat"></a>

### Cài bằng Morphe Manager

1. [Thêm nguồn KazeXor vào Morphe Manager](https://morphe.software/add-source?github=k4z3x0r/kazexor-patches).
2. Chọn **APK gốc** khớp tên gói và phiên bản hỗ trợ của bản phát hành `.mpp` bạn đang dùng. [Xem bảng ứng dụng](#ung-dung-ho-tro) để đối chiếu.
3. Chọn **Recommended** → **Patch** rồi cài APK đã vá. Mở **Cài đặt → Aurora X0R** trong ứng dụng nếu bản vá bạn chọn có thêm mục này.

**Trước khi cài**

- **Google Photos 8.4** yêu cầu Android 12L (API 32) trở lên.
- **Locket Widget 2.6.2** dùng gói gốc đã mở được màn hình đăng nhập trong lần thử. Bản `.x0r` dành cho thử giao diện. [Kết quả thử Locket](engineering/2026-12-20-locket-262-integration.md)
- **Netflix** từng tự thoát khi dùng bản cài song song trên Android 15. [Kết quả thử Netflix](engineering/2026-12-22-baseline-verification.md)
- APK đã vá ký bằng khóa khác sẽ bị Android từ chối khi cài đè bản Play Store.

<a id="ung-dung-ho-tro"></a>

### Ứng dụng và phiên bản APK

Bảng dưới đây mô tả nhánh đang xem. Nếu dùng bản phát hành cũ hơn, hãy mở danh mục tại thẻ Git tương ứng trong [GitHub Releases](https://github.com/k4z3x0r/kazexor-patches/releases).

<!-- PATCHES_START_VI -->
> **[Danh mục mã nguồn](patches-list.json)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`main`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**395 bản vá** trên **6 ứng dụng**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Danh mục đầy đủ](PATCHES.md)

| # | Ứng dụng | Bản vá | Phiên bản mục tiêu | Trạng thái | Tên gói |
|---:|---|---:|---|---|---|
| 1 | <img src="https://publicmetadata.co.uk/com.booking" width="24" height="24" align="absmiddle" alt=""> [**Booking**](PATCHES.md#booking-combooking) | 9 | `71.8.1` | `Mục tiêu` | [`com.booking`](https://play.google.com/store/apps/details?id=com.booking) |
| 2 | <img src="https://publicmetadata.co.uk/com.google.android.apps.photos" width="24" height="24" align="absmiddle" alt=""> [**Google Photos**](PATCHES.md#google-photos-comgoogleandroidappsphotos) | 36 | `8.4.0.1038368332` | `Mục tiêu` | [`com.google.android.apps.photos`](https://play.google.com/store/apps/details?id=com.google.android.apps.photos) |
| 3 | <img src="https://publicmetadata.co.uk/com.locket.Locket" width="24" height="24" align="absmiddle" alt=""> [**Locket Widget**](PATCHES.md#locket-widget-comlocketlocket) | 150 | `2.6.2` | `Mục tiêu` | [`com.locket.Locket`](https://play.google.com/store/apps/details?id=com.locket.Locket) |
| 4 | <img src="https://publicmetadata.co.uk/com.facebook.orca" width="24" height="24" align="absmiddle" alt=""> [**Messenger**](PATCHES.md#messenger-comfacebookorca) | 62 | `591.1.0.72.94` | `Mục tiêu` | [`com.facebook.orca`](https://play.google.com/store/apps/details?id=com.facebook.orca) |
| 5 | <img src="https://publicmetadata.co.uk/com.netflix.mediaclient" width="24" height="24" align="absmiddle" alt=""> [**Netflix**](PATCHES.md#netflix-comnetflixmediaclient) | 50 | `9.96.1 build 16 74920` | `Mục tiêu` | [`com.netflix.mediaclient`](https://play.google.com/store/apps/details?id=com.netflix.mediaclient) |
| 6 | <img src="https://publicmetadata.co.uk/com.zing.zalo" width="24" height="24" align="absmiddle" alt=""> [**Zalo**](PATCHES.md#zalo-comzingzalo) | 88 | `26.12.01` | `Mục tiêu` | [`com.zing.zalo`](https://play.google.com/store/apps/details?id=com.zing.zalo) |
<!-- PATCHES_END_VI -->

[Kiểm tra tệp tải về](docs/PATCHES.md) · [Báo lỗi](https://github.com/k4z3x0r/kazexor-patches/issues/new/choose)

<a id="kazexor-work"></a>

### KazeXor tự phát triển và nghiên cứu

| Ứng dụng | Phần KazeXor tự triển khai | Hồ sơ đối chiếu |
|---|---|---|
| **Locket Widget** | Nấc zoom tùy chỉnh dựa trên đường xử lý camera của app gốc. | [Hồ sơ tích hợp Locket 2.6.2](engineering/locket-688-dev-integration.md) · [Mã nấc zoom](patches/src/main/kotlin/app/zaxor/patches/locket/camera/LocketZoomTapInjection.kt) |
| **Google Photos** | 