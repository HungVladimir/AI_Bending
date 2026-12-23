# Hướng dẫn chạy thử TH8 bằng PythonPort trên Windows

**Mục tiêu buổi thử đầu tiên** là mở được RGB2, chạy một ảnh OK và một ảnh NG của TH8, rồi xem app khoanh vùng và giải thích kết quả thế nào. **TH8 là số 8 trên bảng ảnh đã đánh số 1–25**, có dấu hiệu NG là gần như mất mảng hồng ở đầu phải vệt ngang. `H8` trong RGB2 là tên model do bên gửi đặt. Hỏi họ thông tin chọn model và công đoạn trước khi chạy.

## 1. Nhận đủ ảnh và file chạy

1. Xin **folder `PythonPort` nguyên bản**. Nếu nhận ZIP, chuột phải → **Extract All / Giải nén tất cả**. Mở thư mục con có `main.py`.
2. Xin **ít nhất một ảnh OK và một ảnh NG của TH8**, với nhãn do bên họ xác nhận. Nếu có nhiều ảnh, xin thêm mẫu từ các lần ép khác nhau, gồm cả mẫu NG hụt nhẹ ở đầu phải. Xin ảnh JPG/PNG từ nguồn, đủ vùng giấy và hai đầu vệt. Nếu ảnh gốc nhỏ, dùng chính file nhỏ đó trước khi phóng trong Paint hoặc vẽ khung.
3. Hỏi bên gửi **“Với ảnh TH8 này, trong RGB2 chọn `Model Name` nào, `Unit` nào, và dùng file Master XML nào? Giấy cảm áp là loại LW nào nếu cần xem Density?”** Nếu họ có sẵn một cặp ảnh mà app đã chạy được, xin kèm để kiểm tra cài đặt.
4. Nếu chỉ có folder data, bạn có thể xếp ảnh theo nhãn trước. Để chạy vẫn cần code, model ONNX và Master XML phù hợp. Bản code dán trong chat chỉ có tên các file ONNX.

Cấu trúc cần thấy sau khi giải nén. Tên `[H8]Press1.xml` chỉ là ví dụ từ gói họ gửi.

```text
PythonPort/
├── main.py
├── rgb2/
├── setup_windows.bat
├── run_release.bat
├── run_debug.bat
├── requirements-tested-win312.txt
├── requirements.txt
└── assets/
    ├── AIModel/
    │   ├── best.onnx
    │   ├── cspacer_ng.onnx
    │   ├── press1_ng.onnx
    │   └── press2_ng.onnx
    └── MasterProfiles/
        └── [H8]Press1.xml
```

Mỗi lượt kiểm tra dùng `best.onnx` để tìm vùng vệt, **một ONNX phát hiện lỗi theo `Unit`** và **một Master XML** chứa đặc trưng mẫu OK. `C-Spacer` dùng `cspacer_ng.onnx`, `Press1` dùng `press1_ng.onnx`, `Press2` dùng `press2_ng.onnx`. Nếu thiếu Master cho đúng model/công đoạn, xin đúng file từ bên gửi trước khi đánh giá TH8.

Xếp bản sao ảnh test vào hai thư mục. Tên file dưới đây là ví dụ. Khi chạy batch, RGB2 quét cả thư mục con nên hãy để riêng ảnh minh họa và bản có đánh dấu.

```text
D:\Data\TH8\
├── OK\
│   ├── th8_ok_001.jpg
│   └── th8_ok_002.jpg
└── NG\
    ├── th8_ng_001.jpg
    └── th8_ng_002.jpg
```

## 2. Cài môi trường trong thư mục PythonPort

