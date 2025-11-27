# HƯỚNG DẪN SỬ DỤNG VÀ GIẢI THÍCH DỄ HIỂU CHO NGƯỜI MỚI: Notebook JP-DataShowGIS.ipynb

Notebook này giúp bạn **vẽ bản đồ Nhật Bản** hiển thị tên các vùng và đánh dấu các thành phố lớn, kể cả khi bạn chưa từng lập trình Python hoặc xử lý dữ liệu bản đồ!

---

## Có gì trong file này?

Notebook này gồm **một đoạn mã duy nhất**, chia thành từng bước như sau:
1. **Lấy dữ liệu bản đồ các vùng của Nhật Bản từ Internet** (miễn phí và công khai).
2. **Vẽ bản đồ Nhật Bản lên màn hình máy tính của bạn.**
3. **Hiển thị rõ từng vùng, tên tiếng Nhật, tên tiếng Anh.**
4. **Đánh dấu các thành phố lớn như Tokyo, Osaka, Sapporo trên bản đồ.**
5. **Lưu kết quả bản đồ thành một file, xem được trên trình duyệt web.**

---

## Cần chuẩn bị gì?

- Máy tính có Python (nếu chưa có thì bạn cần cài [Python](https://www.python.org/downloads/)).
- Nên dùng Jupyter Notebook hoặc Google Colab (miễn phí, chạy trực tiếp trên web).
- Phải cài thêm 2 công cụ cho Python:
  - `folium` (vẽ bản đồ)
  - `geopandas` (đọc dữ liệu bản đồ)
  
Cách cài nhanh:
```bash
pip install folium geopandas
```

---

## Giải thích từng dòng mã, từng bước

### 1. Đầu tiên, gọi các công cụ cần dùng

```python
import folium                 # Dùng để vẽ bản đồ
import geopandas as gpd       # Dùng để đọc dữ liệu bản đồ, kiểu tệp đặc biệt
from folium.features import GeoJsonTooltip # Dùng để hiện thông tin khi di chuột vào vùng trên bản đồ
```

*Bạn cần phải gọi (import) các công cụ này thì các lệnh sau mới hoạt động.*

---

### 2. Tải dữ liệu bản đồ của Nhật về

```python
url = "https://raw.githubusercontent.com/dataofjapan/land/master/japan.geojson"
gdf = gpd.read_file(url)
```

**Giải thích dễ hiểu:**
- Có một file trên Internet chứa thông tin từng vùng của Nhật Bản (giống như bản đồ giấy vẽ bằng máy tính).
- Qua 2 dòng này, Python sẽ lấy file đó và lưu vào máy tính trong biến tên là `gdf`.
- Dữ liệu này ghi lại "hình dạng" (biên giới) và "tên" từng vùng (tỉnh/thành phố trên bản đồ Nhật).

---

### 3. Tạo bản đồ trắng, lấy vị trí trung tâm ở giữa Nhật Bản

```python
m = folium.Map(location=[36.2048, 138.2529], zoom_start=5, tiles="CartoDB positron")
```

**Giải thích dễ hiểu:**
- Bản đồ này giống như tờ giấy trắng để chuẩn bị vẽ lên.
- `location=[36.2048, 138.2529]`: Đặt bản đồ ở giữa Nhật Bản (theo kinh độ-vĩ độ quốc tế).
- `zoom_start=5`: Phóng bản đồ vừa đủ để nhìn toàn quốc Nhật.
- `tiles="CartoDB positron"`: Chọn kiểu nền bản đồ nhẹ, dễ nhìn.

---

### 4. Vẽ các vùng của Nhật lên bản đồ, hiện tên khi di chuột

```python
geojson_layer = folium.GeoJson(
    gdf,
    name="Japan Prefectures",
    tooltip=GeoJsonTooltip(
        fields=["nam_ja", "nam"],
        aliases=["Tên tiếng Nhật:", "Tên tiếng Anh:"],
        localize=True
    )
)
geojson_layer.add_to(m)
```

**Giải thích rất đơn giản:**
- Dòng này vẽ hình của từng vùng (tỉnh/thành phố) lên bản đồ vừa tạo.
- Khi bạn đưa chuột lên từng vùng, sẽ hiện ra:
  - Tên vùng đó bằng tiếng Nhật.
  - Tên vùng bằng tiếng Anh.
- Bạn có thể di chuột thử sau khi chạy chương trình để khám phá.

---

### 5. Đánh dấu các thành phố lớn, giúp nhận biết nhanh trên bản đồ

```python
folium.Marker([35.6895, 139.6917], popup="Tokyo", tooltip="Tokyo").add_to(m)
folium.Marker([34.6937, 135.5023], popup="Osaka", tooltip="Osaka").add_to(m)
folium.Marker([43.0618, 141.3545], popup="Sapporo", tooltip="Sapporo").add_to(m)
```

**Giải thích đơn giản:**
- Mỗi dòng tạo một "dấu chấm" ở vị trí thành phố lớn trên bản đồ:
  - Tokyo: Khi di chuột lên sẽ hiện tên, khi bấm vào sẽ hiện popup ghi chữ Tokyo.
  - Osaka: Tương tự Tokyo.
  - Sapporo: Tương tự Tokyo.
- Nếu làm dự án thực tế, bạn có thể thêm marker cho bất kỳ địa điểm nào, chỉ cần biết tọa độ.

---

### 6. Lưu bản đồ thành file xem được trên máy tính, và hiện bản đồ luôn trong notebook

```python
m.save("japan_map.html")
m
```

**Giải thích dễ hiểu:**
- Sau khi làm xong các bước vẽ bản đồ, bạn lưu lại bản đồ hoàn chỉnh thành một file có tên `japan_map.html`. File này mở được trên trình duyệt, giống như mở Google Maps.
- `m`: Hiện luôn bản đồ trong notebook để xem trực tiếp.

---

## Sau khi chạy, bạn sẽ nhìn thấy gì?

- Một bản đồ Nhật Bản chi tiết, có các đường ranh giới từng tỉnh/thành phố.
- Khi di chuột từng vùng, hiện lên tên theo tiếng Nhật và tiếng Anh.
- Chấm xanh đánh dấu các thành phố lớn (Tokyo, Osaka, Sapporo) – bấm vào để xem popup hiển thị tên.
- Bạn có thể zoom, di chuyển bản đồ theo ý muốn.

---

## Cách mở file bản đồ đã lưu

Tìm file `japan_map.html` ở cùng thư mục với notebook.  
Mở file này bằng bất kỳ trình duyệt web nào (Chrome, Firefox, Edge...) để xem bản đồ và tương tác.

---

## Bạn có thể thay đổi gì?

- Thêm marker (dấu chấm) cho thành phố/địa điểm bạn thích, chỉ cần địa chỉ hoặc vĩ độ-kinh độ.
- Đổi tên hiện ra tại tooltip, popup tùy ý.
- Dùng file GeoJSON khác (nước khác/cấp vùng khác) nếu muốn vẽ bản đồ địa lý nơi khác.

---
