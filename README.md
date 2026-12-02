# BÀI TẬP LỚN HỌC PHẦN: LẬP TRÌNH WEB

# Giảng viên hướng dẫn: Thầy Đỗ Duy Cốp

# Trường Đại học Kỹ thuật Công nghiệp - Đại học Thái Nguyên (TNUT)

# THÔNG TIN SINH VIÊN VÀ ĐỊNH DANH DỰ ÁN

**Họ và tên sinh viên:**  NGÔ THỊ HIỀN

**Mã sinh viên (MSSV):** K225480106014

**Lớp:** K58.KTP

**Tên tài khoản GitHub / Thư mục gốc dự án:** BTL_Web_NgoThiHien_k225480106014
**Địa chỉ Tên miền phụ (Sub-domain) triển khai thực tế qua Cloudflare Tunnel**

**Website 1 (Tích hợp API):** https://web1.[ten-mien-cua-ban]

**Website 2 (Trang tĩnh độc lập):** https://web2.[ten-mien-cua-ban]

TỔNG QUAN QUY CÁCH CẤU TRÚC THƯ MỤC DỰ ÁN (ROOT)

Toàn bộ mã nguồn, tệp cấu hình điều phối, dữ liệu API và hình ảnh minh chứng được lưu trữ thống nhất tại thư mục gốc của kho lưu trữ (Repository GitHub):

BTL_Web_[MSSV_HoTen]/
├── docker-compose.yml          # Tệp khai báo và điều phối đa dịch vụ Microservices
├── nginx/
│   └── conf.d/
│       └── default.conf        # Cấu hình Virtual Host (Multi-domain) & Reverse Proxy
├── web1/
│   └── index.html              # Frontend Website 1 (Tích hợp Fetch API Node-RED)
├── web2/
│   └── index.html              # Frontend Website 2 (Trang tĩnh độc lập)
├── nodered/
│   └── flows.json              # Luồng dữ liệu Backend RESTful API của Node-RED
├── images/                     # Thư mục lưu trữ ảnh chụp toàn màn hình (Full-screen)
│   ├── 01_docker_ps_full.png   # Minh chứng chạy 5 container Docker
│   ├── 02_nginx_config.png     # Minh chứng tệp cấu hình nginx.conf
│   ├── 03_web1_domain_full.png # Minh chứng Web 1 trên tên miền thật qua Tunnel
│   ├── 04_web2_domain_full.png # Minh chứng Web 2 trên tên miền thật qua Tunnel
│   ├── 05_nodered_flow.png     # Minh chứng thiết kế luồng API trên Node-RED
│   └── 06_api_result_full.png  # Minh chứng gọi và hiển thị dữ liệu JSON thành công
└── README.md                   # Tệp báo cáo tổng hợp Markdown

 
 
 
 # CHƯƠNG 1 : GIỚI THIỆU VỀ MÔN HỌC
# 1. Giới thiệu chung về môn học
Môn Lập trình web là một trong những môn học thực hành quan trọng giúp người học hiểu cách xây dựng và vận hành một hệ thống web hoàn chỉnh. Trước đây khi nhắc tới làm web, nhiều người thường chỉ nghĩ đến việc viết vài trang giao diện HTML, chỉnh sửa màu sắc bằng CSS rồi mở xem trực tiếp trên máy cá nhân. Tuy nhiên, trong thực tế, để một trang web hoặc một dịch vụ web có thể hoạt động ổn định, dễ quản lý và phục vụ người dùng, phía sau đó là cả một quy trình tổ chức mã nguồn, cấu hình máy chủ web, lưu trữ dữ liệu và kết nối mạng.

Trong quá trình học môn Lập trình web, người học được tiếp cận dần từ những bước cơ bản nhất cho tới các thao tác triển khai trên môi trường hệ điều hành thực tế. Cụ thể, môn học giúp rèn luyện cách tạo và trình bày nội dung cho các trang web khác nhau, cách sắp xếp thư mục dự án sao cho gọn gàng, dễ tìm và dễ mở rộng khi cần thêm chức năng mới. Bên cạnh phần hiển thị nội dung cho người xem, người học còn làm quen với việc lưu trữ và quản lý dữ liệu bằng hệ quản trị cơ sở dữ liệu quan hệ, sử dụng công cụ quản trị trực quan trên trình duyệt để thao tác với bảng và dữ liệu thuận tiện hơn, cũng như tìm hiểu cách thiết kế luồng xử lý tự động hóa để kết nối các thành phần với nhau.

Một điểm rất thực tế của môn học là gắn việc làm web với cấu hình web server và triển khai dịch vụ qua container trên môi trường Linux. Thay vì chỉ chạy rời rạc từng phần, việc cấu hình máy chủ web để điều hướng đúng đường dẫn hoặc tên miền tới từng website, kết hợp đóng gói các dịch vụ thành từng cụm chạy chung mạng nội bộ và giữ dữ liệu ổn định khi khởi động lại giúp người học hình dung rõ hơn cách một hệ thống vận hành ngoài thực tế. Ngoài ra, việc đưa dịch vụ ra ngoài thông qua đường hầm kết nối và lưu trữ mã nguồn cùng tài liệu trên GitHub cũng giúp rèn thói quen làm việc có hệ thống, dễ theo dõi lịch sử thay đổi và thuận tiện khi tổng hợp thành báo cáo.