1. Trong File Explorer, vào đúng thư mục có `main.py`. Bấm thanh địa chỉ, gõ `powershell` rồi Enter để mở PowerShell tại đó.
2. Chạy các lệnh dưới đây. `Test-Path` phải trả `True`, lệnh cuối phải in `Python 3.12.x 64-bit`. Nếu chưa có, cài **Python 3.12 cho Windows x64**, giữ thành phần launcher và Tcl/Tk, rồi mở PowerShell mới. [Hướng dẫn cài Python trên Windows](https://docs.python.org/3.12/using/windows.html)

```powershell
Get-Location
Test-Path -LiteralPath '.\main.py'
py -3.12 -c "import platform, struct; print('Python', platform.python_version(), str(struct.calcsize('P') * 8) + '-bit')"
```

3. Chạy bộ cài của project. Chờ dòng `Ready. Use run_release.bat or run_debug.bat.` rồi bấm phím để đóng phần cài.

```powershell
.\setup_windows.bat
```

4. Kiểm tra môi trường dự án và mở app. `--help` phải hiện các lệnh như `--validate-folder`. Cửa sổ app có tên gần giống `RGB2 Python — 감압지 측정·판정 (검토용)`.

```powershell
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe .\main.py --help
.\run_release.bat
```

Các lệnh dùng trực tiếp Python trong `.venv`, nên có thể chạy ngay trong PowerShell. Project cấu hình ONNX Runtime chạy bằng CPU.

### Nếu `setup_windows.bat` bị thiếu hoặc dừng giữa chừng

Ở đúng thư mục `PythonPort`, tạo `.venv` nếu chưa có. Sau đó chạy **một** phương án cài bên dưới tùy gói bạn nhận.

```powershell
py -3.12 -m venv .venv
```

Nếu có thư mục `wheels` đi kèm và `requirements-tested-win312.txt`, dùng các gói cài offline.

```powershell
.\.venv\Scripts\python.exe -m pip install --no-index --find-links .\wheels -r .\requirements-tested-win312.txt
```

Nếu gói không có `wheels` và máy có thể tải dependency, dùng file phiên bản đã kiểm thử.

```powershell
.\.venv\Scripts\python.exe -m pip install -r .\requirements-tested-win312.txt
```

Nếu chỉ có `requirements.txt`, dùng file đó. Khi kết quả cần so sánh với bên gửi, xin lại file phiên bản đã kiểm thử để hai bên chạy cùng môi trường.

```powershell
.\.venv\Scripts\python.exe -m pip install -r .\requirements.txt
```

Sau khi cài xong, kiểm tra import và mở app trực tiếp.

```powershell
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import tkinter, numpy, PIL, onnxruntime; print('Imports OK'); print(onnxruntime.get_available_providers())"
.\.venv\Scripts\python.exe .\main.py
```

## 3. Chạy đúng một cặp trên giao diện

1. **Kiểm tra cài đặt bằng ảnh có sẵn nếu có.** Gói đầy đủ có thể kèm `samples/H8/C-Spacer/OK/ok1.jpg`. Nếu có ảnh này và Master tương ứng, thử mở nó với `Model Name = H8`, `Unit = C-Spacer`. Đây là bài kiểm tra app và bộ file đi kèm.
2. **Mở ảnh TH8.** Bấm **`FILE OPEN`** ở bên phải. Mở ảnh OK trước. Nếu đã mở nhiều ảnh cùng thư mục, chọn từng ảnh trong danh sách bên phải. Dùng **`Fit Image`** nếu ảnh đang bị phóng lớn.
3. **Chọn đúng Master.** Ở **`Model Name`**, chọn mã đã hỏi bên gửi. Ở **`Unit`**, chọn công đoạn tương ứng. Ví dụ `[H8]Press1.xml` tương ứng `H8` và `Press1`. Khi chạy cặp TH8, dùng cùng cấu hình cho ảnh OK và ảnh NG.
4. **Chạy phán định.** Bấm **`감압영역 검출·판정`** ở hàng nút phía trên. Chờ kết quả trong **`판정 결과`** bên trái. Quan sát khung đen trên ảnh gốc. Đây là vùng vệt mà `best.onnx` tìm được.
5. **Xem ảnh NG.** Mở ảnh NG, bấm lại **`감압영역 검출·판정`**. Nếu app đã báo NG và hỏi có đo Density không, chọn **Yes** nếu muốn xem ảnh chuẩn hóa, bản đồ màu và khung lỗi nếu có. Kết quả NG đã được tính trước câu hỏi này.
6. **Lưu bằng chứng.** Ghi tên file, nhãn thực tế, kết quả app và lý do. Chụp màn hình có ảnh gốc, khung đen và bảng kết quả. Kiểm tra riêng đầu phải của vệt ở ảnh NG. Nếu khung dừng trước vị trí đáng lẽ phải lên màu, vùng thiếu có thể nằm ngoài phần ảnh dùng để so lưới.

Nếu chỉ cần đánh giá OK/NG, cứ chạy phán định tự động trước. `AUTO_Cal`, `START` và việc kéo ROI bằng tay liên quan đến màn hình đo. Code phán định tự ước lượng màu nền từ vùng khoanh. Loại film `LW / 2LW / 3LW / 4LW` đổi cách hiển thị Density. Nút `OK 저장` và `2. NG 저장` dùng lưu dữ liệu do người thao tác gán nhãn.

## 4. Chạy cả folder bằng PowerShell

Thực hiện sau khi đã thử một cặp và xác nhận đúng file Master. Các lệnh dưới đây giả định dữ liệu nằm ở `D:\Data\TH8` và Master nằm trong `PythonPort\assets\MasterProfiles`. **Đổi hai dòng đầu theo máy của bạn.**

```powershell
$dataFolder = 'D:\Data\TH8'
$masterFile = '.\assets\MasterProfiles\[H8]Press1.xml'
Test-Path -LiteralPath $dataFolder -PathType Container
Test-Path -LiteralPath $masterFile -PathType Leaf
```

Khi cả hai dòng trả `True`, chạy lệnh sau. Dùng tên báo cáo mới nếu muốn giữ các lượt chạy cũ.

```powershell
$reportFile = '.\reports\th8_run01.csv'
.\.venv\Scripts\python.exe .\main.py --validate-folder $dataFolder $masterFile $reportFile
```

App in mỗi ảnh một dòng và tạo **`reports\th8_run01.csv`** cùng **`reports\th8_run01.json`** trong `PythonPort`. Xem nhanh bằng PowerShell hoặc mở CSV bằng Excel.

```powershell
Import-Csv -LiteralPath $reportFile | Select-Object file, status, causes, error | Format-Table -Wrap
```

Nếu gói đặt ONNX và XML bên ngoài `PythonPort`, truyền thêm `--assets`. Thư mục được truyền phải chứa `AIModel` và `MasterProfiles`. Khi chạy batch, chỉ rõ đường dẫn tới XML trong cùng bộ assets.

```powershell
$assetsFolder = 'D:\RGB2\assets'
$masterFile = Join-Path $assetsFolder 'MasterProfiles\[H8]Press1.xml'
.\.venv\Scripts\python.exe .\main.py --assets $assetsFolder --validate-folder $dataFolder $masterFile $reportFile
```

### Đọc kết quả

| Trạng thái hoặc cột | Cách đọc |
|---|---|
| `OK` | App đã chạy phán định và cho qua. Nếu ảnh ở thư mục `NG`, đây là **NG bị lọt**. |
| `NG` | App thấy một hoặc nhiều lý do loại. Nếu ảnh ở thư mục `OK`, đây là **OK bị loại nhầm**. |
| `NO_DETECTION` | Bước đầu chưa tìm được vùng vệt. Ghi riêng để kiểm tra ảnh đầu vào và `best.onnx`. |
| `ERROR` | Đọc ảnh hoặc xử lý ảnh đó bị lỗi. Xem cột `error`. Nếu thiếu model hoặc Master ngay khi khởi động batch, lệnh có thể dừng trước khi tạo báo cáo. |
| `causes` | Lý do loại. `Coverage 부족` nghĩa là khung tìm được nhỏ so với Master. `국소 감압흔 누락` là thiếu vệt cục bộ. `NG AI 및 국소 결손 일치` là vùng AI báo trùng với vùng thiếu màu khi so Master. |
| `region` / `defect_regions` | `region` là khung vùng vệt trên ảnh gốc. `defect_regions` là các vùng lỗi trên ảnh đã chuẩn hóa. |
| `region_confidence` / `ai_confidence` | Điểm phát hiện vùng vệt và điểm cao nhất của model tìm lỗi. Kết quả OK/NG còn phụ thuộc so sánh với Master. |

Khi ghi kết quả, lưu **tổng số ảnh OK thật**, **tổng số ảnh NG thật**, **số NG bị lọt**, **số OK bị loại nhầm**, **số `NO_DETECTION`** và **số `ERROR`**. So với nhãn ban đầu trong `OK`/`NG`. Một cặp dùng để kiểm tra luồng chạy. Muốn đánh giá TH8 trên ảnh mới, dùng ảnh từ các lần ép độc lập với ảnh đã xây Master.

## 5. Lỗi thường gặp và cách xử lý

| Dấu hiệu | Việc cần làm |
|---|---|
| `py` không được nhận diện, `No installed Pythons found` hoặc `Python 3.12 x64 is required` | Kiểm tra đã cài Python 3.12 **Windows x64** kèm launcher chưa. Mở PowerShell mới, chạy `py -3.12 --version` rồi chạy lại bộ cài. Nếu launcher vẫn chưa tìm ra bản cài nhưng bạn biết đường dẫn `python.exe` 3.12 x64, dùng `& 'C:\đường-dẫn-thật\python.exe' -m venv .venv` rồi cài dependency thủ công như bước 2. |
| `setup_windows.bat` / `main.py` không tìm thấy, hoặc `No module named 'rgb2'` | Chạy `Get-Location` và `Get-ChildItem -Name`. Vào đúng thư mục có cả `main.py` và `rgb2`. Nếu thiếu `rgb2`, giải nén lại hoặc xin nguyên gói. |
| `ModuleNotFoundError` với `numpy`, `PIL` hoặc `onnxruntime` | Kiểm tra đang gọi `.\.venv\Scripts\python.exe`. Chạy lại lệnh cài từ file requirements của gói, rồi chạy `-m pip check` và lệnh kiểm tra import ở bước 2. |
| Pip báo `No matching distribution found` hoặc wheel không tương thích | Kiểm tra `.venv` đang dùng Python **3.12 64-bit**. Nếu `.venv` được tạo bằng phiên bản sai, đổi tên thư mục đó sang một tên dự phòng chưa tồn tại, rồi chạy lại bộ cài. Nếu cài offline, kiểm tra folder `wheels` có đủ gói Windows x64 cho Python 3.12. Nếu mạng công ty chặn tải, xin bộ `wheels` đầy đủ. |
| `_tkinter` thiếu hoặc GUI mở rồi đóng | Chạy `.\.venv\Scripts\python.exe -m tkinter`. Nếu không hiện cửa sổ thử Tk, bổ sung Tcl/Tk cho bản Python đang dùng. Nếu Tk mở bình thường, chạy `.\run_debug.bat` hoặc ghi log như bên dưới để xem lỗi thật. |
| Thiếu `best.onnx` hoặc thông báo `AI 모델이 없습니다` | Kiểm tra `assets\AIModel` và tên file trong lỗi. App cần `best.onnx` và ONNX tương ứng với `Unit` đã chọn. Nếu assets nằm riêng, dùng `--assets` trỏ tới thư mục cha chứa `AIModel` và `MasterProfiles`. |
| ONNX báo `InvalidProtobuf`, lỗi tải model hoặc định dạng output không hỗ trợ | Xem tên file trong log và kiểm tra dung lượng. Xin lại file ONNX thật từ đúng gói họ đã chạy, nhất là nếu file trống hoặc là file văn bản được đổi đuôi. Nếu vừa nhận model export khác, hỏi bên gửi model đó có tương thích với `rgb2/detector.py` của bản này không. |
| `Model Name` hoặc `Unit` không hiện, hoặc báo thiếu Master | Vào `assets\MasterProfiles` và kiểm tra có XML theo mẫu `[Model]Unit.xml`. File có hậu tố `_NG.xml` chỉ là file phụ, GUI không đưa vào danh sách Master. Đóng và mở lại app sau khi đặt đúng file. |
| XML báo `new format` / `새 형식` hoặc lỗi `Master Grid` | Xin bản XML tương thích với phiên bản `PythonPort` đang chạy. Đổi tên file không đổi nội dung XML hay `featureVersion`. |
| Batch báo `검증할 이미지가 없습니다` hoặc không thấy ảnh trong hộp mở file | Kiểm tra đường dẫn và phần mở rộng. Batch quét `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`. Với WebP/HEIC, ưu tiên xin JPG/PNG từ nguồn hoặc lưu bản sao PNG bằng ứng dụng đọc được ảnh. |
| Batch báo không ghi được CSV | Đóng file CSV nếu đang mở trong Excel hoặc chọn tên báo cáo mới. Kiểm tra folder output có quyền ghi. Nếu báo lỗi trước khi có từng dòng kết quả, đọc traceback để kiểm tra đường dẫn Master và model. |
| Ảnh mở được nhưng báo `NO_DETECTION` | Thử một ảnh có sẵn trong `samples` để xem bộ model có chạy được. Với ảnh TH8, mở bản nguồn đủ vùng giấy, xoay đúng hướng nếu ảnh lưu sai hướng và tránh dùng ảnh chụp màn hình. Nếu ảnh nguồn vẫn lỗi, gửi kèm ảnh và log để kiểm tra khả năng phát hiện vùng của `best.onnx`. |
| NG bị báo OK, hoặc OK bị báo NG | Chạy lại từng ảnh với đúng Model/Unit, xem khung ROI và cột `causes`. Nếu khung hụt đầu phải, kiểm tra bước phát hiện vùng vệt. Nếu khung hợp lý, đối chiếu với các ảnh OK độc lập của cùng công đoạn và giữ lại báo cáo để xem bước so Master. |

### Giữ log khi chạy lỗi

Mở PowerShell tại `PythonPort` để log còn trên màn hình. Lệnh dưới đây vừa mở GUI có chẩn đoán vừa ghi file log.

```powershell
New-Item -ItemType Directory -Force -Path '.\reports' | Out-Null
.\.venv\Scripts\python.exe -X dev .\main.py --debug 2>&1 | Tee-Object -FilePath '.\reports\rgb2_debug.log'
```

Để chẩn đoán batch, thêm `--debug` vào lệnh batch ở bước 4. Khi gặp lỗi, giữ `rgb2_debug.log` hoặc đoạn cuối traceback, phiên bản Python, tên XML/ONNX liên quan, tên ảnh lỗi và ảnh chụp màn hình. Giữ backend mặc định khi lấy kết quả so sánh. Trên Windows, bản này mặc định dùng GDI+. `--image-backend pillow` chỉ dùng để thử xem lỗi có liên quan tới khâu đọc hoặc xử lý ảnh bằng GDI+ hay không, vì hai backend có thể cho kết quả khác nhau.

## Kiểm tra nhanh trước khi kết thúc buổi thử

- [ ] Mở được RGB2 và thấy đúng `Model Name` / `Unit`.
- [ ] Chạy cả ảnh OK và ảnh NG của TH8 từ cùng cấu hình.
- [ ] Đã xem khung trên ảnh NG có giữ vị trí đầu phải cần kiểm tra.
- [ ] Ghi nhãn thật, kết quả app và lý do. Lưu ảnh chụp màn hình hoặc CSV/JSON.
- [ ] Nếu có nhiều ảnh, đã ghi riêng NG bị lọt, OK bị loại nhầm và ảnh lỗi hoặc không tìm được vùng.

*Các lệnh và tên nút trong hướng dẫn dựa trên `README_KO.md`, `rgb2/cli.py` và `rgb2/gui.py` trong bản code bên gửi. Cần folder `PythonPort` có ONNX/XML thật và ảnh test để xác nhận chạy trên máy của bạn.*
