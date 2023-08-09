# 1. Custom service/instance cần sử dụng. 
https://www.tektutorialshub.com/angular/angular-providers/



# 2. What are Angular Providers
The Angular Provider is an instruction (or recipe) that describes how an object for a certain token is created. 
The Angular Providers is an array of such instructions (Provider). 
**Each provider is uniquely identified by a token (or DI  Token ) in the Providers Array.** 

**Register the services in the Providers metadata. There are two way**
1. Register directly in the Providers array of the @NgModule or @Component or in @Directive.  
2. Or use the providedIn property of the @[Injectable](https://www.tektutorialshub.com/angular/angular-injector-injectable-inject/) decorator.

### Các bước 1 injector hoạt động
**Bước 1:** 
The [Angular Components](https://www.tektutorialshub.com/angular/angular-component/) or [Angular Services](https://www.tektutorialshub.com/angular/angular-services/) declare the dependencies they need in their constructor. 

**Bước 2:**
The [Injector](https://www.tektutorialshub.com/angular/angular-injector-injectable-inject/) reads the dependencies and looks for the provider in the providers array using the Token.  

**Bước 3:**
It then instantiates the dependency using the instructions provided by the provider. The Injector then injects the instance of the dependency into the Components/Services. 




# 3. Configuring the Angular Provider

## 3.1. Register dependency

To Provide an instance of the dependency, we need to register it in the Providers metadata 
Có 2 cách để đăng kí dependence ( **2 cách tương tự nhau**)

```
Cách 1: providers: [ProductService]

Cách 2: providers :[{ provide: ProductService, useClass: ProductService }]
```

![image](https://github.com/quan1997ap/angular-app-note/assets/38683698/1eebd7ed-e729-4eac-8726-f59a95d0e8b1)

## 3.2.  Provide

###  3.2.1 Types of the token

The Providers are registered using the token. The tokens are used to locate the provider. \
Types of the token: **Type**, **String**, **Injection Token**

* **Type** 

  + Inject the instance of the ProductService  => use the ProducService as the token
```
 
// module.ts
  providers :[{ provide: ProductService, useClass: ProductService }]

// component.ts
   class ProductComponent { 
    constructor(
         private productService : ProductService
    ) {}
```


* **String** 
```
// module.ts
 {provide:'PRODUCT_SERVICE', useClass: ProductService }, 
 {provide:'USE_FAKE', useValue: true },   
 {provide:'APIURL', useValue: 'http://SomeEndPoint.com/api' },    

// component.ts
 class ProductComponent {
    constructor(
        @Inject('PRODUCTSERVICE') private prdService:ProductService,
        @Inject('APIURL') private apiURL:string ) { }
 }

```

* **Injection Token**: Tạo token động

```
// module.ts
export const API_URL= new InjectionToken<string>(''); 
providers: [ 
    { provide: API_URL, useValue: 'http://SomeEndPoint.com/api' }
]


// component.ts
constructor(@Inject(API_URL) private apiURL: string) { 
}
```


###  3.2.2 The Provider
The Provider also tells the [Angular Injector](https://www.tektutorialshub.com/angular/angular-injector-injectable-inject/) how to create the instance of dependency. 

### Types of the Provider
* **useClass** - this option tells Angular DI to instantiate a provided class when a dependency is injected

```
Use the Class Provider useClass, when you want to provide an instance of the provided class.
```


* **useExisting** - allows you to alias a token and reference any existing one.
* **useFactory** - allows you to define a function that constructs a dependency.
* **useValue** - provides a static value that should be used as a dependency.

## Use Class
Có 2 class. real và mock

**book-mock.service.ts**

```
import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Book, BookDocument } from './book.schema';

@Injectable()
export class BookMockService {
  constructor(@InjectModel(Book.name) private bookModel: Model<BookDocument>) {}

  mockFunction() {
    return 'mock data';
  }
}
```

**book.service.ts**
```
import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Book, BookDocument } from './book.schema';

@Injectable()
export class BookService {
  constructor(@InjectModel(Book.name) private bookModel: Model<BookDocument>) {}

  realFunction() {
    return 'real data';
  }
}
```


**book.module.ts**
```
import { BookService } from './book.service';
@Module({
  imports: [
    MongooseModule.forFeature([{ name: Book.name, schema: BookSchema }]),
  ],
  controllers: [BookController],
  providers: [
    {
      provide: BookService,
      useClass: BookMockService,
    },
  ],
})
export class BookModule {}
```

## Use Value


## Factory


## Use exiting 
