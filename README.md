# English Era — Word Snake

English Era là website học tiếng Anh bằng trò chơi rắn săn mồi theo phong cách pixel. Người chơi điều khiển rắn trên bàn 10 × 10, ăn táo để mở câu hỏi từ vựng, tránh gai, tích điểm, nhận xu và ôn lại từ đã lưu.

Ứng dụng dùng Flask/Python ở backend, HTML/CSS/JavaScript ở frontend và SQLite để lưu lịch sử lượt chơi công khai.

## Tổng quan tính năng

### 1. Trò chơi rắn săn mồi

- Bàn chơi canvas kích thước logic 10 × 10.
- Hỗ trợ điều khiển bằng phím mũi tên, WASD và các nút điều hướng trên màn hình.
- Có 5 mức thời gian lượt chơi: 60, 90, 120, 150 hoặc 180 giây.
- Có đếm ngược trước khi bắt đầu lượt.
- Đồng hồ bắt đầu chạy khi rắn di chuyển lần đầu.
- Hỗ trợ tạm dừng và tiếp tục trong thời gian lượt đang hoạt động.
- Cài đặt thời gian chơi được giữ trong thời gian phiên làm việc.
- Hiển thị điểm, số táo, thời gian còn lại và giao diện rắn đang chọn.
- Hỗ trợ tự reset/kết thúc lượt khi người chơi rời trang chơi hoặc hoàn thành một lượt.

### 2. Hệ thống táo, câu hỏi và điểm

- Mỗi quả táo mở một câu hỏi trắc nghiệm từ vựng.
- Người chơi có 10 giây để trả lời.
- Quả táo đầu tiên được trả lời đúng cộng 5 điểm.
- Mỗi quả táo trả lời đúng tiếp theo cộng thêm 3 điểm so với quả trước.
- Trả lời đúng làm rắn dài gấp đôi khi còn đủ chỗ trên bàn.
- Trả lời sai hoặc hết giờ không cộng điểm cho quả táo đó.
- Rắn vẫn dài bình thường sau khi hết giờ hoặc trả lời sai.
- Sau khi chọn đáp án, hộp câu hỏi hiển thị đáp án đúng, từ đã hỏi, trạng thái và nút lưu từ.
- Người chơi có thể lưu đáp án đúng vào thư viện dù vừa trả lời sai.
- Toàn bộ câu hỏi có chủ đề, trình độ B1/B2 và phần giải thích ngữ nghĩa.

### 3. Vật cản, va chạm và trò chơi kết thúc

- Gai xuất hiện định kỳ mỗi 5 giây.
- Gai tồn tại trong 10 giây rồi biến mất.
- Va chạm gai hoặc tự va vào thân rắn kết thúc lượt hoặc kích hoạt cơ hội hồi sinh.
- Va chạm tạo dấu bia mộ trên ô trước đó.
- Có pixel-art riêng cho rắn, táo, gai, bia mộ, mũ và trang phục.
- Khi kết thúc bởi hết giờ hoặc va chạm, trang kết quả lượt chơi hiển thị điểm, số táo và xu nhận được.

### 4. Thử thách nói và hồi sinh

- Một lượt chơi bị va chạm chỉ được thử hồi sinh một lần.
- Tính năng hồi sinh là thử thách nói tiếng Anh trong 30 giây.
- Người dùng phải chủ động nhấn nút bắt đầu ghi âm.
- Trình duyệt yêu cầu quyền micrô và ghi âm trên thiết bị.
- Kết quả ghi âm được kiểm tra bằng phát hiện hoạt động giọng nói trên trình duyệt.
- Bản ghi phải có giọng nói được phát hiện và lưu thành công vào IndexedDB mới cho phép hồi sinh.
- Việc phát hiện giọng nói là cơ chế trò chơi, không chấm phát âm, ngữ pháp hay độ lưu loát.
- Các bản ghi được lưu trong trình duyệt, hiển thị theo tên người chơi ở mục Info và không tải lên server.
- Bản ghi không có giọng nói hoặc ghi âm thất bại không kích hoạt hồi sinh.

### 5. Tên người chơi và hồ sơ cục bộ

- Tên hiển thị được xác thực ở frontend và backend.
- Tên phải dài 8–65 ký tự.
- Chỉ cho phép chữ cái A–Z/a–z và chữ số 0–9.
- Không cho phép khoảng trắng, dấu câu hoặc ký tự khác.
- Tên không được dùng làm tài khoản, mật khẩu hay thông tin xác thực.
- Tên được lưu trong local storage để tiện sử dụng ở lượt sau.
- Mỗi tên tạo một hồ sơ tiến trình riêng trong trình duyệt.
- Hồ sơ lưu xu, năng lượng, thư viện, trang phục sở hữu, trang phục đang mặc, lịch sử lượt cục bộ, kỷ lục và cột mốc thẻ từ.

