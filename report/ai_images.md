# Ảnh sinh bằng AI

- **Model / công cụ:** Kết hợp 2 mô hình để so sánh và bổ sung chất lượng:
  1. **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, giấy phép CreativeML OpenRAIL-M): chạy bằng `diffusers` trên Kaggle Notebook (GPU T4), kích thước 768×432, 30 bước, `guidance_scale = 7.5`, seed cố định từ 1729.
  2. **Gemini 3.1 Flash Image** (công cụ tạo ảnh tích hợp): sinh bổ sung các ảnh dashcam tỉ lệ 16:9 rồi resize về 960×540 (khớp kích thước lô CARLA) để thay thế các ảnh SD 1.5 bị thiếu đối tượng, nhòe hoặc lệch góc nhìn.

- **Prompt (ghi các prompt đã dùng):**
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic` *(bản Gemini bổ sung chi tiết xe buýt Hà Nội/TP.HCM đỗ sát lề, trẻ em mang cặp bước ra từ đầu/đuôi xe, kèm xe con và xe máy ven đường).*
  - **G2 (Đêm mưa, người băng qua đường):** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, realistic` *(bản Gemini nhấn mạnh có hạt mưa rơi, 1–3 người cầm ô/mặc áo mưa qua vạch kẻ đường, kèm ô tô/xe buýt).*
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic`
  - **G4 (Sương mù hoặc ngược sáng):** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic` *(bản Gemini nhấn mạnh có xe khách/ô tô bật đèn hậu phía trước và người đi bộ sát lề đường).*
  - **G5 (Giờ tan tầm đông đúc):** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic` *(bản Gemini nhấn mạnh góc nhìn ngang tầm mắt từ kính lái, không chụp từ trên cao, các xe và người tách bạch rõ để gán box).*
  - **Negative prompt (cho SD 1.5):** `cartoon, anime, 3d render, blurry, deformed, distorted face, extra limbs, watermark, text`

- **Số ảnh sinh ra:** 54 ảnh (35 ảnh từ SD 1.5 + 19 ảnh từ Gemini) — **Số ảnh giữ lại:** 20 ảnh (đủ 5 nhóm, mỗi nhóm 4 ảnh: gồm 19 ảnh Gemini và 1 ảnh tốt nhất của SD 1.5 là `g4_04`; loại 34 ảnh SD 1.5 bị trống vật thể, sai góc dashcam, méo nặng hoặc mờ hơn so với ảnh Gemini):
  - **G1 (4 ảnh):** `g1_01`, `g1_02`, `g1_03`, `g1_04` (100% Gemini).
  - **G2 (4 ảnh):** `g2_01`, `g2_02`, `g2_03`, `g2_04` (100% Gemini).
  - **G3 (4 ảnh):** `g3_01`, `g3_02`, `g3_03`, `g3_04` (100% Gemini).
  - **G4 (4 ảnh):** `g4_01`, `g4_02`, `g4_03` (Gemini — 2 sương mù + 1 ngược sáng) + `g4_04` (SD 1.5 — xe khách màu cam trong sương mù).
  - **G5 (4 ảnh):** `g5_01`, `g5_02`, `g5_03`, `g5_04` (100% Gemini).

- **So sánh ảnh sinh bằng Stable Diffusion v1.5 (Colab/Kaggle) và Gemini 3.1 Flash Image:**

| Tiêu chí | Stable Diffusion v1.5 (Kaggle T4) | Gemini 3.1 Flash Image |
|---|---|---|
| **Độ bám kịch bản & đủ đối tượng** | Hay bỏ sót chi tiết khi prompt dài (G2 đêm mưa không có người qua đường; G4 sương mù phần lớn ra đường trống; G1 vài ảnh thiếu xe buýt). | Bám sát kịch bản rất tốt: G2 có đủ người mặc áo mưa/cầm ô băng qua vạch kẻ đường, G4 có xe khách + ô tô bật đèn hậu và người đi bộ bên lề. |
| **Góc nhìn dashcam** | Không ổn định: một số ảnh G5 ra góc từ cầu vượt nhìn xuống, ảnh G2 có tấm chụp sát vũng nước mặt đất. | Đúng góc nhìn ngang tầm mắt từ kính lái ô tô (có cả nắp capo/cần gạt mưa tự nhiên). |
| **Độ sắc nét & hình học xe/người** | Hay bị méo bánh xe, biến dạng người, xe ở xa dính chùm (nhất là G5); biển hiệu và biển số ra chữ vô nghĩa. | Ảnh sắc nét như chụp thật, xe cộ và người đúng tỷ lệ, biển hiệu tiếng Việt đọc được (chỉ sai chính tả nhẹ ở vài chữ nhỏ). |
| **Tỷ lệ ảnh dùng được** | Thấp (~60% dùng được, nhiều ảnh phải loại vì trống hoặc méo). | Rất cao (19/19 ảnh sinh ra đều dùng được ngay). |
| **Mức độ thuận tiện khi gán box** | Khó gán hơn ở ảnh mờ hoặc đông đúc vì ranh giới vật thể nhòe, dễ nhầm lẫn. | Dễ gán box, vật thể tách bạch rõ ràng và đúng lớp (`person`, `car`, `bus`). |
| **Ưu điểm riêng** | Mã nguồn mở (OpenRAIL-M), chạy chủ động bằng code Python, cố định được seed để tái lập. | Chất lượng vượt trội nhưng bị giới hạn quota theo khung giờ và không chạy local. |

- **Lỗi thường gặp ở ảnh AI:**
  - Ở **SD 1.5:** bỏ sót đối tượng quan trọng (người đi bộ ở G2, xe và người ở G4), méo khung xe/bánh xe, dính chùm phương tiện ở cảnh đông (G5) và sai góc nhìn dashcam.
  - Ở **Gemini:** dù ảnh rất thật nhưng vẫn có vài lỗi nhỏ như một số chữ nhỏ trên biển hiệu hoặc đầu xe buýt bị sai chính tả tiếng Việt (ví dụ "HÈ NỘI BÌNG", "KHÁCH BÁN MÌ"), và ở nhóm G1 trẻ em thường lộ gần như toàn thân cạnh xe buýt thay vì bị che khuất một nửa.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA:** Bối cảnh đường phố Việt Nam cực kỳ tự nhiên và đa dạng (ngõ hẹp, nhà ống, biển hiệu, dây điện, xe máy, xe buýt nội đô, giờ tan tầm) — bù đúng các tình huống thực tế mà bản đồ Town03 của CARLA không có. Hiệu ứng mưa rơi (hạt mưa, vệt nước, phản chiếu đèn) và sương mù dày chân thực hơn hẳn lô CARLA, đồng thời không bị lặp nhân vật hay lặp cùng một đoạn đường.
  - **Ảnh AI kém CARLA:** Không có nhãn tự động kèm theo nên phải tự vẽ box thủ công, không có sẵn mask segmentation, depth hay thông số visibility chính xác. Khó kiểm soát chặt vị trí và tỷ lệ che khuất từng vật thể theo ý muốn, lại có thể gặp lỗi chữ biển hiệu hoặc méo hình học (đặc biệt trên các mô hình nhỏ như SD 1.5).
