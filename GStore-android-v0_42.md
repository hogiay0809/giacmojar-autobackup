# G Store Android (trước là Giấc Mơ JAR): bàn giao (30/12/2026)

## QUY TẮC BẮT BUỘC
**Mỗi lần gửi file phải gửi kèm file bàn giao (handoff) đã cập nhật, đặt tên trùng với file chính.**

## QUY TẮC TÊN FILE VÀ ĐÓNG GÓI
- File mã nguồn: GStore-android-v<số>.zip (vd GStore-android-v0_21.zip), chứa TOÀN BỘ mã; zip "file sửa" không build được.
- File bàn giao đặt trùng tên: GStore-android-v<số>.md.
- Cần .github/workflows/main.yml bản mới (nhận tên GStore-). Không đổi tên file main.yml.
- versionName = VERSION trong apply.py; versionCode = 100 + số lượt build GitHub.

## Bản 0.42 (30/12/2026)
- Khung tài khoản: thêm khoảng hở 8dp giữa "Chơi game của bạn" và "Yêu cầu game" (và trên nút "Dọn game đã tải").
- Bản 0.41 đã build và chạy trên điện thoại (theo ảnh chụp). Bản 0.42 CHƯA build.

## Bản 0.41 (30/12/2026)
- Ô tìm kiếm có nút ✕ (chỉ hiện khi đã nhập): xóa hết chữ, đóng bàn phím, trở lại trang chủ.
- CHƯA biên dịch, CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.40 (30/12/2026)
- Nút Lọc có biểu tượng phễu (đổi màu khi đang lọc).
- Để ô tìm kiếm không quá hẹp, chữ "G Store" chỉ hiện từ màn 400dp.
- CHƯA biên dịch, CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.39 (30/12/2026)
- Cân lại đầu trang theo góp ý: logo 44dp, ảnh đại diện / nút tài khoản 42dp, chữ "G Store" hiện từ màn 360dp, ô tìm kiếm chỉ lấy phần còn lại (gợi ý "Tìm game...").
- CHƯA biên dịch, CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.38 (30/12/2026)
- Trang chủ: đầu trang một hàng (logo, ô tìm kiếm, Lọc, tài khoản), nền tối hơn, có vạch dưới, tràn sát mép. Chữ "G Store" chỉ hiện khi màn rộng từ 560dp (xoay ngang, máy bảng).
- Bỏ dòng "KHO LƯU TRỮ GAME JAVA" ở app và ô sửa dòng đó trong "Nội dung trang chủ" của app. Bấm Lưu sẽ gửi a="" lên web.
- CHƯA sửa mã web (phiên này không có): web và trang quản trị web có thể còn dòng này; "Về mặc định" sẽ làm web hiện lại.
- CHƯA biên dịch, CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.37 (30/12/2026)
- Trang chủ app có khối tiêu đề + mô tả như web (Hero.java, lấy config.hero trong api/bootstrap; không có nút bấm màu cam). Mô tả hiện 3 dòng, chạm để đọc hết. Chỉ hiện ở trang 1, không tìm kiếm/lọc.
- Trang chủ app cuộn cả trang (giới thiệu, chơi gần đây, bảng điểm, lưới game) để khối mới không ép lưới game; ô tìm kiếm và phân trang đứng yên.
- Trang quản trị: mục mới "Nội dung trang chủ" (sửa 2 dòng tiêu đề và mô tả, Lưu, Về mặc định). Dùng PUT api/admin/config có sẵn, web không phải sửa. Sửa một nơi, cả web và app đổi.
- Chân trang, khối Hỏi đáp: chưa đưa vào app.
- Mã mới/sửa biên dịch không báo lỗi với Android SDK 23 (các lỗi còn lại là do thiếu thư viện ngoài); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.36 (30/12/2026)
- "Chơi gần đây": có lại viền đổi màu (2dp), ảnh phủ kín phần trong (thay ghi chú bỏ hiệu ứng ở 0.35).
- Chỉ hiện ở trang chủ: trang 1, không tìm kiếm, không lọc thể loại/ngôn ngữ (đổi cách sắp xếp vẫn hiện).
- Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.35 (30/12/2026)
- "Chơi gần đây": ảnh phủ kín ô bo góc (CENTER_CROP, bỏ viền đệm). Bỏ hiệu ứng đổi màu nền (bản 0.17) vì ảnh che hết; nền màu tĩnh chỉ thấy khi đang tải hoặc không có ảnh.
- Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.34 (30/12/2026)
- Library.java (mới): chỉ giữ 10 game kho chơi gần nhất; dọn mỗi lần mở game, kèm bản chơi thử. Máy đang có hơn 10 game sẽ bị dọn ở lần chơi tiếp theo.
- Khung tài khoản (mọi người, kể cả khách và quản trị): nút "Dọn game đã tải (số game, MB)", có hỏi lại; chỉ hiện khi có game đã tải.
- Chỉ xóa file game; save, cấu hình và game tự thêm giữ nguyên. Game đã bị dọn cần mạng để tải lại.
- Đã thử Library bằng java trên máy tính. Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.33 (30/12/2026)
- Khung tài khoản (thành viên): nút "Trong máy" đổi thành "Chơi game của bạn", mỗi nút một hàng. Quản trị vẫn không có nút này.
- Màn đó (MainActivity của J2ME-Loader): tiêu đề "Game của bạn", màu theo G Store, luôn dùng theme tối (apply.py sửa colors.xml, styles.xml). Theme chung nên màn cấu hình, chọn file, hộp thoại cũng đổi màu. Bố cục giữ nguyên.
- apply.py đã chạy được trên đúng bản J2ME-Loader ghim. CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.32 (30/12/2026)
- Khung tài khoản của quản trị: bỏ Trong máy, Yêu cầu game, Duyệt game thành viên (duyệt ở Trang quản trị). Thành viên giữ nguyên. Lưu ý: quản trị không còn lối vào "Trong máy".
- Trang quản trị: hiện ngay (không chờ máy chủ); lưu dữ liệu lần trước ở cacheDir (admin_*.json), tải bản mới ở nền; số game chờ duyệt gọi song song. Dòng trạng thái ghi số giây và số KB của api/admin/data; lỗi thì chạm để thử lại.
- Chỉ sửa phía app. api/admin/data vẫn trả toàn bộ dữ liệu trong 1 lần: muốn tải thật nhanh cần sửa web (tách tổng quan / phân trang kho game). CHƯA có mã web mới nhất trong phiên này nên chưa đo, chưa sửa.
- Lần mở đầu tiên (chưa có bản lưu) các số và danh sách vẫn phải chờ tải.
- Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.31 (30/12/2026)
- AdminActivity làm lại: trang tổng quan (số game, lượt chơi, lượt tải; Cần xử lý có số đang chờ: duyệt game, báo lỗi, yêu cầu, game thiếu file; Quản lý: kho game, thể loại, bình luận, cài đặt). Nút ← về tổng quan.
- Thao tác thành nút trên từng thẻ, có hỏi lại khi xóa/duyệt; lọc: Thiếu file, Chưa phân loại, yêu cầu/báo lỗi theo trạng thái; "Xem thêm" mỗi lần 30.
- Web không đổi (dùng api/admin sẵn có). Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.30 (30/12/2026)
- Pad: bảng "Cài đặt phím" (nút ⌨) làm lại, mỗi mục có chú thích: ẩn/hiện dãy số 1-9 (ẩn thì phím còn lại đẩy lên 40), cỡ phím, xóa (ẩn) phím đang chọn, danh sách phím đã xóa để hiện lại, Mặc định / Hủy / Lưu.
- Rung nhẹ 15 ms khi bấm phím.
- Phím ẩn lưu là [0,0,0], dãy số ẩn là "nums"; dùng api/me/pad cũ nên web không đổi.
- Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.29 (30/12/2026)
- Đồng bộ tiến trình game theo tài khoản Google (SaveSync.java, Saves.java): tải save mới nhất trước khi mở game; quay lại kho sau khi thoát thì gửi save vừa đổi.
- Lưu ở api/me/saves, khóa "app_<id>". Không dùng chung với save chơi trên web (khác định dạng). Web không đổi.
- Chỉ lưu được những gì game tự ghi (RMS): game không tự lưu khi thoát thì không nhớ được vị trí.
- Đã thử SaveSync với máy chủ PHP (12 tình huống đạt: gửi, tải máy khác, đổi tài khoản, không ghi đè khi đang chơi).
- Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.
- Trình duyệt web sẽ tải kèm các bản lưu "app_" (không dùng tới). Giới hạn chung 200 game/tài khoản.

