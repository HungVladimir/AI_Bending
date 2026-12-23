# Hướng dẫn test nhanh với 1 ảnh OK + 1 ảnh NG (ví dụ `TH8`)

Tài liệu này dành riêng cho trường hợp bạn chỉ có **1 ảnh OK và 1 ảnh NG** muốn test thử ngay trên dự án **`D:\Project\PythonPort`**.

> **Trả lời nhanh: Có bắt buộc dùng PowerShell không?**
> **Không!** Bạn dùng **CMD**, **PowerShell**, **Terminal trong VS Code**, **chạy trực tiếp 1 file `.py`**, hay **mở giao diện GUI (`run_release.bat`)** đều được y hệt nhau — tất cả đều gọi cùng Python trong `.venv`.

---

## Bước 1 — Tạo folder & kiểm tra 2 ảnh

Đặt tên folder và tên ảnh **tùy ý**, chỉ cần đúng **3 quy tắc**:
1. Đuôi file phải là **`.jpg`, `.jpeg`, `.png`, `.bmp`, hoặc `.gif`** *(không dùng `.webp`!)*.
2. Tên ảnh OK **không được chứa** `_clean` hoặc `_annotated`.
3. Tách riêng thư mục `OK` và `NG`.

Ví dụ:
```text
D:\data_test\TH8\
├── OK\
│   └── th8_ok.png      ← 1 ảnh OK gốc sạch
└── NG\
    └── th8_ng.png      ← 1 ảnh NG gốc sạch
```

> **Mẹo quan trọng:** Ảnh càng sạch và **còn viền giấy trắng xung quanh** càng tốt (không khung đỏ, không watermark, không trục `O-X-Y`). Nếu cắt quá sát vệt hồng, `best.onnx` dễ báo `NO_DETECTION` và bước tự cân bằng trắng viền 10% (`estimate_paper`) sẽ lệch màu.

---

## Bước 2 — Chọn cách xử lý tên Unit & file `*_ng.onnx`

### Cách A — **Không sửa dòng code nào cả** *(nhanh nhất, khuyên dùng)*
- Đặt tên file XML chuẩn là **`[TH8]Press1.xml`** (mượn tạm tên Unit `Press1` để dùng `press1_ng.onnx` có sẵn, không bị crash thiếu file).
- *Lưu ý:* `press1_ng.onnx` là model lỗi của `H8 Press1`, **không phải** của `TH8`. Tuy vậy, lớp kiểm chứng kép trong `inspection.py` vẫn chỉ báo lỗi AI khi lưới Master tại đúng ô đó thực sự bị thiếu màu — đủ tốt để test luồng chạy, chỉ cần **ghi rõ khi báo cáo**.

### Cách B — **Sửa nhỏ 3 chỗ trong `rgb2/inspection.py`** *(nếu muốn đặt tên `[TH8]TH8.xml` và chạy chế độ chỉ dùng Master Grid khi chưa có `th8_ng.onnx`)*

*(Sao lưu file gốc `D:\Project\PythonPort\rgb2\inspection.py` trước khi sửa. Chế độ này chỉ dùng để khảo sát tạm, không thay bản kiểm định sản xuất.)*

1. **Sửa `InspectionResult.is_ok`** (để không bị đánh NG giả khi thiếu model AI):
   ```python
   @property
   def is_ok(self):
       return self.region is not None and self.ai_status in ('검사 완료', '모델 없음 (Master만 검사)') and not self.causes
   ```
2. **Sửa `Inspection.__init__`** (không báo lỗi cứng nếu chưa có `<unit>_ng.onnx`):
   ```python
   class Inspection:
       def __init__(self, profile, pool):
           self.profile = profile
           self.area = pool.get('best.onnx')
           unit = 'cspacer' if profile.unit.lower() == 'c-spacer' else profile.unit.lower()
           ng_name = unit + '_ng.onnx'
           self.ng = pool.get(ng_name) if (pool.directory / ng_name).is_file() else None
   ```
3. **Sửa `Inspection.evaluate`** (bỏ qua AI khi `self.ng is None`):
   ```python
       def evaluate(self, image, roi, excluded_reference=None):
           normalized = imaging.normalize(image, roi)
           current = imaging.extract(image, roi, normalized)
           detections = self.ng.detect_all(normalized, .10) if self.ng is not None else []
           result = evaluate_features(self.profile, current, roi, detections, excluded_reference)
           if self.ng is None:
               result.ai_status = '모델 없음 (Master만 검사)'
           return result
   ```

