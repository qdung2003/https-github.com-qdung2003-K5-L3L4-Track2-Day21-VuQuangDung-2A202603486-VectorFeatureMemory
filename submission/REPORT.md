# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Quang Dũng · MSSV: 2A202603486 · Mã học viên: `2A202603486`

**Máy đo:** Intel Core i7-1255U, 10 lõi vật lý / 12 luồng, RAM khả dụng cho hệ điều hành 15,64 GiB, Windows 11 build 26200. Dùng `compose.yaml`: Postgres ghim CPU 0–3, Qdrant 4–7, mỗi container giới hạn 3 GiB. Chỉ hai container lab chạy khi đo. RAM trong bảng B1 là bộ nhớ container, không phải riêng index. Các lần đo bổ sung dùng `PGHOSTADDR=127.0.0.1`, `PYTHONUTF8=1`; không thay code frozen hay tài nguyên container.

**Phạm vi:** bản nháp có AI hỗ trợ, cần học viên duyệt trước khi nộp. Số thực nghiệm dẫn CSV/JSON; phép tính, giả định thiết kế và dự báo được ghi riêng. Kết quả lỗi được giữ nguyên, không sửa tay. PaySim, dữ liệu chi nhánh tổng hợp và Cohere trả lời các câu hỏi khác nhau, không được suy diễn trực tiếp chất lượng gian lận từ Cohere. Các điểm có lỗi ở sweep/ramp không được dùng làm bằng chứng đạt SLO. Số trang cần kiểm tra ở bản in; Markdown không cố định khổ giấy hoặc phân trang.

## Phần A: ngân sách SLO

**A1 — Ngân sách thiết kế, không phải số đo:**

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Nhận yêu cầu, xác thực, truyền giữa các dịch vụ |
| Lấy feature | 15 | Tra trạng thái và tổng hợp thông tin trước giao dịch |
| Rule engine | 10 | Kiểm các luật bắt buộc |
| Tra vector | 25 | Dành tối đa một phần tư ngân sách cho similarity lookup |
| Chấm điểm model | 15 | Kết hợp feature với tín hiệu hàng xóm |
| Lưu quyết định và audit | 5 | Ghi nhận kết quả có thể truy vết |
| Dự phòng | 10 | Biến động tải và chi phí chưa mô hình hóa |

Tổng là 100 ms. SLO đặt trên p99 vì trung bình che các giao dịch chậm; một đuôi dài có thể làm bước phê duyệt vượt hạn dù trung bình tốt. Đây là cách phân bổ ngân sách, không phải chứng minh p99 toàn luồng bằng tổng các p99 thành phần: cần đo end-to-end và xem tương quan giữa các bước.

**A2 — Exact:** [fraud.csv](../results/fraud.csv), `index=none`, có p50 **14,996 ms**, p99 **26,959 ms**, recall **1**, catch@1% **0,8915**. Trên bộ nhớ khoảng 70 nghìn dòng × 10 chiều, exact đã hơi vượt ngân sách 25 ms của máy này. Có thể tối ưu exact trước, nhưng không được kết luận nó đã đạt SLO. Với giả định thời gian tăng tuyến tính theo số dòng và còn giữ nguyên điều kiện phần cứng/cache, tăng 10 lần cho p99 khoảng 269,59 ms; điểm 25 ms tương ứng khoảng `N_hiện_tại × 25 / 26,959 ≈ 0,927 × N_hiện_tại`. Đây chỉ là ngoại suy, không phải ngưỡng ANN phổ quát.

**A3 — Đầu gối và Little:** dùng lượt ramp lúc 23:48–23:50 trong [ramp.csv](../results/ramp.csv), không dùng các lượt cũ QPS=0 và `nan`.

| Client | QPS | Mean (ms) | p99 (ms) | L = QPS × mean / 1000 |
|---:|---:|---:|---:|---:|
| 4 | 779,1 | 5,13 | 9,45 | 4,00 |
| 8 | 1.003,1 | 7,98 | 18,08 | 8,00 |
| 16 | 1.023,6 | 15,64 | 40,64 | 16,01 |
| 32 | 944,3 | 33,96 | 109,36 | 32,07 |

