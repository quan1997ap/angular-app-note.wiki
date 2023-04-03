Link: https://developer.mozilla.org/en-US/docs/Glossary/Deep_copy
Shallow clone:  Chỉ sao chép đối tượng nhưng giữ tham chiếu\
Deep clone: Tạo một bản sao mới với một tham chiếu mới\

**Ví dụ**
```
const obj = { ... };
```

**Shallow copy**
**Note**
In JavaScript, standard built-in object-copy operations ([spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax), [Array.prototype.concat()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat), [Array.prototype.slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice), [Array.from()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from), [Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign), and [Object.create()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/create)) do not create deep copies (instead, they create shallow copies).

```
const shallow = obj;
```

**Deep copy**
```
// Using structuredClone
const clone = structuredClone(original);


// Using JSON.parse & JSON.stringify
JSON.parse(JSON.stringify(obj));

// Using Object.assign. Chi deep copy level dau tien cua object. Doc chu y ben tren
const deep = Object.assign({}, obj);

// Using object spread.  Chi deep copy level dau tien cua object. Doc chu y ben tren
const deep = { ...obj };
```