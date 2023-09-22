## Tạo/load dữ liệu ban đâu từ các trình duyệt như Chrome, Firefox, Edge...

Mở tab **Profilse** > **Add Profiles**

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/4cd545c5-13a2-43c7-a0ad-cb0e8c48b871)

Tại đây có 2 lựa chọn để load Profiles là sử dụng **DEFAULT **hoặc **API**
* DEFAULT load các profile mặc định như trình duyệt Chrome, Firefox, Edge trên máy...
* API load các profile từ bên thứ 3 như: GPM login, OMNILOGIN...

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/9d565a21-1e8a-4cff-93b5-ace9aab2f7f1)

### Load Profile với DEFAULT

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/9bf4d068-b178-49ed-9be5-a18c55574743)

* Với Phân loại DEFAULT có thể load các loại trình duyệt hỗ trợ như: Chrome, Firefox, Edge

> Folder Path: là thư mục chứa **User Data**

> Execute: là thư mục chứa file lõi trình duyệt: chrome.exe, firefox.exe, msedge.exe

#### Load với trình duyệt đã cài đặt trên Windows

_Khi load các Profile đã cài trên Windows thì không cần thao tác chọn các mục này, để mặc định là được._ 

>> Chrome Desktop - **Click Load** sẽ cho ra danh sách các profile trên máy > Điền **Tên Profile** sau đó ấn **Save** để sử dụng sau này.

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/bdc18723-b8c4-489d-89cc-517d613deaf0)

>> Khởi động lại tool để toàn bộ profile vừa lưu load trên tool.

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/caacbace-e1a9-48d2-82f1-f838a08dd896)

#### Load với trình duyệt bản Portable
_Đối với các bàn Portable của trình duyệt, load đường dẫn như sau:_
_Giả sử file Portable nằm ở **Desktop\List Chrome** (C:\Users\Admin\Desktop\List Chrome)_

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/ac310599-5805-4aec-96cb-c4bec6073a27)

> Folder Path: là thư mục chứa các **thư mục Portable** (C:\Users\Admin\Desktop\List Chrome)

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/cf9d27af-1302-471d-924f-cec841e1adb3)

> Execute: là thư mục chứa file lõi trình duyệt: GoogleChromePortable.exe (C:\Users\Admin\Desktop\List Chrome\Portable 01\GoogleChromePortable.exe)

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/82652e5d-370b-4aaa-a9ee-9a016758d904)

Click **Load** để lấy danh sách Profile

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/b6ec211d-a84b-41b1-bbc4-4d965b16a4b9)

>>**Đặt tên** cho nhóm Profile này rồi ấn **Save** để lưu sử dụng
>> Khởi động lại tool để toàn bộ profile vừa lưu load trên tool.

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/5db8afc9-e57f-4b05-9e34-2430df6ad808)

Làm tương tự với các trình duyệt **Firefox**, **Edge**...

### Load Profile bằng API của **GPM login**, **OMNILOGIN**
Yêu cầu **MỞ** phần mềm **GPM login**, **OMNILOGIN** khi load cũng như khi sử dụng qua tool **One4All**

#### Load Profile của  GPM login
1. Chuẩn bị Profile cần load sang tool **One4All**, tại **tab quản lý nhóm** của **GPM login** đặt số thứ tự nhóm của các Profile cần load qua là **1**

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/5376ee84-710f-4bda-8267-e33f55304bf8)

2. Lấy API url tại tab Tài liệu API

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/32a6fbc5-ea84-4285-8680-86acc27a95bb)

> Ở đây là: http://127.0.0.1:12339

3. Qua tool **One4All** và tiến hành load Profile tại **Tab Profiles** > **Add Profiles  **

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/d34d6d3c-11d0-4efc-87fc-beb82464e992)

4. Click **Load** để lấy danh sách Profiles

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/7a69f00b-932b-4eb6-831c-d80ddb8703bd)

5. Click **Save** để lưu danh sách để sử dụng

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/a380653c-71f8-4d70-9c8e-daf8e1f40143)

6. **Khởi động lại tool** để toàn bộ profile vừa lưu load trên tool.

![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/b70ce1a8-0327-4296-93b9-949f158955f9)

#### Load Profile của OMNILOGIN

Làm tương tự như GPM...

### Danh sách các Profile đã tạo

Danh sách các Profile được lưu với file excel hoặc text tại thư mục cài đặt **\\MAIN DATA\PROFILES\PROFILE DATA** của tool
![image](https://github.com/nghiemxuantrieu/One4All/assets/28993230/30180abc-c142-4d9a-819f-3b2e2c07005d)
