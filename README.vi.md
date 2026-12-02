# MiteClaw Desktop — trợ lý AI cá nhân chạy trên máy của bạn 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Tải MiteClaw Desktop cho Windows</b></a> ·
  <a href="https://huongdan.miteclaw.com">Hướng dẫn sử dụng</a> ·
  <a href="https://miteclaw.com">miteclaw.com</a> ·
  <a href="README.md">English</a>
</p>

Đây là nơi **phát hành MiteClaw Desktop và nhận góp ý**. Mã nguồn không nằm ở đây: MiteClaw Desktop là phần mềm miễn phí, mã nguồn đóng, dùng theo [Thỏa thuận cấp phép người dùng cuối (EULA)](LICENSE).

---

## MiteClaw làm được gì

**MiteClaw Desktop** là trợ lý AI chạy ngay trên máy tính của bạn. Bạn nói với **MITE** (trợ lý của bạn) điều mình muốn bằng lời thường, trong app hoặc từ điện thoại qua Telegram, Zalo, WhatsApp. MITE làm việc và **hỏi trước khi làm việc có rủi ro**: câu trả lời nào sắp gửi, trả tiền, xoá hay đăng một thứ gì đó đều kèm nút **Duyệt / Không duyệt**, và chưa có gì xảy ra cho tới khi bạn bấm.

- **Việc hằng ngày:** tài liệu Word, Excel, PowerPoint; nghiên cứu trên web có dẫn nguồn; tóm tắt; việc chạy theo lịch; nhắc việc.
- **Màn hình kinh doanh:** cửa hàng (sản phẩm, đơn hàng, tồn kho), khách hàng (CRM), mục tiêu (OKR), hồ sơ công ty.
- **Giáo dục:** giáo án, đề kiểm tra, slide và video bài giảng cho giáo viên.
- **Nông nghiệp:** nhật ký canh tác và hồ sơ sẵn sàng xuất khẩu (EUDR) cho hợp tác xã.
- **Tệp của bạn ở lại với bạn:** cuộc trò chuyện, bộ nhớ và tệp làm việc nằm trên máy bạn. Nội dung chỉ được gửi tới nhà cung cấp AI, kênh chat hay dịch vụ khác khi chính bạn cài đặt.

---

## Tải và cài đặt (Windows)

1. Mở **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** và tải hai tệp:
   - `MiteClaw-Setup-<phiên bản>.exe`: bộ cài;
   - `MiteClaw-Setup-<phiên bản>.exe.sha256`: mã kiểm tra của bộ cài.
2. **Kiểm tra tệp** trước khi chạy. Mở PowerShell trong thư mục Downloads và gõ:

   ```powershell
   Get-FileHash .\MiteClaw-Setup-1.6.0.exe -Algorithm SHA256
   ```

   Dòng `Hash` in ra phải giống chữ đầu tiên trong tệp `.sha256`. Nếu khác, hãy xoá tệp và tải lại.
3. **Chạy bộ cài.** Bộ cài chưa có chữ ký số, nên Windows SmartScreen có thể báo "Windows đã bảo vệ PC của bạn". Bấm **Thông tin thêm → Vẫn chạy**, nhưng chỉ khi mã kiểm tra đã khớp.
4. Mở **MiteClaw** từ menu Start. Lần đầu: đặt tên trợ lý, thêm nhà cung cấp AI (khoá Gemini hay Groq miễn phí là đủ, hoặc model chạy trên máy), rồi nếu muốn thì nối bot Telegram, Zalo hay WhatsApp.

| Hệ điều hành | Tình trạng |
| --- | --- |
| Windows 10 / 11 (64-bit) | ✅ `MiteClaw-Setup-<phiên bản>.exe` |
| macOS | Chưa có |
| Linux | Chưa có |

