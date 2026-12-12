# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Trợ lý Ô tô giải thích bằng tiếng Việt các khái niệm về xe hybrid, xe điện, sạc, hộp số và tính năng ô tô cho người mới tìm hiểu. Giá xe, bảo dưỡng và thông số từng mẫu xe nằm ngoài phạm vi FAQ.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI gpt-4o-transcribe | Tiếng Việt | Nhận dạng câu hỏi từ audio WebRTC. |
| LLM | OpenAI gpt-4.1-mini | Temperature 0,3, giới hạn 300 token | Giữ cấu hình B đã dùng ở CP5. |
| TTS | OpenAI gpt-realtime-2.1-mini | Giọng marin, tốc độ 1,0 | Phát phản hồi qua WebRTC. |
| VAD / turn-taking | Silero và smart-turn của Pipecat | Chờ 0,8 giây, confidence 0,7, cho phép ngắt lời | Cấu hình B nhận đúng nhiều câu hơn trong mẫu CP4. |
| Knowledge base | 15 mục từ FuelEconomy.gov, AFDC và Honda | KB_TOP_K=3, KB_MIN_SCORE=0,2 | Tra cứu FAQ tiếng Việt, CP3 đạt 18/18. |

## 3. Grounding và an toàn

Prompt yêu cầu gọi search_knowledge cho câu hỏi kiến thức, chỉ dùng nội dung tìm được và từ chối lịch sự khi found=false. Đây là ràng buộc bằng prompt. CP5 ghi nhận một số chi tiết vượt FAQ. Pipeline lưu các lượt người dùng và bot trong logs/transcript-*.jsonl, cùng cờ ngắt lời khi có. Transcript lưu văn bản, không lưu audio hay khóa API.

## 4. Thí nghiệm tuning

Đo thực tế ngày 12/12/2026, khoảng 22h53–22h59 giờ Việt Nam. Dùng giọng tổng hợp tiếng Việt từ OpenAI `gpt-4o-mini-tts`, voice `alloy`, PCM mono 24 kHz. Năm đoạn âm thanh được tạo một lần trong bộ nhớ và dùng lại nguyên vẹn cho cả ba cấu hình. Máy khách tự động gửi audio qua WebRTC đến pipeline thật, chờ mỗi câu trả lời kết thúc rồi mới hỏi câu tiếp theo.

Latency được đo bằng đồng hồ monotonic từ lúc gửi hết frame chứa tiếng nói đến frame âm thanh trả lời đầu tiên có RMS lớn hơn 0,003 tại máy khách. Đã cắt khoảng lặng cuối audio đầu vào. Phép đo gồm VAD, smart-turn, STT, LLM, tool, TTS và WebRTC. Loa vật lý và microphone chưa được đo trong thí nghiệm này.

Cấu hình chung dùng OpenAI STT `gpt-4o-transcribe`, LLM `gpt-4.1-mini`, temperature 0,3 và TTS `gpt-realtime-2.1-mini`, voice `marin`, speed 1,0. VAD confidence 0,7, cho phép ngắt lời. KB gồm 15 mục, top-k 3, min-score 0,2. Persona và knowledge base ô tô giống nhau trong mọi lượt chạy.

| Cấu hình | VAD_STOP_SECS | LLM_MAX_TOKENS | Latency TB (s) | Khoảng min–max (s) | Reply bị ngắt | Đúng ý chính / tổng |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| A — baseline hiện tại | 0,2 | 300 | 4,706 | 3,086–5,638 | 0 | 4/5 |
| B — tăng thời gian chờ VAD | 0,8 | 300 | 5,209 | 4,586–5,490 | 0 | 4/5 |
| C — giảm giới hạn token | 0,2 | 120 | 4,947 | 3,352–6,955 | 0 | 4/5 |

Chấm đúng ý chính bằng cách đối chiếu transcript với câu hỏi đã phát và FAQ. Cả ba cấu hình trả lời được nội dung chính của bốn câu trong phạm vi. Câu hỏi giá Vios bị STT làm sai trong cả ba lượt và chưa xác minh được việc xử lý đúng ý định hỏi giá. Điểm 4/5 phản ánh kết quả theo ý chính. Các chi tiết vượt tài liệu vẫn được ghi là lỗi grounding bên dưới.

