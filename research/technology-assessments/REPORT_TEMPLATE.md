# Báo cáo nghiên cứu công nghệ — Tên công nghệ

**Mã đề tài:** PNN (R2 nếu cập nhật)  
**Ngày khảo sát / cập nhật:** DD/MM/YYYY (giờ Việt Nam)  
**Đối tượng:** Công cụ, thư viện, nguồn dữ liệu, thuật toán hoặc chuẩn  
**Nguồn và phiên bản khảo sát:** Đường dẫn, tag/commit hoặc phiên bản chuẩn, ngày truy cập  
**Trạng thái:** Dự thảo / Đang thẩm định / Hoàn thành khảo sát / Cần cập nhật  
**Phạm vi kiểm thử:** Chưa chạy / Thử cô lập / Thử công cụ gốc / Thử tích hợp BodhiAtlas

> Viết cho người biên soạn sách và từ điển, không chỉ cho lập trình viên. Nghiên cứu sâu, trình bày đơn giản; dùng tiếng Việt tự nhiên, giải thích từ chuyên môn lần đầu. Giữ nguyên tên công nghệ, API, mã nguồn, mã trạng thái và tên file. Không viết lại README của công cụ rồi coi là thẩm định. Không lặp ý để tăng độ dài; đưa mã dài, log và bảng kiểm chi tiết vào phụ lục.

## 1. Kết luận tóm tắt

Trả lời trước: công nghệ làm gì, giúp BodhiAtlas ở đâu, nên dùng toàn bộ, dùng một phần, học hỏi hay hoãn? Nêu lý do chính, mức tin cậy, rủi ro và điều kiện cần đạt. Đây là khuyến nghị nghiên cứu, không phải quyết định triển khai.

Dùng một nhãn kết luận nhất quán: ADOPT (đề nghị dùng nếu đạt điều kiện), ADAPT (cần điều chỉnh), USE AS COMPONENT/COMPONENT (dùng thành phần), REFERENCE (tham khảo), TRIAL ONLY (chỉ thử), DEFER (hoãn), REJECT (không phù hợp), UNKNOWN (chưa đủ căn cứ). Nhãn ADOPT không thay cho nghiệm thu.

## 2. Công nghệ này là gì?

Nêu mục đích, đối tượng sử dụng, dạng đầu vào/đầu ra, phạm vi và phiên bản đã đọc. Phân biệt công cụ hiện có với tính năng dự kiến.

## 3. Cách thức hoạt động

Mô tả luồng dữ liệu, thành phần và thuật toán chính đã quan sát. Chỉ dùng sơ đồ khi giúp dễ hiểu. Tách hoạt động thực tế của công cụ khỏi cách tích hợp dự kiến.

## 4. Giá trị đối với BodhiAtlas

Đối chiếu [yêu cầu nghiệp vụ](../../docs/PRD.md), [nền tảng V1](../../docs/V1_CORE_FOUNDATION.md) và [các rủi ro, cổng chất lượng](../../docs/ACADEMIC_RISKS_AND_VERIFICATION.md) theo đúng vai trò của công nghệ. Không chấm thiếu chỉ vì công nghệ không được thiết kế làm việc khác.

| Nhu cầu | Công nghệ hỗ trợ thế nào? | Còn thiếu / rủi ro | Cách kiểm tra |
|---|---|---|---|
| ... | Có sẵn / Cấu hình / Mở rộng / Bên ngoài / Thiếu / Chưa rõ / Không áp dụng | ... | ... |

## 5. Phân tích kỹ thuật và phần đáng tận dụng

Đọc mã nguồn, cấu trúc dữ liệu, thuật toán, giao diện lập trình và phụ thuộc liên quan. Ghi file, dòng, phiên bản. Chỉ rõ phần có thể tái sử dụng, phần BodhiAtlas phải tự sở hữu, chi phí tích hợp và bảo trì. Với chuẩn hoặc nguồn dữ liệu, thay đọc code bằng kiểm tra đặc tả, mẫu dữ liệu, định danh và quy trình cập nhật.

## 6. Hạn chế và rủi ro

