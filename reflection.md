# Reflection – Hackathon VinFast Assistant

## 1. Role cụ thể trong nhóm

**Data & Backend Engineer – phụ trách RAG Pipeline**

Chịu trách nhiệm toàn bộ luồng từ dữ liệu thô đến lúc dữ liệu có thể truy vấn được — bao gồm thu thập, làm sạch, vector hóa và lưu trữ vào database. Đây là tầng nền tảng mà các phần khác của hệ thống (agent, frontend) phụ thuộc vào.

---

## 2. Phần phụ trách cụ thể

**Đóng góp 1 — Data Ingestion Pipeline (`backend/ingest.py`)**
Viết script xử lý 8 file markdown tài liệu hướng dẫn sử dụng VF7/VF8/VF9. Script tự động chia văn bản theo heading H2/H3 và dấu phân cách, lọc nhiễu (bảng markdown, icon unicode, mục lục, ảnh placeholder), tự nhận diện xe và phân loại category. Output: file `knowledge_base_articles.json` gồm 2516 chunks sạch, có cấu trúc metadata đầy đủ.

**Đóng góp 2 — Vectorization & Database Storage (`backend/vectorize_to_db.py`)**
Viết script đọc JSON, chuyển từng chunk thành LangChain Document, dùng model `sentence-transformers/all-MiniLM-L6-v2` để tạo embedding vector 384 chiều, sau đó lưu vào PostgreSQL (Supabase) qua PGVector theo batch 50 docs. Toàn bộ 2516 documents đã được lưu thành công vào collection `vinfast_manual_vectors`.

**Đóng góp 3 — Verification Script (`backend/verify_db.py`)**
Viết script kiểm tra end-to-end: kết nối DB, chạy similarity search với câu hỏi thực tế, in kết quả kèm score và metadata. Xác nhận pipeline hoạt động đúng trước khi bàn giao cho phần agent.

---

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất?

**Mạnh nhất: Chunking strategy**
Việc chia chunk theo heading thay vì chia cứng theo số ký tự giữ được ngữ cảnh của từng mục. Kết hợp với metadata (chapter, section, car_model, category) giúp retrieval có thể filter trước khi similarity search — chính xác hơn nhiều so với tìm kiếm toàn bộ corpus.

**Yếu nhất: Embedding model cho tiếng Việt**
Model `all-MiniLM-L6-v2` được train chủ yếu trên tiếng Anh. Score similarity khi test với câu hỏi tiếng Việt chỉ đạt ~0.39 — khá thấp. Điều này có nghĩa là retrieval có thể trả về kết quả không thực sự liên quan nhất, ảnh hưởng trực tiếp đến chất lượng câu trả lời của LLM. Lý do chọn model này là vì chạy được local, không cần API key, phù hợp với thời gian hackathon — nhưng đây là điểm đánh đổi rõ ràng.

---

## 4. Đóng góp cụ thể khác

- **Debug môi trường:** `db.py` dùng `load_dotenv(dotenv_path="./.env")` với đường dẫn tương đối, gây lỗi `TypeError: quote_from_bytes() expected bytes` khi chạy từ thư mục khác vì không load được biến môi trường. Tìm ra nguyên nhân và fix bằng cách load `.env` bằng `Path(__file__).parent` trước khi import module.
- **Xử lý noise trong dữ liệu:** Phát hiện các chunk rác như dòng chỉ có `!image_placeholder`, bảng markdown không có nội dung thực, mục lục lặp lại toàn bộ heading — tất cả đều bị lọc ra. Nếu không lọc, những chunk này sẽ "pha loãng" kết quả retrieval.
- **Batch processing:** Ban đầu thử insert toàn bộ 2516 docs một lần, dễ gây timeout với Supabase free tier. Chuyển sang batch 50 docs giải quyết vấn đề này mà không cần thay đổi logic DB.

---

## 5. Một điều học được trong hackathon mà trước đó chưa biết

**PGVector — vector search ngay trong PostgreSQL.**

Trước hackathon, nghĩ rằng muốn làm vector search thì phải dùng hệ thống riêng như Pinecone, Weaviate, hay Chroma. Thực tế PostgreSQL với extension pgvector làm được điều tương tự — lưu vector dạng cột, query cosine similarity bằng SQL, filter kết hợp với metadata trong cùng một câu query. Điều này giúp đơn giản hóa stack đáng kể: không cần sync dữ liệu giữa hai hệ thống, không cần học thêm API của vector DB mới.

---

## 6. Nếu làm lại, đổi gì?

**Đổi embedding model ngay từ đầu:** Dùng `paraphrase-multilingual-MiniLM-L12-v2` thay vì `all-MiniLM-L6-v2`. Model này hỗ trợ 50+ ngôn ngữ bao gồm tiếng Việt, cùng kích thước nhỏ gọn, chạy được local. Việc đổi model sau khi đã insert 2516 docs vào DB đòi hỏi xóa toàn bộ collection và chạy lại — tốn thêm 30-40 phút. Nếu chọn đúng từ đầu thì tránh được bước này.

**Thêm deduplication check:** Script hiện tại không kiểm tra xem chunk đã tồn tại trong DB chưa. Chạy lại `vectorize_to_db.py` sẽ insert trùng toàn bộ 2516 docs. Nên hash `content` của mỗi chunk và check trước khi insert.

**Tách config chunk size ra file riêng:** Hiện tại `MAX_CHUNK_SIZE = 800` hardcode trong `ingest.py`. Nên đưa vào `.env` hoặc config file để dễ thử nghiệm các giá trị khác nhau mà không cần sửa code.

---

## 7. AI giúp gì? AI sai/mislead ở đâu?

**AI giúp được:**

- Viết nhanh boilerplate code cho chunking, batch processing, và LangChain Document conversion — tiết kiệm khoảng 1-2 giờ so với tự viết từ đầu.
- Giải thích rõ sự khác biệt giữa các vector DB options (PGVector vs Chroma vs Pinecone) và trade-off của từng cái, giúp đưa ra quyết định kiến trúc nhanh hơn.
- Debug lỗi `TypeError: quote_from_bytes()` — chỉ ra ngay nguyên nhân là `load_dotenv` không load được file do đường dẫn tương đối.

**AI sai/mislead:**

- Ban đầu AI gợi ý dùng `langchain_community.embeddings.HuggingFaceEmbeddings` — đây là class đã deprecated từ LangChain 0.2.2, gây warning liên tục khi chạy. Class đúng phải là `langchain_huggingface.HuggingFaceEmbeddings`. AI không chủ động cảnh báo điều này mà chỉ dùng class cũ theo thói quen từ training data.
- AI không tự nhận ra vấn đề tiếng Việt với `all-MiniLM-L6-v2` cho đến khi chạy thực tế và thấy score thấp. Nếu hỏi trước "model nào tốt cho tiếng Việt" thì AI trả lời đúng — nhưng AI không chủ động đặt câu hỏi đó, cứ dùng model mặc định phổ biến nhất.
