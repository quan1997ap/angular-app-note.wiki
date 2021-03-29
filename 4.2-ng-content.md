1. Use

### exam1.component.html
```
<app-footer>
   Footer of component 1
</app-footer>
```

### footer.component.html
```
<div>
   <ng-content></ng-content>
   This is footer
</div>
```

### home.component.html
```
<app-exam1></app-exam1>
<app-footer>
   <button (click)="submitAllData()">Submit</button>
</app-footer>
```

### result
```
    Footer of component 1
    This is footer
```

