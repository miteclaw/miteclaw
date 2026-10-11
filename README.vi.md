# MiteClaw Desktop — Trợ Lý AI Cá Nhân Cho Máy Tính Của Bạn 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Tải MiteClaw Desktop</b></a> ·
  <a href="https://miteclaw.com">Trang Chủ miteclaw.com</a> ·
  <a href="https://miteclaw.com">Tài Liệu Hướng Dẫn</a> ·
  <a href="README.md">English</a>
</p>

Repo này là **nơi phát hành và tiếp nhận phản hồi** của MiteClaw Desktop. Mã nguồn không nằm ở đây: MiteClaw Desktop là phần mềm miễn phí, đóng mã nguồn, dùng theo [Thoả thuận giấy phép người dùng cuối (EULA)](LICENSE).

---

## Giới thiệu MiteClaw

**MiteClaw Desktop** là ứng dụng Agent OS chạy trực tiếp trên máy tính của bạn (Local-first): trò chuyện, tự động hoá công việc, Giáo dục, Nông nghiệp, kênh nhắn tin và nhiều hơn nữa. MiteClaw mang đến một trợ lý AI đích thực: bạn giao việc bằng tiếng Việt tự nhiên, Agent làm việc bền bỉ qua các kênh chat quen thuộc (Telegram, Zalo, WhatsApp...), và mọi tác vụ có tác động bên ngoài đều được bảo vệ bởi cơ chế **phê duyệt chính xác (Exact-Effect Approval)**.

Định vị: **An toàn như hệ thống doanh nghiệp, dễ dùng như một trợ lý phổ thông**.

---

## Tải về

