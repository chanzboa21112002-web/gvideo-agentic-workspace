# Các chế độ phân tích

Mỗi mục `## <tên>` là một chế độ, script đọc đúng khối `text` ngay dưới nó làm prompt. Thêm chế độ thì
thêm một mục theo đúng khuôn này, không phải sửa script. `{hoi}` là chỗ điền câu hỏi của người dùng (`--hoi`).

Sáu chế độ rút từ những gì video *Agentic Video Understanding* nêu (tóm tắt bài giảng, cắt highlight,
bắt lỗi trong bản ghi màn hình) cộng bốn việc Google liệt kê trong docs (tìm đúng khoảnh khắc, mò kim
đáy bể trong video dài, phát hiện bất thường, đếm vật/hành động).

Luật chung cho mọi prompt: mốc thời gian dạng `MM:SS` (hoặc `H:MM:SS`), trả lời tiếng Việt, không thấy
thì nói không thấy, không đoán cho đủ.

## tom-tat — tóm tắt bài giảng, podcast, buổi họp

```text
Xem video này và tóm tắt bằng tiếng Việt.

1. Một đoạn 3–4 câu: video nói về gì, cho ai, kết luận chính là gì.
2. Bảng các mốc quan trọng: | Mốc | Nội dung | Vì sao đáng chú ý |. Mốc dạng MM:SS (hoặc H:MM:SS).
   Chỉ ghi mốc đã tự xem lại đoạn đó, không ước lượng.
3. Ba ý đáng nhớ nhất, mỗi ý kèm mốc thời gian.
4. Ngữ cảnh: thứ người xem cần biết trước mới hiểu được video (thuật ngữ, bối cảnh), nếu có.

Không thấy thì ghi "không thấy", không đoán.
```

## highlight — khoảnh khắc đáng cắt thành clip ngắn

```text
Tìm các khoảnh khắc đáng cắt thành clip ngắn (thể thao: bàn thắng, pha cứu thua, tình huống gây tranh cãi;
nội dung khác: câu nói đắt, cao trào, đoạn bất ngờ).

Trả về bảng: | # | Bắt đầu | Kết thúc | Chuyện gì xảy ra | Vì sao đáng cắt | Gợi ý tiêu đề clip |.
Bắt đầu–kết thúc dạng MM:SS, mỗi clip 5–60 giây, lùi bắt đầu vài giây để người xem kịp hiểu bối cảnh.
Xếp theo độ đáng xem giảm dần. Tối đa 10 clip. Chỉ ghi mốc đã tự xem lại, không ước lượng.
Trả lời tiếng Việt.
```

## loi — bắt lỗi trong bản ghi màn hình

```text
Đây là bản ghi màn hình. Tìm mọi chỗ có lỗi: thông báo lỗi, mã lỗi, stack trace, cảnh báo đỏ/vàng,
thao tác bị từ chối, màn hình treo, kết quả khác với điều người dùng đang cố làm.

Với mỗi lỗi trả về:
- Mốc MM:SS lúc lỗi hiện ra
- Chép NGUYÊN VĂN chữ lỗi đọc được trên màn hình (không dịch, không sửa). Đọc không rõ thì ghi "[mờ]".
- Người dùng đang làm gì ngay trước đó (mốc + thao tác)
- Nguyên nhân có thể, ghi rõ là phỏng đoán
- Cách sửa gợi ý, nếu có

Cuối cùng: lỗi nào là gốc, lỗi nào kéo theo. Không thấy lỗi thì nói rõ là không thấy. Trả lời tiếng Việt.
```

## tim — tìm đúng khoảnh khắc

```text
Tìm trong video: {hoi}

Trả về mọi lần nó xuất hiện: | Mốc | Đã thấy gì (mô tả cụ thể) | Chắc chắn đến đâu (chắc / khá chắc / không chắc) |.
Mốc dạng MM:SS, chính xác tới giây. Chỉ ghi mốc đã tự xem lại đoạn đó.
Không tìm thấy thì nói thẳng "không thấy", và kể đã xem những đoạn nào. Trả lời tiếng Việt.
```

## dem — đếm vật hoặc hành động

```text
Đếm trong video: {hoi}

1. Con số cuối cùng.
2. Bảng từng lần: | # | Mốc MM:SS | Mô tả ngắn |.
3. Trường hợp không chắc có tính hay không: liệt kê riêng, nói vì sao.
Không đoán cho tròn số. Trả lời tiếng Việt.
```

## hoi — câu hỏi tự do

```text
{hoi}

Trả lời dựa trên chính video, mỗi ý kèm mốc thời gian MM:SS làm bằng chứng.
Phần nào video không nói tới thì ghi rõ là video không nói, không lấy kiến thức ngoài lấp vào.
Trả lời tiếng Việt.
```

## soi-2ch — QA bắt lỗi video thành phẩm 2ch / Sukatto (9:16)

