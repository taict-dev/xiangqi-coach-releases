# Chính sách quyền riêng tư của Xiangqi Coach

> updated 2026-12-22 · v1.0.0

Xiangqi Coach giúp bạn xem lại ván cờ và luyện những nước từng đi sai. Tiện ích không thu thập số liệu sử dụng hay chẩn đoán từ xa (telemetry), không dùng dịch vụ phân tích hành vi (analytics) và không có máy chủ riêng của nhà phát triển. Chúng tôi không bán dữ liệu hoặc dùng dữ liệu để quảng cáo.

## Dữ liệu lưu trong Chrome

- Trên Ziga, Xiangqi.com, PlayOK, CoTuong.com và PyChess, tiện ích đọc thông tin bàn cờ, nước đi và trạng thái ván để ghi biên bản và xác định khi nào cần khóa gợi ý trên các thẻ.
- Lịch sử ván đấu, kết quả phân tích và bài tập từ nước đi sai (Blunder) được lưu trong IndexedDB của tiện ích trên máy bạn. Biên bản có thể chứa cả địa chỉ trang web (URL) của ván đấu.
- Bảng bên lưu khóa API Gemini hoặc OpenAI của bạn (BYOK) cùng tên nhà cung cấp và địa chỉ máy chủ bạn chọn trong mục riêng `llmApiKey` của `chrome.storage.local`. Chế độ `TRUSTED_CONTEXTS` chỉ cho phép các thành phần tin cậy của tiện ích truy cập. Trang web và mã chạy trên trang không đọc được khóa.
- Tiện ích không đồng bộ khóa qua Chrome và không đưa khóa vào thông điệp cập nhật cài đặt (`PATCH_SETTINGS`, `SETTINGS_UPDATED`), bản sao lưu JSON hay biên bản PGN-CCF.

## Khi nào tiện ích gửi dữ liệu và gửi cho ai?

### Kiểm tra kết nối và dùng AI Coach

Tiện ích gửi khóa API của bạn qua HTTPS để xác thực với Google Gemini (`generativelanguage.googleapis.com`), OpenAI (`api.openai.com`) hoặc máy chủ trung gian (proxy) do bạn chọn trong hai trường hợp sau.

- Khi bạn bấm **Kiểm tra kết nối** trong **Cài đặt**, tiện ích gửi khóa kèm một yêu cầu thử ngắn, không kèm dữ liệu ván cờ.
- Khi bạn dùng **AI Coach**, tiện ích gửi khóa kèm nội dung yêu cầu. Tùy tính năng, nội dung có thể gồm câu hỏi bạn nhập, thế cờ dạng FEN, lịch sử nước đi, tóm tắt ván đấu, tóm tắt lối chơi của bạn và điểm Elo của đối thủ.

Nhà cung cấp có thể lưu yêu cầu theo chính sách của họ. **Chủ proxy có thể đọc và lưu cả khóa API lẫn nội dung yêu cầu.** Chỉ dùng địa chỉ bạn tin cậy.

### Phân tích bằng Pikafish

Pikafish WASM chạy trên máy bạn trong tài liệu ẩn của Chrome. Chỉ khi bạn bật **Local Pikafish UCI WebSocket**, tiện ích mới gửi thế cờ dạng FEN đến địa chỉ WebSocket UCI đã cấu hình để phân tích. Địa chỉ này có thể trỏ đến máy bạn (mặc định là `ws://127.0.0.1:8765`) hoặc máy chủ khác do bạn chọn.

### Tải trọng số NNUE

Mặc định, tiện ích tải tệp trọng số NNUE cho Pikafish từ GitHub Releases của `Maicarons/pikafish-js` qua các máy chủ phân phối của GitHub. Chrome lưu bộ trọng số mặc định trong Cache Storage để dùng lại. Bạn có thể chọn một địa chỉ HTTPS khác. Máy chủ tải tệp nhận địa chỉ IP và đường dẫn tệp được yêu cầu. Tiện ích không gửi ván cờ hay khóa API khi tải tệp.

## Kiểm soát và xóa dữ liệu

Bạn có thể dùng Pikafish mà không nhập khóa hay gửi yêu cầu AI. Để ngừng sử dụng một khóa, hãy xóa khóa đã lưu trong cài đặt và thu hồi khóa tại nhà cung cấp. Gỡ tiện ích khỏi Chrome để xóa dữ liệu cục bộ của tiện ích. Các tệp JSON và PGN-CCF bạn đã xuất vẫn nằm ở nơi bạn lưu. Hãy tự xóa chúng nếu không còn cần. Việc gỡ tiện ích không xóa yêu cầu đã gửi tới nhà cung cấp hoặc proxy.

## English summary

Xiangqi Coach has no telemetry, analytics or developer backend. Game history, analyses and blunder puzzles are stored in local IndexedDB. Saved game records may include the match page URL.

Pikafish WASM runs on your device. The extension sends board positions in FEN format to the configured UCI WebSocket address only when you enable **Local Pikafish UCI WebSocket**. This address can point to your device (the default is `ws://127.0.0.1:8765`) or another server you choose. The extension downloads the default NNUE weights from GitHub Releases (`Maicarons/pikafish-js`) and caches them in Cache Storage. You can also choose a custom HTTPS URL. The download server receives your IP address and the requested path. The download includes no game data or API key.

The side panel saves your API key with the selected provider and base URL under `llmApiKey` in `chrome.storage.local`, separately from ordinary settings. Access is limited to `TRUSTED_CONTEXTS`. Settings patches and notifications, JSON backups and PGN-CCF exports exclude the key.

Clicking **Kiểm tra kết nối** in Settings sends the key with a minimal test request and no game data. AI Coach requests include the key and may include your custom question, a position in FEN, game move history, a game summary, your playstyle summary and your opponent’s Elo rating. Both actions use HTTPS to reach Gemini, OpenAI or your configured proxy. A proxy can read and retain the key and request. Uninstalling removes local extension data. Exported files and requests already sent to third parties are separate.
