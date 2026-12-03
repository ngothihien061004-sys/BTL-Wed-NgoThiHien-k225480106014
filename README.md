# BÀI TẬP LỚN HỌC PHẦN: LẬP TRÌNH WEB

# Giảng viên hướng dẫn: Thầy Đỗ Duy Cốp

# Trường Đại học Kỹ thuật Công nghiệp - Đại học Thái Nguyên (TNUT)

# THÔNG TIN SINH VIÊN VÀ ĐỊNH DANH DỰ ÁN

**Họ và tên sinh viên:**  NGÔ THỊ HIỀN

**Mã sinh viên (MSSV):** K225480106014

**Lớp:** K58.KTP

**Tên tài khoản GitHub / Thư mục gốc dự án:** BTL_Web_NgoThiHien_k225480106014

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
# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)
# I. Cơ sở lý thuyết chi tiết 
1.1. Công nghệ Ảo hóa và Hệ điều hành Linux Server
Ảo hóa phần cứng (Hardware Virtualization): Công nghệ cho phép chia sẻ tài nguyên vật lý (CPU, RAM, Ổ đĩa, Card mạng) của một máy chủ vật lý (Host Machine) thành nhiều môi trường máy tính ảo độc lập (Guest Machine) thông qua lớp phần mềm quản lý Hypervisor.

- Hypervisor Type 2 (Hosted): Chạy trên nền hệ điều hành chủ như Windows/macOS.Các phần mềm phổ biến gồm VMware Workstation, Oracle VirtualBox.
 
-  WSL2 (Windows Subsystem for Linux 2): Sử dụng công nghệ ảo hóa Hyper-V nhẹ tích hợp trực tiếp trong nhân Windows, mang lại hiệu năng truy xuất gần như máy thật và tương thích hoàn hảo với hệ sinh thái Docker.

Hệ điều hành Linux (Ubuntu Server/Desktop): Được lựa chọn làm hạ tầng nền tảng nhờ tính bảo mật vượt trội, quản lý tài nguyên linh hoạt thông qua dòng lệnh (CLI), cơ chế phân quyền chặt chẽ ($POSIX$), và hỗ trợ mặc định tốt nhất cho Docker Engine.
# 1.2. Công nghệ Đóng gói ứng dụng (Containerization) với Docker
Khác biệt cốt lõi giữa Máy ảo (VM) và Container:

- Máy ảo (VM): Mỗi VM phải chạy một hệ điều hành khách đầy đủ (Guest OS), tiêu tốn lượng lớn dung lượng đĩa và bộ nhớ RAM, thời gian khởi động lâu.

- Docker Container: Đóng gói ứng dụng cùng các thư viện phụ thuộc nhưng chia sẻ chung nhân (Kernel) của Hệ điều hành Linux chủ. Nhờ đó, container khởi động chỉ trong vài giây, kích thước nhẹ, cô lập hoàn toàn môi trường và hoạt động đồng nhất ở mọi hạ tầng.
Các thành phần cơ bản trong Docker:

- Docker Image: Tệp mẫu tĩnh đóng gói mã nguồn, môi trường thực thi và cấu hình.

- Docker Container: Một instance đang hoạt động được khởi tạo từ Docker Image.

- Docker Volume: Cơ chế lưu trữ dữ liệu bền vững (Persistent Data), tách rời vòng đời của dữ liệu khỏi container (giúp dữ liệu MariaDB hay Node-RED không bị mất khi xóa/tạo lại container).

- Docker Network (Bridge Network): Mạng nội bộ ảo cho phép các container trong cùng hệ thống giao tiếp an toàn với nhau qua Tên dịch vụ (Service Name) mà không cần lộ cổng ra ngoài máy chủ.
# 1.3. Kiến trúc Đa dịch vụ (Microservices Architecture)

Bài tập áp dụng kiến trúc Microservices để chia nhỏ hệ thống thành 5 dịch vụ chuyên biệt, vận hành độc lập nhưng kết nối chặt chẽ trong cùng Docker Network:

`nginx`: Đóng vai trò máy chủ web (Web Server) và bộ định tuyến ngược (Reverse Proxy).

