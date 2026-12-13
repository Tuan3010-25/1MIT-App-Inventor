# GiaiPhuongTrinh - App giải phương trình bậc nhất (MIT App Inventor)

## 1. Thông tin tác giả

- Họ và tên: `<Nghiêm Văn Tuấn>`

## 2. Giới thiệu MIT App Inventor

MIT App Inventor là nền tảng lập trình kéo-thả chạy trên trình duyệt, do MIT phát triển, dùng để tạo app Android mà không cần viết code dạng văn bản.

- **Designer:** thiết kế giao diện bằng cách kéo các thành phần (Label, Button, TextBox...) vào màn hình.
- **Blocks:** lập trình logic bằng các khối lệnh ghép vào nhau như xếp hình.
- **AI Companion:** app cài trên điện thoại để chạy thử ngay khi đang làm, qua Wi-Fi hoặc mã QR.
- **Đầu ra:** file `.apk` (cài app) và file `.aia` (mã nguồn dự án).

![01 Trang chủ App Inventor](images/1.png)

## 3. Mô tả app

App giải phương trình **ax + b = 0** (x = -b / a), gồm 3 màn hình:

| Màn hình | Chức năng |
| --- | --- |
| Screen1 | Giới thiệu bài toán; nút "Vào giải toán" và nút "Thông tin tác giả" |
| Screen2 | Hiển thị thông tin tác giả; nút "Quay lại" |
| Screen3 | Nhập a, b; nút "Giải"; hiển thị kết quả; nút "Quay lại" |

## 4. Hướng dẫn làm app từng bước

### Bước 1. Tạo dự án và thêm màn hình

1. Vào appinventor.mit.edu, bấm **Create apps!** và đăng nhập Google.
2. Chọn **Projects > Start new project**, đặt tên `GiaiPhuongTrinh`.
3. Bấm **Add Screen...** để tạo `Screen2` và `Screen3`.

![02 Tạo project](images/2.png)

![03 Ba màn hình](images/3.png)

### Bước 2. Thiết kế Screen1 (Designer)

1. Kéo 2 **Label**: tiêu đề "BÀI TOÁN: Giải phương trình bậc nhất ax + b = 0" và mô tả "Nhập a, b để tìm x." (đổi thuộc tính **Text**).
2. Kéo 2 **Button**: `btnGiai` (Text "Vào giải toán") và `btnTacGia` (Text "Thông tin tác giả").
3. Dùng nút **Rename** ở khung Components để đặt tên dễ nhớ.

![04 Designer Screen1](images/4.png)

### Bước 3. Thiết kế Screen2

1. Chọn Screen2 ở ô chọn màn hình phía trên.
2. Thêm các Label: họ tên, MSSV, lớp, trường (điền thông tin thật).
3. Thêm Button `btnQuayLai` (Text "Quay lại").

![05 Designer Screen2](images/5.png)

### Bước 4. Thiết kế Screen3

1. Thêm 2 **TextBox**: `txtA` (Hint "Nhập a") và `txtB` (Hint "Nhập b"). Để tắt `NumbersOnly` nếu muốn nhập số âm.
2. Thêm Button `btnGiaiPT` (Text "Giải").
3. Thêm Label `lblKetQua` để hiện kết quả (Text để trống).
4. Thêm Button `btnQuayLai3` (Text "Quay lại").

![06 Designer Screen3](images/6.png)

### Bước 5. Lập trình khối lệnh (Blocks)

Bấm nút **Blocks** ở góc trên bên phải, rồi ghép các khối như sau.

**Screen1:**

```
when btnGiai.Click
    do open another screen  screenName = "Screen3"

when btnTacGia.Click
    do open another screen  screenName = "Screen2"
```

![07 Blocks Screen1](images/7.png)

**Screen2:**

```
when btnQuayLai.Click
    do close screen
```

![08 Blocks Screen2](images/8.png)

**Screen3:**

```
when btnGiaiPT.Click
    do if  is empty(txtA.Text)  or  is empty(txtB.Text)
       then set lblKetQua.Text to "Vui lòng nhập đủ a và b"
       else
         if  txtA.Text ≠ 0
         then set lblKetQua.Text to join("x = ", (0 - txtB.Text) / txtA.Text)
         else if  txtB.Text = 0
              then set lblKetQua.Text to "Vô số nghiệm"
              else set lblKetQua.Text to "Vô nghiệm"

when btnQuayLai3.Click
    do close screen
```

![09 Blocks Screen3](images/9.png)

