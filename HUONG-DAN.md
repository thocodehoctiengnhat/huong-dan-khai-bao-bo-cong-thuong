# Thông báo website với Bộ Công Thương — quy trình cho Claude

Tài liệu này để một phiên Claude (Claude Code hoặc tương đương, có quyền đọc và sửa mã nguồn) đọc rồi tự làm bộ hồ sơ "thông báo website thương mại điện tử bán hàng" trên online.gov.vn cho website đang mở. Nó dùng cho mọi website có thu tiền trực tuyến: bán hàng online, bán gói dịch vụ, hoặc nâng cấp tài khoản trả phí.

Quy trình và các mẫu chữ lấy từ một bộ hồ sơ đã khai báo thành công cho 3 website thực tế (11/2026 – 12/2026). Cả ba đều bán dịch vụ số; phần dành cho website bán hàng vật lý là suy ra từ cùng khung đó, chưa qua hồ sơ thật.

**Cách dùng (cho người):** mở Claude ở thư mục mã nguồn website, đặt tài liệu này ở nơi Claude đọc được, rồi nhắn:

```
Đọc file <đường dẫn>/HUONG-DAN.md và làm hồ sơ thông báo Bộ Công Thương cho website này.
```

> Nội dung pháp lý ở đây là kinh nghiệm thực tế, không phải tư vấn pháp luật. Số điều và tên nghị định phải đối chiếu với văn bản đang có hiệu lực lúc nộp và với yêu cầu trong thông báo trả hồ sơ (nếu có).

---

## Nguyên tắc cho Claude

1. **Không bịa thông tin pháp lý và số liệu.** Tên chủ thể, địa chỉ, mã số thuế, số tài khoản, giá, thời hạn cam kết: lấy từ mã nguồn nếu đã có, còn thiếu thì hỏi người dùng. Không điền giá trị giả để "cho xong".
2. **Khảo sát trước, làm sau.** Trang nào đã có thì bổ sung, không tạo trang trùng. Theo đúng framework, style, cách đặt route và i18n sẵn có của site; không thêm thư viện.
3. **Hỏi gom một lần.** Sau khi khảo sát, liệt kê mọi thông tin còn thiếu trong một lượt hỏi.
4. **Không tự deploy, không tự nộp hồ sơ.** Deploy và nhập form trên online.gov.vn là việc của người dùng. Claude dừng lại, báo rõ đang chờ gì.
5. **Tiêu đề trang trùng tên gọi trong form và nghị định.** Nội dung có nhưng nằm dưới tên khác vẫn bị coi là thiếu.
6. **Mục không áp dụng vẫn có trang riêng**, nói rõ "không áp dụng" và vì sao.
7. Báo cáo trung thực: bước nào chưa làm được, file nào chưa kiểm, nói thẳng.

## Kết quả phải giao

Trong mã nguồn:

- Footer doanh nghiệp trên trang chủ và mọi trang chính sách.
- 12 trang chính sách công khai (8 trang chính + 4 trang bổ sung), có trong danh sách link dùng chung, sitemap, và danh sách trang không cần đăng nhập.

Trong thư mục `~/Downloads/bct-<tên-site>/`:

| File | Nội dung |
|---|---|
| `1-…pdf` đến `12-…pdf` | Mỗi trang chính sách một PDF, in từ website thật |
| `logo.png` | Logo hiện hành, vuông 1024×1024 |
| `NOI-DUNG-DAN-VAO-FORM.md` | Chữ dán vào từng ô của form |
| `HUONG-DAN-NHAP-FORM.md` | Các bước người dùng tự nhập trên online.gov.vn, ô nào dán gì, đính file nào |

## Bước 0. Khảo sát mã nguồn và xác định loại website

Tìm trong mã nguồn rồi ghi lại cho mình:

