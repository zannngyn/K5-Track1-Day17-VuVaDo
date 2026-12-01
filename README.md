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
| Recruitment check và story opener | Một số buổi gộp câu sàng lọc với câu mở chuyện thành một câu dài | Tách riêng: hỏi sàng lọc trước, user trả lời "có" rồi mới hỏi story opener | P1 (Văn): câu gộp khiến P1 kể chuyện lưu bài để đọc sau, không phải việc cần làm, và mình không kéo lại được |
| Probe sau story opener | Không có | Thêm "Hôm đó là ngày nào?" | Cả P1, P2, P3 đều không neo được câu chuyện vào một ngày cụ thể |
| Câu kéo lại khi user lệch chủ đề | Không có | Thêm "Còn lần gần nhất bạn ghi vội một việc mình phải làm thì sao?" | P1 kể lưu bài để đọc, P2 kể ghi chú bài học: đều là ghi chú kiến thức, không phải việc cần làm có hạn |
| Big 3 câu 1 | "…Có lúc nào bạn chép lại, ghim lên hay dùng mẹo riêng không?" | Bỏ vế này, chỉ hỏi mở "bạn đã làm những gì để tìm lại và theo dõi nó?" | Liệt kê sẵn đáp án là dẫn dắt. P1 (00:47, 01:27) và P3 (02:00) đều bị gợi ý sẵn cách làm |
| Big 3 câu 2 | "Nếu chưa thì nhờ đâu bạn không bị sót?" | "Nếu chưa, lần gần nhất bạn có một việc quan trọng phải nhớ là việc gì? Bạn đã làm gì để không quên?" | P2 (00:55) trả lời chung "cái gì quan trọng thì mình cũng sắp xếp hết rồi", không có ví dụ cụ thể |
| Probe khi user kể việc bị quên | Không có | Thêm "Việc đó bạn có ghi lại không? Ai giao cho bạn?" | P3 (03:14) kể quên việc nhóm trưởng giao nhưng không rõ việc đó có nằm trong ghi chú. Cần kiểm tra thêm actor "người nhận việc từ người khác" |
| Probe khi user nói ghi chú bị trôi, bị lẫn | Không có | Thêm "Lần gần nhất bạn lướt mà không tìm thấy là khi nào? Lúc đó bạn làm gì?" | P1 (02:45) nhắc tin nhắn "trôi dần" nhưng không được đào tiếp |
| Big 3 câu 3 | "…Có loại ghi chú nào bạn lưu xong rồi gần như không mở lại không?" | "…Lúc đó bạn tìm mất bao lâu? Ghi chú gần nhất bạn đã ghi mà chưa mở lại là gì?" | Vế cũ hỏi thói quen chung. P2 (01:49 đến 02:07) không đưa ra được ví dụ cụ thể |
| Lưu ý cho interviewer | Không có | Không hỏi ý kiến ("có bất tiện không?"), không đưa sẵn lựa chọn ("lâu lâu hay thỉnh thoảng?"), hỏi một câu một lần. Sau khi bấm ghi, hỏi lại câu đồng ý ghi âm một lần | P3 (02:31, 04:30, 04:43) và P2 (00:24, 01:14) có câu hỏi ý kiến hoặc đưa sẵn lựa chọn. Bản ghi của P2 và P3 không lưu câu đồng ý |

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

Nếu trả lời "Không": báo giảng viên để đổi cặp. Hỏi riêng câu này, không gộp với story opener.

### Lời mở đầu
> *"Chào [Tên], mình đang tìm hiểu cách mọi người lưu và nhớ các việc cần làm trong ngày. Buổi nói chuyện khoảng 15 phút, không phải để kiểm tra hay giới thiệu sản phẩm gì, và không có câu trả lời đúng sai. Mình chỉ muốn nghe vài chuyện thật gần đây của bạn. Bạn cho mình ghi âm để ghi chép cho chính xác nhé?"*

Chỉ bấm ghi sau khi họ đồng ý. Bấm xong, hỏi lại một lần để bản ghi có câu đồng ý.

### Story opener
> *"Bạn kể mình nghe lần gần nhất bạn ghi vội một việc cần làm (bằng chữ, ảnh chụp hay ghi âm) rồi sau đó phải tìm lại nó nhé. Lúc đó bạn đang làm gì, và chuyện diễn ra thế nào?"*

