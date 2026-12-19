# SPECIFICATION
**Tác giả:** Đào Hoàng Minh

---

## I. Phân tích Dữ liệu đầu vào từ NASA SPHEREx

- **Nguồn dữ liệu:** https://irsa.ipac.caltech.edu/Missions/spherex.html (trang chứa dữ liệu thiên văn, API truy vấn, các công cụ và thư viện).

### 1. Ảnh quang phổ đã hiệu chỉnh (Lv2 Spectral Images)
- **Bản chất:** Là các ảnh bầu trời thực tế từ kính viễn vọng đã qua xử lý loại bỏ nhiễu kỹ thuật và hiệu chuẩn tọa độ thiên văn.
- **Công dụng:** Giải quyết bài toán phát hiện vật thể chuyển động.
- **Cấu trúc ảnh:** Ảnh bề mặt bầu trời chụp ở **102 dải bước sóng cận hồng ngoại (0.75 µm – 5.0 µm)** từ **6 mảng cảm biến (detector arrays)**. Mỗi file chứa nhiều lớp (**HDU**).

### 2. Định dạng file: Multi-Extension FITS (`.fits`)
Các lớp extension bên trong file dữ liệu bao gồm:

| Lớp Extension | Mô tả |
| :--- | :--- |
| **IMAGE** | Bản đồ độ sáng bề mặt đã hiệu chuẩn khoa học (đơn vị MJy/sr). |
| **WCS-WAVE** | Bản đồ gán bước sóng quang phổ cho từng pixel (từ 0.75 đến 5.0 µm, bao gồm 102 dải phổ của bộ lọc biến thiên tuyến tính LVF). |
| **VARIANCE** | Bản đồ sai số / độ bất định (uncertainty) của tín hiệu. |
| **FLAGS** | Các cờ chất lượng pixel (đánh dấu tia vũ trụ, điểm ảnh bão hòa, pixel chết). |
| **ZODI** | Mô hình loại trừ ánh sáng hoàng đạo (Zodiacal light model). |
| **EPSF** | Hàm phân bố điểm ảnh hiệu dụng (Point Spread Function). |

### 3. Phân loại dữ liệu theo đợt phát hành
- **Quick Release:** Phát hành nhanh hàng tuần.
- **Data Release (DR1, DR2,...):** Bản chuẩn hóa định kỳ sau mỗi chu kỳ 6 tháng quét toàn bộ bầu trời.

---

## II. Đặc tả Chức năng 1: Interactive Sky Map (Bản đồ bầu trời tương tác)

### 1. Bài toán kỹ thuật & Hướng tiếp cận
- Làm việc với dữ liệu FITS / quang phổ khối (Data Cubes) rất nặng, trình duyệt không thể tải trực tiếp file FITS về.
- **Giải pháp:** Thiết kế cơ chế **Cutout** (cắt vùng ảnh nhỏ theo `RA`/`Dec` qua API của NASA IRSA) hoặc render ảnh dạng **Tile / HiPS** (*Hierarchical Progressive Surveys*) tương tự Google Maps.
- **Tech stack:** API IRSA.

### 2. Đầu vào (Input) — Chia thành 2 chế độ tìm kiếm

#### 2.1. Tìm kiếm cơ bản (dành cho người mới)
- Do người mới tiếp cận không nhớ các con số tọa độ phức tạp và không biết các con số khoa học thể hiện điều gì, hệ thống cung cấp danh sách đề xuất tên thiên thể (giống một bảng tra cứu và xếp hạng các thiên thể được yêu thích nhất), thao tác đơn giản chỉ cần kéo thả và click.
- **Khám phá và Trending** (hiển thị mặc định khi click vào thanh search):
  - Top mục tiêu săn Planet X (VD: Sedna, 2012 VP113,...).
  - Hot search của tuần này.
- Khi người dùng chọn hoặc nhập tên thiên thể, hệ thống tự động chuyển đổi tên thiên thể sang 2 thông số tọa độ `RA` và `Dec`, tự động điền vào để người dùng chỉ cần bấm nút Search.
- **Bộ giải mã thiên thể (Name Resolver):**
  - Tích hợp API miễn phí của **CDS Sesame**, **SIMBAD** hoặc **NASA NED**.
  - Ví dụ: Khi người dùng gõ `Sedna`, hệ thống gọi request tới `https://cds.unistra.fr/cgi-bin/nph-sesame/-oxp/SNV?Sedna` và tự động nhảy đến tọa độ tương ứng.

