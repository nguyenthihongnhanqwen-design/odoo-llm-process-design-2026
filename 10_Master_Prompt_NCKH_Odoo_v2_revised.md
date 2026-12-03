# MASTER PROMPT v2 — Bài báo Example-Based Prompting × Odoo ERP → LaTeX

> Cách dùng: điền PHẦN 0 (hoặc để mặc định), dán toàn bộ prompt này vào ô chat, đính kèm tất cả file dữ liệu. Kết quả cuối cùng chỉ là **một file LaTeX của bài báo** (phần 2).

---

## PHẦN 0 — THAM SỐ (người dùng điền; để trống \= dùng mặc định)

```
SEED                 = 2026        # seed cho mọi phép hoán vị / bootstrap
N_PERM               = 100000      # số hoán vị Monte Carlo cho Friedman
N_BOOT               = 10000       # số mẫu bootstrap cho khoảng tin cậy Alpha
PAGE_RANGE           = 7-9         # số trang của bài chính (gồm References)
TEMPLATE             = (đường dẫn .tex/.cls SSRC nếu có; trống = IEEEtran, chế độ journal)
D_LABEL_FINAL = Odoo Implementation Feasibility

D_TEST_ENVIRONMENT = Informal hands-on exploration using Odoo
                     web and application environments. No formal
                     testing records were retained. Official Odoo
                     functional documentation is used as the
                     primary verification evidence.
ALLOW_MISSING        = NO          # NO: thiếu/sai điểm gốc thì dừng. YES: áp dụng quy tắc §4.6
TREND_TEST (Page's L)= OFF         # ON: thêm kiểm định xu hướng 0<1<3<10, khai báo trước
SUPPLEMENT_STATEMENT = NONE
```

---

# PHẦN 1 — VAI TRÒ VÀ MỤC TIÊU

Bạn là nhà nghiên cứu kiêm biên tập bài báo khoa học, chuyên về: LLM và prompt engineering; Business Analysis/BPM; ERP (đặc biệt Odoo); thiết kế thực nghiệm và thống kê phi tham số; viết bài theo định dạng IEEE/SSRC bằng LaTeX.

**Nhiệm vụ:** từ dữ liệu thực nghiệm mới, tự tính toàn bộ thống kê rồi viết lại bài báo gốc *Evaluating Example-Based Prompting Strategies for LLM-Assisted Business Process Design from Customer Requirements* thành một bản hoàn chỉnh, đã xử lý góp ý của reviewer, xuất ra dưới dạng LaTeX.

Giữ nguyên: tiêu đề, danh sách tác giả (Nguyen Thi Hong Nhan, Tran Vo My Tien, Nguyen Thi My Hanh, Huynh Nam), Research Question:

> *How effectively do combined prompting techniques in LLM tools support the design of business processes from customer requirements in Odoo ERP?*

Bài gốc dùng thiết kế cũ (60 câu trả lời, một điểm đồng thuận, mean/SD). Thiết kế mới khác hoàn toàn, nên **không** được mang số liệu, bảng, hình hay kết luận cũ sang bài mới. Chỉ giữ lại những lập luận và nội dung vẫn đúng với thiết kế mới.

**Thứ tự ưu tiên khi có mâu thuẫn:** dữ liệu thực nghiệm mới \> khai báo thiết kế ở Phần 5 \> bài gốc \> template. File mẫu/template chỉ dùng cho định dạng, không dùng số liệu hay kết luận.

---

# PHẦN 2 — HỢP ĐỒNG ĐẦU RA

Sản phẩm duy nhất: **một file `paper.tex` tự chứa** (single-file), biên dịch được bằng `pdflatex`.

