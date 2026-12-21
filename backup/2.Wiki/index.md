# Mục lục Wiki

Cập nhật lần cuối: 2026-08-08

Wiki dùng cấu trúc **hub + nguyên tử** (xem quy ước trong `CLAUDE.md`): mỗi chủ đề có 1 trang hub (tóm tắt + mục lục) và các trang nguyên tử chi tiết nằm trong thư mục con cùng tên. Điều hướng: đọc trang hub trước, rồi drill-in vào trang nguyên tử cần thiết.

## Khái niệm
- [[Định vị thương hiệu Teacher Joy]] — hub, 19 trang nguyên tử. Định vị "Emotional English Learning", DNA "Cô giáo Mẹ", tagline, mô hình thương mại hoá 4 tầng, cảnh báo chiến lược. (nguồn: IKIGAI THẢO JOYLISH.docx, DOANH NGHIỆP SP Joylish.docx)
- [[Chân dung khách hàng mục tiêu]] — hub, 12 trang nguyên tử. Chân dung mẹ 28–50 tuổi có con 4-10 tuổi: current/dream state, nỗi đau, nỗi sợ, false belief, hook content, language pattern. (nguồn: chân dung khách hàng Thảo Joylish.docx)
- [[Câu chuyện thương hiệu - Hành trình cuộc đời Thảo]] — hub, 16 trang nguyên tử. Dòng thời gian mốc đời + insight liên hệ thương hiệu (niên thiếu → tuổi trẻ lập thân → trưởng thành). (nguồn: hanh trinh cuoc doi Thảo Joylish.docx)
- [[Cây nội dung 3 trụ cột (Content Tree)]] — hub, 10 trang nguyên tử. Framework 3 trụ cột × 3 nhánh × Actionable/Mistakes/Story. (nguồn: 3 trụ cột nội dung.docx)

## Quy trình
- [[Xử lý từ chối khách hàng]] — hub, 8 trang nguyên tử. 10 câu từ chối phổ biến, bảng xử lý objection-fear-handling, CTA chốt. (nguồn: chân dung khách hàng Thảo Joylish.docx)
- [[Bộ 60 ngày luyện nói tiếng Anh]] — hub, 60 trang nguyên tử (1 ngày/trang). Lộ trình luyện nói tiếng Anh 60 ngày, 4 giai đoạn, mỗi ngày 5 câu hỏi + mẫu trả lời. (nguồn: bộ 60 ngày luyện nói đầy đủ.docx)
- [[Truyền miệng phụ huynh]] — hub, 7 trang nguyên tử. Chiến lược giúp phụ huynh tự nguyện lan tỏa JoyClass qua khoảnh khắc tự hào, kết bằng CTA mạnh mời inbox trực tiếp; cảnh báo tránh hoa hồng giới thiệu. (nguồn: tổng hợp từ wiki nội bộ, trả lời câu hỏi 2026-08-09)

## Công việc
- [[Hồ sơ học sinh]] — hub, dạng record (không nguyên tử). Hồ sơ từng học sinh JoyClass: thông tin cơ bản (Google Form) + năng lực/thái độ/tương tác/điểm mạnh-yếu (nhận xét giáo viên). (nguồn: Google Form đăng ký + file Word nhận xét giáo viên, cập nhật định kỳ)
- [[Chiến lược nội dung 2026]] — hub, 10 trang nguyên tử. Mục tiêu 30.000 follower hết T12/2026, mục tiêu kinh doanh, nguồn lực, phong cách nội dung, thách thức. (nguồn: DOANH NGHIỆP SP Joylish.docx)
- [[Từ khóa tìm kiếm]] — hub, 1 lần nghiên cứu (6 trang nguyên tử). Từ khóa tìm kiếm theo tệp khách hàng/chủ đề trên Google/YouTube/Facebook/TikTok/Cốc Cốc, nhóm theo ý định tìm kiếm, kèm file Excel; lần đầu: mẹ 4-10 tuổi, lớp tiếng Anh online. (nguồn: tổng hợp từ wiki nội bộ + WebSearch, dùng skill nghien-cuu-tu-khoa)

## Sản phẩm
- [[JoyClass – English With Joy]] — hub, 12 trang nguyên tử. Sản phẩm chủ lực: lớp tiếng Anh trẻ em 4-10 tuổi theo phương pháp Emotional Learning, case học viên, quy mô. (nguồn: DOANH NGHIỆP SP Joylish.docx, IKIGAI THẢO JOYLISH.docx, hanh trinh cuoc doi Thảo Joylish.docx)
- [[Sing To Learn]] — hub, 3 trang nguyên tử. Câu lạc bộ dạy tiếng Anh qua âm nhạc. (nguồn: DOANH NGHIỆP SP Joylish.docx, 3 trụ cột nội dung.docx)

## Chưa ingest / bị chặn kỹ thuật
- `1.Raw/Chuyên môn/Cach-hoc-ngoai-ngu-nhanh-va-khong-bao-gio-quen-gabriel-wyner.pdf` (sách "Fluent Forever" bản dịch, ~238 trang) — **chưa ingest được**. Máy này không có pandoc/python/poppler/LibreOffice để đọc PDF. Đã thử viết script trích xuất text thủ công (parse PDF object streams + font CMap) nhưng file dùng nhiều font Identity-H khác nhau cho từng phần, chỉ ~10/34 font có bảng ToUnicode trích được → phần lớn nội dung thân bài chỉ ra được vài ký tự đầu mỗi từ, không đủ tin cậy để tổng hợp thành wiki. Cách giải quyết đề xuất: (1) cài Python + `pypdf`/`pdfplumber` hoặc poppler (`pdftotext`) trên máy rồi yêu cầu ingest lại, hoặc (2) export lại PDF này dưới dạng có text layer sạch hơn (ví dụ mở bằng Adobe Acrobat/Google Docs rồi tải lại), hoặc (3) cho phép AI tóm tắt từ kiến thức nền về "Fluent Forever" (không đối chiếu được với đúng bản dịch này) nếu chấp nhận rủi ro sai lệch.
- `1.Raw/avatar 2.png` — ảnh chân dung, chưa có nhu cầu ingest (không phải nguồn thông tin dạng văn bản).