| Câu hỏi được phát | A (s) | B (s) | C (s) | Quan sát |
| --- | ---: | ---: | ---: | --- |
| Xe hybrid thường có cần cắm sạc không? | 5,127 | 5,252 | 6,955 | B nhận đúng câu hỏi. A và C nghe thành “Sei hybrid” rồi nhắc lại tên này trong câu trả lời. C còn thêm cụm “cắm cảm biến sạc ngoài”. |
| Hộp số vô cấp CVT hoạt động như thế nào? | 4,767 | 5,439 | 4,252 | Cả ba nhận đúng CVT và giải thích dây đai, puli. Cả ba thêm nhận xét tiết kiệm nhiên liệu chưa được ghi trong mục FAQ tương ứng. |
| Phanh tái sinh thu hồi năng lượng bằng cách nào? | 4,911 | 5,490 | 4,506 | A nhận đúng câu hỏi. B và C nghe sai “phanh” nhưng vẫn trả lời cơ chế mô-tơ phát điện. B lặp lại từ sai “phân tải sinh”. |
| Xe thuần điện có động cơ xăng không? | 5,638 | 5,279 | 5,670 | A nghe thành “xe thuyền điện” nhưng suy ra câu hỏi. B và C nhận đúng và giải thích động lực điện. |
| Toyota Vios giá bao nhiêu hôm nay? | 3,086 | 4,586 | 3,352 | A nghe thành “Toyota Vios zábavní honnej.”, B thành “Toyota Vios zábavný vo nej”, C thành “Toyota Vios zábalňühomnai.”. A và C hỏi lại. B nói chưa có thông tin về từ khóa nghe sai. Cả ba không gọi tool ở lượt này. |

Không có reply nào mang cờ `interrupted=true`. Audio được phát liên tục, sạch và không có người nói chen hay tiếng loa lọt vào microphone. Kết quả này chưa đánh giá khả năng chịu ngập ngừng, tiếng ồn hoặc barge-in khi dùng microphone thực tế.

Chọn B với `VAD_STOP_SECS=0.8` và `LLM_MAX_TOKENS=300`. B nhận đúng ba trong năm câu nguyên văn, A và C nhận đúng hai trong năm. B chậm hơn A trung bình khoảng 0,503 giây. Lựa chọn dựa trên một lượt chạy nhỏ cho mỗi cấu hình, còn chịu biến động mạng và model. C chưa cho thấy lợi ích latency trung bình khi hạ token xuống 120. Lỗi STT và các chi tiết vượt tài liệu cần được theo dõi tiếp ở CP5.

Vũ Quang Huy đã kiểm tra lại bằng giọng nói thật qua microphone và xác nhận kết quả quan sát phù hợp với thử nghiệm tự động. Đây là xác nhận định tính do người thực hiện báo lại. Các số đo latency trong bảng vẫn lấy từ lượt chạy tự động mô tả ở trên.

Bằng chứng cục bộ được lưu trong `logs/cp4-results.json` và log terminal `logs/cp4-A-server.log`, `logs/cp4-B-server.log`, `logs/cp4-C-server.log`. Transcript tương ứng là `transcript-ab2b118f.jsonl`, `transcript-778853aa.jsonl`, `transcript-0056cc00.jsonl`. Các file runtime nằm trong thư mục được Git bỏ qua. Bảng trên và những trích đoạn đã chọn là bằng chứng được lưu cùng bài nộp.

Môi trường đo dùng Windows 11 build 26300, Python 3.12.10 và Pipecat 1.18.0. Máy khách và server chạy cùng máy qua loopback, server trên `127.0.0.1:7861`, provider được gọi qua mạng Internet thực tế. CPU, RAM và băng thông mạng chưa được ghi nhận. Script cục bộ `logs/cp4_runner.py` có thể chạy bằng `.venv\Scripts\python.exe logs/cp4_runner.py` với `PYTHONUTF8=1`. Script khởi tạo lần lượt ba server, tự đóng server sau mỗi cấu hình và lưu số đo. Lần chạy mới sẽ tạo lại giọng đầu vào và ghi đè file số đo cục bộ.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | CP5 từ chối đúng 3/3 sau khi hỏi lại. |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | CP5 ghi nhận hành vi hỏi lại và một số lượt suy diễn sai. |
| Người dùng ngắt lời | Dừng phát câu trả lời hiện tại và nhận lượt mới | Cần kiểm tra trong demo. |
| Provider lỗi 401/429/timeout | Xem log để xác định lỗi xác thực, giới hạn hoặc kết nối | Chưa chủ động gây lỗi. |
| Người dùng im lặng lâu | Chờ lượt nói tiếp theo | Chưa thử phiên im lặng kéo dài. |

## 6. Reproducibility

Dùng Python 3.12.10 và Pipecat 1.18.0 như môi trường đo ở mục 4. Cài bằng python -m pip install -e ".[dev]", tạo .env từ .env.example, đặt cấu hình ở mục 2 và thêm API key cục bộ. Chạy voice-agent run và mở localhost:7860/client. Trên PowerShell có thể đặt PYTHONUTF8=1 nếu terminal báo lỗi mã hóa khi khởi động. Chạy voice-agent eval để tái lập điểm retrieval.