`nodered`: Đóng vai trò máy chủ Backend xử lý logic và cung cấp RESTful API.

`mariadb`: Hệ quản trị cơ sở dữ liệu quan hệ (RDBMS) lưu trữ dữ liệu ứng dụng.

`phpmyadmin`: Giao diện quản trị trực quan trên web cho MariaDB.

`cloudflared`: Client chịu trách nhiệm duy trì đường hầm mã hóa bảo mật (Encrypted Tunnel) đẩy dịch vụ ra Internet công khai.
# 1.4. Máy chủ ảo (Virtual Host), Reverse Proxy và Cloudflare Tunnel
- Virtual Host (Nginx Server Block): Cho phép một máy chủ web lắng nghe trên một cổng ($80/443$) phục vụ đồng thời nhiều tên miền hoặc tên miền phụ khác nhau dựa vào trường `Host` trong HTTP Header của yêu cầu gửi đến.
- Reverse Proxy (Proxy ngược): Nginx đóng vai trò trung gian đứng trước các dịch vụ backend. Khi nhận yêu cầu từ client, Nginx tiến hành phân tích URL và chuyển tiếp yêu cầu `(proxy_pass)` tới đúng container xử lý nội bộ, sau đó nhận kết quả và trả về cho client. Giúp giấu toàn bộ cấu trúc hạ tầng phía sau và tăng cường khả năng bảo mật.
- Cloudflare Tunnel (`cloudflared`): Giải pháp mạng hiện đại thiết lập kết nối Outbound bảo mật từ máy chủ nội bộ đến hạ tầng Edge của Cloudflare. Nhờ đó:
   - Không cần mở cổng (Port Forwarding / NAT) trên Router/Modem mạng cá nhân.
   - Không lo ngại vấn đề IP tĩnh/động.
   - Mặc định được bảo vệ bởi chứng chỉ HTTPS/TLS mã hóa an toàn.
# II. Các bước triển khai kỹ thuật và Mã nguồn chi tiết 
# 1. Giả lập Linux OS: Hyper-V, VirtualBox, VMware, WSL

-Mục đích: Tạo môi trường Linux (thường là Ubuntu) ngay trên máy Windows/macOS để chạy Docker và triển khai hệ thống web.

-WSL (đặc biệt WSL2): Chạy nhân Linux thật ngay trên Windows với tốc độ nhanh, nhẹ, không cần cấp phát một máy ảo nặng nề.

-VirtualBox / VMware / Hyper-V: Tạo máy ảo độc lập có phần cứng ảo riêng (CPU, RAM, mạng), cài hệ điều hành Ubuntu đầy đủ.

Code / Lệnh thực hiện
```bash
wsl --install -d Ubuntu
```
Sau khi khởi động lại máy và vào terminal Ubuntu, kiểm tra hệ điều hành:
```bash
uname -a
```
<img width="684" height="382" alt="image" src="https://github.com/user-attachments/assets/d7c65f6b-3e8b-40ff-a535-bde22a4ccd3f" />

# 2. Cài đặt Docker Compose trên OS Linux

-Docker Engine: Chạy các container cô lập, chia sẻ kernel với host Linux nên nhẹ và khởi động nhanh.

-Docker Compose: Cho phép khai báo nhiều container, volume lưu dữ liệu và mạng nội bộ trong một file duy nhất (docker-compose.yml), quản lý bằng lệnh docker compose.

# Code / Lệnh thực hiện Chạy trên terminal Ubuntu/Linux:
```bash
sudo apt update
sudo apt install -y curl ca-certificates gnupg
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker
```
# Kiểm tra cài đặt:
```bash
docker --version
docker compose version
```
<img width="749" height="422" alt="image" src="https://github.com/user-attachments/assets/572ce5a4-d64c-4db1-a9ef-a039d3db2ca8" />

# 3. Cài các dịch vụ trên Docker Compose (nginx, nodered, mariadb, phpmyadmin, cloudflared)

-`nginx`: Web server & Reverse Proxy, nhận traffic cổng 80 (hoặc 443) và điều hướng tới đúng website/dịch vụ.

-`nodered`: Công cụ lập trình luồng (flow) trên nền Node.js, chạy cổng nội bộ 1880.

