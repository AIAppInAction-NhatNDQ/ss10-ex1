Bai 1: Phan Tich & Lua Chon Chien Luoc Tai Lieu Hoa

1. Phuong an duoc chon: Phuong an B (Antigravity workspace + index toan bo thu muc Guai-api)

2. Phan tich ly do chon Phuong an B:
- Antigravity co kha nang index toan bo code base, cho phep AI nam duoc toan bo context cua luong xu ly checkout tu endpoint API, qua Controller, Service, Repository den JWT Security Filter ma khong bi gian doan. Dieu nay dam bao tinh nhat quan xuyen suot ca tinh nang.
- Prompt duoc thiet ke co tinh dinh huong cao (act as System Analyst, yeu cau output SRS format co cau truc), giup AI sinh tai lieu dung trong tam, tiet kiem thoi gian xu ly.
- Antigravity hieu duoc moi quan he giua cac lop (Controller goi Service, Service goi Repository, Filter kiem tra JWT), nho do co the tong hop logic nghiep vu mot cach chinh xac ma khong can lap trinh vien phai ghep noi thu cong.
- Phuong an nay tan dung triet de suc manh cua Session 10: kha nang doc va phan tich ma nguon da luong (multi-file context understanding) cua Antigravity, giam thieu toi da thoi gian va cong suc so voi doc tung file rieng le.

3. Phan tich lo hong cua 2 phuong an con lai:

Phuong an A (VSCode + Copilot Chat, mo tung file):
- Thoat that ngu canh (context loss) nghiem trong: Khi mo tung file rieng le, Copilot Chat khong co kha nang nam duoc buc tranh tong the cua luong xu ly. Moi lan giai thich chi gioi han trong pham vi file hien tai, bo qua cac xu ly quan trong o tang Service, Repository hay Filter.
- Thieu tinh mach lac: Lap trinh vien phai tu ghep noi thu cong cac doan giai thich tu nhieu file lai voi nhau, de gay thieu sot hoac hieu sai logic lien ket.
- Ton nhieu thoi gian: Phai mo, boi den, va goi lenh cho tung file rieng biet, khong hieu qua khi can phan tich he thong lon.

Phuong an C (Copy thu cong code vao ChatGPT/Gemini):
- Rui ro thieu nguh canh (context loss): Copy thu cong de thieu file hoac bo qua thanh phan quan trong (vi du JWT Filter xu ly bao mat la mot phan khong the thieu cua Checkout Flow). Nguoi dung de quen copy cac xu ly ngoai le, xu ly loi, hoac cac dieu kien re nhanh.
- Mat thoong tin lien kiet: ChatGPT/Gemini khong co kha nang hieu cau truc project, duong dan package, hay moi quan he giua cac lop. AI chi thay cac doan code roi rac, khong hieu duoc kien truc tong the.
- Bo qua nghiep vu he thong: Cac xu ly implicit nhu transaction management, AOP logging, security context propagation thuong khong nam trong code duoc copy, dan den thieu hut thong tin trong tai lieu SRS.
- Khong thuc te voi code base lon: Voi du an nhieu file, viec copy-paste thu cong mat thoi gian, de sai sot, va vuot qua gioi han token neu code qua dai.
