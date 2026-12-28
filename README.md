<div align="center">
<h1>🎙 tuiTTS — AI Multi-Voice Audiobook Reader</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android_App-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_%2B_Kotlin_Compose-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/tuitts?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://img.shields.io/badge/TTS-Hybrid_Cloud_%2B_Offline-4EAA25?style=for-the-badge" alt="TTS" />
<img src="https://img.shields.io/badge/Export-FLAC_%7C_M4A_%7C_WAV-orange?style=for-the-badge" alt="Export" />
</p>
</div>

> EN: An AI-powered audiobook reader for Android that automatically separates narrators from characters, detects gender and emotions, and exports studio-quality audio right on your phone.

> VI: Trình đọc sách nói đa giọng chuẩn AI cho Android giúp tự động phân vai người kể và nhân vật, nhận diện giới tính, ngữ điệu cảm xúc và xuất tệp âm thanh chất lượng cao ngay trên điện thoại.

---

📱 Screenshots / Giao diện thực tế

---

<p align="center">
<img src="./tuitts1.png" width="245" alt="tuiTTS Screenshot 1" />
  
<img src="./tuitts2.png" width="245" alt="tuiTTS Screenshot 2" />
  
<img src="./tuitts3.png" width="245" alt="tuiTTS Screenshot 3" />
</p>

---

📊 Technical Specs / Thông số kỹ thuật

---

• Core Engine / Lõi xử lý: Native Rust library (libtuitts_core.so via JNI) for fast text parsing and audio mixing (Lõi biên dịch gốc bằng Rust cho tốc độ xử lý cực nhanh)

• Android UI & Media / Giao diện & Âm thanh: Kotlin, Jetpack Compose, Media3 Player, and MediaCodec (Giao diện hiện đại cùng bộ giải mã âm thanh mượt mà)

• Supported Documents / Định dạng hỗ trợ: TXT, MD, CSV, PDF (text layer), EPUB, DOCX, XLSX, XLS, and ODS (Mở trực tiếp hầu hết tệp văn bản, sách điện tử và bảng tính)

• Audio Output / Định dạng xuất tệp: Lossless FLAC, M4A/AAC, and WAV (Hỗ trợ lưu trữ âm thanh chất lượng cao chuẩn phòng thu)

---

✨ Key Highlights / Điểm nổi bật

---

• Auto Role & Gender Cast / Tự động phân vai & giới tính: Splits narration from dialogue across varied quotation styles and keeps character voices consistent throughout the book. (Tự tách lời dẫn truyện với lời thoại nhân vật theo nhiều kiểu dấu ngoặc và giữ cố định giọng đọc xuyên suốt tác phẩm.)

• Emotion-Aware Delivery / Đọc truyền cảm theo ngữ cảnh: Adjusts vocal tone to match sad, dramatic, playful, angry, whispered, or shouted lines instead of flat speech. (Tự đổi sắc thái giọng đọc theo cảm xúc từng câu văn như buồn bã, kịch tính, vui tươi hay thì thầm.)

• Smart Multi-Language / Đa ngôn ngữ linh hoạt: Recognizes and narrates Vietnamese, English, Japanese, Chinese, Korean, Russian, Arabic, and other languages smoothly. (Tự nhận diện và đọc trôi chảy nhiều ngôn ngữ phổ biến mà không cần chuyển đổi thủ công.)

• Hybrid Cloud & Local AI / Kết hợp đám mây & ngoại tuyến: Connects to cloud voice services for studio realism or runs quantized local models on-device without internet access. (Hỗ trợ các dịch vụ giọng nói đám mây chất lượng cao lẫn mô hình chạy ngoại tuyến miễn phí ngay trên máy.)

• Custom Voice Mixer / Tùy biến giọng & xuất bản: Lets you assign custom voices per speaker, tune reading speed, and save audiophile tracks for offline listening. (Cho phép chọn riêng giọng cho từng nhân vật, chỉnh tốc độ đọc và xuất tệp âm thanh chất lượng cao để nghe lại.)

---

🚀 Installation Guide / Hướng dẫn cài đặt

---

1. Download Package / Tải gói cài đặt: Uninstall older test builds if present, then grab the latest APK from the Releases section on the right sidebar. (Gỡ bản thử nghiệm cũ nếu có, sau đó tải tệp cài đặt mới nhất ở mục Releases phía cột bên phải.)

2. Allow Permissions / Cấp quyền cài đặt: Enable installation from unknown sources on your Android device when prompted. (Cho phép cài đặt ứng dụng từ nguồn không xác định trên điện thoại khi hệ thống yêu cầu.)

3. Import & Listen / Mở sách và trải nghiệm: Launch the app, pick any supported document or ebook, customize character voices if desired, and press play or export. (Mở ứng dụng, chọn tệp sách hoặc tài liệu bất kỳ, tùy chỉnh giọng nhân vật nếu muốn rồi bắt đầu nghe hoặc xuất tệp.)


<div align="center">
<a href="https://github.com/dinoking-iot/tuiTTS/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Share device logs or audio feedback on the GitHub Issues tab or with our user community group. (Gửi nhật ký thiết bị hoặc góp ý chất lượng âm thanh tại mục GitHub Issues hoặc nhóm hỗ trợ người dùng.)

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
