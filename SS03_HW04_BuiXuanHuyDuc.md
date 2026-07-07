1. Đáp án lựa chọn
Phương án C là phương án thể hiện đúng nhất quy trình Iterative Prompting.

2. Phân tích chi tiết
Tại sao chọn Phương án C?
Phương án C tuân thủ nghiêm ngặt chu kỳ vòng lặp tối ưu (Đánh giá -> Nhận diện lỗi -> Tinh chỉnh):
Đánh giá & Nhận diện lỗi: Người dùng phát hiện đoạn code của AI chạy chậm ($O(n)$) do vòng lặp duyệt đến $n-1$.
Tinh chỉnh (Prompt tiếp theo): Giữ nguyên ngữ cảnh cũ để AI nhớ cuộc hội thoại, đồng thời đưa ra chỉ dẫn rõ ràng (yêu cầu dùng Math.sqrt(n)) và giải thích lý do tối ưu ($O(\sqrt{n})$) để AI sửa lại cho đúng.

