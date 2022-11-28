### 1. Tạo virtual scroll

**Bước 1:** Slice array =>  tham số chunk là số item trên 1 row
```
Ý tưởng array = [1,2,3,4,5,6,7] => [[1,2,3],[4,5,6],[7]]

Chia 3 item trên 1 dòng
```

![image](https://user-images.githubusercontent.com/38683698/204248758-d4dcefe4-e3df-430c-bf90-f9045644bb48.png)


![image](https://user-images.githubusercontent.com/38683698/204248681-4c41be02-4a28-434c-88eb-fab8a26fd558.png)


### 2. Virtual scroll không hiển thị khi không set scrollHeight

![image](https://user-images.githubusercontent.com/38683698/204249580-c5744fe9-2b1c-4cee-b1bf-b1fdee89e2d1.png)
