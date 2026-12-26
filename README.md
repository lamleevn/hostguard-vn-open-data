# HostGuard VN — Open Data

Kho lưu trữ mở, miễn phí và công khai của cộng đồng **HostGuard VN** (Vietnam Airbnb Hosts): sao lưu hồ sơ cảnh báo, tóm tắt sự việc và ảnh bằng chứng, phòng trường hợp bài đăng gốc trên Facebook bị xóa hoặc hạn chế truy cập.

An open, free, public archive for the **HostGuard VN** community (Vietnam Airbnb Hosts): case records, incident summaries, and evidence images, kept in case the original Facebook posts are deleted or become inaccessible.

**Repository:** [github.com/lamleevn/hostguard-vn-open-data](https://github.com/lamleevn/hostguard-vn-open-data)

---

## Tiếng Việt

### Mục đích

HostGuard VN thu thập các ca do host chia sẻ trong cộng đồng (đặc biệt nhóm [Vietnam Airbnb Hosts Community](https://www.facebook.com/groups/718436558362980)) để các chủ nhà khác có thể tra cứu, đối chiếu và cảnh giác. Kho GitHub này là bản sao lưu **open-source**: ai cũng xem được, sao chép được và đóng góp thêm ca mới.

Đây **không** phải kết luận pháp lý hay cáo buộc đã được tòa án hoặc Airbnb xác nhận. Mỗi hồ sơ phản ánh nội dung đã được host đăng tải kèm bằng chứng hiện có.

### Cấu trúc dữ liệu

```text
cases/
  case-001-saison/
    README.md          # Tóm tắt song ngữ + ảnh xem trực tiếp trên GitHub
    case.json          # Bản ghi máy-đọc được (schema bên dưới)
    evidence/          # Ảnh hồ sơ và ảnh bài viết gốc
```

Mỗi ca nằm trong một thư mục `cases/case-NNN-ten/`, gồm:

| Trường trong `case.json` | Ý nghĩa |
| --- | --- |
| `id` | Mã ca, ví dụ `case-001-saison` |
| `guest_name`, `age`, `nationality`, `location_from` | Thông tin khách (age có thể `null` nếu chưa rõ) |
| `airbnb_stats` | Số chuyến đi, đánh giá, năm hoạt động trên hồ sơ Airbnb |
| `alert_area` | Khu vực cảnh báo |
| `reasons` / `reasons_en` | Nhãn lý do (tiếng Việt / English) |
| `posted_at` | Thời điểm bài đăng nguồn (`YYYY-MM-DDTHH:MM:SS+07:00`) |
| `source_group`, `source_author`, `source_url` | Nguồn gốc bài viết |
| `summary_vi`, `summary_en` | Tóm tắt sự kiện |
| `original_post_excerpt` | Nguyên văn (hoặc bản chép lại) bài đăng |
| `evidence_files` | Danh sách tệp bằng chứng, mô tả và SHA-256 |

### Cách đóng góp

Mọi người đều có thể bổ sung ca mới hoặc sửa thông tin chưa chính xác:

1. **[Mở một Issue](https://github.com/lamleevn/hostguard-vn-open-data/issues/new)** — mô tả sự việc, khu vực, lý do cảnh báo, đường dẫn nguồn (nếu còn) và đính kèm ảnh bằng chứng (ảnh hồ sơ, ảnh bài viết, ảnh hiện trường nếu host cung cấp).
2. **Gửi Pull Request** — tạo thư mục `cases/case-NNN-ten/` theo đúng cấu trúc trên, điền `case.json`, viết `README.md` song ngữ và đặt ảnh trong `evidence/`. Dùng số thứ tự tiếp theo (sau `001`, `002`, …).

Khi đóng góp, vui lòng:

- Chỉ ghi những gì có trong tư liệu; đừng suy diễn hoặc thêm chi tiết không có bằng chứng.
- Không đăng số hộ chiếu, số điện thoại, email, địa chỉ nhà riêng, hay thông tin thanh toán.
- Ghi rõ nguồn (nhóm, tác giả bài, URL, thời gian).
- Giữ ảnh bằng chứng rõ, chưa chỉnh sửa nội dung (cắt khung / làm mờ thông tin nhạy cảm thì được).

### Quyền riêng tư và nguồn tham khảo

- Dữ liệu trong kho này được **sao lưu từ bài viết đã chia sẻ trong cộng đồng host**, nhằm mục đích cảnh báo đồng nghiệp và lưu trữ khi nguồn gốc bị xóa.
- Ảnh đại diện, tên hồ sơ Airbnb và nội dung bài viết thuộc về nguồn gốc tương ứng (chủ bài, nền tảng, người dùng). Kho này chỉ lưu bản tham chiếu / bằng chứng, không tuyên bố sở hữu những tài sản đó.
- **Không** dùng kho này để quấy rối, doxxing, mạo danh, hoặc xử lý ngoài vòng pháp luật.
- Nếu bạn là người xuất hiện trong một hồ sơ và muốn đính chính, bổ sung ngữ cảnh hoặc yêu cầu xem xét, hãy [mở Issue](https://github.com/lamleevn/hostguard-vn-open-data/issues/new) với tiêu đề rõ ràng. Ban quản trị / maintainer sẽ xem xét từng trường hợp.
- Xem thêm [LICENSE](LICENSE) (CC BY 4.0 cho văn bản và schema; bằng chứng giữ nguyên ghi nhận nguồn gốc).

---

## English

### Purpose

HostGuard VN collects host-reported cases from the community (especially the [Vietnam Airbnb Hosts Community](https://www.facebook.com/groups/718436558362980) Facebook group) so other hosts can search, compare, and stay alert. This GitHub repository is an **open-source backup**: anyone can view, copy, and contribute new cases.

This is **not** a legal finding or a determination confirmed by a court or by Airbnb. Each record reflects what a host posted, together with the evidence on file.

### Data layout

Each case lives in `cases/case-NNN-name/` with a bilingual `README.md` (images render on GitHub), a machine-readable `case.json`, and an `evidence/` folder. See the field table in the Vietnamese section above; `summary_en` and `reasons_en` are the English counterparts.

### How to contribute

1. **[Open an Issue](https://github.com/lamleevn/hostguard-vn-open-data/issues/new)** with a description, alert area, reasons, source link (if still available), and evidence images.
2. **Send a Pull Request** adding `cases/case-NNN-name/` with the same structure, bilingual README, `case.json`, and files under `evidence/`. Use the next available case number.

Please record only what the source materials support; do not invent details. Do not publish passport numbers, phone numbers, emails, home addresses, or payment data. Cite the source (group, author, URL, timestamp). Keep evidence images intact, aside from cropping or redacting sensitive details.

### Privacy and sources

- Records here are **backed up from posts already shared in a hosts community**, to warn peers and preserve evidence if the original post disappears.
- Profile photos, Airbnb profile names, and post text remain attributed to their original sources. This archive stores reference copies / evidence only.
- **Do not** use this archive to harass, dox, impersonate, or take extra-legal action against anyone.
- If you appear in a case and want a correction, added context, or a review, [open an Issue](https://github.com/lamleevn/hostguard-vn-open-data/issues/new). Maintainers will review each request.
- See [LICENSE](LICENSE) (CC BY 4.0 for text and schema; evidence remains attributed to original sources).

---

## Cases / Danh sách hồ sơ

| ID | Guest | Area | Reasons | Posted (UTC+7) | Link |
| --- | --- | --- | --- | --- | --- |
| case-001-saison | Saison (Canada) | TP. Hồ Chí Minh | Nghi vấn đòi hoàn tiền; Quá hạn visa | 2026-12-01 19:35 | [Open case](cases/case-001-saison/) |
| case-002-christopher | Christopher (họ bị che / surname redacted) | Chưa nêu thành phố | Nghi vấn đòi hoàn tiền | 2026-12-02 10:35 (nhãn hiển thị) | [Open case](cases/case-002-christopher/) |
| case-003-phan-hoa-kalman-tibor | Phan Hoa (Việt Nam) & Kalman Tibor (Hungary, 1977) | Đà Nẵng | Gây rối/Ồn ào | 2026-12-22 13:18 | [Open case](cases/case-003-phan-hoa-kalman-tibor/) |
| case-004-alex-holland | Alex (Alexander Peter Holland, United Kingdom, 1979) | Sơn Trà, Đà Nẵng | Phá hoại tài sản; Gây rối/Ồn ào | 2026-12-20 22:59 | [Open case](cases/case-004-alex-holland/) |
| case-005-le-wei | 乐为 (nói Tiếng Trung / speaks Chinese) | Chưa nêu thành phố; tem hồ sơ: Vũng Tàu & TP. Hồ Chí Minh (12/2026) | Nghi vấn đòi hoàn tiền; Khác | 2026-12-25 09:21 | [Open case](cases/case-005-le-wei/) |
