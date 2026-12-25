<!-- S01 -->
Tháng 11 năm 2026,
Microsoft có tin vui
cho người dùng Windows 11.
Theo họ, File Explorer
đã nhanh hơn đáng kể.

<!-- S02 -->
Công ty cuối cùng đã tìm ra
vì sao nó cứ bị đơ,
giật lag và hiện
biểu tượng tải mãi không dứt.

<!-- S03 -->
Vậy cách sửa là gì?
Nhiều việc có thể cần đến
mạng hoặc ổ đĩa
đã được chuyển ra khỏi luồng
chạy giao diện người dùng.

<!-- S04 -->
Khoan đã.
Họ đã chạy những việc đó
trên luồng giao diện sao?

<!-- S05 -->
Có vẻ là vậy.
Việc kiểm tra xem một tệp có sẵn
trên OneDrive hay không có thể làm kẹt
chính luồng vẽ cửa sổ
và phản hồi các cú nhấp của bạn.

<!-- S06 -->
Với hầu hết lập trình viên làm
ứng dụng có giao diện đồ họa,
đây là một trong những quy tắc đầu tiên
mà họ học được.

<!-- S07 -->
Vậy làm sao một trong những
công ty phần mềm lớn nhất thế giới
lại phải sửa điều này vào năm 2026,
trong một trong những chương trình phổ biến nhất?
Và tại sao cách sửa không đơn giản là
"cứ dùng một luồng khác"?

<!-- S08 -->
Hãy bắt đầu từ những điều cơ bản.
Hầu hết ứng dụng có giao diện đồ họa
có một luồng chính
cho giao diện người dùng.

<!-- S09 -->
Nó xử lý cú nhấp chuột,
thao tác bàn phím và các sự kiện cửa sổ,
và giữ cho những gì bạn thấy
trên màn hình luôn được cập nhật.

<!-- S10 -->
Bạn nhấp vào một thư mục.
Ứng dụng phải nhận ra cú nhấp đó,
mở thư mục, hiện nội dung bên trong,
và sẵn sàng cho bất cứ việc gì bạn làm tiếp.

<!-- S11 -->
Tất cả đều đi qua luồng giao diện.
Và một luồng chỉ có thể làm
một việc tại một thời điểm.

<!-- S12 -->
Nếu nó bắt đầu chờ một thứ gì đó chậm,
nó không thể phản hồi thao tác chuột của bạn
trong lúc chờ.
Cửa sổ vẫn còn đó,
nhưng nó ngừng phản ứng.

<!-- S13 -->
Bạn nhấp.

<!-- S13b -->
Không có gì xảy ra.

<!-- S13c -->
Bạn nhấp lần nữa.

<!-- S13d -->
Vẫn không có gì.

<!-- S14 -->
Sau khoảng năm giây,
Windows kết luận
rằng cửa sổ không phản hồi,
và ghi điều đó lên thanh tiêu đề.

<!-- S15 -->
Bộ xử lý của bạn có thể gần như rảnh rỗi.
Ổ SSD của bạn có thể hoàn toàn ổn.
Điều đó không quan trọng.
Luồng duy nhất nói chuyện với bạn
đang bận chờ.

<!-- S16 -->
Vì thế một trong những quy tắc đầu tiên
khi xây dựng giao diện đồ họa là:
đừng bao giờ bắt luồng giao diện chờ
bất cứ thứ gì có thể chậm.

<!-- S17 -->
Một ổ đĩa chậm. Một ổ mạng.
Một máy chủ từ xa. Một phép tính lớn.
Những việc đó nên được xử lý ở nơi khác,
trong một luồng nền,
hoặc thông qua một lời gọi bất đồng bộ.

<!-- S18 -->
Dù bạn bắt đầu với C++ Builder,
Qt hay một ứng dụng Android,
bạn đều gặp quy tắc này từ sớm.

<!-- S19 -->
Android thậm chí còn theo dõi điều đó.
Nếu luồng chính của một ứng dụng không phản hồi
tương tác của người dùng trong khoảng năm giây,
hệ thống sẽ đề nghị đóng ứng dụng.

<!-- S20 -->
Vì người dùng không quan tâm
việc đó quan trọng đến mức nào.
Nếu một cú nhấp không làm gì cả,
người ta sẽ thấy ứng dụng như bị hỏng.

<!-- S21 -->
Vậy sao không đơn giản là chuyển
mọi tác vụ tốn thời gian sang một luồng khác
cho xong chuyện?

<!-- S22 -->
Vì luồng nền
có thể tìm ra câu trả lời,
nhưng không thể cứ thế thò tay vào cửa sổ
và thay đổi nó.
Nó phải trao kết quả
lại cho luồng giao diện.

<!-- S23 -->
Và đến lúc câu trả lời tới,
có thể nó không còn cần nữa.
Có thể bạn đã ở
trong một thư mục khác.
Chương trình phải nhận ra điều đó,
và bỏ câu trả lời cũ đi.

