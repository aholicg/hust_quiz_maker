# Review — Xử lý tín hiệu (IT4172), pack `xlth_de_thi_trac_nghiem_tong_hop.json` (68 câu)

Pack tổng hợp, thay thế cách tách rời 2 pack cũ (`xlth_trac_nghiem_chuong_1_2.json` 31 câu,
`xlth_trac_nghiem_cuoi_ki_20231.json` 15 câu — hai file cũ **vẫn giữ nguyên**), bổ sung
Chương 3 (bộ lọc số) và các câu mới đọc được từ trang 8–18 của đề cuối kì 20231, trang 8 của
đề cuối kì 20241.

## Nguồn

| Nguồn | Trang dùng | Số câu trong pack | Ghi chú |
|---|---|---|---|
| `Xử lý tín hiệu - giữa kì 20241.pdf` | 1–15 (`DeThi_QuaTrinh_Kip1`, **có text layer**), 16–35 (`Kip2`, ảnh chụp) | 42 | 31 câu kế thừa pack 1 + 11 câu Chương 3 (bộ lọc số) mới |
| `Xử lý tín hiệu - cuối kì 20231.pdf` | 1–18 (`Đề thi kíp 3`, ảnh chụp sạch, 19 trang nội dung) | 25 | 15 câu kế thừa pack 2 + 10 câu mới (trang 8, 12, 15–18) |
| `Xử lý tín hiệu - cuối kì 20241.pdf` | 8 (ảnh chụp, 26 trang) | 1 (+1 trùng) | câu FIR loại IV tại ω = π; phần còn lại trùng ngân hàng câu của giữa kì 20241 |

Đề tự luận, **không dùng được** (không có câu trắc nghiệm):
`- cuối kì 20202.pdf` (1 trang), `- cuối kì 20211.pdf` (8 trang, tự luận + lập trình Octave),
`- cuối kì 20221.pdf` (2 trang, bài giải viết tay), `- giữa kì 20211.pdf` (10 trang, 5 câu tự luận,
mỗi câu in 2 lần ở trang 1–5 và 6–10).

## Vi phạm có chủ ý của `authoring-contract.md` §2 (người duyệt cần quyết định)

Giống 2 pack XLTH trước: **không đề nào có khoá đáp án**.

- File PDF không có annotation (`page.annots()` = 0), không có chuỗi `The correct answer is`,
  `Đáp án`, `Key =` trong text layer.
- LMS in "1 điểm (không tích lũy, không hiển thị kết quả" ở mỗi câu ⇒ không hiển thị đáp án.
- Nút radio được tô trong ảnh là **lựa chọn đã lưu của sinh viên**, không phải khoá: chúng mâu
  thuẫn với lời giải độc lập ở nhiều câu (xem `notes/review-xltth.md` mục (b)).

Vì vậy toàn bộ 68 đáp án được **giải lại độc lập**; `notes/evidence-xltth-tong-hop.jsonl` ghi
`"marker": "none — ..."` cho từng câu. Nếu giữ đúng §2 thì pack phải rỗng.

## Phương pháp đọc ảnh chụp (20231, 20241)

- Render trang ở **600 dpi** (pymupdf, grayscale) → `tesseract -l vie --psm 4/6`.
- Toạ độ dòng lấy từ `tesseract` TSV, gom theo tâm dòng (`rows600.txt`: y, x, text) rồi đọc lại
  từng dòng; nhờ đó các phương án bị mất khi OCR toàn trang vẫn đọc được
  (ví dụ 4 phương án `11 / 13 / 12 / 10` của câu FIR loại II tại ω = 0).
- Chỗ OCR không phân biệt được ký tự (ω vs π, tử số `1` vs `z`, số mũ `2` vs `3`, vị trí mũi tên)
  thì cắt đúng vùng đó và đọc dạng ASCII art ở tỉ lệ 1:1, đối chiếu với phép đo độ rộng/nét
  (xem bảng dưới).

## Answer audit

| câu | phép kiểm chứng | kết quả |
|---|---|---|
| q053 | `1 − ωc/π`, ωc = π/3 | 2/3 = phương án C |
| q054 | `(ωc2 − ωc1)/π` | (π/2 − π/3)/π = 1/6 = B |
| q055 | `abs(H(π))`, h = {−2,−1,0,1,2} | 7.3e−16 ≈ 0 = D |
| q056 | `abs(H(0))` cùng h | 0 = D |
| q057 | `abs(H(0))`, h = {−2,−1,0,0,1,2} | 0 = D |
| q058 | `1 − (ωc2 − ωc1)/π` | 5/6 = C |
| q059 | `abs(H(π))`, h = {1,2,3,2,1} | 1 = D |
| q060 | `abs(H(π))`, h = {1,2,3,3,2,1} | 2.4e−16 ≈ 0 = D |
| q061 | `ωc/π` | 1/3 = B |
| q064 | `abs(H(π))`, h = {−2,−1,0,0,1,2} | 2 = C |
| q065 | `abs(H(0))`, h = {1,2,3,3,2,1} | 12 = C |
| q049 | so chuỗi `Σ a^(n−1) z^−n` (n ≥ 1) với `1/(z−a)` | sai số 0 = D |
| q050 | `roots(z²+3z+2)` = {−1, −2} | có cực |z| = 2 > 1 ⇒ "Sai" = A |
| q052 | `Σ|a^n u(n)| < ∞` ⇔ |a| < 1 | −1 < a < 1 = C |
| q023 | đọc lại `x2(n)`: `2^n` (xem "Sửa lỗi" bên dưới) | vẫn B |
| q001–q031 (pack 1) | xem bảng audit trong `notes/review-xltth.md` | giữ nguyên |
| q032–q048 còn lại | lý thuyết/đọc dãy: kiểm bằng định nghĩa từng phương án | giữ nguyên |