- Framework, cách định nghĩa route, khung layout, nơi đặt footer, cách render (cần HTML có chữ sẵn từ server hoặc lúc build).
- Các trang chính sách đã có (privacy, terms, refund, payment…) và nội dung của chúng.
- Trang mua hàng / bảng giá / nâng cấp tài khoản: giá từng gói hoặc cách tính giá, có tự gia hạn không.
- Luồng thanh toán: cổng thanh toán, chuyển khoản, số tài khoản, tên chủ tài khoản.
- Kênh hỗ trợ: chat, hotline, email, fanpage.
- Thông tin chủ thể đã xuất hiện ở đâu đó (trang giới thiệu, hoá đơn, email mẫu).
- Sitemap, danh sách route công khai, middleware chặn đăng nhập, hộp thoại tự bật (chọn ngôn ngữ, quảng cáo app, cookie).
- File logo đang thực sự hiện trên web.

Xác định loại website, vì nội dung vài trang khác nhau:

| Loại | Dấu hiệu | Cách làm |
|---|---|---|
| **A. Dịch vụ số** | Gói học, phần mềm, nâng cấp tài khoản, nội dung số; không giao hàng | Làm đúng như tài liệu; các trang giao hàng, livestream, ưu tiên hiển thị viết "không áp dụng" |
| **B. Bán hàng vật lý của chính mình** | Có giỏ hàng, địa chỉ nhận, phí ship | Trang giao hàng, đổi trả, hoàn tiền phải là chính sách thật; xem ghi chú loại B ở Bước 3 và 4 |
| **C. Sàn có người bán bên thứ ba** | Nhiều người bán đăng sản phẩm | **Dừng.** Thủ tục và nghĩa vụ của sàn khác thông báo website bán hàng; tài liệu này không phủ. Báo người dùng |

Nếu không chắc loại nào, hỏi người dùng.

## Bước 1. Thu thông tin chủ thể

Điền từ mã nguồn những gì đã có, hỏi người dùng phần còn lại trong một lượt:

- Tên đầy đủ trên giấy đăng ký kinh doanh (hộ kinh doanh hoặc công ty), đúng từng chữ.
- Địa chỉ trụ sở theo giấy đăng ký.
- Mã số thuế hoặc mã số hộ kinh doanh.
- Số điện thoại và email liên hệ.
- Tên website, tên miền, mô tả hàng hoá hoặc dịch vụ trong một câu.
- Bảng giá hiện hành (hoặc nguyên tắc giá nếu có nhiều sản phẩm) và nơi niêm yết trên web.
- Cách nhận tiền: cổng thanh toán, ngân hàng, số tài khoản, tên chủ tài khoản.
- Kênh hỗ trợ và giờ trực.
- Các cam kết thời hạn mà chủ site chắc chắn làm được. Gợi ý từ bộ hồ sơ mẫu: xác nhận khiếu nại trong 24 giờ làm việc, phản hồi 3–7 ngày làm việc, hoàn tiền tối đa 7 ngày làm việc, báo trước 30 ngày khi ngừng dịch vụ. Đưa gợi ý này cho người dùng chọn, không tự áp.
- Loại B thêm: khu vực giao hàng, đơn vị vận chuyển, phí và thời gian giao, điều kiện và thời hạn đổi trả, ai chịu phí đổi trả, chính sách bảo hành.

Nhắc người dùng một điều: tài khoản nhận tiền nên đứng tên đúng chủ thể đăng ký. Nhận tiền vào tài khoản cá nhân khác tên là điểm dễ bị hỏi.

## Bước 2. Footer doanh nghiệp

Người thẩm định mở từng link, và PDF cũng phải có footer, nên footer phải hiện ở trang chủ và mọi trang chính sách.

- Tạo một file hằng số (ví dụ `business-info`) chứa tên, địa chỉ, mã số thuế, điện thoại, email. Mọi nơi khác đọc từ đây.
- Tạo một mảng link chính sách dùng chung (ví dụ `LEGAL_LINKS`); footer, sitemap và trang giới thiệu cùng đọc mảng này.
- Footer gồm: logo + thông tin doanh nghiệp; cột Chính sách; cột mua hàng / hỗ trợ / mạng xã hội; cột tải app nếu có.
- Bố cục đã dùng ổn: lưới `1.4fr 1.8fr 0.8fr auto`, cột Chính sách chia hai cột con vì có hơn mười link.
- Nếu footer bị ẩn bằng CSS print thì script in PDF ở Bước 6 phải ép media `screen`.
- Site có khung trang cao cố định với vùng cuộn riêng: đặt footer bên trong vùng cuộn, không đặt ở layout ngoài.

