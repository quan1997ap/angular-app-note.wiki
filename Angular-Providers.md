## Custom service/instance cần sử dụng. https://www.tektutorialshub.com/angular/angular-providers/

The Providers are registered using the token. The tokens are used to locate the provider. \
We can create three types of the token. \
Type Token, string token & Injection Token. \
The Provider also tells the [Angular Injector](https://www.tektutorialshub.com/angular/angular-injector-injectable-inject/) how to create the instance of dependency. 
There are four ways by which you can create the dependency: 
They are  
* Class Provider (useClass), 
* Value Provider (useValue ), 
* Factory Provider ( useFactory )
* Aliased Class Provider ( useExisting).

# Use Class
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

# Use Value


# Factory


# Use exiting 