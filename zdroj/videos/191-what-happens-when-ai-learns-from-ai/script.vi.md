<!-- S01 -->
Đoạn văn này nói về tháp nhà thờ.
Ai đã xây chúng ở nước Anh thời trung cổ,
và xây như thế nào.

<!-- S02 -->
Các nhà nghiên cứu đưa một đoạn văn như thế
cho một mô hình AI nhỏ
và bảo nó viết tiếp.

<!-- S03 -->
Rồi họ huấn luyện một mô hình mới
trên những gì mô hình đầu tiên đã viết.
Rồi thêm một mô hình nữa,
trên những gì mô hình thứ hai viết ra.

<!-- S04 -->
Chín thế hệ sau,
khi được đưa đúng đoạn văn đó,
mô hình đã viết ra thế này.

<!-- S05 -->
Thỏ rừng đuôi đen.
Thỏ rừng đuôi trắng.
Thỏ rừng đuôi xanh lam.
Thỏ rừng đuôi đỏ.
Thỏ rừng đuôi vàn...
và đoạn trích dừng ở đó, ngay giữa một từ.

<!-- S06 -->
Công bằng mà nói, mô hình đầu tiên
cũng chẳng giỏi giang gì.
Nó rất nhỏ,
và đã nói sai về các nhà thờ
ngay từ đầu.

<!-- S07 -->
Nhưng các lỗi sai không phải điều đáng nói.
Điều đáng nói là sự trôi dạt.
Mỗi thế hệ học
từ thế hệ trước đó,
và lần nào cũng vậy,
có một thứ gì đó bị mất đi.

<!-- S08 -->
Vậy tại sao một mô hình lại quên
những gì nó từng biết?
Và nó quên điều gì trước tiên?

<!-- S09 -->
Nó không phát điên chỉ sau một đêm.
Đầu tiên, nó lặng lẽ quên đi
những thứ hiếm gặp.

<!-- S10 -->
Các nhà thống kê gọi những thứ hiếm gặp
ở rìa của một phân phối
là “phần đuôi”.
Sau chừng ấy chú thỏ rừng,
thì đó chỉ là trùng hợp.
Nhưng trùng hợp thế cũng hay thật.

<!-- S11 -->
Để thấy chuyện này diễn ra nhanh thế nào,
chúng tôi đã chạy một mô phỏng đơn giản
của chính cơ chế đó.
Không phải thí nghiệm trong bài báo.
Chỉ là ý tưởng đằng sau nó.

<!-- S12 -->
Lấy 10.000 từ.
Vài từ thì phổ biến,
còn phần lớn là hiếm.
Viết một văn bản dài 100.000 từ,
dùng mỗi từ với tần suất
đúng như nó thực sự xuất hiện.

<!-- S13 -->
Rồi lập một danh sách từ mới
chỉ từ văn bản đó,
và dùng nó để viết văn bản tiếp theo.

<!-- S14 -->
Chỉ sau một thế hệ,
14% vốn từ vựng
đã biến mất.
Mọi từ biến mất
đều là từ hiếm.

<!-- S15 -->
Và đây là lý do chẳng ai nhận ra.
Trong văn bản thông thường, những từ bị mất
cộng lại chỉ chiếm khoảng 2%
tổng số từ được dùng.

<!-- S16 -->
Trong mô phỏng này,
một khi một từ biến mất khỏi dữ liệu,
nó không thể được truyền lại.
Thế hệ sau không bao giờ thấy nó,
nên cũng không bao giờ học được nó.

<!-- S17 -->
Đó là toàn bộ vấn đề
gói gọn trong một câu.
Mô hình lúc nào cũng chỉ thấy một mẫu,
mà một mẫu không bao giờ cho thấy toàn cảnh.

<!-- S18 -->
Đây là cách rõ ràng nhất để thấy điều đó.
Hình dạng nổi tiếng nhất trong thống kê,
đường cong hình chuông.
Phần lớn giá trị nằm ở giữa,
càng ra rìa càng ít dần.

<!-- S19 -->
Chọn ngẫu nhiên 100 điểm từ nó.
Từ các điểm đó, tính ra một đường cong mới.
Chọn ngẫu nhiên 100 điểm mới
từ đường cong đó.
Rồi lặp lại.

<!-- S20 -->
Lần nào cũng vậy,
đường cong mới thu được
lại hơi rộng quá,
hoặc hơi hẹp quá.
Hoàn toàn ngẫu nhiên.
Lẽ ra mọi thứ phải bù trừ cho nhau.