## Bản 0.28 (30/12/2026)
- Khung tài khoản: nút Đăng game / Duyệt game thành viên nổi bật (cam vàng, rộng hết khung, cao 56dp, chữ đậm).
- Web không đổi. Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Bản 0.27 (30/12/2026)
- LoginActivity: Trong máy, Yêu cầu game, Đăng game / Duyệt game chỉ hiện khi đã đăng nhập (Google hoặc quản trị).
- Khung đăng nhập: ô tài khoản, mật khẩu hiện sẵn (bỏ nút 🔑); bỏ nút Cài đặt của khách; quản trị vẫn có "Trang quản trị".
- Nút Google: nền trắng, có icon (drawable-nodpi/gmj_google.png, lấy từ bộ devicon 2.18.0, giấy phép MIT; logo là thương hiệu của Google).
- Web không đổi. Java biên dịch được (thư viện ngoài khai báo giả); CHƯA build APK, CHƯA chạy trên điện thoại.

## Kiểm tra bản 0.26 (30/12/2026, không đổi mã)
- PHP 8.3: mọi file .php trong nen.zip qua php -l.
- Java: toàn bộ 0.26 biên dịch được với Android SDK 23; thư viện J2ME-Loader, dx, zip4j, rx là khai báo giả.
- Chạy web thử trên máy chủ PHP, gọi bằng Api.java: đăng game (khách bị chặn, file sai, quá 5 MB, giới hạn 5 game), icon/dung lượng/giờ gửi, tải file chơi thử, duyệt, từ chối, game đã duyệt tải về đúng. Tất cả đạt. test/ApiTest.java cũng đạt.
- CHƯA build APK (không tải được J2ME-Loader và thư viện), CHƯA chạy trên điện thoại.
- Máy chủ thử phải có sẵn thư mục jar/, thiếu thì bấm Duyệt báo "Không chép được file vào kho".
- nen.zip có thư mục thừa web/ (trùng app/lib.php, app/routes.php) và android/ (mã cũ 0.19).

