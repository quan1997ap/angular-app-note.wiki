Shallow clone:  Chỉ sao chép đối tượng nhưng giữ tham chiếu\
Deep clone: Tạo một bản sao mới với một tham chiếu mới\
**Ví dụ**
```
const obj = { ... };
```
**Shallow copy**
```
const shallow = obj;
```

**Deep copy**
```
// Using JSON.parse & JSON.stringify
JSON.parse(JSON.stringify(obj));

// Using Object.assign
const deep = Object.assign({}, obj);

// Using object spread
const deep = { ...obj };
```