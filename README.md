# ⚔️ Mini MOBA — Đấu Trường 1vs1

Game MOBA đấu 1vs1 với máy, chạy **hoàn toàn offline trong 1 file HTML** — không cần cài đặt, không cần server, chỉ cần mở bằng trình duyệt.

## 🎮 Tính năng

- **Bản đồ 1 đường**: Nexus 2 đầu + trụ mỗi bên, phá trụ rồi phá nhà chính
- **4 vị tướng**, mỗi tướng 3 chiêu:
  - ⚔️ **Kiếm Sĩ** — cận chiến trâu máu: Lướt, Xoáy, Trảm (choáng)
  - 🏹 **Cung Thủ** — tầm xa cơ động: Xuyên, Lộn, Mưa tên (làm chậm)
  - 🔮 **Pháp Sư** *(mới)* — tầm xa nổ AoE: Cầu Lửa, Khiên Băng (khiên chặn dame), Thiên Lôi
  - 🗡️ **Sát Thủ** *(mới)* — cận chiến sốc dame: Đâm Lén, Bóng Ma (lướt + tàng hình 1.5s), Huyết Trảm (choáng)
  - Bot địch sẽ random 1 trong 3 tướng còn lại
- **💰 Vàng & Cửa hàng (mới)**: ăn lính/tướng/trụ + vàng sàn sinh (4 vàng/s), mua 3 món — ⚔️ Kiếm Bão (+15 công), 🛡️ Giáp Đá (+150 máu), 👟 Giày Gió (+25 tốc) — mỗi món mua tối đa 3 lần, giá tăng mỗi lần mua. Máy cũng biết đi shopping!
- **Bổ trợ**: chọn 1 trong 4 trước trận (Tốc Biến / Tốc Hành / Bộc Phá / Cấp Cứu)
- **Nút Hồi** cố định: hồi 22% máu, hồi chiêu 30s (đã fix lỗi kẹt hồi chiêu)

## 🕹️ Điều khiển

| Phím / thao tác | Chức năng |
|---|---|
| Cần điều khiển / WASD | Di chuyển (đứng yên sẽ tự động đánh) |
| J / K / L | 3 chiêu theo hướng con trỏ |
| F / G (đè) | Đổi mục tiêu: Trụ / Lính |
| H | Bổ trợ |
| **B** hoặc nút 💰 | **Mở cửa hàng** |

## 🏆 Cách thắng

Phá trụ đối phương rồi hạ **Nhà chính (Nexus)**.

## 🚀 Chạy game

Mở trực tiếp qua GitHub Pages, hoặc tải `index.html` về mở bằng trình duyệt bất kỳ (Chrome/Edge/Firefox).

## 🛠️ Công nghệ

- HTML5 Canvas + JavaScript thuần (vanilla) + Three.js (3D, có bản 2D fallback)
- 1 file duy nhất
