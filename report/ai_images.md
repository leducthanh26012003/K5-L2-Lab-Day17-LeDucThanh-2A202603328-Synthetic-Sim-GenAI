# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16, thư viện `diffusers`) chạy trên Google Colab GPU T4. Mỗi ảnh 768×432, 30 bước, guidance 7,5, seed cố định (1700 + 100 × số nhóm + số thứ tự), có negative prompt. Prompt, seed và tham số của từng ảnh ghi trong [`ai_images/provenance.json`](../ai_images/provenance.json). Giấy phép CreativeML OpenRAIL-M, xem `data/class_pack/LICENSES/SD15.md`.
- Prompt (ghi các prompt đã dùng): mọi prompt bắt đầu bằng `realistic dashcam photo, view from the driver seat, eye level, `, sau đó:
  - G1: `Vietnamese residential street, a child stepping out from behind a parked city bus, daytime`
  - G2: `Hanoi street at night, heavy rain, a pedestrian crossing the road, wet road reflections, headlights`
  - G3: `narrow Vietnamese alley in daytime, parked cars along the wall, people walking`
  - G4: `Vietnamese road in dense fog, a bus and cars ahead, a person standing on the roadside`
  - G5: `crowded Vietnamese city street at rush hour, buses, cars and pedestrians`
  - Negative prompt chung: `distorted body, extra limbs, deformed face, warped wheels, melted car, duplicate objects, cartoon, illustration, painting, text, watermark, blurry`
- Số ảnh sinh ra: 35 (7 ảnh mỗi nhóm)            Số ảnh giữ lại: 24 (G1 4, G2 5, G3 7, G4 4, G5 4); loại 11 ảnh, lý do từng ảnh ghi trong `provenance.json`. Gán 86 box: 50 `car`, 26 `person`, 10 `bus`; ảnh nào cũng có ít nhất 1 box.
- Lỗi thường gặp ở ảnh AI:
  - Không theo đúng kịch bản: 3/7 ảnh G1 không có trẻ em hoặc không có xe buýt; 3/7 ảnh G4 chỉ là đường sương mù trống.
  - Sai góc nhìn: G2 hay ra ảnh nghệ thuật chụp sát mặt nước (bokeh, vệt đèn), G5 hay ra góc nhìn từ trên cao như flycam, không phải camera trên xe (loại 5 ảnh vì lý do này).
  - Chữ trên xe buýt và biển hiệu méo, vô nghĩa; bánh xe và xe máy ở xa bị biến dạng; trẻ em ngồi một mình trên xe máy (g1_03) là chi tiết phi thực tế.
  - Ảnh đêm mưa bị nhòe chuyển động, vật thể khó tách khỏi đèn nên khó gán box chính xác.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: bối cảnh Việt Nam đa dạng (ngõ hẹp, nhà ống, xe máy, dây điện), nhiều loại xe buýt và xe con khác nhau, mưa và sương mù thấy rõ trong ảnh, mật độ giao thông đông thật sự (G5), có trẻ em, điều lô CARLA thiếu hoàn toàn.
  - Kém: không có nhãn sẵn, phải gán tay; không điều khiển được chính xác vị trí, khoảng cách, số lượng vật như tham số CARLA; hay sai kịch bản và sai góc nhìn nên phải sinh dư rồi lọc (11/35 ảnh bị loại); chi tiết nhỏ (chữ, bánh xe, tay chân) dễ biến dạng nên không dùng được để học hình dạng chi tiết; không có độ sâu, mask hay visibility như lô CARLA.
