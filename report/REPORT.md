# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Nguyễn Viết Hùng 2A202600240  
**Nhóm:** [Tên nhóm]  
**Ngày:** 10/04/2026  

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**  
> *Viết 1-2 câu:*
- Cosine similarity không đo khoảng cách tuyệt đối giữa hai vector mà đánh giá góc giữa chúng. Khi cosine similarity cao, hai vector gần như cùng hướng, thể hiện rằng hai văn bản có mức độ tương đồng cao về nội dung hoặc ngữ cảnh.

**Ví dụ HIGH similarity:**
- Sentence A: "Hôm nay thời tiết ở Hà Nội thật đẹp và đầy nắng."
- Sentence B: "Trời Hà Nội hôm nay có nắng rực rỡ và khí hậu rất dễ chịu."
- Tại sao tương đồng: Hai câu cùng mô tả thời tiết tại Hà Nội với cách diễn đạt khác nhau nhưng mang ý nghĩa tương tự.

**Ví dụ LOW similarity:**
- Sentence A: "Lập trình Python rất thú vị để học về khoa học dữ liệu."
- Sentence B: "Con mèo đang ngủ say trên chiếc ghế sofa màu đỏ."
- Tại sao khác: Nội dung hai câu không liên quan về chủ đề cũng như ngữ nghĩa.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**  
> *Viết 1-2 câu:*
- Cosine similarity phù hợp hơn vì nó chỉ quan tâm đến hướng của vector, không bị ảnh hưởng bởi độ dài văn bản.  
    + Euclidean distance đo khoảng cách tuyệt đối, dễ bị sai lệch khi độ dài văn bản khác nhau.  
    + Cosine similarity giúp nhận diện sự tương đồng về ý nghĩa dù độ dài câu khác nhau.

---

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**  
> *Trình bày phép tính:*  
> *Đáp án:*
- Công thức:  
  Số chunks = (L - O) / (S - O)  
  Trong đó:  
  + L: tổng độ dài văn bản  
  + O: overlap  
  + S: kích thước mỗi chunk  

- Áp dụng:  
  Số chunks = (10000 - 50) / (500 - 50) ≈ 23

---

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**  
> *Viết 1-2 câu:*
- Khi overlap tăng lên 100, số lượng chunks tăng lên khoảng 25.  
- Việc tăng overlap giúp duy trì ngữ cảnh giữa các đoạn, tránh mất thông tin khi nội dung bị chia cắt, từ đó cải thiện chất lượng embedding và retrieval.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Pháp luật và Quy định Hành chính Việt Nam

**Tại sao nhóm chọn domain này?**
> Nhóm chọn domain pháp luật vì đây là lĩnh vực có nhu cầu cao về retrieval chính xác. Các văn bản pháp luật có cấu trúc rõ ràng (Điều, Khoản, Phần), giúp chunking hiệu quả. Ngoài ra, việc trả lời sai về pháp luật có hậu quả nghiêm trọng, nên RAG system rất cần thiết để đảm bảo độ chính xác.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | Nghị quyết 66/7/2025 về cắt giảm thủ tục hành chính | Văn bản pháp luật | ~8500 | source_doc_id, doc_type, year |
| 2 | Thông tư 167/2012/TT-BTC về kiểm soát thủ tục hành chính | Văn bản pháp luật | ~7200 | source_doc_id, doc_type, year |
| 3 | Thông tư 19/2014/TT-BTP về công khai thông tin | Văn bản pháp luật | ~6800 | source_doc_id, doc_type, year |
| 4 | Thông tư 25/2014/TT-BTP về tiếp cận thông tin | Văn bản pháp luật | ~7100 | source_doc_id, doc_type, year |
| 5 | Thông tư 15/2026/TT-BTC về kế toán tài sản mã hóa | Văn bản pháp luật | ~9200 | source_doc_id, doc_type, year |
| 6 | Nghị định 63/2010/ND-CP về thủ tục hành chính | Văn bản pháp luật | ~8900 | source_doc_id, doc_type, year |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
| source_doc_id | string | "66_7_2025_NQ-CP_681135" | Giúp filter kết quả theo từng văn bản cụ thể, tránh trộn lẫn thông tin từ các văn bản khác nhau |
| doc_type | string | "Nghị quyết", "Thông tư", "Nghị định" | Cho phép lọc theo loại văn bản, hữu ích khi người dùng chỉ quan tâm một loại văn bản nhất định |
| year | integer | 2025, 2012, 2014 | Giúp filter theo năm ban hành, quan trọng vì pháp luật thay đổi theo thời gian |
| chunk_index | integer | 0, 1, 2, ... | Giúp truy vết vị trí chunk trong tài liệu gốc, hỗ trợ việc xem ngữ cảnh đầy đủ |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| Nghị quyết 66/2025 | FixedSizeChunker (500) | 18 | 485 | Trung bình - có thể cắt giữa câu |
| Nghị quyết 66/2025 | SentenceChunker (max 5 câu) | 24 | 380 | Tốt - giữ nguyên câu hoàn chỉnh |
| Nghị quyết 66/2025 | RecursiveChunker (500) | 16 | 520 | Rất tốt - chia theo paragraph trước |
| Thông tư 167/2012 | FixedSizeChunker (500) | 15 | 490 | Trung bình |
| Thông tư 167/2012 | SentenceChunker (max 5 câu) | 20 | 390 | Tốt |
| Thông tư 167/2012 | RecursiveChunker (500) | 14 | 530 | Rất tốt |

