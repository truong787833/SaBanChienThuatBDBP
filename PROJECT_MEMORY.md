# PROJECT_MEMORY.md — Sa Bàn Chiến Thuật Số - BĐBP

## 1. Mục tiêu dự án
Ứng dụng Android **Sa Bàn Chiến Thuật Số - BĐBP** (`vn.bdbp.sabanso`), hoạt động 100% ngoại tuyến bằng **Kotlin + Jetpack Compose Canvas**, phục vụ huấn luyện, giao ban và diễn tập sa bàn tác chiến của Bộ đội Biên phòng.

## 2. Quy ước & Kiến trúc
- **SDK:** `minSdk = 26`, `targetSdk = 34`, `compileSdk = 34`.
- **Quy ước màu ký hiệu quân sự:** Lực lượng ta màu Đỏ (`#D32F2F`), Đối tượng/Mục tiêu màu Xanh dương (`#1565C0`), nền & giao diện Xanh quân đội (`#1B5E20`, `#0E3B14`) + Vàng sao (`#FBC02D`).
- **Tính năng cốt lõi:**
  - 2 bản đồ Vector dựng sẵn (*Biển đảo* & *Biên giới đất liền*) + nạp ảnh bản đồ thực tế từ máy + lưới tọa độ quân sự + cài đặt tỷ lệ xích (`2000m`).
  - Pan/Zoom mượt (0.5x–4x), kéo thả 9 loại ký hiệu quân sự, xoay 0°–360°, đổi tên, xóa.
  - Công cụ vẽ mũi tên vận động (nét liền/đứt), vòng vây bán trong suốt (hiện bán kính mét), thước đo khoảng cách & góc phương vị, Undo/Xóa nét vẽ.
  - Kịch bản động nhiều giai đoạn (Timeline): `+ Thêm giai đoạn`, nội suy chuyển động `Animatable`, vệt di chuyển (trail), thuyết minh nổi, tốc độ `0.5x / 1x / 2x`, chế độ Toàn màn hình.
  - 2 kịch bản mẫu hoàn chỉnh (mỗi kịch bản 3 giai đoạn), lưu/mở nhiều phương án bằng JSON (`filesDir/scenarios/`), xuất ảnh PNG vào `Pictures/SaBanSo_BDBP` qua `MediaStore`.
  - Cập nhật OTA GitHub: `https://raw.githubusercontent.com/truong787833/SaBanChienThuatBDBP/main/version.json`.

## 3. Nhật ký & Trạng thái
- **2026-12-06:**
  - Khởi tạo dự án `SaBanChienThuatBDBP` v1.0.0 (tách riêng hoàn toàn khỏi `HuanLuyenSoBDBP`, `HocLieuSoBDBP`, `HocCuVuKhi3DBDBP`).
  - Hoàn thiện `MainActivity.kt` (TopAppBar gọn kèm menu ⋮, thanh công cụ 5 chế độ, bảng 9 ký hiệu quân sự, Canvas Pan/Zoom 0.5x–4x, mô phỏng `Animatable` + vệt di chuyển + vòng radar, chế độ Kiểm tra, Toàn màn hình TV, lưu PNG, các hộp thoại Quản lý phương án / Bản đồ / Thuyết minh / OTA).
  - Build `assembleDebug` thành công (`BUILD SUCCESSFUL`), đóng gói `SaBanChienThuatBDBP-v1.0.0.apk` và kiểm thử giao diện thực tế trên máy ảo Android `HocLieuSo_Test`.
  - Phát hành mã nguồn & Release `v1.0.0` lên GitHub `https://github.com/truong787833/SaBanChienThuatBDBP`.
  - **Nâng cấp v1.1.0:** Bổ sung `MapTileDownloader.kt` & `OfflineMapDownloadDialog` (tải trực tiếp bản đồ Địa hình OpenTopoMap, Ảnh Vệ tinh Esri, Hành chính OSM lưu Offline kèm tự tính chiều rộng mét chuẩn Web Mercator) và `ToolMode.CALIBRATE_SCALE` + `ScaleCalibrationDialog` (chấm 2 điểm trên ảnh bản đồ giấy/vệ tinh để tự chuẩn hóa tỷ lệ mét).
  - **Nâng cấp v1.2.0:** Mở rộng phóng to tối đa `10x` (`1000%`), thêm cụm nút `+ / - / %` trực tiếp trên sa bàn, co giãn ký hiệu thông minh theo zoom (`smartSymbolScale`), hỗ trợ pan 1 ngón ở chế độ Đặt ký hiệu, nâng tải bản đồ Offline lên `Z18`, sửa tương phản thanh dưới và thêm chống cache CDN OTA (`?t=...`).
  - **Nâng cấp v1.3.0:** Thêm `PhaseNarrationSpeaker.kt` (Android `TextToSpeech` tiếng Việt ngoại tuyến) tự động đọc thuyết minh khi bấm Phát, đồng bộ chờ đọc trọn câu trước khi chuyển giai đoạn như video; sửa triệt để lỗi rít/khựng khi vuốt bản đồ bằng `.pointerInput(Unit)` + `rememberUpdatedState`.
  - **Nâng cấp v1.3.1:** Thêm `deleteCurrentPhase()` trong `SandTableViewModel.kt` và nút **Xóa giai đoạn này** trong `PhaseNarrationDialog` (khi phương án có từ 2 giai đoạn trở lên).
  - **Sửa lỗi v1.3.2:** Sửa đồng bộ diễn biến giai đoạn (`prevPhase -> currentPhase` thay vì `currentPhase -> nextPhase`) để bố trí & chuyển động trên bản đồ khớp đúng 100% với lời đọc từng giai đoạn.
