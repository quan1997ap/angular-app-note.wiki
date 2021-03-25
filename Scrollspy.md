### scroll-spy.directive.ts
```
import { Directive, Input, EventEmitter, Output, ElementRef, HostListener } from '@angular/core';

@Directive({
    selector: '[scrollSpy]'
})
export class ScrollSpyDirective {
    /*
      params:
      [required] scrollOn: string =  'currentElement' | 'body' => bắt sự kiện scroll trên div chứa directive, hoặc body. Hiện tại support trên body
      [required] scrollSpySectionId: id của thẻ chứa nội dung scroll ( không phụ thuộc vào tham số  scrollOn )
      [required] tagIDList: danh sách id của section. Dựa vào danh sách này để check đã scroll đế item nào
    */
    @Input() public scrollOn: string = 'body';
    @Input() public scrollSpySectionId: string = '';
    @Input() public tagIDList: string[] = [];
    @Output() public sectionChange = new EventEmitter<string>();
    timeOutScoll: any;

    private currentSection: string;

    constructor(private _el: ElementRef) { }

    @HostListener('scroll', ['$event'])
    onScroll(event: any) {
        if (this.scrollOn === 'currentElement') {

        }
    }

    @HostListener("window:scroll", ['$event'])
    onWindowScroll(event: any) {
        if (this.scrollOn === 'body') {
            const scrollTop = window.pageYOffset; // vị trí của thanh scroll
            const parentOffset = document.getElementById(this.scrollSpySectionId).offsetTop;
            // check elementID match currentSection => change currentSection => emitvalue
            let currentSection: string;
            const elementChecks: any = this.tagIDList.map(tagId => document.getElementById(tagId));
            elementChecks.forEach(element => {
                if (element && element.offsetTop !== undefined && ((element.offsetTop - parentOffset) <= scrollTop)) {
                    currentSection = element.id;
                }
            });
            if (currentSection !== this.currentSection) {
                this.currentSection = currentSection;
                this.sectionChange.emit(this.currentSection);
            }
        }
    }

    ngOnChanges(changes): void {
      if(changes && changes.tagIDList && changes.tagIDList.currentValue && changes.tagIDList.currentValue.length){
        this.tagIDList = this.tagIDList.flat();
      }
        
    }

}

```

### scroll-spy.module.ts 

```
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ScrollSpyDirective } from './scroll-spy.directive';
import { ScrollSpyService } from './scroll-spy.service';

@NgModule({
    imports: [
        CommonModule,
    ],
    declarations: [
        ScrollSpyDirective
    ],
    exports: [
        ScrollSpyDirective
    ],
    providers: [
        ScrollSpyService
    ],
})
export class ScrollSpyModule { }

```

### scroll-spy.service.ts
```
import { Injectable } from '@angular/core';
import { MatTabChangeEvent } from '@angular/material/tabs';

@Injectable({
  providedIn: 'root'
})
export class ScrollSpyService {
  tabSelectedIndex = 0;

  public currentSection = '';
  constructor(
  ) {
  }

  setCurrentTabEvent($event: MatTabChangeEvent) {
    window.scrollTo(0, 0);
    this.tabSelectedIndex = $event.index;
  }

  setCurrentTabIndex(tabIndex) {
    this.tabSelectedIndex = tabIndex;
  }

  onSectionChange(sectionId: string) {
    this.currentSection = sectionId;
  }

  scrollTo(sectionId) {
    this.currentSection = sectionId;
    const element = document.getElementById(sectionId);
    const offsetHeader = document.querySelector('#app-header')['offsetHeight']; // header-height
    const bodyRect = document.body.getBoundingClientRect().top;
    const elementRect = element.getBoundingClientRect().top;
    let elementPosition = elementRect - bodyRect - offsetHeader;
    if (document.querySelector('#fixed-tab')) {
      const offsetFixedTabHeader = document.querySelector('#fixed-tab')['offsetHeight']; // header-height
      elementPosition = elementPosition - offsetFixedTabHeader;
    }
    window.scrollTo({
      top: elementPosition,
      behavior: 'smooth'
    });
  }

  getCurrentSection() {
    return this.currentSection;
  }

  setCurrentSection(section) {
    this.currentSection = section;
  }

}

```
