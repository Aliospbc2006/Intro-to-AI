1. Chuẩn bị (làm một lần)
   Cần cài sẵn: Git, Python 3.10+, Docker Desktop (để chạy MongoDB).

git clone https://github.com/Aliospbc2006/Intro-to-AI.git
cd Intro-to-AI
Nếu chưa push commit mới nhất thì nhờ người giữ repo push trước. Nếu không thì bạn sẽ chỉ thấy giao diện cũ.

2. Chạy 3 thành phần (mở 3 terminal)
   Terminal 1: MongoDB

docker run -d --name tokyo-metro-mongo -p 27017:27017 mongo:7
Lần sau chỉ cần docker start tokyo-metro-mongo.

Terminal 2: Backend

cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
Mở .env và sửa thành đúng 3 dòng sau (xóa hai dòng MONGO_USER, MONGO_PASSWORD):

MONGO_HOST=localhost
MONGO_PORT=27017
MONGO_DB_NAME=tokyo_metro_map
Rồi chạy:

fastapi dev app/main.py
Mở http://127.0.0.1:8000/docs, thấy trang API là backend đã chạy.

Terminal 3: Frontend

cd Intro-to-AI
python -m http.server 5500 --directory frontend
Mở http://localhost:5500. Cần có mạng để hiện bản đồ nền.

3. Kiểm tra dữ liệu
   Mở http://localhost:8000/nodes/ và http://localhost:8000/edges/. Phải có 135 ga và 176 đoạn nối.

4. Checklist test giao diện

# Việc cần làm Kết quả đúng

1 Mở trang Tiêu đề "Tokyo Metro Map", có bản đồ nền và các tuyến màu
2 Tab Path: click Asakusa (ga A), rồi click Shibuya (ga B), bấm Find path (penalty 2000) 13.68 km, 0 transfer, tuyến Ginza
3 Path: Honancho → Shinjuku 4.46 km, 0 transfer
4 Path: Asakusa → Ikebukuro, chọn penalty 0 Có 3 lần đổi tuyến
5 Nút Reset và nút đổi chiều A/B Xóa hoặc đổi chiều đúng
6 Tab Lines 9 tuyến; click một tuyến thì tuyến đó nổi lên trên bản đồ
7 Tab Segments: gõ "asakusa", lọc theo tuyến, lọc Active/Inactive Danh sách lọc đúng; hiện "176 of 176" khi chưa lọc
8 Click một đoạn trong danh sách Bản đồ zoom tới đoạn đó, hiện popup, dòng được tô viền
9 Tab Stations: gõ "shinjuku", click một ga Bản đồ bay tới ga và hiện popup
10 Ban một đoạn bằng nút ⊘ bên phải dòng Có thông báo kèm nút Undo; đoạn bị ban có nét đứt đỏ khi bật Show Banned
11 Bật Show Banned, mở popup đoạn bị ban, bấm Unban Đoạn trở lại bình thường
12 Bật Ban Mode, click một ga trên bản đồ Ga bị ban; có thanh đỏ báo Ban Mode
13 Tắt Show All Mạng lưới ẩn đi
14 Thu nhỏ cửa sổ trình duyệt Không bị cuộn ngang, sidebar tự cuộn 5. Sau khi test xong
Bấm Unban hết các mục đã ban (tab Segments và Stations, lọc Inactive). Lúc đó 2 địa chỉ /nodes/?active=false và /edges/?active=false phải trả về danh sách rỗng.
