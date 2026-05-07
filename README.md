# ĐỀ TÀI: TRIỂN KHAI HỆ THỐNG SAN STORAGE 

Sinh viên thực hiện: 
- Huỳnh Tấn Dương     3122410061 
- Hồ Hữu Đại          3122410066 
- Phan Lê Ngọc Hồng   3122410134 

## CHƯƠNG 1: TỔNG QUAN VỀ CÔNG NGHỆ SAN STORAGE 

### 1.1  Khái niệm về SAN (Storage Area Network) 

**SAN (Storage Area Network)** là một kiến trúc mạng chuyên dụng được thiết kế nhằm cung cấp khả năng truy cập lưu trữ dữ liệu ở mức khối (block-level access) cho các máy chủ trong hệ thống. SAN là một “mạng riêng biệt cung cấp khả năng truy cập đến hệ thống lưu trữ tập trung ở mức block, nơi các thiết bị lưu trữ như disk array, tape library xuất hiện như các thiết bị gắn trực tiếp với máy chủ”. [1] 

Khác với các mô hình lưu trữ truyền thống, SAN hoạt động như một mạng độc lập tách biệt hoàn toàn khỏi mạng LAN, cho phép tối ưu hóa việc truyền dữ liệu lưu trữ. Kiến trúc này sử dụng các giao thức chuyên dụng (như Fibre Channel, iSCSI) để truyền lệnh I/O giữa máy chủ và thiết bị lưu trữ với độ trễ thấp và băng thông cao. 

Một đặc điểm cốt lõi của SAN là sự tách biệt giữa tài nguyên tính toán và tài nguyên lưu trữ. Trong mô hình Client/Server truyền thống, mỗi máy chủ thường có hệ thống lưu trữ riêng, dẫn đến tình trạng phân tán dữ liệu và khó quản lý. SAN giải quyết vấn đề này bằng cách tập trung hóa hệ thống lưu trữ, cho phép nhiều máy chủ truy cập chung một pool lưu trữ thông qua mạng tốc độ cao. 

### 1.2  Đặc điểm và ưu nhược điểm của mạng lưu trữ SAN 

#### 1.2.1. Đặc điểm của mạng lưu trữ SAN 

Mạng lưu trữ SAN sở hữu nhiều đặc điểm kỹ thuật nổi bật, giúp phân biệt với các mô hình lưu trữ truyền thống như DAS hay NAS cụ thể là:

- SAN cung cấp truy cập dữ liệu ở mức block **(block-level access)**. Điều này cho phép hệ điều hành của máy chủ xem thiết bị lưu trữ như một ổ đĩa cục bộ, từ đó tối ưu hiệu suất xử lý I/O và phù hợp với các ứng dụng yêu cầu cao như cơ sở dữ liệu và hệ thống ERP (Enterprise Resource Planning). 
- SAN hoạt động trên một mạng riêng biệt, chuyên dụng. Mạng này tách biệt hoàn toàn với mạng LAN thông thường, sử dụng các công nghệ truyền dẫn tốc độ cao như **Fibre Channel** hoặc **iSCSI**, giúp giảm tắc nghẽn và tăng hiệu năng truyền dữ liệu. 
-  SAN hỗ trợ khả năng mở rộng linh hoạt **(scalability)**. Hệ thống có thể dễ dàng mở rộng dung lượng lưu trữ hoặc thêm máy chủ mà không ảnh hưởng đến hoạt động hiện tại. Đây là yếu tố quan trọng trong môi trường doanh nghiệp có nhu cầu tăng trưởng dữ liệu nhanh. 

- SAN cung cấp tính sẵn sàng cao **(high availability)** thông qua cơ chế dự phòng như multipathing, clustering và replication. Khi một thành phần gặp sự cố, hệ thống vẫn có thể hoạt động bình thường mà không gây gián đoạn dịch vụ. 

- SAN hỗ trợ ảo hóa lưu trữ **(storage virtualization)**, cho phép hợp nhất nhiều thiết bị lưu trữ vật lý thành một pool tài nguyên logic duy nhất, giúp đơn giản hóa việc quản lý và tối ưu sử dụng tài nguyên. 

#### 1.2.2. Những ưu điểm của mạng SAN 

Nhờ các đặc điểm trên, SAN mang lại nhiều ưu điểm thiết thực cho doanh nghiệp và trung tâm dữ liệu hiện đại như là:

- ``Khả năng mở rộng``: SAN cho phép mở rộng một cách dễ dàng và linh hoạt. Các hệ thống lưu trữ có thể được thêm vào mạng SAN mà không làm ảnh hưởng đến hoạt động của hệ thống hiện có. 
- ``Quản  lý  tài  nguyên  dữ  liệu  hiệu  quả``:  SAN  cho  phép  quản  lý  tập  trung  các  tài nguyên lưu trữ, giúp người quản trị tối ưu hóa việc chia sẻ tài nguyên cho người dùng. 
- ``Hiệu suất cao``: SAN có khả năng truy cập nhanh. Tốc độ đọc và ghi của SAN cao hơn nhiều so với các hệ thống lưu trữ phân tán, giúp phần mềm và ứng dụng hoạt động hiệu quả nhất. 
- ``Tính sẵn sàng và độ tin cậy``: SAN đảm bảo cả 2 yếu tố này thông qua việc áp dụng các phương pháp bảo vệ dữ liệu như RAID và sao lưu dữ liệu định kỳ để đảm bảo an toàn. 
- ``Quản lý và giám sát tập trung``: Quản trị viên có khả năng theo dõi và kiểm soát dữ liệu lưu trữ từ một điểm, giúp quá trình quản lý trở nên đơn giản và giảm thiểu công sức và thời gian. 
- ``Kết hợp với các công nghệ khác``: SAN có thể tích hợp với nhiều công nghệ và giải pháp khác như ảo hóa, cloud computing, các giải pháp ảo hóa như VMware và các ứng dụng lưu trữ khác. 

#### 1.2.3. Nhược điểm của mạng SAN 
**Storage Area Network** đem đến rất nhiều ưu điểm cho người sử dụng, tuy nhiên mạng SAN này cũng có một số nhược điểm đáng lưu ý. 

- ``Chi phí đầu tư ban đầu cao``: Triển khai SAN đòi hỏi nguồn lực tài chính lớn cho việc đầu tư ban đầu. Điều này bao gồm việc mua các thiết bị lưu trữ, switch SAN, phần mềm quản lý và cấu hình, cũng như việc cung cấp và cài đặt hạ tầng mạng phù hợp. 
- ``Triển khai và quản lý phức tạp``: SAN đòi hỏi người có kiến thức và chuyên môn cao. Để cấu hình, theo dõi và xử lý sự cố, cần phải có những kỹ sư có kinh nghiệm và chuyên môn về SAN. 
- ``Phụ thuộc vào hạ tầng mạng``: SAN đòi hỏi hạ tầng mạng ổn định và có băng thông cao để đảm bảo hiệu suất và khả năng truy cập dữ liệu tốt nhất. 
- ``Có khả năng làm mất toàn bộ dữ liệu``: Trong SAN, một lỗi có thể gây ảnh hưởng đến cả một hệ thống. Nếu không có biện pháp bảo vệ và sao lưu dữ liệu đúng đắn, có thể xảy ra mất dữ liệu toàn bộ trong trường hợp sự cố nghiêm trọng.  
- ``Khó khăn trong việc tái cấu trúc``: Trong quá trình triển khai SAN, việc tái cấu trúc hệ thống có thể gặp khó khăn và tốn nhiều thời gian. 

### 1.3  Ứng dụng thực tế của SAN trong doanh nghiệp 

Những trường hợp phổ biến nhất mà SAN đóng vai trò trung tâm.  

- SAN cho hệ thống ảo hóa **(VMware, Hyper-V, KVM)**: Trong môi trường ảo hóa, hàng chục hoặc hàng trăm máy ảo cùng chia sẻ một hạ tầng phần cứng. SAN cung cấp một kho lưu trữ tập trung, hiệu năng cao gọi là “datastore” để chứa các tệp tin của máy ảo. Điều này không chỉ giúp quản lý dễ dàng mà còn là điều kiện tiên quyết cho các tính năng cao cấp như vMotion (di chuyển VM giữa các máy chủ vật lý mà không gây gián đoạn), giúp cân bằng tải và bảo trì hệ thống một cách linh hoạt. [2] 

- SAN cho hệ thống cơ sở dữ liệu **(Database)**: Cơ sở dữ liệu là trái tim của hầu hết các ứng dụng doanh nghiệp. Hiệu suất của các hệ thống này phụ thuộc trực tiếp vào tốc độ đọc/ghi của hệ thống lưu trữ. SAN, với khả năng cung cấp truy cập block-level và độ trễ thấp, đảm bảo các giao dịch cơ sở dữ liệu được xử lý nhanh chóng, giảm thiểu thời gian chờ đợi của người dùng và ứng dụng. [2] 

