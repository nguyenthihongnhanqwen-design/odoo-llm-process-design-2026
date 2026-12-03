# I. Mức độ dễ – 5 bài toán

Level 1 – Basic

## Bài 1\. Thiết kế quy trình bán hàng tại cửa hàng điện máy

1\. Bối cảnh

Công ty Điện Máy X chuyên kinh doanh các sản phẩm điện tử và gia dụng như tivi, tủ lạnh, máy giặt. Hiện tại, doanh nghiệp đang sử dụng phương pháp quản lý bán hàng thủ công, chưa có hệ thống quản lý đơn hàng tập trung. Điều này khiến nhân viên mất nhiều thời gian kiểm tra hàng hóa và xử lý giao dịch.

2\. Quy trình hiện tại

1. Khách hàng đến cửa hàng và lựa chọn sản phẩm.  
2. Khách hàng yêu cầu nhân viên tư vấn về sản phẩm.  
3. Nhân viên kiểm tra giá bán và số lượng tồn kho bằng Excel.  
4. Nếu còn hàng, nhân viên ghi nhận thông tin mua hàng vào sổ.  
5. Khách hàng thanh toán bằng tiền mặt hoặc chuyển khoản.  
6. Nhân viên xác nhận thanh toán và xuất hóa đơn.  
7. Nhân viên bàn giao sản phẩm cho khách hàng.

3\. Yêu cầu

* Quản lý danh sách sản phẩm và giá bán.  
* Kiểm tra số lượng tồn kho trước khi lập đơn hàng.  
* Chỉ cho phép tạo đơn hàng khi sản phẩm còn đủ số lượng.  
* Hỗ trợ thanh toán bằng tiền mặt và chuyển khoản.  
* Cập nhật trạng thái đơn hàng sau khi thanh toán.  
* Lưu trữ thông tin giao dịch để tra cứu.

## Bài 2\. Thiết kế quy trình bán hàng trực tuyến

1\. Bối cảnh

Công ty thời trang ABC kinh doanh quần áo thông qua website thương mại điện tử. Số lượng đơn hàng ngày càng tăng nhưng doanh nghiệp vẫn xử lý đơn hàng bằng cách kiểm tra thông tin thủ công. Điều này dẫn đến tình trạng xác nhận đơn chậm và sai sót thông tin giao hàng.

2\. Quy trình hiện tại

1. Khách hàng truy cập website và lựa chọn sản phẩm.  
2. Khách hàng thêm sản phẩm vào giỏ hàng.  
3. Khách hàng nhập họ tên, số điện thoại và địa chỉ giao hàng.  
4. Đơn hàng được gửi đến nhân viên kinh doanh.  
5. Nhân viên kiểm tra thông tin và tồn kho.  
6. Nhân viên gọi điện xác nhận đơn hàng.  
7. Sau khi xác nhận, nhân viên chuyển thông tin cho bộ phận giao hàng.  
8. Đơn hàng được giao đến khách hàng.

3\. Yêu cầu

* Cho phép khách hàng lựa chọn sản phẩm và tạo giỏ hàng.  
* Kiểm tra tính hợp lệ của thông tin giao hàng.  
* Tự động kiểm tra tồn kho khi khách đặt hàng.  
* Hỗ trợ thanh toán COD và chuyển khoản.  
* Phân loại đơn hàng theo phương thức thanh toán.  
* Cho phép nhân viên xác nhận hoặc từ chối đơn hàng.  
* Cập nhật trạng thái đơn hàng trong quá trình xử lý.

## Bài 3\. Thiết kế quy trình báo giá sản phẩm

1\. Bối cảnh

Công ty Nội Thất Home chuyên cung cấp bàn ghế, tủ và thiết bị nội thất cho khách hàng cá nhân và doanh nghiệp. Nhân viên kinh doanh thường xuyên nhận yêu cầu báo giá nhưng việc lập và quản lý báo giá vẫn được thực hiện bằng Excel và email riêng lẻ.

2\. Quy trình hiện tại

1. Khách hàng liên hệ công ty để yêu cầu báo giá.  
2. Nhân viên kinh doanh tiếp nhận thông tin sản phẩm và số lượng.  
3. Nhân viên kiểm tra bảng giá sản phẩm.  
4. Nhân viên lập báo giá bằng Excel.  
5. Nhân viên gửi báo giá qua email cho khách hàng.  
6. Khách hàng xem xét và phản hồi.  
7. Nếu đồng ý, nhân viên tạo đơn bán hàng.  
8. Nếu không đồng ý, nhân viên lưu báo giá và kết thúc giao dịch.

3\. Yêu cầu

* Tiếp nhận và lưu trữ yêu cầu báo giá.  
* Quản lý danh sách sản phẩm và bảng giá.  
* Tự động tính tổng giá trị báo giá.  
* Cho phép điều chỉnh báo giá trước khi gửi khách hàng.  
* Theo dõi trạng thái báo giá: Nháp, Đã gửi, Đã chấp nhận, Đã từ chối, Hết hạn.  
* Chỉ chuyển báo giá thành đơn bán hàng khi khách hàng đồng ý.  
* Lưu lịch sử thay đổi báo giá.

## Bài 4\. Thiết kế quy trình bán hàng cho khách hàng doanh nghiệp (B2B)

1\. Bối cảnh

Công ty Văn Phòng Xanh chuyên phân phối giấy in, bút viết và thiết bị văn phòng cho các doanh nghiệp. Khách hàng thường đặt hàng với số lượng lớn và có nhu cầu thanh toán theo hợp đồng hoặc công nợ.

2\. Quy trình hiện tại

1. Khách hàng gửi yêu cầu mua hàng qua email hoặc điện thoại.  
2. Nhân viên kinh doanh tiếp nhận thông tin.  
3. Nhân viên kiểm tra thông tin khách hàng và sản phẩm.  
4. Nhân viên lập báo giá và gửi khách hàng.  
5. Khách hàng xác nhận báo giá.  
6. Nhân viên lập đơn bán hàng và chuyển cho bộ phận kho.  
7. Bộ phận kho chuẩn bị hàng và chuyển cho bộ phận giao hàng.  
8. Kế toán ghi nhận thanh toán hoặc công nợ.

3\. Yêu cầu

* Quản lý thông tin khách hàng doanh nghiệp.  
* Phân loại khách hàng theo nhóm và chính sách giá.  
* Hỗ trợ lập báo giá và đơn bán hàng.  
* Cho phép thanh toán ngay hoặc thanh toán công nợ.  
* Kiểm tra hạn mức công nợ trước khi xác nhận đơn hàng.  
* Theo dõi trạng thái giao hàng và thanh toán.  
* Quản lý lịch sử mua hàng của từng doanh nghiệp.

## Bài 5\. Thiết kế quy trình hủy đơn hàng

1\. Bối cảnh

Công ty XYZ kinh doanh sản phẩm gia dụng trực tuyến. Doanh nghiệp thường xuyên nhận được yêu cầu hủy đơn từ khách hàng do thay đổi nhu cầu hoặc đặt nhầm sản phẩm. Tuy nhiên, việc xử lý hủy đơn chưa được thống nhất giữa bộ phận kinh doanh, kho và kế toán.

2\. Quy trình hiện tại

1. Khách hàng liên hệ nhân viên để yêu cầu hủy đơn.  
2. Nhân viên tìm kiếm thông tin đơn hàng.  
3. Nhân viên liên hệ bộ phận kho để kiểm tra tình trạng chuẩn bị hàng.  
4. Nếu hàng chưa giao cho đơn vị vận chuyển, nhân viên thông báo kho dừng xử lý.  
5. Nếu hàng đã giao, nhân viên liên hệ đơn vị vận chuyển để yêu cầu thu hồi.  
6. Nếu khách đã thanh toán, kế toán thực hiện hoàn tiền.  
7. Nhân viên cập nhật trạng thái đơn hàng trên Excel.