#### 2.2. Tìm kiếm nâng cao / Chế độ Chuyên gia (Expert Mode)
- Có nút toggle bật chế độ nhập tay chính xác 3 thông số tọa độ:
  - **Ô 1 — `RA` (Right Ascension — Xích kinh):** Thông số vị trí thiên cầu.
  - **Ô 2 — `Dec` (Declination — Xích vĩ):** Thông số vị trí thiên cầu.
  - **Ô 3 — `FOV` (Field of View — Phạm vi nhìn / Zoom level):** Góc nhìn mở quan sát tính bằng độ (degree) hoặc phút góc (arcminute), hoạt động giống một chiếc ống nhòm (độ càng bé thì zoom càng chi tiết, độ càng lớn thì nhìn càng toàn cảnh).
- **Xử lý đầu vào:**
  - **Kiểm tra giới hạn** của 3 thông số (xác định cách xử lý khi nằm trong và ngoài giới hạn cho phép).
  - **Coordinate Converter:** Quy đổi hệ `HMS`/`DMS` hoặc phân giải tên sang `Decimal Degrees`.

### 3. Đầu ra (Output) — 3 tầng đầu ra sau khi bấm Search / Go

#### 3.1. Output 1: Output hiển thị (Visual Output trên bản đồ)
- **Camera trên bản đồ:** Tự động lia mượt mà (Pan / Fly-to) đến đúng tâm tọa độ bằng thuật toán **Slerp** (*Spherical Linear Interpolation*), thời gian chuyển khoảng **1.2 – 1.8 giây**.
- **Đánh dấu tọa độ (Markup):** Làm nổi bật vị trí mục tiêu để người dùng nhận diện ngay bằng các phương án:
  - Khoanh vùng bằng vòng tròn tiêu điểm hoặc tâm ngắm chữ thập (*Target Reticle / Crosshair*).
  - Một thẻ nổi nằm bên cạnh để chú thích (hiển thị tên vật thể, tọa độ thực và một nút bấm nhanh).
- **Ảnh bản đồ tương tác (Interactive WebGL Canvas):**
  - Vùng ảnh SPHEREx tại đúng tọa độ được tải về và hiển thị rõ nét.
  - Hỗ trợ kéo rê chuột (**Pan**), lăn chuột để **Zoom**.
  - Kéo thanh trượt để điều chỉnh **Brightness / Contrast** sử dụng **WebGL Shader** xử lý trực tiếp trên GPU máy khách, không cần tải lại ảnh.

#### 3.2. Output 2: Output dữ liệu (Data Output phía sau hệ thống)
- Trả về một gói ảnh cắt (**Image Cutout**) dạng `FITS` hoặc `PNG` từ kho dữ liệu NASA IRSA đúng kích thước `FOV` yêu cầu.
- Hiển thị danh sách metadata trong thanh thông số (**Inspector HUD Drawer**):
  - **Thời gian chụp (Observation Time):** Giúp người dùng và hệ thống xác định ảnh chụp ở Epoch nào; dùng để tính vận tốc khi so sánh sự dịch chuyển của thiên thể giữa 2 ảnh.
  - **Dải bước sóng (102 dải bước sóng):** Phục vụ phân tích các hiện tượng vật lý và hóa học.
  - **Độ sáng nền (Background Flux / Noise):** Cho biết khu vực có bị nhiễu sáng bởi bụi Ngân Hà hay ánh sáng hoàng đạo (*Zodiacal Light*) hay không → giúp hệ thống tự động cân chỉnh độ tương phản (**Auto-contrast / Histogram**).
  - **Cờ chất lượng (Quality Flags):** Hỗ trợ nhận diện vật thể là nhiễu hay thực sự là một hành tinh/thiên thể mới.
- **Nút Download Raw FITS Data:** Dành riêng cho các nhà khoa học / giám khảo tải số liệu gốc để nghiên cứu thêm.