Probe ngay sau đó: *"Hôm đó là ngày nào?"*

Nếu user kể ghi chú kiến thức (bài để đọc, ý bài học) thay vì việc cần làm: *"Còn lần gần nhất bạn ghi vội một việc mình phải làm thì sao?"*

### Big 3 Questions

| # | Câu hỏi |
| :-: | :--- |
| 1 | *"Từ lúc lưu thông tin đó đến lúc làm xong (hoặc nhớ ra để làm), bạn đã làm những gì để tìm lại và theo dõi nó?"* |
| 2 | *"Mấy tuần gần đây, có lần nào bạn sót hoặc làm trễ một việc vì đã lưu vội như vậy không? Nếu có thì hậu quả lúc đó thế nào?"* Nếu chưa: *"Lần gần nhất bạn có một việc quan trọng phải nhớ là việc gì? Bạn đã làm gì để không quên?"* |
| 3 | *"Lần gần nhất bạn tự mở lại những thứ đã ghi vội trong ngày là lúc nào, và vì sao lúc đó bạn mở? Lúc đó bạn tìm mất bao lâu? Ghi chú gần nhất bạn đã ghi mà chưa mở lại là gì?"* |

### Probe bank
- *"Lúc đó chuyện gì xảy ra tiếp theo?"*
- *"Bạn đã làm gì?"*
- *"Vì sao bạn chọn cách đó?"*
- *"Phần nào khó nhất?"*
- *"Bạn đã thử cách nào khác chưa?"*
- *"Việc đó kéo theo hậu quả gì?"*
- *"Lần gần nhất trước đó là khi nào?"*
- *"Việc đó bạn có ghi lại không? Ai giao cho bạn?"* (khi user kể một việc bị quên)
- *"Lần gần nhất bạn lướt mà không tìm thấy là khi nào? Lúc đó bạn làm gì?"* (khi user nói ghi chú bị trôi, bị lẫn)

Lưu ý: không hỏi ý kiến ("có bất tiện không?"), không đưa sẵn lựa chọn trả lời, hỏi một câu một lần.

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
| :--- | :--- | :--- |
| Lời khen | Deflect | *"Cảm ơn bạn. Quay lại lần hôm đó, bạn mất bao lâu mới tìm ra mục đó?"* |
| Câu chung chung hoặc hứa hẹn tương lai | Anchor | *"Lần gần nhất chuyện đó xảy ra là khi nào? Hôm đó bạn đã làm gì?"* |
| Ý tưởng hoặc feature request | Dig | *"Có nó thì bạn làm được gì? Hiện giờ không có nó, bạn đang tự xử lý thế nào?"* |

## 4. Practice Reflection

### Nguyễn Thế Văn (2A202603474)

Interview Record: [interview/2A202603474-notes.md](interview/2A202603474-notes.md)

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
   Câu "lần gần nhất mà bạn mở lại những thứ đấy là lúc nào và lúc đấy lý do tại sao" (02:54). P1 kể được lúc mở lại và lý do: rảnh, chợt nhớ còn mấy bài đã gửi mà chưa đọc. Câu "tại sao bạn lại chọn cái cách ghi đấy" (00:47) cũng giúp P1 nói rõ lý do chọn tự share cho mình: share trong cùng app thì xong luôn, không phải copy link sang app khác.

2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
   Mình đã tự nói ra thay cho P1 ba lần: phương án "copy link dán vào note" (00:47), cách tìm lại "mở messenger xong rồi tìm cái tin nhắn" (01:07), và "đặt một cái reminder" (01:27). Ở 01:07, P1 chỉ đáp "Đúng rồi", nên đó là lời của mình chứ không phải hành vi P1 tự kể. Mình cũng gộp câu sàng lọc với câu mở chuyện. Khi P1 kể chuyện lưu bài để đọc sau, không phải việc cần làm, mình không kéo lại về một lần lưu việc cần làm. Mình không hỏi ngày giờ cụ thể, hỏi tần suất chung chung ở 01:46, bỏ lỡ tín hiệu "trôi dần" ở 02:45, hỏi giả định ở 03:14 và quên xin liên lạc cho Ngày 19. Lần sau mình sẽ hỏi mở, để user tự kể từng bước, và neo vào một lần có ngày cụ thể.