3\. Yêu cầu

* Tiếp nhận yêu cầu hủy đơn từ khách hàng.  
* Kiểm tra trạng thái đơn hàng trước khi xử lý.  
* Chỉ cho phép hủy trực tiếp khi đơn hàng chưa bàn giao cho đơn vị vận chuyển.  
* Đối với đơn đã giao vận chuyển, phải có quy trình thu hồi.  
* Tự động thông báo cho kho và kế toán khi có yêu cầu hủy.  
* Thực hiện hoàn tiền nếu khách hàng đã thanh toán.  
* Lưu lý do hủy và lịch sử xử lý.

# II. Mức độ trung bình – 5 bài toán

Level 2 – Intermediate

## Bài 6\. Thiết kế quy trình bán hàng có chính sách chiết khấu

1\. Bối cảnh

Công ty TechPro chuyên phân phối máy tính và thiết bị công nghệ. Doanh nghiệp áp dụng chính sách chiết khấu theo giá trị đơn hàng nhằm thu hút khách hàng. Tuy nhiên, nhân viên kinh doanh thường tự ý điều chỉnh giá bán, gây khó khăn cho việc kiểm soát doanh thu và lợi nhuận.

2\. Quy trình hiện tại

1. Khách hàng gửi yêu cầu mua sản phẩm.  
2. Nhân viên kinh doanh kiểm tra sản phẩm và giá bán.  
3. Nhân viên lập báo giá cho khách hàng.  
4. Nhân viên tự quyết định mức chiết khấu.  
5. Khách hàng xác nhận mua hàng.  
6. Nhân viên tạo đơn bán hàng.  
7. Đơn hàng được chuyển sang bộ phận kho và kế toán.

3\. Yêu cầu

Doanh nghiệp áp dụng chính sách chiết khấu:

| Giá trị đơn hàng | Mức chiết khấu |
| ----- | ----- |
| Dưới 10 triệu | 0% |
| Từ 10–50 triệu | 5% |
| Trên 50 triệu | 10% |

*   
  Hệ thống tự động tính mức chiết khấu theo giá trị đơn hàng.  
* Nhân viên chỉ được phép áp dụng chiết khấu tối đa 5%.  
* Mức chiết khấu trên 5% phải được trưởng phòng phê duyệt.  
* Không cho phép xác nhận đơn hàng khi chưa hoàn thành phê duyệt.  
* Lưu lịch sử chiết khấu và người phê duyệt.

## Bài 7\. Thiết kế quy trình bán hàng khi tồn kho không đủ

1\. Bối cảnh

Công ty Electronics Pro chuyên phân phối thiết bị điện tử. Doanh nghiệp thường xuyên nhận đơn hàng với số lượng lớn nhưng lượng tồn kho không phải lúc nào cũng đáp ứng được nhu cầu. Hiện tại, nhân viên Sales phải liên hệ thủ công với bộ phận kho và mua hàng để xác định khả năng cung ứng.

2\. Quy trình hiện tại

1. Khách hàng gửi yêu cầu mua hàng.  
2. Nhân viên kinh doanh tiếp nhận và lập đơn hàng.  
3. Nhân viên liên hệ bộ phận kho để kiểm tra tồn kho.  
4. Nếu đủ hàng, kho xác nhận và chuẩn bị giao hàng.  
5. Nếu thiếu hàng, nhân viên liên hệ bộ phận mua hàng.  
6. Bộ phận mua hàng kiểm tra khả năng đặt thêm hàng từ nhà cung cấp.  
7. Nhân viên thông báo lại thời gian giao hàng cho khách.  
8. Sau khi có đủ hàng, kho tiếp tục xử lý đơn hàng.

3\. Yêu cầu

* Tự động kiểm tra tồn kho khi lập đơn bán hàng.  
* Nếu đủ hàng, cho phép tiếp tục quy trình giao hàng.  
* Nếu thiếu hàng, xác định số lượng còn thiếu.  
* Hỗ trợ tạo yêu cầu mua hàng để bổ sung tồn kho.  
* Cho phép giao hàng một phần nếu khách hàng đồng ý.  
* Thông báo thời gian giao hàng dự kiến cho khách.  
* Đồng bộ thông tin giữa Sales, Inventory và Purchase.

## Bài 8\. Thiết kế quy trình bán hàng trả góp

1\. Bối cảnh

Công ty Mobile World chuyên kinh doanh điện thoại và thiết bị công nghệ. Doanh nghiệp hợp tác với ngân hàng để cung cấp dịch vụ mua hàng trả góp. Tuy nhiên, quy trình hiện tại xử lý hồ sơ qua nhiều bước thủ công, khiến khách hàng phải chờ đợi lâu.

2\. Quy trình hiện tại

1. Khách hàng lựa chọn sản phẩm và đăng ký mua trả góp.  
2. Nhân viên tư vấn điều kiện trả góp.  
3. Nhân viên tiếp nhận giấy tờ cá nhân của khách hàng.  
4. Nhân viên gửi hồ sơ đến ngân hàng.  
5. Ngân hàng kiểm tra và phản hồi kết quả.  
6. Nếu được duyệt, khách hàng ký hợp đồng và thanh toán khoản trả trước.  
7. Nhân viên tạo đơn hàng và chuyển kho giao sản phẩm.  
8. Nếu bị từ chối, nhân viên thông báo cho khách hàng.

3\. Yêu cầu

* Quản lý hồ sơ đăng ký trả góp.  
* Kiểm tra tính đầy đủ của hồ sơ trước khi gửi ngân hàng.  
* Theo dõi trạng thái xét duyệt của ngân hàng.  
* Nếu được duyệt, cho phép khách hàng xác nhận hợp đồng.  
* Nếu bị từ chối, cho phép khách chuyển sang thanh toán trực tiếp hoặc hủy giao dịch.  
* Chỉ tạo đơn hàng giao sản phẩm khi đáp ứng điều kiện thanh toán trả trước.  
* Lưu kết quả xét duyệt và thông tin hợp đồng.

## Bài 9\. Thiết kế quy trình quản lý khách hàng tiềm năng đến chốt đơn

1\. Bối cảnh

Công ty SoftBiz chuyên cung cấp phần mềm quản lý doanh nghiệp. Doanh nghiệp nhận được nhiều thông tin khách hàng từ website, mạng xã hội và sự kiện. Tuy nhiên, việc phân công nhân viên chăm sóc và theo dõi khách hàng chưa có quy trình thống nhất, dẫn đến bỏ sót khách hàng tiềm năng.

2\. Quy trình hiện tại

1. Marketing thu thập thông tin khách hàng từ nhiều nguồn.  
2. Thông tin khách hàng được lưu vào Excel.  
3. Trưởng phòng Sales phân công khách hàng cho nhân viên.  
4. Nhân viên liên hệ và tìm hiểu nhu cầu.  
5. Nếu khách hàng quan tâm, nhân viên tư vấn và giới thiệu sản phẩm.  
6. Nhân viên lập báo giá và gửi khách hàng.  
7. Nếu khách hàng đồng ý, nhân viên lập đơn bán hàng.  
8. Nếu khách hàng từ chối, nhân viên ghi chú lý do thất bại.

3\. Yêu cầu

