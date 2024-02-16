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