Nêu lỗi có thể xảy ra, chứng cứ và hậu quả. Kiểm đúng phạm vi: nguyên văn, ấn bản, vị trí nguồn, thiếu trang, lỗi OCR, tìm đa ngữ, quyền sử dụng, bảo mật và khả năng thay thế. Tách giấy phép mã, model, tài liệu, bản dịch, ảnh và đầu ra; không đưa dữ liệu mật lên repo công khai. Nêu chi phí theo phép đo hoặc giả định rõ ràng, không bịa số.

## 7. So sánh các lựa chọn cùng vai trò

So với giải pháp đơn giản nhất và ứng viên cùng chức năng. Không dùng số sao GitHub hay điểm kiểm thử do nhà phát triển công bố làm chứng cứ nghiệm thu. Nếu chưa so trên cùng dữ liệu và môi trường, ghi rõ.

## 8. Phương án áp dụng

Đề xuất cách dùng tối giản: dùng nguyên công cụ, dùng thành phần, học cách thiết kế hoặc không dùng. Nêu dữ liệu vào/ra, trách nhiệm giữ bản gốc, kiểm tra chất lượng, quyền truy cập, công sức và phương án thay thế. Không thay PRD hoặc tự chốt kiến trúc.

## 9. Kiểm thử và điều kiện nghiệm thu

Ghi dữ liệu mẫu có quyền, đáp án chuẩn, phiên bản/cấu hình, máy chạy, lệnh, số liệu, log và tiêu chí đạt/trượt. Có ca đúng, ca sai, ca thiếu dữ liệu. Tách rõ bảng kế hoạch khỏi kết quả thực chạy. Không suy diễn kiểm thử mô phỏng thành kiểm thử công cụ thật. Với chứng cứ, kiểm độc lập việc mở lại đúng file/ấn bản/vị trí và không xác nhận sai; kết quả tìm kiếm không đồng nghĩa nhận định học thuật đúng.

## 10. Kết luận và việc tiếp theo

Tóm tắt việc nên làm, việc chưa nên làm, cổng chất lượng chưa qua, điều chưa biết, nguyên nhân và điều kiện cần đánh giá lại. Chỉ ra quyết định còn cần chủ dự án duyệt.

## 11. Nguồn tham khảo và bảng căn cứ

Mỗi nhận định quan trọng phải có căn cứ đọc được và giới hạn. Dùng mã sau để nối nội dung với bảng căn cứ: DOC (tài liệu), CODE (mã đã đọc), TESTED (đã chạy đối tượng thật, có log), TESTED-ISOLATED (thử cô lập, có log), ISSUE (báo lỗi chưa chắc tái hiện), INFERRED (suy luận), UNKNOWN (chưa biết). Có file test không có nghĩa đã chạy test.

| Mã | Nhận định | Loại căn cứ | URL/file và vị trí | Phiên bản | Giới hạn |
|---|---|---|---|---|---|
| E01 | ... | DOC/CODE/... | ... | ... | ... |

## Phụ lục (nếu cần)

Mã thử nghiệm, cấu hình, nhật ký, dữ liệu mẫu được phép chia sẻ, bảng kiểm chi tiết. Dẫn đường tới file có thật. Không tạo phụ lục trống chỉ để đủ mẫu.

---

### Kiểm tra trước khi đưa vào danh mục

- Người không chuyên đọc kết luận có hiểu lợi ích, giới hạn và việc cần làm không?
- Các luận điểm chính có căn cứ và phiên bản; kết quả thực chạy có log không?
- Đã phân biệt nguồn gốc, vị trí, chất lượng trích xuất và ý nghĩa học thuật chưa?
- Đã kiểm tra quyền sử dụng, bảo mật, khả năng thay thế và những điều chưa rõ chưa?
- Báo cáo mới có thật, đường dẫn đúng, lịch sử cũ còn nguyên, số đếm README đúng không?

**Quy ước từ ngữ:** Tiếp nhận tài liệu (ingestion); phân tích cấu trúc (parsing); tra cứu (retrieval); ánh xạ về nguồn gốc (source mapping); nguồn gốc và lịch sử xử lý (provenance); nhận dạng chữ từ ảnh (OCR); mô hình ngôn ngữ lớn (LLM); kiểm thử đối chứng (benchmark); thử nghiệm tính khả thi (POC). Dùng tên viết tắt khi cần đối chiếu mã nguồn, giải thích một lần; không lạm dụng từ tiếng Anh.