```text
Đây là video thành phẩm dọc 9:16 dòng truyện 2ch / Sukatto (phong cách minh họa Irasutoya). Hãy soi kỹ từng giây để bắt mọi lỗi hình ảnh, bố cục, âm thanh và nhịp dựng nhằm gửi sang kỹ sư sửa code dựng video.

Kiểm tra đủ 6 hạng mục sau và chỉ ghi lỗi thực sự nhìn/nghe thấy (mỗi lỗi BẮT BUỘC kèm mốc MM:SS chính xác tới giây):
1. **Dải tiêu đề & vùng an toàn (27% phía trên + vùng phụ đề dưới):** Tiêu đề có che mặt/đầu nhân vật không? Chữ Nhật có bị tràn khung, cắt chữ, lỗi font hoặc khó đọc không?
2. **Bố cục nhân vật (chống đè & cắt khung):** Hai nhân vật có đứng dính/đè lên nhau không? Có cảnh nào bị mất trán/đỉnh đầu, cắt cụt bất thường, hoặc viền trắng/lủng áo do tách nền lỗi không?
3. **Biểu cảm & chuyển động:** Người nói có nhép miệng khớp tiếng không? Người nghe khi đứng cùng khung có bị đơ cứng đứng yên bất tự nhiên không? Biểu cảm/tư thế có khớp với cảm xúc lời thoại và giọng đọc không?
4. **Hiệu ứng & thẻ chèn (VFX / Insert Card):** Zoom, rung, aura, hiệu ứng mặt hoặc thẻ tin nhắn/văn bản có bị lệch vị trí mặt, che phụ đề hoặc quá rối không?
5. **Nhịp độ & âm thanh:** Có khoảng lặng trống > 0.5 giây giữa các lượt thoại làm tụt nhịp không? Giọng đọc có bị đè chữ khó nghe, méo tiếng, hoặc nhạc nền/SFX át tiếng nói không?
6. **Sai logic / dính rác:** Có chữ lạ, tay thừa, đạo cụ sai ngữ cảnh, đổi trang phục nhân vật giữa chừng không?

Trả kết quả theo đúng cấu trúc bằng tiếng Việt:
- **Chấm điểm nhanh:** ĐẠT / CẦN SỬA NHẸ / LỖI NẶNG + tóm tắt 2–3 câu.
- **Bảng lỗi chi tiết:** | # | Mốc MM:SS | Hạng mục | Mức độ (NẶNG / VỪA / NHẸ) | Mô tả cụ thể đã thấy/nghe | Gợi ý sửa (kịch bản / bố cục / lip-sync / âm thanh / phụ đề) |.
- **Top 3 việc cần sửa ưu tiên nhất** để gửi sang Claude chỉnh code ngay.

Không thấy lỗi ở mục nào thì ghi rõ "không thấy lỗi", không bịa cho đủ.
```

## mo-xe-doi-thu — mổ xẻ video đối thủ 2ch / Sukatto JP để tối ưu sản xuất

```text
Đây là video tham khảo của kênh đối thủ dòng truyện 2ch / Sukatto Nhật Bản. Hãy mổ xẻ kỹ công thức giữ chân người xem bằng tiếng Việt để đội sản xuất tối ưu kịch bản, đạo diễn và dựng hình.

Trả về đủ 5 phần, MỌI nhận định đều phải bám mốc MM:SS thực tế đã xem:
1. **Hook 3 giây đầu (00:00–00:03):** Giây 00:00 mở màn bằng gì (thoại trực tiếp giữa chừng, tiếng hét, tình huống sốc, thẻ tiêu đề)? Cách giật tít trên dải tiêu đề (tỉ lệ chiếm màn hình, màu sắc, cách ngắt dòng).
2. **Cấu trúc 3 hồi & nhịp truyện:** Chia mốc MM:SS cho Mở bài / Leo thang xung đột / Cao trào phản đòn (Sukatto) / Kết. Ước lượng tốc độ thoại và khoảng nghỉ giữa các lượt lời.
3. **Bảng mổ xẻ nhịp chuyển cảnh (tối đa 20 mốc tiêu biểu):** | Mốc MM:SS | Bố cục (1 người / 2 người / cận mặt / thẻ chèn) | Biểu cảm & hành động nhân vật | Hiệu ứng (zoom, rung, nền cảm xúc, SFX) | Tác dụng giữ chân |.
4. **Âm thanh & thoại:** Tỉ lệ lời thoại trực tiếp so với dẫn chuyện, cách đổi giọng nam/nữ/già/trẻ, cách dùng BGM chuyển hồi và SFX nhấn đòn.
5. **3–5 kỹ thuật cụ thể đáng học nhất** để áp dụng ngay vào dây chuyền sản xuất video tự động.

Chỉ ghi những gì thực sự thấy/nghe trong video, không suy đoán thêm.
```

## quet-vai — quét danh sách nhân vật trong video phục vụ kho_vai

```text
Hãy quét toàn bộ các nhân vật xuất hiện trong video này để phục vụ việc phân loại và bổ sung kho nhân vật (không sao chép nguyên mẫu, chỉ ghi đặc điểm thiết kế và đề xuất thay đổi).

Với mỗi nhân vật xuất hiện, trả về:
1. **Bảng tổng hợp nhân vật:** | # | Vai trò trong truyện | Giới (`nam`/`nu`) | Nhóm tuổi (`20s`/`30s`/`40s`/`50s`/`60s`/`70s+`) | Dấu nhận diện (kiểu tóc + màu áo chủ đạo + phụ kiện/đặc thù ngoại hình) | Mốc MM:SS rõ mặt nhất | Các biểu cảm & hành động nổi bật đã dùng |.
2. **Đề xuất vẽ lại tách bản quyền (Luật A9 — đổi >= 3 yếu tố):** Với mỗi nhân vật đáng bổ sung, đề xuất rõ 3+ yếu tố cần thay đổi (kiểu tóc, màu trang phục, phụ kiện, dáng mặt/thể trạng) và `ma_vai` gợi ý (chữ thường không dấu, gạch dưới).
3. **Nhận xét nhanh:** Nhân vật nào là tuyến chính gánh drama, nhân vật nào là vai phụ cameo, đặc điểm ngoại hình nào (béo/gầy/hói/râu/kính/trang phục nghề nghiệp) giúp người xem nhận ra tính cách ngay trong 1 giây đầu.

Chỉ liệt kê nhân vật thực sự xuất hiện kèm mốc MM:SS chính xác. Trả lời tiếng Việt.
```
