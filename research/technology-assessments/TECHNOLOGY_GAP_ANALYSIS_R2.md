# BodhiAtlas — Rà soát khoảng trống công nghệ (R2)

**Ngày:** 11/12/2026 (giờ Việt Nam)  
**Trạng thái:** Hoàn thành rà soát cấp danh mục; chưa thẩm định chuyên sâu 15 đề tài mới.  
**Căn cứ:** [PRD V1.4](../../docs/PRD.md), [Nền tảng V1](../../docs/V1_CORE_FOUNDATION.md), [Rủi ro và kiểm chứng](../../docs/ACADEMIC_RISKS_AND_VERIFICATION.md), [Danh mục](README.md), commit gốc `99b020c7b4eda2b1eadd50a1ac39b50e1c433043`. Chủ dự án đã đồng ý mở rộng danh mục và làm theo từng chặng.

## 1. Kết luận

Marker không bị bỏ sót: P46 đã có [báo cáo](REPORT_46_MARKER_DATALAB.md). Khoảng trống đáng kể nằm ở trích xuất và mở lại nguồn, tìm đầy đủ vị trí, OCR chuyên ngành, mô hình từng nghĩa của từ điển và kiểm thử chất lượng. Mở rộng từ 61 lên 76 đề tài để kiểm tra các khoảng trống đó. Không cần cài 76 công nghệ hay đợi xong tất cả mới xây MVP.

Tại cây Git gốc: 61 đề tài, 30 có báo cáo, 32 file báo cáo chuyên sâu (gồm hai bản bổ sung), 31 đề tài chưa có báo cáo. Sau mở rộng: 76 đề tài, 30 có báo cáo, 46 chưa có. Tài liệu này và mẫu báo cáo không tính là báo cáo chuyên sâu của một đề tài.

## 2. Những khoảng trống theo tám nhóm

| Nhóm | Trước | Sau | Việc đáng làm |
|---|---:|---:|---|
| Tra cứu, RAG và tích lũy tri thức | 9 | 10 | Tham khảo kiến trúc Source Library, không dùng AI thay chứng cứ |
| Thư viện và tư liệu | 9 | 9 | Giữ file gốc, ấn bản và quyền; chưa cần thêm hệ quản trị lớn |
| Tiêu hóa tài liệu | 15 | 18 | OCR nhẹ, chữ Tạng, đối chứng ký tự và tọa độ PDF |
| Tìm kiếm không cần LLM | 5 | 7 | Tìm đủ mọi vị trí, chuẩn hóa Unicode có ánh xạ |
| Corpus và từ điển | 11 | 14 | Biên tập từng nghĩa, chuẩn trao đổi, nguồn Sanskrit |
| Ngôn ngữ và định vị | 9 | 12 | Mở đúng PDF/EPUB, đánh dấu và chống gắn nhầm |
| Hạ tầng và kết nối AI | 2 | 3 | Lịch sử nguồn gốc, phân quyền và hợp đồng API |
| Kiểm thử | 1 | 3 | Đối chứng parser, kiểm thử lỗi biên |
| **Tổng** | **61** | **76** | Không đồng nghĩa 76 thành phần triển khai |

## 3. Danh mục mới và sản phẩm phải có

Các mô tả dưới đây là câu hỏi khảo sát, không phải khẳng định công nghệ đã đáp ứng yêu cầu. Tên file dự kiến được viết dưới dạng chữ, không gắn liên kết khi chưa tồn tại. Xem nguồn ứng viên ngay trong [danh mục](README.md).