## Bước 3. Tám trang chính sách

Form có 8 mục nội dung; mỗi mục cần một trang công khai và một PDF. Đường dẫn gợi ý, site đã có trang tương đương thì giữ đường dẫn cũ:

| # | Mục trên form | Đường dẫn | Tên file PDF |
|---|---|---|---|
| 1 | Chính sách bảo mật | `/privacy` | `1-chinh-sach-bao-mat.pdf` |
| 2 | Tiếp nhận và giải quyết phản ánh, yêu cầu, khiếu nại | `/complaint-policy` | `2-giai-quyet-khieu-nai.pdf` |
| 3 | Chính sách giá | `/pricing-policy` | `3-chinh-sach-gia.pdf` |
| 4 | Chính sách về thanh toán | `/payment-policy` | `4-thanh-toan-hoan-tien.pdf` |
| 5 | Điều kiện hoặc hạn chế trong việc cung cấp hàng hoá, dịch vụ | `/service-conditions` | `5-dieu-kien-cung-cap-dich-vu.pdf` |
| 6 | Cung cấp dịch vụ, chấm dứt dịch vụ và hoàn tiền (loại B: giao hàng, đổi trả và hoàn tiền) | `/service-policy` | `6-cung-cap-dich-vu-cham-dut-hoan-tien.pdf` |
| 7 | Hình thức hỗ trợ trực tuyến | `/online-support` | `7-ho-tro-truc-tuyen.pdf` |
| 8 | Thông tin khác (điều khoản sử dụng) | `/terms` | `8-dieu-khoan-su-dung.pdf` |

Yêu cầu chung:

- Nội dung đặt trong file dữ liệu riêng (tiêu đề, phụ đề, các mục); mọi trang dùng chung một khung hiển thị; HTML phải có chữ sẵn, không chờ JavaScript.
- Mỗi trang ghi "Cập nhật lần cuối: <ngày>" và có mục Liên hệ.
- Thêm cả 8 link vào mảng link dùng chung, sitemap, và danh sách route công khai.

Nội dung bắt buộc từng trang:

- **`/privacy`**: dữ liệu thu thập, mục đích, thời gian lưu, ai được tiếp cận, quyền của người dùng; mục "Cam kết bảo mật"; mục "Đơn vị thu thập thông tin" ghi đủ tên, địa chỉ, mã số thuế, điện thoại, email.
- **`/complaint-policy`**: kênh tiếp nhận; quy trình theo bước kèm thời hạn xác nhận và phản hồi; hướng xử lý khi không thống nhất được.
- **`/pricing-policy`**: bảng giá thật hoặc nguyên tắc giá và nơi niêm yết; đơn vị VNĐ; đã gồm thuế hay chưa; không phí ẩn; có tự gia hạn không; cách áp dụng khuyến mại.
- **`/payment-policy`**: các cách thanh toán, số tài khoản và chủ tài khoản; không thu tiền mặt (nếu đúng); không hỏi số thẻ, mật khẩu, OTP; cách xử lý chuyển thiếu, thừa, sai nội dung.
- **`/service-conditions`**: ai được dùng, giới hạn tuổi, khu vực phục vụ, trường hợp từ chối hoặc hạn chế cung cấp.
- **`/service-policy`**: loại A — thời gian kích hoạt, thời hạn gói, chấm dứt, điều kiện và thời hạn hoàn tiền. Loại B — xử lý đơn, đổi trả, bảo hành, hoàn tiền (chi tiết giao hàng để ở `/shipping-policy`).
- **`/online-support`**: từng kênh hỗ trợ, giờ trực, thời gian phản hồi.
- **`/terms`**: điều khoản sử dụng đầy đủ; ở Bước 4 sẽ chèn thêm mục quyền và nghĩa vụ.

## Bước 4. Bốn trang bổ sung