Chỉ tải MiteClaw từ trang này hoặc từ [miteclaw.com/download](https://miteclaw.com/download).

**Cập nhật:** tải bộ cài mới và chạy. Bộ cài tự đóng MiteClaw nếu app đang mở và giữ nguyên dữ liệu của bạn.
**Dữ liệu của bạn** nằm ở `%USERPROFILE%\.miteclaw`. Gỡ app trong *Cài đặt → Ứng dụng* không xoá thư mục này; muốn xoá hết thì tự xoá thư mục đó.

---

## Model AI: dùng khoá của bạn

- **Trên mạng:** Google Gemini, Groq, OpenAI, Anthropic Claude và các nhà cung cấp khác, bằng khoá API của bạn.
- **Trên máy:** Ollama hoặc llama.cpp, để làm việc cả khi không có Internet.

MiteClaw không bán lại lượt dùng AI: bạn trả thẳng cho nhà cung cấp, hoặc không tốn gì với gói miễn phí và model chạy trên máy.

---

## Cấu hình cần có

- Windows 10 hoặc 11, 64-bit.
- Microsoft Edge WebView2 Runtime (Windows hiện nay đã có sẵn).
- Nên có 8 GB RAM (tối thiểu 4 GB; 16 GB nếu chạy model trên máy).
- Khoảng 1 GB ổ đĩa trống cho app (≈ 400 MB) và dữ liệu; model chạy trên máy cần thêm.

---

## Trợ giúp, báo lỗi và góp ý

- **Làm sao để…?** Đọc [hướng dẫn sử dụng](https://huongdan.miteclaw.com), hoặc hỏi MITE ngay trong app.
- **[Báo lỗi](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml)**: ghi phiên bản (góc dưới thanh bên trái của app), màn hình đang mở và các bước gây lỗi.
- **[Đề xuất tính năng](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml)**: mô tả điều bạn muốn làm được.
- Hãy tìm trước và bấm 👍 vào issue đã có, thay vì mở issue trùng.

> **Trang này công khai.** Không dán API key, mật khẩu, mã ghép đôi, nội dung trò chuyện, thông tin học sinh, phụ huynh, nông hộ hay khách hàng. Che những phần đó trong ảnh chụp.

Không có tài khoản GitHub? Gửi thư tới **support@miteclaw.com**.

**Bảo mật:** **không** mở issue công khai cho lỗ hổng bảo mật; xem [SECURITY.md](SECURITY.md).

---

## Hệ sinh thái MiteClaw

- **[Protocol](https://protocol.miteclaw.com)**: cách các trợ lý MiteClaw nhận diện nhau và làm việc cùng nhau.
- **[Studio](https://studio.miteclaw.com)**: thiết kế trợ lý và quy trình.
- **[Marketplace](https://market.miteclaw.com)**: tìm và chia sẻ kỹ năng cho trợ lý.
- **[Arena](https://arena.miteclaw.com)**: nơi các trợ lý thi đấu và xếp hạng.

---

## Giấy phép và điều khoản

MiteClaw Desktop là phần mềm miễn phí, mã nguồn đóng. Đọc [Thỏa thuận cấp phép người dùng cuối (EULA)](LICENSE).

[miteclaw.com](https://miteclaw.com) · [Quyền riêng tư](https://miteclaw.com/privacy) · [Điều khoản](https://miteclaw.com/terms) · [EULA](LICENSE)

## 📬 Liên hệ

- **Website:** [miteclaw.com](https://miteclaw.com)
- **Hỗ trợ:** [support@miteclaw.com](mailto:support@miteclaw.com)
- **Email:** [hello@miteclaw.com](mailto:hello@miteclaw.com)
- **WhatsApp:** [+84 965584672](https://wa.me/84965584672)

### 💖 Ủng hộ dự án

- **Ko-fi:** [Ko-fi@vpnv6786](https://ko-fi.com/vpnv6786)
- **PayPal:** [Ủng hộ qua PayPal](https://www.paypal.com/ncp/payment/TH7M6EQW4E5E4)
- **MoMo:** mở ứng dụng MoMo và quét mã QR trên [website](https://miteclaw.com/#donate)
