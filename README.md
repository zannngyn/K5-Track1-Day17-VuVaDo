# K5-Track1-Day17-VuVaDo

Danh sách thành viên: xem [TEAM.md](TEAM.md).

## 1. Case đã chọn

Case 5, Ghi chú: Gom việc từ ghi chú.

Solution directive:
> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.

## 2. Problem Hypothesis Brief

Capability trung tính:
> Từ những ghi chú lưu vội dưới dạng chữ, ảnh hoặc âm thanh, rút ra các việc cần làm rõ ràng, xếp theo hạn và nhắc người dùng trước khi tới hạn.

Chuỗi thay đổi kỳ vọng: danh sách việc cần làm có hạn và nhắc việc, tạo mỗi tối → người dùng ghi nhanh mà không phải tự phân loại, rồi rà và xử lý theo danh sách được gom → không sót việc, không trễ hạn.

Actor chọn điều tra trước: người ghi nhanh việc cần làm cho bản thân bằng chữ, ảnh chụp hoặc ghi âm trong lúc đang bận. Họ vừa tạo ra ghi chú thô, vừa phải tự tìm lại và sắp xếp chúng. Hai actor khác đã cân nhắc: người nhận việc từ người khác qua nhiều kênh, và bên giao việc.

JTBD Hypothesis:
> Khi tôi phải ghi vội nhiều mảnh thông tin rời rạc trong lúc đang làm việc khác, tôi muốn gom được các việc cần làm cùng hạn của từng việc mà không tốn nhiều công, để làm đúng việc, đúng hạn, không phải lục lại và không phải lo quên.

Pain Hypothesis A (ghi chú phân mảnh, khó tìm lại):
> Khi rà lại những việc đã ghi vội, người ghi nhanh khó nhận ra và gom đủ các việc cần làm vì chúng nằm rải rác trong chữ, ảnh chụp và ghi âm, lẫn với ghi chú không phải việc. Hậu quả là mất thời gian tìm, sót việc hoặc trễ hạn.

Pain Hypothesis B (ghi chú chỉ là nháp tạm):
> Việc quan trọng đã được đưa ngay vào lịch hoặc làm xong. Ghi chú bị bỏ quên chỉ là việc ít quan trọng hoặc ghi không rõ phải làm gì, nên hậu quả không đủ lớn để người dùng muốn đổi cách làm.

Nhóm điều tra A trước nhưng thiết kế câu hỏi để kiểm tra chéo B, vì B có thể bác bỏ cả bài toán.

Problem Hypothesis:
> Khi đang bận và phải lưu vội việc phát sinh bằng chữ ngắn, ảnh chụp hoặc ghi âm, người ghi nhanh khó gom lại những việc mình phải làm cùng hạn của từng việc, vì thông tin nằm rải rác ở nhiều định dạng và lẫn với ghi chú thường. Hậu quả là mất công lục tìm, sót việc hoặc trễ hạn.

Điều phải đúng:
1. Người dùng thật sự lưu việc cần làm lẫn trong ghi chú rời rạc thay vì ghi thẳng vào chỗ quản lý công việc.
2. Khó tìm lại hoặc sót việc gây hậu quả quan sát được (trễ hạn, làm lại, quên việc đã hứa) và xảy ra thường xuyên.

Điều có thể bác bỏ:
1. Việc quan trọng đã được đưa vào lịch hoặc nhắc việc ngay lúc đó; thứ còn trong ghi chú quên cũng không sao (ủng hộ B).
2. Người dùng gần như không mở lại ghi chú cũ, hoặc không yên tâm để quy trình tự động lọc thông tin cá nhân.

Evidence Map:

| Cần kiểm tra | Làm nhóm tin hơn | Làm nhóm nghi ngờ |
| :--- | :--- | :--- |
| Situation có thật | Kể chi tiết được lần gần nhất trong 7 ngày đã ghi vội rồi phải quay lại tìm | Hiếm khi lưu việc kiểu này, hoặc ghi thẳng vào danh sách việc |
| Pain có ý nghĩa | Tốn nhiều thời gian tìm, phải mở từng ghi chú để nhớ | Tìm lại mất vài giây |
| Có workaround | Ký hiệu riêng, ghim, tự gửi lại, đặt báo thức, chép lại cuối ngày | Không bù đắp gì, không thấy bất tiện |
| Có hậu quả | Từng quên hẳn việc, trễ hạn, phải xin lỗi, hỏi lại người khác | Có sót nhưng toàn việc không quan trọng |
| Pattern lặp lại | Xảy ra nhiều lần mỗi tuần | Lâu lâu mới gặp |

Solution Parking Lot:

| # | Hướng | AI / Không AI |
| :-: | :--- | :--- |
| 1 | Mỗi tối tự quét ghi chú, nhận ra việc cần làm, đoán hạn, gom danh sách, đặt nhắc | AI |
| 2 | Gắn nhãn nhanh "Việc cần làm" + "Hôm nay / Tuần này" ngay lúc ghi để tách sang danh sách riêng | Không AI |
| 3 | Nhắc cố định cuối ngày để tự lướt 3 đến 5 ghi chú mới nhất và giữ lại việc cần làm | Không AI |
| 4 | Ảnh hoặc ghi âm chưa được đánh dấu đã xem sau một khoảng thời gian thì nhắc mở lại | Không AI |
| 5 | Chuyển ghi âm và chữ trong ảnh thành văn bản ngay khi lưu để tìm bằng từ khóa | AI |

## 3. Conversation Guide phiên bản cuối

### Những gì đã sửa sau phỏng vấn

| Chỗ sửa | Trước | Sau | Vì sao (dựa trên buổi phỏng vấn nào) |
| :--- | :--- | :--- | :--- |
| [Nhóm điền sau Chặng 4] | | | |

Gợi ý cần kiểm chứng qua phỏng vấn, chỉ áp dụng nếu buổi phỏng vấn cho thấy đúng là có vấn đề:
- Big 3 câu 3, vế "có loại ghi chú nào bạn lưu xong rồi gần như không mở lại" hỏi khái quát thói quen, không neo vào một lần cụ thể.
- Big 3 câu 2, vế "nếu chưa thì nhờ đâu bạn không bị sót" dễ khiến user tự giải thích chung chung.

### Big 3

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :-: | :--- | :--- | :--- |
| 1 | Từ lúc ghi vội đến lúc bắt tay vào làm, người dùng xử lý ra sao? | Trình tự một lần gần đây: định dạng, nơi lưu, thời gian tìm lại, cách đánh dấu hay chép tay | Việc quan trọng đã vào lịch hoặc làm ngay, ghi chú chỉ còn thông tin vặt |
| 2 | Sót việc hoặc khó tìm có gây thiệt hại thật không? (câu hỏi "đáng sợ") | Một sự cố cụ thể (trễ hạn, quên lời hứa, hỏi lại, làm bù) lặp lại gần đây | *"Lâu lâu quên nhưng toàn việc nhỏ"*, *"tìm mất 10 giây là ra"* (nghiêng về B) |
| 3 | Họ mở lại ghi chú vào lúc nào, vì sao? | Có thời điểm cố định để rà, hay chỉ mở khi sực nhớ hoặc bị hỏi | Không bao giờ tự xem lại, thường bỏ qua lời nhắc cuối ngày |

### Tiêu chí tuyển người
> Người đã từng ghi nhanh hoặc lưu một việc cần làm (bằng chữ, ảnh chụp, ghi âm hoặc tin nhắn tự gửi) trong lúc đang bận, rồi phải tìm lại nó, trong 7 ngày gần đây.

### Recruitment check
> *"Trong 7 ngày gần đây, có lần nào bạn đang bận nên ghi vội một việc cần làm, bằng chữ, chụp ảnh, ghi âm hay tự nhắn cho mình, rồi sau đó phải mở ra tìm lại không?"*