- SAN cho backup, disaster recovery (DR): Bảo vệ dữ liệu là ưu tiên hàng đầu. SAN đơn giản hóa và tăng tốc quá trình sao lưu dữ liệu. Thay vì sao lưu từ từng máy chủ riêng lẻ qua mạng LAN (gây nghẽn mạng),  dữ liệu có thể được sao lưu trực tiếp trong mạng SAN tốc độ cao. Hơn nữa, tính năng sao chép đồng bộ (replication) giữa hai hệ thống SAN ở hai trung tâm dữ liệu khác nhau là nền tảng để xây dựng giải pháp phục hồi sau thảm họa (Disaster Recovery), đảm bảo doanh nghiệp có thể hoạt 
động trở lại nhanh chóng sau sự cố. [2] 

## CHƯƠNG 2: CÁC GIAO THỨC TRUYỀN TẢI iSCSI

### 2.2  Khái niệm của iSCSI 
 
Giao thức **iSCSI (Internet Small Computer Systems Interface)** là một giao thức truyền tải dữ liệu qua mạng Ethernet. Mặc dù tốc độ của iSCSI thấp hơn so với Fibre Channel (từ 1 Gbps đến 40 Gbps). Nhưng nó lại có chi phí thấp hơn và dễ triển khai hơn. Giao thức này rất phù hợp cho những môi trường cần khả năng mở rộng và linh hoạt, như máy chủ nhỏ hoặc máy chủ đám mây. [1] 

### 2.3 Các thành phần chính của iSCSI  
- iSCSI Initiator: Đây là phần mềm hoặc card mạng được cài đặt trên máy chủ, cho phép máy chủ truy cập vào các thiết bị lưu trữ hỗ trợ iSCSI. [1] 

- iSCSI Target: Đây là thiết bị lưu trữ hỗ trợ giao thức iSCSI, được kết nối với mạng LAN thông qua một adapter đặc biệt. [1] 

### 2.4 Cách hoạt động của iSCSI 

Trong mạng SAN sử dụng iSCSI, các máy chủ kết nối với iSCSI target qua mạng LAN. Các iSCSI initiator trên máy chủ sử dụng giao thức TCP/IP để truyền dữ liệu đến  iSCSI  target.  Ngược  lại,  các  iSCSI  target  cũng  được  kết  nối  với  mạng  LAN thông qua adapter chuyên dụng và sử dụng giao thức iSCSI để gửi dữ liệu về các máy chủ. 


## CHƯƠNG 3: NGUYÊN LÝ HOẠT ĐỘNG 

### 3.1  Các thành phần chính của SAN 

#### 3.1.1. Máy chủ (Server/Host) 

Máy chủ là thành phần đóng vai trò khởi tạo và sử dụng tài nguyên lưu trữ trong hệ thống SAN. Các máy chủ kết nối tới SAN thông qua các giao diện mạng chuyên dụng như HBA (Host Bus Adapter) đối với Fibre Channel hoặc NIC đối với iSCSI. 

Từ góc nhìn của hệ điều hành, các tài nguyên lưu trữ được cấp phát từ SAN sẽ được nhận diện như các ổ đĩa cục bộ. Máy chủ có thể thực hiện các thao tác như phân vùng, định dạng và lưu trữ dữ liệu trên các LUN được cấp phát. 

Trong các hệ thống hiện đại, máy chủ thường được trang bị nhiều card mạng (multi-NIC) để hỗ trợ cơ chế dự phòng và cân bằng tải (multipath), đảm bảo tính sẵn sàng cao khi truy cập dữ liệu. [1] 

#### 3.1.2.  Thiết bị lưu trữ (Storage Array) 

Thiết bị lưu trữ là thành phần trung tâm của hệ  thống SAN, chịu trách nhiệm cung cấp không  gian  lưu  trữ  cho  toàn  bộ  hệ  thống.  Storage  Array  bao  gồm  nhiều  ổ  đĩa  vật  lý (HDD/SSD) được tổ chức thành các nhóm RAID nhằm tăng hiệu năng và đảm bảo an toàn dữ liệu. 

Từ các tài nguyên vật lý này, hệ thống sẽ tạo ra các đơn vị lưu trữ logic (LUN) để cấp phát cho máy chủ sử dụng. Ngoài ra, các thiết bị lưu trữ hiện đại còn hỗ trợ nhiều tính năng nâng cao như snapshot, replication, thin provisioning và deduplication nhằm tối ưu hóa việc sử dụng tài nguyên và bảo vệ dữ liệu. [1] 

#### 3.1.3. Thiết bị chuyển mạch SAN (SAN Switch) 