*(Cả 3 unit cũ `C-Spacer`, `Press1`, `Press2` có sẵn `*_ng.onnx` nên vẫn chạy **y hệt 100%** như cũ.)*

---

## Bước 3 — Chạy test (chọn 1 trong 3 kiểu bạn thích)

*(Nếu chọn **Cách B**, đổi `[TH8]Press1.xml` thành `[TH8]TH8.xml` ở các lệnh bên dưới.)*

### Kiểu 1 — Chạy bằng **CMD** (Command Prompt)
Nhấn `Win + R` → gõ `cmd` → **Enter**, rồi dán từng dòng:

```bat
cd /d D:\Project\PythonPort

.venv\Scripts\python.exe main.py --build-profile "D:\data_test\TH8\OK" "assets\MasterProfiles\[TH8]Press1.xml" --overwrite-profile

.venv\Scripts\python.exe main.py --validate-folder "D:\data_test\TH8\NG" "assets\MasterProfiles\[TH8]Press1.xml" "reports\th8_ng.csv"

.venv\Scripts\python.exe main.py --validate-folder "D:\data_test\TH8\OK" "assets\MasterProfiles\[TH8]Press1.xml" "reports\th8_ok.csv"
```

### Kiểu 2 — Chạy bằng **file Python** (tiện nhất nếu dùng VS Code)
Tạo file mới `D:\Project\PythonPort\quick_test_th8.py`, dán đoạn code sau rồi chọn interpreter **`.venv`** và bấm **Run / F5** (hoặc chạy `.venv\Scripts\python.exe quick_test_th8.py` trong CMD/PowerShell):

```python
from pathlib import Path
from rgb2 import imaging, profiles
from rgb2.cli import find_assets, validate_folder
from rgb2.detector import DetectorPool

# === CHỈ CẦN SỬA 4 DÒNG NÀY ===
OK_DIR = Path(r"D:\data_test\TH8\OK")
NG_DIR = Path(r"D:\data_test\TH8\NG")
PROFILE_NAME = "[TH8]Press1.xml"   # Đổi thành "[TH8]TH8.xml" nếu đã làm Cách B
REPORT_DIR = Path(r"D:\Project\PythonPort\reports")
# ==============================

def main():
    imaging.set_backend("auto")  # Windows tự dùng GDI+
    assets = find_assets()
    pool = DetectorPool(assets / "AIModel")
    profile_path = assets / "MasterProfiles" / PROFILE_NAME

    print("=== 1. Tạo Master XML từ thư mục OK ===")
    count = profiles.build_profile(
        [OK_DIR],
        profile_path,
        pool.get("best.onnx"),
        progress=lambda n, t, f: print(f"  {n}/{t}: {f}"),
        overwrite=True,
    )
    print(f"Đã tạo: {profile_path} ({count} ảnh)\n")

    print("=== 2. Chấm thư mục NG ===")
    validate_folder(NG_DIR, profile_path, pool, REPORT_DIR / "th8_ng.csv", loo=False)

    print("\n=== 3. Chấm thư mục OK ===")
    validate_folder(OK_DIR, profile_path, pool, REPORT_DIR / "th8_ok.csv", loo=False)

    print(f"\nXong! Mở xem báo cáo tại: {REPORT_DIR}")

if __name__ == "__main__":
    main()
```

### Kiểu 3 — Xem trực quan bằng **GUI** (`run_release.bat`)
*(Nên mở sau Kiểu 1 hoặc Kiểu 2 — khi đã có file XML chuẩn rồi!)*

1. Nhấp đúp **`D:\Project\PythonPort\run_release.bat`** *(hoặc `run_debug.bat` nếu cần xem log lỗi)*.
2. Bấm **`FILE OPEN`** → chọn cả `th8_ok.png` và `th8_ng.png`.
3. Chọn **Model Name = `TH8`**, **Unit = `Press1`** *(hoặc `TH8` nếu làm Cách B)*.
4. Bấm **`감압영역 검출·판정`** để xem:
   - **Ảnh gốc (giữa):** khung đen ROI có ôm đúng vệt cảm áp không?
   - **Ảnh chuẩn hóa `1200×800` (trái trên):** xoay thẳng và nền trắng ổn không? Có hộp đen khoanh vùng lỗi không?
   - **Khung kết quả (trái giữa):** OK (tiêu đề xanh dương) hay NG (dòng lý do màu đỏ).
   - *(Nếu máy báo NG và hỏi có muốn đo Density không → bấm **Yes**.)*