* Tập trung quản lý Lead từ nhiều nguồn.  
* Tự động phân công Lead cho nhân viên kinh doanh.  
* Phân loại khách hàng theo mức độ tiềm năng.  
* Quản lý các giai đoạn: New Lead, Qualified, Opportunity, Quotation, Won và Lost.  
* Theo dõi lịch sử liên hệ và hoạt động chăm sóc.  
* Cho phép chuyển Opportunity thành báo giá và đơn hàng.  
* Thống kê tỷ lệ chuyển đổi khách hàng theo nhân viên và nguồn Lead.

## Bài 10\. Thiết kế quy trình đổi trả sản phẩm

1\. Bối cảnh

Công ty HomeTech chuyên kinh doanh thiết bị gia dụng. Doanh nghiệp cho phép khách hàng đổi trả sản phẩm trong vòng 7 ngày kể từ ngày nhận hàng nếu sản phẩm bị lỗi kỹ thuật hoặc giao sai sản phẩm. Tuy nhiên, hiện tại quy trình đổi trả chưa được liên kết với quản lý kho và kế toán.

2\. Quy trình hiện tại

1. Khách hàng liên hệ nhân viên để yêu cầu đổi trả.  
2. Nhân viên kiểm tra hóa đơn mua hàng.  
3. Nhân viên kiểm tra ngày giao hàng.  
4. Khách hàng mang sản phẩm đến cửa hàng hoặc gửi về trung tâm bảo hành.  
5. Bộ phận kỹ thuật kiểm tra sản phẩm.  
6. Nếu đủ điều kiện, nhân viên thông báo phương án đổi sản phẩm hoặc hoàn tiền.  
7. Kế toán và kho xử lý thủ công theo từng trường hợp.  
8. Nhân viên cập nhật kết quả đổi trả.

3\. Yêu cầu

* Tiếp nhận yêu cầu đổi trả gắn với đơn hàng gốc.  
* Kiểm tra thời gian đổi trả không quá 7 ngày.  
* Kiểm tra lý do đổi trả và tình trạng sản phẩm.  
* Phân loại sản phẩm: Có thể nhập lại kho, cần sửa chữa hoặc không thể tái sử dụng.  
* Cho phép đổi sản phẩm hoặc hoàn tiền khi đủ điều kiện.  
* Tự động cập nhật tồn kho sau khi tiếp nhận hàng trả.  
* Đồng bộ dữ liệu giữa Sales, Inventory, Accounting và bộ phận kỹ thuật.

# III. Mức độ khó – 5 bài toán

Level 3 – Advanced

## Bài 11\. Thiết kế quy trình Sales-to-Cash cho doanh nghiệp phân phối

1\. Bối cảnh

Công ty ABC chuyên phân phối thiết bị công nghiệp cho các nhà máy và doanh nghiệp sản xuất. Doanh nghiệp có nhiều phòng ban tham gia vào hoạt động bán hàng như Sales, Kho, Giao vận và Kế toán. Hiện tại, mỗi phòng ban sử dụng một phần mềm riêng, dữ liệu không được đồng bộ.

2\. Quy trình hiện tại

1. Khách hàng gửi yêu cầu mua hàng qua email hoặc điện thoại.  
2. Nhân viên Sales kiểm tra thông tin khách hàng và lập báo giá.  
3. Khách hàng xác nhận báo giá.  
4. Nhân viên tạo đơn bán hàng và gửi thông tin cho kho.  
5. Bộ phận kho kiểm tra tồn kho và chuẩn bị hàng.  
6. Nếu thiếu hàng, kho thông báo cho Sales để liên hệ bộ phận mua hàng.  
7. Bộ phận giao vận thực hiện giao hàng.  
8. Kế toán lập hóa đơn dựa trên thông tin Sales gửi.  
9. Kế toán theo dõi công nợ và xác nhận thanh toán.  
10. Nhân viên tổng hợp dữ liệu doanh thu thủ công.

3\. Yêu cầu

* Quản lý tập trung khách hàng, báo giá và đơn bán hàng.  
* Kiểm tra hạn mức tín dụng và công nợ khách hàng.  
* Kiểm tra, giữ hàng tồn kho và xử lý thiếu hàng.  
* Hỗ trợ giao hàng một lần hoặc nhiều lần.  
* Tạo hóa đơn dựa trên số lượng thực tế được giao.  
* Quản lý công nợ và thanh toán.  
* Xử lý trường hợp giao hàng thất bại hoặc hủy đơn.  
* Đồng bộ dữ liệu giữa Sales, Inventory, Purchase, Delivery và Accounting.  
* Cung cấp báo cáo doanh thu và tình trạng công nợ.

## Bài 12\. Thiết kế quy trình Sales cho doanh nghiệp nhiều chi nhánh

1\. Bối cảnh

Tập đoàn Retail Group chuyên kinh doanh thiết bị điện tử với 5 chi nhánh tại TP.HCM, Hà Nội, Đà Nẵng, Cần Thơ và Hải Phòng. Hiện tại, mỗi chi nhánh có quy trình bán hàng, quản lý giá và tồn kho riêng. Ban lãnh đạo muốn triển khai ERP để quản lý tập trung nhưng vẫn đảm bảo quyền chủ động cho từng chi nhánh.

2\. Quy trình hiện tại

1. Khách hàng liên hệ hoặc đến một chi nhánh để mua sản phẩm.  
2. Nhân viên kiểm tra bảng giá và tồn kho của chi nhánh.  
3. Nhân viên lập báo giá và xác nhận đơn hàng.  
4. Nếu chi nhánh không đủ hàng, nhân viên liên hệ các chi nhánh khác qua điện thoại.  
5. Nếu chi nhánh khác có hàng, hai bên thống nhất chuyển hàng.  
6. Nhân viên thông báo thời gian giao hàng cho khách.  
7. Kế toán từng chi nhánh tổng hợp doanh thu riêng.  
8. Ban lãnh đạo nhận báo cáo tổng hợp vào cuối tháng.

3\. Yêu cầu

* Quản lý tập trung khách hàng, sản phẩm và bảng giá.  
* Mỗi chi nhánh quản lý tồn kho riêng.  
* Cho phép thiết lập chương trình khuyến mãi theo khu vực.  
* Phân quyền nhân viên và trưởng chi nhánh.  
* Quy định hạn mức chiết khấu theo từng cấp quản lý.  
* Hỗ trợ kiểm tra tồn kho giữa các chi nhánh.  
* Cho phép điều chuyển hàng để đáp ứng đơn bán hàng.  
* Quản lý doanh thu theo từng chi nhánh và toàn hệ thống.  
* Đảm bảo dữ liệu được đồng bộ trên ERP.

## Bài 13\. Tối ưu quy trình Sales cho doanh nghiệp thương mại điện tử tăng trưởng nhanh

1\. Bối cảnh

Công ty E-Commerce Plus kinh doanh sản phẩm tiêu dùng trực tuyến. Trong vòng một năm, số lượng đơn hàng tăng từ 500 lên 10.000 đơn mỗi ngày. Quy trình xử lý hiện tại không còn đáp ứng được quy mô hoạt động, gây ra tình trạng đơn hàng tồn đọng, sai thông tin và giao hàng chậm.

2\. Quy trình hiện tại

1. Khách hàng đặt hàng trên website.  
2. Nhân viên nhận thông báo có đơn hàng mới.  
3. Nhân viên kiểm tra thông tin khách hàng và sản phẩm.  
4. Nhân viên gọi điện xác nhận đơn hàng.  
5. Nhân viên kiểm tra tồn kho với bộ phận kho.  
6. Nếu đủ hàng, nhân viên gửi yêu cầu chuẩn bị hàng.  
7. Kho chuẩn bị và bàn giao cho đơn vị vận chuyển.  
8. Nhân viên cập nhật trạng thái đơn hàng thủ công.  
9. Khi khách hàng yêu cầu hỗ trợ, nhân viên phải tìm kiếm thông tin từ nhiều nguồn.