Đầu gối ở khoảng 8 client: tăng lên 16 gần như không tăng QPS nhưng p99 vượt SLO. Little khớp số client, phù hợp closed loop. Cận dưới theo tải đọc là `ceil(2000 / 1003,1) = 2` bản sao tương đương máy đo; hai bản sao gần như không có dư địa, chưa tính failover, tải ghi và chi phí phân phối. Vì vậy đây không phải cấu hình production đã được bảo đảm. [ramp.png](../results/ramp.png) do CLI sinh còn lỗi hiển thị trục p99 khi trộn các dòng `nan` cũ; kết luận dùng CSV, không đọc giá trị từ trục ảnh đó.

## Phần B: index và đánh đổi

**B1 — Điểm có núm search nhỏ nhất đạt recall ≥ 0,90 trong sweep đã đo:** `--opt` đều là chuỗi rỗng, tức build mặc định. Nguồn: [sweep.csv](../results/sweep.csv), các lượt 23:54–23:59; [pareto.png](../results/pareto.png).

| Engine | Build (s) | Dung lượng (MB) | RAM container (MB) | `--set` | Recall | QPS, 8 client | p99 tải (ms) | Lỗi |
|---|---:|---:|---:|---|---:|---:|---:|---:|
| pg-hnsw | 82,1 | 371,1 | 886,5 | ef_search=20 | 0,9027 | 1.389,4 | 14,66 | 0 |
| pg-vchordrq | 14,1 | 394,3 | 895,0 | probes=10 | 0,9054 | 1.242,9 | 14,33 | 0 |
| qd-int8 | 11,1 | 755,0 | 995,3 | ef=32 | 0,9070 | 1.175,5 | 12,47 | 8 |

VectorChord build nhanh hơn HNSW khoảng **5,82 lần** trong hai lượt này; đổi lại tại các điểm chọn, QPS thấp hơn và dung lượng index lớn hơn. IVF thu hẹp vùng tìm bằng cụm, RaBitQ giảm chi phí đánh giá khoảng cách; probes tăng thì recall tăng nhưng phải xét nhiều ứng viên hơn. Không kết luận mọi dataset đều có cùng tỉ lệ. Dung lượng Postgres là index; Qdrant là thư mục collection, có vector gốc và metadata: không coi đây là so sánh riêng số byte mã nén. Lượt Qdrant có lỗi nên chỉ là số chẩn đoán, không đủ chứng minh đạt SLO; đường Pareto chính thức vẫn vẽ các điểm này. Lượt kiểm tra bổ sung [churn-qd-int8-20261208-004941.json](../results/churn-qd-int8-20261208-004941.json), 8 client / 30 s / ef=32, ghi đúng 8 lỗi với mẫu `client ready after the measurement window started`. Đây là lỗi khởi động client muộn, không phải bằng chứng Qdrant server trả lỗi truy vấn; vẫn không được bỏ qua vì tải không có đủ client suốt cửa sổ. Chưa sửa harness frozen; chưa chứng minh mọi lỗi lịch sử đều cùng nguyên nhân. Chưa đo halfvec hoặc FAISS IVF-PQ, không đưa số tiết kiệm/QPS giả định thành kết quả thực nghiệm.

**B2 — Không chọn riêng lần chạy đẹp:** [sweep.csv](../results/sweep.csv), `pg-hnsw`, `ef_search=40`, cùng 8 client:

| Nhóm build | Ba QPS | Recall | QPS trung bình | Độ lệch chuẩn mẫu | Biên max–min / mean |
|---|---|---|---:|---:|---:|
| 00:16–00:17 | 1338,9 / 1375,4 / 1380,8 | 0,9558 cả ba | 1365,03 | 22,79 | 3,07% |
| 00:21–00:22 | 1172,5 / 1187,6 / 1437,2 | 0,9525 cả ba | 1265,77 | 148,66 | 20,91% |

