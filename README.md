# Biến MacBook Cũ (macOS Big Sur 11.4 / Intel) Thành Màn Hình Phụ Độc Lập Cho Laptop Windows

> Giải pháp mở rộng màn hình không dây độ trễ siêu thấp (Ultra-low latency), hỗ trợ chuẩn tỷ lệ **16:10** và độ phân giải gốc **Retina 2K (2560x1600)** sử dụng bộ ba: **Virtual Display Driver (VDD) + Sunshine + Moonlight**.

---

## 💡 Bối cảnh & Lý do chọn giải pháp

* **Vấn đề với Osplay / Sidecar:** Các giải pháp nguồn mở mới như `akinalpfdn/osplay` yêu cầu tối thiểu **macOS 14 Sonoma** và chip Apple Silicon (M-series), không thể cài đặt trên MacBook Pro 2015 chạy **macOS 11.4 Big Sur** (chip Intel).
* **Giải pháp tối ưu:** 
  * **Virtual Display Driver (VDD)**: Tạo màn hình phụ ảo độc lập trên Windows (không cần HDMI Dummy vật lý).
  * **Sunshine Server**: Dịch vụ máy chủ mã hóa luồng màn hình trực tiếp từ GPU máy Windows với tốc độ 60 FPS mượt mà.
  * **Moonlight Client**: Ứng dụng nhận stream trên macOS hỗ trợ tốt từ macOS 10.15+, tương thích hoàn hảo máy Intel, độ trễ cực thấp.

---

## 🛠 Yêu cầu hệ thống

* **Máy chủ (Host - Laptop Windows):**
  * Windows 10/11 (64-bit).
  * Đã bật Wi-Fi (khuyến nghị kết nối chung băng tần 5GHz hoặc phát Mobile Hotspot từ laptop Windows để độ trễ thấp nhất).
* **Máy khách (Client - MacBook):**
  * MacBook Pro / Air (Thế hệ 2015 hoặc bất kỳ máy chạy macOS 10.15 trở lên).
  * Ứng dụng Moonlight macOS.

---

## 🚀 Hướng dẫn cài đặt chi tiết

### Phần 1: Cài đặt & Kích hoạt Màn hình ảo trên Windows

