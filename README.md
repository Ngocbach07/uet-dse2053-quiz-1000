# Interactive Quiz — Giải thuật nền tảng KHDL (UET.DSE2053)

Ngân hàng **1.000 câu hỏi** bao phủ đủ 15 bài giảng môn *Giải thuật nền tảng của Khoa học dữ liệu* (Học kỳ 1, 2026–2027), gồm cả các câu tính toán, chạy vết thuật toán và câu phong cách đề kiểm tra mẫu cuối kỳ.

## Chạy trực tuyến (GitHub Pages)

Trang quiz là trang tĩnh 100%, chạy offline sau khi tải (KaTeX nhúng tại `assets/katex/`): mở `index.html` là dùng ngay.

- **Thi thử cuối kỳ**: 36 câu trải đều 15 bài, giới hạn 60 phút, chấm điểm + phân tích theo từng bài.
- **Luyện tập tùy chỉnh**: lọc theo bài/mạch, độ khó, dạng câu; hiện lời giải chi tiết ngay (hoặc chấm khi nộp bài ở chế độ Thi thử).
- **Ôn câu sai / gắn cờ**: tiến độ lưu trong trình duyệt (`localStorage`), xuất được file JSON.

## Cấu trúc

| File | Mô tả |
|---|---|
| `index.html` | Ứng dụng quiz (giao diện, logic làm bài, KaTeX) |
| `quiz-data.js` | Ngân hàng 1.000 câu hỏi tạo bởi script sinh câu (mở trực tiếp qua `file://` không lỗi CORS) |
| `quiz-bank.json` | Bản JSON chuẩn đầy đủ của ngân hàng câu hỏi |
| `assets/katex/` | KaTeX cục bộ (CSS/JS/font) để render công thức LaTeX offline |

## Deploy lại

Push lên nhánh `main` của GitHub repo và bật **Settings → Pages → Source: Deploy from a branch → `main` / (root)**.
