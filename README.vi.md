# MiteClaw Desktop — MITE, trợ lý AI chạy trên máy của bạn 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Tải MiteClaw Desktop cho Windows</b></a> ·
  <a href="https://huongdan.miteclaw.com">Hướng dẫn sử dụng</a> ·
  <a href="https://miteclaw.com/bang-gia">Bảng giá</a> ·
  <a href="https://miteclaw.com">miteclaw.com</a> ·
  <a href="README.md">English</a>
</p>

Đây là nơi **phát hành MiteClaw Desktop và nhận góp ý**. Mã nguồn không nằm ở đây: MiteClaw Desktop là phần mềm mã nguồn đóng, dùng theo [Thỏa thuận cấp phép người dùng cuối (EULA)](LICENSE). Một phần được dùng miễn phí, trong các giới hạn ghi dưới đây; phần còn lại cần gói trả phí (xem [Miễn phí và trả phí](#miễn-phí-và-trả-phí)).

> **Tình trạng: bản beta cho Windows.** Mọi tính năng dưới đây đã qua kiểm tra tự động. Nhiều kết nối tới dịch vụ bên ngoài (sàn thương mại điện tử, nhà cung cấp hoá đơn điện tử, tổng đài điện thoại, Supabase) mới thử với máy chủ giả, chưa thử với tài khoản thật; [hướng dẫn sử dụng](https://huongdan.miteclaw.com) ghi rõ từng phần.

---

## Làm quen với MITE

**MiteClaw Desktop** chạy **MITE** (trợ lý Mite) trên máy Windows của bạn. Bạn nói với MITE điều mình muốn bằng lời thường, trong app hoặc từ điện thoại, và MITE làm:

- **Hỏi và trò chuyện:** hỏi đáp, gửi tệp và ảnh, kho tri thức của riêng bạn, nghiên cứu chuyên sâu ra báo cáo có đánh số nguồn.
- **Việc ra tệp:** tài liệu Word, Excel, PowerPoint; báo cáo, kế hoạch, giáo án, đề kiểm tra.
- **Hỏi trước khi làm việc có rủi ro:** câu trả lời nào sắp gửi, trả tiền, xoá, đăng hay chạy mã đều kèm nút **Duyệt / Không duyệt**, và chưa có gì xảy ra cho tới khi bạn bấm (chế độ có giám sát mặc định). Việc chờ bạn được gom ở mục *Cần bạn xem*.
- **Từ điện thoại:** nhắn MITE qua **Telegram**, **Zalo** (bot Zalo hoặc Zalo cá nhân) hay **WhatsApp**; bạn chọn ai được nói chuyện với MITE. Có thêm Messenger, Zalo OA, Slack, Discord và email.
- **Đội bot và lịch chạy:** việc chạy hằng ngày, quy tắc tự động, phòng nhóm nơi nhiều bot cùng làm một việc.
- **Làm theo mục tiêu:** MITE mở được các màn hình của MiteClaw, điền mẫu và bấm nút giúp bạn; nút lưu hay gửi vẫn hỏi bạn trước. Chỉ cho MITE một lần, MITE làm lại được.

### Theo công việc của bạn

Lần đầu mở app, bạn chọn vai (Cá nhân, Giáo viên, Kinh doanh hoặc Nông hộ / HTX); việc đầu tiên của MITE và các màn hình đi theo vai đó, và đổi được sau. Chọn vai nào thì mọi mảng dưới đây vẫn có trong app.

| Vai | MITE giúp gì |
| --- | --- |
| Cá nhân | Mục tiêu và chỉ số, sổ thu chi trong chat, hẹn họp, nhắc việc, dự án có trí nhớ |
| Giáo viên | Giáo án, đề thi và ngân hàng câu hỏi, chấm theo tiêu chí, trợ lý lớp, slide và video bài giảng, hồ sơ trường |
| Cửa hàng / hộ kinh doanh | Hàng hoá, tồn kho, bán tại quầy và đơn hàng, VietQR, sổ hộ kinh doanh, hoá đơn điện tử qua nhà cung cấp của bạn, đồng bộ Shopee và TikTok Shop, cửa sổ live bán hàng |
| Lưu trú | Phòng/căn, gom tin nhắn khách từ nhiều trang về một chỗ, đối soát sao kê |
| Doanh nghiệp | CRM, bán hàng và bán sỉ qua chat, mua hàng, sản xuất, xuất khẩu, bảng kê cho phần mềm kế toán, Marketing Studio |
| Nông hộ / HTX | Nhật ký canh tác qua Zalo, bàn cán bộ HTX, cảnh báo thời gian cách ly thuốc, tự đánh giá VietGAP, hồ sơ EUDR / GeoJSON TRACES |
| Tổ chức | Hồ sơ công ty và phòng ban, nhiều người dùng có vai và người duyệt (chế độ máy chủ), không gian làm việc chung |

Đấu trường (Arena), Văn phòng 3D, các ứng dụng Thế giới và avatar 3D của MITE đang thử nghiệm và ẩn sẵn; bật **Hiện các mảng thử nghiệm** trong Cài đặt để xem.

---

## Tải và cài đặt (Windows)

1. Mở **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** và tải hai tệp:
   - `MiteClaw-Setup-<phiên bản>.exe`: bộ cài;
   - `MiteClaw-Setup-<phiên bản>.exe.sha256`: mã kiểm tra của bộ cài.
2. **Kiểm tra tệp** trước khi chạy. Mở PowerShell trong thư mục Downloads và gõ:

   ```powershell
   Get-FileHash .\MiteClaw-Setup-*.exe -Algorithm SHA256
   ```

   Dòng `Hash` in ra phải giống chữ đầu tiên trong tệp `.sha256`. Nếu khác, hãy xoá tệp và tải lại.
3. **Chạy bộ cài.** Bộ cài chưa có chữ ký số, nên Windows SmartScreen có thể báo "Windows đã bảo vệ PC của bạn". Bấm **Thông tin thêm → Vẫn chạy**, nhưng chỉ khi mã kiểm tra đã khớp.
4. Mở **MiteClaw** từ menu Start. Lần đầu: chọn vai, mở **Agent của tôi** và nối AI (xem dưới), rồi nếu muốn thì nối Telegram hay Zalo ở *Thiết lập → Kết nối* và xác nhận bạn là chủ.

| Hệ điều hành | Tình trạng |
| --- | --- |
| Windows 10 / 11 (64-bit) | ✅ `MiteClaw-Setup-<phiên bản>.exe` |
| Linux x86-64 | 🧪 Thử nghiệm: `miteclaw-desktop-linux-amd64.AppImage` hoặc `.tar.gz` (xem dưới) |
| macOS | Chưa có |

### Linux (thử nghiệm)

Bản Linux mới thử trên Ubuntu sạch (22.04, 24.04, 26.04) với màn hình ảo, chưa thử trên máy có màn hình thật, và chưa ký số. Tải tệp `.AppImage` (hoặc `.tar.gz`) cùng tệp `.sha256` cùng tên, rồi:

```bash
sha256sum -c miteclaw-desktop-linux-amd64.AppImage.sha256   # phải in "OK"
sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0 libfuse2     # Ubuntu 24.04: libfuse2t64
chmod +x miteclaw-desktop-linux-amd64.AppImage
./miteclaw-desktop-linux-amd64.AppImage
```

Bản `.tar.gz`: giải nén rồi chạy `./miteclaw-desktop`. Dữ liệu nằm ở `~/.miteclaw`. Bản Linux **không có** gói dựng video (VE Runtime), khay hệ thống, Khám máy và công cụ đọc cửa sổ ngoài app; Zalo cá nhân và lớp học tương tác cần bạn tự cài Node.js LTS. Khi có bản mới, tải tệp Linux mới ở trang Releases rồi thay tệp cũ (bộ cài `.exe` chỉ dành cho Windows).

Chỉ tải MiteClaw từ trang này hoặc từ [miteclaw.com/download](https://miteclaw.com/download).

**Cập nhật:** MiteClaw báo khi có bản mới. Tải bộ cài mới và chạy: bộ cài tự đóng MiteClaw nếu app đang mở và giữ nguyên dữ liệu của bạn.
**Dữ liệu của bạn** nằm ở `%USERPROFILE%\.miteclaw`. Gỡ app trong *Cài đặt → Ứng dụng* không xoá thư mục này; muốn xoá hết thì tự xoá thư mục đó.

---

## Nối AI

- **Khoá của bạn:** Google Gemini, Groq, OpenAI, Anthropic Claude, DeepSeek, OpenRouter, xAI và các nhà cung cấp khác. Khoá Gemini hay Groq miễn phí là đủ để bắt đầu.
- **Trên máy:** app tự tìm Ollama, llama.cpp hay LM Studio, nên MITE làm việc được mà không cần khoá trên mạng.
- **MiteClaw AI:** không cần tự lấy khoá. Hạn mức tính bằng **credit** (1.000 credit ≈ 1 USD; một việc trung bình tốn khoảng 5 credit; việc khó hoặc model mạnh tốn nhiều hơn). Có sẵn trong Pro, Premium và bản dùng thử, hoặc mua riêng gói MiteClaw AI. Yêu cầu đi qua máy chủ chuyển tiếp của MiteClaw tới Anthropic ở Mỹ; máy chủ này chỉ giữ số lượt dùng, không giữ nội dung. Hết credit, app chuyển sang nguồn AI khác của bạn và không tính thêm tiền.

## Dữ liệu của bạn đi đâu

Cuộc trò chuyện, bộ nhớ và tệp làm việc nằm trên máy bạn. Nội dung chỉ ra khỏi máy cho những gì bạn tự cài: nhà cung cấp AI (hoặc MiteClaw AI), kênh chat, tìm kiếm web, hay không gian làm việc của tổ chức do chính tổ chức sở hữu. Dùng model chạy trên máy thì phần AI ở lại trên máy. Xem [Chính sách quyền riêng tư](https://miteclaw.com/privacy).

---

## Miễn phí và trả phí

**Miễn phí, trong các giới hạn sau:**

- **Một người trên một máy:** MITE với khoá AI của bạn hoặc model chạy trên máy: trò chuyện, làm tệp, nghiên cứu, thẻ duyệt, nhắn việc từ điện thoại; kèm một hạn mức MiteClaw AI miễn phí nhỏ mỗi tháng.
- **Phần cá nhân của từng mảng:** lớp của chính giáo viên (Giáo dục), ruộng vườn của chính nông hộ (Nông nghiệp), hồ sơ công ty trên một máy, Nghiên cứu.
- **Cửa hàng:** 1 cửa hàng, chủ và 1 nhân viên: bán tại quầy, kho, đơn, khách, báo cáo, VietQR, sổ hộ kinh doanh, hoá đơn điện tử.
- **Lưu trú:** tới 3 phòng/căn, chủ máy dùng một mình.
- **Chế độ máy chủ:** chủ và thêm 1 tài khoản đăng nhập.
- **Tin nhắn cho khách:** MITE soạn, bạn tự gửi; để máy tự gửi là phần trả phí.
- **Trình duyệt của MITE:** mỗi bước gõ hay bấm đều hỏi bạn trước, tối đa 10 lần mỗi ngày.
- Dữ liệu của bạn không bao giờ bị khoá; sổ thuế và hoá đơn điện tử không bao giờ cần gói.

**Gói cho một người:**

| | Go | Pro | Premium |
| --- | --- | --- | --- |
| Marketing Studio đăng bài, lên lịch, tự đăng; Studio dựng video; việc tự gửi hay tự đăng; máy tự gửi tin ở các mảng bán hàng | ✅ (dựng video trên máy chủ: 10 lượt/tháng) | ✅ | ✅ |
| MiteClaw AI | ➖ dùng khoá riêng, model trên máy, hoặc mua thêm gói MiteClaw AI | 5.000 credit/tháng | 8.000 credit/tháng |
| Gói Cửa hàng 1 cửa hàng, gói Lưu trú tới 10 phòng/căn | ➖ | ➖ | ✅ |
| Số máy | 1 | 2 | 3 |

**Gói khác:**

- **Gói Cửa hàng** (theo cửa hàng, trả theo năm): thêm nhân viên, đồng bộ Shopee và TikTok Shop, tin máy tự gửi cho khách và ZNS.
- **Gói Lưu trú** (theo phòng/căn, trả theo năm): thêm phòng, nhân viên, phần chủ nhà và đối soát sao kê.
- **Gói tổ chức** (trả theo năm): trường học, hợp tác xã nông nghiệp, doanh nghiệp thu mua / xuất khẩu nông sản, công ty nhiều người dùng; có hoặc không kèm MiteClaw AI.
- **Gói MiteClaw AI** mua thêm: 3.000 credit/tháng; chỉ mở MiteClaw AI.

**Dùng thử:** xác minh email để dùng toàn bộ Premium trong 7 ngày, kèm 1.000 credit, mỗi email và mỗi máy một lần (tối đa 10 lượt đăng hay gửi mỗi ngày). Hết gói hay hết dùng thử, app quay về phần miễn phí; không xoá gì.

Giá và chi tiết: **[miteclaw.com/bang-gia](https://miteclaw.com/bang-gia)**.

---

## Cấu hình cần có

- Windows 10 hoặc 11, 64-bit.
- Microsoft Edge WebView2 Runtime (Windows hiện nay đã có sẵn).
- Nên có 8 GB RAM (tối thiểu 4 GB; 16 GB nếu chạy model trên máy).
- Khoảng 1 GB ổ đĩa trống cho app (≈ 400 MB) và dữ liệu; model chạy trên máy và video cần thêm.
- Ngôn ngữ của app: English, Tiếng Việt, Español, Bahasa Indonesia, 日本語, 한국어, ไทย, 中文.
- Một số tính năng cần công cụ bạn tự cài, và app sẽ báo: ví dụ FFmpeg cho video bài giảng, `cloudflared` cho địa chỉ công khai của WhatsApp và Messenger.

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
- **[Studio](https://studio.miteclaw.com)**: tạo avatar 3D cho trợ lý.
- **[Marketplace](https://market.miteclaw.com)**: tìm kỹ năng cho trợ lý.
- **[Arena](https://arena.miteclaw.com)**: nơi các trợ lý thi đấu và xếp hạng (beta có kiểm soát).

---

## Giấy phép và điều khoản

MiteClaw Desktop là phần mềm mã nguồn đóng. Đọc [Thỏa thuận cấp phép người dùng cuối (EULA)](LICENSE).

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