3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?
   - Tách câu sàng lọc khỏi story opener. Thêm một câu kéo lại khi user kể chuyện không phải việc cần làm: "Còn lần gần nhất bạn ghi vội một việc mình phải làm thì sao?"
   - Thêm probe hỏi thời điểm ngay sau story opener: "Hôm đó là ngày nào?"
   - Thêm probe khi user nhắc tới việc ghi chú bị trôi hay bị lẫn: "Lần gần nhất bạn lướt mà không tìm thấy là khi nào? Lúc đó bạn làm gì?"

### Đinh Lê Thịnh (2A202603953)

Interview Record: [interview/2A202603953-notes.md](interview/2A202603953-notes.md)

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
   Câu "cái lần gần nhất mà bạn tự mở lại những thứ mà bạn ghi vội là lúc nào?" (01:33) giúp P2 nhắc đến việc mở lại bài học hôm trước. Đây là chỗ gần với tình huống cụ thể nhất, nhưng mình chưa hỏi tiếp đó là bài nào, đã ghi ở đâu, vì sao mở lại và mất bao lâu để tìm. Qua buổi này mình cũng nhận ra: có ghi chú rồi quên chưa đủ để kết luận người dùng gặp vấn đề sót việc. P2 nói "cái gì quan trọng thì mình cũng sắp xếp hết rồi" (00:55), còn phần quên được kể là vài ý trong bài học. Điều này nghiêng về B nhưng chưa đủ để xác nhận B hay bác bỏ A.

2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
   Mình chưa sàng lọc đúng người: đáng lẽ phải xác nhận P2 đã thực sự ghi vội một việc cần làm rồi phải tìm lại trong 7 ngày gần đây. Mình đã đưa sẵn hai hướng trả lời trong câu "bạn có hay tìm lại nó hay là thường sẽ quên luôn" (00:24). Câu hỏi về tác động "nguy hiểm" (01:14) có nguy cơ khiến người dùng tìm một hậu quả lớn hơn thực tế. Tín hiệu mình bỏ lỡ là việc P2 để thông tin quan trọng ở "một chỗ đặc biệt" (00:41): đáng lẽ cần hỏi một ví dụ gần nhất để hiểu cách họ đang tự giải quyết. Khi P2 không nhớ ghi chú đã bỏ quên, mình lại tự giải thích thay P2 (02:24) thay vì chuyển sang hỏi một ghi chú gần đây còn nhớ được. Bản ghi cũng không lưu đoạn mở đầu và câu đồng ý ghi âm.

3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?
   - Big 3 câu 2: thay vế "nếu chưa thì nhờ đâu bạn không bị sót" bằng "lần gần nhất bạn có một việc quan trọng phải nhớ là việc gì? Bạn đã làm gì để không quên?", vì P2 trả lời chung "sắp xếp hết rồi" mà không có ví dụ.
   - Big 3 câu 3: bỏ vế hỏi thói quen chung "có loại ghi chú nào gần như không mở lại", thay bằng hỏi ghi chú gần nhất chưa mở lại, vì P2 không đưa ra được ví dụ.
   - Thêm câu kéo lại khi user kể ghi chú kiến thức thay vì việc cần làm, vì P2 chủ yếu kể về ghi chú bài học.

### Lê Quân Bảo (2A202603888)

Interview Record: [interview/2A202603888-notes.md](interview/2A202603888-notes.md)

1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?
   Story opener "kể cho mình nghe lần gần nhất mà bạn ghi một việc mình cần làm" (00:41) giúp P3 kể ngay một lần cụ thể: note lại góp ý của mentor về một feature trong dự án, ghi vào Notepad trên máy tính (00:51, 01:43). Câu "mấy tuần gần đây có lần nào bạn sót hoặc trễ một việc mà bạn đã lưu không" (02:53) mở ra sự cố rõ nhất của buổi: P3 quên việc cải thiện UI mà nhóm trưởng giao, "phải vài ngày sau nhóm trưởng nhắc" mới nhớ ra và bị mắng (03:14 đến 03:31). Câu vét cuối buổi (04:48) cũng hiệu quả, vì P3 tự nói thêm điều mình chưa hỏi.

