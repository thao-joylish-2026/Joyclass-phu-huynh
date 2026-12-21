# Luật vault Joy's Brain

Hiến chương chung đã tự nạp từ `~/.claude/CLAUDE.md`. Tệp này chỉ thêm luật riêng của vault.

Claude xây wiki dần: đọc nguồn 1 lần, tóm vào wiki, giữ wiki luôn mới.

## Cấu trúc

- `1.Raw/`: tài liệu gốc. Chỉ đọc, không sửa, không xóa.
- `2.Wiki/`: Claude viết, 4 nhóm Khái niệm, Quy trình, Công việc, Sản phẩm. Có `index.md` (mục lục, chỉ liệt kê hub kèm số trang nhỏ) và `log.md` (chỉ ghi thêm, mỗi mục dạng `## [YYYY-MM-DD] ingest|query|lint | Tên`).
- `3.Production/`: bài viết, blog, sách, trang bán hàng, quảng cáo, kịch bản video.
- `4.Skill/`: bản sao của `.claude/skills/` trong vault.

## Việc trong vault

- Nạp nguồn: đọc nguồn mới, bàn ý chính với tôi, viết trang wiki, cập nhật index.md, trang liên quan và log.md.
- Hỏi đáp: đọc index.md trước, mở đúng trang cần, trả lời có dẫn trang.
- Rà soát (khi tôi nhờ): tìm mâu thuẫn, thông tin cũ, trang không có link tới, ý quan trọng chưa có trang.
- Kết quả tư vấn không có nguồn raw: đề xuất lưu thành wiki để tôi duyệt. Đã có hub cùng chủ đề thì cập nhật, không tạo trùng; `nguồn:` ghi "tổng hợp từ hội thoại ngày YYYY-MM-DD".

## Wiki nguyên tử (khi tôi nói "wiki")

- Mỗi fact, số liệu, case, quy tắc, mốc sự kiện là 1 trang .md, trong thư mục con cùng tên với hub. Hub tóm tắt và link tới trang nhỏ; không xóa hub.
- Frontmatter: `tags`, `cập nhật`, `nguồn` (đường dẫn tới 1.Raw/), `hub`.
- Mục luôn đi cùng nhau thì gộp 1 trang; mục dùng riêng được (case, mốc đời, quy tắc, quote) thì tách.
- Link `[[...]]` 2 chiều giữa các trang liên quan.

## Skill

Lưu giống hệt ở `.claude/skills/<ten>/` và `4.Skill/<ten>/`. Sửa xong thì tự chép đè sang 4.Skill/, rồi báo tôi 1 dòng.
