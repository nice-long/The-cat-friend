# Boris cho Minecraft Bedrock (bản fan, đang phát triển)

> Dự án **fan độc lập**, lấy cảm hứng từ mod **Boris** (Java/Fabric 1.21.1) của **Роберт До Нила** ([@Roberto_Danilio](https://www.youtube.com/@Roberto_Danilio)).
> Mod gốc: https://www.planetminecraft.com/mod/a-mod-for-a-new-and-smart-friend-named-boris-1-21-1-fabric/
> Dự án này **không phải bản chính thức** và không liên quan tới tác giả. Toàn bộ code, model và texture được **viết lại từ đầu**, không dùng bất cứ tài nguyên nào từ mod gốc.

Boris là một người bạn đồng hành tự quyết định việc cần làm, không phải AI thật: mọi hành vi và câu thoại đều viết sẵn.

## Trạng thái
Chưa kiểm tra đầy đủ trong game. Có thể còn lỗi.

## Cài đặt
1. Mở `Boris.mcaddon` bằng Minecraft (tự import Behavior Pack và Resource Pack).
2. Tạo world mới, bật cả hai pack. Không cần bật Beta APIs.
3. Vào world, Boris tự xuất hiện. Mất Boris thì gõ `/scriptevent boris:spawn`.
4. Bấm vào Boris để mở menu.

## Lộ trình
| Giai đoạn | Nội dung | Tình trạng |
|---|---|---|
| 0 | Di chuyển: đi bộ, chạy, đi lùi, lén lút (sneak), tự chọn theo tình huống | Đã viết, cần test |
| 1 | Tâm trạng, đói, tự ăn và để dành đồ, túi đồ riêng, nhật ký, thoát lava/lửa/nước, tránh creeper/warden/wither, núp sau lưng khi yếu máu | Đã viết, cần test |
| 2 | Nhặt đồ, đặt đuốc khi tối, lò nung, giường, nhiệm vụ đơn giản | Chưa làm |
| 3 | Chặt cây, đào quặng, chế đồ | Chưa làm |
| 4 | Chiến đấu nâng cao (khiên, cung, kiếm phối hợp) | Chưa làm |

## Giới hạn của Bedrock
Boris là mob, không phải player thật: Script API không cho mob tự tìm đường tới tọa độ bất kỳ, không có API chế đồ, và mob không dùng khiên hay cung như người chơi. Vì vậy bản này đơn giản hơn mod Java gốc, và việc thoát hiểm dùng dịch chuyển tới chỗ an toàn gần nhất.

## Cấu trúc
- `Boris_BP/`: Behavior Pack (entity JSON và script trong `scripts/`)
- `Boris_RP/`: Resource Pack (model, animation, skin)
- Tâm trạng được gửi sang client qua property `boris:mood` (0 đến 10), để làm biểu cảm mắt sau này.

## License
Chọn một cho phần code của bạn (ví dụ MIT hoặc CC BY-NC). License này chỉ áp dụng cho phần bạn tự viết, không áp lên ý tưởng gốc của tác giả mod Boris.
