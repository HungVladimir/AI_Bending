# Hướng dẫn chi tiết từng bước test dự án RGB2 (PythonPort)

Tài liệu này là **checklist thực hành từng bước** để bạn làm theo ngay khi có folder ảnh data thật — từ lúc kiểm tra máy, cài môi trường, phân loại ảnh, chạy kiểm thử (CLI & GUI), đọc kết quả tiếng Hàn, đến bảng tra lỗi và cách xử lý.

> **Phạm vi tài liệu:** Chỉ dùng dự án **`PythonPort` (RGB2)** mà bên Hàn gửi (không dùng file test ngoài). Thực hiện trực tiếp trên **máy Windows có sẵn thư mục `PythonPort`** (chứa đủ `.py`, `assets/AIModel/*.onnx`, `assets/MasterProfiles/*.xml`).

---

## Mục lục nhanh

1. [Bước 0 — Kiểm tra những gì cần có trước khi bắt đầu](#bước-0--kiểm-tra-những-gì-cần-có-trước-khi-bắt-đầu)
2. [Bước 1 — Cài đặt môi trường & xác nhận chạy được](#bước-1--cài-đặt-môi-trường--xác-nhận-chạy-được)
3. [Bước 2 — Chuẩn bị & phân loại folder data ảnh test](#bước-2--chuẩn-bị--phân-loại-folder-data-ảnh-test)
4. [Bước 3 — Xác định đúng kịch bản test (H8 cũ / Model mới / Unit mới)](#bước-3--xác-định-đúng-kịch-bản-test)
5. [Bước 4 — Chạy test hàng loạt bằng lệnh (CLI) để xuất CSV/JSON](#bước-4--chạy-test-hàng-loạt-bằng-lệnh-cli-để-xuất-csvjson)
6. [Bước 5 — Mở giao diện (GUI) để soi kỹ các ảnh sai / ảnh nghi ngờ](#bước-5--mở-giao-diện-gui-để-soi-kỹ-các-ảnh-sai--ảnh-nghi-ngờ)
7. [Bước 6 — Cách đọc kết quả CSV/JSON & từ điển nguyên nhân tiếng Hàn](#bước-6--cách-đọc-kết-quả-csvjson--từ-điển-nguyên-nhân-tiếng-hàn)
8. [Bước 7 — Ghi nhận số liệu báo cáo sếp / anh Tuấn](#bước-7--ghi-nhận-số-liệu-báo-cáo-sếp--anh-tuấn)
9. [Bảng tra lỗi thường gặp & cách fix](#bảng-tra-lỗi-thường-gặp--cách-fix)
10. [Phụ lục — Lưu dữ liệu gán nhãn YOLO & xuất ảnh Density hàng loạt](#phụ-lục--lưu-dữ-liệu-gán-nhãn-yolo--xuất-ảnh-density-hàng-loạt)

---

## Bước 0 — Kiểm tra những gì cần có trước khi bắt đầu

Mở File Explorer vào thư mục `PythonPort` và kiểm tra đủ các mục sau:

- [ ] `main.py`, `setup_windows.bat`, `run_release.bat`, `run_debug.bat`
- [ ] `requirements-tested-win312.txt` (và thư mục `wheels\` nếu máy không có internet)
- [ ] `rgb2\` (có đủ `__init__.py`, `cli.py`, `density.py`, `detector.py`, `gdi.py`, `geometry.py`, `gui.py`, `imaging.py`, `inspection.py`, `profiles.py`, `report.py`, `storage.py`, `widgets.py`)
- [ ] `assets\AIModel\` có **4 file `.onnx`**:
  - `best.onnx` (model phát hiện **vùng cảm áp** trên ảnh gốc)
  - `cspacer_ng.onnx`
  - `press1_ng.onnx`
  - `press2_ng.onnx`
- [ ] `assets\MasterProfiles\` có các file XML dạng `[Model]Unit.xml`:
  - `[H8]C-Spacer.xml`, `[H8]Press1.xml`, `[H8]Press2.xml`
  - *(Các file `*_NG.xml` chỉ là phụ trợ, chương trình tự bỏ qua khỏi danh sách chọn)*
- [ ] **Python 3.12 (64-bit)** đã cài trên Windows (kiểm tra bằng PowerShell: `py -3.12 --version`)
- [ ] Folder `samples\H8\` *(tùy chọn, dùng để tự kiểm tra đối chiếu 157 ảnh mẫu cũ)*

> **Nếu thiếu `assets\` trong `PythonPort`:** bạn vẫn chạy được bằng cách thêm tham số `--assets "D:\duong_dan\toi\bin\Release"` (bên trong đường dẫn đó phải có sẵn 2 thư mục `AIModel` và `MasterProfiles`).

---

## Bước 1 — Cài đặt môi trường & xác nhận chạy được

### 1.1. Mở cửa sổ lệnh đúng thư mục
1. Mở File Explorer vào thư mục `PythonPort`.
2. Bấm vào thanh địa chỉ ở trên cùng, gõ `powershell` rồi nhấn **Enter**.

### 1.2. Cài thư viện (chỉ làm 1 lần đầu)
- **Cách dễ nhất:** nhấp đúp file `setup_windows.bat` (nếu có thư mục `wheels\`, nó sẽ tự cài offline không cần mạng).
- **Cách thủ công bằng PowerShell:**
  ```powershell
  py -3.12 -m venv .venv

  # Nếu CÓ mạng:
  .\.venv\Scripts\python.exe -m pip install -r requirements-tested-win312.txt

  # Nếu KHÔNG có mạng (có thư mục wheels\):
  .\.venv\Scripts\python.exe -m pip install --no-index --find-links wheels -r requirements-tested-win312.txt
  ```

Các phiên bản đã được kiểm chứng trên Windows 64-bit Python 3.12:
`numpy==2.3.5`, `Pillow==13.0.0`, `onnxruntime==1.32.0`, `flatbuffers==26.12.11`, `packaging==26.4`, `protobuf==7.37.1`.

### 1.3. Test nhanh xem môi trường có lỗi không (khuyên làm trước khi động vào data mới)
```powershell
# 1. Chạy unit test (chế độ debug và chế độ thường)
.\.venv\Scripts\python.exe -X dev -m unittest discover -s tests -v
.\.venv\Scripts\python.exe -O -m unittest discover -s tests -v

# 2. (Nếu có sẵn thư mục samples\H8) Chạy đối chiếu lại 157 ảnh cũ với C#
.\.venv\Scripts\python.exe validation\compare_end_to_end.py --python-only
```
Kỳ vọng: unit test pass hết, đối chiếu 157 ảnh `H8` trên Windows (backend mặc định `gdi`) khớp **157/157** kết quả với C#.

### 1.4. Kiểm tra nhanh metadata 4 file `.onnx` (tùy chọn nhưng nên lưu lại)
Chạy để biết chắc input/output shape và tránh nhầm model:
```powershell
.\.venv\Scripts\python.exe -c "import onnxruntime as ort; [print(n, [(i.name,i.shape) for i in s.get_inputs()], [(o.name,o.shape) for o in s.get_outputs()], s.get_modelmeta().custom_metadata_map) for n in ['best.onnx','cspacer_ng.onnx','press1_ng.onnx','press2_ng.onnx'] for s in [ort.InferenceSession('assets/AIModel/'+n, providers=['CPUExecutionProvider'])]]"
```

---

## Bước 2 — Chuẩn bị & phân loại folder data ảnh test

**Trước khi chạy**, tạo một thư mục riêng ngoài `PythonPort` (ví dụ `D:\data_test\`), tuyệt đối **không trộn lẫn** các loại ảnh:

```text
D:\data_test\
├── OK_master\    ← Ảnh OK gốc sạch dùng để TẠO file chuẩn XML (nếu test model mới)
├── OK_test\      ← Ảnh OK gốc sạch ĐỘC LẬP để chấm thử (không trùng với OK_master!)
└── NG_test\      ← Ảnh NG gốc sạch để chấm thử
```

### Checklist vệ sinh ảnh đầu vào (rất quan trọng!)
- [ ] **Đúng định dạng file:** chỉ chấp nhận `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`. **Không đọc được `.webp`!** (Nếu có `.webp`, phải đổi sang `.png` trước.)
- [ ] **Ảnh gốc sạch:** không vẽ khung đỏ, không vẽ hệ trục `O-X-Y`, không watermark đè lên vệt hồng.
- [ ] **Không dùng ảnh đã cắt/xuất:** nếu tên file chứa `_clean` hoặc `_annotated`, lệnh tạo Master XML sẽ **chặn không cho chạy**.
- [ ] **Tách độc lập theo mẫu/lần ép:** không copy cùng 1 tờ giấy cảm áp vào cả `OK_master` lẫn `OK_test` (nếu trùng, điểm OK sẽ ảo — như chính bên Hàn cũng đã cảnh báo với 157 ảnh cũ).
- [ ] **Ghi chú rõ:** mỗi ảnh chụp từ model nào, unit nào, loại phim nào (`LW`/`2LW`/`3LW`/`4LW`), chụp điện thoại hay camera cố định.

*(Nếu ảnh `.webp` cần đổi nhanh sang `.png` bằng chính môi trường `.venv`:)*
```powershell
.\.venv\Scripts\python.exe -c "from pathlib import Path; from PIL import Image; [Image.open(p).convert('RGB').save(p.with_suffix('.png')) for p in Path(r'D:\data_test').rglob('*.webp')]"
```

---

## Bước 3 — Xác định đúng kịch bản test

Nhìn vào tên Model và Unit của folder data bạn xin được ngày mai rồi chọn **1 trong 3 kịch bản** sau:

### Kịch bản A — Data là model **`H8`** (`C-Spacer`, `Press1`, hoặc `Press2`)
- **Không cần tạo XML mới.**
- Dùng thẳng file có sẵn:
  - `assets\MasterProfiles\[H8]C-Spacer.xml`
  - `assets\MasterProfiles\[H8]Press1.xml`
  - `assets\MasterProfiles\[H8]Press2.xml`
- Chuyển thẳng sang **Bước 4**.

### Kịch bản B — Data là **model mới**, nhưng **dùng lại tên Unit** (`C-Spacer`, `Press1`, hoặc `Press2`)
> Ví dụ: model `TH8` hoặc `MODELX`, đặt tên XML là `[MODELX]Press1.xml`.
> **Lưu ý quan trọng:** XML thì tách riêng theo `[MODELX]Press1.xml`, nhưng file AI lỗi NG trong code hiện vẫn nạp theo **tên Unit** (`press1_ng.onnx` / `press2_ng.onnx` / `cspacer_ng.onnx`) — hãy xác nhận với bên họ xem `press1_ng.onnx` có hợp với hình thái lỗi của mẫu mới không!

Tạo file Master XML mới từ thư mục `OK_master`:
```powershell
.\.venv\Scripts\python.exe main.py --build-profile "D:\data_test\OK_master" "assets\MasterProfiles\[MODELX]Press1.xml"
```
- Nếu có nhiều thư mục OK muốn gộp chung:
  ```powershell
  .\.venv\Scripts\python.exe main.py --build-profile-many "assets\MasterProfiles\[MODELX]Press1.xml" "D:\data_test\OK_lot1" "D:\data_test\OK_lot2"
  ```
- Nếu file XML đó đã tồn tại và bạn muốn ghi đè (chương trình tự backup `.bak` trước khi thay thế): thêm `--overwrite-profile` vào cuối lệnh.
- **Lưu ý:** chỉ cần **1 ảnh** trong `OK_master` bị lỗi không phát hiện được ROI, lệnh sẽ hủy toàn bộ và **không tạo XML dở dang** → xem ảnh bị báo lỗi, bỏ ảnh hỏng/mờ rồi chạy lại.

### Kịch bản C — Data là **tên Unit hoàn toàn mới** (ví dụ `TH8`, `UnitA`...)
> **Cảnh báo:** Trong code `rgb2/inspection.py` hiện tại, hàm `Inspection.__init__` **bắt buộc** tìm file `assets\AIModel\<ten_unit_chu_thuong>_ng.onnx` (ví dụ `th8_ng.onnx`).
> Nếu không có file `.onnx` này, chương trình **dừng ngay với lỗi `FileNotFoundError`** (không tự bỏ qua để chấm bằng Master Grid).

Cần làm:
1. **Hỏi bên họ** xem mẫu này tương ứng với `Press1`, `Press2`, `C-Spacer` hay có file `<unit>_ng.onnx` riêng.
2. Nếu họ cấp thêm `<unit>_ng.onnx`: chép vào `assets\AIModel\` rồi làm theo **Kịch bản B** (đặt tên XML `[Model]<Unit>.xml`).
3. Nếu họ **chưa có** `<unit>_ng.onnx`: **không được tự lấy `press1_ng.onnx` đổi tên** để báo cáo kết quả sản xuất thật (dễ gây sai lệch). Chỉ nên ghi nhận vướng mắc này để xin họ cấp model NG hoặc thống nhất hướng sửa code tách chế độ *Master-only* khi khảo sát.

---

## Bước 4 — Chạy test hàng loạt bằng lệnh (CLI) để xuất CSV/JSON

Mỗi lần chỉ chạy **1 lệnh** (không gộp nhiều cờ như `--build-profile` và `--validate-folder` chung 1 dòng).

### 4.1. Chấm thư mục ảnh OK test độc lập
```powershell
.\.venv\Scripts\python.exe main.py --validate-folder "D:\data_test\OK_test" "assets\MasterProfiles\[H8]Press1.xml" "reports\ok_test.csv"
```

### 4.2. Chấm thư mục ảnh NG test
```powershell
.\.venv\Scripts\python.exe main.py --validate-folder "D:\data_test\NG_test" "assets\MasterProfiles\[H8]Press1.xml" "reports\ng_test.csv"
```

### 4.3. Chỉ khi KHÔNG có `OK_test` tách riêng (dùng LOO — Leave-One-Out)
Nếu bạn dùng chung 1 thư mục `OK_master` để vừa tạo XML vừa tự test (chỉ mang tính kiểm tra sơ bộ, phải ghi rõ khi báo cáo):
```powershell
.\.venv\Scripts\python.exe main.py --validate-folder-loo "D:\data_test\OK_master" "assets\MasterProfiles\[H8]Press1.xml" "reports\ok_loo.csv"
```
*(Chương trình sẽ tự loại chính ảnh đang test ra khỏi danh sách mẫu tham chiếu. Điều kiện: XML phải có **ít nhất 2 ảnh mẫu**.)*

### 4.4. Kết quả xuất ra ở đâu?
Sau khi chạy xong, kiểm tra trong `PythonPort\reports\`:
- `ok_test.csv` và `ok_test.json`
- `ng_test.csv` và `ng_test.json`

Dòng cuối terminal sẽ in tóm tắt kiểu:
`Validation: 50 images; OK 48; errors 0; reports\ok_test.csv`

*(Chú ý: **exit code = 1** nếu có bất kỳ ảnh nào bị `ERROR`, không được tính `ERROR` là bắt được `NG`!)*

---

## Bước 5 — Mở giao diện (GUI) để soi kỹ các ảnh sai / ảnh nghi ngờ

Mở file **`run_release.bat`** (nếu bị crash/cần xem log chi tiết thì mở **`run_debug.bat`** — chạy chế độ `-X dev --debug`).

### Thứ tự thao tác trong GUI (kèm dịch nút tiếng Hàn)

1. Bấm **`FILE OPEN`** → chọn 1 hoặc nhiều ảnh (ưu tiên các ảnh bị chấm sai, `NO_DETECTION`, hoặc điểm sát ngưỡng). Danh sách file sẽ hiện bên phải.
2. Chọn **`Model Name`** và **`Unit`** ở trên (danh sách tự đọc từ `assets\MasterProfiles\[Model]Unit.xml`).
3. Chọn đúng loại phim cảm áp: **`LW` / `2LW` / `3LW` / `4LW`** *(đổi loại phim chỉ đổi bảng màu Density G, không chạy lại AI)*.
4. *(Tùy chọn, chỉ ảnh hưởng phần đo hiển thị Density — **không đổi kết quả tự chấm OK/NG**)*:
   - Bấm **`AUTO_Cal`** để tự tìm vùng giấy trắng kéo về RGB `245`, hoặc bấm **`START`** rồi kéo chuột chọn vùng giấy trắng không có vệt hồng/chữ trên ảnh gốc bên phải.
   - Bấm **`RESET`** để bỏ hiệu chỉnh thủ công.
5. Bấm **`감압영역 검출·판정`** *(Phát hiện vùng cảm áp & chấm OK/NG)*.
   - Nếu máy chấm **NG**, nó sẽ hỏi có muốn tiếp tục đo hiển thị Density không → bấm **Yes** để xem đủ ảnh chuẩn hóa & Density.
6. **Soi 3 vị trí trên màn hình:**
   - **Ảnh gốc bên phải:** khung ROI có ôm trọn vệt cảm áp không? Có bị cắt thiếu đầu/chân hay bắt nhầm chữ/mộc đỏ không?
   - **Ảnh chuẩn hóa bên trái (`1200×800`):** ảnh có bị xoay nghiêng sai hướng không? Nền giấy có sạch trắng xám (gần `245`) không hay bị ám tối/ám đỏ? **Hộp đen** là vùng lỗi do Master Grid và/hoặc NG AI hợp nhất.
   - **Khung kết quả:**
     - Tiêu đề **OK** màu xanh dương, hoặc **NG** kèm từng dòng lý do màu đỏ.
     - Nhớ: `NG AI 신뢰도` *(AI confidence)* chỉ là độ tin cậy của box đề xuất, **không phải xác suất NG/OK**.
7. **Mẹo thao tác chuột trên GUI:**
   - Bật **`Zoom Mode`**: cuộn chuột để phóng to/thu nhỏ, kéo để di chuyển.
   - **Tắt `Zoom Mode`**: mới kéo chuột vẽ **ROI thủ công** (hoặc vùng Calibration) trên ảnh gốc bên phải được. *(Lưu ý: đo thủ công sẽ không gắn nhãn kết quả AI tự động.)*
   - Bấm **`Fit Image`** để đưa cả 3 khung ảnh về vừa màn hình.
   - Xem lưới **Density View**: chọn mức chia (`1 / 400 / 900 / 1600 / 10000 / 22500`). Bấm vào 1 ô trên Density để tô vàng ô tương ứng trên ảnh chuẩn hóa.
   - **`Result (1600 Only)`**: chỉ bấm được khi đang ở chế độ `1600 Square` — xuất bảng 4×4 (bấm Copy hoặc lưu PNG). **`Capture`** lưu ảnh Density ra PNG.

---

## Bước 6 — Cách đọc kết quả CSV/JSON & từ điển nguyên nhân tiếng Hàn

Mở `reports\*.csv` bằng Excel (file lưu dạng `UTF-8-sig` nên không lỗi font tiếng Hàn).

### 6.1. Ý nghĩa các cột quan trọng

| Cột | Ý nghĩa |
| --- | --- |
| `status` | `OK`, `NG`, `NO_DETECTION` (không tìm thấy ROI), hoặc `ERROR` (lỗi đọc file/chạy model). |
| `region_confidence` | Độ tin cậy của `best.onnx` khi tìm vùng cảm áp (ngưỡng mặc định `>= 0.15`). |
| `coverage` | Tỉ lệ diện tích ROI so với median mẫu OK (`C-Spacer`: `0.65–2.20`, `Press1`/`Press2`: `0.45–2.20`). |
| `matching_rate` | Điểm khớp tổng: `60%` Grid + `20%` tỉ lệ dài/rộng + `10%` chiều rộng hồng + `10%` chiều cao hồng. |
| `grid_similarity` | Độ giống nhau của lưới `40×40` sau khi cho phép dịch `±1` ô (không co giãn). |
| `master_defect_score` | Điểm thiếu hụt màu trung bình trên các ô kỳ vọng đậm (`>= 0.65`). |
| `local_defect_ratio` | Tỉ lệ kích thước **cụm ô bị mất lớn nhất** so với tổng số ô kỳ vọng. |
| `pink_width`, `pink_height` | Chiều rộng/chiều cao hiệu dụng của phần màu hồng trong khung chuẩn hóa `1200×800`. |
| `ai_confidence` | Độ tin cậy cao nhất của `*_ng.onnx` (chỉ có ý nghĩa khi `ai_status = 검사 완료`). |
| `causes` | Danh sách nguyên nhân gây NG (trống nếu OK). |
| `region` / `defect_regions` | Tọa độ ROI trên ảnh gốc / tọa độ vùng lỗi trên ảnh chuẩn hóa `1200×800`. |
| `error` | Chi tiết lỗi kỹ thuật nếu `status = ERROR`. |

### 6.2. Từ điển dịch cột `causes` (tiếng Hàn → tiếng Việt)

| Nguyên nhân (`causes`) | Ý nghĩa thực tế |
| --- | --- |
| `감압영역 검출 실패` | Không phát hiện được vùng cảm áp (`best.onnx` không ra box `>= 0.15`). |
| `국소 감압흔 누락` | Thiếu/mất mực cục bộ (cụm ô liên thông tụt `>= 0.50` so với kỳ vọng `>= 0.65`, đủ lớn `>= max(8, 3.5% tổng ô)`). |
| `Coverage 부족 (검출 영역 크기 확인)` | Vùng ROI quá nhỏ (mẫu bị cụt, cắt thiếu, hoặc chụp quá xa). |
| `Coverage 과다 (촬영 범위 확인)` | Vùng ROI quá to (chụp quá gần hoặc box bắt nhầm vùng thừa). |
| `Master Matching 부족` | Điểm khớp tổng `matching_rate` dưới ngưỡng (`C-Spacer < 0.800`, `Press1 < 0.740`, `Press2 < 0.775`). |
| `Density Grid 불일치` | Lưới `40×40` khác mẫu chuẩn quá nhiều (`C-Spacer < 0.75`, `Press1 < 0.54`, `Press2 < 0.59`). |
| `Master 대비 결손` | Điểm thiếu hụt màu vượt trần (`C-Spacer > 0.18`, `Press1 > 0.45`, `Press2 > 0.70`). |
| `형상·가로세로비 불일치` | Tỉ lệ dài/rộng ROI nằm ngoài `±15%` so với khoảng của mẫu OK. |
| `감압색 유효 폭·높이 부족` | Bề rộng/cao vùng màu hồng bị hụt (`< min_OK - 0.10`, sàn rộng `0.35`, cao `0.25`). |
| `NG AI 및 국소 결손 일치` | Cả `*_ng.onnx` (`>= 0.25`) **lẫn** lưới Master đều xác nhận thiếu màu tại cùng 1 vùng (`>= 4` ô kỳ vọng, `>= 3` ô tụt `>= 0.35`, trung bình tụt `>= 0.25`). |

### 6.3. Bảng ngưỡng cứng đang áp dụng trong `rgb2/inspection.py`

| Unit | `min_matching` | `min_grid` | `max_defect` | `min_coverage` | `max_coverage` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `C-Spacer` | `0.800` | `0.750` | `0.180` | `0.65` | `2.20` |
| `Press1` | `0.740` | `0.540` | `0.450` | `0.45` | `2.20` |
| `Press2` | `0.775` | `0.590` | `0.700` | `0.45` | `2.20` |

> **Mẹo kiểm chứng nhanh:** Đừng hoảng nếu thấy ảnh `OK` mà `ai_confidence` tới `0.50–0.62`! Chương trình cố tình **không đánh NG chỉ vì AI cao** — chỉ khi lưới Master tại đúng ô đó cũng bị tụt màu thì mới thêm lỗi `NG AI 및 국소 결손 일치`.

---

## Bước 7 — Ghi nhận số liệu báo cáo sếp / anh Tuấn

Sau khi chạy xong `ok_test.csv` và `ng_test.csv`, lập bảng thống kê nhỏ (tuyệt đối **không gộp** `NO_DETECTION`/`ERROR` vào OK hay NG):

| Chỉ số | Số lượng | Ghi chú |
| --- | ---: | --- |
| Tổng ảnh OK test (độc lập) | … | Ghi rõ có trùng `OK_master` không |
| OK chấm đúng `OK` | … | |
| OK báo nhầm `NG` *(False Positive)* | … | Ghi rõ `causes` hay gặp nhất |
| Tổng ảnh NG test | … | |
| NG bắt đúng `NG` | … | |
| **NG lọt thành `OK` *(False Negative)*** | … | **Quan trọng nhất — liệt kê tên file & soi GUI!** |
| `NO_DETECTION` (không bắt được ROI) | … | Lỗi ở `best.onnx` hay do góc chụp/ánh sáng |
| `ERROR` (lỗi kỹ thuật) | … | Chép nguyên văn cột `error` |

**Lưu thêm ảnh chụp màn hình GUI** cho 2–3 ca tiêu biểu: 1 ảnh OK chuẩn, 1 ảnh NG bắt đúng (có hộp đen), và 1 ảnh sai/lọt (nếu có) — rất dễ giải thích khi họp.

---

## Bảng tra lỗi thường gặp & cách fix

| Triệu chứng / Thông báo lỗi | Nguyên nhân | Cách fix |
| --- | --- | --- |
| `Python 3.12 x64 is required` | Chưa cài Python 3.12 64-bit hoặc cài bản 32-bit / bản khác | Cài đúng Python 3.12 x64 từ python.org (có tích Tkinter), rồi chạy lại `setup_windows.bat`. |
| `pip install` lỗi không kết nối mạng | Máy công ty chặn internet | Chạy lệnh offline: `.\.venv\Scripts\python.exe -m pip install --no-index --find-links wheels -r requirements-tested-win312.txt`. |
| `Create environment first` khi chạy `run_release.bat` | Chưa tạo `.venv` | Chạy `setup_windows.bat` trước. |
| `assets/AIModel/best.onnx가 없습니다` hoặc `Assets 경로가 없습니다` | Không tìm thấy thư mục `assets\AIModel\best.onnx` | Kiểm tra tên thư mục `assets\AIModel\`, hoặc thêm `--assets "D:\duong_dan_dung"` vào lệnh. |
| `AI 모델이 없습니다: ..._ng.onnx` | Thiếu file `cspacer_ng.onnx`, `press1_ng.onnx`, `press2_ng.onnx`, hoặc **đặt tên Unit mới** | Kiểm tra lại tên Unit trong XML `[Model]Unit.xml`. Nếu là Unit mới, cần xin file `<unit>_ng.onnx` từ bên Hàn. |
| `지원하지 않는 YOLO ONNX 출력 형식` | File `.onnx` không đúng format raw `[1,C,N]` hoặc end-to-end `[1,N,6]` | Kiểm tra lại bằng đoạn code kiểm tra metadata ở Bước 1.4; hỏi lại bên xuất model (cần YOLOv8/v11 detection chuẩn). |
| `검증할 이미지가 없습니다` / `이미지가 없습니다` | Folder rỗng **hoặc ảnh là `.webp` / `.tif`** | `imaging.py` chỉ đọc `.jpg/.jpeg/.png/.bmp/.gif`. Đổi ảnh sang `.png` rồi chạy lại. |
| `파일명은 [모델명]유닛명.xml 형식이어야 합니다` | Tên file XML sai cú pháp hoặc kết thúc bằng `_NG` | Đặt đúng dạng `[TenModel]Press1.xml` (có ngoặc vuông `[...]`, không có ký tự đặc biệt `<>:"/\|?*`, không đuôi `_NG`). |
| `Master에는 저장된 clean/annotated가 아닌 정상 원본 사진을 사용하세요` | Trong thư mục `OK_master` có file tên chứa `_clean` hoặc `_annotated` | Bỏ các ảnh đã crop/xuất ra khỏi thư mục `OK_master`, chỉ để ảnh chụp gốc. |
| `FileExistsError` khi chạy `--build-profile` | File XML đích đã tồn tại | Thêm cờ `--overwrite-profile` (code tự backup `.bak`) hoặc đổi tên file XML mới. |
| `Master 프로파일을 새 형식으로 다시 생성해야 합니다` | File XML cũ, `featureVersion` khác `aligned-magenta-v1` | Chạy `--build-profile` tạo lại XML mới từ ảnh OK gốc. |
| `자기 자신을 제외한 정상 참조 표본이 없습니다` | Chạy `--validate-folder-loo` nhưng XML chỉ có đúng 1 mẫu | Dùng ít nhất 2 ảnh OK trở lên trong `OK_master` khi tạo XML. |
| `명령은 한 번에 하나씩 실행하세요` | Truyền 2 lệnh CLI chung 1 dòng | Tách riêng mỗi lần 1 lệnh (`--build-profile` riêng, `--validate-folder` riêng). |
| `출력 폴더는 입력 폴더 밖에 지정하세요` | Thư mục output của `--export-density-folder` nằm bên trong thư mục input | Đổi đường dẫn output ra chỗ khác (vd `D:\DensityOutput\`). |
| `감압영역 검출 실패` / `NO_DETECTION` nhiều | `best.onnx` không nhận ra vệt áp (chụp xa/nghiêng, ánh sáng tối, nền nhiễu, hoặc mẫu khác hẳn `H8`) | Mở ảnh trên GUI (`run_debug.bat`) xem ảnh gốc có rõ vệt hồng không. Nếu mẫu khác `H8` mà `best.onnx` bắt hụt → cần gom thêm ảnh `Area` để train lại `best.onnx`. |
| Ảnh `OK` đẹp nhưng vẫn bị đánh `NG` do `국소 감압흔 누락` hoặc `Density Grid 불일치` | Ánh sáng/camera làm màu vệt hồng hơi khác nên `pink_mask` bắt sót, hoặc ROI hơi lệch | Kiểm tra `Coverage`, `pink_width`, `pink_height` và soi ảnh chuẩn hóa bên trái. Có thể chụp lại đều sáng hơn, kiểm tra lại `OK_master` đã đại diện đủ góc/độ sáng chưa, hoặc trao đổi về điều kiện `pink_mask` trong `rgb2/imaging.py`. |
| Chỉnh `AUTO_Cal` / `START` / `Offset` rồi mà chấm tự động OK/NG không đổi | **Thiết kế mặc định của phần mềm** | Calibration thủ công **chỉ áp dụng cho hiển thị Density (G-value)**. Tự chấm OK/NG luôn tự lấy nền giấy ở viền ROI kéo về `245`. |
| Kết quả khác nhau giữa máy Windows và Linux/máy khác | Khác backend ảnh (`gdi` vs `pillow`) | Trên Windows giữ mặc định (`--image-backend auto` → `gdi`). Ghi chú rõ nếu phải chạy `--image-backend pillow` (từng lệch 3/157 ảnh cũ). |
| `실제 종이의 흰색 영역을 찾지 못했습니다` khi bấm `AUTO_Cal` | Ảnh nền quá tối, sát mép, hoặc lẫn nhiều chữ/mộc | Bấm **`START`** rồi tự kéo chuột chọn 1 khoảng giấy trắng trơn (không có mực, không dính viền đen). |
| `지원하지 않는 셀 분할 수입니다` / `감압 임계값은 0~100입니다` | Truyền sai tham số `--side` hoặc `--threshold` | `--side` chỉ nhận `1, 20, 30, 40, 100, 150`; `--threshold` từ `0` đến `100`. |
| `이미지 클립보드는 Windows에서 지원합니다` / `클립보드를 사용할 수 없습니다` | Lỗi Copy ảnh ở cửa sổ `Result (1600 Only)` | Bấm lưu ra **PNG** thay cho Copy. |
| Không thấy `Result (1600 Only)` hoạt động | Chưa chuyển mức chia lưới về `1600` | Chọn chế độ `1600 Square` trước khi bấm `Result`. |
| Đang kéo vẽ ROI trên ảnh gốc mà ảnh lại bị di chuyển | Đang bật `Zoom Mode` | Tắt checkbox **`Zoom Mode`** rồi mới kéo vẽ ROI / Calibration. |
| App mở lên bị tắt ngay không kịp đọc lỗi | Lỗi runtime bị ẩn | Chạy **`run_debug.bat`** hoặc chạy `.\.venv\Scripts\python.exe -X dev main.py --debug` trong PowerShell để đọc nguyên traceback. |

---

## Phụ lục — Lưu dữ liệu gán nhãn YOLO & xuất ảnh Density hàng loạt

Chỉ dùng khi bạn muốn **thu thập dataset để train lại model** hoặc **xuất ảnh màu Density**:

### A. Xuất ảnh Density hàng loạt bằng CLI
```powershell
.\.venv\Scripts\python.exe main.py --export-density-folder "D:\data_test\NG_test" "D:\DensityOutput" --film 4LW --side 40 --threshold 80
```
*(Thư mục output `D:\DensityOutput` bắt buộc nằm **ngoài** thư mục input. Dùng `--export-annotated-density-folder` nếu muốn xuất thêm ảnh gốc có vẽ khung đen vùng ROI `*_area.png`.)*

### B. Lưu nhãn YOLO trong GUI
Trước tiên bấm **`저장경로 지정`** để chọn thư mục gốc lưu dữ liệu:
- **Lưu `OK`:** bấm **`OK 저장`** → tạo PNG chuẩn hóa sạch + file `.txt` rỗng + JSON.
- **Lưu `NG`:** bấm **`1. NG 영역 표시`** → kéo khoanh 1 vùng lỗi trên **ảnh chuẩn hóa bên trái** → bấm **`2. NG 저장`**.
  - *Khi train lại YOLO:* **chỉ dùng `_NG_clean.png` + `.txt`**, tuyệt đối **không đưa `_NG_annotated.png`** (ảnh đã vẽ khung đỏ) vào tập train!
- **Lưu `Area` (để train lại `best.onnx`):** bấm **`검출영역 저장 (Export Training)`** → tạo thư mục session gồm ảnh gốc + label `decompression_region.txt` + `1600` crop ô.
  - *Nhớ:* lưu dữ liệu không tự train lại `.onnx` — việc train phải chạy riêng bằng pipeline YOLO bên ngoài.