Bộ hồ sơ mẫu ban đầu có đủ 8 trang ở Bước 3 nhưng **bị Sở Công Thương trả lại (12/2026) vì thiếu nội dung "Quyền và nghĩa vụ của các bên"** (Điều 6 Nghị định số 248/2026/NĐ-CP ngày 30/6/2026 quy định chi tiết Luật Thương mại điện tử). Điều khoản sử dụng có nói rải rác về trách nhiệm hai bên nhưng không được tính. Cách sửa đã được chấp nhận là làm sẵn cả bốn trang sau ngay từ đầu:

| Trang | Tiêu đề | Căn cứ | Loại A | Loại B | PDF |
|---|---|---|---|---|---|
| `/rights-obligations` | Quyền và nghĩa vụ của các bên | Điều 6 | Hai mục bên dưới + thông tin chủ quản | Như loại A, thêm ý giao hàng, đổi trả | `9-quyen-va-nghia-vu-cac-ben.pdf` |
| `/display-priority` | Chính sách về ưu tiên hiển thị | Điều 11 | Không bán vị trí hiển thị; tiêu chí sắp xếp nội dung | Như loại A nếu không bán vị trí | `10-uu-tien-hien-thi.pdf` |
| `/livestream-policy` | Quy chế hoạt động livestream bán hàng | Điều 12 | Không có livestream bán hàng; sẽ công bố quy chế nếu mở | Có livestream thì viết quy chế thật | `11-livestream-ban-hang.pdf` |
| `/shipping-policy` | Chính sách về giao hàng | Điều 13 | Không có hàng vật lý; cách bàn giao dịch vụ số | Chính sách giao hàng thật | `12-giao-hang.pdf` |

Ngoài tạo trang `/rights-obligations`, **chèn chính hai mục quyền và nghĩa vụ vào `/terms`**, ngay trước mục Liên hệ, rồi đánh lại số thứ tự các mục.

### Mẫu nội dung quyền và nghĩa vụ (website vừa là chủ quản vừa là bên bán duy nhất)

Thay `<TÊN SITE>`; chỉnh từ "dịch vụ" thành "hàng hoá" hoặc "hàng hoá, dịch vụ" cho đúng loại website.

**1. Quyền và nghĩa vụ của `<TÊN SITE>` (chủ quản kiêm nhà cung cấp dịch vụ)**

- Ban hành, công khai và tổ chức thực hiện điều kiện sử dụng, điều kiện giao dịch và các chính sách liên quan trên nền tảng.
- Công khai tiêu chuẩn dịch vụ, quy trình đăng ký và sử dụng dịch vụ; thu phí dịch vụ theo Chính sách giá đã công khai.
- Thông tin đầy đủ về hình thức khuyến mại áp dụng cho người dùng trước khi thanh toán.
- Bảo đảm vận hành nền tảng an toàn, ổn định; áp dụng các biện pháp bảo vệ thông tin cá nhân của người dùng.
- Tiếp nhận, giải quyết phản ánh, yêu cầu, khiếu nại; quy định các trường hợp tạm ngừng, chấm dứt hoặc hạn chế tài khoản; phối hợp và cung cấp thông tin, dữ liệu cho cơ quan nhà nước có thẩm quyền khi được yêu cầu.

**2. Quyền và nghĩa vụ của người dùng**

- Được bảo đảm quyền lợi người tiêu dùng; được cung cấp thông tin đầy đủ, chính xác về dịch vụ và giá.
- Được lựa chọn gói dịch vụ và phương thức thanh toán; được bảo vệ dữ liệu cá nhân; được giải quyết phản ánh, yêu cầu, khiếu nại theo quy định.
- Cung cấp thông tin đăng ký chính xác; thanh toán đầy đủ, đúng hạn; tự chịu trách nhiệm bảo mật tài khoản của mình.
- Tuân thủ pháp luật, điều kiện sử dụng và điều kiện giao dịch của nền tảng; không sử dụng dịch vụ để thực hiện hành vi vi phạm pháp luật hoặc xâm phạm quyền của bên thứ ba.

**3. Thông tin chủ quản nền tảng** — tên, địa chỉ, mã số thuế, điện thoại, email.

Phụ đề trang: "Quyền và nghĩa vụ của chủ quản nền tảng kiêm nhà cung cấp dịch vụ và của người dùng trên `<TÊN SITE>` (`<TÊN MIỀN>`), công khai theo Điều 6 Nghị định số 248/2026/NĐ-CP ngày 30/6/2026 của Chính phủ quy định chi tiết một số điều của Luật Thương mại điện tử."