Đọc ký tự khó bằng ASCII art (600 dpi):

| câu | chỗ nghi ngờ | cách xác định |
|---|---|---|
| q049 | tử số `1` hay `z` của 4 phương án | đo độ rộng glyph: `1` = 20 px, `z` = 25 px; art cho thấy `1` (nét đứng + chân) ⇒ A,D là `1/(z−a)`; B,C là `z/(z−a)` |
| q050 | mẫu số `z²+3z+2` hay `+3z+3` | OCR 2 lần ở 600 dpi (cả ảnh gốc và ảnh phóng 2×) đều ra `+ 2`; dù `+3` thì hai nghiệm phức cũng có |z| = √3 > 1 nên đáp án "Sai" không đổi |
| q065 | số mũ của các hệ số | OCR dòng ở 600 dpi (mục "h(n) = δ(n) + 2δ(n−1) + 3δ(n−2) + 3δ(n−3) + 2δ(n−4) + δ(n−5)") khớp với biến thể cùng câu ở đề 20241 (`#213ccd`), nên H(0) = 12 |
| q067/q049 | câu `#f44ae3` mà pack 2 đã loại vì "ảnh mờ" | ảnh 600 dpi phân biệt được ⇒ đưa vào pack |
| q063 | bậc N của câu `#317ff5` | câu chỉ có **3 phương án** (Bậc N lẻ / Bậc N < 0 / Bậc N chẵn) ⇒ vẫn loại |
| q066 | phương án thứ 4 của câu FIR loại II tại ω = 0 | dòng `10` bị gom mất khi OCR toàn trang, tìm lại bằng phép chiếu theo hàng (4 dòng phương án tại y = 3726/3879/4033/4187) |

## (a) Không có marker đáp án

Toàn bộ 68 câu (xem cột `marker` trong `notes/evidence-xltth-tong-hop.jsonl`).

## (b) Nút radio (lựa chọn của sinh viên) mâu thuẫn với lời giải độc lập

Các câu đã ghi trong `notes/review-xltth.md`: `#7e79ae`, `#9bd76b`, `#9c274`, `#6d919b`,
`#2402d4`, `#851ad2`, `#102ffa`, `#adf0e0`. Bổ sung từ đợt đọc trang 14–18 của 20231 và trang 8
của 20241: `#1f03eb` (radio chọn 0, đúng là 2 — câu q064), câu FIR loại II tại ω = 0 (radio chọn
`10`, đúng là `12` — câu q065). Cả hai vẫn được giữ vì đáp án trong pack là đáp án giải độc lập.

## (c) Không đọc được / không tái tạo được

- Câu "Bộ lọc tương tự có hàm truyền đạt:" (20231 trang 2) — **công thức của đề không in ra**
  (vùng dưới dòng chữ trắng hoàn toàn, đã kiểm bằng phép chiếu hàng ở 600 dpi) ⇒ loại.
- Câu "Tất cả các điểm cực zpk đều nằm trong/ngoài vòng tròn đơn vị" (20231 trang 13) — dòng
  đầu câu bị cắt ở mép trang, không biết hỏi điều kiện nào ⇒ loại.
- Câu "Cho hệ thống TTBB được mô tả bởi sơ đồ sau" (20231 trang 9 + hình trang 10; trang 13 + hình
  trang 14) — sơ đồ khối chỉ là nét vẽ scan, không đọc được hệ số ⇒ loại.
- Câu "Chọn đáp án đúng cho biến đổi Fourier của tín hiệu rời rạc x(n) được định nghĩa như sau:"
  (20231 trang 15) — 4 phương án là công thức có chỉ số trên/dưới của dấu tổng; OCR 600 dpi và
  ASCII art 1:1 đều không phân biệt được cận và dấu mũ ⇒ loại.
- Câu "Tích phân ..." (20231 trang 15, khối chữ tiếng Việt bị lỗi phông, chỉ còn "Đúng/Sai") ⇒ loại.

## (d) Câu bị loại vì đề khiếm khuyết