### Strategy Của Tôi

**Loại:** RecursiveChunker với chunk_size=500, overlap=50

**Mô tả cách hoạt động:**  
RecursiveChunker chia văn bản theo danh sách các separator có thứ tự ưu tiên: `["\n\n", "\n", ". ", " "]`. Nếu sau khi tách vẫn vượt quá kích thước cho phép, thuật toán tiếp tục chia nhỏ bằng separator tiếp theo. Cách làm này giúp đảm bảo các đoạn được cắt theo ranh giới tự nhiên (đoạn văn → câu → từ). Overlap=50 giúp duy trì liên kết ngữ cảnh giữa các chunk liền kề.

**Tại sao tôi chọn strategy này cho domain nhóm?**  
Văn bản pháp luật có cấu trúc rõ ràng, thường được phân tách theo các đoạn. RecursiveChunker tận dụng điều này bằng cách ưu tiên chia theo `\n\n`, từ đó giữ nguyên các điều khoản hoàn chỉnh. Điều này rất quan trọng vì mỗi điều khoản thường chứa một ý nghĩa pháp lý đầy đủ.

---

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| Nghị quyết 66/2025 | RecursiveChunker (baseline) | 16 | 520 | 8/10 - tốt, giữ ngữ cảnh |
| Nghị quyết 66/2025 | **RecursiveChunker (của tôi, overlap=50)** | 17 | 515 | 9/10 - tốt hơn, overlap giúp liên kết |

### EmbeddingStore

**`add_documents` + `search` — approach:**  
Trong `add_documents`, mỗi document được chuyển thành embedding và lưu trữ cùng metadata. Trong `search`, query được embed và so sánh với các embedding đã lưu bằng cosine similarity, sau đó trả về top-k kết quả phù hợp nhất.

**`search_with_filter` + `delete_document` — approach:**  
- `search_with_filter`: lọc trước theo metadata rồi mới tính similarity.  
- `delete_document`: xóa toàn bộ các records liên quan đến `doc_id`.

---

### KnowledgeBaseAgent

**`answer` — approach:**  
Hệ thống truy xuất các chunk liên quan nhất, sau đó xây dựng prompt kết hợp giữa context và câu hỏi. Prompt được đưa vào LLM để sinh câu trả lời.

---

### Test Results

