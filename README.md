def choose_move(state):
    """
    Bot VuaCóc - chiến thuật 3-2-3
    --------------------------------
    Ưu tiên:
    1. Ghi bàn ngay nếu có.
    2. Đưa tuyến đầu (knight) áp sát Vua Cóc đối phương.
    3. Tuyến giữa (bishop) hỗ trợ tấn công.
    4. Tuyến cuối (rook, queen) giữ gần Vua nhà để phòng thủ.
    5. Tránh kéo hậu vệ/thủ môn đi quá xa nếu không cần thiết.
    """

    import math
    import random

    legal_moves = state.get("legalMoves", [])
    if not legal_moves:
        return None

    pieces = state["board"]["pieces"]
    my_team = state["yourTeam"]

    # =========================
    # 1. Nếu có nước ghi bàn -> đi ngay
    # =========================
    for move in legal_moves:
        if move.get("kind") == "goal":
            return move

    # =========================
    # Tìm vua mình và vua địch
    # =========================
    my_king = None
    enemy_king = None

    for piece in pieces.values():
        if not piece.get("active", True):
            continue

        if piece["piece_type"] == "king":
            if piece["team"] == my_team:
                my_king = piece
            else:
                enemy_king = piece

    # Nếu thiếu dữ liệu thì chọn ngẫu nhiên
    if enemy_king is None:
        return random.choice(legal_moves)

    enemy_row = enemy_king["position"]["row"]
    enemy_col = enemy_king["position"]["col"]

    if my_king:
        my_row = my_king["position"]["row"]
        my_col = my_king["position"]["col"]
    else:
        my_row = my_col = 0

    best_move = None
    best_score = -10**18

    # =========================
    # Chấm điểm từng nước đi
    # =========================
    for move in legal_moves:
        piece = pieces.get(move["pieceId"])
        if not piece:
            continue

        piece_type = piece["piece_type"]

        dest_row = move["dest"]["row"]
        dest_col = move["dest"]["col"]

        score = 0

        # Khoảng cách tới vua địch
        dist_enemy = abs(dest_row - enemy_row) + abs(dest_col - enemy_col)

        # Khoảng cách tới vua mình
        dist_my = abs(dest_row - my_row) + abs(dest_col - my_col)

        # -------------------------
        # Tuyến đầu: Knight
        # -------------------------
        if piece_type == "knight":
            score += 10000
            score += (100 - dist_enemy) * 50

        # -------------------------
        # Tuyến giữa: Bishop
        # -------------------------
        elif piece_type == "bishop":
            score += 6000
            score += (100 - dist_enemy) * 30

        # -------------------------
        # Hậu vệ
        # -------------------------
        elif piece_type == "rook":
            score += 3000
            score += (50 - min(dist_my, 50)) * 40
            score += (100 - dist_enemy) * 5

        # -------------------------
        # Thủ môn
        # -------------------------
        elif piece_type == "queen":
            score += 2000
            score += (40 - min(dist_my, 40)) * 60

        # -------------------------
        # Vua Cóc
        # -------------------------
        elif piece_type == "king":
            score -= 5000
            score -= dist_my * 30

        # Thưởng nhẹ nếu áp sát vua địch
        score += max(0, 30 - dist_enemy) * 20

        # Thêm ngẫu nhiên nhỏ để tránh lặp
        score += random.random()

        if score > best_score:
            best_score = score
            best_move = move

    if best_move is not None:
        return best_move

    return random.choice(legal_moves)