3\. Yêu cầu

* Tự động tiếp nhận và kiểm tra đơn hàng.  
* Tự động phát hiện thông tin thiếu hoặc không hợp lệ.  
* Phân loại và ưu tiên đơn hàng theo mức độ khẩn cấp.  
* Kiểm tra tồn kho theo thời gian thực.  
* Tự động phân công đơn hàng đến kho phù hợp.  
* Phát hiện đơn hàng trùng lặp hoặc có dấu hiệu bất thường.  
* Tự động cập nhật trạng thái giao hàng.  
* Gửi thông báo cho khách hàng khi đơn hàng thay đổi trạng thái.  
* Xây dựng hệ thống báo cáo theo dõi hiệu suất xử lý đơn hàng.

## Bài 14\. Thiết kế quy trình Sales đáp ứng yêu cầu riêng trên ERP

1\. Bối cảnh

Công ty MediTech chuyên cung cấp thiết bị và vật tư y tế cho bệnh viện. Doanh nghiệp đang triển khai Odoo ERP nhưng quy trình Sales tiêu chuẩn chưa đáp ứng đầy đủ các yêu cầu nghiệp vụ đặc thù.

Ban lãnh đạo yêu cầu doanh nghiệp giữ lại quy trình ERP tiêu chuẩn ở mức tối đa, chỉ điều chỉnh khi thực sự cần thiết.

2\. Quy trình hiện tại

Doanh nghiệp đang tham khảo quy trình Sales tiêu chuẩn:

1. Nhân viên tiếp nhận thông tin khách hàng tiềm năng.  
2. Nhân viên tạo cơ hội bán hàng (Opportunity).  
3. Nhân viên lập báo giá (Quotation).  
4. Khách hàng xác nhận báo giá.  
5. Báo giá được chuyển thành đơn bán hàng (Sales Order).  
6. Bộ phận kho chuẩn bị và giao hàng.  
7. Kế toán lập hóa đơn.  
8. Khách hàng thực hiện thanh toán.  
9. Hệ thống cập nhật trạng thái giao dịch.

3\. Yêu cầu

Doanh nghiệp bổ sung các yêu cầu riêng:

* Khách hàng bệnh viện phải cung cấp giấy phép mua sắm hợp lệ trước khi xác nhận đơn hàng.  
* Đơn hàng có giá trị trên 200 triệu đồng phải được giám đốc kinh doanh phê duyệt.  
* Sản phẩm có hạn sử dụng phải được xuất kho theo nguyên tắc FEFO.  
* Đơn hàng chỉ được giao khi có đầy đủ chứng từ.  
* Khách hàng được phép yêu cầu giao hàng thành nhiều đợt.  
* Hóa đơn phải đối chiếu với số lượng sản phẩm thực tế đã giao.  
* Hệ thống phải lưu lịch sử phê duyệt và thay đổi đơn hàng.

## Bài 15\. Ứng dụng LLM phân tích yêu cầu và tự động sinh BPMN cho quy trình Sales

1\. Bối cảnh

Một doanh nghiệp đang triển khai Odoo ERP để quản lý hoạt động bán hàng. Doanh nghiệp có quy trình Sales tham chiếu từ ERP và tài liệu mô tả các yêu cầu nghiệp vụ riêng.

Hiện tại, BA phải đọc tài liệu ERP, phân tích yêu cầu doanh nghiệp, xác định điểm khác biệt và tự thiết kế sơ đồ BPMN. Công việc này tốn nhiều thời gian và có nguy cơ bỏ sót yêu cầu.

Doanh nghiệp muốn ứng dụng mô hình ngôn ngữ lớn (LLM) để hỗ trợ tự động hóa quá trình phân tích và thiết kế quy trình.

2\. Quy trình hiện tại

1. BA tiếp nhận tài liệu quy trình Sales tham chiếu từ Odoo.  
2. BA đọc và phân tích các bước nghiệp vụ.  
3. BA tiếp nhận tài liệu yêu cầu riêng của doanh nghiệp.  
4. BA so sánh yêu cầu doanh nghiệp với quy trình ERP.  
5. BA xác định các hoạt động cần giữ nguyên, bổ sung hoặc thay đổi.  
6. BA thiết kế quy trình BPMN bằng công cụ chuyên dụng.  
7. BA kiểm tra sơ đồ và đối chiếu lại với tài liệu yêu cầu.  
8. BA chỉnh sửa nếu phát hiện thiếu sót.

3\. Yêu cầu

* Cho phép nhập tài liệu quy trình Sales tham chiếu từ ERP.  
* Cho phép nhập tài liệu yêu cầu nghiệp vụ của doanh nghiệp.  
* Sử dụng LLM để phân tích và trích xuất các yêu cầu nghiệp vụ.  
* Phân loại yêu cầu theo nhóm chức năng và quy tắc nghiệp vụ.  
* Đối chiếu yêu cầu doanh nghiệp với quy trình ERP tham chiếu.  
* Xác định các hoạt động cần giữ nguyên, bổ sung, thay đổi hoặc loại bỏ.  
* Phát hiện các yêu cầu mâu thuẫn hoặc chưa rõ ràng.  
* Đề xuất quy trình Sales phù hợp với yêu cầu doanh nghiệp.  
* Tự động sinh sơ đồ BPMN từ kết quả phân tích.  
* Cho phép BA kiểm tra, chỉnh sửa và xác nhận kết quả.  
* Đảm bảo quy trình BPMN đầu ra có thể truy vết về các yêu cầu đầu vào.

# **ZERO-SHOT PROMPTING**

ROLE  
Bạn là chuyên gia phân tích nghiệp vụ (Business Analyst) và tư vấn triển khai hệ thống ERP Odoo. Bạn có nhiệm vụ phân tích yêu cầu doanh nghiệp, thiết kế quy trình nghiệp vụ và xác định cách triển khai quy trình trên Odoo.  
   
BỐI CẢNH  
Khách hàng cung cấp yêu cầu nghiệp vụ cần được chuyển thành quy trình có thể áp dụng trong môi trường Odoo ERP.  
Yêu cầu nghiệp vụ:  
\[Chèn yêu cầu khách hàng\]  
Phạm vi hoặc điều kiện liên quan:  
\[Chèn thông tin bổ sung nếu có\]  
   
NHIỆM VỤ  
Phân tích yêu cầu và xây dựng quy trình nghiệp vụ phù hợp với nhu cầu khách hàng và khả năng triển khai trên Odoo ERP.  
Thực hiện yêu cầu mà không sử dụng ví dụ mẫu.  
   
ĐỊNH DẠNG OUTPUT  
1\. Tóm tắt yêu cầu  
2\. Mục tiêu nghiệp vụ  
3\. Các vai trò tham gia  
4\. Quy trình nghiệp vụ theo từng bước  
   \- Người thực hiện  
   \- Thao tác  
   \- Điều kiện hoặc nhánh xử lý  
   \- Kết quả của bước  
5\. Ánh xạ quy trình lên Odoo ERP  
   \- Phân hệ/chức năng  
   \- Cấu hình cần thiết  
   \- Tùy chỉnh cần thiết (nếu có)  
6\. Các giả định và thông tin cần khách hàng xác nhận

#  **ONE-SHOT PROMPTING**

ROLE  
Bạn là chuyên gia phân tích nghiệp vụ (Business Analyst) và tư vấn triển khai hệ thống ERP Odoo. Bạn có nhiệm vụ phân tích yêu cầu doanh nghiệp, thiết kế quy trình nghiệp vụ và xác định cách triển khai quy trình trên Odoo.  
   
