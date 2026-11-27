AQUAFEED CALCULATOR 2.0 — CÁ TRA

TÍNH NĂNG
- Ước tính sinh khối từ số cá, trọng lượng trung bình và tỷ lệ sống.
- Tính khẩu phần/ngày theo tỷ lệ cho ăn do người dùng nhập.
- Chia khẩu phần dự tính theo số cữ/ngày.
- Ghi lượng thức ăn thực tế từng cữ.
- Tính FCR chu kỳ theo cân bằng sinh khối: (sinh khối cuối kỳ + thu hoạch + cá chết đã cân - sinh khối đầu kỳ).
- Nhật ký lưu trên thiết bị và xuất CSV.

CÔNG THỨC
Sinh khối (kg) = số cá × tỷ lệ sống (%) / 100 × trọng lượng trung bình (g/con) / 1000.
Thức ăn dự tính (kg/ngày) = sinh khối × tỷ lệ cho ăn (%) / 100.
FCR = tổng thức ăn sử dụng (kg) / tăng sinh khối quy đổi (kg).

LƯU Ý CHUYÊN MÔN
- Không tự động đặt tỷ lệ cho ăn khuyến nghị cho cá tra. Người dùng phải nhập tỷ lệ được xác định từ cỡ cá, thức ăn, sức ăn, nhiệt độ, oxy hòa tan và quy trình kỹ thuật.
- Cần cân sinh khối đầu kỳ/cuối kỳ, sản lượng thu hoạch và cá chết loại bỏ trên cùng phạm vi ao và thời gian. Không cộng trùng cá chết/thu hoạch.
- Nếu không cân cá chết, FCR có thể sai lệch. Chỉ dùng số liệu cùng đơn vị và cùng chu kỳ.
- Đây là công cụ hỗ trợ ghi chép/tính toán, không thay thế tư vấn kỹ thuật.

CHẠY THỬ
- Giải nén ZIP, mở index.html để thử chức năng tính toán và nhật ký.
- Cài PWA và chạy offline cần HTTPS. File:// không hỗ trợ service worker.

ĐƯA LÊN GITHUB PAGES MIỄN PHÍ
1. Tạo repository GitHub tên aquafeed-calculator-v2.
2. Upload tất cả file trong ZIP lên thư mục gốc của repository.
3. Mở Settings > Pages.
4. Chọn Deploy from a branch, branch main, folder /(root), Save.
5. Chờ GitHub tạo URL HTTPS.
6. Mở URL bằng Chrome Android > menu ⋮ > Cài đặt ứng dụng / Thêm vào màn hình chính.

DỮ LIỆU
- Nhật ký nằm trong localStorage trên trình duyệt/thiết bị hiện tại.
- Không tự đồng bộ hoặc sao lưu đám mây. Xuất CSV định kỳ để tránh mất dữ liệu.
