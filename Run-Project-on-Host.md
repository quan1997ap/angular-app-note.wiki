## 1. Thêm cấu hình run project
```
ng serve -o  --port 4201 --proxy-config src/proxy.conf.json --host 10.1.40.152 
```

--host 10.1.40.152 : với ipv4 của máy cái nhân là **10.1.40.152**

--port 4201: Chạy project ở port 4201


## 2. Cấu hình Firewall mở port 4201 
### 2.1. Vào Trellix cấu hình User defined 

![image](https://github.com/user-attachments/assets/981ec07a-d84e-4ffc-b548-03a76b490c72)

![image](https://github.com/user-attachments/assets/3d48be68-23b4-48e4-b980-bfbfa6d735b5)