-`mariadb`: Hệ quản trị cơ sở dữ liệu quan hệ, dùng volume để giữ dữ liệu khi restart/xóa container.

-`phpmyadmin`: Giao diện web quản lý cơ sở dữ liệu MariaDB, kết nối tới host mariadb trong cùng Docker network.

-`cloudflared`: Chạy Cloudflare Tunnel giúp đưa dịch vụ lên domain thật qua mạng Cloudflare mà không cần mở port modem.

# Code / File cấu hình Tạo thư mục dự án:
```bash
mkdir -p bai1/nginx/conf.d bai1/site1 bai1/site2
cd bai1
```
Tạo file docker-compose.yml (thay YOUR_CLOUDFLARE_TUNNEL_TOKEN bằng token của bạn trên Cloudflare Zero Trust):
```bash
YAML
services:
  nginx:
    image: nginx:alpine
    container_name: bai1_nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./site1:/usr/share/nginx/html/site1:ro
      - ./site2:/usr/share/nginx/html/site2:ro
    networks:
      - bai1_net

  nodered:
    image: nodered/node-red:latest
    container_name: bai1_nodered
    restart: unless-stopped
    ports:
      - "1880:1880"
    volumes:
      - nodered_data:/data
    networks:
      - bai1_net

  mariadb:
    image: mariadb:11
    container_name: bai1_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: rootpass123
      MARIADB_DATABASE: bai1_db
      MARIADB_USER: bai1_user
      MARIADB_PASSWORD: userpass123
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - bai1_net

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: bai1_phpmyadmin
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    networks:
      - bai1_net

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: bai1_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN:-YOUR_CLOUDFLARE_TUNNEL_TOKEN}
    networks:
      - bai1_net

volumes:
  nodered_data:
  mariadb_data:

networks:
  bai1_net:
    driver: bridge
```
<img width="684" height="379" alt="image" src="https://github.com/user-attachments/assets/8602bd21-ed13-46d3-9487-efadd73879fe" />
<img width="659" height="383" alt="image" src="https://github.com/user-attachments/assets/eebd82b2-304e-4184-bede-a75717458b0a" />
<img width="698" height="386" alt="image" src="https://github.com/user-attachments/assets/37fd5397-6eb1-44e5-9a64-34a8803a4a70" />

# 4. Cấu hình Web Server (Reverse Proxy / Virtual Host): Cấu hình Nginx để vận hành độc lập 02 website tĩnh hoặc động tương ứng với 02 tên miền (hoặc tên miền phụ) khác nhau.

-Khi 2 domain cùng trỏ về máy chủ Nginx, Nginx dựa vào HTTP header Host và khai báo server_name trong từng khối server để phân biệt.

-Mỗi khối server có thể trỏ tới thư mục HTML (root) hoặc dịch vụ riêng biệt.

# Code / File cấu hình
```bash
cat << 'EOF' > web1/index.html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Website 1 - Ngô Thị Hiền</title>
</head>
<body>
  <h1>Website 1</h1>
  <p>Họ và tên: Ngô Thị Hiền | MSSV: K225480106014 | Lớp: K58KTPM | Học phần: Lập trình web</p>
</body>
</html>
EOF

cat << 'EOF' > web2/index.html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Website 2 - Ngô Thị Hiền</title>
</head>
<body>
  <h1>Website 2</h1>
  <p>Họ và tên: Ngô Thị Hiền | MSSV: K225480106014 | Lớp: K58KTPM | Học phần: Lập trình web</p>
</body>
</html>
EOF
```
<img width="680" height="385" alt="image" src="https://github.com/user-attachments/assets/0f73f32b-8aec-48da-8250-170d7e4b1473" />
<img width="710" height="383" alt="image" src="https://github.com/user-attachments/assets/0887e501-f3da-40e0-9883-8a10899af081" />

# III. Tổng kết và Bài học Kinh nghiệm 

# 3.1. Phân tích Sự cố / Lỗi kỹ thuật gặp phải và Phương pháp khắc phục

# Sự cố không truy cập được các dịch vụ nội bộ khi dùng địa chỉ 127.0.0.1 hay localhost trong tệp cấu hình Nginx:

- Phân tích nguyên nhân: Trong kiến trúc Docker Compose, mỗi container sở hữu một không gian mạng (Network Namespace) riêng biệt. Khái niệm localhost bên trong container web_nginx chỉ trỏ tới chính container Nginx chứ không trỏ tới máy chủ host hay container Node-RED.

- Phương pháp khắc phục: Tạo mạng diện rộng chung app_net loại bridge, tận dụng cơ chế Embedded DNS của Docker để gọi thẳng tên dịch vụ (ví dụ: proxy_pass http://nodered:1880).

# Sự cố mất kết nối Cloudflare Tunnel do Token sai hoặc xung đột cấu hình:

- Phân tích nguyên nhân: Khởi chạy container cloudflared bằng token cũ hoặc chưa gán đúng các bản ghi CNAME cho 2 tên miền phụ web1 và web2 trên Dashboard Cloudflare.

- Phương pháp khắc phục: Kiểm tra log container bằng lệnh docker logs web_cloudflared, tạo lại Tunnel Token chuẩn trên Cloudflare Zero Trust và thực hiện trỏ 2 CNAME về mã định danh của Tunnel .cfargotunnel.com.

# 3.2. Kiến thức học thuật rút ra từ Bài tập 1

- Hiểu sâu sắc sự khác biệt về bản chất giữa kỹ thuật ảo hóa phần cứng (VMware/VirtualBox) và đóng gói môi trường phần mềm (Docker).

- Nắm vững kỹ năng xây dựng tệp khai báo docker-compose.yml để chuẩn hóa hạ tầng Microservices chuyên nghiệp.

- Thành thạo kỹ thuật cấu hình Virtual Host trên Nginx để tối ưu hóa khả năng tận dụng tài nguyên máy chủ cho nhiều ứng dụng web trên nhiều tên miền khác nhau.


# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API (KẾ THỪA HẠ TẦNG BÀI TẬP 1)
# I. Cơ sở lý thuyết chi tiết 

# 1.1. Kiến trúc RESTful API và Định dạng Chuẩn hóa JSON

- REST (Representational State Transfer): Kiến trúc thiết kế các ứng dụng web thông qua giao thức HTTP chuẩn. REST tập trung vào việc quản lý tài nguyên (Resources) thông qua các URI và các phương thức HTTP chuẩn (`GET, POST, PUT, DELETE`). RESTful API có tính chất Phi trạng thái (`Stateless`), tức là mỗi yêu cầu từ client chứa đầy đủ thông tin cần thiết để server thực thi độc lập.

- Định dạng JSON (JavaScript Object Notation): Chuẩn dữ liệu mã nguồn mở nhẹ, dựa trên cấu trúc phân cấp cặp khóa - giá trị (`key: value`) hoặc danh sách đối tượng mảng (`[ ... ]`). JSON trở thành chuẩn chung tuyệt đối trong trao đổi dữ liệu giữa Backend và Frontend nhờ tốc độ phân tích (parse) cực nhanh trong JavaScript.

# 1.2. Nền tảng Node-RED và Lập trình Dựa trên Luồng (Flow-Based Programming)

- Node-RED là công cụ lập trình trực quan chạy trên nền Node.js runtime.

- Kiến trúc xử lý dựa trên việc truyền đối tượng `msg` (Message) qua các Nút (Nodes):

    - Node `http in`: Điểm bắt đầu (Endpoint) tiếp nhận HTTP request tại URI chỉ định (`GET /api/tacke`).

    - Node `function`: Nơi thực thi mã lệnh JavaScript tùy chỉnh để thực hiện các thuật toán xử lý dữ liệu (tính toán, sắp xếp, lọc dữ liệu) trên `msg.payload`.

    - Node `http response`: Đóng vai trò đóng gói và gửi trả lại kết quả HTTP Response kèm theo dữ liệu JSON cho client.
  
  # 1.3. Cơ chế Bảo mật Trình duyệt: Same-Origin Policy, CORS và Mixed Content
  - Chính sách cùng Nguồn gốc (Same-Origin Policy - SOP): Cơ chế bảo mật cốt lõi của trình duyệt web ngăn chặn mã kịch bản từ một nguồn gốc (Domain A) đọc dữ liệu từ một nguồn gốc khác (Domain B) trừ khi được phép. Nguồn gốc bao gồm bộ ba: `[Protocol, Host, Port]`.
 - CORS (Cross-Origin Resource Sharing): Khi Frontend ở `https://web1.domain.com` trực tiếp gọi API đến `http://123.45.67.89:1880`, trình duyệt sẽ phát hiện khác biệt về Cổng ($1880 \neq 443$) và Giao thức ($HTTP \neq HTTPS$) nên lập tức chặn kết quả do vi phạm CORS.
 - Nội dung Hỗn hợp (Mixed Content): Trình duyệt chặn hoàn toàn các yêu cầu HTTP không mã hóa được phát xuất từ một trang web chạy trên HTTPS để bảo vệ an ninh thông tin.
- Giải pháp Reverse Proxy với Nginx: Bằng cách dùng Nginx hứng sẵn yêu cầu tại `/api/` cùng tên miền `https://web1.domain.com/api/tacke` và đẩy nội bộ sang Node-RED, trình duyệt hiểu rằng Client và API nằm cùng chung một nguồn gốc. Nhờ đó giải quyết triệt để cả hai lỗi nguy hiểm CORS và Mixed Content mà không cần mở cổng 1880 ra ngoài.

# 1.4. Lập trình Asynchronous JavaScript với Fetch API

- Fetch API: Cung cấp giao diện hiện đại đại diện cho các tài nguyên mạng thông qua các đối tượng `Promise`.

- Cú pháp `async / await`: Giúp lập trình viên viết mã bất đồng bộ (Asynchronous) theo phong cách tuần tự trực quan, dễ đọc, dễ xử lý ngoại lệ bằng khối `try...catch` hơn so với cơ chế callback truyền thống.

# II. Các bước triển khai kỹ thuật và Mã nguồn chi tiết
**Bước 1**: Kiểm tra nginx/nginx.conf có chuyển tiếp /api/ sang Node-RED
Trong thư mục ~/BTL_Web_NgoThiHien_K225480106014/, mở hoặc kiểm tra nginx/nginx.conf xem khối server của web1 đã có location /api/ trỏ về http://nodered:1880/api/ chưa:
```bash
Nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
<img width="580" height="326" alt="image" src="https://github.com/user-attachments/assets/49933355-4d71-41a3-96ba-744c696bb70e" />

**Bước 2**:Tạo luồng API trên Node-RED
- Mở trình duyệt (trên Ubuntu hoặc máy tính theo IP máy ảo Ubuntu) vào http://<IP_UBUNTU>:1880 (hoặc http://localhost:1880 nếu mở ngay trên Ubuntu).
- Kéo & cấu hình 3 node trên vùng làm việc (Flow 1)
Cuộn xuống phần network ở PALETTE bên trái (hoặc gõ tìm ở ô filter nodes), kéo 3 node ra vùng lưới:

`http in` (có chấm tròn bên phải):

   Double-click vào node -> chọn Method là `GET` -> nhập URL là `/api/tacke` -> bấm Done.

`function` (có chấm tròn ở cả hai bên trái và phải):

   Double-click vào node -> dán đoạn mã xử lý dữ liệu của bạn vào khung code:
```bash
JavaScript
const rawData = [
  { name: "Cốp", money: 123 },
  { name: "David", money: 456 },
  { name: "An", money: 789 },
  { name: "Bình", money: 321 }
];

const sortedData = [...rawData].sort((a, b) => b.money - a.money);
const totalMoney = sortedData.reduce((sum, item) => sum + Number(item.money || 0), 0);

msg.headers = {
  "Content-Type": "application/json; charset=utf-8"
};

msg.payload = {
  ok: 1,
  msg: "thành công",
  total: totalMoney,
  dssv: sortedData
};

return msg;
```
- Bấm Done.

 `http response` (có chấm tròn bên trái):

    - Double-click vào node -> để Status code là `200` -> bấm Done.

**Bước 3:** Nối dây & bấm Deploy

Kéo chuột nối chấm tròn phải của http in sang chấm tròn trái của function, rồi từ chấm tròn phải của function sang chấm tròn trái của http response.

Nhìn góc trên cùng bên phải của giao diện Node-RED, bấm nút màu đỏ Deploy (nếu không thấy nút Deploy trên khung hiện tại, bạn có thể bấm biểu tượng phóng to cửa sổ hoặc cuộn thanh ngang/dọc ở cửa sổ VMware).

<img width="686" height="378" alt="image" src="https://github.com/user-attachments/assets/833a227f-895d-4c06-a5de-c096606c98db" />


**Bước 4:** Kiểm tra JSON API
Mở tab mới trong Firefox và truy cập http://localhost:1880/tacke (hoặc http://localhost/api/tacke qua Nginx).

Khi thấy dữ liệu JSON trả về có ok: 1, msg: "thành công", total: 1689 và dssv xếp giảm dần (An, David, Bình, Cốp):
<img width="683" height="388" alt="image" src="https://github.com/user-attachments/assets/57880d2c-c152-4bca-8042-6f72320c63ff" />

**Bước 5:** Cập nhật web1/index.html và bấm nút gọi API
Quay lại cửa sổ Terminal trên Ubuntu (biểu tượng >_ ở thanh dock bên trái), chạy lệnh ghi web1/index.html với thông tin của bạn (Ngô Thị Hiền, K225480106014, K58KTPM) 

<img width="687" height="382" alt="image" src="https://github.com/user-attachments/assets/03f86d20-de75-4599-bfcb-1baf350e72c5" />

## Cập nhật web1/index.html và gọi API trên giao diện
Chuyển sang cửa sổ Terminal (biểu tượng >_ ở thanh bên trái màn hình Ubuntu) và chạy lệnh ghi web1/index.html với đầy đủ thông tin cá nhân của bạn (Ngô Thị Hiền, K225480106014, K58KTPM, Lập trình Web, Thầy Đỗ Duy Cốp):

```Bash
cd ~/BTL_Web_NgoThiHien_K225480106014

cat << 'EOF' > web1/index.html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Website 1 - Tích hợp API Node-RED</title>
  <style>
    body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f3f4f6; margin: 0; padding: 32px; color: #1f2937; }
    .container { max-width: 850px; margin: 0 auto; background: #ffffff; padding: 32px; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.08); }
    .badge { display: inline-block; background: #dbeafe; color: #1e40af; padding: 6px 14px; border-radius: 999px; font-size: 14px; font-weight: bold; margin-bottom: 12px; }
    h1 { color: #1e3a8a; margin-top: 0; }
    .student-card { background: #eff6ff; border-left: 5px solid #3b82f6; padding: 16px 20px; border-radius: 8px; margin: 20px 0; }
    .student-card p { margin: 6px 0; font-size: 15px; }
    button { background-color: #2563eb; color: #ffffff; border: none; padding: 12px 24px; font-size: 15px; font-weight: 600; border-radius: 8px; cursor: pointer; transition: background 0.2s; }
    button:hover { background-color: #1d4ed8; }
    #status { margin-top: 16px; font-weight: 600; color: #4b5563; }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #e5e7eb; padding: 12px 16px; text-align: left; }
    th { background-color: #f9fafb; color: #374151; font-weight: bold; }
    tr:nth-child(even) { background-color: #f9fafb; }
    .total-box { margin-top: 16px; padding: 12px 16px; background: #ecfdf5; color: #047857; font-weight: bold; border-radius: 6px; border: 1px solid #a7f3d0; }
  </style>
</head>
<body>
  <div class="container">
    <span class="badge">SUB-DOMAIN 1: WEB1</span>
    <h1>Hệ Thống Tích Hợp API Node-RED Qua Reverse Proxy</h1>

    <div class="student-card">
      <p><strong>Họ và tên sinh viên:</strong> Ngô Thị Hiền</p>
      <p><strong>Mã sinh viên (MSSV):</strong> K225480106014</p>
      <p><strong>Lớp:</strong> K58KTPM</p>
      <p><strong>Học phần:</strong> Lập trình Web</p>
      <p><strong>Giảng viên hướng dẫn:</strong> Thầy Đỗ Duy Cốp</p>
    </div>

    <h2>Thực thi Gọi RESTful API (`/api/tacke`)</h2>
    <button id="btnFetch" type="button">Gọi API &amp; Xử lý Dữ liệu</button>
    <div id="status">Trạng thái: Sẵn sàng gửi yêu cầu.</div>
    <div id="resultOutput"></div>
  </div>

  <script>
    const btnFetch = document.getElementById("btnFetch");
    const statusDiv = document.getElementById("status");
    const resultOutput = document.getElementById("resultOutput");

    async function fetchApiData() {
      statusDiv.textContent = "Trạng thái: Đang kết nối tới Backend API qua Nginx...";
      statusDiv.style.color = "#2563eb";
      resultOutput.innerHTML = "";

      try {
        const response = await fetch("/api/tacke");

        if (!response.ok) {
          throw new Error(`Lỗi HTTP Server! Mã lỗi: ${response.status}`);
        }

        const data = await response.json();

        if (data.ok === 1 && Array.isArray(data.dssv)) {
          statusDiv.textContent = `Trạng thái thành công: ${data.msg.toUpperCase()}`;
          statusDiv.style.color = "#059669";

          let tableRows = data.dssv.map((item, index) => `
            <tr>
              <td>${index + 1}</td>
              <td><strong>${item.name}</strong></td>
              <td>${item.money.toLocaleString()} VNĐ</td>
            </tr>
          `).join("");

          resultOutput.innerHTML = `
            <table>
              <thead>
                <tr>
                  <th>STT</th>
                  <th>Tên Sinh Viên</th>
                  <th>Số Tiền (Money)</th>
                </tr>
              </thead>
              <tbody>
                ${tableRows}
              </tbody>
            </table>
            <div class="total-box">
              Tổng cộng tích lũy tài chính: ${data.total ? data.total.toLocaleString() : 'N/A'} VNĐ
            </div>
          `;
        } else {
          statusDiv.textContent = "Trạng thái: Dữ liệu JSON phản hồi không đúng cấu hình chuẩn.";
          statusDiv.style.color = "#dc2626";
        }
      } catch (error) {
        statusDiv.textContent = `Lỗi thực thi: ${error.message}`;
        statusDiv.style.color = "#dc2626";
      }
    }

    btnFetch.addEventListener("click", fetchApiData);
  </script>
</body>
</html>
EOF
```
Mở http://localhost/ trên Firefox (hoặc tải lại nếu đang mở), bấm nút Gọi API & Xử lý Dữ liệu, kiểm tra bảng danh sách đã sắp xếp giảm dần và ô tổng 1,689 VNĐ hiện ra.

- Bấm nút Gọi API & Xử lý Dữ liệu trên trang web.  
- Chờ khoảng 1 giây để hệ thống gọi /api/tacke qua Nginx Reverse Proxy tới Node-RED, hiển thị:
  
   - Trạng thái thành công (THÀNH CÔNG)
     
   - Bảng danh sách đã sắp xếp giảm dần theo tiền (An, David, Bình, Cốp)
  
   - Ô tổng cộng 1,689 VNĐ
 
 <img width="680" height="379" alt="image" src="https://github.com/user-attachments/assets/691ce358-91a8-40a2-b6ec-dc7778ba52fe" />
 
## III.Tổng kết và bài học rút ra

## 1. Phân tích các lỗi kỹ thuật đã gặp phải
- Lỗi dán nhầm chỉ thị cấu hình Nginx ra dòng lệnh Bash (command not found)
   - Hiện tượng: Khi cấu hình `nginx/nginx.conf` qua Terminal, các dòng `proxy_set_header `... bị chạy trực tiếp ngoài khối ghi file hoặc xuất hiện ký tự thừa trước lệnh `cat` (như `}cat nginx/nginx.conf)`, dẫn đến Bash báo lỗi command not found.
   -  Nguyên nhân: Copy/dán từng dòng lệnh vào shell không nằm trong khối redirect `cat << 'EOF' > nginx/nginx.conf `hoặc gõ lẫn ký tự không thuộc cú pháp lệnh Linux.
 - Lỗi truy cập trình duyệt với chuỗi giữ chỗ `<IP_UBUNTU> (Server Not Found)`
   - Hiện tượng: Gõ nguyên địa chỉ có chứa` <IP_UBUNTU>:1880` trên Firefox khiến trình duyệt chuyển hướng tìm kiếm trên Google và trả về `Server Not Found`.
   -  Nguyên nhân: Chưa thay thế giá trị giữ chỗ `<IP_UBUNTU>` bằng địa chỉ truy cập thực tế (`localhost:1880` khi mở trực tiếp trên máy ảo Ubuntu).
 -  Lỗi gọi endpoint` /tacke` trước khi luồng Node-RED sẵn sàng (`Cannot GET /tacke`)
   - Hiện tượng: Truy cập `http://localhost:1880/tacke `nhận phản hồi` Cannot GET /tacke`.
   - Nguyên nhân: Node `http in` trên luồng Node-RED chưa được hoàn tất cấu hình phương thức/đường dẫn hoặc luồng chưa được `Deploy` (cập nhật triển khai) lên runtime của Node-RED
## 2. Phương pháp khắc phục
-Ghi lại toàn bộ tệp cấu hình và kiểm thử Nginx trước khi khởi động lại

   - Ghi đè hoàn chỉnh `nginx/nginx.conf` bằng `cat << 'EOF' > nginx/nginx.conf` với khối `location /api/` trỏ về `http://nodered:1880/api/`, sau đó chạy `docker compose exec nginx nginx -t` && `docker compose restart nginx` để xác thực cú pháp và áp dụng cấu hình sạch.
- Sử dụng đúng địa chỉ cục bộ khi thao tác trên máy ảo Ubuntu

   - Truy cập giao diện quản trị Node-RED tại `http://localhost:1880` và giao diện web1 tại `http://localhost` thay vì dùng chuỗi giữ chỗ `<IP_UBUNTU>`.
- Hoàn thiện cấu hình node và bấm Deploy trên Node-RED
   - Cấu hình đầy đủ node` http in` (phương thức GET), nối dây đủ chuỗi `http in` $\rightarrow$ `function` $\rightarrow$ `http response` và bấm `Deploy` để kích hoạt endpoint trên máy chủ Node-RED. 
-Đồng bộ đường dẫn` /api/tacke` giữa Nginx Reverse Proxy và Node-RED

   - Cập nhật thuộc tính URL của node http in trên Node-RED thành` /api/tacke` để khớp với cấu hình chuyển tiếp `/api/` của `Nginx`, bấm Deploy lại, sau đó kiểm thử lại nút gọi API trên `web1` để xác nhận bảng dữ liệu và tổng tiền `(1,689 VNĐ)` hiển thị thành công.
 ## 3. Kiến thức rút ra từ Bài tập 2
- Sự khớp nhau giữa Reverse Proxy và đường dẫn API là điều kiện bắt buộc: Khi đứng sau Nginx Reverse Proxy, đường dẫn thực tế mà dịch vụ backend nhận được phụ thuộc vào cách cấu hình location và proxy_pass. Sai lệch một tiền tố như /api sẽ dẫn ngay tới lỗi 404 ở tầng ứng dụng/proxy.
-  Quy trình làm việc theo luồng trong Node-RED: Hiểu rõ cách http in tiếp nhận request HTTP, function xử lý msg.payload và msg.headers (như sắp xếp giảm dần theo money, tính tổng bằng reduce() và đặt Content-Type: application/json; charset=utf-8), và http response trả kết quả HTTP 200 về phía client.
-   Tích hợp Frontend bất đồng bộ qua đường dẫn tương đối: Sử dụng fetch("/api/tacke") kết hợp async/await giúp giao diện web1 gọi API mượt mà, kiểm tra response.ok và cập nhật động bảng danh sách cùng tổng giá trị lên trang mà không cần tải lại toàn bộ trang.
-   Tác phong kiểm chứng và lưu vết minh chứng: Mỗi thay đổi cấu hình hoặc luồng đều cần được kiểm chứng bằng thực tế (kiểm tra cú pháp, mở endpoint/giao diện kiểm tra kết quả) và lưu ảnh toàn màn hình tương ứng (images/06_nodered_flow.png, images/07_api_json.png, images/08_web1_api_hienthi.png) để đối chiếu rõ ràng trong báo cáo.  