SAN Switch là thành phần chịu trách nhiệm kết nối và truyền dữ liệu giữa máy chủ và thiết bị  lưu  trữ  trong  mạng  SAN.  Tùy  theo  công  nghệ  sử  dụng,  SAN  Switch  có  thể  là  Fibre Channel Switch hoặc Ethernet Switch hỗ trợ iSCSI/FCoE. 
Thiết bị này cho phép xây dựng các topology mạng như switched fabric, giúp tăng khả năng mở rộng và hiệu năng của hệ thống. Ngoài ra, SAN Switch còn hỗ trợ các cơ chế quan trọng như zoning để kiểm soát kết nối giữa các thiết bị trong mạng. 

#### 3.1.4. Hạ tầng kết nối (SAN Fabric) 

SAN Fabric là toàn bộ hạ tầng mạng kết nối các thành phần trong hệ thống SAN, bao gồm cáp truyền dẫn (cáp quang hoặc cáp đồng), các switch và các giao thức truyền tải. 

Fabric đóng vai trò như “xương sống” của hệ thống SAN, đảm bảo dữ liệu được truyền tải nhanh chóng, ổn định và không bị gián đoạn. Trong các hệ thống doanh nghiệp, SAN Fabric thường được thiết kế theo mô hình dự phòng (dual fabric) nhằm đảm bảo tính sẵn sàng cao khi xảy ra sự cố. 

#### 3.1.5. Card giao tiếp (HBA/ NIC/ CNA) 

Các card giao tiếp là thành phần giúp máy chủ kết nối với mạng SAN: 

- **HBA (Host Bus Adapter)**: sử dụng trong môi trường Fibre Channel  
- **NIC (Network Interface Card)**: sử dụng cho iSCSI  
- **CNA (Converged Network Adapter)**: dùng cho FCoE  

Các thiết bị này đóng vai trò chuyển đổi và truyền tải dữ liệu giữa máy chủ và hệ thống lưu trữ. Trong thực tế, máy chủ thường sử dụng nhiều card để hỗ trợ multipath, tăng hiệu năng và đảm bảo dự phòng. [1] 

### 3.2  Khái niệm LUN (Logical Unit Number) 
**LUN (Logical Unit Number)** là một khái niệm cơ bản nhưng cực kỳ quan trọng trong SAN. 
Thay vì cấp phát toàn bộ tủ đĩa khổng lồ cho một máy chủ, quản trị viên sẽ chia nhỏ dung lượng lưu trữ vật lý thành các “đơn vị logic”, mỗi đơn vị được gán một số định danh duy nhất gọi là LUN. 
Mỗi LUN này sẽ được “trình diện” (present) cho một hoặc nhiều máy chủ. Đối với hệ điều hành của máy chủ, mỗi LUN xuất hiện như một ổ cứng riêng biệt (ví dụ: ổ D:, E:, F: trên Windows). Cách làm này giúp việc quản lý, phân chia và cấp phát dung lượng trở nên cực kỳ linh hoạt. Ví dụ, một máy chủ cơ sở dữ liệu có thể được cấp 3 LUN khác nhau: một cho dữ liệu, một cho file log và một cho sao lưu. 


### 3.4  Nguyên lý hoạt động của SAN 
- SAN  (Storage  Area  Network)  hoạt  động  dựa  trên  cơ chế  truy  cập  dữ  liệu  ở  mức block (block-level access) thông qua một mạng riêng biệt chuyên dụng. 
- Máy chủ (Server) không lưu trữ dữ liệu trực tiếp mà truy cập đến hệ thống lưu trữ tập trung (Storage Array) thông qua mạng SAN. 
-  Khi ứng dụng trên server yêu cầu dữ liệu: Hệ điều hành tạo ra các lệnh I/O theo chuẩn SCSI. 
- Các lệnh SCSI được: Đóng gói theo giao thức truyền tải như Fibre Channel hoặc iSCSI. Gửi qua card mạng (HBA hoặc NIC) vào mạng SAN. 
- Dữ liệu được truyền qua SAN Fabric: Bao gồm các SAN Switch. Thực hiện chuyển tiếp và định tuyến đến thiết bị lưu trữ [2]. 
- Tại hệ thống Storage: Nhận yêu cầu từ server, xác định LUN tương ứng. Thực hiện thao tác đọc/ghi dữ liệu trên ổ đĩa vật lý. 
- Sau khi xử lý: Dữ liệu được gửi ngược lại server qua mạng SAN. Hoàn toàn quá trình truy xuất. 
- Hệ thống SAN sử dụng các cơ chế hỗ trợ: 
    - Zoning: kiểm soát thiết bị nào được phép kết nối . 
    - LUN Masking: kiểm soát quyền truy cập dữ liệu . 
    - Multipath I/O: tăng dự phòng và hiệu năng. 