| Mã | Đề tài | Cần chứng minh | Chặng | File dự kiến |
|---|---|---|---:|---|
| P62 | Source Library | Học cách quản lý từng trang, trạng thái xử lý và kết nối AI; kiểm chứng nguồn độc lập, quyền và chi phí. | 2 | `REPORT_62_SOURCE_LIBRARY.md` |
| P63 | Indra OCR | Đo độ chính xác từng hệ chữ, thông lượng, bộ nhớ và giấy phép model; so với Marker fast. | 2 | `REPORT_63_INDRA_OCR.md` |
| P64 | BDRC Tibetan OCR | Thử trang kinh Tạng in và scan; kiểm dấu, cụm âm tiết, thứ tự đọc và liên kết ảnh gốc. | 2 | `REPORT_64_BDRC_TIBETAN_OCR.md` |
| P65 | Trích xuất PDF trực tiếp | So P13 PyMuPDF và P46 Marker trên cùng file; kiểm từng ký tự, xoay trang, nhiều cột, tọa độ và giấy phép. | 3 | `REPORT_65_PDF_NATIVE_EXTRACTION.md` |
| P66 | PDF.js | Mở đúng file/trang, đánh dấu đúng vùng, xử lý trang xoay và phân biệt trang PDF với số trang in. | 3 | `REPORT_66_PDFJS.md` |
| P67 | Readium Web và Foliate-js | Kiểm vị trí EPUB khi đổi cách hiển thị và khi đổi phiên bản; so với chuẩn P36. | 3 | `REPORT_67_READIUM_FOLIATE.md` |
| P68 | Hypothesis Client và Web Annotation | Kiểm câu lặp, vị trí đổi và gắn nhầm; không biến định vị gần đúng thành chứng cứ xác minh. | 3 | `REPORT_68_HYPOTHESIS_WEB_ANNOTATION.md` |
| P69 | Thuật toán tìm đầy đủ mọi vị trí | So với P20 và BCR; tìm cả vị trí chồng lấn, xuyên ranh giới đoạn hợp lệ, ánh xạ về nguồn; không giới hạn top-K. | 4 | `REPORT_69_EXHAUSTIVE_SEARCH.md` |
| P70 | Unicode ICU | Kiểm dấu tiếng Việt, Pāli, Sanskrit, Hán và Tạng; giữ nguyên văn và ánh xạ từ chỉ mục chuẩn hóa về nguồn. | 4 | `REPORT_70_UNICODE_ICU.md` |
| P71 | Lexonomy và SIL FieldWorks | Kiểm quản lý từng nghĩa, ví dụ, dẫn chứng, duyệt sửa và xuất dữ liệu; cân nhắc dùng thành phần thay vì cả nền tảng. | 5 | `REPORT_71_LEXONOMY_FIELDWORKS.md` |
| P72 | TEI Lex-0 và OntoLex-Lemon | Mô hình hóa mục từ, dạng từ, nghĩa, quan hệ dịch thuật có điều kiện; không bắt buộc dùng cơ sở dữ liệu đồ thị. | 5 | `REPORT_72_TEI_LEX0_ONTOLEX.md` |
| P73 | Cologne Sanskrit Dictionaries và C-SALT | Kiểm quyền từng bộ dữ liệu, ấn bản, mục từ, dấu phụ và vị trí dẫn chứng; bổ sung cho P43. | 5 | `REPORT_73_SANSKRIT_DICTIONARIES.md` |
| P74 | Các bộ kiểm thử đối chứng tài liệu | Học phương pháp đo chữ, bố cục, thiếu nội dung và ảnh hưởng OCR đến tìm kiếm; xây bộ trang Phật học có đáp án chuẩn. | 6 | `REPORT_74_DOCUMENT_BENCHMARKS.md` |
| P75 | W3C PROV-O | Học cách lưu file, phiên bản trích xuất, người/tiến trình kiểm tra và lịch sử chứng cứ bằng mô hình đơn giản. | 6 | `REPORT_75_PROVO_PROVENANCE.md` |
| P76 | Hypothesis — kiểm thử theo thuộc tính | Thử Unicode, vị trí chồng lấn, thiếu trang, thay phiên bản và điều kiện từ chối xác minh; không nhầm với P68. | 6 | `REPORT_76_PROPERTY_BASED_TESTING.md` |

**Ưu tiên:** P65–P70, P74–P76 liên quan trực tiếp đến lõi tra cứu và kiểm chứng. P62–P64 đáng nghiên cứu sớm để học kiến trúc và giảm chi phí OCR. P71–P73 phục vụ mục tiêu từ điển đa ngữ. Mức ưu tiên không phải kết quả nghiệm thu.

## 4. Không tạo nghiên cứu trùng lặp

