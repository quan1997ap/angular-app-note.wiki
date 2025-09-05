# Build thư viện với mono repo

## I. Mono repo

## II. Build thư viện
1. Thông thường sẽ viết các script để build thư viện.
```
node set-version.js 1.2.3
```
process.argv[0]: đường dẫn tới node
process.argv[1]: đường dẫn tới set-version.js
process.argv[2]: "1.2.3" (giá trị version bạn muốn truyền vào)