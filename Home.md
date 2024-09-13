# VisionPro Toolbox Guide

> ## PMAlign Tool
Cho phép đào tạo một mẫu để định vị trong hình ảnh thời gian chạy. Việc tìm kiếm có thể bị hạn chế bởi một vùng tìm kiếm tùy chọn trong hình ảnh đầu vào.

![PMAlign Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/pmalign/pmalign-edit-control-intro.png)

> ## Caliper Tool
CaliperTool được sử dụng để đo chiều rộng của đối tượng, vị trí của các cạnh hoặc đặc điểm, cũng như vị trí và khoảng cách của các cặp cạnh trong hình ảnh.

![CaliperTool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/caliper/whole-edit-control.png)

Điều khiển chỉnh sửa Caliper Tool hỗ trợ các bộ đệm hình ảnh sau:
* Bộ đệm **Current.InputImage** chứa hình ảnh đầu vào hiện tại của công cụ Caliper. Nó sẽ kiểm tra vùng chiếu trong InputImage và xác định số cạnh hoặc cặp cạnh dựa trên các tiêu chí được xác định trong tab Settings. Kết quả của tìm kiếm này có thể được xem trên tab Results.
* Bộ đệm **LastRun.InputImage** hiển thị hình ảnh cuối cùng mà công cụ chạy trên đó. Có thể sử dụng tab Đồ họa để chỉ định kết quả công cụ cần hiển thị, chẳng hạn như các cạnh được tìm thấy trong quá trình tìm kiếm.
* Bộ đệm **LastRun.TransformedRegion** hiển thị cận cảnh vùng chiếu và có thể phủ lên đó hai biểu đồ. Một biểu đồ hiển thị **GetProjectionValues** ​​và biểu đồ còn lại hiển thị **GetFilteredValue**.

> ## Blob Tool
BlobTool được sử dụng để tìm kiếm các hình dạng khép kín hai chiều trong hình ảnh.

![BlobTool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/blob/blob-control.png).

Điều khiển chỉnh sửa công cụ Blob hỗ trợ các bộ đệm hình ảnh sau:
* **Current.InputImage** cung cấp hình ảnh đầu vào cho công cụ Blob.
* **LastRun.InputImage** hiển thị hình ảnh mà công cụ phân tích lần cuối .
* Bộ đệm **Current.Histogram** hiển thị biểu đồ của **InputImage** hiện tại bên trong vùng quan tâm, nếu có.
* Bộ đệm **LastRun.Histogram** hiển thị biểu đồ trong vùng quan tâm của hình ảnh cuối cùng mà công cụ chạy trên đó.
* Bộ đệm **LastRun.BlobImageUnfiltered** hiển thị hình ảnh được tạo từ dữ liệu blob đã trích xuất.
* Bộ đệm **LastRun.BlobImage** hiển thị hình ảnh được tạo từ dữ liệu blob đã trích xuất, không bao gồm các blob đã được lọc ra.

> ## Checkerboard Calibration Tool
CheckerboardCalibrationTool sử dụng để hiệu chuẩn ứng dụng sao cho ứng dụng trả về kết quả theo giá trị thực tế có ý nghĩa. Bằng cách thêm công cụ hiệu chuẩn Checkerboard vào ứng dụng, các công cụ bạn sử dụng để phân tích hình ảnh có thể trả về kết quả theo đơn vị đo lường cụ thể như inch, cm, milimét, v.v.

![CheckerboardCalibrationTool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/checkerboard-calibration/full-control.png)

> ## Copy Region Tool
CopyRegionTool cung cấp giao diện người dùng đồ họa cho API CopyRegionTool, có thể sử dụng trong ứng dụng Vision của mình để thực hiện bất kỳ thao tác nào sau đây: 
* Sao chép một phần hình ảnh đầu vào sang hình ảnh đầu ra mới.
* Sao chép một phần hình ảnh đầu vào vào hình ảnh đích hiện có.
* Điền một phần của vùng đầu vào bằng một giá trị xám không đổi.

![CopyRegionTool ](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/copy-region/full-control.png)

> ## Find Circle Tool
Sử dụng Find Circle Tool để định cấu hình một loạt công cụ Caliper trên một vùng tròn được chỉ định của hình ảnh để xác định vị trí nhiều điểm cạnh, cung cấp các điểm cạnh này cho công cụ Phù hợp vòng tròn bên dưới và trả về vòng tròn phù hợp nhất với các điểm đầu vào đó trong khi tạo ra lỗi bình phương trung bình căn bậc hai nhỏ nhất (RMSError).

![Find Circle Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/find-circle/find-circle-whole-control.png)

> ## Find Ellipse Tool
Sử dụng Find Ellipse Tool để cấu hình một loạt công cụ Caliper trên một vùng hình elip được chỉ định của một hình ảnh để xác định nhiều điểm cạnh, cung cấp các điểm cạnh này cho công cụ Phù hợp với hình elip bên dưới và trả về hình elip phù hợp nhất với các điểm đó trong khi tạo ra lỗi bình phương trung bình căn bậc hai nhỏ nhất (RMSError).

![Find Ellipse Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/find-ellipse/find-ellipse-whole-control.png)