#### 3.3. Output 3: Output trạng thái (URL State Output / URL Deep Linking)
- Thanh địa chỉ trình duyệt tự động cập nhật (URL tham số hóa), giúp người dùng copy link gửi cho đồng đội mở ra đúng vị trí đang quan sát ngay lập tức.
- **Đồng bộ hóa và xử lý hiệu năng:**
  - *Vấn đề tiềm ẩn:* Khi người dùng lăn chuột hoặc kéo bản đồ liên tục, nếu cập nhật URL mỗi mili-giây sẽ làm trình duyệt bị lag và hỏng lịch sử Back/Forward.
  - *Giải pháp:* Sử dụng cơ chế **Debounce (trì hoãn 300ms)** kết hợp `window.history.replaceState()`.

### 4. Vấn đề mở rộng của tính năng FOV ~ Zoom Level
- Hiện tại hệ thống trả ra một ảnh cắt (**Cutout**) hình vuông trích xuất từ tập dữ liệu của NASA nên vùng quan sát bị giới hạn trong khung ảnh đó.
- **Hướng mở rộng:** Khi zoom ra vẫn thấy được cutout nhưng xung quanh có thêm vùng rộng hơn từ các hình ảnh trích xuất bổ sung; cần đánh giá độ nặng và độ trễ khi tải cả một dải thay vì chỉ một vùng cutout.

---

## III. Đặc tả Chức năng 2: So sánh Vật thể ở 2 Thời điểm để Xác định Điểm Bất thường

### 1. Kỹ thuật Blink Comparator (Nhấp nháy đối chứng)
- **Nguyên lý:** Tái hiện phương pháp phát hiện Sao Diêm Vương năm 1930 — tự động nhấp nháy luân phiên giữa hai ảnh chụp cùng một vùng trời ở **Epoch 1** và **Epoch 2**. Vật thể di chuyển giữa hai ảnh nằm trong Hệ Mặt Trời hoặc ở gần; vật cố định nằm ngoài phạm vi. Mắt người lập tức bắt được đốm sáng nhảy vị trí (vật thể chuyển động) hoặc nhấp nháy độ sáng (vật thể biến quang).
- **Tần số chớp tối ưu:** **1 – 3 Hz** (có chức năng điều chỉnh nhịp nháy). Nếu `< 1 Hz` sẽ rất chậm; nếu `> 3 Hz` sẽ quá nhanh (gây cảm giác khung hình rung).
- **Dữ liệu & Cơ chế xử lý:**
  - Dữ liệu: `FITS` / `HDF5` / `Parquet`.
  - Cơ chế: Thuật toán căn chỉnh **Sub-pixel + PSF Matching** với tốc độ xử lý nhanh.
  - Tự động đồng bộ tọa độ **WCS (*World Coordinate System*)** của file FITS: WCS cho phép đổi qua lại giữa tọa độ pixel `(x, y)` trên ảnh và tọa độ thiên văn `(RA, Dec)`. Vì hai ảnh chụp ở hai đêm khác nhau có thể bị lệch, xoay hoặc khác tỉ lệ, WCS giúp ánh xạ cả hai về cùng một hệ tọa độ để sao nền trùng khít nhau, chỉ vật thể chuyển động mới nhảy vị trí khi nháy luân phiên.

#### Bảng dấu hiệu thị giác khi Blink

| Dấu hiệu thị giác khi Blink | Hiện tượng vật lý tương ứng |
| :--- | :--- |
| Đốm sáng nhảy qua lại giữa 2 điểm | **Vật thể chuyển động (Moving Object):** Tiểu hành tinh, sao chổi, hoặc sao lùn nâu có chuyển động riêng (*Proper Motion*) lớn. |
| Đốm sáng đứng yên nhưng "thở" (phình to / thu nhỏ, chớp tắt) | **Nguồn biến quang (Variable Source):** Sao biến quang thay đổi độ sáng chu kỳ, hoặc vụ nổ Siêu tân tinh (*Supernova*) mới bùng phát. |
| Đốm sáng chỉ xuất hiện ở đúng 1 frame, dạng vệt nhọn sắc nét | **Dị thường giả (False Positive / Artifact):** Tia vũ trụ (*Cosmic Ray*) đập vào cảm biến hoặc pixel chết của detector. |

