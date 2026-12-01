@'
# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`runwayml/stable-diffusion-v1-5`, độ phân giải `768x432`, `num_inference_steps=30`, `guidance_scale=7.5`) chạy trên Google Colab GPU (Tesla T4).
- Prompt (ghi các prompt đã dùng):
  - **Nhóm 1 (`g1` - Ngõ nhỏ ngoại ô Việt Nam, ban ngày):** `dashcam view from a car driving on a narrow rural village road in Vietnam, daytime, sunny, photorealistic, street scene, pedestrians and vehicles, high detail` (Negative: `blurry, distorted, cartoon, anime, watermark, text, ugly, deformed`)
  - **Nhóm 2 (`g2` - Phố đêm trời mưa, mặt đường phản chiếu):** `dashcam view driving on a wet city street in Vietnam at night, rain reflections on asphalt, neon shop signs, streetlights, traffic, photorealistic, high detail`
  - **Nhóm 3 (`g3` - Phố cổ Hà Nội nhiều dây điện và nhà ống):** `dashcam view driving through an old narrow street in Hanoi Old Quarter, overhead power lines, tube houses, trees, pedestrians, daytime, overcast, photorealistic`
  - **Nhóm 4 (`g4` - Cao tốc nhiều sương mù tầm nhìn thấp):** `dashcam view from a car driving on a foggy highway in Vietnam, dense morning mist, low visibility, distant cars and buses with taillights on, photorealistic`
  - **Nhóm 5 (`g5` - Giờ tan tầm đông xe máy và ô tô):** `dashcam view in heavy rush hour traffic in Hanoi Vietnam, crowded motorbikes, cars, pedestrians, street trees and storefronts, realistic street photography`
- Số ảnh sinh ra: 30 ảnh (6 ảnh/nhóm × 5 nhóm)            Số ảnh giữ lại: 25 ảnh (5 ảnh/nhóm × 5 nhóm)
- Lỗi thường gặp ở ảnh AI:
  - **Biến dạng cấu trúc vật thể (Hallucination / Artifacts):** Ở một số ảnh bị loại (`g1_05`, `g2_03`, `g3_02`, `g4_03`, `g5_06`) và cả trong ảnh giữ lại, xe máy và người đi xe bị dính liền thành khối méo mó, bánh xe không tròn, biển số xe và chữ trên biển hiệu bị biến thành ký tự vô nghĩa.
  - **Sai góc nhìn hoặc xuất hiện khung hình giả:** Một vài ảnh sinh ra màn hình phụ lơ lửng trên cao (`g4_04`) hoặc góc nhìn bị che bởi viền gương/kính lái giả (`g4_05`).
  - **Chi tiết ở xa bị nhòe nát:** Trong bối cảnh đông người hoặc đêm mưa (`g2_04`, `g5_05`), các đối tượng ở trung cảnh và hậu cảnh bị hòa lẫn thành mảng bệt, khó phân tách ranh giới từng cá thể khi gán nhãn bounding box.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn gì:**
    - *Tính chân thực về ánh sáng, chất liệu và bối cảnh địa phương:* Tái hiện tự nhiên đặc trưng đường phố Việt Nam (nhà ống, dây điện chằng chịt, tán cây, vũng nước phản chiếu ánh đèn neon ban đêm, sương mù) mà bộ asset mặc định của CARLA rất khó mô phỏng sát thực tế.
    - *Tốc độ và chi phí tạo kịch bản đa dạng:* Chỉ cần thay đổi câu lệnh (prompt) là tạo ngay được nhiều điều kiện thời tiết, mật độ giao thông khác nhau mà không cần dựng map 3D hay lập trình kịch bản điều khiển agent phức tạp.
  - **Ảnh AI kém gì:**
    - *Không có nhãn tự động (Ground Truth):* Bắt buộc phải gán nhãn thủ công lại toàn bộ (`boxes.xml`), tốn công sức và dễ gặp các ca biên mập mờ do ảnh AI vẽ lỗi hình học.
    - *Thiếu nhất quán vật lý và chuỗi thời gian:* Các đối tượng thường bị biến dạng cấu trúc (người/xe dính nhau, thiếu bộ phận) và mỗi ảnh độc lập hoàn toàn, không tạo được chuỗi khung hình liên tục (video tracking) hay dữ liệu đa cảm biến đồng bộ (LiDAR, depth map, semantic segmentation chính xác từng pixel) như CARLA.
'@ | Set-Content -Path "report\ai_images.md" -Encoding UTF8