BỐI CẢNH  
Khách hàng cung cấp yêu cầu nghiệp vụ cần được chuyển thành quy trình có thể áp dụng trong môi trường Odoo ERP.  
   
VÍ DỤ MẪU DUY NHẤT  
Yêu cầu nghiệp vụ mẫu:  
\[Chèn một yêu cầu mẫu\]  
   
Quy trình nghiệp vụ mẫu đã được kiểm chứng:  
\[Chèn quy trình tương ứng\]  
   
YÊU CẦU KHÁCH HÀNG HIỆN TẠI  
\[Chèn yêu cầu khách hàng\]  
Phạm vi hoặc điều kiện liên quan:  
\[Chèn thông tin bổ sung nếu có\]  
   
NHIỆM VỤ  
Dựa vào cách phân tích và trình bày trong ví dụ mẫu, hãy xây dựng quy trình cho yêu cầu hiện tại. Chỉ vận dụng ví dụ khi phù hợp; không sao chép máy móc các bước không đáp ứng yêu cầu.  
   
ĐỊNH DẠNG OUTPUT  
1\. Tóm tắt yêu cầu  
2\. Mục tiêu nghiệp vụ  
3\. Các vai trò tham gia  
4\. Quy trình nghiệp vụ theo từng bước  
   \- Người thực hiện  
   \- Thao tác  
   \- Điều kiện hoặc nhánh xử lý  
   \- Kết quả của bước  
5\. Ánh xạ quy trình lên Odoo ERP  
   \- Phân hệ/chức năng  
   \- Cấu hình cần thiết  
   \- Tùy chỉnh cần thiết (nếu có)  
6\. Các giả định và thông tin cần khách hàng xác nhận

 

#  **FEW-SHOT PROMPTING**

ROLE  
Bạn là chuyên gia phân tích nghiệp vụ (Business Analyst) và tư vấn triển khai hệ thống ERP Odoo. Bạn có nhiệm vụ phân tích yêu cầu doanh nghiệp, thiết kế quy trình nghiệp vụ và xác định cách triển khai quy trình trên Odoo.  
   
   
BỐI CẢNH  
Khách hàng cung cấp yêu cầu nghiệp vụ cần được chuyển thành quy trình có thể áp dụng trong môi trường Odoo ERP.  
   
CÁC VÍ DỤ MẪU  
Ví dụ 1  
Yêu cầu nghiệp vụ:  
\[Chèn yêu cầu mẫu 1\]  
Quy trình nghiệp vụ đã được kiểm chứng:  
\[Chèn quy trình mẫu 1\]  
   
Ví dụ 2  
Yêu cầu nghiệp vụ:  
\[Chèn yêu cầu mẫu 2\]  
Quy trình nghiệp vụ đã được kiểm chứng:  
\[Chèn quy trình mẫu 2\]  
   
Ví dụ 3  
Yêu cầu nghiệp vụ:  
\[Chèn yêu cầu mẫu 3\]  
Quy trình nghiệp vụ đã được kiểm chứng:  
\[Chèn quy trình mẫu 3\]  
   
YÊU CẦU KHÁCH HÀNG HIỆN TẠI  
\[Chèn yêu cầu khách hàng\]  
Phạm vi hoặc điều kiện liên quan:  
\[Chèn thông tin bổ sung nếu có\]  
   
NHIỆM VỤ  
Dựa trên các ví dụ để nhận biết cách phân tích và xây dựng quy trình. Hãy tạo quy trình mới phù hợp với yêu cầu hiện tại và khả năng triển khai trên Odoo ERP. Không sao chép máy móc quy trình mẫu.  
   
ĐỊNH DẠNG OUTPUT  
1\. Tóm tắt yêu cầu  
2\. Mục tiêu nghiệp vụ  
3\. Các vai trò tham gia  
4\. Quy trình nghiệp vụ theo từng bước  
   \- Người thực hiện  
   \- Thao tác  
   \- Điều kiện hoặc nhánh xử lý  
   \- Kết quả của bước  
5\. Ánh xạ quy trình lên Odoo ERP  
   \- Phân hệ/chức năng  
   \- Cấu hình cần thiết  
   \- Tùy chỉnh cần thiết (nếu có)  
6\. Các giả định và thông tin cần khách hàng xác nhận

#  **MANY-SHOT PROMPTING**

ROLE  
Bạn là chuyên gia phân tích nghiệp vụ (Business Analyst) và tư vấn triển khai hệ thống ERP Odoo. Bạn có nhiệm vụ phân tích yêu cầu doanh nghiệp, thiết kế quy trình nghiệp vụ và xác định cách triển khai quy trình trên Odoo.  
   
BỐI CẢNH  
Khách hàng cung cấp yêu cầu nghiệp vụ cần được chuyển thành quy trình có thể áp dụng trong môi trường Odoo ERP.  
   
BỘ NHIỀU VÍ DỤ MẪU  
\[Chèn nhiều ví dụ đã được kiểm chứng. Mỗi ví dụ gồm:\]  
   
Yêu cầu nghiệp vụ:  
\[...\]  
   
Quy trình nghiệp vụ:  
\[...\]  
   
Các điều kiện hoặc nhánh xử lý:  
\[...\]  
   
Ánh xạ lên Odoo ERP:  
\[...\]  
   
Cấu hình hoặc tùy chỉnh cần thiết:  
\[...\]  
   
YÊU CẦU KHÁCH HÀNG HIỆN TẠI  
\[Chèn yêu cầu khách hàng\]  
Phạm vi hoặc điều kiện liên quan:  
\[Chèn thông tin bổ sung nếu có\]  
   
NHIỆM VỤ  
Tham khảo bộ ví dụ để nhận diện các cách phân tích, nhánh xử lý và ánh xạ nghiệp vụ lên Odoo. Chỉ vận dụng những nội dung phù hợp với yêu cầu hiện tại; không mặc định mọi quy trình mẫu đều áp dụng được và không sao chép máy móc.  
   
ĐỊNH DẠNG OUTPUT  
1\. Tóm tắt yêu cầu  
2\. Mục tiêu nghiệp vụ  
3\. Các vai trò tham gia  
4\. Quy trình nghiệp vụ theo từng bước  
   \- Người thực hiện  
   \- Thao tác  
   \- Điều kiện hoặc nhánh xử lý  
   \- Kết quả của bước  
5\. Ánh xạ quy trình lên Odoo ERP  
   \- Phân hệ/chức năng  
   \- Cấu hình cần thiết  
   \- Tùy chỉnh cần thiết (nếu có)  
6\. Các giả định và thông tin cần khách hàng xác nhận

# BỘ VÍ DỤ MẪU CHO EXAMPLE-BASED PROMPTING

   
Cách sử dụng:  
\- One-shot: sử dụng Ví dụ 1\.  
\- Few-shot: sử dụng Ví dụ 1, Ví dụ 2 và Ví dụ 3\.  
\- Many-shot: sử dụng toàn bộ 10 ví dụ.  
 

# **VÍ DỤ 1: BỔ SUNG TỒN KHO THEO MỨC MIN/MAX**

   
Yêu cầu nghiệp vụ:  
Doanh nghiệp kinh doanh bình giữ nhiệt mã SP-BG500 tại vị trí WH/Stock. Doanh nghiệp muốn duy trì tồn kho trong khoảng từ 10 đến 50 chiếc. Khi tồn kho dự báo giảm dưới 10 chiếc, hệ thống cần đề xuất bổ sung hàng bằng cách mua từ nhà cung cấp. Nhân viên mua hàng kiểm tra đề xuất trước khi xử lý đơn mua.  
   
