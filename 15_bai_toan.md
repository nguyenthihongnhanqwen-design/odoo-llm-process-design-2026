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