<!-- S21 -->
Không hề.
Sau 50 thế hệ,
trong một lần chạy điển hình,
những giá trị nằm xa trung tâm
đã hiếm đi hơn 20 lần
so với lúc bắt đầu.

<!-- S22 -->
Sau 100 thế hệ,
phương sai của đường cong
chỉ còn hơn một phần ba một chút
so với ban đầu.

<!-- S23 -->
Giờ mới đến phần kỳ lạ.

<!-- S24 -->
Chúng tôi đã chạy toàn bộ quá trình
10.000 lần.
Và nếu bạn tính trung bình phương sai
trên tất cả các lần chạy đó,
nó vẫn nằm đúng chỗ ban đầu.

<!-- S25 -->
Đó không phải điều kỳ quặc của mô phỏng.
Với kiểu lấy mẫu lặp lại này,
điều đó được toán học đảm bảo.
Vậy mà gần như từng lần chạy một
đều đang sụp đổ.

<!-- S26 -->
Qua từng lần chạy,
các đường cong hẹp dần.
Và mỗi đường lại trôi đi một nơi khác.
Đường này dừng ở đây.
Đường kia, ở đằng kia.

<!-- S27 -->
Trung bình vẫn giữ ổn định
vì ở một số ít lần chạy,
đường cong phình ra cực kỳ rộng,
và bù lại
cho tất cả những đường đang co lại.

<!-- S28 -->
Sau 1.000 thế hệ,
ở 96 trên 100 lần chạy,
phương sai đã co xuống dưới một phần mười
so với ban đầu.

<!-- S29 -->
Với mô hình đơn giản này,
các nhà nghiên cứu đã chứng minh
nó kết thúc ở đâu.
Với xác suất bằng một,
phương sai tiến về không.
Mỗi lần chạy, đường cong co thành một đỉnh nhọn, hẹp.
Chỉ là mỗi lần một đỉnh khác.

<!-- S30 -->
Vậy trung bình không hẳn là nói dối.
Nó đang mô tả một thế giới
mà không lần chạy nào đi tới.

<!-- S31 -->
Và đó là lý do chuyện này rất khó nhận ra.
Mỗi thế hệ trông
gần như y hệt thế hệ trước.
Mỗi bước đều rất nhỏ,
và có thể đi theo một trong hai hướng.

<!-- S32 -->
Nhưng các bước không triệt tiêu nhau.
Chúng cộng dồn lại.
Và phần rìa biến mất trước tiên.

<!-- S33 -->
Vậy đó là cơ chế.
Câu hỏi thực sự là
vòng lặp này có thật sự đang diễn ra không.

<!-- S34 -->
Các công ty AI huấn luyện mô hình của họ
trên những bản chụp khổng lồ của web.
Và web đang ngày càng đầy
văn bản do AI viết.

<!-- S35 -->
Một phân tích đã xem xét 55.000
bài viết tiếng Anh
từ một trong những kho lưu trữ web công khai đó.
Đến năm 2025, khoảng một nửa số bài viết mới
chủ yếu do AI viết.

<!-- S36 -->
Nhưng con số này không còn tăng nữa.
Khoảng một năm nay,
nó cứ dao động quanh mức một nửa.
Và các công cụ phát hiện AI đôi khi
cũng gắn cờ cả văn bản do người viết,
nên hãy dè dặt với con số chính xác.

<!-- S37 -->
Có thể bạn từng nghe một con số lớn hơn.
Tới 90% mọi thứ trên mạng
đến năm 2026 có thể do AI tạo ra.

<!-- S38 -->
Con số đó đến từ một báo cáo năm 2022
của Europol, cơ quan cảnh sát của EU.
Nguồn của con số ấy là một chú thích
dẫn tới một cuốn sách.

<!-- S39 -->
Trong bản sửa đổi năm 2024,
câu đó đã không còn.
Báo cáo chỉ nói
rằng chương đó đã được cập nhật.
Và giờ đã là năm 2026.

<!-- S40 -->
Còn một điều nữa đáng để biết.
Chúng tôi không tìm được một trường hợp nào được ghi nhận
về một mô hình AI thương mại
trở nên kém đi vì văn bản do AI viết
trên web.

<!-- S41 -->
Và thí nghiệm ở đầu
video này chỉ có quy mô nhỏ.
Một mô hình tí hon, được huấn luyện lại chín lần.
Sự sụp đổ hoàn toàn thành một đỉnh nhọn duy nhất
được chỉ ra trên những mô hình toán học đơn giản hơn.