# 2. Mục tiêu và phạm vi thực hiện bài tập lớn
Ở bài tập lớn lần này, toàn bộ quá trình triển khai được thực hiện trên môi trường máy ảo Ubuntu với các nội dung và cấu hình gắn với thông tin cá nhân để phục vụ việc thực hành và kiểm thử. Mục tiêu chính là xây dựng được một hệ thống làm việc hoàn chỉnh gồm các trang web riêng biệt, máy chủ web điều hướng đường dẫn, cơ sở dữ liệu, công cụ quản trị dữ liệu, công cụ lập trình luồng và thành phần kết nối ra bên ngoài cùng chạy trên một cấu trúc thống nhất.

Phạm vi của bài tập lớn xoay quanh việc tổ chức thư mục dự án theo tên định danh rõ ràng, tạo nội dung hiển thị cho từng website để kiểm tra khả năng truy cập, viết file cấu hình cho web server và cấu hình các dịch vụ bằng Docker Compose. Bên cạnh đó, quá trình làm bài cũng bao gồm việc kiểm tra trạng thái hoạt động của từng dịch vụ, mở trang trên trình duyệt để xác nhận kết quả thực tế và lưu lại các hình ảnh minh chứng cho từng bước đã làm.

# 3. Cấu trúc thư mục và tổ chức dự án
Khi làm một dự án có nhiều file cấu hình, trang web và tài liệu đi kèm, việc chia thư mục rõ ràng ngay từ đầu giúp tránh nhầm lẫn và tiết kiệm rất nhiều thời gian khi chỉnh sửa. Thay vì để mọi thứ nằm lẫn lộn trong một chỗ, các thành phần của bài tập lớn được tách riêng theo từng chức năng cụ thể để dễ quản lý cũng như dễ kiểm tra khi có lỗi xảy ra.

Trong dự án, phần nội dung của từng website được đặt ở các thư mục riêng, phần cấu hình máy chủ web được tách riêng để dễ chỉnh sửa đường dẫn điều hướng, phần liên quan đến đường hầm kết nối được đặt ở khu vực riêng và phần ảnh chụp màn hình quá trình làm được gom vào một thư mục riêng phục vụ viết báo cáo. Cách tổ chức như vậy giúp người làm nhìn vào cấu trúc thư mục là nắm được ngay từng phần nằm ở đâu, đồng thời thuận tiện khi tải mã nguồn lên GitHub hoặc chia sẻ cho người khác xem lại.

# 4. Quá trình cấu hình và triển khai hệ thống
Quá trình triển khai hệ thống không diễn ra suôn sẻ ngay từ thao tác đầu tiên mà đi qua nhiều bước kiểm tra và điều chỉnh thực tế. Ban đầu là việc tạo cây thư mục và soạn nội dung cho các trang web cũng như các file cấu hình, sau đó khởi động dịch vụ và đưa các thành phần vào hoạt động thông qua Docker Compose.

Trong lúc thực hiện trên máy ảo Ubuntu, có nhiều tình huống thực tế phát sinh như dịch vụ nền chưa bật, lệnh dán vào cửa sổ dòng lệnh bị dính ký tự lạ hoặc tên dịch vụ bị trùng với phần đã tạo từ lần chạy trước. Mỗi lần gặp lỗi như vậy đều buộc phải kiểm tra lại trạng thái, dọn dẹp phần bị trùng hoặc chạy lại đúng lệnh ở đúng thư mục. Chính quá trình xử lý từng lỗi nhỏ này giúp hiểu rõ hơn cách các dịch vụ liên kết với nhau và cách theo dõi hoạt động của hệ thống thay vì chỉ làm theo mẫu có sẵn.

# 5. Kiểm thử và đánh giá kết quả
Sau khi các dịch vụ được khởi chạy xong, bước quan trọng tiếp theo là kiểm tra lại trạng thái hoạt động và mở trực tiếp trên trình duyệt để xem kết quả hiển thị thực tế. Việc kiểm thử giúp xác nhận xem đường dẫn của từng trang web có mở đúng nội dung hay không, các dịch vụ có chạy ổn định hay bị dừng giữa chừng, và các thành phần phụ trợ có sẵn sàng hoạt động hay không.

Nhìn chung, qua từng bước từ tạo cấu trúc thư mục, viết trang cho các website, thiết lập cấu hình điều hướng, khởi chạy các dịch vụ bằng Docker Compose cho đến kiểm tra kết quả trên trình duyệt và xử lý các lỗi phát sinh trong lúc thao tác, bài tập lớn không chỉ giúp củng cố kiến thức đã học trên lớp mà còn rèn tính kiên nhẫn, khả năng quan sát lỗi và kỹ năng tự khắc phục sự cố khi làm việc với hệ thống. Dù trong quá trình làm vẫn còn những chỗ cần tiếp tục hoàn thiện thêm khi mở rộng thực tế, hệ thống hiện tại đã đáp ứng được yêu cầu thực hành và kiểm thử của bài tập lớn.
# CHƯƠNG 2 : TỔNG HỢP CÁC BÀI TẬP KẾT THỤC HỌC PHẦN 