- P46 Marker: giữ báo cáo gốc, bổ sung `REPORT_46_MARKER_DATALAB_R2.md` ở chặng 2. [Release v2.2.1](https://github.com/datalab-to/marker/releases/tag/v2.2.1) ngày 07/12/2026, commit `32c374bfa01fb74e7ded42fa09f80f1a3e7f8a29`. Đọc lại dependency và benchmark; kiểm source map, OCR, lọc chữ lặp, EPUB/DOCX và giấy phép. Chưa có POC đạt G1/G2.
- P17 Surya đã có mã, chưa có báo cáo. Không tạo mã mới cho Surya. Chandra, Kraken có thể khảo sát cùng nhóm OCR.
- RapidFuzz, Botok, Indic Transliteration đã được nhắc trong [nghiên cứu BCR](REPORT_BCR_EVIDENCE_ENGINE.md). Ưu tiên thử nghiệm, tránh viết lại giới thiệu. Tantivy, Underthesea, Skosmos, Crossref, Citation.js và ir_measures là ứng viên phụ, chưa cấp mã độc lập.
- PDF.js và Readium trước đây ở phần ngoài danh mục; nay lần lượt là P66, P67. P36 giữ nguyên vai trò chuẩn định vị EPUB.
- P13, P14–P17, P22, P26–P29, P31–P33 và P38 là các đề tài cũ cần hoàn thành hoặc kiểm thử tùy nhu cầu. Không mở rộng chặng đã duyệt sang tất cả báo cáo cũ.

## 5. Tám chặng và điều kiện bàn giao

Mỗi lần chủ dự án đồng ý thực hiện đúng một chặng. Kết thúc chặng, báo cáo kết quả và điểm chưa đạt rồi dừng; không tự chuyển sang chặng sau.

| Chặng | Sản phẩm | Điều kiện bàn giao |
|---|---|---|
| 1 | README, tài liệu này, mẫu báo cáo | Danh mục đủ 76 mã, số đếm đúng, không có liên kết báo cáo mới bị hỏng |
| 2 | P46-R2, P62–P64 | Báo cáo riêng có căn cứ, giới hạn, phiên bản, kế hoạch thử; liên kết đã kiểm tra |
| 3 | P65–P68 | Tương tự; tập trung ánh xạ và mở lại nguồn |
| 4 | P69–P70 | Tương tự; tìm đầy đủ vị trí và Unicode |
| 5 | P71–P73 | Tương tự; từng nghĩa, ví dụ, quyền dữ liệu |
| 6 | P74–P76 | Tương tự; kiểm thử tài liệu, nguồn gốc và lỗi biên |
| 7 | Mã thử, dữ liệu được phép, log, kết quả | Chạy trong phạm vi khả thi, tách thử cô lập khỏi thử thật, ghi rõ ca chưa chạy |
| 8 | `MASTER_TECHNOLOGY_SYNTHESIS.md`, README | Tổng hợp toàn bộ bằng chứng, so sánh lựa chọn và đề xuất thiết kế tối giản; không tự chốt kiến trúc |

Mỗi báo cáo theo [mẫu tiếng Việt](REPORT_TEMPLATE.md). Chỉ cập nhật liên kết khi file được tạo thật. Chặng 1 không tạo 15 file rỗng hay báo cáo giả. Báo cáo tổng hợp không thay cho thẩm định riêng.

## 6. Phương pháp và giới hạn của lần rà soát

Đã đối chiếu 61 mã, cây file, các báo cáo P46 và BCR liên quan; xác nhận sự tồn tại của các repository GitHub chính của 15 đề tài mới qua GitHub API. Indra có đường dẫn xác nhận là [datalab-to/indra](https://github.com/datalab-to/indra); đường dẫn datalab-to/indra-ocr trả 404 trong lần kiểm tra. Không suy từ việc repo tồn tại rằng chất lượng hoặc giấy phép đã được thẩm định. Các trang chuẩn W3C và trang SIL là đầu mối khảo sát, chưa được thẩm định lại trong chặng 1.

Chưa đọc toàn bộ code của 15 ứng viên, chưa đo tốc độ, chi phí, độ chính xác OCR, recall hoặc source mapping; chưa chạy POC và chưa chứng nhận G1–G6. Chưa có tập trang sách Phật học chuẩn được chủ dự án duyệt. Mọi phương án sử dụng phụ thuộc vào thẩm định và thử nghiệm sau. Giữ nguyên PRD và các báo cáo cũ.

## 7. Nguyên tắc quyết định

Chọn theo lợi ích thực tế, nguyên văn và vị trí gốc, độ bao phủ, quyền sử dụng, chi phí và khả năng thay thế. Ưu tiên lõi mỏng và các thư viện nhỏ; không buộc dùng LLM cho tra cứu nguyên văn. Tách tìm ứng viên khỏi xác minh độc lập. Không gán nhãn đã xác minh cho OCR chưa kiểm, không lấy điểm gần nghĩa làm bằng chứng đúng, không lấy benchmark chung thay dữ liệu chuẩn riêng của BodhiAtlas.
