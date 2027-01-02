# ⚔️ Mini MOBA — Đấu Trường 1vs1

Game MOBA đấu 1vs1 với máy, chạy **hoàn toàn offline trong 1 file HTML** — không cần cài đặt, không cần server, chỉ cần mở bằng trình duyệt.

## 🎮 Tính năng

- **Bản đồ 1 đường**: Nexus 2 đầu + trụ mỗi bên, phá trụ rồi phá nhà chính
- **4 vị tướng**, mỗi tướng 3 chiêu:
  - ⚔️ **Kiếm Sĩ** — cận chiến trâu máu: Lướt, Xoáy, Trảm (choáng)
  - 🏹 **Airline** — tầm xa cơ động: Xuyên, Lộn (lướt + tạo lá chắn ảo 30% HP trong 3 giây), Mưa tên (làm chậm)
  - 🔮 **Pháp Sư** *(mới)* — tầm xa nổ AoE: Cầu Lửa, Khiên Băng (khiên chặn dame), Thiên Lôi
  - 🗡️ **Sát Thủ** *(mới)* — cận chiến sốc dame: Đâm Lén, Bóng Ma (lướt + tàng hình 1.5s), Huyết Trảm (choáng)
  - 🌪️ **Yi** — đánh xa nhặt lao: tầm đánh thường 250; Q Tán Lao Ảnh ném 3 lao 3 hướng với hitbox tròn rộng, cắm đất 5s (hiện vòng tròn bán kính quanh lao); địch đi vào vòng lao bị làm chậm 1s và chịu sát thương nhẹ theo thời gian; nhặt lao hồi 2% HP và đòn đánh thường cường hoá ném lao thẳng vào mục tiêu (160% công, đánh được cả trụ, giảm 1s hồi chiêu cả 3 chiêu), W Xuyên Ảnh Bộ lướt nhặt lao, E Thu Lao thu 1 lao cắm gần nhất về tay (tích 1 lần mỗi 10s, tối đa 3 lần)
  - Bot địch sẽ random 1 trong 4 tướng còn lại
- **💰 Vàng & Cửa hàng kiểu MOBA 5v5 (chỉ món lớn, không ghép đồ, không soạn đồ)**: ăn lính/tướng/trụ + vàng sàn sinh (4 vàng/s), 13 món chia 5 tab dọc bên tay trái — ⭐ Đề cử, 👟 Giày, ⚔️ Vật Lý, 🔮 Phép, 🛡️ Thủ. Vật Lý: ⚔️ Kiếm Bão (+15 công), 🔭 Kính Viễn Vọng (+50 tầm đánh), 💨 Kiếm Tốc (+20% tốc đánh), 🩸 Huyết Kiếm (hút 12% máu), 🎯 Ngọc Chí Mạng (+25% chí mạng x1.8). Phép: ⏳ Ngọc Hồi Chiêu (-15% hồi chiêu), 🪄 Trượng Huyền Bí (+22 công), 🎩 Mũ Phù Thủy (+18 công, -10% hồi chiêu). Thủ: 🛡️ Giáp Đá (+150 máu), 🦾 Giáp Cứng (giảm 12 sát thương mỗi đòn), 💚 Áo Hồi Phục (+6 HP/s). Giày: 👟 Giày Gió (+25 tốc, +20% tốc đánh), 🥾 Giày Bền (+20 tốc, +100 máu). Tab **Đề cử** chứa sẵn lộ trình 6 món mặc định (Kiếm Bão → Giày Gió → Giáp Đá → Kiếm Tốc → Huyết Kiếm → Ngọc Chí Mạng): mua món nào thì món đó rời khỏi tab và các món sau dồn lên — bán đi cũng không hiện lại. Các tab nhóm (Giày/Vật Lý/Phép/Thủ) thì KHÔNG mất món khi mua: món đã mua vẫn nằm trong lưới, chỉ làm mờ + viền vàng + nhãn ✓ ĐÃ MUA, bấm vào vẫn xem được chi tiết ở panel phải (rộng, chữ nhỏ). Túi đồ 6 ô ghim đáy shop chỉ hiện icon, bấm ô để bán lại 50% giá; đủ tiền + còn ô trống mới mua được, đầy 6 ô thì chặn; nội tại trùng tên chỉ tính một lần. **Đặt trước**: chỉ đặt trước đúng 1 món duy nhất trong shop (đặt món mới thì thay món cũ, bấm lại đúng món đó để hủy); khi đủ vàng, gợi ý ngoài trận CHỈ hiện duy nhất món đặt trước đó — thiếu vàng thì ẩn hẳn, không hiện món Đề cử thay thế; mua xong tự quay lại lộ trình Đề cử. **Mua nhanh ngoài trận**: 2 nút gợi ý nhỏ gọn xếp dọc ngay dưới nút Shop ở góc trên-trái; không đặt trước thì hiện tối đa 2 món theo lộ trình Đề cử, có đặt trước thì chỉ hiện đúng món đó; chỉ hiện khi đủ tiền và túi chưa đầy 6 ô, thiếu tiền/đầy ô thì ẩn. Đứng yên gặp lính/trụ sẽ KHÔNG tự đánh — phải giữ nút Đánh thường (hoặc nút Lính/Trụ) mới đánh; tướng địch vào tầm thì tự đánh tướng. Mở shop trận đấu vẫn chạy tiếp. Máy cũng biết đi shopping!
- **Bổ trợ**: chọn 1 trong 4 trước trận (Tốc Biến / Tốc Hành / Bộc Phá / Cấp Cứu). **Tốc Biến** ngắm hướng như chiêu lướt: giữ nút rồi kéo để chọn hướng (hiện vòng ngắm tầm 260), thả tay mới lướt — kéo vào nút Huỷ để hủy, không tốn hồi chiêu; các bổ trợ khác dùng ngay khi nhấn
- **Nút Hồi** cố định: hồi 22% máu, hồi chiêu 30s. **Hạ được tướng địch** thì lập tức hồi sẵn sàng nút Hồi và giảm 30s thời gian hồi bổ trợ
- **📊 Thông số tướng**: chạm vào thanh điểm K/D ở trên cùng màn hình (hoặc xem K/D Bạn/Máy hiện sẵn hai bên đồng hồ, tướng chết hiện giây hồi sinh) — mở bảng 2 cột Bạn/Máy: cấp, máu hiện tại/tối đa, công kích, tầm đánh (Yi hiện tầm cường hoá 340 khi có tầng lao), tốc đánh, tốc chạy, chí mạng, hút máu, giảm sát thương/đòn, hồi máu/s, giảm hồi chiêu %, vàng, bổ trợ, trạng thái hồi chiêu 3 chiêu (Yi hiện số lần Thu Lao tích trữ) và danh sách trang bị đang cầm. Số liệu cập nhật trực tiếp trong trận, mở bảng trận đấu vẫn chạy tiếp (giống shop)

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