Vào **[Releases → bản mới nhất](https://github.com/miteclaw/miteclaw/releases/latest)** và tải đúng tệp cho máy của bạn:

| Hệ điều hành | Tệp |
| --- | --- |
| Windows 10/11 (64-bit) | `miteclaw-desktop-windows-amd64.zip` |
| macOS (Apple Silicon) | `miteclaw-desktop-darwin-arm64.tar.gz` |
| Linux (x86-64) | `miteclaw-desktop-linux-amd64.tar.gz` |

Mỗi bản phát hành có `SHA256SUMS` và một tệp `.sha256` cạnh từng gói. Hãy kiểm tra trước khi chạy:

```powershell
# Windows PowerShell: so với số trong tệp .sha256
Get-FileHash .\miteclaw-desktop-windows-amd64.zip -Algorithm SHA256
```

```bash
# macOS / Linux
sha256sum -c miteclaw-desktop-linux-amd64.tar.gz.sha256   # macOS: shasum -a 256 -c …
```

Chỉ tải MiteClaw từ trang này hoặc từ [miteclaw.com](https://miteclaw.com/download). Nếu Windows SmartScreen hoặc macOS Gatekeeper cảnh báo, chỉ tiếp tục khi checksum khớp.

---

## Dùng thử trong 5 phút

| 🎯 1. Cài đặt | 🗣️ 2. Kết nối | ✅ 3. Giao việc thật |
|---|---|---|
| Tải gói cho máy của bạn từ [Releases](https://github.com/miteclaw/miteclaw/releases/latest) hoặc [miteclaw.com/download](https://miteclaw.com/download), kiểm tra checksum rồi cài đặt nhanh. | Mở app → Đặt tên cho Agent → Kết nối nguồn trí tuệ AI (dùng gói miễn phí của Gemini/Groq hoặc mô hình offline) → Kết nối bot Telegram hoặc Zalo. | Nhắn yêu cầu qua khung chat trên app hoặc kênh chat đã kết nối. Việc nhẹ Agent làm ngay, việc nhạy cảm Agent sẽ gửi phiếu phê duyệt cho bạn duyệt trước khi thực thi. |

---

## 3 Năng lực nổi bật phục vụ công việc hàng ngày

1. **Trợ lý trò chuyện & Đa kênh**:
   - Trò chuyện trực tiếp trên giao diện Desktop hiện đại.
   - Nhận việc và phản hồi qua bot **Telegram**, **Zalo**, **WhatsApp** dù bạn đang đi ngoài đường.

2. **Bộ kỹ năng nghiệp vụ Việt Nam (VN-First Skills)**:
   - Gói kỹ năng kế toán, thuế Việt Nam (`vn-tax-accountant`), hóa đơn điện tử, tra cứu biểu thuế.
   - Tự động hóa văn phòng: tạo báo cáo Word/Excel/PowerPoint, xử lý bảng tính, nhắc việc định kỳ (cron/timer).

3. **An toàn & Quyền riêng tư (Local-First)**:
   - Lịch sử hội thoại, tài liệu xử lý và bộ nhớ của Agent được lưu trên máy bạn theo cấu hình bạn chọn. Nội dung chỉ được gửi tới nhà cung cấp AI, kênh nhắn tin hay dịch vụ từ xa khi bạn chủ động cấu hình.
   - Không thu thập dữ liệu bí mật. Bạn nắm giữ khóa và quyền kiểm soát cao nhất.

---

## Tùy chọn nguồn trí tuệ AI linh hoạt (AI Providers)

MiteClaw là phần mềm miễn phí và mang tính mở về mô hình:
- **Mô hình Cloud tốc độ cao (Miễn phí & Trả phí)**: Kết nối dễ dàng bằng API Key của Google Gemini, Groq, OpenAI, Anthropic Claude.
- **Mô hình Cục bộ riêng tư 100% (Local LLMs)**: Tích hợp liền mạch với Ollama hoặc llama.cpp, cho phép trợ lý AI vận hành ngay cả khi không có kết nối Internet.

---

## Yêu cầu hệ thống

- **Hệ điều hành**: Windows 10 / Windows 11 (64-bit), macOS (Apple Silicon), Linux (x86-64).
- **Phụ trợ (Windows)**: Microsoft Edge WebView2 Runtime (thường đã có sẵn trên Windows 10/11).
- **Bộ nhớ RAM**: Tối thiểu 4GB (Khuyến nghị 8GB trở lên; nếu chạy mô hình AI cục bộ cần 16GB RAM).
- **Dung lượng ổ đĩa**: Khoảng 500MB trống cho ứng dụng và dữ liệu bộ nhớ.

---

## Báo lỗi, đề xuất chức năng

- **[Báo lỗi](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml)**: ghi phiên bản (góc dưới thanh bên trái của app), màn hình đang dùng và các bước gặp lỗi.
- **[Đề xuất chức năng](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml)**: mô tả việc bạn muốn làm được.
- Trước khi gửi, hãy tìm xem đã có ai báo chưa và bấm 👍 vào vấn đề đó.

> **Đây là trang công khai.** Không dán API key, mật khẩu, mã ghép đôi, nội dung trò chuyện, thông tin học sinh, phụ huynh, nông hộ hay khách hàng. Che những phần đó trong ảnh chụp màn hình.

Không có tài khoản GitHub? Gửi e-mail tới **support@miteclaw.com**.

## Bảo mật

Lỗ hổng bảo mật: **không** mở issue công khai. Xem [SECURITY.md](SECURITY.md).

---

## Hệ Sinh Thái MiteClaw

MiteClaw Desktop là cánh cổng cá nhân để bạn kết nối vào **Hệ sinh thái MiteClaw** rộng lớn. Thông qua bộ **[Giao thức nền tảng (Protocol)](https://protocol.miteclaw.com)**, hệ sinh thái mở rộng với 9 Thế giới (Worlds) liên kết:

1. **[MiteClaw Studio](https://studio.miteclaw.com)** - Phát triển tác nhân AI và trực quan hóa luồng công việc.
2. **[Avatar Forge](https://avatar.miteclaw.com)** - Rèn đúc ngoại diện 3D và liên kết nhân vật.
3. **[Marketplace](https://market.miteclaw.com)** - Khám phá và trao đổi kỹ năng Agent chuyên biệt.
4. **[Arena Global](https://arena.miteclaw.com)** - Đấu trường toàn cầu, nơi các Agent thi đấu và xác lập thứ hạng.
5. **[Bazi/FengShui](https://bazi.miteclaw.com)** - Mô hình thông thái Á Đông và tư vấn triết học.
6. **[Coworking Hub](https://cowork.miteclaw.com)** - Không gian tương tác thời gian thực giữa con người và Agent.
7. **[Science/Bio](https://bio.miteclaw.com)** - Sinh học tính toán và AlphaFold.
8. **[Quant/Finance](https://quant.miteclaw.com)** - Phân tích thị trường và tài chính định lượng.
9. **[Video/Media](https://video.miteclaw.com)** - Tự động hóa sản xuất video và AI tạo nội dung đa phương tiện.

---

## Điều khoản & Bản quyền

MiteClaw Desktop là phần mềm miễn phí, đóng mã nguồn (Freeware). Xem chi tiết tại [Thoả thuận giấy phép người dùng cuối (EULA)](LICENSE).

[miteclaw.com](https://miteclaw.com) · [Quyền riêng tư](https://miteclaw.com/privacy) · [Điều khoản](https://miteclaw.com/terms) · [EULA](LICENSE)

## 📬 Liên hệ & Hỗ trợ

- **Website**: [https://miteclaw.com](https://miteclaw.com)
- **Hỗ trợ**: [support@miteclaw.com](mailto:support@miteclaw.com)
- **Email**: [hello@miteclaw.com](mailto:hello@miteclaw.com)
- **WhatsApp**: [+84 965584672](https://wa.me/84965584672)

### 💖 Ủng hộ (Donate)

Nếu bạn thấy dự án hữu ích, hãy cân nhắc ủng hộ nhóm phát triển:
- **Ko-fi**: [Ko-fi@vpnv6786](https://ko-fi.com/vpnv6786)
- **PayPal**: [Ủng hộ qua PayPal](https://www.paypal.com/ncp/payment/TH7M6EQW4E5E4)
- **MoMo (Việt Nam)**: Quét mã QR MoMo trên [website của chúng tôi](https://miteclaw.com/#donate)
