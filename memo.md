# Memo Lab Day 16 — Teardown: Duolingo

- **Sản phẩm:** Duolingo — ứng dụng học ngoại ngữ (https://www.duolingo.com), tôi tập trung vào trường hợp học **tiếng Anh**
- **Họ tên:** Đặng Minh Thu
- **Mã học viên:** 2A202604009
- **Vì sao chọn:** AI nằm ở hai chỗ: "gia sư AI" (giải thích đáp án, nhập vai, gọi video) và việc tạo khóa học bằng AI. Duolingo có nhiều nước đi lớn công khai từ 2023 đến 2026 (§1), có nguồn từ tài liệu nộp SEC đến review người dùng thật (§2). Điều khiến tôi muốn mổ xẻ: ChatGPT, Claude, Gemini đều dạy tiếng Anh được, nhưng Duolingo vẫn có hơn 64 triệu người học mỗi ngày. Câu hỏi của bài: phần nào của Duolingo là lớp bọc mỏng, phần nào là thứ khó chép?

> **Luận điểm xuyên suốt:** Duolingo không bán "một cuộc trò chuyện với AI". Họ bán một **hệ thống học** (lộ trình bài ngắn, trò chơi hóa, nhắc nhở, chuỗi ngày học) đã làm sâu trong một ngách là giáo dục ngoại ngữ, và **thói quen hằng ngày** của người dùng. Phần "gia sư AI" thì dễ chép; phần hệ thống và thói quen thì khó chép hơn nhiều.

---

## §1 Timeline (4 mốc: 3 nước đi lớn + 1 mốc đo kết quả)

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 03/2023 | Ra gói **Duolingo Max** với hai tính năng AI: *Explain My Answer* (giải thích vì sao đúng/sai) và *Roleplay* (nhập vai hội thoại). Giá lúc ra mắt 29,99 USD/tháng hoặc 167,99 USD/năm | Ra mắt **cùng ngày OpenAI công bố GPT-4**; Duolingo công bố dùng GPT-4 ngay ngày đó | Tạo tầng giá cao nhất; đồng thời cho thấy phần gia sư AI **chạy trên model đi thuê** (OpenAI), đúng điểm "lớp bọc" mà đề hỏi | [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4), [Yahoo/Engadget (giá)](https://autos.yahoo.com/duolingo-launches-subscription-tier-access-185143879.html), [OpenAI](https://openai.com/index/duolingo) |
| 04–05/2025 | Công bố "**AI-first**" (28/04) và hai ngày sau ra **148 khóa học tạo bằng AI** thế hệ mới. Bị phản ứng mạnh; CEO phải đính chính | CEO nói 100 khóa đầu mất khoảng 12 năm, 148 khóa mới chỉ trong chưa đầy một năm. Lúc đó AI viết nội dung đã đủ tốt để làm hàng loạt | Nhân đôi kho nội dung rất nhanh (làm quy mô là lợi thế), nhưng cũng cho thấy rủi ro **mất lòng tin** nếu người dùng thấy AI thay con người | [TechCrunch](https://techcrunch.com/2025/04/30/duolingo-launches-148-courses-created-with-ai-after-sharing-plans-to-replace-contractors-with-ai), [thông cáo Duolingo](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses), [TechRepublic](https://www.techrepublic.com/de/article/news-duolingo-ai-strategy-backlash/) |
| 02/2026 | **Đổi chiến lược 2026**: ưu tiên tăng người dùng hơn tăng doanh thu. Công ty nói chấp nhận mất hơn 50 triệu USD doanh thu đặt trước để làm trải nghiệm miễn phí tốt hơn; đưa Video Call với Lily vào gói Super; bài luyện nói bằng AI (Speaking Adventures) thành miễn phí cho mọi người; đặt mục tiêu 100 triệu người dùng mỗi ngày vào 2028 | Google đã ra Practice trong Google Translate (08/2025), ChatGPT/Claude/Gemini đều có chế độ học (2025); tăng trưởng người dùng chậm lại do quảng cáo và nhắc mua gói | Đây là phản ứng chiến lược: thay vì bán gia sư AI đắt tiền, họ **tặng nó** để giữ đông người dùng, tức xem thói quen và quy mô là tài sản chính | [Thư cổ đông Q4/2025 (SEC)](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm), [thông cáo (SEC)](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25pres.htm) |
| 09/2026 (mốc đo) | Quý 3/2026: **64,9 triệu** người dùng hoạt động mỗi ngày (báo cáo ghi "hơn 64 triệu"), 13,1 triệu thuê bao trả phí, hơn 250 khóa học | Cuối 2025 là 52,7 triệu (thư cổ đông); Q1/2026 hơn 55 triệu, Q2/2026 hơn 58 triệu (10-Q) | Cho thấy sau nhiều lần bị chê và sau khi đối thủ AI xuất hiện, số người học mỗi ngày **vẫn tăng** | [Báo cáo 10-Q (SEC)](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069692/duol-20260930.htm) |

---

## §2 JTBD và Bốn lực

**Câu JTBD:** Khi tôi muốn giỏi tiếng Anh nhưng chỉ có 10–15 phút rảnh mỗi ngày trên điện thoại và hay bỏ giữa chừng, tôi muốn có một thứ **dẫn tôi học từng bước và nhắc tôi quay lại mỗi ngày**, để sau vài tháng tôi nghe, nói, đọc được tiếng Anh cơ bản mà không phải tự lên kế hoạch.

**Nhóm khách cụ thể:** Người mới học hoặc học lại tiếng Anh ở mức cơ bản (A1–B1), là sinh viên hoặc người đi làm, tự học bằng điện thoại, chưa có thầy kèm. Duolingo có khóa tiếng Anh cho người nói tiếng Việt ([thông cáo 04/2025](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses)).

**Cách cũ người dùng từng làm:** (1) hỏi chatbot (ChatGPT, Claude, Gemini) và tự bảo nó "dạy tôi tiếng Anh"; (2) xem YouTube, đọc sách, học lớp; (3) dùng app khác.

| Lực | Nội dung cụ thể | Nguồn (link review/bài viết) |
|---|---|---|
| Đẩy (khỏi cách cũ) | Với chatbot, **chính người học phải tự lập kế hoạch**: tự xác định kỹ năng, lịch học, rồi yêu cầu chatbot đưa bài và sửa lỗi. Không ai nhắc, không có chuỗi ngày, dễ bỏ ngang | [Coursera: hướng dẫn dùng ChatGPT học ngoại ngữ](https://www.coursera.org/articles/how-to-use-chatgpt-to-learn-a-language) |
| Kéo (về sản phẩm mới) | Bài ngắn, có thứ tự sẵn, nhắc hằng ngày, bắt đầu miễn phí. Một người học hoàn thành khóa tiếng Pháp sau 673 ngày, kết luận là "Duolingo works" dù chê phần AI. Trang chủ Duolingo cũng tự giới thiệu ba điểm: học dựa trên nghiên cứu, "tạo thói quen" bằng trò chơi và nhắc nhở, và cá nhân hóa bằng AI cùng khoa học ngôn ngữ ([duolingo.com](https://www.duolingo.com)). Chính Google cũng sao chép kiểu "hoạt động hằng ngày để người dùng quay lại" trong Translate | [Blog Lars Ingebrigtsen](https://lars.ingebrigtsen.no/2025/08/02/friends-dont-make-friends-read-ai-generated-texts-a-duolingo-odyssey/), [Android Authority (bóc tách tính năng Google)](https://www.androidauthority.com/google-translate-practice-duolingo-apk-teardown-3586649/) |
| Thói quen (giữ ở cách cũ) | Mở chatbot hỏi nhanh khi cần, không phải cài thêm app, không bị nhắc mua gói. Một người dùng 1 sao trên Trustpilot viết rằng nên "just asked chat gpt for some guided lessons" thay vì dùng Duolingo | [Trustpilot (trang 5)](https://uk.trustpilot.com/review/duolingo.com?page=5) |
| Nỗi lo (với cách mới) | **Tốn tiền và bị thúc mua gói**: nhiều review nói khó hoàn tiền, hỗ trợ kém. **Chất lượng AI**: có người gọi phần tích hợp AI là "a bit of a failure"; người khác thấy câu hỏi do AI tạo không được kiểm soát chất lượng; bản review Max còn nói chức năng nhận giọng nói nghe nhầm. Điểm Trustpilot hiện chỉ **1,5/5** trên 8.241 đánh giá (67% là 1 sao, kiểm ngày 30/11/2026) | [Trustpilot (tổng)](https://www.trustpilot.com/review/duolingo.com), [Trustpilot (trang 2, NZ)](https://nz.trustpilot.com/review/duolingo.com?page=2), [Blog Lars (nguồn trên)](https://lars.ingebrigtsen.no/2025/08/02/friends-dont-make-friends-read-ai-generated-texts-a-duolingo-odyssey/), [Review Max](https://nuclearmonster.com/2025/06/duolingo-max-is-expensive-sad-and-ineffective) |

> Lưu ý về nguồn: Trustpilot là nơi người bực mình hay viết, nên điểm 1,5 phản ánh người không hài lòng nhiều hơn là toàn bộ người dùng. Vì thế tôi đối chiếu với số người dùng thực (§1, mốc 09/2026).

**Lực mạnh nhất:** **Kéo** (được dẫn từng bước và được nhắc mỗi ngày) — vì (1) số người học mỗi ngày vẫn tăng lên hơn 64 triệu dù Trustpilot chấm 1,5 và chatbot miễn phí đã có; (2) thư cổ đông của công ty nói thương hiệu và truyền miệng là động lực tăng trưởng chính; (3) ngay cả người dùng chê Duolingo vẫn giữ nó làm bài hằng ngày rồi mới chuyển sang chatbot để thực hành thêm ([Android Authority](https://www.androidauthority.com/using-duolingo-after-one-year-bad-alternatives-3717701/)). Lực **Nỗi lo** (giá và chất lượng AI) là lực đe dọa lớn nhất, nhưng mới làm một số người rời đi, chưa làm số người dùng giảm.

---

## §3 Wrapper hay moat

### Bậc 1 · Bóc 8 lớp

| # | Lớp | Có? | Bằng chứng (1 dòng + link/ảnh) |
|---|---|---|---|
| 1 | Model nền (tự làm hay đi thuê) | **Đi thuê** | Tính năng gia sư lúc ra mắt chạy bằng GPT-4 của OpenAI ([OpenAI](https://openai.com/index/duolingo)). Thư cổ đông 2025 không nêu tên nhà cung cấp model hiện tại, chỉ nói công ty dựa vào bên thứ ba ([SEC](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)) |
| 2 | Giao diện và prompt | **Có, dày** | Giao diện trò chơi (chuỗi ngày, nhân vật Duo, điểm kinh nghiệm); kịch bản Roleplay do **người** viết rồi để AI chạy tiếp ([blog Duolingo Max](https://blog.duolingo.com/duolingo-max/?utm_id=bizness)) |
| 3 | Quy trình | **Có, có nghiên cứu riêng** | Duolingo tự nghiên cứu và công bố mô hình ôn lại ngắt quãng *half-life regression* (ACL 2016), huấn luyện trên dữ liệu người học của chính họ; trong thử nghiệm thực tế mô hình làm mức tương tác hằng ngày tăng khoảng 12% ([bài báo ACL](https://aclanthology.org/P16-1174), [blog Duolingo](https://blog.duolingo.com/how-we-learn-how-you-learn)). Ngoài ra, một khóa nền "chất lượng cao" rồi tùy biến cho nhiều ngôn ngữ giao diện (cách "shared content"), bài ngắn theo trình độ ([thông cáo](https://investors.duolingo.com/news-releases/news-release-details/duolingo-launches-148-new-language-courses)) |
| 4 | Tích hợp vào việc hằng ngày | **Một phần** | Nhắc nhở và widget trên điện thoại giữ người dùng quay lại, nhưng **không nối vào công cụ khác** như lịch hay tài liệu ([Android Authority](https://www.androidauthority.com/google-translate-vs-duolingo-3603240)) |
| 5 | Dữ liệu riêng của khách | **Có, quan trọng** | Hơn 64 triệu người học mỗi ngày làm bài, tức dữ liệu "ai sai ở đâu, bao lâu thì quên" dùng để cá nhân hóa. Một nguồn thứ cấp nói khoảng 1,25 tỷ bài tập mỗi ngày ([GadgetHacks, 2025](https://android.gadgethacks.com/news/google-translate-challenges-duolingo-with-ai-powered-lessons)); tôi coi con số này là ước chừng |
| 6 | Cách đánh giá chất lượng | **Một phần** | Công ty nói con người viết kịch bản và đánh giá giải thích AI liên tục ([Yahoo](https://uk.news.yahoo.com/duolingo-max-uses-power-gpt-110748682.html)); nhưng người dùng vẫn báo câu hỏi AI sai và Trustpilot có nhiều phàn nàn (§2) |
| 7 | Kênh và lòng tin | **Kênh mạnh, lòng tin trung bình** | Là app giáo dục kiếm tiền nhiều nhất trên App Store và Google Play, tăng trưởng chủ yếu nhờ truyền miệng và thương hiệu ([10-Q](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069692/duol-20260930.htm), [thư cổ đông](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)); nhưng Trustpilot 1,5/5 |
| 8 | Phụ thuộc model | **Một phần** | Chỉ **tầng gia sư AI** phụ thuộc model bên ngoài; lõi bài học thì không. Công ty dự báo biên lợi nhuận gộp giảm (khoảng 69–71% năm 2026) chủ yếu do đưa tính năng AI cho mọi người dùng, tức chi phí model là một áp lực ([SEC](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)) |

### Bậc 2 + 3 · Thử "model ngày mai" và "chép trong 6 tháng"

| Lớp | Có? | Model ngày mai: nhãn + 1 câu vì sao | Chép trong 6 tháng: cần gì? Hãng model đã bước vào chưa (link)? Ghép với lớp nào? |
|---|---|---|---|
| **2. Gia sư AI** (Explain, Roleplay, Video Call): phần giao diện/prompt của AI | Có | **Bù model yếu.** Năm 2023 chatbot chưa tự dạy hội thoại tốt nên Duolingo phải viết kịch bản; model mạnh hơn thì ai cũng nhập vai được | **Dễ chép, hãng model đã vào.** Chỉ cần model + vài prompt. Google ra Practice trong Translate (26/08/2025, [Google](https://blog.google/products/translate/language-learning-live-translate/)); OpenAI ra Study Mode (29/07/2025, [TechCrunch](https://techcrunch.com/2025/07/29/openai-launches-study-mode-in-chatgpt)); Anthropic ra Learning Mode (04/2025, cùng bài TechCrunch). Ghép với **lớp 8** (phụ thuộc model): khi gia sư thành miễn phí, Duolingo tự đưa nó vào gói thấp hơn (§1, 02/2026) |
| **3. Phương pháp và quy trình** (lộ trình bài ngắn, ôn lại, chuỗi ngày) | Có | **Bền.** Model mạnh hơn không tự có lộ trình đã thử qua hàng tỷ bài tập; đây là kiến thức về cách người ta học | **Chép hình thức thì nhanh, chép hiệu quả thì chậm.** Google chép ý "hoạt động hằng ngày" chỉ vài tháng ([Android Authority](https://www.androidauthority.com/google-translate-practice-duolingo-apk-teardown-3586649/)), nhưng bài của Google ngắn và hẹp hơn Duolingo ([GadgetHacks](https://android.gadgethacks.com/news/google-translate-challenges-duolingo-with-ai-powered-lessons)). Cần: người làm giáo dục, thời gian thử nghiệm, dữ liệu học (Duolingo có mô hình lặp lại ngắt quãng huấn luyện trên dữ liệu người học từ 2016, [ACL](https://aclanthology.org/P16-1174)). Ghép với **lớp 5** |
| **5. Dữ liệu học của người dùng** | Có | **Bền.** Model ngày mai tốt hơn không biết người học cụ thể này hay sai ở đâu; dữ liệu đó chỉ có khi có người dùng ở lại nhiều tháng | **Khó chép trong 6 tháng.** Cần hàng chục triệu người học đều đặn nhiều năm. Google mới bắt đầu theo dõi tiến độ và lúc ra mắt chỉ có cặp: người nói tiếng Anh học Tây Ban Nha/Pháp; người nói Tây Ban Nha/Pháp/Bồ Đào Nha học tiếng Anh, chưa có người nói tiếng Việt ([Google](https://blog.google/products/translate/language-learning-live-translate/)). Tháng 12/2025 Google nói thêm ngôn ngữ ([Google](https://blog.google/products/search/gemini-capabilities-translation-upgrades/)); tôi chưa kiểm được danh sách đầy đủ. Ghép với **lớp 7** |
| **7. Thói quen hằng ngày và thương hiệu** | Có | **Bền.** Model mạnh lên không làm người ta tự nhiên mở app mỗi sáng; thói quen là chuyện của con người | **Khó chép trong 6 tháng, nhưng hãng model có sẵn lượng người dùng lớn** (Google Translate, Gemini), nên nguy cơ có thật. Cần thời gian xây thói quen, nhắc nhở không gây phiền (Duolingo cũng bị chê vì nhắc nhiều). Ghép với **lớp 5** và **§2 lực Kéo** |

### Bậc 4 · Kết luận độ dày

> Lớp bọc của **Duolingo** **vừa**, vì tầng gia sư AI (đi thuê model, hãng model đã chép bước đầu) là lớp mỏng, còn phần lõi gồm phương pháp bài ngắn, giao diện trò chơi, dữ liệu học và **thói quen hằng ngày của hơn 64 triệu người** là lớp dày, mà chưa hãng model nào làm sâu bằng trong ngách học ngoại ngữ. Kết luận này sai nếu **trong 12 tháng tới số người dùng mỗi ngày của Duolingo giảm hai quý liên tiếp so với mốc hơn 64 triệu của Q3/2026, đồng thời một sản phẩm học ngôn ngữ của hãng model (như Practice trong Google Translate) có số người dùng mỗi ngày ở mức hàng chục triệu**; hoặc nếu có nghiên cứu độc lập cho thấy học bằng chatbot hiệu quả bằng hoặc hơn Duolingo và người học bỏ chuỗi ngày để chuyển sang đó.

**Vì sao không "mỏng" và không "dày":** Không mỏng vì nếu chỉ là lớp gia sư AI thì Google, OpenAI, Anthropic đã làm được và Duolingo đã phải tặng tính năng đó (§1, 02/2026). Chưa "dày" vì phần lõi vẫn phụ thuộc việc giữ thói quen và lòng tin, mà Trustpilot cho thấy lòng tin chưa chắc; và các hãng model đang thêm chế độ học rất nhanh.

---

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** Đến khoảng 11/2027, Duolingo vẫn giữ trên 64 triệu người dùng mỗi ngày (không giảm hai quý liên tiếp), nhưng gói **Max sẽ bị đổi hoặc gộp**, vì các tính năng gia sư AI (nói chuyện, nhập vai) đã thành thứ có sẵn ở gói thấp hoặc miễn phí và các hãng model cũng cho dùng miễn phí. Doanh thu tăng chậm hơn người dùng.
- **Dựa trên lớp (§3):** Lớp 2 (gia sư AI: mỏng, dễ chép) và lớp 7 (thói quen: dày, giữ người dùng).
- **Trỏ về:** Nước đi 02/2026 ở §1 (tặng Video Call và bài nói AI, chấp nhận mất hơn 50 triệu USD doanh thu), và lực **Kéo** ở §2.
- **Dấu hiệu cho thấy đúng/sai:** Đúng nếu báo cáo quý của Duolingo trên SEC vẫn có DAU > 64 triệu và công bố thay đổi Max (thư cổ đông 02/2026 đã nói sẽ thử nghiệm những thay đổi với Max). Sai nếu DAU giảm hai quý liên tiếp, hoặc Max giữ nguyên giá/tính năng và vẫn tăng thuê bao.

---

## §5 AI log

| Công cụ AI | Việc AI làm | Việc tôi làm | Cách tôi kiểm lại |
|---|---|---|---|
| Claude (Claude Code, mô hình Claude Sonnet 5.5) | Đọc hướng dẫn lab; tìm nguồn web (TechCrunch, SEC, blog Google, Trustpilot); đề xuất nhiều sản phẩm; soạn bản nháp memo | Chọn sản phẩm: bác NotebookLM vì thuộc danh sách cấm của đề, bỏ Notion vì tôi không dùng AI họp trong đó, chọn **Duolingo**. Đưa luận điểm "Duolingo đi sâu ngách giáo dục, phương pháp, giao diện và thói quen" cho AI đưa vào §3. Duyệt đề xuất trước khi viết | Claude mở lại trang gốc ngày 30/11/2026 để đối chiếu: TechCrunch (30/04/2025, 148 khóa tạo bằng AI); blog Google (26/08/2025); Trustpilot (hiện 1,5/5, 8.241 đánh giá, khác số 1,6/5 lúc tìm đầu tiên nên tôi đã sửa); báo cáo 10-Q quý 3/2026 (64,9 triệu người dùng mỗi ngày, 13,1 triệu thuê bao). Tôi đọc lại kết quả đối chiếu trước khi nộp |
| Claude (như trên) | Tóm tắt thư cổ đông Q4/2025 và blog Google bằng công cụ đọc trang | Đọc lại các đoạn về chiến lược 2026, biên lợi nhuận gộp và ngôn ngữ hỗ trợ trong bài Google | Đối chiếu với blog Google: lúc ra mắt Practice chưa có người nói tiếng Việt học tiếng Anh, nên §3 lớp 5 ghi đúng như vậy. Con số biên lợi nhuận gộp (từ thư cổ đông) và 1,25 tỷ bài tập (nguồn thứ cấp) tôi ghi là dự báo/ước chừng |
| Duolingo (dùng thử không cần tài khoản, ngày 30/11/2026; Claude điều khiển trình duyệt trong app trên máy tôi, tôi xem kết quả) | Mở duolingo.com, chọn học tiếng Anh cho người nói tiếng Việt, đi qua các bước chọn mục tiêu, vào bài đầu tiên và làm đúng 1 câu; chụp ảnh | Đối chiếu với trải nghiệm hỏi chatbot một bài tương tự và viết nhận xét bên dưới | Ảnh chụp lưu ở `evidence/screenshots/` (5 ảnh). Chưa thử Roleplay/Video Call vì cần tài khoản trả phí |

### Nhận xét dùng thử: Duolingo so với hỏi chatbot

Đây là nhận xét của tôi khi so Duolingo với việc nhờ chatbot (ChatGPT/Claude) dạy tiếng Anh. Lượt dùng thử có ghi lại là lượt không cần tài khoản (ảnh `01`–`05`). Phần so sánh với chatbot dựa trên trải nghiệm trước đây của tôi, **không phải** một thử nghiệm đo lường.

- **Giao diện đẹp và dễ nhìn hơn, ít chữ hơn nhiều.** Màn hình bài đầu tiên chỉ có một câu hỏi, ba hình minh họa và một nút (ảnh `05`); chatbot trả về cả đoạn văn.
- **Có âm thanh và cảm giác trò chơi:** thanh tiến độ, số "tim", nhân vật Duo, lời khen sau mỗi câu đúng. Duo còn nói thẳng về chuyện giữ động lực học ngay trong bước làm quen (ảnh `04`).
- **Có chuỗi ngày (streak) và nhắc nhở**, trong khi chatbot không tự nhắc tôi quay lại.
- **Có nền nghiên cứu về cá nhân hóa và thời gian lặp lại bài** (mô hình half-life regression, §3 lớp 3), còn khi hỏi chatbot thì lịch ôn là do tôi tự yêu cầu và tự nhớ.
- **Chatbot hơn ở chỗ:** hỏi tự do bất cứ điều gì, giải thích sâu một điểm ngữ pháp, nói chuyện theo chủ đề tôi chọn. Vì vậy tôi coi hai thứ là bổ sung nhau hơn là thay thế nhau, giống người dùng ở Android Authority (§2).
- **Điều này khớp kết luận "vừa":** cái giữ tôi lại là hệ thống học và thói quen, không phải câu trả lời của AI.