Cách tìm khối: **Control** (if, open another screen, close screen), **Logic** (or, =, ≠), **Math** (số 0, phép trừ, phép chia), **Text** (chuỗi, join, is empty). Bấm vào từng thành phần ở cột trái để lấy khối `when ... Click` và `set ... Text to`.

### Bước 6. Chạy thử bằng AI Companion

1. Cài app **MIT AI2 Companion** từ Google Play lên điện thoại (cùng Wi-Fi với máy tính).
2. Bấm **Connect > AI Companion** trong App Inventor, quét mã QR hiện ra.

![10 AI Companion QR](images/10.png)

## 5. Xuất file APK và mã QR

Vào **Build > Android App (.apk)**, chờ khoảng 1 đến 2 phút. App Inventor hiện **mã QR** và nút tải file `.apk`.

![11 Menu Build](images/11.png)

![12 Build xong có QR](images/12.png)

| Thứ nhận được | Là gì | Dùng để làm gì |
| --- | --- | --- |
| File `.apk` | Gói cài đặt app Android hoàn chỉnh | Cài lên máy ảo hoặc điện thoại thật; gửi cho người khác; nộp kèm bài |
| Mã QR | Đường dẫn tải file APK vừa build | Quét bằng điện thoại để tải APK trực tiếp, không cần cáp hay chép file |

Mã QR chỉ có hiệu lực trong thời gian ngắn, nên hãy tải file `.apk` về lưu lại.

## 6. Cài đặt app

### 6.1. Trên máy ảo (emulator)

1. Cài máy ảo Android: Android Studio (Device Manager > Create Device) hoặc BlueStacks.
2. Khởi động máy ảo.
3. Kéo thả file `.apk` vào cửa sổ máy ảo (hoặc dùng lệnh `adb install GiaiPhuongTrinh.apk`).
4. Mở app **GiaiPhuongTrinh** trong danh sách ứng dụng.

### 6.2. Trên điện thoại Android thật

1. Quét mã QR bằng điện thoại, hoặc chép file `.apk` sang điện thoại (cáp USB, Zalo, Google Drive).
2. Mở file `.apk`. Nếu máy hỏi, bật **Cho phép cài ứng dụng từ nguồn này**.
3. Bấm **Cài đặt**; nếu có cảnh báo Play Protect, chọn **Vẫn cài đặt** (app tự làm, không lên Google Play).
4. Mở app từ màn hình chính.

<img src="images/14.png" alt="Thông tin ứng dụng" width="320" />

## 7. Sử dụng và đánh giá kết quả

Mở app trên điện thoại thật (hoặc máy ảo), thao tác lần lượt theo bảng, rồi so kết quả với tính tay.

<img src="images/15.png" alt="Thông tin ứng dụng" width="320" />

<img src="images/16.png" alt="Thông tin ứng dụng" width="320" />

<img src="images/17.png" alt="Thông tin ứng dụng" width="320" />

<img src="images/18.png" alt="Thông tin ứng dụng" width="320" />

<img src="images/19.png" alt="Thông tin ứng dụng" width="320" />

<img src="images/20.png" alt="Thông tin ứng dụng" width="320" />

### Bảng kiểm thử

Điền cột "Kết quả thực tế" và "Đạt/Không" khi bạn tự chạy thử.

| STT | Thao tác | Dữ liệu vào (a, b) | Kết quả mong đợi | Kết quả thực tế | Đạt/Không |
| --- | --- | --- | --- | --- | --- |
| 1 | Mở app, bấm "Thông tin tác giả" | không | Hiện Screen2 | | |
| 2 | Ở Screen2 bấm "Quay lại" | không | Về Screen1 | | |
| 3 | Vào giải toán, nhập, bấm Giải | a = 2, b = 4 | x = -2 | | |
| 4 | Nhập, bấm Giải | a = 5, b = 0 | x = 0 | | |
| 5 | Nhập, bấm Giải | a = 0, b = 0 | Vô số nghiệm | | |
| 6 | Nhập, bấm Giải | a = 0, b = 7 | Vô nghiệm | | |
| 7 | Để trống ô nhập, bấm Giải | trống | Báo "Vui lòng nhập đủ a và b" | | |

### Đánh giá

- Điểm mạnh: làm nhanh, chạy ổn định, xử lý được các trường hợp đặc biệt (a = 0, ô trống).
- Cần cải thiện: chưa làm tròn kết quả thập phân dài, chưa kiểm tra ký tự không phải số, giao diện còn đơn giản.
- Nhận xét của bạn: `<viết thêm 2-3 câu cảm nhận sau khi dùng thử>`
