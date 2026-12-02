# LocalAI

> *Điều gì chưa tự tay dựng lại từ đầu, mình mới chỉ mượn dùng chứ chưa thật sự hiểu.*

Dự án này không phải một cuộc chạy đua tính năng, cũng không nhằm tạo ra thứ gì trông giống sản phẩm lớn. Nó chỉ là một khoảng lặng kỹ thuật — nơi mình tự tay ghép từng mảnh nhỏ nhất, để hiểu những gì đang diễn ra bên dưới, và để giữ cho đầu óc mình không bị mài mòn bởi sự tiện lợi.

---

## Những điều cần nhớ

**Mình là người nghĩ, AI chỉ là dụng cụ.**  
Công cụ giỏi đến đâu cũng chỉ nên giúp mình nhìn rõ hơn, không nên nghĩ hộ hay chọn hộ. Một câu trả lời đi qua máy mà không đi qua sự hiểu biết của mình thì chưa phải tri thức của mình.

**Đi từ cái thô trước khi chạm tới cái tiện.**  
Cứ bắt đầu bằng thứ trần trụi nhất: một yêu cầu HTTP, một tệp văn bản, một vài dòng Python thuần. Chưa vội cài thêm thư viện hay khung làm việc lớn. Chỉ bước sang lớp trừu tượng cao hơn khi đã tự tay đụng vào giới hạn của lớp bên dưới và hiểu rõ mình đang đánh đổi điều gì.

**Sống thuận theo giới hạn thật.**  
Chiếc máy này có giới hạn của nó — 4 GB VRAM, 16 GB RAM. Một ngày cũng chỉ có chừng đó sự tỉnh táo. Giới hạn không phải điều đáng phàn nàn; nó là thứ giữ mình khỏi sự cầu kỳ vô ích, buộc từng dòng code phải gọn, từng giả thuyết phải được đo lại bằng con số thật.

**Mỗi ngày một mảnh nhỏ, nhưng phải thật.**  
Không cần tham xây một kiến trúc rộng lớn khi viên gạch đầu tiên còn chưa vững. Làm một việc nhỏ thôi, chạy được, quan sát được, rồi tự giải thích lại được bằng ngôn từ của chính mình. Hiểu sâu một cơ chế vẫn bền hơn lắp ghép vội vã mười thứ mơ hồ.

**Sửa được thì mới gọi là của mình.**  
Thứ gì khi trục trặc mà mình chỉ biết đứng nhìn hoặc đi xin lời giải thì mình vẫn đang lệ thuộc vào nó. Viết sao cho chính mình của nhiều tháng sau mở lại vẫn đọc được bình thản, hiểu được mạch suy nghĩ, và tự tay sửa được.

---

## Trước khi bắt đầu hôm nay

Ngừng lại một chút trước khi gõ dòng đầu tiên:

- Hôm nay mình thật sự muốn hiểu rõ *một điều gì*?
- Việc nhỏ nhất có thể tự viết, tự chạy và tự kiểm chứng trong buổi này là gì?
- Mình đang làm vì muốn hiểu tới nơi, hay chỉ đang vội cho xong?

---

## Khi nào nên dừng lại

Nên đặt tay xuống và nhìn lại nếu nhận ra mình đang:

- Cài thêm công cụ mới trước khi biết cách đơn giản nhất thiếu ở đâu.
- Chấp nhận một đoạn code chạy được mà không thực sự hiểu vì sao nó chạy.
- Dành thời gian vẽ cho tương lai xa thay vì chạm vào câu hỏi ngay trước mắt.
- Đoán chừng thay vì tự đo.

---

*Chậm lại một nhịp. Bắt đầu từ trang giấy trắng.*
