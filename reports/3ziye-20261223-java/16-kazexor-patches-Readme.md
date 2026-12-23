<a id="kazexor-patches"></a>

<div align="center">

![KazeXor Patches](.github/brand/banner.png)

<details>
<summary>Aurora X0R</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/kazexor-banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/assets/kazexor-banner-light.svg">
  <img alt="KazeXor Patches — Non-Root Android Patch Suite" src=".github/assets/kazexor-banner-dark.svg" width="100%">
</picture>

</details>

<br/>

[![Add to Morphe](https://img.shields.io/badge/ADD_TO_MORPHE-FFB000?style=for-the-badge&logo=android&logoColor=111111)](https://morphe.software/add-source?github=k4z3x0r/kazexor-patches)
[![GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-1F6FEB?style=for-the-badge)](LICENSE)
![200 patches · 4 apps](https://img.shields.io/badge/200_patches-4_apps-10B981?style=for-the-badge)

**Non-root Android patch suite compatible with Morphe · Four supported applications · Transparent GPL-3.0 provenance**

[Tiếng Việt](#tieng-viet) · [English](#english) · [Patch Catalog](PATCHES.md) · [Research KB](research/INDEX.md) · [Discussions](https://github.com/k4z3x0r/kazexor-patches/discussions)

</div>

---

<a id="tieng-viet"></a>

## Tiếng Việt

[Tra cứu bản vá](https://k4z3x0r.github.io/#android) · [Lộ trình](ROADMAP.md) · [Tài liệu](https://k4z3x0r.github.io/#docs)

**KazeXor Patches** là bộ bản vá Android không cần root tương thích Morphe, kết hợp các tính năng phát triển riêng của KazeXor với các bản vá phái sinh GPL-3.0/MIT từ cộng đồng, đi kèm trung tâm cấu hình **Aurora X0R** tích hợp ngay trong cài đặt từng ứng dụng.

KazeXor phát triển trung tâm Aurora X0R, công cụ camera và chỉnh ảnh Locket 2.6.2, VietQR và chia hóa đơn trên Zalo, công cụ EXIF của Photos và `native/kxguard` của Netflix. Phần lọc dòng thời gian, nguồn ảnh và xử lý thư mục DCIM của Photos kế thừa [mã cộng đồng](docs/UPSTREAM.md). Chủ kho xác nhận đã được phép sử dụng với điều kiện ghi công.

### Tình trạng phát hành

Danh mục 200 bản vá đang được rà soát. Gói `1.160.0-dev.4` đã công bố chỉ có Locket và Zalo. Các dấu kiểm thử bên dưới thuộc những lần kiểm tra trước.

[Bảng tra tính năng Locket](engineering/2026-12-20-locket-current-lineage.md) kế thừa mã của RyuuseiAkira theo GPLv3. Tra cứu [mã nguồn và SHA-256 theo từng phiên bản](engineering/release-source-inventory.tsv). Các bản đã công bố vẫn giữ nguyên tệp tải về.

Đối chiếu tên gói và phiên bản APK trong [bảng tương thích](#ung-dung-ho-tro), sau đó [kiểm tra tệp tải về](docs/PATCHES.md). Chỉ những dòng ghi **Đã kiểm thử** mới xác nhận đã thử trên thiết bị thật.

- [Phiên bản APK dùng để đối chiếu](docs/compatibility/app-baseline.json)
- **Minh bạch trạng thái kiểm thử:** Cột **Trạng thái** tách biệt rõ **Phiên bản mục tiêu (`Mục tiêu · REA`)** đã xác minh APK gốc & chỉ mục tĩnh với **Phiên bản đã kiểm thử thiết bị thực (`Đã kiểm thử`)**.
- **Kho tri thức nghiên cứu lâu dài:** Tài liệu kiến trúc, lịch sử phiên bản và báo cáo tương thích được lưu trữ tích lũy tại [`research/INDEX.md`](research/INDEX.md).

<a id="huong-dan-cai-dat"></a>

### Cài đặt để kiểm thử

1. [Thêm nguồn vào Morphe Manager](https://morphe.software/add-source?github=k4z3x0r/kazexor-patches) (hoặc **Sources → + → Remote** → `https://github.com/k4z3x0r/kazexor-patches`).
2. Chuẩn bị APK gốc khớp chính xác **tên gói** và **phiên bản mục tiêu** trong bảng dưới.
3. Chọn các bản vá **Recommended**, bấm **Patch** và cài đặt.

[Danh mục chi tiết](PATCHES.md) · [Xác minh gói tải về](docs/PATCHES.md) · [Báo lỗi](https://github.com/k4z3x0r/kazexor-patches/issues/new/choose)

<a id="ung-dung-ho-tro"></a>

### Danh sách ứng dụng

[Locket 2.6.2](engineering/2026-12-20-locket-262-integration.md) cần giữ tên gói gốc để hiện biểu mẫu đăng nhập trong thử nghiệm. Bản .x0r chỉ dành cho kiểm tra giao diện. APK ký khác khóa không thể cập nhật bản Play Store.

Bản rà soát Locket hiển thị 36 công tắc trong số 50 bản vá đã khai báo. [Bảng kiểm tra 115 bản vá](engineering/patch-runtime-review.tsv) ghi riêng thao tác trực tiếp, thay đổi khi đóng gói và công tắc đang ẩn. Xem [kết quả kiểm thử](engineering/2026-12-20-locket-profile.md) để biết phạm vi đã xác minh và các chức năng cần kiểm tra thêm, bao gồm đăng ảnh từ thư viện. Phòng ảnh lưu bản sao trên máy. Lưu hàng loạt cần tệp ZIP chứa ảnh hoặc video.

<!-- PATCHES_START_VI -->
> **[Danh mục mã nguồn](patches-list.json)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`main`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**200 bản vá** trên **4 ứng dụng**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Danh mục đầy đủ](PATCHES.md)

| # | Ứng dụng | Bản vá | Phiên bản mục tiêu | Trạng thái | Tên gói |
|---:|---|---:|---|---|---|
| 1 | <img src="https://publicmetadata.co.uk/com.google.android.apps.photos" width="24" height="24" align="absmiddle" alt=""> [**Google Photos**](PATCHES.md#google-photos-comgoogleandroidappsphotos) | 35 | `8.4.0.1038368332` | `Đã kiểm thử` | [`com.google.android.apps.photos`](https://play.google.com/store/apps/detai