<!-- S24 -->
Trong lúc đó, giao diện
phải hiển thị một thứ gì đó.
Một phần tử giữ chỗ. Một vòng tròn tải.
Một mục menu ghi "đang tải".

<!-- S25 -->
Chuyển việc sang một luồng khác
là phần dễ.
Phần khó là thiết kế
sao cho ứng dụng vẫn ổn
khi bạn chưa biết câu trả lời.

<!-- S26 -->
Hãy nhớ điều đó,
vì đó chính là
chỗ File Explorer gặp khó khăn.

<!-- S27 -->
Lời giải thích đến từ Ian LeGrow,
phó chủ tịch tập đoàn của Microsoft
phụ trách phần lõi của Windows,
khi trả lời câu hỏi tại Microsoft Ignite.

<!-- S28 -->
Một ví dụ là câu hỏi
mà Explorer cứ hỏi đi hỏi lại.
Theo lời LeGrow:
"Ồ, tệp OneDrive đó
có sẵn hay không?
Để tôi kiểm tra qua mạng."

<!-- S29 -->
Hãy nghĩ xem điều đó nghĩa là gì.
Bạn mở một thư mục.
Một số tệp trong đó
có thể chỉ tồn tại trên đám mây.

<!-- S30 -->
Để biết điều đó, có thể cần đến mạng.
Và nếu việc kiểm tra đó chạy trên luồng giao diện,
cả cửa sổ phải chờ câu trả lời.

<!-- S31 -->
LeGrow cũng nhắc đến việc kiểm tra ổ đĩa
và các thao tác khác
có thể cần truy cập
thiết bị lưu trữ hoặc mạng.

<!-- S32 -->
Điều tương tự xảy ra
trong menu chuột phải.
Một số mục trong đó
hiện "đang tải, đang tải,
đang tải, đang tải",
vì chúng đang lấy dữ liệu
từ mạng.

<!-- S33 -->
Như trang công nghệ Windows Latest
mô tả,
menu dài ra
và xê dịch dưới con trỏ
khi các mục đó lần lượt tải xong,
nên người dùng nhấp nhầm mục.

<!-- S34 -->
Đó chính là phần khó lúc nãy.
Menu hiện ra
trước khi biết bên trong có gì,
rồi các mục tự đổi chỗ
ngay dưới con trỏ của bạn.

<!-- S35 -->
Không chỉ chậm.
Mà còn khó chịu khi dùng.

<!-- S36 -->
LeGrow mô tả cách sửa
là một đợt dọn dẹp tổng thể.
Nhiều thứ có thể cần đến
mạng hoặc việc kiểm tra ổ đĩa
đã được chuyển sang các luồng riêng.

<!-- S37 -->
Microsoft nói việc này đã loại bỏ
khoảng 80%
những thứ khiến Explorer bị treo.

<!-- S38 -->
Hãy để ý con số đó nghĩa là gì.
Nó không có nghĩa là Explorer
nhanh hơn 80%.
Nó có nghĩa là 80%
nguyên nhân gây treo
đã biến mất.

<!-- S39 -->
Vậy là Explorer đôi lúc vẫn bị treo.
Và đến nay, chưa ai bên ngoài Microsoft
đo xem
điều đó thực sự giúp được bao nhiêu.

<!-- S40 -->
Dù vậy, hãy nhìn xem cách sửa là gì.
Không phải một engine kết xuất mới.
Không phải một hệ thống tệp mới.
Chỉ là chuyển các tác vụ tốn thời gian ra khỏi luồng
giữ cho cửa sổ luôn phản hồi.

<!-- S41 -->
Vậy ngay từ đầu, việc đó
đã lọt vào đó bằng cách nào?
Chúng ta không cần đoán.
LeGrow đã nói thẳng:

<!-- S42 -->
"Theo thời gian, điều đã xảy ra
là người ta thêm vào luồng giao diện
những thứ lẽ ra không nên ở đó."

<!-- S43 -->
Theo thời gian.
Không ai ngồi xuống và quyết định
bắt giao diện
phải chờ mạng.

<!-- S43b -->
Một công ty có nhiều tiền
và kinh nghiệm như vậy
không đơn giản là quên một quy tắc
mà người mới học từ rất sớm.
Họ đã dần xa rời quy tắc đó,
qua từng lần bổ sung nhỏ.

<!-- S44 -->
File Explorer có lịch sử hàng chục năm.
Nó không chỉ là một cửa sổ
hiện các tệp trên ổ SSD của bạn.

<!-- S45 -->
Nó xử lý các vị trí mạng,
lưu trữ đám mây, bản xem trước,
thông tin chi tiết của tệp và menu chuột phải,
cùng nhiều phần khác của Windows.

<!-- S46 -->
Mỗi thứ trong số đó được thêm vào
bởi ai đó, vào một lúc nào đó,
và mỗi phần bổ sung
có lẽ trông vô hại khi đứng riêng.

