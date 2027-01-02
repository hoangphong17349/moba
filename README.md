# ⚔️ Mini MOBA — Đấu Trường 1vs1

Game MOBA đấu 1vs1 với máy, chạy **hoàn toàn offline trong 1 file HTML** — không cần cài đặt, không cần server, chỉ cần mở bằng trình duyệt.

## 🎮 Tính năng

- **Bản đồ 1 đường**: Nexus 2 đầu + trụ mỗi bên, phá trụ rồi phá nhà chính
- **4 vị tướng**, mỗi tướng 3 chiêu:
  - ⚔️ **Kiếm Sĩ** — cận chiến trâu máu: Lướt, Xoáy, Trảm (choáng)
  - 🏹 **Cung Thủ** — tầm xa cơ động: Xuyên, Lộn, Mưa tên (làm chậm)
  - 🔮 **Pháp Sư** *(mới)* — tầm xa nổ AoE: Cầu Lửa, Khiên Băng (khiên chặn dame), Thiên Lôi
  - 🗡️ **Sát Thủ** *(mới)* — cận chiến sốc dame: Đâm Lén, Bóng Ma (lướt + tàng hình 1.5s), Huyết Trảm (choáng)
  - 🌪️ **Yi** — cận chiến nhặt lao: Q Tán Lao Ảnh ném 3 lao 3 hướng với hitbox tròn rộng, cắm đất 5s (hiện vòng tròn bán kính quanh lao); địch đi vào vòng lao bị làm chậm 1s và chịu sát thương nhẹ theo thời gian; nhặt lao hồi 2% HP và đòn đánh tiếp theo đánh xa hơn, ném lao thẳng vào địch (160% công, giảm 1s hồi chiêu cả 3 chiêu), W Xuyên Ảnh Bộ lướt nhặt lao, E Thu Lao thu 1 lao cắm gần nhất về tay (tích 1 lần mỗi 10s, tối đa 3 lần)
  - Bot địch sẽ random 1 trong 4 tướng còn lại
- **💰 Vàng & Cửa hàng kiểu MOBA**: ăn lính/tướng/trụ + vàng sàn sinh (4 vàng/s), 10 món trang bị đề cử — ⚔️ Kiếm Bão (+15 công), 🛡️ Giáp Đá (+150 máu), 👟 Giày Gió (+25 tốc), 🔭 Kính Viễn Vọng (+50 tầm đánh), 💨 Kiếm Tốc (+20% tốc đánh), ⏳ Ngọc Hồi Chiêu (-15% hồi chiêu), 🩸 Huyết Kiếm (hút 12% máu), 🦾 Giáp Cứng (giảm 12 sát thương mỗi đòn), 💚 Áo Hồi Phục (+6 HP/s), 🎯 Ngọc Chí Mạng (+25% chí mạng x1.8). Shop gồm: lưới icon trang bị đề cử nhỏ bên trái (cuộn được, món đã mua biến mất khỏi lưới), panel mô tả + nút Mua/Bán bên phải, và thanh 6 ô trang bị chỉ hiện icon ghim cố định ở đáy shop (bấm ô có đồ để bán lại 50% giá). Mỗi món chỉ mua 1 lần duy nhất, tối đa 6 món; ngoài trận chỉ hiện icon trang bị đã mua. Mở shop trận đấu vẫn chạy tiếp. Máy cũng biết đi shopping!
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