-  Nhờ sử dụng mạng chuyên dụng: SAN đạt tốc độ cao, độ trễ thấp và độ tin cậy cao. 

## CHƯƠNG 4: THIẾT KẾ GIẢI PHÁP VÀ LỰA CHỌN CÔNG NGHỆ 
### 4.1  Phân tích bài toán thực tế của công ty 
Trong bối cảnh chuyển đổi số hiện nay, các doanh nghiệp đang phải đối mặt với sự gia tăng nhanh chóng về khối lượng dữ liệu, yêu cầu cao về hiệu năng truy xuất và tính sẵn sàng của hệ thống. Việc sử dụng các giải pháp lưu trữ truyền thống như DAS hoặc NAS dần bộc lộ nhiều hạn chế, đặc biệt trong các môi trường có quy mô lớn và yêu cầu xử lý dữ liệu liên tục. Do đó, việc triển khai hệ thống Storage Area Network (SAN) trở thành một giải pháp cần thiết nhằm đáp ứng các yêu cầu về hiệu năng, khả năng mở rộng và quản lý tập trung. 
#### 4.1.1. Nhu cầu thực tế của doanh nghiệp 
Một doanh nghiệp điển hình hiện nay thường có các nhu cầu lưu trữ như sau: 
- ``Lưu trữ tập trung dữ liệu``: Dữ liệu từ nhiều hệ thống như ERP, CRM, hệ thống kế toán, website, và ứng dụng nội bộ cần được lưu trữ tập trung để dễ quản lý.  
- ``Hiệu năng cao``: Các ứng dụng như cơ sở dữ liệu (SQL Server, Oracle), hệ thống ảo hóa (VMware) yêu cầu tốc độ đọc/ghi nhanh và độ trễ thấp.  
- ``Khả năng mở rộng``: Dữ liệu tăng trưởng nhanh theo thời gian, do đó hệ thống cần dễ dàng mở rộng mà không ảnh hưởng đến hoạt động hiện tại.  
- ``Tính sẵn sàng cao`` (High Availability): Hệ thống phải hoạt động liên tục, hạn chế downtime để đảm bảo hoạt động kinh doanh.  
- ``Sao lưu và khôi phục dữ liệu`` (Backup & Disaster Recovery): Đảm bảo an toàn dữ liệu trước các sự cố như lỗi phần cứng, tấn công mạng hoặc thiên tai.  
- ``Hỗ trợ ảo hóa``: Doanh nghiệp thường triển khai nền tảng ảo hóa như VMware vSphere, yêu cầu hệ thống lưu trữ phải tương thích tốt. 

#### 4.1.2. Các vấn đề tồn tại trong hệ thống hiện tại 
Trước khi triển khai SAN, doanh nghiệp thường gặp các vấn đề sau: 
- Dữ liệu phân tán (DAS): Mỗi máy chủ lưu trữ riêng → khó quản lý, khó backup  
- Hiệu năng không ổn định (NAS): Phụ thuộc vào mạng LAN → dễ nghẽn mạng  
- Khó mở rộng: Khi cần tăng dung lượng phải nâng cấp từng máy riêng lẻ  
- Thiếu tính dự phòng: Nếu một server hoặc ổ đĩa lỗi → có thể gây gián đoạn hệ thống  
- Quản trị phức tạp: Không có hệ thống quản lý tập trung 

#### 4.1.3. Yêu cầu đối với giải pháp SAN 
- Hiệu năng: hỗ trợ giao thức tốc độ cao (Fibre Channel hoặc iSCSI), đảm bảo độ trễ thấp, IOPS cao 
- Khả năng mở rộng: cho phép mở rộng dung lượng storage linh hoạt theo cả chiều ngang (scale-out) và chiều dọc (scale-up). 
- Tính sẵn sàng cao: áp dụng các cơ chế như multipath I/O, RAID, bộ điều khiển dự phòng (Redundant controller), nguồn điện dự phòng. 
- Khả năng tích hợp: tương thích với nền tảng ảo hóa, hỗ trợ các giao thức chuẩn như iSCSI, FC. 
- Quản lý tập trung: giao diện quản lý tập trung, giám sát hiệu năng và dung lượng. 

