# MiteClaw Desktop

**Tiếng Việt** · [English](#english)

Trợ lý AI chạy trên máy tính của bạn: trò chuyện, tự động hoá công việc, Giáo dục, Nông nghiệp, kênh nhắn tin và nhiều hơn nữa. Dữ liệu lưu trên máy theo cấu hình bạn chọn (local-first).

Repo này là **nơi phát hành và tiếp nhận phản hồi** của MiteClaw Desktop. Mã nguồn không nằm ở đây: MiteClaw Desktop là phần mềm miễn phí, đóng mã nguồn, dùng theo [Thoả thuận giấy phép người dùng cuối (EULA)](LICENSE).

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

Chỉ tải MiteClaw từ trang này hoặc từ [miteclaw.com](https://miteclaw.com). Nếu Windows SmartScreen hoặc macOS Gatekeeper cảnh báo, chỉ tiếp tục khi checksum khớp.

## Báo lỗi, đề xuất chức năng

- **[Báo lỗi](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml)**: ghi phiên bản (góc dưới thanh bên trái của app), màn hình đang dùng và các bước gặp lỗi.
- **[Đề xuất chức năng](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml)**: mô tả việc bạn muốn làm được.
- Trước khi gửi, hãy tìm xem đã có ai báo chưa và bấm 👍 vào vấn đề đó.

> **Đây là trang công khai.** Không dán API key, mật khẩu, mã ghép đôi, nội dung trò chuyện, thông tin học sinh, phụ huynh, nông hộ hay khách hàng. Che những phần đó trong ảnh chụp màn hình.

Không có tài khoản GitHub? Gửi e-mail tới **support@miteclaw.com**.

## Bảo mật

Lỗ hổng bảo mật: **không** mở issue công khai. Xem [SECURITY.md](SECURITY.md).

## Liên kết

[miteclaw.com](https://miteclaw.com) · [Quyền riêng tư](https://miteclaw.com/privacy) · [Điều khoản](https://miteclaw.com/terms) · [EULA](LICENSE) · support@miteclaw.com

---

<a id="english"></a>

## English

An AI assistant that runs on your computer: chat, task automation, Education, Agriculture, messaging channels and more. Your data stays on the device according to your settings (local-first).

This repository is where **MiteClaw Desktop is released and where feedback is collected**. The source code is not here: MiteClaw Desktop is closed-source freeware under the [End-User License Agreement (EULA)](LICENSE).

**Download:** open **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** and pick the file for your system (table above). Verify it against `SHA256SUMS` or the `.sha256` next to it before running. Download MiteClaw only from this page or from [miteclaw.com](https://miteclaw.com).

**Report a bug or request a feature:** use the [bug form](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml) or the [feature form](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml). Include the version shown at the bottom of the app's sidebar. Search first and 👍 an existing issue instead of opening a duplicate. **This page is public:** never paste API keys, passwords, pairing codes, chat content, or data about students, parents, farmers or customers. No GitHub account? Write to **support@miteclaw.com**.

**Security:** do not open a public issue for a vulnerability; see [SECURITY.md](SECURITY.md).