<!-- S47 -->
Có người đi đường tắt.
Một sự phụ thuộc trở thành vĩnh viễn.
Một thành phần ban đầu đơn giản
cuối cùng lại chịu trách nhiệm
cho mười việc chẳng liên quan gì đến nhau.

<!-- S48 -->
Một thành phần gọi một thành phần khác.
Thành phần đó lại hỏi một thành phần khác nữa.
Và ở đâu đó trong chuỗi ấy,
một lời gọi trông vô hại
đang chờ mạng.

<!-- S49 -->
Mọi thứ vẫn chạy
phần lớn thời gian,
nên không ai muốn liều
động vào nó.

<!-- S50 -->
Và người dùng có để ý.
Năm 2021, trước cả khi Windows 11 ra mắt,
một người thử nghiệm trên diễn đàn của chính Microsoft
nói rằng thư mục OneDrive trong Explorer
mất rất lâu mới mở được,
và đôi khi bị đơ.

<!-- S51 -->
Microsoft cũng đã cố
tạo cảm giác Explorer nhanh hơn.
Năm 2025, họ bắt đầu thử nghiệm
tải sẵn Explorer ở chế độ nền,
trước cả khi bạn mở nó.
Và vào tháng 6 năm 2026,
một bản cập nhật đã giúp nó khởi động nhanh hơn.

<!-- S52 -->
Điều đó giúp cửa sổ hiện ra sớm hơn.
Nhưng nó không giúp được
khi bạn nhấp chuột phải vào một tệp
và một mục menu lại đi tìm
thứ gì đó trên mạng.

<!-- S53 -->
Có sự khác biệt
giữa việc làm cho một ứng dụng
trông nhanh hơn,
và khắc phục nguyên nhân
khiến nó cứ bị kẹt.

<!-- S54 -->
Và đây là chỗ câu chuyện trở nên
thú vị hơn chuyện luồng.
Chẳng có gì sai khi
File Explorer biết về OneDrive.

<!-- S55 -->
Hiện một biểu tượng đám mây nhỏ
cạnh một tệp là tích hợp.
Đó là điều bạn mong đợi
ở một trình quản lý tệp hiện đại.

<!-- S56 -->
Vấn đề bắt đầu
khi việc OneDrive có trả lời hay không
quyết định việc Explorer
có trả lời được bạn hay không.
Đó không còn là sự tích hợp nữa.
Đó là sự phụ thuộc.

<!-- S57 -->
Một trình quản lý tệp có thể làm việc
với một dịch vụ đám mây.
Nhưng nó không nên cần dịch vụ đó
chỉ để mở một thư mục
hay hiện một menu.

<!-- S58 -->
Cứ hỏi đám mây, không sao cả.
Nhưng đừng chờ nó.
Hãy hiện những gì bạn đã biết,
và điền phần còn lại
khi câu trả lời đến.

<!-- S59 -->
Nếu mạng chậm,
biểu tượng đám mây có thể hiện ra
muộn hơn một chút.
Cửa sổ thì không được.

<!-- S60 -->
Vậy vấn đề thật sự
không phải là Microsoft
không biết cách làm cho
File Explorer nhanh.

<!-- S61 -->
Microsoft làm ra Windows,
các công cụ mà mọi người dùng
để xây dựng ứng dụng Windows,
và cả tài liệu
dặn họ
đừng chặn luồng giao diện.

<!-- S62 -->
Vấn đề là
một quy tắc kỹ thuật cơ bản
đã không được thực thi nhất quán
khi phần mềm thay đổi theo thời gian.

<!-- S63 -->
Một giao diện phản hồi nhanh
không nên là thứ được công bố
như một cải tiến hiệu năng.
Nó nên là một yêu cầu
mà mọi tính năng mới đều phải đáp ứng.

<!-- S64 -->
Đôi khi cải tiến tốt nhất
không phải là thêm một tính năng.
Không phải thêm một trợ lý,
thêm một bảng gợi ý,
hay thêm một menu được thiết kế lại.

<!-- S65 -->
Đôi khi chỉ đơn giản là đảm bảo
rằng khi ai đó nhấp vào một thư mục,
ứng dụng không mất
ba giây tiếp theo
để chờ mạng.

<!-- S66 -->
Microsoft nói
họ đã làm phần lớn việc đó cho Explorer.
Nếu điều đó được xác nhận, đó là tin tốt.
Hãy xem cảm giác thế nào
khi nó đến tay tất cả mọi người.

<!-- S67 -->
Nhưng bài học này không chỉ
dành cho một trình quản lý tệp.
Phần mềm không thể tốt mãi
chỉ vì từng tính năng đều chạy được.
Nó chỉ giữ được chất lượng khi các quy tắc
áp dụng cho tính năng thứ một trăm
cũng như cho tính năng đầu tiên.

<!-- S68 -->
Vậy đây là câu hỏi dành cho bạn.
Chương trình nào trên máy tính của bạn
vẫn bị đơ dù lẽ ra không nên,
và bạn nghĩ
nó đang chờ cái gì?
Hãy cho mình biết trong phần bình luận.