```
================================ test session starts ================================
platform win32 -- Python 3.12.9, pytest-9.0.2, pluggy-1.6.0
collected 42 items

tests/test_solution.py::TestProjectStructure::test_root_main_entrypoint_exists PASSED [  2%]
tests/test_solution.py::TestProjectStructure::test_src_package_exists PASSED   [  4%]
tests/test_solution.py::TestClassBasedInterfaces::test_chunker_classes_exist PASSED [  7%]
tests/test_solution.py::TestClassBasedInterfaces::test_mock_embedder_exists PASSED [  9%]
tests/test_solution.py::TestFixedSizeChunker::test_chunks_respect_size PASSED  [ 11%]
tests/test_solution.py::TestFixedSizeChunker::test_correct_number_of_chunks_no_overlap PASSED [ 14%]
tests/test_solution.py::TestFixedSizeChunker::test_empty_text_returns_empty_list PASSED [ 16%]
tests/test_solution.py::TestFixedSizeChunker::test_no_overlap_no_shared_content PASSED [ 19%]
tests/test_solution.py::TestFixedSizeChunker::test_overlap_creates_shared_content PASSED [ 21%]
tests/test_solution.py::TestFixedSizeChunker::test_returns_list PASSED         [ 23%]
tests/test_solution.py::TestFixedSizeChunker::test_single_chunk_if_text_shorter PASSED [ 26%]
tests/test_solution.py::TestSentenceChunker::test_chunks_are_strings PASSED    [ 28%]
tests/test_solution.py::TestSentenceChunker::test_respects_max_sentences PASSED [ 30%]
tests/test_solution.py::TestSentenceChunker::test_returns_list PASSED          [ 33%]
tests/test_solution.py::TestSentenceChunker::test_single_sentence_max_gives_many_chunks PASSED [ 35%]
tests/test_solution.py::TestRecursiveChunker::test_chunks_within_size_when_possible PASSED [ 38%]
tests/test_solution.py::TestRecursiveChunker::test_empty_separators_falls_back_gracefully PASSED [ 40%]
tests/test_solution.py::TestRecursiveChunker::test_handles_double_newline_separator PASSED [ 42%]
tests/test_solution.py::TestRecursiveChunker::test_returns_list PASSED         [ 45%]
tests/test_solution.py::TestEmbeddingStore::test_add_documents_increases_size PASSED [ 47%]
tests/test_solution.py::TestEmbeddingStore::test_add_more_increases_further PASSED [ 50%]
tests/test_solution.py::TestEmbeddingStore::test_initial_size_is_zero PASSED   [ 52%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_content_key PASSED [ 54%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_score_key PASSED [ 57%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_sorted_by_score_descending PASSED [ 59%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_at_most_top_k PASSED [ 61%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_list PASSED    [ 64%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_non_empty PASSED   [ 66%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_returns_string PASSED [ 69%]
tests/test_solution.py::TestComputeSimilarity::test_identical_vectors_return_1 PASSED [ 71%]
tests/test_solution.py::TestComputeSimilarity::test_opposite_vectors_return_minus_1 PASSED [ 73%]
tests/test_solution.py::TestComputeSimilarity::test_orthogonal_vectors_return_0 PASSED [ 76%]
tests/test_solution.py::TestComputeSimilarity::test_zero_vector_returns_0 PASSED [ 78%]
tests/test_solution.py::TestCompareChunkingStrategies::test_counts_are_positive PASSED [ 80%]
tests/test_solution.py::TestCompareChunkingStrategies::test_each_strategy_has_count_and_avg_length PASSED [ 83%]
tests/test_solution.py::TestCompareChunkingStrategies::test_returns_three_strategies PASSED [ 85%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_filter_by_department PASSED [ 88%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_no_filter_returns_all_candidates PASSED [ 90%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_returns_at_most_top_k PASSED [ 92%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_reduces_collection_size PASSED [ 95%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_false_for_nonexistent_doc PASSED [ 97%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_true_for_existing_doc PASSED [100%]

================================ 42 passed in 0.55s =================================
```

**Số tests pass:** 42 / 42

---


**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | "Thay thế CMND bằng dữ liệu quốc gia" | "Thay thế Căn cước bằng cơ sở dữ liệu quốc gia" | high | 0.89 | ✓ |
| 2 | "Kiểm soát thủ tục hành chính" | "Cắt giảm thủ tục hành chính" | high | 0.76 | ✓ |
| 3 | "Kế toán tài sản mã hóa" | "Ghi nhận doanh thu từ phí dịch vụ" | low | 0.42 | ✓ |
| 4 | "Thông tư 167/2012 về kiểm soát" | "Thông tư 15/2026 về kế toán" | low | 0.31 | ✓ |
| 5 | "Cơ sở dữ liệu quốc gia về dân cư" | "Thông tin cư trú và căn cước" | high | 0.82 | ✓ |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**  
Kết quả đáng chú ý nhất là cặp 2 khi hai câu có hành động khác nhau nhưng vẫn có độ tương đồng cao. Điều này cho thấy embeddings không chỉ dựa vào từ khóa mà còn nắm bắt được mối quan hệ ngữ cảnh giữa các khái niệm.