> ## Find Line Tool
Sử dụng Find Line Tool để cấu hình một loạt công cụ Caliper trên một vùng cụ thể của hình ảnh để xác định nhiều điểm cạnh và trả về đường phù hợp nhất với các điểm đầu vào đó trong khi tạo ra điểm cao nhất dựa trên hàm tính điểm bạn chọn và lỗi bình phương trung bình căn bậc hai nhỏ nhất (RMSError).

![Find Line Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/find-line/find-line-whole-control.png)

> ## Fit Circle Tool
Công cụ này lấy một tập hợp các điểm đầu vào và trả về hình tròn phù hợp nhất với các điểm đầu vào đó trong khi tạo ra lỗi bình phương trung bình căn bậc hai (RMSError) nhỏ nhất. Fit Circle Tool yêu cầu tối thiểu ba điểm đầu vào.

![Fit Circle Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/fit-circle/fit-circle-whole-edit-control.png)

> ## Fit Line Tool
Công cụ này lấy một tập hợp các điểm đầu vào và trả về đường thẳng phù hợp nhất với các điểm đầu vào đó trong khi tạo ra lỗi bình phương trung bình căn bậc hai (RMSError) nhỏ nhất. Fit Line Tool yêu cầu tối thiểu hai điểm đầu vào.

![Fit Line Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/fit-line/fit-line-whole-control.png)

> ## Fit Ellipse Tool
Công cụ này lấy một tập hợp các điểm đầu vào và trả về hình elip phù hợp nhất với các điểm đầu vào đó trong khi tạo ra lỗi bình phương trung bình căn bậc hai (RMSError) nhỏ nhất. Fit Ellipse Tool yêu cầu tối thiểu năm điểm đầu vào.

![Fit Ellipse Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/fit-ellipse/fit-ellipse-whole-control.png)

> ## Fixture Tool
Fixture Tool dùng để tạo không gian tọa độ mới dựa trên tính năng tìm thấy trong hình ảnh thời gian chạy. Các công cụ Vision được thêm vào hệ tọa độ mới này sẽ phân tích các phần chính xác của hình ảnh bất kể đối tượng đang kiểm tra thay đổi vị trí, xoay hay thay đổi tỷ lệ như thế nào. 

![Fixture Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/fixture/fixture-a.png)

> ## Histogram Tool
Sử dụng Histogram Tool để tạo ra sự phân bố các giá trị cường độ pixel trong các hình ảnh thu được. Công cụ này tính toán các phép đo thống kê cơ bản của các pixel trong một hình ảnh như giá trị trung bình và trung vị, độ lệch chuẩn và phương sai. Công cụ này cũng có thể hiển thị biểu diễn đồ họa của histogram hình ảnh làm nổi bật các kết quả riêng lẻ như giá trị trung bình và trung vị của dữ liệu histogram.

![Histogram Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/histogram/control-reference-histogram-full-control.png)

> ## ID Tool
ID Tool cung cấp giao diện người dùng đồ họa cho API IDTool, được sử dụng để định vị và giải mã các ký hiệu 1D và 2D. ID Tool nhận dạng 15 ký hiệu khác nhau, bao gồm Mã 39, Mã 128, UPC/EAN và Ma trận dữ liệu.

![ID Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/id/id-tool-whole-control.png)

> ## Image Convert Tool
Image Convert Tool cung cấp giao diện người dùng đồ họa cho API ImageConvertTool, được sử dụng để chuyển đổi hình ảnh từ định dạng này sang định dạng khác.

![Image Convert Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/image-convert/image-convert-whole-control.png)

> ## Image Sharpness Tool
Sử dụng để đo độ sắc nét của hình ảnh được đo bằng các giá trị xám của các điểm ảnh liền kề. Công cụ trả về điểm sắc nét có thể so sánh với các hình ảnh khác của cùng một cảnh với các thiết lập khác nhau cho tiêu điểm ống kính. Các ứng dụng thị giác sử dụng công cụ Độ sắc nét của hình ảnh để tạo ra thiết lập tiêu điểm tốt nhất cho một cảnh cụ thể của đối tượng đang được kiểm tra.

![Image Sharpness Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/image-sharpness/sharp_a.png)

> ## OCRMax Tool
Sử dụng để đọc một chuỗi ký tự duy nhất trong ảnh thang độ xám 8 bit hoặc ảnh thang độ xám 16 bit.

![OCRMax Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/ocrmax/ocrmax-whole-control.png)

> ## OCVMax Tool
Sử dụng OCVMax Tool để xác minh rằng một hoặc nhiều chuỗi ký tự trong hình ảnh có chứa các ký tự mong đợi ở mỗi vị trí hay không. Các ứng dụng thị giác thường sử dụng OCV để xác minh mã lô, mã ngày, ngày hết hạn và các thông tin khác được in trên sản phẩm hoặc bao bì.

OCVMax Tool hỗ trợ giao diện người dùng cho phép chọn tệp phông chữ, chỉ định chuỗi ký tự để xác minh và sửa đổi mảng tham số tìm kiếm hình ảnh để định vị thành công toàn bộ chuỗi và các ký tự riêng lẻ trong chuỗi ở mỗi hình ảnh thu được.

![OCVMax Tool](https://support.cognex.com/docs/vpromx_1000/web/en/visionpro/Content/Images/control-reference/ocvmax/whole-control.png)