2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?
   Mình dẫn dắt khá nhiều. Ở 02:00, mình hỏi dồn ba câu có/không một lúc thay vì một câu mở "rồi sau đó bạn làm gì?". Ở 02:16, mình nói "tình trạng này mình cũng gặp", dễ khiến P3 nói theo. Ở 02:31 và 04:43, mình hỏi ý kiến "bạn có thấy bất tiện không?", nên câu trả lời "có" không phải evidence. Ở 03:41, mình gợi sẵn "bạn phải làm gấp để sửa lại đúng không?", và P3 chỉ đáp "đúng rồi". Ở 04:30, mình hỏi tần suất chung chung và đưa sẵn ba lựa chọn. Mình cũng bỏ lỡ hai tín hiệu: không hỏi "hôm đó là ngày nào" để neo câu chuyện, và không hỏi việc UI có nằm trong ghi chú hay không, mà đây là chỗ nối giữa sự cố và giả thuyết. Khi P3 đề xuất muốn có checklist tự nhắc (05:00), mình không dùng phản xạ Dig. Ngoài ra, mình xin ghi âm trước khi bấm máy nên bản ghi không lưu câu đồng ý. Lần sau mình sẽ hỏi lại một lần ngay sau khi bấm ghi.

3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?
   - Big 3 câu 1: bỏ vế "có lúc nào bạn chép lại, ghim lên hay dùng mẹo riêng không?", vì liệt kê sẵn đáp án là dẫn dắt. Cả mình và Văn đều bị cuốn vào việc gợi ý cách làm cho user.
   - Thêm probe ngay sau story opener: "Hôm đó là ngày nào?", vì cả ba buổi phỏng vấn đều không neo được câu chuyện vào một ngày cụ thể.
   - Thêm probe khi user kể việc bị quên: "Việc đó bạn có ghi lại không? Ai giao cho bạn?". Sự cố của P3 là việc do nhóm trưởng giao, nên nhóm cần kiểm tra thêm actor "người nhận việc từ người khác".

## 5. AI Support Log

| Ai dùng | AI giúp gì | Điểm sai hoặc hời hợt | Nhóm đã tự sửa thế nào |
| :--- | :--- | :--- | :--- |
| Cả team | Viết lại câu chữ Chặng 1 và Chặng 2 cho rõ hơn (tách câu dài, bỏ từ đệm). Nội dung giả thuyết và câu hỏi do nhóm viết | AI đổi nghĩa 2 chỗ: "estimate" thành "hạn chót dự đoán", và viết lại Parking Lot #4 | [Nhóm ghi đã giữ hay sửa lại 2 chỗ này] |
| Cả team | Rà câu hỏi dẫn dắt trong guide, chỉ ra 2 câu chưa neo vào "lần gần nhất" | | Nhóm chờ phỏng vấn xong mới sửa. Cả 2 câu (Big 3 câu 2 và câu 3) đã được sửa trong guide phiên bản cuối, dựa trên buổi phỏng vấn P2 |
| Cả team | Dựng khung repo, khung Interview Record và Practice Reflection. AI không tạo interview data hay quote | | |
| Đinh Lê Thịnh | Nhờ AI tổng hợp note và soạn bản nháp reflection cá nhân từ transcript đã cung cấp | Nhãn diễn giả trong transcript không chuẩn; một số câu không rõ nghĩa, thiếu mốc thời gian chi tiết | Đã kiểm tra file và phân vai theo mạch hỏi–đáp. Reflection bám lời kể đã ghi, tách nhận định khỏi bằng chứng; các chỗ chưa rõ được giữ là giới hạn, không bổ sung sự kiện hay kết luận đã xác nhận giả thuyết |
| Nguyễn Thế Văn | Trích lời P1 từ transcript vào Interview Record kèm mốc thời gian, nháp cột diễn giải, liệt kê các chỗ hỏi dẫn dắt. | | Văn nghe lại bản ghi, sửa thông tin consent, tiêu chí tuyển, thời lượng và ghi chú Chặng 4. |
| Lê Quân Bảo | Chép lời tự động bản ghi phỏng vấn P3 và gợi ý sắp xếp trích dẫn vào Interview Record, chỉ ra các chỗ hỏi dẫn dắt | Bản chép lời sai một số chữ ("nốt" thành "note", "shop" thành "sót"). AI không tạo quote hay reflection | Bảo nghe lại bản ghi để đối chiếu trích dẫn và mốc thời gian |
| | | | |
