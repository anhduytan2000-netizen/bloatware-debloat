# Gỡ app rác Windows (Bloatware)

Script PowerShell gỡ các ứng dụng cài sẵn ít dùng trên Windows 10/11 (tin tức, thời tiết, game, Skype, Teams cá nhân, Xbox, Copilot...) và tắt tính năng Windows tự gợi ý, tự cài lại app quảng cáo.

## Cách dùng nhanh

1. Bấm **Start**, gõ `PowerShell`, chuột phải **Windows PowerShell** rồi chọn **Run as administrator**.
2. Dán lệnh sau rồi bấm **Enter**:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/xo-bloatware-/main/apprac" | iex
```

3. Đợi script chạy xong, rồi **khởi động lại máy**.

## Cách dùng an toàn hơn (tải về, đọc trước, rồi mới chạy)

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/xo-bloatware-/main/apprac" | Out-File "$env:TEMP\apprac.ps1" -Encoding utf8
notepad "$env:TEMP\apprac.ps1"
powershell -ExecutionPolicy Bypass -File "$env:TEMP\apprac.ps1"
```

## Script làm những gì

| Bước | Việc làm |
|------|----------|
| 1 | Tạo điểm khôi phục hệ thống (System Restore) để quay lại nếu gỡ nhầm |
| 2 | Gỡ các ứng dụng trong danh sách, cho mọi tài khoản, và gỡ cả bản cài sẵn để tài khoản mới không bị cài lại |
| 3 | Tắt tính năng tự cài app gợi ý và quảng cáo trên Start Menu |
| 4 | Báo cáo số app đã gỡ, lỗi, không có sẵn, và lưu nhật ký ra Desktop (`gobloatware-log.txt`) |

## Danh sách ứng dụng bị gỡ

- **Tin tức, thời tiết, tài chính:** Bing News, Weather, Finance, Sports, Bing Search
- **Hỗ trợ, phản hồi:** Get Help, Tips, Feedback Hub, Quick Assist
- **Office, liên lạc:** Microsoft 365 (quảng cáo), OneNote bản Store, Outlook mới, People, Skype, Teams cá nhân, Liên kết điện thoại
- **Giải trí:** Groove Music, Phim & TV, Clipchamp, Solitaire
- **3D, thực tế ảo:** 3D Builder, 3D Viewer, Print 3D, Mixed Reality
- **Tiện ích ít dùng:** Bản đồ, To Do, Cortana, Power Automate, Sticky Notes, Báo thức, Ghi âm, Snipping Tool bản Store, Mobile Plans, Ví Microsoft, Dev Home, Copilot
- **Xbox:** các ứng dụng Xbox, Xbox app, Game Bar
- **App bên thứ ba cài sẵn:** Candy Crush, TikTok, Disney+, Spotify, Netflix, Facebook, Instagram, Twitter/X, LinkedIn, Amazon, Hulu, McAfee dùng thử, Dolby

## Script KHÔNG gỡ

Microsoft Store, Máy tính (Calculator), Ảnh (Photos), Notepad, Paint, Windows Terminal, Microsoft Edge, Windows Security, OneDrive và các thành phần hệ thống.

## Lưu ý quan trọng

- **Bắt buộc chạy bằng quyền Administrator.** Không có quyền này script sẽ báo lỗi và dừng.
- **Script gỡ luôn, không hỏi lại.** Hãy đọc danh sách ở trên. Nếu đang dùng app nào (Snipping Tool, Sticky Notes, Báo thức, Ghi âm, Copilot, Xbox...) thì xóa dòng đó trong file trước khi chạy.
- **Xbox:** gỡ sẽ mất Xbox app và Game Bar. Không nên gỡ nếu bạn chơi game trên Windows hoặc dùng Game Pass.
- **Điểm khôi phục** chỉ tạo được 1 lần mỗi 24 giờ và cần bật System Restore. Nếu không tạo được, script vẫn chạy tiếp.
- **Tài khoản mới tạo sau này** sẽ không bị cài lại các app đã gỡ, vì script gỡ cả bản cài sẵn (provisioned package).
- **Nên khởi động lại máy** sau khi chạy xong.
- Một số bản Windows (như **IoT Enterprise LTSC**) vốn có rất ít app cài sẵn nên script có thể báo "không có sẵn" nhiều mục. Đó là bình thường.
- Sau các bản cập nhật lớn của Windows, một số app có thể quay lại. Chạy lại script là được.
- Script chỉ làm việc trên chính máy của bạn, không gửi dữ liệu đi đâu. Hãy bấm vào file `apprac` để đọc code trước khi chạy.

## Cài lại app đã gỡ

- **Từ Microsoft Store:** mở Store, tìm tên app rồi bấm Cài đặt.
- **Bằng dòng lệnh** (ví dụ cài lại Máy tính, Sticky Notes):

```powershell
winget install "Microsoft Sticky Notes" --source msstore
```

- **Cài lại toàn bộ app mặc định của Windows** (dùng khi gỡ nhầm nhiều):

```powershell
Get-AppxPackage -AllUsers | ForEach-Object { Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml" }
```

- **Quay lại bằng điểm khôi phục:** Start gõ `Create a restore point` → **System Restore** → chọn điểm "Truoc khi go bloatware".

## Bật lại gợi ý và quảng cáo (nếu muốn)

```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\CloudContent" -Name "DisableWindowsConsumerFeatures"
```

## Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|-----|------------|
| 404: Not Found | Sai tên repo/file hoặc file chưa commit. Lưu ý tên repo là `xo-bloatware-` (có dấu `-` ở cuối) |
| Chữ tiếng Việt bị lỗi font | Dùng Windows Terminal hoặc chạy `chcp 65001` trước, hoặc dùng cách tải về ở trên |
| Script chạy ra kết quả cũ | GitHub còn cache, đợi 1 đến 5 phút hoặc thêm `?$(Get-Random)` vào cuối link |
| Báo "Hãy mở PowerShell bằng quyền Administrator" | Đóng cửa sổ, mở lại bằng Run as administrator |
| Một số app "Không gỡ được" | App hệ thống hoặc đang chạy. Khởi động lại máy rồi chạy lại |

## Miễn trừ trách nhiệm

Script được chia sẻ để tham khảo và sử dụng cá nhân. Bạn tự chịu trách nhiệm khi chạy. Hãy đọc code, giữ lại những app mình cần và sao lưu dữ liệu quan trọng trước khi chạy.
