# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn câu trả lời dựa trên quy chế, kèm trích dẫn và cảnh báo khi thiếu căn cứ | Cán bộ học vụ kiểm nguồn, sửa và tự quyết định gửi; không nhập dữ liệu cá nhân thật | Không cần: điểm xuất phát | Dữ liệu: chỉ dùng quy chế được phép và còn hiệu lực; Hạ tầng: lưu bản nháp, nguồn và nhật ký; Tuân thủ: báo rõ đang dùng AI, không đưa dữ liệu cá nhân; Con người: cán bộ học vụ chịu trách nhiệm kiểm và gửi | 100% | Cán bộ học vụ |
| Mức 1 · Hỗ trợ có duyệt | Soạn bản nháp và gắn nguồn; phát hiện câu hỏi nhạy cảm/không chắc để đề xuất chuyển người | Cán bộ học vụ duyệt mọi câu trả lời trước khi gửi, sửa sai và ghi lỗi | Trên ≥500 câu hỏi học vụ đại diện: độ đúng và trích nguồn hợp lệ ≥95%; 0 lỗi nghiêm trọng trên 1.000 ca kiểm (lỗi thật <0,3% theo quy tắc ba); Trưởng bộ phận học vụ xác nhận bộ đề và kết quả | Dữ liệu: bộ đề chuẩn ≥500 câu có đáp án, nguồn và chủ đề; Hạ tầng: lưu phiên bản nguồn, nhật ký và hàng chờ duyệt; Tuân thủ: thông báo AI, quyền dùng tài liệu và quy trình dữ liệu cá nhân được duyệt; Con người: cán bộ học vụ duyệt 100%, có người phụ trách sự cố | 100% | Cán bộ học vụ |
| Mức 2 · Tự động một phần | Tự gửi câu trả lời cho FAQ rủi ro thấp, nằm trong nguồn còn hiệu lực; tự chuyển câu ngoài phạm vi, nhạy cảm hoặc độ tin cậy thấp sang cán bộ | Cán bộ xử lý mọi ca chuyển lên và kiểm tra ngẫu nhiên câu đã tự gửi; có quyền tắt tự động | Trên ≥500 FAQ đại diện: độ đúng và trích nguồn hợp lệ ≥97%; 0 câu trả lời tự động sai nghiêm trọng trên 1.000 ca kiểm (lỗi thật <0,3%); phát hiện/chuyển đúng ≥95% trên ≥200 ca nhạy cảm hoặc ngoài phạm vi; Trưởng bộ phận học vụ và phụ trách tuân thủ xác nhận | Dữ liệu: bộ đề ≥500 câu, bao phủ FAQ và ca ngoài phạm vi; Hạ tầng: kho có ngày hiệu lực, nhật ký, giám sát và nút dừng; Tuân thủ: phân loại rủi ro, quyền dữ liệu và thông báo người dùng được duyệt; Con người: cán bộ trực nhận ca chuyển, kiểm mẫu và có quyền lùi về Mức 1 | 20% | Cán bộ học vụ; phụ trách tuân thủ xác nhận phạm vi |
| Mức 3 · Tự động có giám sát | Tự xử lý FAQ đã qua cổng trong giờ hoạt động; từ chối hoặc chuyển mọi ca nhạy cảm, ngoài phạm vi hay thiếu nguồn; theo dõi lỗi và xu hướng | Người phụ trách theo dõi bảng số liệu, kiểm mẫu, xử lý khiếu nại và dừng/lùi mức khi vượt ngưỡng | Trên ≥500 FAQ đại diện: độ đúng và trích nguồn hợp lệ ≥97%; 0 lỗi nghiêm trọng trên ≥3.000 ca kiểm (lỗi thật <0,1%); phát hiện/chuyển đúng ≥95% trên ≥200 ca nhạy cảm hoặc ngoài phạm vi; duy trì 4 tuần liên tiếp; lãnh đạo học vụ và phụ trách tuân thủ ký xác nhận | Dữ liệu: bộ đề cập nhật theo phiên bản, có ca kiểm lỗi; Hạ tầng: giám sát liên tục, cảnh báo, lưu vết và nút dừng đã thử; Tuân thủ: rà soát định kỳ quyền dữ liệu và sự cố; Con người: có người trực, người nhận ca chuyển và người có quyền dừng hệ thống | 5% | Lãnh đạo học vụ; phụ trách tuân thủ xác nhận |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 500 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 200 đồng
- Số phút mỗi lần duyệt: 2 phút
- Chi phí một giờ của người duyệt: 120.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 12.000 đồng
- Nguồn các số trên: Ước lượng ban đầu của nhóm, chưa có CS9 hay báo giá thực tế: giả định mỗi lượt hỏi tiết kiệm 6 phút cán bộ học vụ (6 ÷ 60 × 120.000 = 12.000 đồng), duyệt mất 2 phút; mô hình 500 đồng và hạ tầng 200 đồng mỗi lượt là giả định để tính thử. Cần đo 100 câu và thay bằng báo giá thật trước khi quyết định đầu tư.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 4.700 | 61% |
| Mức 1 | 100% | 4.700 | 61% |
| Mức 2 | 20% | 1.500 | 88% |
| Mức 3 | 5% | 900 | 93% |

- Kết luận từ bảng C: Với các ước lượng hiện tại, biên đạt mức tối thiểu 60% ngay ở Mức 0–1, nhưng Mức 1 cần giữ vai trò duyệt an toàn chứ không phải đích kinh tế. Mức 2 là đích thử nghiệm ban đầu vì giảm thời gian duyệt mà vẫn giới hạn tự động ở FAQ rủi ro thấp; chỉ lên Mức 3 sau khi đủ cỡ mẫu, đạt cổng và xác nhận lại chi phí bằng số đo thực tế. Nếu thời gian tiết kiệm thực tế hoặc giá mô hình khác giả định, phải tính lại bảng trước khi quyết định.
