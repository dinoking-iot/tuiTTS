# 🎙️ tuiTTS — Biến Mọi Cuốn Sách Thành Audiobook Đa Giọng Chuẩn AI 

> Đừng chỉ đọc sách bằng một giọng đọc vô hồn nữa. tuiTTS mang đến trải nghiệm nghe sách sống động như kịch truyền thanh: AI tự phân vai người kể và nhân vật, nhận diện giới tính, thấu hiểu từng cung bậc cảm xúc và xuất ra file âm thanh chất lượng cao ngay trên chiếc điện thoại Android của bạn.

---

✨ Tại sao bạn sẽ thích tuiTTS?

---

• 🎭 Phân vai tự động & Đồng nhất: AI tự động bóc tách lời người dẫn chuyện và câu thoại nhân vật (hỗ trợ đa dạng dấu ngoặc như "…", “…”, «…», 「…」), đoán giới tính và gán giọng đọc cố định xuyên suốt cả tác phẩm.

• 💓 Đọc có cảm xúc & Ngữ điệu: Không còn giọng đọc đều đều nhàm chán. Hệ thống tự nhận diện sắc thái câu chữ (bi thương, kịch tính, vui đùa, giận dữ, thì thầm, la hét…) để điều chỉnh giọng đọc truyền cảm nhất.

• 📚 Đọc mọi định dạng tài liệu: Hỗ trợ mở trực tiếp từ TXT, MD, CSV, PDF (có text layer), EPUB, DOCX, đến cả bảng tính XLSX, XLS, ODS.

• 🌍 Đa ngôn ngữ thông minh: Tự động phát hiện và xử lý mượt mà tiếng Việt, Anh, Nhật, Trung, Hàn, Nga, Ả Rập và nhiều ngôn ngữ khác.

• 🎛️ Tùy chỉnh giọng đọc linh hoạt: Tự do gán giọng riêng cho từng nhân vật yêu thích, điều chỉnh giọng người kể và tốc độ đọc trực quan ngay trên giao diện.

• 🎧 Xuất file chuẩn Audiophile: Hỗ trợ xuất trực tiếp thành các định dạng FLAC (lossless), M4A/AAC hoặc WAV để lưu trữ và chia sẻ dễ dàng.

• ⚡ Sức mạnh từ Rust Core + Hybrid AI: Toàn bộ lõi xử lý phân tích và trộn âm được viết bằng Rust biên dịch native (.so) cho tốc độ siêu nhanh trên Android. Kết hợp linh hoạt giữa Cloud TTS (ElevenLabs, OpenAI, Azure) cho chất lượng đỉnh cao và Local TTS/LLM (Piper, ONNX) để chạy offline miễn phí.

---

🛠️ Công nghệ cốt lõi

---

• Core Engine: Rust (libtuitts_core.so giao tiếp qua JNI) đảm nhiệm trích xuất văn bản, phân tích ngữ cảnh, điều phối TTS và mix âm thanh.

• Android UI & Media: Kotlin, Jetpack Compose hiện đại, Media3 Player và MediaCodec để xử lý âm thanh mượt mà.

• AI & TTS Providers: Tích hợp sẵn ElevenLabs, OpenAI (tts-1-hd), Azure Speech, cùng tùy chọn chạy mô hình ngôn ngữ cục bộ (Qwen2 / Phi-3 INT4 qua ONNX) và Piper TTS.

---

download

https://github.com/dinoking-iot/tuiTTS/releases/tag/tuiTTS0.2.1(3)

![Mô tả ảnh](tuitts1.png)
![Mô tả ảnh](tuitts2.png)
![Mô tả ảnh](tuitts3.png)