> **Nếu muốn tạo XML ngay trên GUI không cần chạy lệnh:** mở `run_release.bat` → bấm **`마스터 프로파일 생성`** → nhập Model `TH8`, Unit `Press1` (hoặc `TH8`), chọn folder `D:\data_test\TH8\OK` → bấm **`생성`**.

---

## Bước 4 — Cách đọc kết quả & những điều cần nhớ

Mở `D:\Project\PythonPort\reports\th8_ng.csv` và `th8_ok.csv` (hoặc `.json` cùng tên):

1. **Đừng chạy `--validate-folder-loo`** khi XML chỉ có 1 ảnh OK → sẽ báo lỗi `자기 자신을 제외한 정상 참조 표본이 없습니다`.
2. **`th8_ok.csv` chắc chắn ra `OK`** (vì đang so ảnh đó với chính nó) — phép test 1 OK + 1 NG này dùng để kiểm tra **3 thứ**:
   - `best.onnx` có cắt đúng vùng cảm áp trên `TH8` không (`region_confidence`, `status != NO_DETECTION`).
   - Ảnh chuẩn hóa & màu hồng (`pink_width`, `pink_height`) có ổn không.
   - Ảnh NG có bị bắt đúng **`NG`** không, và bắt bằng lý do nào trong cột `causes`.
3. **Dịch nhanh cột `causes` hay gặp:**
   - `감압영역 검출 실패` → `best.onnx` không bắt được vùng cảm áp (`NO_DETECTION`).
   - `국소 감압흔 누락` → thiếu mảng màu cục bộ (mất đầu phải ở `TH8` thường ra lỗi này).
   - `Coverage 부족` / `Coverage 과다` → vùng ROI quá nhỏ (`< 0.45` Press1/2, `< 0.65` C-Spacer) hoặc quá to (`> 2.20`).
   - `Master Matching 부족` / `Density Grid 불일치` / `Master 대비 결손` → lệch tổng thể lưới `40×40` so với mẫu OK.
   - `형상·가로세로비 불일치` / `감압색 유효 폭·높이 부족` → lệch tỉ lệ dài/rộng hoặc hụt chiều rộng/cao phần hồng.
   - `NG AI 및 국소 결손 일치` → cả YOLO NG lẫn Master Grid cùng xác nhận vùng lỗi.

---

## Xử lý nhanh lỗi hay gặp khi test 1 OK + 1 NG

| Lỗi / Hiện tượng | Nguyên nhân | Cách fix |
| --- | --- | --- |
| `검증할 이미지가 없습니다` / `정상 원본 사진이 없습니다` | Sai đường dẫn folder, folder rỗng, hoặc ảnh là **`.webp`** | Kiểm tra đường dẫn và đổi ảnh `.webp` sang `.png` trước. |
| `Master에는 저장된 clean/annotated가 아닌...` | Tên file ảnh OK chứa `_clean` hoặc `_annotated` | Đổi tên ảnh thành `th8_ok.png`. |
| `AI 모델이 없습니다: ...th8_ng.onnx` | Đặt tên Unit mới mà chưa sửa `inspection.py` | Dùng **Cách A** (`[TH8]Press1.xml`) hoặc sửa 3 chỗ theo **Cách B**. |
| Sửa Cách B xong nhưng ảnh OK vẫn báo **NG** (dù `causes` trống) | Quên sửa `InspectionResult.is_ok` | Kiểm tra lại bước 1 của Cách B: cho phép `'모델 없음 (Master만 검사)'` trong `is_ok`. |
| `감압영역 검출 실패` / `NO_DETECTION` | Ảnh bị cắt quá sát vệt hồng hoặc `best.onnx` chưa nhận ra mẫu mới | Dùng ảnh rộng hơn có viền giấy trắng; hoặc mở GUI, **tắt `Zoom Mode`** rồi kéo vẽ ROI thủ công để xem bước chuẩn hóa/Density trước. |
| Ảnh NG mất 1 mảng nhỏ vẫn bị chấm `OK` | Ảnh bị resize về `1200×800`, `coverage` vẫn trên `0.45`, cụm thiếu chưa đủ lớn | Gửi lại nguyên dòng của ảnh đó trong `reports\th8_ng.csv` để chỉnh ngưỡng `coverage` / `missing` / `pink_mask`. |
| `자기 자신을 제외한 정상 참조 표본이 없습니다` | Lỡ chạy `--validate-folder-loo` với XML chỉ có 1 ảnh | Chạy `--validate-folder` thường (hoặc `loo=False`). |
| Cửa sổ CMD báo không nhận `.venv\Scripts\python.exe` | Đang đứng sai thư mục | Gõ `cd /d D:\Project\PythonPort` trước khi chạy. |