### 2. Split-Screen & Data Overlay (So sánh song song & Chồng lớp danh mục)
- **So sánh Epoch 1 và Epoch 2 của SPHEREx:** Đặt 2 khung nhìn của 2 mốc thời gian cạnh nhau, kết hợp thanh trượt so sánh trực quan chia đôi màn hình (*Interactive Swipe Slider*).
- **Đối chiếu với khảo sát khác (WISE / Gaia):**
  - So sánh trực tiếp ảnh SPHEREx với ảnh WISE / Gaia không khả thi.
  - **Giải pháp:** Dùng **Data Overlay (Chồng lớp Vector)** — tải dữ liệu WISE / Gaia dưới dạng tọa độ, sau đó Frontend vẽ các vòng tròn mục tiêu (*Target circle / Marker*) đè lên ảnh SPHEREx. Khi người dùng click vào một đốm sáng trên ảnh SPHEREx, hệ thống đối chiếu tọa độ (**Cross-matching**) và hiện bảng thông tin.

### 3. Image Arithmetic (Trừ ảnh vi sai — Difference Imaging)
- Thực hiện phép tính ma trận điểm ảnh: `I(diff) = I(epoch2) - I(epoch1)`.
- **Hiệu quả thị giác:** Hàng triệu ngôi sao đứng yên ở nền sẽ bị triệt tiêu về mức `0` (màu xám tối). Bất kỳ vật thể nào chuyển động sẽ hiện lên dưới dạng một cặp đốm sáng – đốm tối liền kề (**Dipole Signature**).

### 4. Yêu cầu kỹ thuật bắt buộc: Căn chỉnh Sub-pixel trước khi trừ ảnh
- Kính viễn vọng không gian SPHEREx có độ phân giải không gian khoảng **6.2 arcsec/pixel**. Một ngôi sao trên ảnh chỉ là một đốm sáng nhỏ (*Point Spread Function — PSF*) rộng khoảng **2 – 3 pixel**.
- Khi tàu vũ trụ quay lại chụp vùng trời đó sau 6 tháng (Epoch 2), hệ thống định hướng (*attitude control*) luôn có sai số cơ học nhẹ làm khung hình lệch đi vài phần mười pixel.
- Nếu thực hiện phép trừ `Diff = |Epoch 2 - Epoch 1|` mà chưa căn chỉnh **sub-pixel**, phần rìa của mọi ngôi sao đứng yên sẽ không triệt tiêu hết. Hàng ngàn ngôi sao nền sẽ để lại hàng ngàn vết sáng hình lưỡi liềm hoặc cặp điểm sáng cạnh nhau, khiến thuật toán `blob_log` ở bước sau báo động giả (*False Positives*) toàn tập.

---

## IV. Thiết kế Giao diện (Frontend) & Tối ưu hóa Công nghệ

### 1. Các thành phần cần có trong giao diện (Frontend)
1. **Thanh Search Bar:** Thân thiện với người dùng, lấy đầu vào cho 3 thông số một cách dễ dàng:
   - Ô 1 (`RA`) & Ô 2 (`Dec`): Có placeholder hướng dẫn người dùng nhập vào.
   - Ô 3 (`FOV`): Dropdown chọn các tỷ lệ gợi ý (VD: `0.1`, `0.5`, `1.0`) hoặc thanh trượt zoom; đặt sẵn giá trị mặc định đủ gần để thấy rõ và đủ nhẹ để tải nhanh.
   - Nút bấm **Go / Search** hoặc phím **Enter**.
2. **Phần Output hiển thị:**
   - Thiết kế cho chế độ **1 Epoch**.
   - Thiết kế cho chế độ **chia đôi màn hình 2 Epoch**.
3. **Khung bản đồ (Frame):** Một phần diện tích chuyên biệt để nhúng bản đồ tương tác.
4. **Thanh hiển thị thông số (Inspector HUD Drawer):** Hiển thị 6 lớp thông số và nút **Download Raw FITS Data**.

### 2. Tối ưu hóa hiệu năng tải bản đồ
- **Curated Database (Bộ dữ liệu lưu sẵn):** Lưu trữ sẵn thông tin về các thiên thể phổ biến hay được tìm kiếm để tăng tốc độ truy xuất và giảm độ trễ tải bản đồ.