Loại B thêm vào mục 1: giao đúng hàng, đúng thời hạn đã công bố; thực hiện đổi trả, bảo hành theo chính sách. Thêm vào mục 2: quyền kiểm tra hàng, đổi trả theo chính sách; nghĩa vụ cung cấp địa chỉ nhận hàng chính xác và nhận hàng đúng hẹn.

Thêm 4 link vào mảng link dùng chung và sitemap.

## Bước 5. Tự kiểm rồi dừng chờ deploy

Chạy kiểm tra kiểu và build theo cách của site. Rồi rà:

- 12 trang mở được khi chưa đăng nhập, không bị hộp thoại che.
- Trang nào cũng có footer với đủ tên, địa chỉ, mã số thuế, điện thoại, email.
- Giá và số tài khoản trong trang chính sách khớp với trang mua hàng. Lệch nhau là lỗi dễ bị bắt.
- Có trang "Quyền và nghĩa vụ của các bên" và mục cùng tên trong `/terms`.
- Sitemap có đủ 12 đường dẫn.

Làm trước Bước 7 và bản nháp của Bước 8, 9 (không phụ thuộc deploy). Sau đó **dừng**, báo người dùng danh sách file đã sửa và nhờ deploy. PDF phải in từ website thật: link trong hồ sơ phải sống và PDF phải giống trang người thẩm định mở ra.

## Bước 6. In 12 PDF từ website thật

Khuôn đã nộp thành công: **mỗi trang chính sách một file, một trang giấy dài, rộng 1280 px, giữ nguyên menu và footer**, tên file theo bảng ở Bước 3 và 4.

Viết một script (Chrome headless qua CDP, Puppeteer hoặc Playwright — dùng thứ máy đang có) làm các việc sau cho từng trang của `https://<TÊN MIỀN>`:

1. Viewport rộng 1280, ép media `screen`.
2. Chờ trang tải xong, đóng mọi hộp thoại tự bật.
3. Gỡ chiều cao cố định và vùng cuộn riêng của khung trang; đổi phần tử `fixed`/`sticky` sang `absolute`; ẩn nút nổi (chat).
4. In PDF với khổ giấy rộng 1280 px, cao đúng bằng chiều cao nội dung, lề 0, in cả nền.

Sau khi in, **mở chính từng file PDF để xem**: đúng một trang, đủ menu, đủ footer với thông tin doanh nghiệp, chữ không vỡ font.

Bẫy đã gặp:

- Khung trang dùng `min-h-screen` hoặc `100vh`: khi in, chiều cao này tính theo khổ giấy nên footer rơi sang trang 2 và bị cắt. Ảnh chụp màn hình vẫn đủ footer, nên phải soi chính file PDF.
- Nếu không gỡ được, chụp ảnh trang theo từng đoạn khoảng 1.500 px rồi ghép vào PDF một trang. Chụp một phát cả trang dài làm Chrome treo.
- Site chặn trình duyệt tự động: đặt user-agent của trình duyệt thường.
- Đổi footer, địa chỉ hoặc ngày cập nhật sau khi in thì in lại toàn bộ.

## Bước 7. Logo

Chép logo đang hiện trên web (bản lớn nhất, ưu tiên icon app 1024×1024) thành `logo.png` trong thư mục kết quả. Giữ ảnh vuông, không bo góc; ảnh nhỏ hơn thì báo người dùng thay vì phóng to.

Mở ảnh xem bằng mắt và so với logo ở footer trang thật. Thư mục `public` hay còn sót logo cũ mà manifest vẫn trỏ tới; bộ hồ sơ mẫu từng lấy nhầm đúng kiểu đó. Cho người dùng xem ảnh trước khi chốt.

## Bước 8. File `NOI-DUNG-DAN-VAO-FORM.md`

Mỗi mục trên form có một ô nhập chữ cạnh chỗ đính file. Tóm tắt từ chính nội dung các trang trong mã nguồn, không thêm ý mới. Mỗi mục một đoạn văn liền, bắt đầu bằng "Công bố tại <link>."

