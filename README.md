# T4 e-reader OS

T4 giúp đọc sách, ôn flashcard và chơi cờ ngay trong KOReader trên Kindle Paperwhite 1.

## Cài đặt trên Kindle

**Chuẩn bị:** Kindle Paperwhite 1 đã jailbreak và cài [KOReader](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices).

1. [**Tải gói cài T4 mới nhất**](https://github.com/hoangtuan2k5/t4-e-reader-os-releases/releases/latest/download/t4-e-reader-os-offline.zip).
2. Thoát KOReader, kết nối Kindle với máy tính qua USB.
3. Giải nén ZIP vào `koreader/plugins/`. Kiểm tra có tệp `koreader/plugins/t4-e-reader-os.koplugin/main.lua`.
4. Ngắt kết nối USB, mở KOReader và chọn **Công cụ → T4 e-reader OS**.

Khi nâng cấp qua USB, sao lưu plugin cũ ra ngoài `plugins/` trước khi thay; giữ thư mục dữ liệu `koreader/settings/learningos/`. Nếu đã cài T4, có thể kết nối Wi-Fi và tìm **Cập nhật T4** trong Cài đặt.

[Xem các bản phát hành](https://github.com/hoangtuan2k5/t4-e-reader-os-releases/releases) · [Tải thêm gói puzzle](https://github.com/hoangtuan2k5/t4-e-reader-os-releases/releases/tag/puzzle-packs-v1)

## Dùng trên web

Truy cập **[Không gian T4](https://t4r.hoangtuan.dev/)** để dùng các tính năng tại cùng một nơi:

- **[Cờ vua](https://t4r.hoangtuan.dev/chess):** chơi trực tuyến, phân tích ván cờ và luyện tập.
- **[Từ vựng & Flashcard](https://t4r.hoangtuan.dev/vocab):** tạo bộ thẻ, thêm từ và đồng bộ với Kindle.
- **[Thư viện sách](https://t4r.hoangtuan.dev/library):** xem kho cộng đồng hoặc kết nối kho WebDAV cá nhân.

Dùng cùng tài khoản T4 trên web và Kindle, sau đó chọn **Cài đặt → Tài khoản & Đồng bộ → Đồng bộ từ vựng & bộ thẻ ngay**.

## Giao diện T4

Ảnh được render từ giao diện Kindle với dữ liệu và bìa sách mẫu, ở kích thước 758 × 1024; bấm vào ảnh để xem lớn.

> Các lựa chọn hai hoặc bốn sách, bìa EPUB và nhóm Cài đặt trong ảnh có từ T4 v1.18.0.

### Trang chủ và cài đặt

| Tổng quan · 1 sách | Tổng quan · 2 sách | Tổng quan · 4 sách |
| :---: | :---: | :---: |
| <a href="screenshots/tong-quan-1-sach.png"><img src="screenshots/tong-quan-1-sach.png" width="224" alt="Tổng quan với thứ hạng trò chơi và một sách"></a> | <a href="screenshots/tong-quan-2-sach.png"><img src="screenshots/tong-quan-2-sach.png" width="224" alt="Tổng quan với thứ hạng trò chơi và hai sách"></a> | <a href="screenshots/tong-quan-4-sach.png"><img src="screenshots/tong-quan-4-sach.png" width="224" alt="Tổng quan với bốn sách đang đọc"></a> |

| Tổng quan cũ | Các nhóm cài đặt | Tùy chỉnh giao diện |
| :---: | :---: | :---: |
| <a href="screenshots/tong-quan-cu.png"><img src="screenshots/tong-quan-cu.png" width="224" alt="Giao diện Tổng quan cũ"></a> | <a href="screenshots/cai-dat-moi.png"><img src="screenshots/cai-dat-moi.png" width="224" alt="Các nhóm Cài đặt T4"></a> | <a href="screenshots/cai-dat-giao-dien.png"><img src="screenshots/cai-dat-giao-dien.png" width="224" alt="Tùy chỉnh giao diện và lối tắt"></a> |

### Đọc sách, học tập và trò chơi

| Thư viện | Ôn flashcard | Trắc nghiệm |
| :---: | :---: | :---: |
| <a href="screenshots/thu-vien-sach.png"><img src="screenshots/thu-vien-sach.png" width="224" alt="Thư viện sách trong T4"></a> | <a href="screenshots/on-flashcard.png"><img src="screenshots/on-flashcard.png" width="224" alt="Ôn tập từ vựng bằng flashcard"></a> | <a href="screenshots/trac-nghiem-tu-vung.png"><img src="screenshots/trac-nghiem-tu-vung.png" width="224" alt="Trắc nghiệm từ vựng"></a> |

| Puzzle cờ vua | Cờ tướng | Sudoku |
| :---: | :---: | :---: |
| <a href="screenshots/puzzle-co-vua.png"><img src="screenshots/puzzle-co-vua.png" width="224" alt="Giải puzzle cờ vua trên Kindle"></a> | <a href="screenshots/co-tuong.png"><img src="screenshots/co-tuong.png" width="224" alt="Bàn cờ tướng trên Kindle"></a> | <a href="screenshots/sudoku.png"><img src="screenshots/sudoku.png" width="224" alt="Bàn Sudoku trên Kindle"></a> |
