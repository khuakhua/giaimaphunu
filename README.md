# 💝 Giải Mã Phụ Nữ 24/7 — Trợ Lý Thấu Cảm Dành Cho Đàn Ông (v3.0 Pro)

> **Tác giả dự án:** Sandy Thảo Nguyên  
> **Phiên bản:** 3.0.0 Pro (Production GitHub Release)  
> **Sứ mệnh:** *“Xoa dịu cảm xúc trước – Giải quyết vấn đề sau. Biến sự vô tư của đàn ông thành những hành động tinh tế mỗi ngày.”*

---

## 🌟 Tính Năng Nổi Bật

1. **Ứng dụng Web chạy ngay trên GitHub Pages (`index.html`):** Giải mã tình huống 4 bước, Từ điển thẻ lật 3D và Thử thách 7 ngày ghi điểm.
2. **Trạm Kiểm Duyệt "SOS Trước Khi Bấm Gửi":** Quét nhanh tin nhắn nháp của chồng trước khi gửi cho vợ để phát hiện sớm các từ khóa gây tự ái, xin lỗi lặp lại hoặc kể lể gây lo lắng.
3. **Vòng Lặp Học Hỏi Khép Kín 2 Chiều (Web $\leftrightarrow$ GitHub):** Lưu tình huống mới trực tiếp trên Web App, xuất ra tệp `learned_cases_update.json` và gộp tự động vào kho tri thức chính bằng lệnh:
   ```bash
   python3 scripts/feedback_loop.py --import learned_cases_update.json
   ```
4. **Kiểm định tự động CI/CD (`.github/workflows/validate.yml`):** Tự động kiểm tra tính hợp lệ của kho dữ liệu JSON và mã nguồn Python mỗi khi cập nhật repository.

---

## 📂 Cấu trúc Thư mục Chuẩn

```text
giai-ma-phu-nu-24-7/
├── index.html                         # Ứng dụng Web chính (chạy trực tiếp hoặc qua GitHub Pages)
├── README.md                          # Tài liệu tổng quan & hướng dẫn vận hành
├── LICENSE                            # Giấy phép bản quyền mã nguồn mở (MIT)
├── .gitignore                         # Loại trừ file nhạy cảm (.env, log, __pycache__...)
├── .env.example                       # Mẫu biến môi trường (Gemini API Key)
├── package.json                       # Metadata & scripts chuẩn dự án
├── .github/
│   └── workflows/
│       └── validate.yml               # GitHub Actions tự động kiểm tra JSON & Python khi push code
├── prompts/
│   └── SKILL.md                       # System Prompt 4 bước chuẩn hóa cho AI Agent / Gemini Gems
├── knowledge-base/
│   ├── question_bank.json             # Kho dữ liệu tình huống & câu hỏi mở rộng (JSON chuẩn)
│   └── question_bank.md               # Kho tri thức tình huống phân loại theo 5 nhóm tâm lý
├── scripts/
│   └── feedback_loop.py               # Công cụ CLI thêm tình huống tay hoặc gộp file từ Web App
└── docs/
    ├── ARCHITECTURE_AND_ROADMAP.md    # Kiến trúc vòng lặp 4 bước & Lộ trình phát triển sản phẩm
    └── QUICK_GUIDE.md                 # Cẩm nang bỏ túi 1 phút cho đàn ông khi vợ giận
```