Dữ liệu tình huống:  
\- Sản phẩm: Bình giữ nhiệt 500 ml  
\- Mã sản phẩm: SP-BG500  
\- Nhà cung cấp: Công ty Minh An  
\- Vị trí lưu kho: WH/Stock  
\- Tồn kho dự báo hiện tại: 8 chiếc  
\- Mức tồn tối thiểu (Min): 10 chiếc  
\- Mức tồn tối đa (Max): 50 chiếc  
\- Tuyến bổ sung: Buy  
   
Phân tích yêu cầu:  
\- Mục tiêu: Hạn chế thiếu hàng và bổ sung tồn kho lên mức tối đa đã thiết lập.  
\- Vai trò tham gia: Nhân viên kho, nhân viên mua hàng và nhà cung cấp.  
\- Quy tắc: Khi tồn kho dự báo thấp hơn Min, cần bổ sung theo tuyến Buy để đưa tồn kho lên Max.  
\- Số lượng cần bổ sung: 50 \- 8 \= 42 chiếc.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên cấu hình sản phẩm là hàng hóa và bật theo dõi tồn kho.  
2\. Nhân viên khai báo nhà cung cấp và tuyến Buy cho sản phẩm.  
3\. Nhân viên tạo quy tắc tái đặt hàng tại WH/Stock với Min là 10 và Max là 50\.  
4\. Khi tồn kho dự báo là 8 chiếc, hệ thống đưa sản phẩm vào danh sách cần bổ sung.  
5\. Hệ thống đề xuất bổ sung 42 chiếc để đưa tồn kho dự báo lên 50 chiếc.  
6\. Nhân viên mua hàng kiểm tra sản phẩm, nhà cung cấp và số lượng đề xuất.  
7\. Nhân viên xử lý đề xuất mua hàng theo quy trình của doanh nghiệp.  
8\. Khi hàng đến, nhân viên kho kiểm tra số lượng thực nhận và xác nhận phiếu nhận hàng.  
   
Ánh xạ lên Odoo ERP:  
\- Inventory: sản phẩm, theo dõi tồn kho, vị trí WH/Stock và quy tắc tái đặt hàng.  
\- Purchase: nhà cung cấp, tuyến Buy và xử lý yêu cầu mua hàng.  
\- Cần xác nhận với doanh nghiệp: quy tắc được xử lý tự động hay thủ công; mức Min/Max; số lượng đặt tối thiểu của nhà cung cấp.  
 

# **VÍ DỤ 2: BÁO GIÁ CHUYỂN THÀNH ĐƠN BÁN HÀNG**

   
Yêu cầu nghiệp vụ:  
Khách hàng yêu cầu báo giá cho 20 chiếc ghế văn phòng mã GHE-VP01. Nhân viên kinh doanh lập báo giá và gửi khách hàng xác nhận. Khi khách hàng chấp nhận báo giá, doanh nghiệp xác nhận đơn bán hàng, giao hàng và lập hóa đơn theo chính sách của doanh nghiệp.  
   
Dữ liệu tình huống:  
\- Khách hàng: Công ty An Phát  
\- Sản phẩm: Ghế văn phòng  
\- Mã sản phẩm: GHE-VP01  
\- Số lượng: 20 chiếc  
\- Địa chỉ giao hàng: Kho khách hàng tại TP. Hồ Chí Minh  
   
Phân tích yêu cầu:  
\- Mục tiêu: Ghi nhận yêu cầu mua hàng của khách và theo dõi giao dịch từ báo giá đến thanh toán.  
\- Vai trò tham gia: Nhân viên kinh doanh, khách hàng, nhân viên kho và kế toán.  
\- Quy tắc: Báo giá chỉ trở thành đơn bán hàng sau khi khách hàng chấp nhận.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên kinh doanh tạo báo giá cho khách hàng.  
2\. Nhân viên thêm sản phẩm, số lượng, giá và điều khoản cần thiết.  
3\. Nhân viên gửi báo giá cho khách hàng.  
4\. Khi khách hàng chấp nhận, nhân viên xác nhận báo giá thành đơn bán hàng.  
5\. Nhân viên kho xử lý giao hàng theo cấu hình kho.  
6\. Nhân viên kế toán lập hóa đơn theo chính sách lập hóa đơn của doanh nghiệp.  
7\. Doanh nghiệp theo dõi và ghi nhận thanh toán của khách hàng.  
   
Ánh xạ lên Odoo ERP:  
\- Sales: báo giá, khách hàng, sản phẩm, số lượng và xác nhận đơn bán hàng.  
\- Inventory: phiếu giao hàng phát sinh từ đơn bán hàng nếu doanh nghiệp quản lý hàng tồn.  
\- Accounting/Invoicing: lập hóa đơn và theo dõi thanh toán.  
\- Cần xác nhận với doanh nghiệp: lập hóa đơn theo số lượng đặt hay số lượng đã giao; luồng giao hàng một, hai hay ba bước.  
 

# **VÍ DỤ 3: MUA HÀNG TỪ YÊU CẦU BÁO GIÁ**

   
Yêu cầu nghiệp vụ:  
Bộ phận vận hành cần mua 30 hộp giấy in mã GIAY-A4 để bổ sung vật tư văn phòng. Nhân viên mua hàng gửi yêu cầu báo giá cho nhà cung cấp, nhận thông tin giá và thời gian giao dự kiến, sau đó xác nhận đơn mua. Khi hàng đến, nhân viên kho kiểm đếm và xác nhận nhận hàng.  
   
Dữ liệu tình huống:  
\- Sản phẩm: Giấy in A4  
\- Mã sản phẩm: GIAY-A4  
\- Số lượng: 30 hộp  
\- Nhà cung cấp: Công ty Văn phòng phẩm Đông Á  
\- Thời gian giao dự kiến: 5 ngày làm việc  
   
Phân tích yêu cầu:  
\- Mục tiêu: Mua vật tư đáp ứng nhu cầu của bộ phận vận hành và ghi nhận hàng vào kho.  
\- Vai trò tham gia: Nhân viên yêu cầu mua, nhân viên mua hàng, nhà cung cấp, nhân viên kho và kế toán.  
\- Quy tắc: Đơn mua chỉ được xác nhận sau khi nhân viên mua hàng kiểm tra báo giá và thời gian giao.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mua hàng tạo yêu cầu báo giá và chọn nhà cung cấp.  
2\. Nhân viên thêm sản phẩm, số lượng và hạn phản hồi cần thiết.  
3\. Nhân viên gửi yêu cầu báo giá cho nhà cung cấp.  
4\. Khi nhận được thông tin chào giá, nhân viên kiểm tra giá và thời gian giao.  
5\. Nhân viên xác nhận yêu cầu báo giá thành đơn mua hàng.  
6\. Odoo tạo phiếu nhận hàng theo cấu hình kho.  
7\. Nhân viên kho kiểm đếm và xác nhận số lượng thực nhận.  
8\. Nhân viên kế toán xử lý hóa đơn nhà cung cấp theo chính sách kiểm soát hóa đơn.  
   
Ánh xạ lên Odoo ERP:  
\- Purchase: yêu cầu báo giá, nhà cung cấp, sản phẩm và đơn mua hàng.  
\- Inventory: phiếu nhận hàng và số lượng thực nhận.  
\- Accounting: hóa đơn nhà cung cấp.  
\- Cần xác nhận với doanh nghiệp: có cần so sánh nhiều nhà cung cấp không; hóa đơn được đối chiếu theo số lượng đặt hay số lượng nhận.  
 