### 6. Trung tâm người chơi – Hub

- Sau màn chào mừng, người chơi được đưa vào Hub.
- Hub hiển thị trạng thái rắn, tiến trình cá nhân và mục tiêu học hằng ngày.
- Có nút nhanh đến Play, Flashcards và Clothes.
- Hiển thị marquee/top 5 người đứng đầu theo ngày.
- Hiển thị hướng dẫn chơi và thông tin người dẫn đầu hôm nay.
- Có ô thống kê số từ đã lưu và số lượt đã chơi.

### 7. Hệ thống đăng nhập chơi – không tài khoản

- Ứng dụng không yêu cầu đăng ký hoặc đăng nhập.
- Tên hiển thị chỉ là định danh nội dung cho bảng xếp hạng và lịch sử.
- Cùng một tên có thể được nhiều người sử dụng.
- Tiến trình học và bản ghi nói không đồng bộ giữa các thiết bị.
- Lịch sử điểm server và tiến trình trình duyệt là hai nguồn dữ liệu độc lập.

### 8. Kết quả cá nhân

- Mục Results hiển thị tổng quan các lượt chơi lưu trong trình duyệt.
- Tổng quan gồm số lượt, tổng điểm, kỷ lục cá nhân và tổng xu nhận.
- Hiển thị tối đa 100 lượt chơi cục bộ gần nhất.
- Có thể lấy tối đa 20 lịch sử server mới nhất theo tên người chơi.
- Mỗi bản ghi hiển thị điểm, số táo, thời gian chơi và ngày chơi.
- Một lượt hoàn thành cộng xu bằng `ceil(score × 0.25)`.
- Điểm thưởng cuộc thi hội thoại không cộng vào điểm server hoặc kỷ lục.

### 9. Bảng xếp hạng và Rank

- Bảng xếp hạng tính tổng điểm của tất cả lượt trong ngày.
- Ngày bảng xếp hạng được tính theo múi giờ Việt Nam UTC+7.
- Tối đa 10 người chơi có tổng điểm cao nhất được hiển thị.
- Các tên được gom theo không phân biệt chữ hoa/chữ thường.
- Kết quả được sắp theo tổng điểm giảm dần, sau đó theo thời gian lượt mới nhất.
- Hub, Play và Rank đều có thể hiển thị dữ liệu người dẫn đầu.
- Người dẫn đầu ngày nhận giao diện rắn màu vàng/gold trong ván chơi.
- Bảng xếp hạng chỉ dành cho giải trí, không chống gian lận và không xác thực danh tính.

### 10. Thư viện từ vựng

- Lưu từ từ câu hỏi trong trò chơi.
- Lưu thêm 5 từ nghề nghiệp: architect, paramedic, botanist, journalist và astronomer.
- Mỗi từ lưu được có:
  - Từ tiếng Anh.
  - Phiên âm.
  - Nghĩa ngắn.
  - Chủ đề.
  - Trình độ.
  - Ngữ cảnh hoặc định nghĩa.
  - Ngày lưu.
- Có thể phát cách phát âm bằng Web Speech API.
- Có thể chọn nhiều từ để ôn tập.
- Có thể xóa từng từ khỏi thư viện.
- Thư viện không đồng bộ lên server.

### 11. Flashcards

- Chọn từ trong thư viện để bắt đầu phiên flashcard.
- Bộ thẻ được xáo trộn ngẫu nhiên.
- Mỗi thẻ cho phép lật để xem nghĩa và phát âm.
- Người chơi đánh dấu “Tôi đã biết” hoặc “Tôi cần ôn thêm”.
- Có tiến độ theo dạng `từ hiện tại / tổng số thẻ`.
- Hoàn thành phiên ôn cho kết quả số thẻ đã nhớ.
- Có phần thưởng một lần cho các cột mốc từ đã ghi nhớ:
  - 5 từ: +5 xu.
  - 10 từ: +2 xu.
  - 20 từ: +5 xu.
  - 30 từ: +7 xu.
- Một cột mốc chỉ nhận thưởng một lần trong hồ sơ trình duyệt.

### 12. Cửa hàng trang phục rắn

- Trang phục mặc định Mint miễn phí.
- Có trang phục Architect, Medic, Botanist, Journalist và Astronomer.
- Mỗi trang phục nghề nghiệp có giá 100 xu.
- Cho phép xem trước trang phục trên rắn.
- Có thể mua và trang bị nếu đủ xu.
- Trạng thái sở hữu và trang bị được lưu trong local storage.
- Có thể xem trước vương miện vàng của người dẫn đầu.
- Người đứng đầu bảng xếp hạng ngày mặc định dùng giao diện Gold.

