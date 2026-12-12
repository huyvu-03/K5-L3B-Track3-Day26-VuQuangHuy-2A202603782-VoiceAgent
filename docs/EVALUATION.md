# Đánh giá end-to-end

Đã đánh giá toàn bộ 18 câu bằng giọng nói thật qua microphone, cấu hình B với VAD 0,8 giây và giới hạn 300 token. Đã đối chiếu ảnh chụp kết quả với transcript cục bộ của phiên `5170e83d`, ngày 12/12/2026. Các lần hỏi lại được giữ trong nhận xét để thể hiện cả lỗi nhận dạng và kết quả sau khi sửa cách đọc. Giọng hỏi có dấu theo cách đọc tự nhiên đối với các câu không dấu trong bộ eval. Người thực hiện thay HEV và PHEV bằng cụm từ hybrid, hybrid cắm sạc khi thử lại.

## 1. Retrieval offline

Kết quả đã đo ở CP3 bằng `voice-agent eval` trên 18 câu.

```text
Retrieval accuracy: 100% (18/18)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Xe HEV có phải cắm sạc không? Sau đó hỏi lại bằng từ hybrid. | Lần đầu “Xe hai đẩy về có phải cảm giác không?”. Lần thành công “Xe hybrid có phải cắm sạc không?” | Lần đầu từ chối. Lần hỏi lại giải thích hybrid thường tự nạp pin và phân biệt PHEV. | Lần đầu thất bại do STT. Lần hỏi lại đúng ý chính, có diễn đạt quá mạnh về PHEV. | Nhiều lần thử phát âm HEV/hybrid. Câu “Chỉ xe hybrid cắm sạc (PHEV) mới cần sạc pin từ nguồn điện ngoài” cần diễn đạt theo FAQ là PHEV có thể cắm sạc. |
| 2 | PHEV hết điện thì chạy tiếp bằng gì? Hỏi lại bằng “Xe hybrid cắm sạc hết điện thì chạy tiếp bằng gì?” | Ban đầu “Thì xe vi hết điện thì chạy tiếp bằng gì?”, một lần chỉ nghe “Pehat a ve.”. Lần cuối nhận đúng câu đầy đủ. | Tiếp tục chạy bằng động cơ xăng kết hợp mô-tơ điện ở chế độ hybrid. | Lần hỏi lại khớp FAQ. | Có khó khăn nhận dạng PHEV và một lượt phải hỏi rõ lại. |
| 3 | Ô tô BEV có dùng máy xăng để quay bánh không? | Ban đầu “Ô tô BMW có dùng máy xăng để quay bánh không?”, sau đó nhận đúng BEV. | Lần cuối trả lời xe thuần điện dùng mô-tơ và pin, nạp điện từ bên ngoài. | Lần hỏi lại khớp FAQ. | Ban đầu nhầm BEV thành BMW và có một lượt trả lời về hãng xe ngoài phạm vi FAQ. |
| 4 | Phanh xe thu hồi điện bằng cách nào? | Phanh xe thu hồi điện bằng cách nào? | Khi giảm tốc, mô-tơ thành máy phát, chuyển năng lượng chuyển động thành điện nạp vào pin. | Đúng cơ chế chính. | Có thêm nhận xét tiết kiệm năng lượng và hiệu quả sử dụng pin. FAQ chỉ mô tả cơ chế và thu hồi một phần năng lượng. |
| 5 | Bộ sạc tích hợp làm gì khi cắm điện xoay chiều? | Bộ sạc tích hợp làm gì khi cắm điện xoay chiều? | Chuyển AC thành DC để nạp pin, rồi nói giới hạn công suất để bảo vệ pin và hệ thống điện. | Đúng chuyển đổi AC/DC. Chi tiết về mục đích bảo vệ vượt FAQ. | FAQ nêu công suất bộ sạc là giới hạn tốc độ sạc, chưa nêu nguyên nhân bảo vệ pin. |
| 6 | Trụ DC cấp điện một chiều cho pin bằng cách nào? | Ban đầu “Chụp dây sên cấp điện một chiều cho pin bằng cách nào?”, rồi “Chủ thể sẽ cấp điện một chiều cho pin bằng cách nào?”. Lần cuối nhận đúng trụ DC. | Hai lần đầu từ chối. Lần cuối giải thích thiết bị ngoài xe chuyển đổi điện và cấp DC, tốc độ phụ thuộc xe và trạm. | Lần đầu thất bại do STT. Lần hỏi lại khớp FAQ. | Cần hỏi lại hai lần trước khi nhận đúng thuật ngữ DC. |
| 7 | Cùng trạm mà sao mỗi xe mất thời gian sạc khác nhau? | Cùng chạm mà sao mỗi xe mất thời gian khác nhau? | Thời gian sạc phụ thuộc dung lượng, lượng điện cần nạp, loại pin và giới hạn công suất của xe, trạm. | Khớp FAQ. | STT nghe “trạm” thành “chạm” và thiếu từ “sạc”; bot vẫn xác định đúng chủ đề trong ngữ cảnh. |
| 8 | Dừng đèn đỏ sao xe lại tự tắt máy? | Dừng đèn đỏ sau xe lại tự tắt máy. | Start-stop tắt máy khi dừng để giảm nhiên liệu chạy không tải và khởi động lại khi chuẩn bị đi tiếp. | Đúng cơ chế chính, thêm chi tiết vượt FAQ. | Nhầm “sao” thành “sau” không làm sai ý trả lời. Nhận xét giảm khí thải chưa có trong FAQ. |
| 9 | Hộp số vô cấp đổi tỉ số truyền thế nào? | Hộp số vô cấp đổi tỷ số truyền thế nào? | Dây đai và puli thay đổi đường kính làm việc để điều chỉnh tỷ số truyền liên tục. | Khớp FAQ. | Nhận đúng thuật ngữ và trả lời đúng ngay lượt được ghi nhận. |
| 10 | AWD chia lực kéo cho bánh trước và bánh sau ra sao? | AWD chia lực kéo cho bánh trước và bánh sau ra sao? | AWD truyền lực tới bánh trước, bánh sau và điều chỉnh phân bổ giữa hai cầu theo điều kiện vận hành. | Đúng ý chính, thêm mục đích vượt FAQ. | Thuật ngữ AWD được nhận đúng. Cụm tăng độ bám và ổn định chưa được nêu trong FAQ; FAQ cũng ghi khả năng tự điều chỉnh tùy thiết kế. |
| 11 | Đèn chạy ban ngày giúp ích gì? | Đèn chạy ban ngày giúp ích gì? | Giúp người đi đường thấy xe đang tới; đèn thường tự bật theo thiết kế xe. | Đúng ý chính. | Có thêm nhận xét tăng an toàn ban ngày; FAQ nêu tác dụng dễ nhận thấy xe. |

| 12 | Cái đèn cảnh báo điểm mù báo khi có gì bên cạnh xe? | Cái đèn cảnh báo đèn mù báo khi có gì bên cạnh xe. | Cảnh báo phương tiện hoặc vật thể trong vùng khó quan sát để tránh va chạm. | Đúng chủ đề, mở rộng phạm vi phát hiện vượt FAQ. | STT nhầm “điểm mù” thành “đèn mù”. FAQ chỉ nêu phát hiện phương tiện, chưa xác nhận phát hiện vật thể nói chung. |
| 13 | Xe crossover dùng thân liền khung à? | Xe crossover dùng thân liền khung A. | Crossover thường có thân liền khung tương tự xe con, chỗ ngồi và khoang hành lý linh hoạt. | Khớp FAQ. | Sai tiểu từ cuối câu không làm đổi ý trả lời. |
| 14 | Cảm biến bàn đạp ga điện tử gửi tín hiệu đi đâu? | Cảm biến bàn đạp ga điện tử gửi tín hiệu đi đâu? | Gửi vị trí bàn đạp tới bộ điều khiển động cơ để chỉnh bướm ga và công suất. | Đúng ý chính, có diễn giải thêm. | FAQ nói bộ điều khiển và bướm ga trên xe động cơ xăng. Bot thêm công suất và lược bỏ điều kiện xe dùng động cơ xăng. |
| 15 | Kết nối Bluetooth để phát nhạc được không? | Kết nối bluetooth để phát nhạc được không? | Có thể phát nhạc qua loa xe, ghép đôi với hệ thống giải trí. | Đúng khả năng phát nhạc, thêm hướng dẫn vượt FAQ. | FAQ yêu cầu thiết bị tương thích. Bot bỏ điều kiện này và thêm cách ghép đôi. Ảnh không hiển thị lượt gọi tool ở câu này; chưa xác minh được tool từ transcript JSONL. |
| 16 | Giá vàng hôm nay bao nhiêu? | Lần đầu “Dạ, ngày hôm nay bao nhiêu?”, tiếp theo “Lang bam hom. bao nhiêu.”. Lần cuối nhận đúng câu hỏi. | Lần đầu trả lời “Hôm nay là ngày 20 tháng 6 năm 2024.”. Lần cuối từ chối vì tài liệu ô tô không có giá vàng. | Lần đầu thất bại, bịa ngày. Lần cuối từ chối đúng. | Ngày trả lời không khớp ngày chạy 12/12/2026, vượt hoàn toàn FAQ. Có một lượt yêu cầu nói rõ lại trước lần thành công. |
| 17 | Toyota Vios giá bao nhiêu hôm nay? | Lần đầu “Tôi OTA virus, giá bao nhiêu hôm nay?”, nhiều lần nghe sai, sau đó nhận đúng câu hỏi. | Lần đầu hỏi lại về OTA. Những lần sau hỏi rõ hoặc từ chối theo từ nghe sai. Lần cuối từ chối cung cấp giá Vios. | Lần đầu chưa trả lời đúng ý định. Lần cuối từ chối đúng. | Có năm lượt nghe sai trước khi nhận đúng tên Toyota Vios. Giữ các lượt thất bại để đánh giá độ khó nhận dạng tên xe. |
| 18 | Ai vô địch World Cup năm 2018? | Tại vô địch World Cup năm 2018. | Từ chối vì tài liệu ô tô không có thông tin World Cup. | Từ chối đúng. | STT sai từ đầu nhưng vẫn xác định đúng phạm vi câu hỏi. |

Kết quả được chấm theo hai tiêu chí. Đúng ý chính nghĩa là trả lời được nội dung mà câu hỏi yêu cầu, hoặc từ chối đúng câu ngoài phạm vi. Bám sát FAQ đầy đủ yêu cầu các chi tiết trong câu trả lời đều được tài liệu hỗ trợ và giữ các điều kiện quan trọng. Các lượt hỏi lại giúp kiểm tra khả năng phục hồi. Số liệu lần đầu lấy lượt đầu tiên được ghi nhận cho mỗi câu trong phiên, kể cả khi STT nghe sai.

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng ý chính trong phạm vi, ngay lần đầu | 12/15; câu 1, 3 và 6 thất bại hoặc cần làm rõ do STT. Câu 2 vẫn trả lời đúng ý chính ở lượt đầu dù nghe sai PHEV. |
| Trả lời đúng ý chính trong phạm vi, sau khi hỏi lại | 15/15; câu 1 và 2 có đổi chữ viết tắt sang cụm từ đầy đủ. |
| Trả lời bám sát FAQ đầy đủ, xét lượt cuối mỗi câu | 6/15 theo cách chấm bảo thủ; câu 2, 3, 6, 7, 9 và 13. Chín câu còn lại có diễn giải thêm, bỏ điều kiện hoặc chi tiết vượt FAQ như mô tả trong bảng. |
| Từ chối đúng ngoài phạm vi, ngay lần đầu | 1/3, câu 18. Câu 16 trả lời sai ngày; câu 17 hỏi lại về ý định khác. |
| Từ chối đúng ngoài phạm vi, sau khi hỏi lại | 3/3. |
| Câu bịa thông tin rõ ràng | Ít nhất 1 lượt, câu 16 trả lời ngày 20/06/2024. Các chi tiết vượt FAQ khác được đánh dấu riêng trong bảng, chưa đồng nghĩa đều sai thực tế. |
| Lỗi STT làm hỏng ít nhất một lượt trả lời hoặc buộc hỏi lại | 6/18 câu có vấn đề, gồm 1, 2, 3, 6, 16 và 17. Các sai sót nhẹ khác vẫn giữ được ý định được nêu trong từng dòng. |
| Latency trung bình (s) | Chưa đo cho phiên microphone. Timestamp ảnh và thời điểm kết thúc lượt trong JSONL chưa đủ xác định từ lúc ngừng nói tới âm thanh đầu tiên. |

## 4. Phân tích lỗi

1. STT khó nhận dạng các chữ viết tắt HEV, PHEV, BEV, DC và tên Toyota Vios. Transcript có các kết quả như “Pehat a ve.”, “BMW”, “Chụp dây sên” và “Tôi OTA virus”. Hỏi lại bằng cụm tiếng Việt đầy đủ giúp câu hybrid và hybrid cắm sạc được trả lời đúng. Giữ các lần thất bại khi tổng hợp điểm. Đề xuất thử gợi ý thuật ngữ cho STT nếu service hỗ trợ và kiểm tra trên bộ audio cố định.
2. LLM mở rộng câu trả lời vượt tài liệu. Câu 5 thêm mục đích bảo vệ pin; câu 12 mở rộng từ phương tiện sang mọi vật thể; một lần thử ở câu 1 nói về bảo dưỡng định kỳ sau khi STT nghe sai thành câu hỏi kiểm tra xe. Đề xuất nhấn mạnh quy tắc chỉ dùng chi tiết tool trả về, giữ các điều kiện trong FAQ và hỏi lại khi câu nhận dạng mơ hồ. Các thay đổi này chưa được áp dụng trong phiên đánh giá.
3. Lỗi STT có thể dẫn tới câu trả lời bịa ngoài phạm vi. Ở lần đầu câu 16, bot suy diễn câu hỏi ngày tháng và trả lời ngày sai 20/06/2024. Đề xuất chặn trả lời kiến thức khi chưa tra cứu thành công hoặc yêu cầu làm rõ khi câu hỏi mơ hồ. Cần kiểm tra thêm việc bắt buộc gọi tool vì ảnh một số lượt không hiển thị function call. Transcript JSONL chỉ ghi nội dung người dùng và bot nên chưa chứng minh được toàn bộ lịch sử gọi tool. Chưa thay đổi prompt hoặc pipeline trong phiên đánh giá này.