Nếu trả lời "Không": báo giảng viên để đổi cặp.

### Lời mở đầu
> *"Chào [Tên], mình đang tìm hiểu cách mọi người lưu và nhớ các việc cần làm trong ngày. Buổi nói chuyện khoảng 15 phút, không phải để kiểm tra hay giới thiệu sản phẩm gì, và không có câu trả lời đúng sai. Mình chỉ muốn nghe vài chuyện thật gần đây của bạn. Bạn cho mình ghi âm để ghi chép cho chính xác nhé?"*

### Story opener
> *"Bạn kể mình nghe lần gần nhất bạn ghi vội một việc cần làm (bằng chữ, ảnh chụp hay ghi âm) rồi sau đó phải tìm lại nó nhé. Lúc đó bạn đang làm gì, và chuyện diễn ra thế nào?"*

### Big 3 Questions

| # | Câu hỏi |
| :-: | :--- |
| 1 | *"Từ lúc lưu thông tin đó đến lúc làm xong (hoặc nhớ ra để làm), bạn đã làm những gì để tìm lại và theo dõi nó? Có lúc nào bạn chép lại, ghim lên hay dùng mẹo riêng không?"* |
| 2 | *"Mấy tuần gần đây, có lần nào bạn sót hoặc làm trễ một việc vì đã lưu vội như vậy không? Nếu có thì hậu quả lúc đó thế nào? Nếu chưa thì nhờ đâu bạn không bị sót?"* |
| 3 | *"Lần gần nhất bạn tự mở lại những thứ đã ghi vội trong ngày là lúc nào, và vì sao lúc đó bạn mở? Có loại ghi chú nào bạn lưu xong rồi gần như không mở lại không?"* |

### Probe bank
- *"Lúc đó chuyện gì xảy ra tiếp theo?"*
- *"Bạn đã làm gì?"*
- *"Vì sao bạn chọn cách đó?"*
- *"Phần nào khó nhất?"*
- *"Bạn đã thử cách nào khác chưa?"*
- *"Việc đó kéo theo hậu quả gì?"*
- *"Lần gần nhất trước đó là khi nào?"*

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
| :--- | :--- | :--- |
| Lời khen | Deflect | *"Cảm ơn bạn. Quay lại lần hôm đó, bạn mất bao lâu mới tìm ra mục đó?"* |
| Câu chung chung hoặc hứa hẹn tương lai | Anchor | *"Lần gần nhất chuyện đó xảy ra là khi nào? Hôm đó bạn đã làm gì?"* |
| Ý tưởng hoặc feature request | Dig | *"Có nó thì bạn làm được gì? Hiện giờ không có nó, bạn đang tự xử lý thế nào?"* |

## 4. Practice Reflection

### Nguyễn Thế Văn (2A202603474)
1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?

### Đinh Lê Thịnh (2A202603953)
1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?

### Lê Quân Bảo (2A202603888)
1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?

## 5. AI Support Log

| Ai dùng | AI giúp gì | Điểm sai hoặc hời hợt | Nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| [Tên thành viên] | Viết lại câu chữ Chặng 1 và Chặng 2 cho rõ hơn (tách câu dài, bỏ từ đệm). Nội dung giả thuyết và câu hỏi do nhóm viết | AI đổi nghĩa 2 chỗ: "estimate" thành "hạn chót dự đoán", và viết lại Parking Lot #4 | [Nhóm ghi đã giữ hay sửa lại] |
| [Tên thành viên] | Rà câu hỏi dẫn dắt trong guide, chỉ ra 2 câu chưa neo vào "lần gần nhất" | | [Nhóm ghi đã xử lý thế nào] |
| [Tên thành viên] | Dựng khung repo, khung Interview Record và Practice Reflection. AI không tạo interview data, quote hay reflection | | |
| | | | |