Nhóm đầu ổn định nhưng nhóm sau dao động lớn; chênh 3–5% không đủ tin cậy trong toàn bộ điều kiện đã đo. Dùng khoảng 21% làm ngưỡng sàng lọc bảo thủ ở máy này, không coi đó là kiểm định thống kê. Cần lặp xen kẽ cấu hình, kiểm soát nhiệt/cache và tăng số lần để lập khoảng tin cậy. HNSW build ngẫu nhiên cũng làm recall thay đổi giữa các build.

**B3 — PaySim:** nguồn toàn bảng là [fraud.csv](../results/fraud.csv). Hai giá trị ngăn bởi `/` thuộc hai lần build, không phải khoảng tin cậy. `m=16` dùng `ef_construction=64`, `m=4` dùng `ef_construction=16`.

| Index và search | Recall | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---|---|---|---|
| Exact | 1 | 1 | 0,8915 | 0,9796 | 26,959 |
| HNSW m=16, ef=5 | 0,4612 / 0,4873 | 0,5005 / 0,5006 | 0,8736 / 0,8776 | 0,9623 / 0,9682 | 6,132 / 3,006 |
| HNSW m=4, ef=5 | 0,4068 / 0,4076 | 0,5006 / 0,5007 | 0,8369 / 0,8409 | 0,9528 / 0,9400 | 4,019 / 4,860 |
| HNSW m=4, ef=40 | 0,7524 / 0,7989 | 1 / 1 | 0,8670 / 0,8648 | 0,9730 / 0,9658 | 3,107 / 5,195 |
| HNSW m=16, ef=100 | 0,9112 / 0,9801 | 1 / 1 | 0,8798 / 0,8915 | 0,9774 / 0,9795 | 5,203 / 4,137 |
| IVFFlat lists=265, probes=1 | 0,8744 | 0,9996 | 0,8873 | 0,9781 | 3,408 |
| IVFFlat lists=265, probes=2 | 0,9773 | 1 | 0,8917 | 0,9795 | 4,179 |

