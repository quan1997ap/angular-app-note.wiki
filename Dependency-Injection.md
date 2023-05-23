## Có 5 thành phần chính trong Angular Dependency Injection Framework

   * Consumer : nơi mà nhúng service vào. Trong ví dụ của chúng ta là AppComponent

   * Dependency : Những service được nhúng vào component

   * DI Token : Được sinh ra là một dãy ký tự tượng trưng cho ID và là duy nhất khi Service đăng ký là Dependency Injection với Framework

   * Provider : quản lý danh sách các dependencies và token của nó

   * Injector : quản lý việc nhúng các đối tượng Dependency vào các consumer

## Cơ chế hoạt động của Dependency như sau:

* Dependency đăng ký với Provider

* Sau đó Angular Provider sẽ nhúng các dependency vào các module consumer tương ứng.

* Consumer sẽ khởi tạo các đối tượng Dependency thông qua constructor.

## providedIn
@Injectable({     providedIn: "root"    })

Tuonng duong voi viec khai bao service (DI) o app.module.ts