#### 1. Cài đặt Virtual Display Driver (VDD)
Tải driver màn hình ảo [Virtual-Display-Driver (VDD)](https://github.com/VirtualDrivers/Virtual-Display-Driver) hoặc cài qua Windows Package Manager:
```powershell
winget install --id VirtualDrivers.Virtual-Display-Driver
```

#### 2. Nạp cấu hình độ phân giải Retina 16:10 (2560x1600)
Mặc định driver VDD chỉ hỗ trợ tỷ lệ 16:9, do đó MacBook (16:10) sẽ bị kẹt ở mức 800x600. Cần cập nhật file `vdd_settings.xml`:

1. Tạo hoặc chỉnh sửa file tại `C:\IddSampleDriver\vdd_settings.xml`:
```xml
<?xml version='1.0' encoding='utf-8'?>
<vdd_settings>
    <monitors>
        <count>1</count>
    </monitors>
    <gpu>
        <friendlyname>default</friendlyname>
    </gpu>
    <resolutions>
        <resolution>
            <width>2560</width>
            <height>1600</height>
            <refresh_rate>60</refresh_rate>
        </resolution>
        <resolution>
            <width>2304</width>
            <height>1440</height>
            <refresh_rate>60</refresh_rate>
        </resolution>
        <resolution>
            <width>2880</width>
            <height>1800</height>
            <refresh_rate>60</refresh_rate>
        </resolution>
        <resolution>
            <width>1920</width>
            <height>1200</height>
            <refresh_rate>60</refresh_rate>
        </resolution>
        <resolution>
            <width>1920</width>
            <height>1080</height>
            <refresh_rate>60</refresh_rate>
        </resolution>
    </resolutions>
    <options>
        <CustomEdid>false</CustomEdid>
        <PreventSpoof>false</PreventSpoof>
        <EdidCeaOverride>false</EdidCeaOverride>
        <HardwareCursor>true</HardwareCursor>
        <SDR10bit>false</SDR10bit>
        <HDRPlus>false</HDRPlus>
        <logging>false</logging>
        <debuglogging>false</debuglogging>
    </options>
</vdd_settings>
```
2. Đồng bộ file sang thư mục driver hệ thống:
```cmd
copy /y C:\IddSampleDriver\vdd_settings.xml C:\Windows\System32\drivers\UMDF\vdd_settings.xml
```
3. Khởi động lại thiết bị driver màn hình ảo:
```cmd
devcon.exe restart Root\MttVDD
```

---

### Phần 2: Cài đặt & Cấu hình Sunshine Server trên Windows

#### 1. Cài đặt Sunshine
```powershell
winget install --id LizardByte.Sunshine
```

#### 2. Cấu hình bảng điều khiển Sunshine
1. Truy cập web admin: `https://localhost:47990`
2. Tạo tài khoản / mật khẩu cục bộ lần đầu.
3. Vào **Configuration** $\rightarrow$ **Audio/Video** và chốt các mục:
   * **Output Name (Display Id):** Chọn màn hình ảo (Ví dụ: `\\.\DISPLAY8` hoặc GUID `{9acddf6d-43cc-576e-9aff-0c5fc80b4cc8}`).
   * **Stream Audio:** Đặt về `disabled` (Bỏ chọn) — để giữ âm thanh phát ở loa ngoài laptop Windows, tránh lỗi cướp âm thanh hay xung đột audio loop.
   * **Device configuration:** Chọn **Activate the display automatically**.
   * **Resolution:** Để **Use resolution provided by the client (default)**.
   * **Config revert on disconnect:** Tích chọn (**Checked**) — khi ngắt kết nối từ MacBook, màn ảo tự ẩn đi để chuột không bị kẹt.
4. Bấm **Save** $\rightarrow$ **Apply**.

---

### Phần 3: Cài đặt Moonlight & Ghép đôi trên MacBook

1. **Cài Moonlight:**
   * Tải bản Intel/Universal DMG từ [Moonlight Releases](https://github.com/moonlight-stream/moonlight-qt/releases).
   * Kéo vào thư mục `/Applications`.
2. **Ghép đôi PIN:**
   * Mở Moonlight, bấm vào biểu tượng PC Windows $\rightarrow$ màn hình hiện mã PIN 4 số.
   * Quay lại web Sunshine (`https://localhost:47990`) $\rightarrow$ vào thẻ **PIN** $\rightarrow$ nhập 4 số $\rightarrow$ bấm **Send**.
3. **Chỉnh độ nét Retina:**
   * Trong Moonlight trên Mac $\rightarrow$ bấm biểu tượng **Settings (Bánh răng)**.
   * Đặt **Resolution** là **`2560x1600`** (hoặc `1920x1200`), **FPS: 60**, **Bitrate: 30 - 50 Mbps**.
   * Quay ra màn hình chính bấm **Desktop** để sử dụng!

---

## ⌨️ Phím tắt thao tác nhanh trên MacBook

* **`Control + Option + Shift + Q`**: Thoát stream (Disconnect).
* **`Control + Option + Shift + F`**: Bật/Tắt chế độ toàn màn hình (Toggle Fullscreen).
* **`Control + Option + Shift + Z`**: Bắt/Thả con trỏ chuột.

---

## 🔧 Xử lý sự cố thường gặp (Troubleshooting)

| Vấn đề | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| **Mất tiếng loa máy tính chính** | Sunshine tự chiếm audio sink | Vào Sunshine tab Audio/Video $\rightarrow$ tắt `stream_audio`. Trong Windows Sound settings chọn lại Default Device là Realtek Speakers. |
| **Màn hình bị Duplicate (trùng lặp)** | Windows chưa bật Extend | Bấm `Windows + P` $\rightarrow$ chọn **Extend**. |
| **Màn ảo bị kẹt độ phân giải nhỏ (800x600)** | Driver thiếu profile 16:10 | Thêm thẻ resolution 2560x1600 vào `vdd_settings.xml` và restart driver. |
| **Chữ quá bé ở độ phân giải 2560x1600** | HiDPI scaling Windows | Vào Windows Settings $\rightarrow$ Display $\rightarrow$ chọn Màn 2 $\rightarrow$ chỉnh **Scale lên 150% - 175%**. |

---

## ⚙️ Kinh nghiệm tinh chỉnh tối ưu (Pro Tips)

### 1. Codec H.264 & Tối ưu nhiệt độ cho Mac đời cũ
* Đối với MacBook Pro đời 2015 (Intel Iris 6100), nên chọn **Video Codec là H.264** trong cài đặt Moonlight (thay vì HEVC/H.265). Bộ giải mã phần cứng Intel của Mac 2015 xử lý H.264 cực kỳ mát mẻ, không bị nghẽn CPU hay rớt gói mạng.
* Đặt đúng độ phân giải vật lý của máy 13-inch là **`2560 x 1600`** (tránh chọn `2880 x 1800` của bản 15-inch gây quá tải băng thông giải mã).

### 2. Về tùy chọn YUV 4:4:4 (Chroma Subsampling)
* Tùy chọn **YUV 4:4:4** yêu cầu bộ giải mã phần cứng đời mới (Apple Silicon M-series hoặc card rời thế hệ mới). Trên chip Intel 2015, Moonlight sẽ không hỗ trợ phần cứng tính năng này.
* **Cách khắc phục để chữ nét căng:** Vì màn hình MacBook hiển thị ở độ phân giải Retina 2K (`2560x1600`, ~227 PPI), bạn chỉ cần kéo thanh **Bitrate** trong Moonlight lên **35 – 50 Mbps** và đặt **Scale** trên Windows là **150%**, toàn bộ văn bản và code sẽ sắc nét tuyệt đối mà không cần tới YUV 4:4:4.

---

## 📄 License
Tài liệu và cấu hình được đóng gói dưới giấy phép [MIT License](LICENSE).