- **B3a:** `ef=5 < k=10` làm HNSW chỉ tìm được xấp xỉ nửa số hàng xóm; IVFFlat probes nhỏ cũng có thể thiếu ứng viên. SQL có thể trả ít dòng mà không ném exception. Giám sát số hàng xóm thực nhận, tỉ lệ `count < k`, histogram fill và phân tách theo chi nhánh; không chỉ đếm lỗi HTTP/SQL.
- **B3b:** m=16/ef=5 mất hơn nửa recall khoảng cách nhưng catch vẫn 0,8736–0,8776; m=4/ef=40 có recall cao hơn nhưng catch 0,8648–0,8670. Recall và catch không giảm đồng tỷ lệ. Giảm ef giới hạn tập ứng viên, còn giảm m làm nghèo liên kết đồ thị và có thể bỏ lỡ nhóm hàng xóm mang nhãn quan trọng. Các hàng xóm gần nhau không nhất thiết khác nhãn hoặc khác đóng góp cho điểm gian lận. Đây là cơ chế khả dĩ, chưa phải chứng minh nhân quả: hai lần build m=16/ef=100 có recall chênh 0,0689 và catch chênh 0,0117. Cần SLO cho cả recall lẫn catch@FPR trên tập có nhãn; recall không thay thế chỉ số nghiệp vụ.
- **B3c:** exact hiện vượt 25 ms; ANN giảm chi phí tra cứu nhưng không tự bảo đảm chất lượng nhãn. Nếu exact đã đủ ngân sách ở một triển khai khác, lợi ích ANN chủ yếu là headroom và quy mô. Ngoại suy từ khoảng 70 nghìn lên 100 triệu dòng cho cỡ 38,5 giây/query nếu tuyến tính; cache/I/O có thể làm tệ hơn. Không coi đây là benchmark 100 triệu dòng.
- **B3d:** theo stats PaySim ở [GUIDE mục 3](../docs/GUIDE.md#3-dữ-liệu-ba-tầng-ba-câu-hỏi), phân bố gian lận đổi theo tuần. Bộ nhớ cũ có thể thiếu mẫu gian lận mới, làm catch giảm ngay cả khi recall đối với bộ nhớ đó vẫn cao. Cần giám sát drift và catch theo thời gian; insert lag ≤2 s chỉ bảo đảm tốc độ đưa nhãn đã xác nhận vào hệ thống, không chữa độ trễ xác nhận nhãn hay concept drift.

## Phần C: lọc theo chi nhánh và RLS

**C1–C3 — Mỗi ô là fill / recall / p99 ms.** Nguồn: toàn bộ 21 dòng trong [branch.csv](../results/branch.csv), lượt 00:36; `k=10`, `ef_search=40`. Cả 21 dòng có `foreign_rows=0`.

| Chế độ | Chi nhánh 1: 9,78% | Chi nhánh 18: 1,04% | Chi nhánh 95: 0,20% |
|---|---|---|---|
| post-filter | 0,394 / 0,3740 / 2,844 | 0,046 / 0,0447 / 15,915 | 1 / 1 / 3,445 |
| iterative-strict | 1 / 0,9190 / 4,746 | 1 / 0,8890 / 15,400 | 1 / 1 / 4,105 |
| iterative-relaxed | 1 / 0,9290 / 6,906 | 1 / 0,9267 / 8,185 | 1 / 1 / 4,125 |
| exact-btree | 1 / 1 / 17,476 | 1 / 1 / 5,966 | 1 / 1 / 4,801 |
| RLS | 0,394 / 0,3740 / 10,867 | 0,046 / 0,0447 / 18,686 | 1 / 1 / 15,663 |
| RLS + iterative | 1 / 0,9190 / 16,336 | 1 / 0,8890 / 20,078 | 1 / 1 / 15,527 |
| Qdrant | 1 / 1 / 7,767 | 1 / 1 / 9,081 | 1 / 1 / 4,998 |

**C1:** dưới giả định tập ứng viên HNSW không thiên lệch theo chi nhánh, fill kỳ vọng là `min(1, ef × share / k)`: lần lượt 0,3912; 0,0416; 0,0080. Hai chi nhánh đầu gần số đo post-filter/RLS; ở chi nhánh nhỏ nhất giả định HNSW không đúng vì planner chọn exact btree, nên fill thực tế là 1. Giao dịch viên ở nhánh 1,04% chỉ nhận trung bình khoảng 0,46 hàng xóm/query với đường post-filter, nhiều truy vấn không có hàng xóm. Kiểm thử chỉ yêu cầu không có hàng lạ vẫn đạt dù màn hình gần như rỗng.

**C2:** chi nhánh 0,20% dùng `btree bitmap + sort`, nên recall=1 ngay ở chế độ tên là post-filter. Tên chế độ không quyết định access path. Với nhánh 9,78%, exact-btree p99=17,476 ms, cao hơn post-filter nhưng đủ k và exact. Luật đề xuất: tập lọc nhỏ dùng btree + exact; tập lớn dùng ANN có iterative scan và theo dõi fill/recall. Chưa đo đủ để ấn định một ngưỡng chung cho mọi máy; planner còn phụ thuộc thống kê và phân bố.

**C3:** ở nhánh 1,04%, relaxed có recall 0,9267 so với strict 0,8890, p99 8,185 so với 15,400 ms; ở nhánh 9,78%, relaxed lại chậm hơn. Không tuyên bố relaxed luôn nhanh hơn từ một lượt. Strict giữ thứ tự khoảng cách trong scan; relaxed nới thứ tự để mở rộng ứng viên, rồi CTE `MATERIALIZED` phải sort lại bên ngoài trước khi lấy top-k. Quên sort khiến thứ tự khoảng cách không được bảo đảm; downstream lấy top-1 hoặc một prefix có thể dùng nhầm hàng xóm. Nếu điểm dùng đủ cùng một tập k hàng xóm và không phụ thuộc thứ tự, riêng việc hoán vị không làm đổi điểm. Sort lại cũng không bảo đảm recall=1. Cần lặp lại khi kết luận khác biệt nhỏ.

**C4 — Tám probe:** nguồn [leak-20261208-003641.json](../results/leak-20261208-003641.json). Tất cả `pass=true` nghĩa là đúng kỳ vọng thử nghiệm, không phải mọi đường đều an toàn.

| Probe | Dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| Analyst + SET LOCAL | 1864 | 0 | Cô lập đúng |
| Analyst thiếu context | 0 | 0 | Fail-closed |
| Pool lưu SET ở session | 17605 | 17605 | Rò context request trước |
| View owner superuser | 180000 | 178136 | View bỏ qua RLS |
| View security_invoker | 1864 | 0 | Quyền của caller |
| Hàm SECURITY DEFINER | 10 | 8 | Top-k xuyên chi nhánh |
| Hàm SECURITY INVOKER | 2 | 0 | Không rò, nhưng vẫn thiếu k |
| Role BYPASSRLS | 180000 | 178136 | Đặc quyền phải được audit |

Sửa và kiểm CI tương ứng: **(1)** mỗi request dùng transaction với `SET LOCAL`, không tin context do client tự gửi; tái sử dụng cùng connection cho hai nhánh, request thiếu context phải thấy 0 dòng. **(2)** view dùng `security_invoker=true`; CI gọi view bằng analyst nhánh A và assert mọi dòng thuộc A. **(3)** dùng INVOKER, bỏ quyền EXECUTE không cần thiết; CI gọi hàm bằng analyst, assert 0 foreign và kiểm thêm fill để tránh “an toàn nhưng rỗng”. **(4)** chỉ ETL được BYPASSRLS, credential tách khỏi app; CI kiểm role ứng dụng không superuser/BYPASSRLS và không thể `SET ROLE` sang ETL. Superuser vẫn bỏ qua RLS dù FORCE, nên không dùng nó làm tài khoản ứng dụng.

**C5:** Qdrant ghi plan HNSW ở nhánh lớn (17605 điểm), payload-index exact ở hai nhánh nhỏ (1864 và 358 điểm), với ngưỡng khoảng 2560 vector. Recall=1 của lượt HNSW không biến thuật toán thành exact. Đề xuất service xác thực JWT, lấy branch từ claim đã xác minh và luôn dựng filter ở server; chặn truy cập Qdrant trực tiếp bằng mạng/credential. Chi phí là thêm gateway, audit và kiểm thử mọi endpoint, kể cả batch/export; payload filter tự nó không tương đương RLS.

## Phần D: cuộc đua giờ cao điểm

**Cấu hình do học viên chọn:** `pg-hnsw`, build mặc định (`opt=""`), `ef_search=20`; mã `2A202603486`, ghi trong [race-config.json](race-config.json). Học viên chọn giữ cấu hình sau khi được thông báo lượt tập dượt đầu không đạt. Chưa lấy số churn làm kết quả race chính thức.

**Tập dượt đầu, không tính lượt race:** [churn-pg-hnsw-20261208-003911.json](../results/churn-pg-hnsw-20261208-003911.json), 16 client / 60 s / 50 insert mỗi giây / 4 khách xoá mỗi giây: QPS 1588,2; p99 24,16 ms; recall sau churn 0,9034; lỗi 0; ghost 0. Insert lag p99 **37,997 s**, erasure lag p99 **37,944 s**. Ghi được 1826/3000 hàng, xoá 146/240 khách; write ratio `min(1826/3000,146/240) ≈ 0,6083`. Vì trượt độ tươi và tỷ lệ ghi, không được coi cấu hình đã đạt SLO.

**Tập dượt sau build mới:** [churn-pg-hnsw-20261208-004615.json](../results/churn-pg-hnsw-20261208-004615.json) đạt QPS 1893,4, p99 22,20 ms, recall 0,9025, không lỗi/ghost; insert lag p99 13,622 s, erasure lag p99 13,507 s. Write ratio `min(2815/3000,225/240)=0,9375`, vẫn dưới 95%. Build mới cải thiện nhưng không chữa được độ tươi.

**Race chính thức duy nhất:** [leaderboard.csv](../results/leaderboard.csv), dòng lúc `2026-12-08 00:48:46`, và [race-2A202603486-pg-hnsw-20261208-004846.json](../results/race-2A202603486-pg-hnsw-20261208-004846.json). QPS **1580,9**, `slo_met=False`, **score=0**, chưa có thứ hạng từ giảng viên. [race-attempts.csv](../results/race-attempts.csv) ghi **1/3 lượt** đã dùng.

| Điều kiện | Kết quả race | Đánh giá |
|---|---|---|
| Recall ≥0,90 | 0,9044 | Đạt, biên an toàn nhỏ |
| p99 ≤25 ms | 27,22 ms | Không đạt |
| Insert lag p99 ≤2 s | 31,295 s | Không đạt |
| Ghost =0 | 0 | Đạt |
| Lỗi =0 | 0 | Đạt |
| Ghi kịp ≥95% | 2381/3000 insert, 190/240 khách; min≈0,791667 | Không đạt |

`erasure_lag_p99_s=31,265`; leaderboard làm tròn `write_ratio=0,792`. Không dùng QPS 1580,9 làm điểm đua vì chỉ đạt ba trong sáu điều kiện. Giữ cấu hình đã chọn để phản ánh đúng quyết định và bằng chứng, không khẳng định đây là cấu hình tối ưu. Không chạy thêm hai lượt còn lại chỉ để tìm một lần may mắn.

Năm lý do và giới hạn của lựa chọn:
1. B1 đo ef=20 đạt recall 0,9027, QPS 1389,4 tại 8 client, dùng ít công search hơn ef=40; đây là động cơ thử, không phải chứng minh tải hỗn hợp đạt.
2. A3 cho thấy 16 client đã qua đầu gối của ef=40; giảm ef có thể giảm việc đọc, nhưng không tự tăng tốc writer.
3. B2 cho thấy QPS dao động tới 20,91% giữa ba lần ở một nhóm build; không chọn cấu hình chỉ dựa trên một lần QPS cao.
4. C1–C4 cho thấy cấu hình ANN cần RLS đúng role và xử lý thiếu k; race Cohere không đo rò chéo chi nhánh nên không thay thế Phần C.
5. Lượt churn đầu đạt đọc nhưng trượt ghi; chỉ khi cả sáu điều kiện cùng đúng mới nhận QPS làm điểm. Không sửa giới hạn tải để làm đẹp kết quả.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Quyết định đề xuất:** ưu tiên Postgres sẵn có cho pilot, chưa phê duyệt production. Sweep HNSW ef=20 có recall 0,9027, QPS 1389,4, p99 14,66 ms ở 8 client ([sweep.csv](../results/sweep.csv)); đây không phải SLO tải hỗn hợp. PaySim m=16/ef=20 có catch@1% 0,8756/0,8856 qua hai build ([fraud.csv](../results/fraud.csv)); không gán catch đó cho Cohere. Ở chi nhánh 1,04%, RLS thường có fill 0,046, RLS iterative đạt fill 1 nhưng recall 0,8890 ([branch.csv](../results/branch.csv)). Cần chọn đường tra theo selectivity và chất lượng, không chỉ p99.

**Cô lập:** role app NOBYPASSRLS, context transaction-local lấy từ danh tính xác thực, view/hàm INVOKER. Tám probe đã tái hiện rò context pool, owner view, DEFINER và BYPASSRLS; kiểm CI như C4. Rủi ro còn lại gồm credential ETL/admin, endpoint quên context, backup và log. Qdrant chỉ đưa vào sau khi đo lại các lượt có lỗi; nó đòi thêm dịch vụ phân quyền và vận hành riêng.

**Dữ liệu và xoá:** theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md), NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2 đặt yêu cầu với dữ liệu tài chính nhạy cảm. Không mặc định vector là vô danh. Luật 91/2025 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3,5 quy định quyền xoá, ngoại lệ và xoá an toàn; NĐ 356 Điều 5 khoản 4 quy định phản hồi 2 ngày làm việc, thực hiện 20 ngày, các trường hợp 30 ngày/gia hạn theo điều kiện. Xoá mọi vector theo `customer_id` qua lineage. Race đo erasure lag p99 31,265 s và insert lag p99 31,295 s, write ratio 0,792, score=0 ([JSON race](../results/race-2A202603486-pg-hnsw-20261208-004846.json)); cấu hình không đạt SLO. Đây chỉ là luồng kỹ thuật, không phải thời gian xử lý yêu cầu pháp lý; phải quản lý cả xác minh, bên thứ ba và backup. VACUUM/optimizer không chứng minh xoá an toàn trên WAL, snapshot, ổ đĩa; cần kiểm soát khôi phục, vòng đời bản sao và mã hoá/quản lý khoá. Nếu có căn cứ lưu giữ chuyên ngành phù hợp Điều 14 khoản 2 và Điều 19, cần pháp chế xác nhận; dữ liệu/vector phải cách ly, hạn chế mục đích, không âm thầm tiếp tục phục vụ tra cứu thông thường.

