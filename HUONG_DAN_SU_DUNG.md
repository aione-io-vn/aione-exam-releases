# Hướng dẫn sử dụng AIONE EXAM

Áp dụng cho phiên bản 1.0.13. Ảnh minh họa dùng dữ liệu mẫu.

AIONE EXAM tổ chức thi trắc nghiệm trong mạng LAN của trường, tối đa 50 học sinh thi cùng lúc. Máy giáo viên chạy máy chủ. Học sinh chỉ cần trình duyệt, không cần Internet.

## Mục lục

1. [Quy trình nhanh](#1-quy-trình-nhanh)
2. [Cài đặt và khởi động](#2-cài-đặt-và-khởi-động)
3. [Đăng nhập và đổi mật khẩu](#3-đăng-nhập-và-đổi-mật-khẩu)
4. [Cho học sinh truy cập](#4-cho-học-sinh-truy-cập)
5. [Quản lý học sinh](#5-quản-lý-học-sinh)
6. [Soạn và nhập đề Word](#6-soạn-và-nhập-đề-word)
7. [Tạo đợt thi](#7-tạo-đợt-thi)
8. [Giám sát phòng thi](#8-giám-sát-phòng-thi)
9. [Hướng dẫn cho học sinh](#9-hướng-dẫn-cho-học-sinh)
10. [Kết quả và công bố đáp án](#10-kết-quả-và-công-bố-đáp-án)
11. [Cho học sinh làm lại](#11-cho-học-sinh-làm-lại)
12. [Sửa đáp án và chấm lại](#12-sửa-đáp-án-và-chấm-lại)
13. [Nhật ký và cài đặt trường](#13-nhật-ký-và-cài-đặt-trường)
14. [Sao lưu, khôi phục và lưu trữ](#14-sao-lưu-khôi-phục-và-lưu-trữ)
15. [Cập nhật phần mềm](#15-cập-nhật-phần-mềm)
16. [Xử lý sự cố](#16-xử-lý-sự-cố)

## 1. Quy trình nhanh

| Bước | Trang | Việc cần làm |
|---|---|---|
| 1 | Máy chủ | Mở `start.bat` và đăng nhập giáo viên |
| 2 | Học sinh | Nhập danh sách từ Excel |
| 3 | Đề thi | Nhập đề Word, sửa câu lỗi, bấm **Xác nhận đề** |
| 4 | Đợt thi | Chọn đề, lớp, thời lượng rồi bấm **Mở phòng** |
| 5 | Hệ thống | Gửi địa chỉ LAN hoặc mã QR cho học sinh |
| 6 | Đợt thi → Giám sát | Theo dõi, sau đó bấm **Đóng đợt** |
| 7 | Kết quả | Xem điểm, xuất Excel, công bố đáp án khi muốn |

## 2. Cài đặt và khởi động

**Máy chủ cần có:** Windows 10/11 64-bit, cùng mạng LAN với máy học sinh. Node.js và Python đã đi kèm.

1. Tải `AIONE-EXAM-Portable-Windows-x64.zip` tại [trang phát hành](https://github.com/aione-io-vn/aione-exam-releases/releases/latest).
2. Giải nén **toàn bộ** tệp ZIP vào một thư mục ghi được, ví dụ `D:\AIONE-EXAM`. Không chạy trực tiếp trong tệp ZIP.
3. Lần đầu, bấm chuột phải vào `start.bat` và chọn **Run as administrator** để mở cổng tường lửa. Các lần sau nhấp đúp bình thường.
4. Đặt mạng Windows là **Private** hoặc **Domain**. Quy tắc tường lửa không áp dụng cho mạng Public.

Trang giáo viên tự mở trong trình duyệt. Máy chủ thử lần lượt các cổng 80, 8080 và 3000.

- **Giữ cửa sổ máy chủ mở** suốt buổi thi. Tắt chế độ ngủ của máy.
- **Dừng máy chủ:** đóng đợt thi rồi đóng cửa sổ máy chủ.
- **Khởi động lại:** mở lại `start.bat`. Khi đang có đợt thi mở, thao tác này chỉ mở trang giáo viên và không ngắt bài thi.

## 3. Đăng nhập và đổi mật khẩu

![Trang đăng nhập giáo viên](images/01-dang-nhap-giao-vien.png)

- Giáo viên vào `http://<địa chỉ máy chủ>/giaovien`.
- Tài khoản ban đầu là `admin`, mật khẩu `admin123`. Hệ thống bắt buộc đổi mật khẩu ở lần đăng nhập đầu. Hãy đổi trước khi cho học sinh vào mạng.
- Về sau đổi ở **Quản trị → Đổi mật khẩu**. Mật khẩu mới cần ít nhất 8 ký tự và khác mật khẩu cũ. Các trình duyệt khác đang dùng tài khoản này sẽ bị đăng xuất; học sinh đang thi không bị ảnh hưởng.

## 4. Cho học sinh truy cập

Mở **Quản trị → Hệ thống** và xem mục **Địa chỉ dành cho học sinh**. Học sinh quét mã QR hoặc gõ địa chỉ vào trình duyệt, ví dụ `http://192.168.1.10`. Nếu máy có nhiều địa chỉ, chọn địa chỉ thuộc mạng của phòng thi.

Học sinh đăng nhập ở trang chính, **không** thêm `/giaovien`.

## 5. Quản lý học sinh

![Trang quản lý học sinh](images/03-hoc-sinh.png)

Trang **Học sinh** chia hai cột: **Lớp học** bên trái, danh sách học sinh bên phải.

### Lớp học

- Bấm **+** để thêm lớp, có thể ghi năm học. Lớp cũng tự được tạo khi thêm hoặc nhập học sinh với tên lớp mới.
- Chọn một lớp để xem sĩ số, số em đang khóa và các nút:
  - **Sửa lớp:** đổi tên hoặc năm học. Tên mới áp dụng cho học sinh, đợt thi và kết quả cũ của lớp. Cuối năm dùng cách này để lên lớp, ví dụ 11A1 thành 12A1. Nếu tên mới đã có, hãy đổi tên hoặc lưu trữ lớp cũ trước.
  - **Lưu trữ:** dùng cho lớp đã ra trường. Học sinh của lớp bị khóa đăng nhập và lớp được ẩn, điểm cũ vẫn giữ. Không lưu trữ được khi lớp đang dự đợt thi chưa đóng. **Bỏ lưu trữ** mở khóa tất cả học sinh của lớp.
  - **Xóa lớp:** xóa tài khoản của cả lớp. Bài thi đã có được giữ lại.
- Đánh dấu **Hiện lớp đã lưu trữ** để xem lại các lớp đó.

### Nhập từ Excel

1. Bấm **Nhập Excel**. Trong hộp thoại có nút **Tải Excel mẫu**.
2. Tệp gồm bốn cột **Họ tên**, **Tên đăng nhập**, **Mật khẩu**, **Lớp**, tối đa 1.000 học sinh.
   - Tên đăng nhập: 3–30 ký tự, chỉ gồm chữ không dấu, số và các dấu `.` `_` `-`.
   - Mật khẩu: 4–50 ký tự, **bắt buộc**. Học sinh đăng nhập bằng đúng mật khẩu trong tệp; dòng thiếu mật khẩu bị bỏ qua.
   - Đặt ô là dạng **Văn bản** nếu tên đăng nhập hoặc mật khẩu bắt đầu bằng số 0.
3. Đánh dấu **Cập nhật học sinh đã có** nếu muốn đổi họ tên và lớp của các em đã có theo tệp. Mật khẩu của các em này giữ nguyên, ô Mật khẩu có thể để trống.
4. Bấm **Kiểm tra tệp**. Hệ thống cho biết số em thêm mới, cập nhật, không đổi, bị bỏ qua và lý do từng dòng lỗi. **Chưa có gì được lưu ở bước này.**
5. Bấm **Xác nhận nhập**. Không cần tải gì thêm: học sinh đăng nhập ngay bằng mật khẩu trong tệp. Nhập nhầm thì bấm **Hoàn tác lần nhập**.

Hệ thống không lưu mật khẩu dạng đọc được. Hãy giữ tệp Excel gốc; khi học sinh quên mật khẩu thì đặt lại mật khẩu cho em đó.

### Thao tác với học sinh

- **Thêm học sinh**, **Sửa** (biểu tượng bút), **Đặt lại mật khẩu** (biểu tượng chìa khóa) và **Xóa** cho từng em.
- **Thao tác hàng loạt:** đánh dấu các ô ở đầu dòng hoặc ô chọn tất cả, rồi chọn **Chuyển lớp**, **Khóa**, **Mở khóa**, **Đặt lại mật khẩu** hoặc **Xóa**. Đặt lại mật khẩu hàng loạt sẽ tải ngay tệp Excel chứa mật khẩu mới.
- **Xuất danh sách / Xuất lớp:** tải Excel không kèm mật khẩu. Có thể sửa tệp này rồi nhập lại với tùy chọn cập nhật.
- **Hồ sơ học sinh:** bấm vào tên để xem các đợt đã thi, điểm, vi phạm, số lần được làm lại và lần đăng nhập gần nhất.

Xóa học sinh không xóa bài thi đã có: tài khoản bị ẩn và khóa, điểm vẫn còn trong kết quả. Thêm hoặc nhập lại đúng tên đăng nhập đó thì tài khoản được khôi phục với họ tên, lớp và mật khẩu mới, kèm lịch sử thi cũ.

## 6. Soạn và nhập đề Word

![Trang đề thi](images/04-de-thi.png)

### Quy ước soạn đề

Dùng tệp `.docx`, tối đa 25 MB. Cách nhanh nhất là bấm **Tải file Word mẫu** và soạn theo mẫu.

| Phần | Dạng câu | Cách ghi đáp án |
|---|---|---|
| Phần I | Chọn một trong A–D | **Gạch chân** chữ cái của phương án đúng |
| Phần II | Đúng/Sai bốn ý a–d | **Gạch chân** chữ cái của ý Đúng, ý không gạch chân là Sai |
| Phần III | Trả lời bằng số | Ghi `Đáp án: <số>` trong lời giải |

- Dùng tiêu đề `Phần I`, `Phần II`, `Phần III` và ghi `Câu 1.`, `Câu 2.` ở đầu câu.
- Không đặt ký hiệu đáp án trong hộp văn bản (Text Box).
- Hệ thống cũng nhận một số cách soạn khác: `Câu1.`, `Câu 1 -`, số câu do Word tự đánh dạng "Câu 1.", phương án `A:`, tiêu đề `I. TRẮC NGHIỆM…` / `II. …` / `III. …` viết in hoa, và Phần III ghi `Đáp số:` hoặc `ĐS:`, có thể kèm dấu chấm hoặc đơn vị sau số (`Đáp án: 12 cm`).
- Nếu câu Phần I **không có phương án nào gạch chân** mà **đúng một phương án** được tô đậm, tô đỏ hoặc tô nền, hệ thống nhận phương án đó làm đáp án và ghi cảnh báo để giáo viên kiểm tra lại.
- Hình, bảng, công thức và đoạn mã được giữ lại. Học sinh không thấy phần lời giải.

### Nhập và rà soát

1. Chọn tệp rồi bấm **Nhập đề từ Word**. Khung **Kết quả nhập đề** cho biết số câu mỗi phần, các câu cần sửa kèm lý do, và các câu được nhận đáp án từ định dạng. Nếu không nhận được câu nào, thông báo sẽ gợi ý nguyên nhân, ví dụ thiếu chữ "Câu".
2. Chọn từng câu ở cột trái để kiểm tra nội dung và đáp án. Đánh dấu **Chỉ hiện câu lỗi** để tìm nhanh.
3. Sửa câu lỗi rồi bấm **Lưu câu hỏi**.
4. Đặt thời lượng và điểm ở **Cấu hình điểm và thời lượng**, bấm **Lưu cấu hình**. Mặc định:
   - Phần I: 0,25 điểm mỗi câu.
   - Phần II: 0,1 – 0,25 – 0,5 – 1 điểm khi đúng 1 – 2 – 3 – 4 ý. Ý bỏ trống tính là sai.
   - Phần III: 0,25 điểm mỗi câu.
5. Bấm **Xem thử như học sinh** để làm thử.
6. Bấm **Xác nhận đề**. Đề còn câu lỗi thì chưa xác nhận được.

**Đổi tên đề** bất cứ lúc nào, kể cả đề đã dùng để thi: bấm biểu tượng bút trong danh sách đề, hoặc sửa ô Tên đề trong trang chi tiết rồi bấm **Lưu tên**. Tên mới hiện ở đợt thi, kết quả và phòng chờ học sinh; nhật ký ghi lại tên cũ và tên mới. Danh sách đề, đợt thi và kết quả có cột **Ngày tạo**; đợt đã đóng có thêm giờ đóng.

Dùng **Nhân bản đề** khi muốn chỉnh một bản khác mà giữ nguyên đề cũ. Đề đã mở thi không đổi được cấu hình điểm, hãy nhân bản. Đề đã dùng cho đợt thi chỉ xóa được sau khi xóa các đợt đó.

## 7. Tạo đợt thi

![Biểu mẫu đợt thi](images/05-dot-thi.png)

Vào **Đợt thi → Thêm đợt thi**, điền thông tin rồi bấm **Mở phòng**:

| Mục | Ý nghĩa |
|---|---|
| Đề thi áp dụng | Chỉ gồm đề đã xác nhận |
| Lớp được dự thi | Chọn một hoặc nhiều lớp |
| Thời lượng | Tính riêng cho từng học sinh, từ lúc bắt đầu làm bài |
| Hạn chót vào phòng | Để trống nếu không giới hạn |
| Số lần vi phạm tối đa | Vượt số này thì bài tự nộp; nhập 0 để chỉ ghi nhận |
| Chế độ xem kết quả | Ẩn kết quả, chỉ xem điểm, hoặc xem điểm và đáp án |

Mỗi thời điểm chỉ có một đợt đang mở hoặc tạm dừng. Hệ thống tự trộn câu hỏi, phương án Phần I và ý Phần II cho từng học sinh. Mỗi em trong đợt có một mã đề ba chữ số riêng, không trùng với em khác.

### Sửa, mở lại và xóa đợt

- **Sửa** (biểu tượng bút): khi đã có học sinh làm bài, đề và lớp được giữ nguyên. Đợt đã đóng chỉ sửa được tên và chế độ xem kết quả. Giảm thời lượng có thể làm học sinh đã quá giờ bị nộp bài, hệ thống sẽ hỏi lại trước khi lưu.
- **Mở lại:** cho học sinh chưa thi vào thi. Đáp án đang công bố vẫn giữ nguyên; bấm **Ẩn đáp án** nếu cần.
- **Xóa:** chỉ xóa được đợt đã đóng. Bài làm và điểm của đợt bị xóa theo.

## 8. Giám sát phòng thi

![Trang giám sát](images/06-giam-sat.png)

Trong **Đợt thi**, bấm **Giám sát**. Chọn **Dạng lưới** hoặc **Dạng bảng**, tìm theo tên, lọc trạng thái và bật **Âm báo** khi có học sinh nộp bài, vi phạm hoặc mất kết nối.

**Cả phòng**

- **Tạm dừng / Tiếp tục:** đồng hồ và ô trả lời của học sinh bị khóa khi tạm dừng.
- **Cộng giờ cả phòng:** thêm số phút cho mọi học sinh.
- **Thông báo:** gửi tin nhắn đến màn hình học sinh.
- **Đóng đợt:** chốt và chấm tất cả bài đang làm.

**Từng học sinh** (bấm vào thẻ học sinh)

| Nút | Tác dụng |
|---|---|
| Cộng giờ | Thêm phút cho riêng học sinh |
| Nộp hộ | Chốt bài đang làm |
| Đuổi khỏi phòng | Chốt phần đã làm và đưa ra khỏi phòng |
| Mở lại bài | Cho làm **tiếp** bài đã nộp, giữ nguyên câu trả lời |
| Cho làm lại | Cho làm **từ đầu** với đề trộn mới, xem [mục 11](#11-cho-học-sinh-làm-lại) |

Khung chi tiết còn ghi các lần vi phạm (rời cửa sổ, chuyển thẻ, thoát toàn màn hình) và lịch sử kết nối.

## 9. Hướng dẫn cho học sinh

![Phòng chờ](images/07-phong-cho.png)

1. Mở địa chỉ giáo viên cung cấp, đăng nhập bằng tài khoản được phát.
2. Kiểm tra họ tên, lớp và bài thi ở **Phòng chờ**, bấm **Bắt đầu làm bài**. Đồng hồ chạy sau khi đề tải xong.

![Trang làm bài](images/08-lam-bai.png)

3. Chọn câu trả lời. Bài tự lưu, trạng thái hiện ở đầu trang.
   - Phần II: chọn Đúng hoặc Sai cho **từng ý**.
   - Phần III: nhập một số, tối đa 6 ký tự. Dấu phẩy hoặc dấu chấm thập phân đều được, nhưng phải gõ đủ số: `0,5` đúng, còn `,5`, `5,` hoặc `+5` bị chấm sai.
   - Chỉnh **Cỡ chữ** từ 16 đến 24. Bấm vào hình để phóng to.
   - Bấm **Đánh dấu xem lại** với câu chưa chắc. Bấm số câu ở cột phải để chuyển nhanh.
   - Phím tắt: A–D chọn đáp án Phần I, ← → chuyển câu, F đánh dấu.
4. Bấm **Nộp bài**, xem số câu chưa làm rồi bấm **Xác nhận nộp**. Hết giờ hệ thống tự nộp.

**Lưu ý**

- Giữ toàn màn hình và không chuyển sang cửa sổ khác. Nếu thoát toàn màn hình (phím Esc) hoặc chuyển cửa sổ (Alt+Tab), bài thi bị che kín cho đến khi bấm **Quay lại toàn màn hình** hoặc **Tiếp tục làm bài**. Đồng hồ vẫn chạy, mỗi lần đều được ghi nhận và vượt số lần cho phép thì bài tự nộp. Máy không hỗ trợ toàn màn hình (như iPhone) vẫn thi được nhưng bị ghi nhận.
- Mất mạng: cứ làm tiếp, lựa chọn được giữ trên máy và gửi lại khi có mạng. Báo giáo viên nếu quá 1 phút.
- Tải lại trang hoặc máy tắt: đăng nhập lại và bấm **Tiếp tục làm bài**. Đề giữ nguyên và **đồng hồ vẫn chạy**.
- Học sinh quên mật khẩu thì nhờ giáo viên đặt lại.

Các bài đã nộp nằm ở mục **Bài đã làm** trong phòng chờ. Học sinh xem được điểm hoặc đáp án theo chế độ giáo viên chọn. Khi có đợt đang mở dành cho mình, học sinh phải nộp bài đó xong mới xem lại bài cũ.

## 10. Kết quả và công bố đáp án

![Bảng điểm](images/09-ket-qua.png)

Vào **Kết quả**, bấm **Xem kết quả** ở đợt cần xem.

- **Bảng điểm:** hạng, điểm từng phần, thời gian và số vi phạm. Bấm biểu tượng mắt để xem bài, máy in để in bài.
- **Thống kê:** phân phối điểm, tỷ lệ đúng và thời gian làm bài.
- **Xuất Excel:** hai sheet gồm bảng điểm và chi tiết.
- **Tải PDF**, **In cả đợt:** lưu hoặc in kết quả.

### Chế độ công bố

| Chế độ | Học sinh thấy |
|---|---|
| Ẩn kết quả | Không thấy điểm |
| Chỉ xem điểm | Tổng điểm và điểm từng phần |
| Xem điểm và đáp án | Điểm, bài làm và đáp án đúng |

Đáp án **không tự công bố**. Giáo viên bấm **Công bố đáp án** ở trang Đợt thi, hoặc chọn chế độ ở trang Kết quả rồi bấm **Lưu chế độ**, vào **bất cứ lúc nào**, kể cả khi đợt đang mở. Chỉ em **đã nộp bài** mới thấy đáp án; em đang thi không nhận được đáp án. Nếu còn em đang làm bài, hộp xác nhận báo số em đó, vì em nộp trước có thể chuyển đáp án cho bạn. Bấm **Ẩn đáp án** để thu lại. Nếu lớp khác còn thi cùng đề, hãy chờ các lớp thi xong mới công bố. Khi đáp án đang công bố, nút **Cho làm lại** nhắc rằng em đó có thể đã xem đáp án.

## 11. Cho học sinh làm lại

![Chi tiết bài làm](images/10-chi-tiet-bai-lam.png)

1. Nếu đợt đã đóng, vào **Đợt thi** và bấm **Mở lại**.
2. Bấm **Cho làm lại** ở Chi tiết bài làm (trang Kết quả) hoặc ở khung chi tiết trong Giám sát, rồi xác nhận.
3. Học sinh trở về phòng chờ, làm lại từ đầu với đề trộn mới và đủ thời gian.

Bài cũ được lưu ở mục **Bài cũ đã cho làm lại** để so sánh điểm cũ và điểm mới. Bài cũ không tính vào bảng điểm, thống kê, tệp xuất và học sinh không thấy. Thao tác áp dụng cho từng học sinh và cần còn trong hạn chót vào phòng.

## 12. Sửa đáp án và chấm lại

Vào **Kết quả → Xem kết quả → Chấm lại**:

1. Chọn câu hỏi, sửa đáp án rồi bấm **Lưu đáp án**, hoặc chọn **Cho điểm tất cả** nếu câu hỏi bị sai.
2. Bấm **Chấm lại đợt**. Điểm đã chốt chỉ đổi sau bước này.

**Lịch sử chấm lại** ghi điểm trước và sau của từng học sinh.

## 13. Nhật ký và cài đặt trường

- **Nhật ký:** lọc theo đợt, thao tác hoặc mã lượt thi. **Xuất trang nhật ký** tải trang đang xem dưới dạng Excel.
- **Cài đặt:** đặt tên trường (tối đa 100 ký tự) và logo PNG, JPEG hoặc WebP (tối đa 500 KB). Khung xem trước hiện tên và logo đang áp dụng.

![Trang cài đặt](images/11-cai-dat.png)

## 14. Sao lưu, khôi phục và lưu trữ

Tất cả ở **Quản trị → Hệ thống**.

- **Tự động:** khi khởi động, khi đóng đợt và mỗi 5 phút lúc có đợt đang mở hoặc tạm dừng. Hệ thống giữ 10 bản gần nhất.
- **Sao lưu ngay:** tạo thêm một bản.
- **Khôi phục:** đóng đợt thi, chọn bản sao, nhập mật khẩu giáo viên. Dữ liệu hiện tại được sao lưu trước. Máy chủ khởi động lại và mọi người đăng nhập lại.
- **Lưu trữ năm học:** **Tải tệp ZIP** gồm cơ sở dữ liệu, Excel tổng hợp và tệp đã tải lên. Tải ZIP trước khi xóa đợt thi cũ.

Dữ liệu nằm trong thư mục `data`. Hãy định kỳ chép thư mục này sang ổ khác khi máy chủ đã dừng.

## 15. Cập nhật phần mềm

- Khi có Internet, máy chủ kiểm tra bản mới lúc chạy và mỗi 15 phút. Bản tải về được kiểm tra chữ ký trước khi cài.
- Cài bằng nút **Cập nhật ngay** trong **Hệ thống**, hoặc để tự cài ở lần mở `start.bat` kế tiếp. Cần đóng mọi đợt thi trước.
- Dữ liệu được sao lưu trước khi cài. Nếu bản mới không khởi động được, hệ thống quay về bản cũ.
- Sau khi cập nhật, nhấn **Ctrl+F5** một lần trên trình duyệt.

**Cập nhật thủ công:** dừng máy chủ, chép thư mục `data` ra nơi an toàn, giải nén bản mới vào thư mục mới rồi chuyển `data` cũ sang.

> Bản 1.0.11 nâng cơ sở dữ liệu lên phiên bản 5. Sau khi nâng, các bản cũ hơn không mở được dữ liệu này. Hãy sao lưu trước khi nâng.

## 16. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Học sinh không mở được trang | Kiểm tra cùng mạng LAN, mạng Windows là Private, đã chạy `start.bat` bằng quyền quản trị một lần. Thử địa chỉ khác trong Hệ thống, kèm cổng nếu có |
| Cùng Wi-Fi nhưng vẫn không vào được | Tắt chế độ cô lập thiết bị (AP/client isolation) trên bộ phát |
| Học sinh không thấy đợt thi | Kiểm tra lớp của học sinh, trạng thái đợt và hạn chót vào phòng |
| Học sinh không đăng nhập được | Vào Học sinh để đặt lại mật khẩu hoặc mở khóa tài khoản |
| Trang giáo viên báo đăng nhập quá nhiều lần | Chờ tối đa 5 phút rồi thử lại. Học sinh không bị giới hạn số lần đăng nhập |
| Không nhập được Word hoặc Excel | Kiểm tra **Bộ đọc Word và Excel** ở Hệ thống, đúng đuôi `.docx` / `.xlsx`, đúng dung lượng |
| Không xác nhận được đề | Đánh dấu **Chỉ hiện câu lỗi** và sửa các câu còn lại |
| Không bấm được Thêm đợt thi | Đóng đợt đang mở hoặc tạm dừng trước |
| Nút Cho làm lại bị khóa | Vào Đợt thi bấm **Mở lại** |
| Máy chủ bị tắt giữa giờ | Mở lại `start.bat`. Học sinh đăng nhập lại và bấm **Tiếp tục làm bài**, giáo viên cộng giờ nếu cần |
| Giao diện hiển thị lạ sau cập nhật | Nhấn **Ctrl+F5** |