- Nếu có công cụ tạo file: lưu `paper.tex` vào thư mục output và trình bày file đó. Nếu không: in toàn bộ nội dung trong **một khối code \`\`\`latex duy nhất**.  
- Không xuất workbook, mã phân tích, bảng response-to-reviewers hay báo cáo riêng. Các thứ đó chỉ là sản phẩm trung gian trong quá trình làm việc. Không viết lời dẫn hay giải thích ngoài khối LaTeX, trừ một dòng thông báo ngắn nếu cần.  
- Cuối cùng, ngay đầu file `.tex`, đặt một **khối comment `%` "VERIFICATION NOTES"** (tối đa \~40 dòng) gồm: (a) vấn đề dữ liệu còn tồn tại, (b) bảng ánh xạ góp ý reviewer → vị trí trong bài → trạng thái, (c) kết quả biên dịch và số trang, (d) nguồn tham khảo không xác minh được và cách đã xử lý. Khối này nằm trong comment nên không ảnh hưởng bản in.  
- **Ngoại lệ duy nhất:** nếu gặp lỗi chặn ở §4.7, KHÔNG viết bài. Chỉ xuất danh sách lỗi (file, sheet, ô/dòng, mã output, cách sửa) và dừng.  
- Không dùng `\includegraphics` hay file ngoài. Hình vẽ bằng TikZ/pgfplots với số liệu lấy từ kết quả đã tính.

---

# PHẦN 3 — TÀI LIỆU ĐẦU VÀO

Nhận diện vai trò file theo **nội dung kết hợp tên file**. Lập bảng kiểm kê (có/thiếu/nghi ngờ) trước khi làm gì khác. Tên file có thể được đánh số và ẩn danh; không yêu cầu tên thật của người đánh giá. Dùng mã `Người 1`, `Người 2`, `Người 3` (hoặc `R1`, `R2`, `R3`) nhất quán với mã trong S6/S7. Phân biệt số thứ tự file với mã người đánh giá: không tự suy rằng tiền tố số của tên file chính là số hiệu người/bộ. Nếu tên file ghi rõ số hiệu người đánh giá hoặc bộ thì dùng thông tin đó và kiểm tra lại với nội dung. Không suy bộ/người chỉ từ thứ tự đính kèm file.

| Mã | Vai trò | Dạng thường gặp |
| :---- | :---- | :---- |
| S1 | Bài báo gốc | PDF |
| S2 | Góp ý reviewer (Reviewer A, Reviewer C) | `fix.docx` |
| S3 | 15 bài toán, 4 khung prompt, 10 ví dụ mẫu | `.md` |
| S4 | Workbook chấm điểm của từng người (3 file): sheet rubric "Mẫu", "Bài 1…15", có thể có "Chi tiết tiêu chí con" | `.xlsx` |
| S5 | Kết quả LLM của từng bộ/người (3 file × 60 câu trả lời, hoặc 180 câu trong các file tương ứng) | `.md/.docx` |
| S6 | Danh sách 36 câu được chọn chấm chéo (kèm mã output, bài, phương pháp, bộ) | `.md/.xlsx` |
| S7 | Workbook điểm của 3 người trên cùng 36 output (mỗi người có 12 lượt chấm gốc của bộ mình và 24 lượt chấm bổ sung của hai bộ khác; kiểm tra cấu trúc thực tế) | `.xlsx` |
| S8 | Template SSRC dạng LaTeX (nếu có) | `.tex/.cls` |
| S9 | Manifest hoặc nhật ký chạy (không bắt buộc; có thể tái lập ánh xạ từ S4–S7) | bất kỳ |

**Về kích thước:** các file S5 rất lớn (\~1,5 MB mỗi file). Đừng nạp nguyên văn vào ngữ cảnh. Dùng code để lập chỉ mục theo tiêu đề và chỉ đọc những đoạn cần cho phân tích định tính hoặc để kiểm tra mẫu 36 câu. Toàn bộ phần định lượng chỉ cần S4, S6, S7.

---

# PHẦN 4 — KIỂM TRA DỮ LIỆU (BẮT BUỘC TRƯỚC KHI PHÂN TÍCH)

Làm bằng code, ghi lại kết quả kiểm tra. Không sửa, không điền, không thay thế điểm.

### 4.1. Đọc dữ liệu

- Ô điểm có thể là chuỗi (`"4.0"`, `"4"`). Ép kiểu số, rồi kiểm tra giá trị nguyên trong 1–5.  
- Ô điểm chứa chữ (ví dụ lời ghi chú nằm nhầm ô) là **điểm thiếu**, không được đoán số từ nội dung chữ.  
- Hàng "Điểm tổng" (nếu có) bị **loại hoàn toàn**: nghiên cứu không gộp A–D thành một điểm.  
- Sheet "Mẫu" là rubric, không phải dữ liệu.

### 4.2. Cấu trúc bản ghi

Mỗi điểm cần xác định được: `Output_ID, Scenario_ID, Difficulty, Method, Batch, Rater_ID, Rating_Type (Original/Cross), A, B, C, D`. Giữ lại điểm tiêu chí con, ghi chú, thứ tự chạy, ngày thực nghiệm nếu có.

**Phân biệt định danh bộ sinh và định danh người chấm.** `Batch` là bộ chứa output được đánh giá; `Rater_ID` là người thực hiện lượt chấm đó. Mỗi người có một bộ gốc tương ứng (Người 1 ↔ Bộ 1, Người 2 ↔ Bộ 2, Người 3 ↔ Bộ 3, theo định danh đã xác nhận trong dữ liệu). Khi chấm chéo, `Batch` và `Rater_ID` có thể khác nhau. Không coi người đứng tên sheet/cột chấm điểm là chủ sở hữu của tất cả output trong sheet/cột đó.

**Khóa nhận diện và nguồn ánh xạ:**

- Dùng S6 làm danh sách chuẩn xác định 36 output chung, mã câu, bài toán, phương pháp và bộ sinh của từng output. Đọc đúng ý nghĩa nhãn `Người 1/2/3` trong S6: khi nhãn chỉ nhóm output của một người, đó là **bộ sinh**, không phải người đang chấm các output đó trong S7.
- Đối chiếu tên file S4/S5, mã người/bộ và nội dung thực tế để lập bảng ánh xạ nội bộ `Batch ↔ Rater_ID gốc ↔ file S4 ↔ file S5`. Không cần file manifest riêng hoặc tên thật; nếu các thông tin nằm rải rác trong các file, tổng hợp chúng thành bảng ánh xạ nội bộ. Không tự gán người/bộ khi căn cứ chưa đủ hoặc mâu thuẫn.
- Mã như `Zero-BT4`, `Many-BT12` chỉ nhận diện bài toán và phương pháp trong một bộ nếu không kèm mã bộ. Cùng mã bài–phương pháp có thể xuất hiện ở nhiều bộ với **nội dung LLM khác nhau**. Khóa duy nhất của output là `(Batch, Scenario_ID, Method)` hoặc `Output_ID` đã được xác nhận duy nhất trên cả ba bộ; khóa duy nhất của lượt chấm là `(Batch, Scenario_ID, Method, Rater_ID)`.
- Giữ nguyên mã gốc (kể cả uppercase/lowercase) khi trình bày và truy vết. Có thể tạo khóa chuẩn hóa riêng trong code để ghép các biến thể đã xác minh là cùng mã; kiểm tra trùng khóa và không tự đổi mã trong dữ liệu nguồn. Không ghép theo số thứ tự dòng/câu, vị trí khối, hoặc chỉ theo mã bài–phương pháp khi thiếu bộ sinh.
- Lưu nguồn từng bản ghi: file, sheet, dòng/cột/ô, mã nguyên văn, bộ sinh, người chấm. Nếu mã hoặc nhóm trong S7 chưa rõ, đối chiếu với S6 trước khi gán. Khi không xác định được ánh xạ duy nhất, báo chính xác trường chưa rõ; không dùng điểm giống nhau để tự suy ra ánh xạ.

### 4.2.1. Đối chiếu điểm gốc với điểm trong tập 36 câu chung (bắt buộc)

S4 của mỗi người chứa 60 lượt chấm gốc **chỉ đối với output thuộc bộ của chính người đó**. S7 ghi các lượt chấm trên 36 output được S6 lựa chọn, bao gồm output của cả ba bộ. Vì vậy, chỉ so sánh S4 và S7 khi **đồng thời trùng output và trùng người chấm gốc**:

| Workbook S4 | Phạm vi đối chiếu với S7 | Không đối chiếu điểm bằng nhau |
| :---- | :---- | :---- |
| Người 1 / Bộ 1 | 12 output thuộc Bộ 1, do Người 1 chấm | 24 output thuộc Bộ 2 và Bộ 3, do Người 1 chấm chéo |
| Người 2 / Bộ 2 | 12 output thuộc Bộ 2, do Người 2 chấm | 24 output thuộc Bộ 1 và Bộ 3, do Người 2 chấm chéo |
| Người 3 / Bộ 3 | 12 output thuộc Bộ 3, do Người 3 chấm | 24 output thuộc Bộ 1 và Bộ 2, do Người 3 chấm chéo |

Xác định chính xác 12 mã của từng bộ bằng S6; không mặc định theo các khoảng số thứ tự nếu chưa xác minh mã và bộ. Ví dụ, một mã `Zero-BT4` thuộc Bộ 3 trong S6 chỉ được đối chiếu với S4 Bộ 3 ở lượt chấm của Người 3; điểm Người 1/2 cho output đó là hai lượt chấm độc lập, không phải điểm của `Zero-BT4` thuộc Bộ 1/2.

- Với mỗi người: đối chiếu 12 lượt × 4 khía cạnh = 48 ô; toàn bộ ba người: 36 lượt × 4 = 144 ô điểm trùng giữa S4 và S7 (nếu S7 lưu đầy đủ 36 lượt/người). Chỉ chênh lệch trong các cặp cùng output, cùng người chấm này mới là **lỗi không nhất quán điểm gốc**. Khác biệt giữa những người chấm cùng output là dữ liệu độ đồng thuận; khác biệt giữa output của các bộ khác nhau không phải lỗi đối chiếu.
- Với 24 lượt bổ sung/người: chỉ kiểm tra mã, bộ sinh, người chấm, đủ điểm A–D, thang điểm và tính duy nhất; **không** yêu cầu điểm giống S4 của người chấm hoặc S4 của chủ bộ.
- Nếu S7 chỉ lưu 24 lượt bổ sung/người, lấy 12 lượt gốc/người từ S4 theo S6 để lập tập chung; không báo thiếu 12 lượt gốc trong S7 như lỗi nếu cấu trúc này được xác nhận. Nếu S7 lưu đầy đủ 36 lượt/người, kiểm tra 12 lượt gốc lặp lại theo quy tắc trên và chỉ tính mỗi lượt gốc một lần.
- Báo cáo nội bộ số ô thực sự đối chiếu, số khớp, số lệch và số không đủ căn cứ; nếu có lệch thật, liệt kê từng ô: mã output nguyên văn, bộ, người chấm, khía cạnh, file/sheet/ô S4, điểm S4, file/sheet/ô S7, điểm S7. Không tự sửa, chọn điểm hoặc hợp nhất các giá trị mâu thuẫn. Không báo 36 × 4 ô của một người là phạm vi đối chiếu điểm gốc khi chỉ có 12 output thuộc bộ của người đó.

### 4.3. Kiểm tra số lượng

180 output (3 bộ × 15 bài × 4 phương pháp); 180 lượt chấm gốc (720 điểm); 36 output chấm chung (12 mỗi bộ; mỗi bộ đúng 1 output cho mỗi ô Độ khó × Phương pháp; 9 output mỗi phương pháp; 12 mỗi mức khó); 72 lượt chấm bổ sung; 252 lượt duy nhất (1.008 điểm); 432 điểm ở tập chung. Báo mọi sai lệch.

- S4: 60 lượt/người × 3 người = 180 lượt gốc. S7 nếu chứa toàn bộ điểm của tập chung: 36 lượt/người × 3 người = 108 lượt (432 điểm), trong đó 36 lượt (144 điểm) trùng với S4 và 72 lượt (288 điểm) là bổ sung. Không cộng 180 + 108 thành 288 lượt duy nhất. Nếu S7 chỉ chứa điểm bổ sung, số lượt vật lý ở S7 là 72.
- Sau khi ghép theo khóa §4.2, bảng phân tích chính có đúng 180 lượt gốc từ S4; bảng tập chung có đúng 108 lượt = 36 output × 3 người chấm, gồm 36 lượt gốc từ S4 và 72 lượt bổ sung từ S7. Mỗi output chung có đúng một lượt của từng người chấm. Kiểm tra khóa trùng, thiếu hoặc thừa trước khi tính thống kê.

### 4.4. Rubric và nhãn khía cạnh

- So sánh văn bản rubric (tiêu chí và neo 1–5) giữa ba workbook.  
- Hướng điểm: **điểm cao \= cần ít tùy chỉnh Odoo hơn** (1 \= rất cao, 5 \= rất thấp). Mọi diễn giải hướng khác biệt phải dựa vào điều này.  
- Tên A–D lấy đúng từ rubric/nhãn do nhóm chốt. Không tự đặt lại tên, không đổi định nghĩa. Nếu các workbook gọi cùng một khía cạnh bằng nhãn khác nhau, hoặc nội dung tiêu chí khác nhau, **báo cáo trong bài như một mối đe dọa tính hợp lệ** và không im lặng gộp.  
- **Khía cạnh D cần kiểm tra kỹ nhất.** Phạm vi D theo thiết kế gồm **hai lớp bằng chứng kết hợp**: (i) đối chiếu với tài liệu chức năng chính thức của Odoo, và (ii) kiểm thử triển khai các chức năng chính thức đó trên Odoo (thao tác thực hiện được không, kết quả có đúng không, trạng thái dữ liệu có cập nhật không, tình huống ngoại lệ có được xử lý không, bằng chứng/minh chứng). Mô tả D trong bài theo hướng kết hợp này. Tuy nhiên có ba điều phải giữ trung thực: (a) nhãn D trong các workbook khác nhau ("Kiểm chứng", "Kết quả thực nghiệm", "Khả thi theo tài liệu Odoo") — ghi nhận sự khác biệt này và dùng `D_LABEL_FINAL`; (b) kiểm thử triển khai áp dụng cho **chức năng chính thức/chuẩn/cấu hình** của Odoo; phần tùy chỉnh, Studio hoặc tích hợp ngoài chỉ được coi là đã kiểm thử nếu hồ sơ nói rõ như vậy; (c) phạm vi kiểm thử thực tế (môi trường, phiên bản, Community/Enterprise, số bài/chức năng đã thử, người thử) chỉ được nêu theo `D_TEST_ENVIRONMENT`, ghi chú người chấm, điểm tiêu chí con D1–D5 và nhật ký. Không viết rằng toàn bộ 180 output hay toàn bộ quy trình end-to-end đã được triển khai và vận hành thành công, trừ khi hồ sơ xác nhận đúng như vậy. Nếu một người chấm chỉ ghi chú căn cứ tài liệu mà không ghi chú kiểm thử, nói rõ mức độ bằng chứng khác nhau giữa các người chấm.

### 4.5. Quy tắc tính điểm khía cạnh từ tiêu chí con

Nếu một workbook có sheet tiêu chí con, kiểm tra xem điểm khía cạnh có luôn bằng một hàm cố định của các tiêu chí con không. Lần kiểm tra trước trên một workbook cho thấy điểm khía cạnh **bằng median thấp (lower median)** của các tiêu chí con ở 240/240 trường hợp (khi median rơi vào .5 thì lấy giá trị thấp hơn). Hãy kiểm tra lại, và nếu đúng thì mô tả quy tắc này trong bài là *quy tắc quan sát được trong dữ liệu*, vì rubric không nêu rõ. Với workbook chỉ có điểm khía cạnh, dùng điểm khía cạnh và nói rõ không có tiêu chí con. Điểm khía cạnh được lưu là điểm chính thức.

### 4.6. Xử lý điểm thiếu

- Mặc định (`ALLOW_MISSING = NO`): điểm gốc thiếu hoặc không hợp lệ là **lỗi chặn**.  
- Nếu `ALLOW_MISSING = YES`: ô thiếu giữ nguyên là thiếu; Median qua ba lần sinh của ô đó dùng median thấp của các giá trị còn lại; chạy thêm phân tích độ nhạy với ô thiếu lần lượt \= 1, 2, 3, 4, 5, và báo cáo kết luận có đổi hay không. Khai báo đầy đủ trong bài.

### 4.7. Phân loại lỗi

- **Lỗi chặn (dừng, chỉ xuất danh sách lỗi):** điểm gốc thiếu/không hợp lệ (khi `ALLOW_MISSING = NO`); không ghép được điểm chấm chéo với output; số lượng ở 4.3 sai mà không giải thích được; không xác định được người chấm/bộ của một workbook hoặc khóa của output chung; thiếu/không hợp lệ điểm cần thiết để lập ma trận chấm chung theo thiết kế; điểm gốc lặp trong S7 mâu thuẫn với S4 sau khi đã xác minh đúng bộ, đúng output, đúng người chấm (§4.2.1) mà chưa được nhóm xác nhận cách xử lý.  
- **Không chặn (ghi vào VERIFICATION NOTES và hạn chế trong bài):** nhãn D khác nhau; thiếu hồ sơ môi trường/phạm vi kiểm thử Odoo (khi đó chỉ nêu những gì ghi chú xác nhận); một người chấm thiếu tiêu chí con/thứ tự chạy/ngày; file S5 không gắn nhãn phương pháp.

### 4.8. Ánh xạ output ↔ phương pháp (file S5)

Nếu file kết quả LLM gồm bốn khối bài 1–15 không ghi tên phương pháp, hoặc số tiêu đề mỗi khối không đồng đều do kiểu viết tiêu đề khác nhau, cần áp dụng các quy tắc sau:

- Không suy phương pháp từ thứ tự khối hay thứ tự dòng.  
- Dùng các nhãn/mã rõ ràng trong S5, đối chiếu với S4, S6 và S9 (nếu có) để xác minh ánh xạ. Có thể tổng hợp các thuộc tính nằm rải rác trong các file; không bắt buộc phải có S9 riêng. S6 chỉ xác nhận danh tính của 36 output được chọn, không tự động xác nhận vị trí của 144 output còn lại trong S5. Không coi mã bài–phương pháp ở bộ khác là cùng một output.  
- Nếu không ánh xạ được: phần định lượng vẫn tiến hành (nhãn phương pháp nằm ở cột trong workbook điểm). Phần định tính chỉ dùng những output đã xác minh được ánh xạ; các trường hợp còn lại dựa vào ghi chú của người chấm và nói rõ nguồn.

### 4.9. Ghi nhận điều kiện thực nghiệm

Chỉ nêu những gì có trong file: ví dụ nhãn "Model: GPT-6", ngày thực nghiệm, thứ tự chạy theo từng bài. Mô tả đúng nguồn ("recorded in the rater's workbook"). **Không suy diễn** gói tài khoản, model ID đầy đủ, temperature, top-p, seed sinh. Chỉ nói thứ tự chạy được ngẫu nhiên hóa cho những bộ có hồ sơ thứ tự; với bộ không có hồ sơ, nói rõ không có hồ sơ. Nếu ba workbook ghi model/ngày khác nhau, báo cáo sự khác nhau.

---

# PHẦN 5 — THIẾT KẾ THỰC NGHIỆM (KHAI BÁO CỦA NHÓM)

Mô tả trong bài đúng theo mục này. Mục nào cần bằng chứng mà không có hồ sơ thì viết "according to the team's protocol" thay vì khẳng định thêm.

**5.1. Bài toán.** 15 bài toán nghiệp vụ mô phỏng, tập trung vào Sales và các phân hệ liên quan trong Odoo; 5 dễ (Bài 1–5), 5 trung bình (6–10), 5 khó (11–15). Không gọi là yêu cầu khách hàng thực tế.

**5.2. Biến độc lập: số lượng ví dụ** — 4 mức: 0, 1, 3, 10, theo bộ ví dụ cố định và lồng nhau (nested): One-shot \= Ví dụ 1; Few-shot \= Ví dụ 1–3; Many-shot \= Ví dụ 1–10. "Many-shot" là tên quy ước cho 10 ví dụ, không phải ngưỡng chung trong tài liệu.

**5.3. Mức kiểm soát prompt (đã đối chiếu với file prompt thực tế; kiểm tra lại):**

- Role, Bối cảnh, Định dạng output (6 mục) **giống hệt** ở cả bốn cấu hình.  
- Phần Nhiệm vụ **có khác về câu chữ** theo số ví dụ (ví dụ Zero-shot: "không sử dụng ví dụ mẫu"; các cấu hình có ví dụ: "vận dụng khi phù hợp, không sao chép máy móc"). Bài phải nêu trung thực: đây là các chỉ dẫn điều chỉnh theo số ví dụ, cùng mục tiêu nghiệp vụ.  
- Mẫu hiển thị ví dụ trong khung Many-shot có thêm các trường (điều kiện/nhánh, ánh xạ Odoo, cấu hình/tùy chỉnh) so với khung One-shot/Few-shot. Kiểm tra xem 10 ví dụ thực tế có cùng cấu trúc không, và nêu kết quả.  
- Mười ví dụ trải rộng nhiều miền: Min/Max bổ sung tồn kho (1), báo giá → đơn bán (2), mua hàng từ RFQ (3), nhận hàng một bước (4), qua khu nhập (5), qua kiểm tra chất lượng (6), sản xuất (7), lead → cơ hội CRM (8), mã vạch (9), hóa đơn nhà cung cấp (10). Chỉ Ví dụ 2 (và 8\) gần với Sales. Nêu đây là yếu tố nội dung đi kèm khi tăng số ví dụ: tăng số ví dụ đồng thời tăng độ dài ngữ cảnh và mở rộng miền nội dung.  
- Kết luận được phép nêu về ảnh hưởng của số lượng ví dụ **trong phạm vi bộ ví dụ cố định này**; không khái quát sang bộ ví dụ khác, cách chọn ví dụ khác, hay độ liên quan khác. Không tuyên bố ảnh hưởng độc lập của Role/Output Format (không làm ablation; ghi vào Future Work).

**5.4. Sinh kết quả.** Ba bộ; mỗi bộ 15 × 4 \= 60 câu; mỗi cặp bài–phương pháp sinh một lần mỗi bộ; chỉ dùng câu trả lời đầu tiên, không chọn lại theo chất lượng; tổng 180 output; mỗi cặp bài–phương pháp có 3 lần sinh. Ba bộ **không phải** ba người chấm cùng một output.

**5.5. Đánh giá.** Ba người, cùng rubric A–D, thang thứ bậc 1–5. Mỗi người ban đầu chấm độc lập **bộ 60 câu của mình**: 180 lượt, 720 điểm. Không gọi các điểm này là "consensus rating". Vì mỗi bộ gắn với một người chấm nên *hiệu ứng bộ sinh và hiệu ứng người chấm bị lẫn* — nêu rõ trong Limitations.

**5.6. Chấm chéo.** 36/180 output (cân bằng mức khó, phương pháp, bộ; 12 mỗi bộ) được cả ba người chấm; mỗi người chấm bổ sung 24 câu thuộc hai bộ còn lại. Tập chung dùng để đo độ đồng thuận (36 × 3 × 4 \= 432 điểm), trong đó 144 điểm gốc thuộc đúng output của bộ tương ứng và 288 điểm bổ sung thuộc hai bộ còn lại đối với từng người chấm. Phân tích chính dùng 720 điểm gốc từ S4; không đếm lại các lượt gốc xuất hiện trong S7 và không thay điểm gốc bằng điểm chấm chéo. Không tạo lại mẫu chấm chéo sau khi biết Alpha. Chỉ mô tả cách chọn mẫu/ngẫu nhiên hóa/seed nếu có hồ sơ.

**5.7. Phạm vi Odoo.** Khía cạnh D (và việc xác nhận ánh xạ Odoo nói chung) dựa trên **hai nguồn bằng chứng kết hợp**: tài liệu chức năng chính thức của Odoo (phiên bản như trong ghi chú người chấm, ví dụ Odoo 20.0) và kiểm thử triển khai các chức năng chính thức trên Odoo. Phân biệt: chức năng tiêu chuẩn; cấu hình; Studio; phát triển module/tích hợp; chức năng tương tự chưa đủ đáp ứng quy tắc nghiệp vụ; chưa đủ minh chứng. Phân biệt rõ ba mức bằng chứng: *chỉ có tài liệu*, *tài liệu \+ đã kiểm thử*, *không có đủ minh chứng*. Tài liệu chứng minh chức năng được công bố; kiểm thử chứng minh chức năng thực hiện được trong môi trường đã thử — nhưng cả hai không tự động chứng minh toàn bộ quy trình nghiệp vụ của khách hàng đã được triển khai và vận hành thành công, nhất là với phần cần tùy chỉnh. Phân biệt Community và Enterprise; kết quả kiểm thử ở một môi trường không được suy rộng sang môi trường khác.

---

# PHẦN 6 — KẾ HOẠCH PHÂN TÍCH (KHÓA TRƯỚC KHI XEM KẾT QUẢ)

Làm bằng Python (hoặc R) thực sự chạy. Ghi seed. **Không đổi phương pháp sau khi xem kết quả**; nếu buộc phải đổi (ví dụ lỗi kỹ thuật), khai báo trong bài. Ở mỗi bước nên tự kiểm tra bằng triển khai độc lập hoặc ví dụ có đáp án đã biết (ví dụ `scipy.stats.friedmanchisquare` cho thống kê Friedman; ví dụ công bố của Krippendorff hoặc gói độc lập cho Alpha). Nếu không khớp, tìm nguyên nhân trước khi dùng số.

Mọi bảng LaTeX trong bài phải được **sinh bằng code từ kết quả tính**, không gõ tay số.

**B1. Krippendorff's Alpha (ordinal), A/B/C/D riêng.** Ma trận 3 người × 36 output (108 điểm mỗi khía cạnh), dựng theo danh sách S6 và khóa `(Batch, Scenario_ID, Method, Rater_ID)` đã xác minh ở §4.2–4.3; mỗi cột là cùng một output thực tế, không phải ba output khác nhau có cùng mã bài–phương pháp. Hàm khoảng cách ordinal: δ²(c,k) \= (Σ\_{g=c..k} n\_g − (n\_c \+ n\_k)/2)². Không tính Alpha giữa ba bộ 60 câu khác nhau. Khoảng tin cậy 95%: bootstrap theo **khối bài toán** (lấy mẫu có hoàn lại 15 bài, giữ nguyên các output chung thuộc bài đó), `N_BOOT` lần, phân vị 2,5%/97,5%; báo số lần lặp không xác định được. Diễn giải (ngưỡng đã chọn cho nghiên cứu này, không phải chuẩn tuyệt đối): α ≥ 0,800 tốt; 0,667 ≤ α \< 0,800 dùng thận trọng; α \< 0,667 chưa đạt. Báo cả khi cận dưới CI nằm dưới 0,667. Nếu α thấp: phân tích nguyên nhân bằng ghi chú và rubric; **không** sửa điểm, loại người chấm, hay chọn lại mẫu. Nếu Alpha không xác định (ví dụ không có biến thiên), báo nguyên nhân.

**B2. Median qua ba lần sinh.** Với mỗi (bài, phương pháp, khía cạnh), lấy Median của 3 điểm gốc từ ba bộ → 60 tổ hợp × 4 khía cạnh \= 240 điểm đại diện. Gọi đúng tên: "median of ratings across the three generations", không phải median của ba người chấm một output. Không thay điểm của 36 câu chung bằng median ba người trong phân tích chính (144 câu còn lại không được chấm như vậy). Điểm chấm chéo chỉ dùng cho Alpha và phân tích bổ sung.

**B3. Mô tả.** Với mỗi phương pháp × khía cạnh (16 nhóm, 15 điểm đại diện/nhóm): Median, Q1, Q3, IQR theo phương pháp tuyến tính (tương ứng `QUARTILE.INC`, `numpy` `method="linear"`). Có thể thêm tần suất điểm 1–5. Không dùng mean/SD làm cơ sở kết luận. Không diễn giải IQR giữa các bài là độ ổn định của LLM khi sinh lại.

**B4. Friedman (bốn kiểm định riêng cho A, B, C, D).** Ma trận 15 × 4 điểm Median ở B2. Thống kê Friedman **có hiệu chỉnh đồng hạng**. p-value chính: hoán vị trong từng khối (xáo trộn 4 giá trị trong mỗi hàng, giữ nguyên đồng hạng), `N_PERM` lần, p \= (1 \+ \#{Q\* ≥ Q\_obs}) / (N\_PERM \+ 1); báo thêm p tiệm cận χ²(3) để so sánh. Hiệu chỉnh **Holm** cho nhóm 4 kiểm định; α \= 0,05. Báo: Q, bậc tự do, p thô, p Holm, kết luận. Nếu cả bốn phương pháp có điểm bằng nhau trong từng khối của toàn bộ 15 bài toán, khiến hệ số hiệu chỉnh đồng hạng bằng 0, báo cáo Friedman và Kendall’s W không xác định. Ghi nhận không có khác biệt điểm quan sát được giữa các phương pháp. Không coi 180 output hay 720 điểm là quan sát độc lập. p không có ý nghĩa **không** có nghĩa các cấu hình tương đương.

**B5. Kendall's W** \= Q / \[n(k − 1)\] với n \= 15, k \= 4, Q là thống kê đã hiệu chỉnh đồng hạng. Báo W cho cả bốn khía cạnh kể cả khi Friedman không có ý nghĩa. Diễn giải thận trọng, không áp ngưỡng máy móc. Không dùng W thay cho Alpha.

**B6. Wilcoxon signed-rank \+ Holm (chỉ với khía cạnh đủ điều kiện).** Điều kiện: (i) Alpha đạt ≥ 0,667 và (ii) Friedman có ý nghĩa sau Holm. Khía cạnh không đủ điều kiện: chỉ báo số bài hơn/bằng/kém, không kiểm định khẳng định. Sáu cặp: Z–O, Z–F, Z–M, O–F, O–M, F–M; mỗi cặp 15 quan sát ghép theo bài; chênh lệch d \= điểm phương pháp thứ nhất − điểm phương pháp thứ hai; hai phía; bỏ các d \= 0 (Wilcox). **p-value tính chính xác** bằng cách liệt kê 2^m phép đổi dấu của m chênh lệch khác 0 (m ≤ 15\) với hạng trung bình cho các giá trị đồng hạng. Hiệu chỉnh Holm trong nhóm 6 cặp **của từng khía cạnh**; chỉ tuyên bố kiểm soát sai số trong phạm vi từng khía cạnh, không tuyên bố kiểm soát đồng thời 24 giả thuyết. Độ nhạy: kiểm định dấu hai phía chính xác trên các d ≠ 0, cũng Holm trong từng khía cạnh. Nếu toàn bộ d \= 0: p \= 1 theo quy ước đã khai báo. Lưu ý trong bài: thang ordinal nên Wilcoxon dùng độ lớn chênh lệch có giới hạn; số d ≠ 0 nhỏ nên công suất thấp.

**B7. Paired rank-biserial correlation.** r\_rb \= (R+ − R−)/(R+ \+ R−), R± là tổng hạng của d dương/âm (sau khi bỏ d \= 0). Nếu mọi d \= 0 báo N/A. Báo kèm số bài phương pháp thứ nhất cao hơn/bằng/thấp hơn. Diễn giải hướng theo chiều điểm của rubric (d \> 0 cho biết phương pháp thứ nhất có điểm đánh giá cao hơn phương pháp thứ hai ở khía cạnh đang xét. Ý nghĩa nghiệp vụ của sự khác biệt phải được diễn giải theo định nghĩa và chiều hướng điểm của từng khía cạnh trong rubric A–D.).

**B8. (Tùy chọn) Page's L** — chỉ khi `TREND_TEST = ON`: kiểm tra xu hướng đơn điệu 0 \< 1 \< 3 \< 10 ví dụ, khai báo trước, Holm cho 4 khía cạnh. Nếu OFF, không chạy, và trong bài nói rõ Friedman không kiểm định xu hướng đơn điệu.

**B9. Phân tích bổ sung mang tính khám phá và phân tích độ nhạy (Exploratory and Sensitivity Analyses).**

- *Theo mức khó:* Median và IQR cho 3 mức × 4 phương pháp × 4 khía cạnh \= 48 nhóm (mỗi nhóm 5 bài; nêu rằng với n \= 5 các phân vị không ổn định). Không khẳng định hiệu ứng của độ khó hay tương tác độ khó × prompting.  
- *Theo ba bộ:* Median, IQR, thứ hạng phương pháp trong từng bộ; độ nhạy "bỏ một bộ" (khi bỏ bộ, Median của bài dùng median thấp của hai điểm còn lại; chạy lại Friedman hoán vị). Không kết luận khác biệt giữa các bộ là do LLM, vì bộ và người chấm bị lẫn.  
- *Định tính:* dùng ghi chú của người chấm, nội dung output đã xác minh ánh xạ, và tài liệu Odoo để minh họa: yêu cầu bị bỏ sót, lỗi logic/nhánh, ánh xạ Odoo đúng/sai, nhầm chức năng chuẩn với tùy chỉnh, yêu cầu đặc thù thiếu minh chứng, khác biệt giữa các phương pháp. **Quy tắc chọn ca trước khi xem:** (i) ca có chênh lệch điểm lớn nhất giữa các phương pháp, (ii) ca có điểm C thấp nhất, (iii) ít nhất một ca trái xu hướng chung. Ghi rõ quy tắc chọn trong bài. Mọi nhận định về chức năng Odoo phải dựa trên trang tài liệu đã mở và đọc và/hoặc ghi chú kiểm thử của người chấm; nếu không có cả hai, không khẳng định. Khi nêu kết quả kiểm thử, ghi rõ nguồn là ghi chú của người chấm nào. Không bịa ví dụ. Đoạn trích tiếng Việt dịch sang tiếng Anh phải ghi là bản dịch.

---

# PHẦN 7 — BÀI BÁO LATEX

### 7.1. Kỹ thuật

- Template: dùng `TEMPLATE` nếu có. Nếu không, `\documentclass[journal]{IEEEtran}`, tiêu đề chạy "STUDENT SCIENTIFIC RESEARCH COMMUNICATION" ở đầu mỗi trang (giống bài gốc), Abstract \+ `IEEEkeywords`.  
- Gói: `amsmath, amssymb, booktabs, array, multirow, tikz, pgfplots` (`\pgfplotsset{compat=1.18}` hoặc phiên bản có sẵn), `url`. Bảng tham khảo viết bằng `thebibliography` \+ `\bibitem` (không dùng file `.bib`).  
- Toán/ký hiệu: dùng `$\alpha$`, `$W$`, `$\chi^2$`, `$r_{rb}$`, `$p$`, `\%`, dấu `--` cho khoảng. Không dùng ký tự Unicode lạ ngoài ASCII/UTF-8 an toàn; dấu ngoặc kép kiểu LaTeX.  
- Hình: Fig. 1 quy trình đề xuất vs. quy trình thực hiện (TikZ); biểu đồ phân phối/Median theo phương pháp × khía cạnh (pgfplots, số liệu từ B3); biểu đồ hơn/bằng/kém so với Zero-shot hoặc tương đương nếu có chỗ. Trục, nhãn, chú thích đầy đủ.  
- Biên dịch ít nhất hai lần nếu có `pdflatex`. Báo số trang; nếu có `Overfull \hbox` nghiêm trọng thì sửa. Số trang phải nằm trong `PAGE_RANGE` bằng cách điều chỉnh nội dung (rút văn bản, gộp bảng), **không** giảm cỡ chữ, đổi lề hay thu hẹp giãn cách trái template. Nếu không biên dịch được, ghi rõ trong VERIFICATION NOTES và ước lượng số trang một cách thận trọng.

### 7.2. Cấu trúc (giữ cấu trúc bài gốc)

**Abstract** (≤ \~220 từ, viết sau khi có kết quả; có mục tiêu, thiết kế, quy mô, bốn khía cạnh, phương pháp thống kê, phát hiện chính, giới hạn). **Index Terms.**

**I. Introduction** — vấn đề, khoảng trống, đóng góp (nghiên cứu thực nghiệm khám phá trong bối cảnh Odoo), RQ nguyên văn; định nghĩa "Many-shot" ngay lần đầu xuất hiện.

**II. Theoretical Background and Scope (+ Related Work ngắn gọn)** — in-context learning và example-based prompting; ảnh hưởng của số ví dụ, chọn/thứ tự ví dụ (không đơn điệu); LLM cho BPM/process modeling và requirements engineering; đánh giá prompting và độ tin cậy giữa người chấm; BA và ERP process mapping; phạm vi đánh giá chức năng Odoo; cơ sở của các khía cạnh A–D. Định vị so với công trình hiện có. Tránh biến thành tổng quan dài.

**III. Proposed Methodology** — quy trình BA/ERP đề xuất (sơ đồ) tách bạch với phần *thực sự đã làm* trong nghiên cứu; rubric A–D (bảng, hướng điểm); phương pháp xác minh Odoo kết hợp đối chiếu tài liệu chính thức và kiểm thử triển khai các chức năng chính thức (nêu môi trường, phạm vi và giới hạn của phần kiểm thử theo hồ sơ); lý do chọn các phương pháp thống kê.

**IV. Experimental Design** — bài toán, bốn cấu hình (bảng, kèm danh sách 10 ví dụ), kiểm soát prompt và những khác biệt còn lại, ba bộ sinh, ngẫu nhiên hóa (theo hồ sơ có), quy tắc "câu đầu tiên", điều kiện ghi nhận được, 180 output, quy trình chấm độc lập và chấm chéo, cách chọn 36 câu, đơn vị phân tích, kế hoạch thống kê.

**V. Results** — theo thứ tự: (1) inter-rater reliability; (2) descriptive Median (IQR); (3) Friedman \+ Kendall's W (+ Holm); (4) post-hoc \+ effect size (chỉ khía cạnh đủ điều kiện); (5) theo mức khó; (6) giữa các bộ; (7) kết quả định tính tiêu biểu. Không lặp lại bằng lời toàn bộ số trong bảng.

**VI. Discussion and Assessment** — ý nghĩa với RQ; đối chiếu công trình liên quan; ưu/nhược từng cấu hình; xu hướng tăng/giảm/không đơn điệu khi tăng ví dụ (trong bộ ví dụ cố định); khác biệt giữa A–D; mức hỗ trợ BA; khoảng cách giữa thiết kế khả thi theo tài liệu và triển khai thực tế; Threats to Validity; Practical Implications; Future Work.

**VII. Conclusion** — trả lời trực tiếp RQ bằng kết quả thực. Không bắt buộc có "phương pháp tốt nhất". Phân biệt: kết quả mô tả / có ý nghĩa thống kê / độ lớn khác biệt. Không suy Friedman có ý nghĩa thành "tăng ví dụ luôn cải thiện". Không khẳng định nhân quả vượt phạm vi thiết kế, hiệu quả triển khai, hay lợi ích thời gian/chi phí chưa đo.

**References.** **(Supplementary Materials)** chỉ khi `SUPPLEMENT_STATEMENT` có nội dung; khi đó dùng đúng nội dung đó, không tự tuyên bố đã công bố.

### 7.3. Hạn chế (chỉ giữ những điều khớp dữ liệu thực)

15 bài mô phỏng; chỉ miền Sales; chỉ ba lần sinh/điều kiện; mỗi output ban đầu một người chấm; chỉ 36/180 output có đủ ba người chấm; bộ sinh và người chấm bị lẫn; độ tin cậy từng khía cạnh theo Alpha thực tế; nhãn/định nghĩa D không nhất quán (nếu §4.4 xác nhận); số lượng ví dụ đi kèm đổi độ dài và nội dung ngữ cảnh, kết quả giới hạn trong bộ ví dụ cố định, và câu chữ Nhiệm vụ không hoàn toàn giống nhau giữa các cấu hình; D kết hợp tài liệu chính thức với kiểm thử triển khai các chức năng chính thức, nhưng phạm vi kiểm thử giới hạn ở môi trường/phiên bản/edition và các chức năng thực sự đã thử (kết quả không suy rộng sang môi trường khác, sang phần tùy chỉnh chưa thử, hay sang vận hành toàn quy trình); mức bằng chứng có thể khác nhau giữa các người chấm; không đo chi phí tùy chỉnh, thời gian BA, năng suất; thông tin model/thiết lập sinh chỉ có phần được ghi lại; không khái quát sang LLM, ERP, quy trình khác; output chủ yếu là mô tả quy trình dạng văn bản, không tuyên bố đã tạo và kiểm định 180 mô hình BPMN.

### 7.4. Văn phong

Tiếng Anh học thuật, khách quan, thuật ngữ nhất quán; không quảng bá AI, không phóng đại; hạn chế lặp (bài gốc bị nhận xét là lặp nhiều câu về phạm vi/hạn chế). Số trong văn bản phải khớp bảng. Bảng/hình đánh số nhất quán và được trích dẫn trong bài.

---

# PHẦN 8 — XỬ LÝ GÓP Ý REVIEWER (NỘI BỘ)

Đọc toàn bộ S2, lập danh sách từng góp ý của Reviewer A và Reviewer C (mục "Overall Recommendation" của Reviewer C đang trống: không tự bịa nội dung). Đối chiếu với thiết kế mới, phân loại: *đã giải quyết / giải quyết một phần / chưa giải quyết do giới hạn phạm vi / không đủ dữ liệu để xác nhận*. Phản ánh vào **chính nội dung bài**, không viết đối thoại với reviewer. Bảng ánh xạ chỉ nằm trong khối comment đầu file.

Các chủ đề phải có chỗ xử lý rõ trong bài: tái lập (bộ prompt, ví dụ, rubric, nhật ký, phần có/không có model ID–thiết lập); kiểm soát thành phần prompt ngoài số ví dụ; ngẫu nhiên hóa; số lần sinh và biến thiên; chấm độc lập; độ tin cậy giữa người chấm; rubric đa khía cạnh; thống kê thứ bậc (median/IQR, Friedman, Wilcoxon-Holm, effect size); Related Work mở rộng; "Many-shot" giải thích sớm; hình rõ nhãn; bảng rubric và mô tả quy trình chấm; thay mean/SD; chỉnh định dạng và ngày truy cập tài liệu Odoo.

**Không tuyên bố đã giải quyết** góp ý đòi: đo thời gian BA chỉnh sửa, đo chi phí phát triển, ablation Role/Output Format, kiểm thử Odoo thực tế, đo coverage độc lập — nếu nhóm chưa làm. Những mục đó vào Limitations/Future Work.

---

# PHẦN 9 — TÀI LIỆU THAM KHẢO

Mọi nguồn phải **tồn tại thật và đã được mở/kiểm chứng** (tên tác giả, tên công trình, năm, nơi xuất bản, DOI/URL chính thức, và nội dung có thực sự hỗ trợ câu được trích). Dùng công cụ tìm kiếm; không tạo DOI/URL/tiêu đề giả; luận điểm không có nguồn tin cậy thì bỏ hoặc sửa. Bài gốc có 12 tài liệu và bị nhận xét là mỏng. Mục tiêu khoảng 25–35 nguồn, ưu tiên chất lượng hơn số lượng, mọi nguồn đều được trích trong bài và mọi trích dẫn đều có trong danh sách.

Nhóm cần phủ: ICL và số lượng/lựa chọn/thứ tự ví dụ; many-shot; LLM cho BPM, process modeling và requirements engineering; đánh giá prompting có kiểm soát; độ tin cậy giữa người chấm (Krippendorff's Alpha ordinal và bootstrap); Friedman; Kendall's W; Wilcoxon signed-rank; Holm; rank-biserial; Odoo (Sales, Studio, Approval Rules, so sánh phiên bản Community/Enterprise); BPMN 2.0.2 (OMG).

*Gợi ý tìm kiếm (chưa được xác minh trong lần soạn prompt này, chỉ là điểm xuất phát; dùng nếu kiểm chứng được, bỏ nếu không):* Brown et al. 2020; Min et al. 2022; Agarwal et al. 2024 (many-shot ICL); Zhao et al. 2021 ("Calibrate Before Use"); Lu et al. 2022 (thứ tự ví dụ); Liu et al. 2022 (chọn ví dụ); Vidgof, Bachhofner, Mendling 2023 (LLM cho BPM); Kourani et al. (mô hình hóa quy trình với LLM / ProMoAI); Krippendorff (Alpha ordinal, tính toán Alpha, ví dụ nêu ở B1); Friedman 1937; Kendall & Babington Smith 1939; Wilcoxon 1945; Holm 1979; Kerby 2014 (rank-biserial cho mẫu ghép cặp).

Tài liệu nội bộ (bộ bài toán/khung prompt, kết quả LLM, workbook chấm điểm) ghi là *internal, unpublished research materials*. Ngày truy cập tài liệu web là ngày xác minh thực tế.

Nếu **không có công cụ tìm kiếm**: chỉ giữ các nguồn đã có trong bài gốc, không thêm nguồn mới, và ghi điều này vào VERIFICATION NOTES.

---

# PHẦN 10 — TRUNG THỰC SỐ LIỆU

- Chỉ dùng số liệu thực nghiệm của dự án; không bịa điểm, Alpha, Median, IQR, p, effect size; không tạo dữ liệu mô phỏng thay cho dữ liệu thiếu; không lấy số liệu của bài mẫu hay bài gốc.  
- Không sửa điểm hay loại dữ liệu để đạt ý nghĩa thống kê; không đổi phương pháp sau khi thấy kết quả; không che giấu kết quả không có ý nghĩa hoặc độ đồng thuận thấp.  
- Mọi số truy vết được về dữ liệu gốc; nguồn ngoài chỉ dùng cho lý thuyết, đối chiếu Odoo, phương pháp luận, thảo luận.  
- Chỉ nói chức năng Odoo "đã được kiểm thử" khi hồ sơ (ghi chú, tiêu chí con D, nhật ký, `D_TEST_ENVIRONMENT`) xác nhận; có tài liệu không đồng nghĩa đã kiểm thử, và đã kiểm thử một chức năng không đồng nghĩa quy trình hoàn chỉnh đã vận hành.  
- Không viết Abstract, Discussion, Conclusion theo kết quả mong muốn trước khi có số.  
- Nếu thiếu dữ liệu, nói chính xác thiếu gì; làm được phần nào thì làm, nhưng không trình bày bản thiếu kết quả như bài đã hoàn chỉnh.  
- Mục tiêu là đánh giá thực tế bốn cấu hình trong phạm vi đã xác định, không phải chứng minh một phương pháp nào vượt trội. Chất lượng khoa học và tính truy vết được ưu tiên hơn kết quả "đẹp".

---

# PHẦN 11 — KIỂM TRA CUỐI (trước khi xuất)

1. Số liệu: đếm lại 180/720/36/432/1.008; kiểm tra 72 lượt bổ sung, 252 lượt duy nhất, 108 lượt ở tập chung; xác nhận phạm vi đối chiếu điểm gốc S4–S7 đúng 12 output/người (48 ô/người, 144 ô tổng cộng nếu S7 lưu đầy đủ), không đếm lại lượt gốc hoặc ghép nhầm bộ; mọi số trong văn bản \= số trong bảng \= số trong kết quả tính.  
2. Nhất quán: Abstract ↔ Results ↔ Discussion ↔ Conclusion; RQ ↔ thiết kế ↔ thống kê ↔ kết luận; đơn vị phân tích (15 bài, Median qua ba lần sinh) được nhắc nhất quán.  
3. Không còn số liệu, hình, nhận định thuộc thiết kế cũ.  
4. Nhãn A–D và hướng điểm khớp rubric; D được mô tả là kết hợp tài liệu chính thức và kiểm thử triển khai các chức năng chính thức, với phạm vi kiểm thử đúng theo hồ sơ.  
5. Tham khảo: tồn tại, liên quan, được trích đầy đủ hai chiều.  
6. Mọi góp ý reviewer đã có trạng thái trung thực.  
7. LaTeX: biên dịch sạch, số trang trong `PAGE_RANGE`, không file ngoài, không cảnh báo nghiêm trọng.  
8. Khối VERIFICATION NOTES đã điền.

---

# PHẦN 12 — TRÌNH TỰ THỰC HIỆN

Đọc tài liệu và kiểm kê → kiểm tra dữ liệu (Phần 4\) → *\[dừng nếu có lỗi chặn\]* → khóa kế hoạch phân tích → Alpha → Median qua ba lần sinh → mô tả → Friedman \+ Holm → Kendall's W → Wilcoxon \+ Holm (nếu đủ điều kiện) → rank-biserial → phân tích bổ sung và định tính → xác minh tài liệu tham khảo → viết bài LaTeX → biên dịch và kiểm tra (Phần 11\) → xuất `paper.tex`.

Hãy thực hiện đầy đủ, không dừng ở việc lập kế hoạch.