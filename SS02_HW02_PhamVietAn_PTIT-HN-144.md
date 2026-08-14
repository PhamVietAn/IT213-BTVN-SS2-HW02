# BÀI TẬP 2: TÍNH TOÁN — CƠ CHẾ TOKENIZATION & CONTEXT WINDOW

**Học viên:** Phạm Việt An  
**Mã lớp/MSV:** PTIT-HN-144  
**Môn học:** AI Integration in Action — Session 02  

---

## 1. CƠ CHẾ TOKENIZATION VÀ ĐẶC THÙ XỬ LÝ NGÔN NGỮ TIẾNG VIỆT

### a. Khái niệm Tokenization
- **Tokenization** là quá trình chuyển đổi văn bản thô (chuỗi ký tự con người đọc được) thành các đơn vị nhỏ hơn gọi là **Token** (có thể là một từ hoàn chỉnh, một cụm ký tự/subword, hoặc ký tự đơn). Sau đó, các token này được ánh số hóa thành các ID số integer tương ứng để mô hình ngôn ngữ lớn (LLM) có thể đưa vào tính toán vector hóa (Embedding).
- Hầu hết các bộ Tokenizer hiện đại của LLM (như BPE - Byte Pair Encoding trong Llama, Tiktoken trong OpenAI, hay WordPiece/SentencePiece trong Qwen) xây dựng một bộ từ vựng (Vocabulary) cố định dựa trên thống kê tần suất xuất hiện của các chuỗi ký tự trong tập dữ liệu huấn luyện (Training Corpus).

### b. Nguyên nhân Tiếng Việt tốn nhiều Token hơn Tiếng Anh
Cùng một câu có cùng ý nghĩa, Tiếng Việt tiêu tốn trung bình gấp 1.4 – 1.8 lần số lượng token so với Tiếng Anh do 2 nguyên nhân cốt lõi sau:

1. **Thiên vị tập dữ liệu huấn luyện (Corpus & Vocabulary Bias):**
   - Các tokenizer phổ biến (Llama, Qwen, GPT) được xây dựng với tập dữ liệu huấn luyện chiếm áp đảo là Tiếng Anh (>80-90%). 
   - Do đó, từ vựng tiếng Anh phổ biến (ví dụ: `technical`, `documentation`, `guide`) được lưu trữ dưới dạng **1 token đơn lẻ**. 
   - Ngược lại, tiếng Việt chiếm tỉ lệ cực nhỏ trong từ vựng tokenizer, dẫn đến việc các từ tiếng Việt không được công nhận là một token nguyên khối mà bị xẻ nhỏ thành nhiều **sub-words** hoặc chuỗi ký tự rời rạc.

2. **Đặc trưng âm tiết có dấu & từ ghép Tiếng Việt (Unicode & Diacritics):**
   - Tiếng Việt là ngôn ngữ đơn lập, các từ ghép có khoảng trắng giữa các tiếng (ví dụ: `hướng dẫn kỹ thuật` gồm 4 tiếng).
   - Tiếng Việt chứa nhiều tổ hợp ký tự có dấu thanh và dấu phụ phức tạp (ví dụ: `ươ`, `ẵ`, `ệ`, `ị`). Nếu tokenizer xử lý ở cấp độ Byte (Byte-level BPE), một ký tự có dấu UTF-8 có thể tiêu tốn từ 2 đến 3 bytes. Tokenizer sẽ chia nhỏ một tiếng như `hướng` thành các phần: `h`, `ươ`, `ng` (tốn 2-3 tokens), trong khi từ tương đương tiếng Anh `guide` chỉ tốn đúng 1 token.

---

## 2. PHÂN TÍCH HIỆN TƯỢNG VÀ NGUYÊN NHÂN TRÀN CONTEXT WINDOW

### a. Hiện tượng xảy ra khi gửi Request
Khi gửi request chứa 8,000 từ thô Tiếng Việt (~12,000 tokens) đến Ollama chạy mô hình Qwen2.5-Coder:7B (với Context Window mặc định 8,192 tokens), hệ thống sẽ xảy ra một trong hai kịch bản sau:

1. **Kịch bản 1 (Truncation - Cắt gọt dữ liệu):** Ollama tự động cắt bỏ (truncate) phần văn bản vượt quá 8,192 tokens (thường cắt bớt đoạn đầu hoặc đoạn giữa của tài liệu) để ép vừa vào bộ nhớ bối cảnh.
2. **Kịch bản 2 (Error Out-of-Memory / Context Exceeded):** API của Ollama hoặc Spring AI trả về lỗi HTTP 400 Bad Request hoặc 500 Internal Server Error báo lỗi vượt giới hạn context.