### 13. Năng lượng và trò chơi lặp

- Năng lượng ban đầu là 5/5.
- Cần tối thiểu 2 năng lượng để bắt đầu lượt chơi.
- Năng lượng giảm 1 đơn vị sau mỗi 10 phút trang web hiển thị khi người chơi không đang chơi.
- Năng lượng không giảm khi trang bị ẩn.
- Dữ liệu năng lượng được lưu theo hồ sơ trình duyệt.
- Hiển thị trực quan bằng các ô năng lượng và số `hiện tại/5`.

### 14. Chế độ Recovery – luyện viết

- Có chế độ Recovery để hồi phục năng lượng bằng bài viết tiếng Anh.
- Hỗ trợ hai cấu hình:
  - 180 từ trong 15 phút.
  - 250 từ trong 40 phút.
- Người chơi chọn chủ đề và đề bài tương ứng.
- Hỗ trợ chủ đề Family, Technology, Education, Environment, Friendship, Traditions, Entertainment, Animals, Urban Life, Economy, Work và Games.
- Đếm số từ, thời gian và trạng thái bài viết trực tiếp.
- Tự nộp bài khi hết thời gian.
- Cho phép nộp thủ công khi đang luyện.
- Điểm được ước tính cục bộ theo yếu tố:
  - Hoàn thành yêu cầu và số từ.
  - Cấu trúc đoạn và câu.
  - Từ nối và mạch mạch lập luận.
  - Từ vựng đa dạng.
  - Mẫu ngữ pháp cơ bản.
- Điểm không phải IELTS chính thức và không sử dụng AI bên ngoài.
- Quy đổi năng lượng:
  - Điểm 5/10 hoặc thấp hơn tùy kết quả: +1 năng lượng.
  - Điểm 7/10: +2 năng lượng.
  - Điểm 9/10 trở lên: phục hồi tối đa 5/5.

### 15. Nâng cấp rung chuông – lượt chơi thưởng

- Nếu lượt vừa chơi đạt ít nhất 500 điểm, người chơi có thể mở thử thách hội thoại.
- Thử thách cho phép bắt đầu lượt mới với 200 điểm thưởng.
- Người chơi nghe hội thoại tiếng Anh bằng giọng đọc trình duyệt.
- Sau khi nghe, trả lời 3 câu hỏi hiểu hội thoại.
- Mỗi câu trả lời sai yêu cầu thử đáp án khác.
- Chỉ nhận điểm thưởng khi hoàn thành đúng cả 3 câu.
- Điểm 200 không tính vào điểm server hoặc bảng xếp hạng.
- Có thể bỏ qua thử thách và bắt đầu lượt mới không có điểm thưởng.

### 16. Hướng dẫn và giọng đọc tiếng Việt

- Có màn Welcome giới thiệu English Era.
- Hướng dẫn gồm 5 bước:
  1. Chọn hướng di chuyển.
  2. Ăn táo và học từ.
  3. Tránh gai và hồi sinh.
  4. Mở khóa trang phục.
  5. Nhận 200 điểm từ thử thách hội thoại.
- Có nhân vật giáo sư pixel hướng dẫn từng bước.
- Hướng dẫn có animation minh họa cho di chuyển, táo, gai, skin và điểm thưởng.
- Phần giải thích bằng giọng đọc tiếng Việt khi trình duyệt có giọng tiếng Việt.
- Nếu không có giọng tiếng Việt, ứng dụng thông báo thay vì thay bằng giọng Anh.
- Cách phát âm từ và hội thoại comprehension dùng tiếng Anh.

### 17. Nhạc trong trò chơi

- Người chơi có thể chọn nhiều file MP3 từ máy.
- File nhạc được phát cục bộ trong trình duyệt.
- File không được tải lên server.
- Nhạc bắt đầu khi rắn di chuyển lần đầu.
- Playlist được xáo trộn và chuyển bài mỗi 30 giây.
- Nếu không chọn file, có thể dùng synthesized chiptune ban đầu.
- Hệ thống yêu cầu tương tác người dùng trước khi phát nhạc.

### 18. Điều hướng và URL

Ứng dụng cung cấp các tab:

- `Hub`
- `Play`
- `Results`
- `Rank`
- `Flashcards`
- `Library`
- `Clothes`
- `Info`

Các route được hỗ trợ:

- `/`
- `/english-era`
- `/english-era/hub`
- `/english-era/play`
- `/english-era/results`
- `/english-era/rank`
- `/english-era/review`
- `/english-era/library`
- `/english-era/clothes`
- `/english-era/info`

Điều hướng trong ứng dụng dùng tab client-side. Route cụ thể cho phép mở tab đó làm tab ban đầu.

## API backend

