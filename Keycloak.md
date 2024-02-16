## Tích hợp keycloak
1. Install 
```
    "oidc-client": "^1.5.0",
```

2. Cấu hình 
```
    // Keycloak
    authority: "http://10.1.40.172:8000/realms/VDS",
    client_id: "ConnectionManagement",
    redirect_uri: location.protocol + "//" + location.host + "/auth-callback",
    post_logout_redirect_uri: location.protocol + "//" + location.host,
    response_type: "id_token token",
    scope: "email profile",
```

3. Setup Routing 
[auth-callback.rar.txt](https://github.com/quan1997ap/angular-app-note/files/14305273/auth-callback.rar.txt)
```
    {
        path: 'auth-callback',
        loadChildren: () => import('./modules/auth-callback/auth-callback.module').then((m) => m.AuthCallbackModule),
    },
```

## Phân quyền keycloak
### 3 quy trình thiết yếu:

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/93b967d2-f0ef-4c61-b051-14d837042115)

### Các khái niệm cơ bản
  https://www.keycloak.org/docs/latest/authorization_services/index.html#_overview
  - Resource: Có thể là  web page, a RESTFul resource, a file in your file system.
  - Scopes: Các hành động có thể thực hiện với resource. Có thể có 1 hoặc nhiều hành động với 1 resource( CRUD )
     + Phạm vi của tài nguyên là phạm vi truy cập bị giới hạn có thể thực hiện trên tài nguyên
  - Permission and policy management: Quyền và chính sách với tài nguyên (Resource) và Scope  
     + Các bước thực hiện: Create Policy -> Define Permission -> Apply Policy to Permissions  
     + Policies : Các chính sách xác định các điều kiện phải được thỏa mãn để truy cập hoặc thực hiện các hoạt động trên một thứ gì đó (tài nguyên hoặc phạm vi). Keycloak đã cung cấp 1 số chính sách tích hợp sẵn. Có thể tạo mới chính sách dựa trên rule.
     + Khi bạn đã xác định chính sách của mình, bạn có thể bắt đầu xác định quyền của mình. Quyền được kết hợp với tài nguyên mà chúng đang bảo vệ. Tại đây, bạn chỉ định những gì bạn muốn bảo vệ (tài nguyên hoặc phạm vi) và các chính sách phải được đáp ứng để cấp hoặc từ chối cấp phép.
  - Authorization services bao gồm ( RESTFul endpoints )
    + Token Endpoint ( OAuth2  ) 
    + Resource Management Endpoint
    + Permission Management Endpoint



 
  
![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/d94f1c8f-d1ce-4903-89e5-92aba0526c72)