# **VÍ DỤ 4: NHẬN HÀNG TRỰC TIẾP VÀO KHO TRONG MỘT BƯỚC**

   
Yêu cầu nghiệp vụ:  
Doanh nghiệp muốn nhận hàng mua trực tiếp vào kho chính, không qua khu vực trung chuyển hoặc kiểm tra riêng. Sau khi đơn mua được xác nhận và hàng được giao, nhân viên kho kiểm đếm rồi xác nhận phiếu nhận hàng để cập nhật tồn kho.  
   
Dữ liệu tình huống:  
\- Kho: WH  
\- Sản phẩm: Mực in  
\- Mã sản phẩm: MUC-01  
\- Số lượng đặt: 12 hộp  
\- Số lượng thực nhận: Nhân viên kho ghi nhận khi hàng đến  
   
Phân tích yêu cầu:  
\- Mục tiêu: Ghi nhận nhanh hàng mua trực tiếp vào kho chính.  
\- Vai trò tham gia: Nhân viên mua hàng, nhà cung cấp và nhân viên kho.  
\- Quy tắc: Hàng được ghi nhận vào tồn kho sau khi nhân viên xác nhận phiếu nhận.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mua hàng xác nhận đơn mua.  
2\. Odoo tạo phiếu nhận hàng.  
3\. Nhân viên kho đối chiếu hàng thực tế với đơn mua.  
4\. Nhân viên nhập số lượng thực nhận.  
5\. Nhân viên xác nhận phiếu nhận hàng.  
6\. Hàng được chuyển trực tiếp từ vị trí nhà cung cấp vào vị trí tồn kho của kho.  
   
Ánh xạ lên Odoo ERP:  
\- Purchase: đơn mua hàng đã xác nhận.  
\- Inventory: cấu hình nhận hàng một bước, phiếu nhận hàng và vị trí kho.  
\- Cần xác nhận với doanh nghiệp: có cần khu vực kiểm tra chất lượng hoặc khu vực chờ nhập kho không.  
 

# **VÍ DỤ 5: NHẬN HÀNG QUA KHU VỰC NHẬP RỒI CHUYỂN VÀO KHO**

   
Yêu cầu nghiệp vụ:  
Doanh nghiệp muốn hàng giao từ nhà cung cấp được ghi nhận trước tại khu vực Input. Sau khi nhân viên kho kiểm tra chứng từ và số lượng, hàng mới được chuyển vào vị trí lưu kho chính thức.  
   
Dữ liệu tình huống:  
\- Kho: WH  
\- Sản phẩm: Linh kiện  
\- Mã sản phẩm: LK-100  
\- Số lượng đặt: 100 chiếc  
\- Vị trí tạm nhận: WH/Input  
\- Vị trí lưu kho: WH/Stock  
   
Phân tích yêu cầu:  
\- Mục tiêu: Tách bước nhận hàng khỏi bước đưa hàng vào vị trí tồn kho chính thức.  
\- Vai trò tham gia: Nhân viên mua hàng và nhân viên kho.  
\- Quy tắc: Hàng chỉ được đưa vào WH/Stock sau khi được kiểm tra tại WH/Input.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mua hàng xác nhận đơn mua.  
2\. Odoo tạo phiếu nhận từ nhà cung cấp đến WH/Input.  
3\. Nhân viên kho xác nhận số lượng hàng đến tại WH/Input.  
4\. Nhân viên kho xử lý lệnh chuyển nội bộ từ WH/Input sang WH/Stock.  
5\. Sau khi xác nhận chuyển nội bộ, hàng được ghi nhận tại WH/Stock.  
   
Ánh xạ lên Odoo ERP:  
\- Purchase: đơn mua hàng và nguồn nhận hàng.  
\- Inventory: cấu hình nhận hàng hai bước, vị trí Input, vị trí Stock và lệnh chuyển nội bộ.  
\- Cần xác nhận với doanh nghiệp: ai được phép xác nhận nhận hàng và ai được phép xác nhận chuyển hàng vào kho.  
 

# **VÍ DỤ 6: NHẬN HÀNG QUA BƯỚC KIỂM TRA CHẤT LƯỢNG**

   
Yêu cầu nghiệp vụ:  
Doanh nghiệp yêu cầu linh kiện mua về phải được kiểm tra trước khi nhập kho chính thức. Hàng đến được đưa vào khu vực Input, chuyển sang khu vực Quality Control để kiểm tra, sau đó hàng đạt yêu cầu được đưa vào kho. Hàng không đạt phải được giữ riêng để xử lý.  
   
Dữ liệu tình huống:  
\- Sản phẩm: Linh kiện  
\- Mã sản phẩm: LK-200  
\- Số lượng giao: 50 chiếc  
\- Vị trí kiểm tra: WH/Quality Control  
\- Tiêu chí kiểm tra: Tình trạng bên ngoài và mã linh kiện  
   
Phân tích yêu cầu:  
\- Mục tiêu: Ngăn hàng không đạt yêu cầu được nhập chung vào tồn kho sử dụng được.  
\- Vai trò tham gia: Nhân viên kho, nhân viên kiểm tra chất lượng và nhân viên mua hàng.  
\- Quy tắc: Hàng đạt được chuyển vào kho; hàng không đạt được giữ riêng và xử lý theo quy định.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên kho nhận hàng vào khu vực Input.  
2\. Nhân viên chuyển hàng sang khu vực Quality Control.  
3\. Nhân viên kiểm tra hàng theo tiêu chí đã được doanh nghiệp phê duyệt.  
4\. Với hàng đạt, nhân viên xác nhận chuyển hàng vào WH/Stock.  
5\. Với hàng không đạt, nhân viên chuyển hàng sang vị trí cách ly hoặc xử lý theo quy trình khiếu nại nhà cung cấp.  
6\. Nhân viên ghi nhận kết quả kiểm tra và số lượng đạt hoặc không đạt.  
   
Ánh xạ lên Odoo ERP:  
\- Purchase: đơn mua hàng và thông tin nhà cung cấp.  
\- Inventory: luồng nhận ba bước và các vị trí Input, Quality Control, Stock.  
\- Quality: điểm kiểm tra hoặc ghi nhận kết quả chất lượng nếu được cấu hình.  
\- Cần xác nhận với doanh nghiệp: tiêu chí đạt/không đạt, người phê duyệt và quy trình xử lý hàng lỗi.  
 

# **VÍ DỤ 7: SẢN XUẤT SẢN PHẨM THEO LỆNH SẢN XUẤT**

   
Yêu cầu nghiệp vụ:  
Bộ phận sản xuất cần sản xuất 100 chiếc bàn mã BAN-01 theo định mức nguyên vật liệu đã được phê duyệt. Lệnh sản xuất phải thể hiện nguyên vật liệu cần dùng và các công đoạn sản xuất. Khi các công đoạn hoàn tất, thành phẩm được ghi nhận vào kho.  
   
Dữ liệu tình huống:  
\- Thành phẩm: Bàn  
\- Mã sản phẩm: BAN-01  
\- Số lượng cần sản xuất: 100 chiếc  
\- Định mức nguyên vật liệu (BoM): Đã được doanh nghiệp thiết lập  
\- Công đoạn: Cắt, lắp ráp và hoàn thiện  
   
Phân tích yêu cầu:  
\- Mục tiêu: Lập kế hoạch và ghi nhận quá trình sản xuất thành phẩm.  
\- Vai trò tham gia: Nhân viên sản xuất, quản lý sản xuất và nhân viên kho.  
\- Quy tắc: Lệnh sản xuất sử dụng BoM để xác định nguyên vật liệu và công đoạn cần thực hiện.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên sản xuất tạo lệnh sản xuất cho BAN-01.  
2\. Nhân viên chọn BoM và nhập số lượng cần sản xuất.  
3\. Odoo điền nguyên vật liệu và công đoạn theo BoM.  
4\. Nhân viên sản xuất thực hiện từng công đoạn và cập nhật trạng thái.  
5\. Sau khi hoàn tất các công đoạn, nhân viên hoàn thành lệnh sản xuất.  
6\. Thành phẩm được ghi nhận vào tồn kho.  
   
