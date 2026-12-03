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