```
Tên website: <TÊN SITE>
Địa chỉ website: https://<TÊN MIỀN>
Loại hàng hoá/dịch vụ: <vd: Dịch vụ giáo dục, đào tạo trực tuyến (nội dung số)>
Ngôn ngữ: Tiếng Việt
Logo website: logo.png

## Chính sách bảo mật
Công bố tại https://<TÊN MIỀN>/privacy. Thu thập: … Mục đích: … Thời gian lưu trữ: …
Không bán dữ liệu cá nhân; … Đơn vị thu thập: <TÊN, MST, ĐỊA CHỈ, ĐT, EMAIL>.

## Phương thức tiếp nhận và giải quyết phản ánh, yêu cầu, khiếu nại
Công bố tại …/complaint-policy. Tiếp nhận qua … Quy trình: (1) … (2) … (3) … (4) …

## Chính sách giá
Công bố tại …/pricing-policy. Giá niêm yết công khai bằng VNĐ tại trang …, đã bao gồm thuế … <BẢNG GIÁ>

## Chính sách về thanh toán
Công bố tại …/payment-policy. …

## Các điều kiện hoặc hạn chế trong việc cung cấp hàng hóa hoặc dịch vụ trên nền tảng
Công bố tại …/service-conditions. …

## Chính sách giao hàng, đổi trả và hoàn tiền / phương thức cung cấp dịch vụ, chấm dứt dịch vụ và hoàn tiền
Công bố tại …/service-policy. …

## Hình thức hỗ trợ trực tuyến
Công bố tại …/online-support. …

## Quyền và nghĩa vụ của các bên
Công bố tại …/rights-obligations và tại mục tương ứng trong …/terms. <TÓM TẮT 2 MỤC Ở BƯỚC 4>

## Thông tin khác
Điều khoản sử dụng: …/terms. Ưu tiên hiển thị: …/display-priority.
Livestream bán hàng: …/livestream-policy. Giao hàng: …/shipping-policy.

## Cam kết
<ô cam kết bên dưới>
```

Mẫu ô cam kết đã dùng (thay tên chủ thể và tên miền; kiểm lại danh sách văn bản còn hiệu lực lúc nộp):

```
<TÊN CHỦ THỂ>, chủ sở hữu website thương mại điện tử bán hàng https://<TÊN MIỀN>, cam kết:
1. Thực hiện đúng và đầy đủ các quy định của pháp luật về thương mại điện tử (Luật Thương mại
   điện tử và Nghị định số 248/2026/NĐ-CP; Nghị định số 52/2013/NĐ-CP và Nghị định số
   85/2021/NĐ-CP trong phần còn áp dụng), Luật Bảo vệ quyền lợi người tiêu dùng 2023,
   quy định về bảo vệ dữ liệu cá nhân và các văn bản pháp luật liên quan.
2. Công bố đầy đủ, chính xác thông tin về chủ sở hữu website, hàng hoá, dịch vụ, giá, điều kiện
   giao dịch chung, phương thức thanh toán, chính sách hoàn tiền, cơ chế giải quyết khiếu nại và
   chính sách bảo vệ thông tin cá nhân trên website.
3. Chịu trách nhiệm trước pháp luật về tính chính xác, trung thực của các thông tin đã khai báo;
   cập nhật và thông báo kịp thời khi có thay đổi thông tin đăng ký.
4. Không kinh doanh hàng hoá, dịch vụ bị cấm hoặc hạn chế kinh doanh; bảo đảm an toàn thông tin
   và quyền lợi hợp pháp của người tiêu dùng.
```

Sau khi deploy, kiểm mọi link "Công bố tại …" trong file đều trả về trang thật.

## Bước 9. File `HUONG-DAN-NHAP-FORM.md`

Viết cho người dùng, đã điền sẵn tên site, tên miền và tên file thật, theo khung:

1. Đăng nhập online.gov.vn bằng tài khoản của hộ kinh doanh hoặc công ty, chọn thủ tục thông báo website thương mại điện tử bán hàng.
2. Phần thông tin chung: nhập tên website, tên miền, loại hàng hoá/dịch vụ; tải `logo.png`.
3. Một bảng "mục trên form → đoạn chữ cần dán (tên mục trong `NOI-DUNG-DAN-VAO-FORM.md`) → file PDF đính kèm" cho đủ 8 mục.
4. Mục quyền và nghĩa vụ: đính `9-quyen-va-nghia-vu-cac-ben.pdf`. Nếu form không có ô riêng, đính vào mục "Thông tin khác" cùng `8-dieu-khoan-su-dung.pdf` và ba file 10–12, đồng thời ghi rõ link trong ô chữ.
5. Dán ô cam kết, nộp hồ sơ.
6. Việc cần tự kiểm trước khi bấm nộp: mở từng link ở cửa sổ ẩn danh; tên và mã số thuế trên web trùng từng chữ với giấy đăng ký và với thông tin tài khoản trên cổng.

Giao diện cổng có thể đổi; ghi rõ trong file rằng tên ô là theo lần nộp 12/2026, nếu khác thì ghép theo nghĩa.

Kết thúc: báo người dùng đường dẫn đầy đủ của thư mục kết quả, liệt kê file, và những gì chưa kiểm được.

---

## Khi hồ sơ bị trả

Thông báo trả hồ sơ ghi rõ thiếu mục gì và căn cứ điều nào. Người dùng dán nguyên văn cho Claude; Claude:

1. Bổ sung đúng nội dung được yêu cầu thành trang công khai có đúng tiêu đề đó; chèn vào `/terms` nếu phù hợp; thêm vào mảng link dùng chung và sitemap; đổi ngày cập nhật.
2. Cập nhật `NOI-DUNG-DAN-VAO-FORM.md` và `HUONG-DAN-NHAP-FORM.md`.
3. Dừng chờ deploy, rồi in lại mọi PDF có footer hoặc ngày cập nhật đổi.

Văn bản áp dụng thay đổi theo thời gian: hồ sơ soạn theo Nghị định 52/2013 và 85/2021 đã bị soát theo Nghị định 248/2026. Trước khi soạn, tra văn bản hiện hành nếu có công cụ tìm kiếm, và nhắc người dùng đối chiếu bản gốc.

## Sau khi được duyệt: gắn logo "Đã thông báo Bộ Công Thương"

Phần này **không làm trong lượt soạn hồ sơ**. Website chưa được duyệt thì chưa có logo và chưa có link hồ sơ; không tự tìm ảnh logo trên mạng để gắn trước.

Khi hồ sơ được duyệt, cổng cấp một trang hồ sơ công khai dạng `https://online.gov.vn/nen-tang/<mã>` kèm logo "Đã thông báo Bộ Công Thương". Lúc đó người dùng đưa cho Claude link hồ sơ và file ảnh logo lấy từ cổng; Claude:

- Chép ảnh vào thư mục ảnh public của site; thêm `moitUrl` vào file `business-info`.
- Trong footer, dưới khối thông tin doanh nghiệp, đặt logo rộng khoảng 160 px, bấm mở link hồ sơ ở tab mới (`rel="noopener noreferrer"`), alt và title "Đã thông báo Bộ Công Thương".

Trong lúc chờ duyệt có thể để dòng chữ "Đang khai báo Bộ Công Thương" ở footer, duyệt xong thì gỡ.

## Danh sách kiểm cuối

- [ ] Tên, địa chỉ, mã số thuế trên footer trùng giấy đăng ký.
- [ ] 12 trang mở được không cần đăng nhập, không bị hộp thoại che, có footer.
- [ ] Có trang "Quyền và nghĩa vụ của các bên" và mục cùng tên trong Điều khoản sử dụng.
- [ ] Giá, số tài khoản trong trang chính sách khớp trang mua hàng.
- [ ] 12 PDF in từ website thật, mỗi file một trang, đủ menu và footer.
- [ ] `logo.png` đúng logo hiện hành.
- [ ] Mọi link "Công bố tại …" trong file dán form đều sống.
- [ ] Các cam kết thời hạn do người dùng xác nhận, không phải Claude tự đặt.
- [ ] Có đủ `NOI-DUNG-DAN-VAO-FORM.md` và `HUONG-DAN-NHAP-FORM.md`.