## Bản 0.26 (30/12/2026)
- Danh sách game đã gửi / chờ duyệt: icon lấy từ .jar, dung lượng, ngày giờ gửi.
- Web: app/uploads.php trả thêm icon (gstore-web-v0_26.zip).
- Chưa biên dịch, chưa kiểm tra PHP, chưa chạy thử.

## Bản 0.25 (30/12/2026)
- Màn đăng game: khung hướng dẫn về ảnh game (tự chụp khi có người chơi, gửi khi thoát game); nhắc lại trong hộp cảm ơn.
- Web không đổi. Chưa biên dịch, chưa chạy thử.

## Bản 0.24 (30/12/2026)
- UploadActivity: bố cục theo bước (chọn file, thông tin, gửi, game đã gửi); thanh tiến độ tải lên; hộp cảm ơn + báo chờ duyệt; trạng thái có màu.
- Web không đổi (vẫn dùng gstore-web-v0_23.zip).
- Chưa biên dịch, chưa chạy thử.

## Bản 0.23 (30/12/2026)
- Quản trị có nút "Chơi thử" ở màn Duyệt game (PlayBridge.test, thư mục gmj_test_<id>).
- Web: app/uploads.php thêm GET api/admin/uploads/{id}/jar (chỉ quản trị). Phải chép bản mới.
- Chưa biên dịch APK, chưa kiểm tra PHP, chưa chạy thử.

## Bản 0.22 (30/12/2026)
- Thành viên đăng game trong app (UploadActivity, nút trong khung tài khoản). Quản trị duyệt / từ chối cũng tại đó.
- File .jar tối đa 5 MB, mỗi người tối đa 5 game chờ duyệt; thành viên thấy trạng thái.
- Web BẮT BUỘC: app/uploads.php (mới) và 1 dòng require trong index.php (gstore-web-v0_22.zip). Không đổi CSDL; file chờ duyệt ở DATA_DIR/pending.
- Chưa biên dịch APK, chưa kiểm tra PHP, chưa chạy thử.