### 4.2  Lựa chọn hệ điều hành và phần mềm triển khai: 
#### 4.2.1. TrueNAS SCALE (Community Edition) - Hệ điều hành lưu trữ chuyên dụng 
TrueNAS SCALE được lựa chọn làm nền tảng lưu trữ tập trung nhờ khả năng đáp ứng tốt các yêu cầu về hiệu năng, an toàn dữ liệu và khả năng mở rộng. 
- Sức mạnh từ OpenZFS: TrueNAS SCALE sử dụng hệ thống tệp OpenZFS, cung cấp cơ chế phát hiện và tự sửa lỗi, giúp bảo vệ toàn vẹn dữ liệu lưu trữ. 
- Triển khai iSCSI trong hệ thống SAN: Trong mô hình bên dưới, TrueNAS SCALE hoạt động như một iSCSI Target, cung cấp các vùng lưu trữ (LUN) thông qua giao thức iSCSI. Các máy chủ và máy trạm sử dụng iSCSI Initiator để truy cập dữ liệu như ổ đĩa cục bộ.  
- Sao lưu và dự phòng: TrueNAS SCALE hỗ trợ Snapshot và ZFS Replication, cho phép đồng bộ dữ liệu giữa các hệ thống lưu trữ: 
    - Triển khai mô hình Primary - Backup 
    - Sử dụng cơ chế incremental (chỉ Snapshot hoặc truyền dữ liệu thay đổi) 
    - Giảm băng thông và tăng tốc độ sao lưu 
- Đảm bảo khả năng phục hồi nhanh 
- Khả năng mở rộng:  
    - Mở rộng dung lượng linh hoạt 
    - Tương thích với phần cứng hiện đại như SSD, NVMe 
    - Tương thích đa nền tảng như Windows, MacOS hoặc Linux 
- Giải pháp thương mại (Enterprise): Ngoài phiên bản mã nguồn mở, trong môi trường doanh nghiệp có thể cân nhắc các giải pháp lưu trữ thương mại nhằm đáp ứng yêu cầu cao hơn về hiệu năng và độ ổn định 
- Cung cấp phần cứng và phần mềm tích hợp sẵn 
- Hỗ trợ các công nghệ nâng cao như Fibre Channel 
- Có cơ chế dự phòng, giám sát và hỗ trợ kỹ thuật chuyên nghiệp 

#### 4.2.2. Windows - Nền tảng máy chủ 
Trong mô hình bên dưới, các máy trạm sử dụng Windows đóng vai trò là thiết bị truy cập dữ liệu từ hệ thống lưu trữ SAN. 

Các máy trạm sử dụng iSCSI Initiator để kết nối đến hệ thống lưu trữ thông qua giao thức iSCSI. Sau khi kết nối, các vùng lưu trữ (LUN) từ SAN sẽ được hệ điều hành nhận diện như ổ đĩa cục bộ, cho phép người dùng thực hiện các thao tác đọc/ghi dữ liệu như trên ổ cứng thông thường. 

Mô hình này giúp đơn giản hóa việc triển khai và phù hợp cho mục đích thử nghiệm, minh họa hoạt động của hệ thống SAN trong môi trường mạng nội bộ. (Trong môi trường thực tế, mô hình khuyến nghị là các máy chủ trung gian (ví dụ Windows Server) sẽ kết nối với SAN và cung cấp dịch vụ cho người dùng cuối nhằm đảm bảo hiệu năng và khả năng quản lý.) 

### 4.3  Thiết kế sơ đồ hệ thống 

#### 4.3.1. Sơ đồ logic (Logical Topology) 
![Sơ đồ logic của hệ thống SAN trong công ty ](/img/hinh4.1.png)
Hình 4.1: Sơ đồ logic của hệ thống SAN trong công ty 

#### 4.3.2. Sơ đồ vật lý (Physical Topology) 

![Sơ đồ vật lý tầng trệt của công ty](/img/hinh4.2.png)
Hình 4.2: Sơ đồ vật lý tầng trệt của công ty 

![Sơ đồ vật lý tầng 1 của công ty](/img/hinh4.3.png)
Hình 4.3: Sơ đồ vật lý tầng 1 của công ty 

![Sơ đồ vật lý tầng 2 của công ty](/img/hinh4.4.png)
Hình 4.4: Sơ đồ vật lý tầng 2 của công ty 

![Sơ đồ vật lý tổng quan của công ty](/img/hinh4.5.jpg)
Hình 4.5: Sơ đồ vật lý tổng quan của công ty 

![Chú thích các loại dây trong sơ đồ vật lý ](/img/hinh4.6.png)

