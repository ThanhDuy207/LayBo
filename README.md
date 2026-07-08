Hãy viết cho tôi một hàm Python tên choose_move(state) để làm bot chơi game cờ chiến thuật VuaCóc. Code chạy trong Pyodide (Python trong trình duyệt) — CHỈ dùng thư viện chuẩn (vd random, math), KHÔNG import thư viện ngoài, KHÔNG fetch/mạng, chỉ một hàm thuần túy.

LUẬT CHƠI TÓM TẮT:
- Cờ 2 đội A/B trên bàn ~9x10, quân theo cờ vua: king (Vua Cóc), queen (Thủ môn), rook (Hậu vệ), bishop (Tiền vệ), knight (Tiền đạo).
- KHÔNG ăn quân. Thắng bằng cách GHI BÀN: đưa một quân của mình vào đúng ô Vua Cóc đối phương đang đứng.
- Mọi ràng buộc phức tạp (liên kết đồng đội, việt vị, khung thành) ĐÃ được hệ thống tính sẵn — danh sách state["legalMoves"] chỉ chứa nước hợp lệ 100%, bot CHỈ CẦN CHỌN 1 phần tử trong đó.

DỮ LIỆU ĐẦU VÀO (tham số state là dict):
- state["yourTeam"]: "A" hoặc "B" (đội của tôi)
- state["board"]["rows"], state["board"]["cols"]: kích thước bàn
- state["board"]["pieces"]: dict id -> quân cờ, mỗi quân là dict:
  {"piece_id": str, "team": "A"|"B", "piece_type": "king"|"queen"|"rook"|"bishop"|"knight", "position": {"row": int, "col": int}, "active": bool}
- state["legalMoves"]: list nước đi hợp lệ, mỗi phần tử là dict:
  {"pieceId": str, "dest": {"row": int, "col": int}, "kind": "normal"|"goal"}
  ("kind" == "goal" nghĩa là nước này GHI BÀN NGAY)

YÊU CẦU ĐẦU RA:
- return đúng 1 phần tử của state["legalMoves"] (hoặc dict {"pieceId": ..., "dest": {"row": ..., "col": ...}} y hệt một phần tử trong đó).
- Hàm phải trả kết quả trong dưới 2 giây, không vòng lặp vô hạn.

CHIẾN THUẬT TÔI MUỐN: [mô tả ý tưởng của bạn ở đây — ví dụ: "ưu tiên ghi bàn, nếu không thì đưa Tiền đạo (knight) áp sát Vua địch, giữ Thủ môn gần Vua nhà"]

Chỉ trả về hàm choose_move hoàn chỉnh kèm comment tiếng Việt.