<!-- S42 -->
Vậy sự sụp đổ mô hình là có thật
xét về mặt cơ chế.
Còn việc nó có đang xảy ra
với AI bạn dùng hôm nay hay không
thì vẫn là câu hỏi bỏ ngỏ.

<!-- S43 -->
Vậy quy tắc hiển nhiên sẽ là:
đừng cho văn bản do AI viết vào dữ liệu huấn luyện.
Chỉ có điều, một số công ty AI
lại làm điều ngược lại.

<!-- S44 -->
Tháng 12 năm 2024,
Microsoft ra mắt một mô hình tên là Phi-4.
40% lượng văn bản
dùng để huấn luyện nó
được viết bởi các mô hình AI khác.

<!-- S45 -->
Một cách có chủ đích.
Và nó hiệu quả.
Trong các thử nghiệm của Microsoft, việc học thêm nhiều lượt
trên văn bản do AI viết
cho kết quả tốt hơn việc thêm văn bản mới
từ web.

<!-- S46 -->
Vậy AI có thể học từ AI.
Đó không phải là vấn đề.

<!-- S47 -->
Điều đó không có nghĩa 40%
là con số an toàn cho tất cả.
Nó hiệu quả là nhờ cách
văn bản đó được tạo ra.

<!-- S48 -->
Nó được viết bởi một mô hình mạnh hơn
mô hình đang được huấn luyện.
Nó đã được lọc và kiểm tra.
Nó xuất phát từ văn bản do con người viết.
Và dữ liệu do con người tạo ra
vẫn luôn nằm trong dữ liệu huấn luyện.

<!-- S49 -->
Hãy so sánh với vòng lặp
trong bài báo trên Nature.
Ở đó, mỗi thế hệ học
từ thế hệ trước đó.
Không có gì được kiểm tra,
và ở phiên bản khắc nghiệt nhất,
dữ liệu gốc bị vứt bỏ.

<!-- S50 -->
Và chính điểm cuối cùng đó
hóa ra lại quan trọng nhất.

<!-- S51 -->
Năm 2024, một nhóm khác
chạy lại vòng lặp với đúng một thay đổi.
Thay vì thay dữ liệu cũ
bằng dữ liệu mới,
họ giữ lại tất cả,
và tiếp tục bổ sung dữ liệu mới.

<!-- S52 -->
Khi dữ liệu bị thay thế,
sai số cứ tăng mãi,
thế hệ này qua thế hệ khác.
Khi dữ liệu được tích lũy,
sai số chững lại.
Theo tính toán của họ,
sai số thậm chí không bao giờ có thể tăng gấp đôi.

<!-- S53 -->
Mô phỏng nhỏ của chúng tôi cũng cho thấy như vậy.
Chỉ cần giữ 10 giá trị mới
trong mỗi 100 giá trị,
là đường cong vẫn chưa sụp đổ
sau 1.000 thế hệ.

<!-- S54 -->
Dữ liệu do AI viết chiếm bao nhiêu thì an toàn
vẫn còn đang được tranh cãi.
Một số nhà nghiên cứu cho rằng chiếm phần lớn cũng được,
nếu được lọc.
Một bài báo lý thuyết lập luận
rằng trong một số điều kiện,
chỉ 1% thôi cũng có thể gây hại.

<!-- S55 -->
Nhưng có một điều họ đều đồng ý.
Vứt bỏ dữ liệu gốc của con người
thì phần rìa sẽ biến mất.

<!-- S56 -->
Và phần rìa không chỉ là những con số.
Các tác giả của bài báo trên Nature chỉ ra
rằng các sự kiện hiếm thường lại chính là
những điều quan trọng với các nhóm yếu thế.

<!-- S57 -->
Văn bản do AI viết sẽ không tự
biến mất.
Muốn văn bản do con người viết còn tồn tại,
thì ai đó phải lưu giữ chúng,
và ghi lại chúng đến từ đâu.

<!-- S58 -->
Vậy nếu AI có thể học
từ chính những gì nó tạo ra,
làm sao chúng ta đảm bảo
cuối cùng nó sẽ không quên
thế giới đã tạo ra nó?

<!-- S59 -->
Vậy mình có một câu hỏi cho bạn.
Liệu dữ liệu do AI tạo ra
có bao giờ nên thay thế dữ liệu do con người tạo ra
trong huấn luyện?
Và nếu có, bạn sẽ vạch ranh giới ở đâu?
Hãy cho mình biết trong phần bình luận.