Hình 4.6: Chú thích các loại dây trong sơ đồ vật lý 

### 4.4  Chi phí hệ thống 
| Hạng mục | Tên sản phẩm | Thông số kỹ thuật chi tiết | Số lượng | Thành tiền (VNĐ)|
|:-----|:----|:-----|:----:|-----:|
| SAN chính(Primary) | TrueNAS X10 2U | Single Controller, 32GB RAM, 10 x 2TB SAS 7.2K RPM, 3 năm Silver Support NBD (Mã #X10-20TB) | 1 | 380.000.000 |
| SAN dự phòng (Backup) | TrueNAS X10 2U | Single Controller, 32GB RAM, 10 x 2TB SAS 7.2K RPM, 3 năm Silver Support NBD (Mã #X10-20TB) | 1 | 380.000.000 |
| Switch SAN | MikroTik CRS317-1G16S+RM | 16 cổng SFP+ 10GbE, không quạt (hoặc quạt rất êm), nguồn dự phòng | 1 | 13.600.000 |
| Card mạng (HBAs) | Mellanox ConnectX-5 Dual Port | 10/25GbE PCIe cho các máy chủ cần truy xuất nhanh | 2 | 28.600.000 |
| Kết nối | Module SFP+ 10G và cáp DAC | Module SFP+ 10G và cáp DAC/Quang tương thích | 6 | 9.000.000 |
| Nguồn điện (UPS) | Santak Online C6K-LCD | 6kVA/5.4kW, Online Double Conversion, bảo vệ ZFS khỏi mất điện đột ngột | 1 | 44.500.000 |
| Triển khai và Phụ kiện | _ | Lắp đặt tủ rack, cấu hình Replication, iSCSI và đào tạo vận hành | 1 | 30.000.000 |
| ``Tổng cộng`` | **885.700.000** |

## CHƯƠNG 5: TRIỂN KHAI VÀ DEMO HỆ THỐNG SAN 

### 5.1  Tổng quan triển khai hệ thống 

Hệ thống SAN (Storage Area Network) được triển khai nhằm cung cấp giải pháp lưu trữ tập trung, hiệu năng cao và khả năng mở rộng linh hoạt cho doanh nghiệp. Trong mô hình này, giải pháp iSCSI SAN được lựa chọn do tính phổ biến, dễ triển khai và phù hợp với môi trường doanh nghiệp vừa và nhỏ. 

Kiến trúc hệ thống bao gồm các thành phần chính: 
- Máy chủ lưu trữ sử dụng TrueNAS SCALE  
- Hệ thống mạng SAN riêng biệt phục vụ truyền tải dữ liệu lưu trữ  
- Các máy client (Windows) đóng vai trò iSCSI Initiator  
- Hệ thống lưu trữ dự phòng (Backup SAN)  

Trong quá trình demo, các máy trạm kết nối trực tiếp đến hệ thống SAN để thực hiện kiểm thử truy cập dữ liệu. Mô hình này giúp minh họa rõ cách thức hoạt động của iSCSI trong môi trường mạng nội bộ. 

Máy chủ TrueNAS (và một số máy trạm Windows) được triển khai trên môi trường ảo hóa (VMware Workstation) nhằm phục vụ mục đích nghiên cứu và demo. 

### 5.2  Demo chi tiết

Chi tiết tại:
https://www.youtube.com/embed/FXNRfB4K9yw?si=VlKESNI_4Cz-v4VX

Mọi cấu hình đều được trình bày chi tiết trong [tài liệu](docs/trien-khai-he-thong-san-storage.pdf) tại chương 5


## CHƯƠNG 6: KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN 

### 6.1  Kết luận 

Trong bối cảnh nhu cầu lưu trữ dữ liệu ngày càng gia tăng, việc triển khai một hệ thống lưu trữ hiệu năng cao, ổn định và có khả năng mở rộng là yêu cầu cấp thiết đối với các doanh nghiệp hiện nay. Thông qua đề tài “Triển khai hệ thống SAN Storage”, nội dung nghiên cứu đã tập trung phân tích, thiết kế và đề xuất một giải pháp lưu trữ phù hợp với môi trường doanh nghiệp. 

Cụ thể, đề tài đã trình bày tổng quan về công nghệ SAN, các giao thức truyền tải như Fibre Channel, iSCSI và FCoE, cũng như các thành phần chính cấu thành hệ thống SAN. Bên cạnh đó, việc phân tích nhu cầu thực tế của doanh nghiệp đã giúp xây dựng được mô hình triển khai hợp lý, bao gồm hệ thống lưu trữ chính, hệ thống backup, hạ tầng mạng và nguồn điện dự phòng. 

Giải pháp được đề xuất không chỉ đảm bảo hiệu năng cao và khả năng truy xuất dữ liệu nhanh  chóng,  mà  còn  đáp  ứng  các  yêu  cầu  quan  trọng  như  tính  sẵn  sàng  cao  (High Availability), an toàn dữ liệu thông qua cơ chế snapshot và replication, cũng như khả năng mở rộng linh hoạt trong tương lai. Ngoài ra, việc mô phỏng triển khai hệ thống bằng các công cụ như TrueNAS và môi trường ảo hóa đã giúp kiểm chứng tính khả thi của giải pháp. 

Tuy nhiên, do giới hạn về thời gian và điều kiện thực hiện, đề tài vẫn còn một số hạn chế như chưa triển khai trên quy mô lớn thực tế, chưa tích hợp đầy đủ các giải pháp bảo mật nâng cao và chưa tối ưu hóa toàn diện về chi phí. 

Nhìn chung, đề tài đã hoàn thành mục tiêu đề ra, cung cấp một giải pháp SAN tương đối hoàn chỉnh, có thể áp dụng trong môi trường doanh nghiệp vừa và nhỏ, đồng thời làm nền tảng cho các nghiên cứu và triển khai thực tế trong tương lai. 

### 6.2  Hướng phát triển 

Trong tương lai, hệ thống SAN có thể được mở rộng và hoàn thiện hơn nhằm đáp ứng tốt hơn nhu cầu phát triển của doanh nghiệp. Một số hướng phát triển cụ thể như sau: 

Tích hợp backup dữ liệu lên Cloud: Xây dựng cơ chế sao lưu dữ liệu từ hệ thống SAN lên các nền tảng điện toán đám mây (AWS, Google Cloud Platform, Azure,...) nhằm tăng cường khả năng bảo vệ dữ liệu và đáp ứng mô hình backup 3-2-1. 

 Mở  rộng hỗ  trợ  đa nền tảng:  Không  chỉ  dừng  lại  ở  hệ  điều  hành  Windows,  hệ thống cần được tối ưu để hoạt động hiệu quả trên các nền tảng khác như Linux và macOS, đảm bảo khả  năng tương thích và linh hoạt trong môi trường đa hệ điều hành. 

Xây dựng hệ thống cảnh báo thông minh: Phát triển cơ chế giám sát và cảnh báo khi dung lượng lưu trữ vượt ngưỡng cho phép, giúp người quản trị chủ động trong việc mở rộng hoặc tối ưu tài nguyên. 

 Triển khai hệ thống Domain (Active Directory): Xây dựng hệ thống quản lý tập trung người dùng và tài nguyên thông qua Domain Controller, giúp nâng cao khả năng quản trị và bảo mật hệ thống. 

Tăng cường bảo mật và mã hóa dữ liệu: Áp dụng các công nghệ mã hóa dữ liệu (encryption) cho dữ liệu lưu trữ trên SAN, đảm bảo an toàn thông tin trước các nguy cơ truy cập trái phép hoặc rò rỉ dữ liệu. 


**TÀI LIỆU THAM KHẢO**

[1]  CloudFly, “SAN là gì? Các giao thức SAN phổ biến hiện nay,” CloudFly Blog, 20/12/2021. [Online]. Available: https://cloudfly.vn/blog/san-la-gi-cac-giao-thuc-san-pho-bien. [Truy cập: 10-04-2026]. 

[2]  V. T. Y. Nhi, “SAN (Storage Area Network) là gì?,” InterData Blog, 11/04/2023. [Online]. Available: https://interdata.vn/blog/san-storage-area-network-la-gi/. [Truy cập: 12-04-2026]. 

[3]  GeeksforGeeks, “Fibre Channel Layers,” GeeksforGeeks, 21/12/2022. [Online]. Available: https://www.geeksforgeeks.org/computer-networks/fibre-channel-layers/. [Truy cập: 05-04-2026]. 

[4]  OpenStorageNAS, “TrueNAS X10 Enterprise Storage System,” OpenStorageNAS, [Online]. Available: https://www.openstoragenas.com/truenas-x10.asp. [Truy cập: 23-04-2026]. 

[5]  Ecotek Canada Việt Nam, “Bộ lưu điện Santak True Online C6K-LCD 
(6kVA/5.4kW),” Ecotek Canada, [Online]. Available: https://ecotek-canada.vn/san-pham/san-pham-true-online/online-6kva-10kva/. [Truy cập: 23-04-2026]. 
