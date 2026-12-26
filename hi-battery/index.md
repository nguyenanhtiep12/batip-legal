---
title: Chính sách quyền riêng tư của Hi Battery
permalink: /hi-battery/
---

# Chính sách quyền riêng tư của Hi Battery

[Read this policy in English](#en)

Cập nhật ngày 26/12/2026.

Hi Battery là ứng dụng của BaTip để xem thông tin pin và thiết bị, theo dõi các lần sạc và so sánh bộ sạc. Chính sách này áp dụng cho Hi Battery trên iOS và Android.

## Dữ liệu ứng dụng sử dụng

Ứng dụng sử dụng mức pin, trạng thái sạc và thông tin thiết bị mà hệ điều hành cung cấp để hiển thị chỉ số và ghi nhận các lần sạc khi app đang mở. Khả năng đọc từng thông số phụ thuộc thiết bị và hệ điều hành. Trong mục Mạng, ứng dụng hiển thị loại kết nối và bộ đếm lưu lượng trên thiết bị.

Trên Android, app có thể đọc các thông số điện và nhiệt độ pin nếu máy cung cấp. Trên iOS, app dùng thay đổi mức pin để theo dõi tốc độ sạc và hiển thị trạng thái nhiệt do hệ thống báo. Khi có năng lượng pin tham chiếu theo mẫu máy hoặc do bạn nhập, app có thể ước tính công suất vào pin và gắn nhãn ước tính. Bạn có thể nhập Dung lượng tối đa để điều chỉnh giá trị tham chiếu.

Lịch sử tự động và cảnh báo chỉ hoạt động khi app đang mở. Khi bạn chủ động bắt đầu một bài kiểm tra tốc độ sạc, app có thể tiếp tục ghi mẫu pin lúc khóa màn hình hoặc chuyển ứng dụng trong thời gian hệ điều hành cho phép, đến hạn của bài kiểm tra. Mẫu đã ghi được lưu trên thiết bị. Live Activity trên iPhone tương thích hiển thị thông tin bài đo và không dùng thông báo đẩy từ máy chủ.

## Lưu trữ, thu thập và chia sẻ

Lịch sử sạc, các mẫu đo của bài kiểm tra, tên và kết quả bài kiểm tra, cài đặt và dữ liệu tham chiếu bạn nhập được lưu trong vùng riêng của ứng dụng trên thiết bị. Bạn có thể dùng Hi Battery mà không cần tạo tài khoản.

Nếu bạn sao chép kết quả CSV, app đặt bản sao vào bảng nhớ tạm của thiết bị. Bạn tự chọn nơi dán hoặc chia sẻ. Các bản sao đã đưa ra ngoài ứng dụng nằm dưới quyền kiểm soát của bạn.

## Chia sẻ số liệu sử dụng và báo cáo sự cố

Nếu trong **Cài đặt** có mục **Thống kê sử dụng**, Hi Battery trên iOS và Android mặc định bật thống kê khi chưa có lựa chọn được lưu. Firebase có thể nhận sự kiện ngay từ lần đầu bạn mở app. Bạn có thể tắt thống kê bất cứ lúc nào và tiếp tục dùng các tính năng của app. Tắt thống kê cũng dừng gửi báo cáo sự cố. Bật lại thống kê chỉ bật lại số liệu sử dụng.

**Gửi báo cáo sự cố** là tùy chọn riêng, mặc định tắt khi cài mới. Bạn có thể bật hoặc tắt mục này khi thống kê đang bật. Khi nâng cấp từ bản có một công tắc chung, app giữ lựa chọn đã lưu cho cả hai mục. Nếu bạn đã tắt chia sẻ, cả hai vẫn tắt.

Ở các bản cũ có một công tắc **Chia sẻ số liệu sử dụng và báo cáo sự cố**, cả hai mục mặc định tắt.

Các dịch vụ dưới đây nhận dữ liệu theo cài đặt tương ứng.

- **Google Analytics cho Firebase** nhận sự kiện mở app, phiên sử dụng, lượt mở màn hình và thao tác trong app (như mở chú thích hoặc đổi đơn vị RAM), cùng phiên bản app, thông tin thiết bị và mã định danh ngẫu nhiên theo lượt cài. Google Analytics có thể suy ra vị trí gần đúng, chẳng hạn thành phố hoặc quốc gia, từ địa chỉ IP. Trên Android, sự kiện có thể gồm kết quả mua hoặc khôi phục, mã phản hồi Google Play và thông tin sản phẩm đã mua như mã sản phẩm, giá và đơn vị tiền tệ.
- **Firebase Crashlytics** nhận báo cáo sự cố và lỗi có thể khôi phục, gồm dấu vết lỗi, trạng thái kỹ thuật của app và thiết bị tại thời điểm lỗi, thông tin phiên, mã định danh cài đặt dùng cho chẩn đoán và một số thao tác trước lỗi. Báo cáo có thể kèm thông tin hệ điều hành, mẫu máy, tình trạng bộ nhớ, lưu trữ hoặc pin tại thời điểm xảy ra lỗi. App bắt đầu gửi báo cáo sự cố sau khi được mở lại với tùy chọn gửi báo cáo sự cố đang bật.

BaTip dùng dữ liệu này để hiểu cách các tính năng được sử dụng, cải thiện độ ổn định và chẩn đoán lỗi, kể cả lỗi giao dịch. Dữ liệu được mã hóa khi truyền đến Google. BaTip đã tắt tính năng thu thập mã quảng cáo và cá nhân hóa quảng cáo trong Firebase. Các sự kiện mà Hi Battery ghi vào Firebase loại trừ số đo của bài kiểm tra sạc, tên bài kiểm tra, dữ liệu bạn nhập, email, thông tin thẻ và mã xác minh giao dịch. [Quyền riêng tư và bảo mật của Firebase](https://firebase.google.com/support/privacy) · [Cách Google sử dụng dữ liệu](https://policies.google.com/technologies/partner-sites)

## Quảng cáo nhận thưởng trên Android

Trong các phiên bản Android có Google AdMob, bạn có thể chọn xem quảng cáo để mở tạm một mục, chẳng hạn như một tab hoặc một giao diện. Bạn vẫn dùng được các tính năng miễn phí nếu bỏ qua. Khi Google xác nhận phần thưởng, Hi Battery lưu trên thiết bị mục đã mở, thời điểm bắt đầu và thời điểm hết hạn. Người đã mở khóa toàn bộ và người dùng iOS không thấy lời mời xem quảng cáo.

**Lựa chọn của bạn.** Trước khi yêu cầu quảng cáo, Hi Battery dùng dịch vụ quản lý sự đồng ý của Google (UMP) để kiểm tra và hiển thị biểu mẫu quyền riêng tư khi cần. Khi có tùy chọn này, bạn có thể xem lại hoặc thay đổi quyết định tại **Cài đặt → Quyền riêng tư → Quyền riêng tư về quảng cáo**. Các lựa chọn này độc lập với tùy chọn chia sẻ số liệu và báo cáo sự cố qua Firebase.

**Dữ liệu quảng cáo.** Hi Battery chỉ yêu cầu quảng cáo không cá nhân hóa khi bạn chọn xem. Để phân phát và đo lường quảng cáo, phân tích hiệu suất và ngăn gian lận, bộ công cụ Google Mobile Ads có thể tự động thu thập và chia sẻ với Google và các đối tác quảng cáo các dữ liệu sau.

- Địa chỉ IP, có thể dùng để ước tính vị trí gần đúng.
- Thông tin tương tác như lượt mở ứng dụng, lượt chạm và lượt xem video.
- Dữ liệu chẩn đoán như lỗi, thời gian khởi động và mức tiêu thụ năng lượng.
- Mã định danh như mã nhóm ứng dụng và, nếu có, các mã liên quan đến tài khoản đã đăng nhập trên thiết bị. Hi Battery không yêu cầu quyền truy cập mã quảng cáo Android (`AD_ID`).

Dữ liệu được mã hóa khi truyền. Google có thể dùng cookie, bộ nhớ trên thiết bị hoặc mã định danh để lưu lựa chọn quyền riêng tư, giới hạn số lần hiển thị và lập báo cáo tổng hợp. Hi Battery không gửi lịch sử sạc, mẫu đo pin, tên bài kiểm tra hay mã giao dịch mua cho AdMob.

[Cách Google sử dụng dữ liệu từ ứng dụng](https://policies.google.com/technologies/partner-sites?hl=vi) · [Dữ liệu của Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=vi) · [Cách Google lưu giữ và xóa dữ liệu](https://policies.google.com/technologies/retention?hl=vi)

## Mua và khôi phục trên Google Play

Trên Android, Google Play xử lý giao dịch mua một lần và khôi phục quyền đã mua. Hi Battery nhận trạng thái và dữ liệu xác minh giao dịch từ Google Play. Ứng dụng xác minh giao dịch trên thiết bị và dùng mã giao dịch để xác nhận với Google Play. Trạng thái mở khóa và thời điểm bắt đầu 25 ngày dùng thử kiểm tra sạc được lưu trên thiết bị. Hi Battery không truy cập thông tin thẻ bạn nhập trong Google Play hoặc gửi dữ liệu giao dịch đến máy chủ BaTip. Google xử lý dữ liệu thanh toán theo [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy).

## Thời hạn lưu và xóa dữ liệu

Lịch sử tự động giữ tối đa 400 ngày trong giới hạn dung lượng của app. Các bài kiểm tra có tên được lưu cho đến khi bạn xóa. Bạn có thể xóa từng mục được hỗ trợ trong app. Xóa dữ liệu ứng dụng trên Android hoặc xóa hẳn ứng dụng khỏi thiết bị sẽ xóa dữ liệu cục bộ.

Bạn có thể tắt thống kê sử dụng trong Cài đặt để dừng gửi số liệu sử dụng và báo cáo sự cố mới qua Firebase. Dữ liệu đã gửi được lưu theo [cài đặt lưu giữ của Google Analytics](https://support.google.com/analytics/answer/7667196) và [quy định lưu giữ của Firebase Crashlytics](https://firebase.google.com/support/privacy). Firebase lưu dấu vết sự cố và các mã định danh liên quan trong 90 ngày trước khi bắt đầu xóa khỏi hệ thống. Bạn có thể hỏi BaTip về các tùy chọn xóa dữ liệu đã gửi.

## Liên hệ

Nếu chủ động gửi email hỗ trợ, bạn cung cấp cho BaTip địa chỉ email và nội dung bạn chọn gửi. BaTip dùng thông tin đó để trả lời và xử lý yêu cầu. Bạn có thể gửi câu hỏi về quyền riêng tư hoặc yêu cầu xóa thư hỗ trợ tới [BaTip Support](https://support.batip.app/hi-battery/vi/).

<a id="en"></a>

# Hi Battery Privacy Policy

Updated December 26, 2026.

Hi Battery is a BaTip app for viewing battery and device information, recording charging sessions, and comparing chargers. This policy covers Hi Battery on iOS and Android.

## Data the app uses

The app displays the battery level, charging status, and device information that your operating system provides. It uses this information to record charging sessions while the app is open. Available measurements vary by device and operating system. The app displays your connection type and traffic counters from your device.

On Android, the app can read battery electrical measurements and temperature when the device makes them available. On iOS, the app uses changes in battery level to monitor charging speed and shows the thermal status reported by the system. When reference battery energy is available for your device model or entered by you, the app can estimate power into the battery and label the result as an estimate. You can enter Maximum Capacity to adjust the reference.

Automatic history and alerts work while the app is open. When you start a charging speed test, the app can continue taking battery samples after you lock the screen or switch apps, within the time allowed by the operating system and the test's original deadline. The samples are saved on your device. On supported iPhones, Live Activities display charging information. They do not use server push notifications.

## Storage, collection, and sharing

Charging history, test samples, test names and results, settings, and reference values you enter are stored in the app's private storage on your device. You can use Hi Battery without creating an account.

When you copy results as CSV, the app places a copy on the device clipboard. You choose where to paste or share it and control any copies you take out of the app.

## Sharing usage data and crash reports

If **Settings** shows **Usage analytics**, Hi Battery on iOS and Android enables analytics by default when there is no saved choice. Firebase can receive events from the first time you open the app. You can turn analytics off at any time and continue using the app’s features. Turning analytics off also stops crash reporting. Turning analytics back on enables usage analytics alone.

**Send crash reports** is a separate setting that defaults to off on new installations. You can change it while usage analytics is on. When you upgrade from a version with a single switch, the app keeps your saved choice for both settings. If you had turned sharing off, both stay off.

In older versions with a single **Share usage analytics and crash reports** switch, both services are off by default.

The following services receive data according to the corresponding settings.

- **Google Analytics for Firebase** receives app launch, session, screen view, and interaction events (such as opening a help panel or changing the RAM unit), along with app version, device information, and a random identifier for the app installation. Google Analytics may derive approximate location, such as city or country, from the IP address. On Android, events may include purchase or restore outcomes, Google Play response codes, and details about purchased products such as the product ID, price, and currency.
- **Firebase Crashlytics** receives reports of crashes and recoverable errors. Reports can include stack traces, technical information about the app and device at the time of the error, session details, a diagnostic installation identifier, and some interactions before the error. They may include the operating system, device model, memory, storage, or battery status at the time of the error. The app starts sending crash reports after it is reopened with crash reporting enabled.

BaTip uses this data to understand feature usage, improve stability, and diagnose issues, including purchase errors. The data is encrypted in transit to Google. BaTip has disabled advertising identifier collection and ads personalization in Firebase. Events recorded by Hi Battery in Firebase exclude charging test measurements, test names, values you enter, email addresses, card details, and purchase verification tokens. [Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [How Google uses information](https://policies.google.com/technologies/partner-sites)

## Rewarded ads on Android

In Android versions that include Google AdMob, you can choose to watch an ad to temporarily unlock one item, such as a tab or a theme. You can skip the offer and keep using the free features. When Google confirms the reward, Hi Battery stores the item and its unlock and expiry times on your device. People with full access and iOS users do not see ad offers.

**Your choices.** Before requesting an ad, Hi Battery uses Google's User Messaging Platform (UMP) to check whether a privacy form is needed and show it when required. Where available, you can review or change your choices in **Settings → Privacy → Ad privacy options**. These choices are separate from the Firebase usage analytics and crash reporting setting.

**Ad data.** Hi Battery requests only non-personalized ads when you choose to watch. To serve and measure ads, analyze performance and prevent fraud, the Google Mobile Ads SDK may automatically collect and share the following data with Google and advertising partners.

- Your IP address, which may be used to estimate your approximate location.
- Interactions such as app launches, taps and video views.
- Diagnostics such as crash logs, startup time and energy use.
- Identifiers such as the app set ID and, where applicable, identifiers related to accounts signed in on the device. Hi Battery does not request the Android advertising ID permission (`AD_ID`).

Data is encrypted in transit. Google may use cookies, local storage or identifiers to remember privacy choices, limit how often an ad appears and produce aggregate reports. Hi Battery does not send charging history, battery samples, test names or purchase tokens to AdMob.

[How Google uses data from apps](https://policies.google.com/technologies/partner-sites?hl=en) · [Google Mobile Ads data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=en) · [How Google retains and deletes data](https://policies.google.com/technologies/retention?hl=en)

## Purchases and restores on Google Play

On Android, Google Play handles the one-time purchase and restores previous purchases. Hi Battery receives purchase status and verification data from Google Play. The app verifies the purchase on your device and uses the purchase token to acknowledge it with Google Play. The unlock status and start of the 25-day charging-test trial are stored on your device. Hi Battery does not access card details you enter in Google Play or send purchase verification data to BaTip servers. Google handles payment data under its privacy policy. [Google Privacy Policy](https://policies.google.com/privacy)

## Retention and deletion

Automatic history is kept for up to 400 days within the app's storage limits. Named tests are kept until you delete them. You can delete supported items in the app. Clearing app data on Android or uninstalling the app removes local data.

You can turn off usage analytics in Settings to stop sending new usage analytics and crash reports through Firebase. Previously sent data is retained according to the [Google Analytics retention settings](https://support.google.com/analytics/answer/7667196) and [Firebase Crashlytics retention practices](https://firebase.google.com/support/privacy). Firebase keeps crash stack traces and associated identifiers for 90 days before starting to remove them from its systems. You can ask BaTip about deletion options for previously sent data.

## Contact

When you email support, BaTip receives your email address and the content you choose to send. BaTip uses it to reply and handle your request. Contact [BaTip Support](https://support.batip.app/hi-battery/) with privacy questions or to request deletion of support emails.
