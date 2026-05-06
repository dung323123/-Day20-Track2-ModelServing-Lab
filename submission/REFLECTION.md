# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Nguyễn Mạnh Dũng
**Cohort:** AI20_K1
**Ngày submit:** 06/05/2026

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

> Paste output của `python 00-setup/detect-hardware.py` vào đây, hoặc điền thủ công:

- **OS:** Linux 6.17.0-22-generic (x86_64)
- **CPU:** Intel(R) Core(TM) Ultra 7 155H
- **Cores:** 22 physical / 22 logical
- **CPU extensions:** AVX2 (AVX-512: no, NEON: no)
- **RAM:** 15.0 GB
- **Accelerator:** CPU only (no discrete accelerator)
- **llama.cpp backend đã chọn:** CPU (AVX/NEON tuning)
- **Recommended model tier:** Qwen2.5-1.5B-Instruct (Q4_K_M)

**Setup story** (≤ 80 chữ): những gì cần thay đổi để lab chạy được trên máy bạn (vd: dùng WSL2, install CUDA Toolkit, fall back sang Vulkan vì ROCm phiên bản kén, tắt antivirus để pip install nhanh hơn, v.v.):

Mình chạy lab trên Linux CPU-only nên không dùng CUDA/ROCm/Metal. Setup chủ yếu là tạo `.venv`, cài `llama-cpp-python` bản CPU, tải model Qwen2.5-1.5B GGUF và tinh chỉnh thread count để tối ưu tốc độ decode.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

> Paste bảng từ `benchmarks/01-quickstart-results.md` xuống đây (auto-generated bởi `python 01-llama-cpp-quickstart/benchmark.py`).

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| qwen2.5-1.5b-instruct-q4_k_m.gguf | 964 | 172 / 190 | 54.7 / 57.6 | 3611 / 3803 / 3868 | 18.3 |
| qwen2.5-1.5b-instruct-q2_k.gguf   | 858 | 190 / 223 | 46.6 / 49.6 | 3090 / 3344 / 3346 | 21.5 |

**Một quan sát** (≤ 50 chữ): Q4_K_M vs Q2_K trên máy bạn — số liệu nói gì? Quality đáng đánh đổi không?

Q2_K nhanh hơn (TPOT thấp hơn, decode ~21.5 tok/s), nhưng chất lượng câu trả lời ngắn hơn và dễ mất ý hơn Q4_K_M. Với RAM 15 GB, mình ưu tiên Q4_K_M cho chất lượng ổn định thay vì đổi lấy thêm tốc độ.

---

## 3. Track 02 — llama-server load test

> Chạy 2 lần locust ở concurrency 10 và 50, paste tóm tắt bên dưới.

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.87 | 9500 | 14000 | 14000 | 10/52 (19.23%) |
| 50 | 0.96 | 14000 | 27000 | 29000 | 14/56 (25.00%) |

**KV-cache observation** (từ `record-metrics.py`): peak `llamacpp:kv_cache_usage_ratio` ở concurrency 50 = `0.00` trong file hiện tại, nghĩa là lần record này chưa capture đúng thời điểm có tải hoặc endpoint metrics chưa trả đủ signal KV-cache. Tuy vậy, từ load-test có thể thấy latency tăng mạnh khi concurrency tăng (P95/P99 tăng rõ), và `long-rag` fail nhiều với lỗi HTTP 400.

Trong run này, task `long-rag` bị lỗi `400 Client Error` lặp lại, còn `short` vẫn chạy. Điều đó cho thấy pipeline request shape/validation cho prompt dài chưa ổn định ở chế độ tải, nên số fail không đến từ timeout thuần mà từ lỗi request ở endpoint.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** stub: localhost only (single-node local serving)
- **N17 (Data pipeline):** stub: in-memory data flow inside `pipeline.py`
- **N18 (Lakehouse):** stub: chưa nối Delta/Iceberg, dùng dữ liệu toy
- **N19 (Vector + Feature Store):** stub: `TOY_DOCS` + keyword overlap retrieval (chưa nối Qdrant/Feast)

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: ~0 ms (không có bước embed riêng, retrieval toy keyword)
- retrieve: ~0.0 ms
- llama-server: ~1241.2–6425.3 ms (3 query mẫu: 2842.8 / 1241.2 / 6425.3)

**Reflection** (≤ 60 chữ): bottleneck nằm ở đâu? Có khớp với kỳ vọng không?

Bottleneck nằm ở bước gọi `llama-server` (chiếm gần như toàn bộ `total`), còn retrieve gần như tức thì do dùng toy docs trong RAM. Kết quả này khớp kỳ vọng: khi retrieval rất nhẹ thì thời gian decode/generation của model sẽ chi phối end-to-end latency.

---

## 5. Bonus — The single change that mattered most

> **Most important section.** Pick **một** thay đổi từ bonus track (build flag, thread sweep, quant pick, GPU offload, KV-cache quantization, speculative decoding, bất cứ challenge nào trong `BONUS-llama-cpp-optimization/CHALLENGES.md`) đã tạo ra speedup lớn nhất trên máy bạn.

**Change:** Tuning `-t` bằng thread sweep trên CPU-only (Qwen2.5-1.5B Q4_K_M), và chọn `-t 11` thay vì cấu hình oversubscribe (`-t 44`).

**Before vs after** (paste 2-3 dòng từ sweep output):

```text
before: -t 44  -> 12.8 tok/s
after:  -t 11  -> 20.9 tok/s
speedup: ~1.63x
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Decode của LLM trên CPU bị giới hạn bởi memory bandwidth nhiều hơn là FLOPs thuần. Khi tăng thread quá cao (đặc biệt oversubscribe), nhiều worker cùng tranh chấp băng thông RAM và cache hierarchy, nên thời gian chờ dữ liệu tăng nhanh hơn lợi ích song song.

Kết quả sweep cho thấy đường cong peak ở mức thread vừa phải (`-t 11`) rồi giảm dần ở `-t 22` và `-t 44`. Điều này khớp với mô hình “memory-bound decode”: thêm thread sau điểm tối ưu không làm tăng throughput mà còn gây overhead scheduling + contention.

---

## 6. (Optional) Điều ngạc nhiên nhất

_(1–2 câu — không bắt buộc, nhưng người grader đọc tất cả)_

Điều ngạc nhiên là `long-rag` fail 400 khá đều ở cả `-u 10` và `-u 50`, trong khi `short` vẫn chạy được. Việc này cho thấy cần chuẩn hóa payload/template cho prompt dài trước khi scale concurrency.

---

## 7. Self-graded checklist

- [ ] `hardware.json` đã commit
- [ ] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [ ] `benchmarks/01-quickstart-results.md` đã commit
- [ ] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [ ] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [ ] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [ ] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