| Phương thức | Endpoint | Chức năng |
|---|---|---|
| `GET` | `/api/leaderboard` | Lấy top 10 tổng điểm theo ngày UTC+7 |
| `GET` | `/api/history?name=<name>` | Lấy tối đa 20 lượt chơi gần nhất theo tên |
| `POST` | `/api/scores` | Lưu một lượt chơi đã hoàn thành |
| `GET` | `/health` | Kiểm tra trạng thái ứng dụng |
| `GET` | `/robots.txt` | Khai báo crawler |
| `GET` | `/sitemap.xml` | Cung cấp sitemap |

Payload gửi điểm gồm:

```json
{
  "name": "SnakePlayer8",
  "score": 500,
  "apples": 20
}
```

Tên phải khớp quy tắc 8–65 ký tự chữ/số. Điểm phải từ 0–1.000.000, số táo từ 0–10.000.

## Dữ liệu được lưu

### SQLite phía server

Bảng `game_history` lưu:

- ID lượt chơi.
- Tên hiển thị.
- Điểm.
- Số táo.
- Thời gian UTC.
- Ngày bảng xếp hạng theo UTC+7.

Server không lưu từ vựng, trình độ, bản ghi nói, năng lượng, xu hoặc trang phục.

### Local storage phía trình duyệt

Lưu:

- Tên người chơi.
- Tiến trình theo từng tên.
- Xu.
- Năng lượng.
- Từ trong thư viện.
- Trang phục sở hữu và đang trang bị.
- Kết quả lượt chơi cục bộ.
- Kỷ lục điểm.
- Cột mốc flashcard đã nhận.
- Trạng thái đã xem hướng dẫn.

### IndexedDB phía trình duyệt

Lưu các clip nói dùng cho cơ chế hồi sinh và hiển thị trong mục Info.

## Chạy dự án cục bộ

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Mở `http://localhost:5000`.

Biến môi trường:

- `PORT`: cổng chạy ứng dụng, mặc định `5000`.
- `SNAKE_DATABASE`: đường dẫn SQLite tùy chọn.
- `PUBLIC_BASE_URL`: domain công khai dùng cho robots và sitemap.

Ví dụ:

```powershell
$env:SNAKE_DATABASE="E:\build-web-TA\snake_game.db"
$env:PUBLIC_BASE_URL="https://englishera.com"
python app.py
```

## Triển khai trên Render

File `render.yaml` khai báo service Python dùng Waitress.

- Runtime: Python.
- Build: `pip install -r requirements.txt`.
- Start: `python app.py`.
- Health check: `/health`.
- Thread Waitress: 128.
- SQLite mặc định Blueprint: `/tmp/snake_game.db`.

SQLite trong thư mục `/tmp` của free service có thể bị mất khi restart hoặc redeploy. Nếu lịch sử leaderboard là dữ liệu bắt buộc phải giữ lâu dài, cần dùng persistent disk hoặc managed database.

## Dữ liệu và quyền riêng tư

- Không yêu cầu mật khẩu, email hoặc tài khoản.
- Tên hiển thị không được xác thực.
- Không tải MP3 lên server.
- Không tải bản ghi micrô lên server.
- Từ vựng, xu, năng lượng và trang phục chỉ lưu local browser.
- Điểm server là dữ liệu công khai theo tên hiển thị.
- Xóa dữ liệu trình duyệt có thể làm mất thư viện, tiến trình và bản ghi nói.
- Render redeploy có thể làm mất lịch sử SQLite nếu chưa dùng dữ liệu bền vững.
- Người chơi nên dùng bí danh thay vì tên thật hoặc thông tin nhạy cảm.

## Giới hạn hiện tại

- Điểm không được xác thực bằng server game logic.
- Leaderboard chỉ là bảng xếp hạng giải trí.
- Flashcard mastery là tự đánh dấu.
- Điểm viết là rubric ước lượng chạy cục bộ.
- Thử thách nói chỉ kiểm tra có hoạt động giọng nói, không chấm năng lực tiếng Anh.
- Local storage không đồng bộ giữa máy hoặc trình duyệt.
- Canvas yêu cầu người dùng quan sát hình ảnh và phím điều hướng.
- Speech synthesis phụ thuộc giọng cài trong trình duyệt.
- Microphone chỉ hoạt động khi trình duyệt cấp quyền và nền tảng hỗ trợ IndexedDB.

## Cấu trúc mã nguồn

```text
app.py                 Flask routes, SQLite, sitemap và health check
templates/index.html   Giao diện, tab, modal và canvas
static/game.js         Trò chơi, học từ, wallet, flashcard, ghi âm và API
static/style.css       Giao diện pixel và responsive layout
docs/                  Tài liệu kiến trúc, API, game và quyền riêng tư
render.yaml            Cấu hình triển khai Render
requirements.txt       Flask, Waitress và dependency Python
```