## Bản 0.21 (30/12/2026)
- Tên app: G Store (tên gói com.giacmojar.app, khóa ký giữ nguyên).
- Icon/logo mới (drawable-nodpi/gmj_icon.png, 512x512, đã cắt viền đen, nền trong suốt).
- Chữ đầu trang kho và thông báo cập nhật đổi thành G Store. Màn chào khi chơi vẫn ghi giacmojar.com. Web không đổi.
- Chưa biên dịch, chưa chạy trên điện thoại.

## Bản 0.20 (30/12/2026)
- Trang chi tiết: vòng xoay "Đang tải..." giữa màn hình; tam giác nút Báo lỗi màu đỏ.
- Danh sách phiên bản trong app: tên game thay cho nhà phát hành (xử lý trong app, versionLabel(); không sửa web, dùng tên game của trang đang xem).
- Chưa biên dịch APK, chưa kiểm tra PHP, chưa chạy trên điện thoại.

## Bản 0.19 (30/12/2026)
- DetailActivity.bug(): khung Báo lỗi mới (bo góc, 4 nút chọn loại lỗi, ô mô tả nhiều dòng).
- Pad: hàng số 1-9 hiện mặc định; bỏ nút ⋯. Admin có nút 📷 (chụp bìa, trước nằm trong ⋯).
- Pad: nút ⌨ sửa phím: kéo để di chuyển (trong khung bàn phím, cụm mũi tên đi cùng nhau), −/+ đổi cỡ 60-180% (chưa chọn phím = tất cả), Reset, Hủy, Xong.
- Đồng bộ theo tài khoản: GET/PUT api/me/pad, bản sửa mới hơn thắng. Lưu trong máy ở prefs gmj_pad.
- Web: app/routes.php (2 route), app/lib.php (SCHEMA_VERSION 11, cột users.pad). PHẢI chép lên web thì mới đồng bộ được.
- Chưa biên dịch, chưa kiểm tra cú pháp PHP (máy làm việc không có javac/php), chưa chạy trên điện thoại.

## Lịch sử trước đó

## Hiện trạng: bản 0.16 (mã nguồn). Mục bản 0.15:
- StoreActivity.java: đầu trang gọn (logo, tên, tài khoản, ⋯), nút Lọc mở bảng ở đáy, 2 bảng điểm game/file, dòng trạng thái chỉ hiện khi tải/lỗi/tìm/lọc.
- Ui.java: phân trang mới ‹ 1 … p … cuối ›, bấm … nhập số trang (trang quản trị dùng chung). Thêm Ui.raised.
- apply.py: VERSION = 0.15.

## Bản 0.16
- Khung tài khoản: ảnh và thông tin 2 cột; thêm Trong máy, Yêu cầu game, số phiên bản (cả khách và quản trị). Bỏ nút ⋯.
- Yêu cầu game: xếp theo bình chọn, nút mở website. CHƯA gửi/bình chọn trong app: cần mã PHP xử lý api/requests.
- Đăng nhập Google trong app đã chạy trên máy (ảnh chụp bản 0.15).

## Bản 0.17
- RequestsActivity viết lại: gửi (POST api/requests {n,lang,note}), bình chọn (POST api/requests/vote {n}), tìm, lọc trạng thái, sắp xếp. Bỏ nút mở web. Web không phải sửa.
- "Chơi gần đây": tiêu đề đậm, nền ô gradient đổi màu 12 giây một vòng.
- Đã có mã web (giacmo.zip). Mục "CHƯA gửi/bình chọn" và "Zip không có mã PHP" bên dưới/trên đã xong.

## Bản 0.18
- Nút "Xóa lịch sử" có viền bo tròn như demo.

## Đã kiểm tra
- StoreActivity, Ui và các lớp liên quan biên dịch được với Android SDK 23 (dùng khai báo giả cho vài lớp).
- CHƯA build APK, CHƯA chạy trên điện thoại.

## Cần thử trên máy
- Màn hình hẹp và cỡ chữ lớn: thanh tên, bảng điểm, phân trang.
- Bảng lọc, menu ⋯, "Lọc (n)", nhảy trang.

## Còn tồn (chưa sửa)
- Updater gọi GitHub không token: cần repo phát hành công khai (APK_REPO, APK_TOKEN).
- README còn ghi bản 0.1; Api.java và DetailActivity.java ghi cứng "0.1".
- Zip không có mã PHP, chưa kiểm tra endpoint đăng nhập app và api/me/recent.