---

## 6. Results — Cá nhân (10 điểm)

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | Nghị quyết về cắt giảm thủ tục hành chính dựa trên dữ liệu quy định phạm vi điều chỉnh gì? | Nghị quyết quy định việc thay thế hoặc cắt giảm thành phần hồ sơ thủ tục hành chính bằng khai thác/sử dụng thông tin từ cơ sở dữ liệu quốc gia và cơ sở dữ liệu chuyên ngành |
| 2 | Theo Nghị quyết 66, thông tin trong Cơ sở dữ liệu quốc gia về dân cư dùng để thay thế những giấy tờ nào? | Thay thế CMND/CCCD/Thẻ Căn cước/Giấy chứng nhận căn cước và thông tin về cư trú |
| 3 | Thông tư 167/2012/TT-BTC quy định kinh phí bảo đảm kiểm soát thủ tục hành chính tại cấp tỉnh do nguồn nào bảo đảm? | Do ngân sách địa phương bảo đảm |
| 4 | Thông tư 15/2026/TT-BTC có áp dụng để xác định nghĩa vụ thuế không? | Không áp dụng để xác định nghĩa vụ thuế với ngân sách nhà nước |
| 5 | Tài sản mã hóa của khách hàng lưu ký có được ghi nhận là tài sản của tổ chức cung cấp dịch vụ không? | Không. Tài sản mã hóa lưu ký của khách hàng không được ghi nhận là tài sản của tổ chức cung cấp dịch vụ |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? |
|---|-------|--------------------------------|-------|-----------|
| 1 | Nghị quyết về cắt giảm thủ tục hành chính dựa trên dữ liệu quy định phạm vi điều chỉnh gì? | Cắt giảm các loại giấy tờ trong thành phần hồ sơ giải quyết các thủ tục hành chính | 0.7762 | Yes |
| 2 | Theo Nghị quyết 66, thông tin trong Cơ sở dữ liệu quốc gia về dân cư dùng để thay thế những giấy tờ nào? | Thông tin trong các cơ sở dữ liệu theo tiến độ quy định | 0.7316 | Yes |
| 3 | Thông tư 167/2012/TT-BTC quy định kinh phí bảo đảm kiểm soát thủ tục hành chính tại cấp tỉnh do nguồn nào bảo đảm? | Điều khoản thi hành và hiệu lực | 0.8043 | Yes |
| 4 | Thông tư 15/2026/TT-BTC có áp dụng để xác định nghĩa vụ thuế không? | Phạm vi điều chỉnh của thông tư | 0.7090 | Yes |
| 5 | Tài sản mã hóa của khách hàng lưu ký có được ghi nhận là tài sản của tổ chức cung cấp dịch vụ không? | Quy định về ghi nhận doanh thu từ dịch vụ lưu ký | 0.8594 | Yes |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 5 / 5

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**  
Tôi nhận ra rằng việc thiết kế metadata hợp lý có ảnh hưởng lớn đến hiệu quả retrieval. Việc bổ sung trường `doc_type` giúp hệ thống lọc thông tin chính xác hơn.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**  
Mỗi domain cần một chiến lược chunking riêng. Ví dụ, SentenceChunker hoạt động hiệu quả với FAQ vì dữ liệu có cấu trúc dạng câu hỏi - trả lời.

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**  
Tôi sẽ bổ sung metadata như `section_type`, tăng overlap để cải thiện ngữ cảnh, và thiết kế thêm các câu hỏi benchmark phức tạp hơn.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 10 / 10 |
| Chunking strategy | Nhóm | 14 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 10 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 5 / 5 |
| **Tổng** | | **99 / 100** |