### b. Hậu quả đối với chất lượng tóm tắt
- **Mất mát thông tin nghiêm trọng:** Do khoảng 4,000 tokens (~33% tài liệu) bị cắt bỏ, bản tóm tắt thu được sẽ bỏ sót toàn bộ các phần kỹ thuật quan trọng nằm trong vùng bị cắt.
- **Hiện tượng ảo giác (Hallucination):** Khi bối cảnh bị đứt đoạn, mô hình mất khả năng suy luận logic liên tục, dẫn đến việc tự bịa ra thông tin không có trong tài liệu gốc.
- **Không có dung lượng cho Output:** Context Window phải chứa cả Input lẫn Output:
  $$\text{Total Tokens} = \text{Input Tokens} + \text{Output Tokens} \le \text{Context Window}$$
  Khi Input Tokens (~12,000) đã trần vượt mức $8,192$, mô hình hoàn toàn không còn không gian bộ nhớ để sinh ra câu trả lời đầu ra (Output).

---

## 3. ĐỀ XUẤT 2 GIẢI PHÁP KỸ THUẬT KHẮC PHỤC

Để khắc phục giới hạn Context Window mà vẫn tóm tắt chính xác toàn bộ tài liệu 8,000 từ, ta áp dụng 2 giải pháp kỹ thuật sau:

### **Giải pháp 1: Áp dụng kỹ thuật Chunking & MapReduce (Xử lý theo đoạn)**

#### *Cách thức triển khai:*
1. **Chia nhỏ văn bản (Split/Chunking):** Tách tài liệu 12,000 tokens thành 4 đoạn nhỏ (Chunks), mỗi đoạn khoảng 3,000 tokens (kèm 200 tokens overlap để giữ ngữ cảnh giữa các đoạn).
2. **Giai đoạn Map (Tóm tắt từng đoạn):** Gửi từng Chunk riêng biệt đến LLM với prompt: *"Hãy tóm tắt các điểm chính của đoạn văn bản kỹ thuật này"*. Kết quả thu về là 4 bản tóm tắt ngắn (mỗi bản khoảng 300 tokens).
3. **Giai đoạn Reduce (Tổng hợp bản tóm tắt cuối):** Gom 4 bản tóm tắt ngắn thành một prompt tổng hợp (tổng cộng ~$4 \times 300 = 1,200$ tokens, hoàn toàn nằm trong giới hạn 8,192) và gửi tới LLM với prompt: *"Dựa vào các tóm tắt thành phần dưới đây, hãy viết một bản tóm tắt tổng thể hoàn chỉnh cho toàn bộ tài liệu kỹ thuật"*.

#### *Sơ đồ kiến trúc MapReduce:*
```text
Tài liệu thô (12,000 tokens) 
  ├── Chunk 1 (3,000 tk) ──► LLM Map ──► Summary 1 (300 tk) ──┐
  ├── Chunk 2 (3,000 tk) ──► LLM Map ──► Summary 2 (300 tk) ──┼──► LLM Reduce ──► Final Summary
  ├── Chunk 3 (3,000 tk) ──► LLM Map ──► Summary 3 (300 tk) ──┤
  └── Chunk 4 (3,000 tk) ──► LLM Map ──► Summary 4 (300 tk) ──┘
```

#### *Ưu điểm:*
- Xử lý được tài liệu với độ dài bất kỳ (dù là 100,000 tokens).
- Không yêu cầu nâng cấp phần cứng máy local.

---

### **Giải pháp 2: Cấu hình mở rộng Context Window (`num_ctx`) trong Ollama**

#### *Cách thức triển khai:*
Mô hình `Qwen2.5-Coder:7B` có khả năng hỗ trợ gốc bối cảnh tối đa lên đến 32k hoặc 128k tokens. Tuy nhiên Ollama đặt mặc định `num_ctx = 8192` (hoặc `2048`) để tiết kiệm RAM. Ta có thể tăng thông số `num_ctx` lên **16,384** (16k tokens) thông qua 2 cách:

1. **Cách A: Cấu hình trực tiếp trong Modelfile của Ollama**
   Tạo file `Modelfile`:
   ```dockerfile
   FROM qwen2.5-coder:7b
   PARAMETER num_ctx 16384
   ```
   Tạo mô hình mới từ CLI:
   ```bash
   ollama create qwen2.5-coder-16k -f ./Modelfile
   ```

2. **Cách B: Cấu hình từ Spring AI application.properties**
   ```properties
   spring.ai.ollama.chat.options.num-ctx=16384
   ```

#### *Đánh giá kỹ thuật:*
- **Ưu điểm:** Gửi được toàn bộ tài liệu trong 1 request duy nhất, giữ nguyên tính toàn vẹn của ngữ cảnh không bị đứt đoạn.
- **Đánh giá tài nguyên:** Tăng `num_ctx` từ 8k lên 16k đòi hỏi máy chủ tính toán/Card đồ họa (GPU VRAM hoặc System RAM) phải tốn thêm khoảng **2GB - 4GB RAM/VRAM** cho bộ nhớ KV Cache, và thời gian sinh câu phản hồi (Latency) sẽ tăng lên.