**Vận hành:** giả định hệ phê duyệt chạy 24/7 để đánh giá cấp độ 3 theo TT 09/2020 Điều 5 khoản 4 điểm c; phải xét lại cấp độ 4 theo khoản 5 điểm b và lấy cấp cao nhất theo khoản 7. Đề xuất chính sách coi vector giao dịch là thông tin hạn chế tiếp cận; Điều 4,8 là căn cứ đánh giá mã hoá khi lưu, không tự suy diễn mọi embedding đều cùng phân loại pháp lý. Áp dụng sao lưu/diễn tập khôi phục Điều 22, log tập trung và chống sửa Điều 26, tài khoản dịch vụ có người chịu trách nhiệm và kiểm soát admin Điều 28. Tách Qdrant đồng nghĩa bổ sung backup, audit, giám sát, phân quyền và diễn tập cho hệ thứ hai. Hiệu lực các sửa đổi TT 09 sau 2020 chưa được xác minh trong lab; memo này không thay thẩm định pháp lý.

**Rollback và giới hạn:** giữ phiên bản feature/index trước, shadow/canary, theo dõi catch@FPR và fill; chuyển route về phiên bản cũ khi suy giảm. Chưa đo thời gian rollback, không cam kết con số. PaySim mô phỏng; Cohere là proxy Wikipedia; closed loop có coordinated omission; 100K vector gần vừa RAM. Chưa có bằng chứng đáp ứng production hay quy mô 100 triệu giao dịch.

## Ghi chú dùng AI

Dùng Claude Code (Anthropic) để rà yêu cầu, đọc lỗi, chạy CLI, đối chiếu CSV/JSON, tính thống kê và soạn bản nháp sau khi học viên cho phép. Học viên trực tiếp chọn cấu hình race và quyết định giữ cấu hình dù lượt tập dượt đầu không đạt. Trợ lý đã kiểm checksum frozen, số liệu bảng và chạy công cụ tự kiểm. Lượt `branch` đầu đã được dừng vì kết nối localhost chậm và được chạy lại bằng IPv4; không tính vào lượt race. Hai lượt churn Postgres và một lượt churn Qdrant không tính vào giới hạn race. Chưa xác minh lại văn bản pháp luật chính thức hoặc diễn tập rollback. Mọi kết luận production/pháp lý cần được người chịu trách nhiệm rà soát; không có số đo được tạo giả hoặc sửa tay trong `results/`.
