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
**- 3 quy trình thiết yếu:**

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/93b967d2-f0ef-4c61-b051-14d837042115)

**- Các khái niệm cơ bản**
  https://www.keycloak.org/docs/latest/authorization_services/index.html#_overview
  + Resource: Có thể là  web page, a RESTFul resource, a file in your file system.
  + Scopes: Các hành động có thể thực hiện với resource. Có thể có 1 hoặc nhiều hành động với 1 resource( CRUD )
  + Permission and policy management: Quyền và chính sách với tài nguyên (Resource) và Scope  
    Các bước thực hiện: Create Policy -> Define Permission -> Apply Policy to Permissions  
    Policies 

 
  
![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/d94f1c8f-d1ce-4903-89e5-92aba0526c72)