| câu | nguồn/trang | lý do loại |
|---|---|---|
| `#cd8185` | gk20241 tr. 15 | FIR loại I `h = δ+2δ(n−1)+3δ(n−2)+2δ(n−3)+δ(n−4)` tại ω = 0: H(0) = 9, nhưng 4 phương án là 6 / 5 / 7 / 8 ⇒ không có phương án đúng |
| (bản 20231) | 20231 tr. 9 | cùng dạng, `h = δ+3δ(n−1)+3δ(n−2)+3δ(n−3)+δ(n−4)`: H(0) = 11, phương án 6 / 5 / 7 / 8 ⇒ không có phương án đúng |
| `#317ff5` | 20231 tr. 14 | "FIR loại II và loại IV thỏa mãn điều kiện nào" chỉ in **3** phương án, trong đó "Bậc N < 0" vô nghĩa; thuật ngữ "bậc N" lẻ/chẵn dễ nhầm với chiều dài ⇒ loại |
| "không truy hồi nếu" | 20231 tr. 17–18 | chỉ in **2** phương án (`N>0,M>0` và `N=0,M>0`), hai phương án còn lại bị mất |
| "Công suất trung bình của tín hiệu x(n)" | 20231 tr. 3 | chỉ đọc được 3 phương án, phương án cuối bị cắt |
| "Bộ lọc FIR loại IV tại ω = 0" (bản 20231 tr. 6) | 20231 tr. 6–7 | chỉ còn 2 phương án ở đầu trang 7 |
| `#a229d1`, `#e4ce95`, `#aed4df`, `#2402d4`, `#98f714` | gk20241 | đã ghi trong `notes/review-xltth.md` |
| `#09ab9d`, `#2ae1d2`, `#016f22`, `#412fc` | 20231 | đã ghi trong `notes/review-xltth.md` |
| `#9d1035`, `#d96e56` | 20241 tr. 5, 26 | trùng 2 câu khiếm khuyết trên (`(4/3)^n u(n)`, DFT của `{0,1,2,3}`) |

## Trùng lặp giữa các đề (gộp một lần, gắn nhiều tag kỳ thi)

- Nội dung `cuoi-ki-20231` trùng `giua-ki-20241`: các cặp cùng đề đã gộp (ví dụ câu FIR loại II
  tại ω = 0 có ở **cả** 20231 tr. 15 và 20241 tr. 25/26 ⇒ `tags` chứa cả `cuoi-ki-20231` và
  `cuoi-ki-20241`).
- `cuoi-ki-20241` (26 trang) là **cùng ngân hàng 45 câu** với `giua-ki-20241` (chỉ đổi mã câu và
  đảo thứ tự phương án). Câu mới duy nhất là FIR loại IV tại ω = π (`#1f03eb`, tr. 8) ⇒ q064.
  Các câu 20241 đã được so khớp theo nội dung với 20231/gk20241 (ví dụ `#3ef28e` = FIR loại IV
  tại ω = 0; `#f56` = Nyquist; `#221322` = nối tiếp; `#4d7d9c` = tín hiệu & thông tin).
- Trong **cùng** một file không có hai câu nào trùng nguyên văn đề bài (đã so khớp chuỗi câu hỏi).
  Các câu cùng dạng nhưng khác dữ kiện (khác $\omega$ đánh giá, hoặc khác bộ hệ số) vẫn được giữ
  vì đáp án khác nhau: q055/q056 (FIR loại III tại $\omega=\pi$ và $\omega=0$), q057/q064 (FIR
  loại IV tại $\omega=0$ và $\omega=\pi$), q059/q060/q065 (ba bộ hệ số khác nhau).

## Sửa lỗi transcribe của pack 2 (`xlth_trac_nghiem_cuoi_ki_20231.json`, q001)

Câu `#cfdc1e` (20231 tr. 1): pack cũ ghi `x_2(n) = 3^n u(n)`; đọc lại ở 600 dpi (ASCII art cho
thấy nét đứng + chân của số `2`, OCR tiếng Anh 3× đều ra `x2(n) = 2 u(n)`) ⇒ đúng là
`x_2(n) = 2^n u(n)`. Đáp án B không đổi (cả `2^n` và `3^n` đều không bị chặn). Đã sửa trong cả
hai file (pack tổng hợp và pack 20231).

## Media audit

Không thêm media nào: 4 hình duy nhất tái tạo được (từ text layer của gk20241) đã nằm trong
pack 1 và được chép sang pack tổng hợp:

- `public/images/xlth/xltth-kip1-q016-signal.png` (q016, tr. 8 gk20241)
- `public/images/xlth/xltth-kip1-q020-sine.png` (q020, tr. 10)
- `public/images/xlth/xltth-kip1-q021-xn.png`, `...-q021-yn.png` (q021, tr. 11)

Tỉ lệ **4 hình / 68 câu (~6%)**, không đạt mục tiêu ≥25% và ≥8 hình của `authoring-contract.md` §5.
Lý do: 3 đề chỉ có 4 câu kèm hình trong phạm vi; các câu kèm hình còn lại (đồ thị tín hiệu, sơ đồ
khối) hoặc bị loại vì đề khiếm khuyết, hoặc là ảnh scan không tách được; không vẽ lại hình vì sẽ
là hình không có trong nguồn.