Ánh xạ lên Odoo ERP:  
\- Manufacturing: sản phẩm, BoM, lệnh sản xuất và lệnh công đoạn.  
\- Inventory: xuất nguyên vật liệu và nhập thành phẩm.  
\- Cần xác nhận với doanh nghiệp: sản xuất một bước hay nhiều bước; có quản lý số lô/serial, phế phẩm hoặc kiểm tra chất lượng không.  
 

# **VÍ DỤ 8: CHUYỂN KHÁCH HÀNG TIỀM NĂNG THÀNH CƠ HỘI BÁN HÀNG**

   
Yêu cầu nghiệp vụ:  
Nhân viên bán hàng nhận được thông tin khách hàng tiềm năng qua biểu mẫu liên hệ. Nhân viên cần đánh giá nhu cầu và khả năng mua hàng. Nếu phù hợp, nhân viên chuyển khách hàng tiềm năng thành cơ hội bán hàng và giao cho nhân viên hoặc đội ngũ phụ trách.  
   
Dữ liệu tình huống:  
\- Khách hàng tiềm năng: Công ty Nam Việt  
\- Nhu cầu: Tìm hiểu giải pháp quản lý kho  
\- Đội ngũ phụ trách: Đội kinh doanh miền Nam  
   
Phân tích yêu cầu:  
\- Mục tiêu: Quản lý quá trình đánh giá khách hàng tiềm năng và chuyển cơ hội phù hợp vào quy trình bán hàng.  
\- Vai trò tham gia: Nhân viên bán hàng và trưởng nhóm kinh doanh.  
\- Quy tắc: Trước khi chuyển đổi, cần kiểm tra hồ sơ tương tự để hạn chế tạo dữ liệu trùng lặp.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mở hồ sơ khách hàng tiềm năng trong CRM.  
2\. Nhân viên kiểm tra các hồ sơ tương tự để tránh trùng lặp.  
3\. Nhân viên đánh giá tiềm năng theo tiêu chí của doanh nghiệp.  
4\. Nếu đủ điều kiện, nhân viên chuyển hồ sơ thành cơ hội.  
5\. Nhân viên chỉ định nhân viên bán hàng và đội ngũ phụ trách.  
6\. Nhân viên liên kết cơ hội với khách hàng hiện có, tạo khách hàng mới hoặc để cơ hội chưa liên kết.  
7\. Nhân viên tiếp tục theo dõi cơ hội trong quy trình bán hàng.  
   
Ánh xạ lên Odoo ERP:  
\- CRM: khách hàng tiềm năng, kiểm tra hồ sơ tương tự, chuyển đổi thành cơ hội và phân công phụ trách.  
\- Contacts: liên kết hoặc tạo hồ sơ khách hàng.  
\- Cần xác nhận với doanh nghiệp: tiêu chí đủ điều kiện chuyển đổi và quy tắc xử lý khách hàng trùng lặp.  
 

# **VÍ DỤ 9: NHẬN HÀNG BẰNG MÃ VẠCH**

   
Yêu cầu nghiệp vụ:  
Nhân viên kho cần nhận hàng theo đơn mua bằng ứng dụng mã vạch. Nhân viên mở phiếu nhận, quét mã sản phẩm hoặc bao bì để ghi nhận số lượng thực nhận, sau đó xác nhận giao dịch trên hệ thống.  
   
Dữ liệu tình huống:  
\- Sản phẩm: Nước uống đóng lon  
\- Mã sản phẩm: NUOC-01  
\- Số lượng đặt: 24 lon  
\- Bao bì: Thùng 6 lon  
\- Thiết bị: Máy quét mã vạch hoặc ứng dụng Odoo trên thiết bị di động  
   
Phân tích yêu cầu:  
\- Mục tiêu: Tăng tốc độ nhận hàng và ghi nhận chính xác số lượng vào hệ thống.  
\- Vai trò tham gia: Nhân viên kho và nhân viên mua hàng.  
\- Quy tắc: Phiếu nhận phải được xác nhận sau khi nhân viên kiểm tra số lượng thực nhận.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mở thao tác Receipts trong ứng dụng Barcode.  
2\. Nhân viên chọn phiếu nhận tương ứng với đơn mua.  
3\. Nhân viên quét mã sản phẩm hoặc mã bao bì.  
4\. Nhân viên kiểm tra số lượng và vị trí nhận.  
5\. Nếu số lượng cần điều chỉnh, nhân viên cập nhật lượng thực tế.  
6\. Nhân viên xác nhận phiếu nhận để ghi nhận dịch chuyển kho.  
   
Ánh xạ lên Odoo ERP:  
\- Barcode: quét mã và xử lý phiếu nhận.  
\- Inventory: phiếu nhận, sản phẩm, số lượng và vị trí.  
\- Purchase: đơn mua hàng nguồn của phiếu nhận.  
\- Cần xác nhận với doanh nghiệp: mã vạch đã được khai báo chưa; cách quy đổi bao bì; quyền sửa số lượng nhận.  
 

# **VÍ DỤ 10: LẬP HÓA ĐƠN NHÀ CUNG CẤP THEO SỐ LƯỢNG ĐÃ NHẬN**

   
Yêu cầu nghiệp vụ:  
Doanh nghiệp chỉ muốn lập hóa đơn nhà cung cấp dựa trên số lượng hàng thực nhận. Nếu hàng chưa được nhận, nhân viên không được tạo hóa đơn theo chính sách này. Sau khi ít nhất một phần hàng được nhận, kế toán tạo hóa đơn nháp, kiểm tra thông tin và xác nhận hóa đơn.  
   
Dữ liệu tình huống:  
\- Nhà cung cấp: Công ty Minh An  
\- Số lượng đặt: 40 chiếc  
\- Số lượng nhận đợt đầu: 30 chiếc  
\- Chính sách kiểm soát hóa đơn: Theo số lượng đã nhận  
   
Phân tích yêu cầu:  
\- Mục tiêu: Đối chiếu hóa đơn nhà cung cấp với hàng thực tế đã nhận.  
\- Vai trò tham gia: Nhân viên mua hàng, nhân viên kho và kế toán.  
\- Quy tắc: Chỉ tạo hóa đơn theo số lượng đã nhận; xử lý phần chưa nhận theo đợt nhận tiếp theo.  
   
Quy trình nghiệp vụ:  
1\. Nhân viên mua hàng xác nhận đơn mua.  
2\. Nhân viên kho nhận hàng và xác nhận số lượng thực nhận.  
3\. Kế toán mở đơn mua và tạo hóa đơn nhà cung cấp.  
4\. Kế toán đối chiếu hóa đơn với số lượng đã nhận.  
5\. Kế toán xác nhận hóa đơn sau khi kiểm tra thông tin.  
6\. Nếu còn hàng chưa nhận, phần đó được xử lý theo đợt nhận và hóa đơn tiếp theo phù hợp với chính sách doanh nghiệp.  
   
Ánh xạ lên Odoo ERP:  
\- Purchase: đơn mua hàng và chính sách kiểm soát hóa đơn.  
\- Inventory: phiếu nhận và số lượng thực nhận.  
\- Accounting: hóa đơn nhà cung cấp, xác nhận và thanh toán.  
\- Cần xác nhận với doanh nghiệp: chính sách dùng số lượng đặt hay số lượng nhận; cách xử lý chênh lệch hóa đơn và giao hàng.  
