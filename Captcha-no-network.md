https://stackblitz.com/edit/bins-captcha-demo?file=src%2Fapp%2Fcaptcha%2Fcaptcha.component.ts

### Use

```
<ngx-captcha [config]="captchaConfig" ></ngx-captcha>


  name = '@binssoft/ngx-captcha';
  captchaStatus:any = '';
  
  captchaConfig:any = {
    type:1, 
    length:6, 
    cssClass:'custom',
    back: {
     stroke:"#2F9688",
     solid:"#f2efd2"
    } , 
    font:{
      color:"#000000", 
      size:"35px"
    }
  };

  constructor(private captchaService:NgxCaptchaService) {
    this.captchaService.captchStatus.subscribe((status)=>{
      this.captchaStatus = status;
      if (status == false) {
          alert("Opps!\nCaptcha mismatch")
      } else if (status == true)  {
          alert("Success!\nYou are right")
      }
    });
  }

```


### captcha.html
```
<div class="captcha-container {{ config.cssClass }}">
  <canvas id="captcahCanvas" width="316" height="80"></canvas>
  <div class="captcha-actions">
    <input type="text" [(ngModel)]="captch_input" />
    <input type="button" value="Check" (click)="checkCaptcha()" />
    <a href="javascript:void(0)" class="cpt-btn" (click)="playCaptcha()">🔈</a>
    <a
      href="javascript:void(0)"
      class="cpt-btn reload"
      (click)="createCaptcha()"
      >&#x21bb;</a
    >
  </div>
  <div class="powered-by">powered by BinsSoft</div>
</div>
```

### captcha.scss
```
.captcha-container {
  width:315px;
  box-shadow: 1px 1px 1px 0px #CCC;
}


.captcha-actions input[type=text] {
 padding:5px;
 border:1px solid #CCC;
 border-radius: 10px 0 0 10px;
 outline: none;
}
.captcha-actions input[type=button] {
 outline: none;
 padding:6px;
 border:none;
 background: #CCC;
 border-radius: 0 10px 10px 0 ;
}
.captcha-actions a {
  padding:10px;
  cursor: pointer;
  font-size: 15px;
  font-weight:bold;
  text-decoration: none;
  color:#222;
}

.captcha-container .powered-by {
  font-size:11px;
  font-family: Arial;
  color:#CCC;
  padding:5px;
  display: block !important;
}

```

### captcha.ts
```
import {
  Component,
  OnInit,
  OnChanges,
  Input,
  Output,
  EventEmitter
} from "@angular/core";
import {CaptchaService} from './captcha.service';
@Component({
  selector: "app-captcha",
  templateUrl: "./captcha.component.html",
  styleUrls: ["./captcha.component.css"],
})
export class CaptchaComponent implements OnChanges {
  @Input("config") config: any = {};
  @Output() captchaCode = new EventEmitter();
  captch_input:any = null;
  code: any = null;
  resultCode:any = null;
  constructor(private captchService:CaptchaService){}
  ngOnChanges() {
    if (this.config) {
      if (!this.config.font || !this.config.font.size) {
        this.config["font"]["size"] = "40px";
      }
      if (!this.config.font || !this.config.font.family) {
        this.config["font"]["family"] = "Arial";
      }
      if (!this.config.strokeColor) {
        this.config["strokeColor"] = "#f20c6c";
      }
      if (!this.config.length) {
        this.config["length"] = 6;
      }
      if (!this.config.cssClass) {
        this.config["cssClass"] = '';
      }

      if (!this.config.type) {
        this.config["type"] = 1;
      }
      
      if (!this.config.back || !this.config.back.stroke) {
        this.config["back"]["stroke"] = "";
      }
      if (!this.config.back || !this.config.back.solid) {
        this.config["back"]["solid"] = "#f2efd2";
      }

      this.createCaptcha();
    }
  }
  createCaptcha() {

    switch(this.config.type) {
      case 1: // only alpha numaric degits to type
  
      let char =
      Math.random()
        .toString(24)
        .substring(2, this.config.length) +
      Math.random()
        .toString(24)
        .substring(2, 4);
      this.code = this.resultCode = char.toUpperCase();
      break;
      case 2: // solve the calculation 
      let num1 = Math.floor(Math.random() * 99);
      let num2 = Math.floor(Math.random() * 9);
      let operators = ['+','-'];
      let operator = operators[(Math.floor(Math.random() * operators.length))];
      this.code =  num1+operator+num2+'=?';
      this.resultCode = (operator == '+')? (num1+num2):(num1-num2);
      break;
    }
    

    setTimeout(() => {
      let captcahCanvas: any = document.getElementById("captcahCanvas");
      var ctx = captcahCanvas.getContext("2d");
      ctx.fillStyle = this.config.back.solid;
      ctx.fillRect(0, 0, captcahCanvas.width, captcahCanvas.height);

      ctx.beginPath();

      captcahCanvas.style.letterSpacing = 15 + "px";
      ctx.font = this.config.font.size + " " + this.config.font.family;
      ctx.fillStyle = this.config.font.color;
      ctx.textBaseline = "middle";
      ctx.fillText(this.code, 40, 50);
      if (this.config.back.stroke) {
        ctx.strokeStyle = this.config.back.stroke;
        for (var i = 0; i < 150; i++) {
          ctx.moveTo(Math.random() * 300, Math.random() * 300);
          ctx.lineTo(Math.random() * 300, Math.random() * 300);
        }
        ctx.stroke();
      }
       
    }, 100);
  }

  playCaptcha() {
    var msg = new SpeechSynthesisUtterance(this.code.split('').join(' '));
    msg.pitch = 0.1;
    window.speechSynthesis.speak(msg);
  }

  checkCaptcha() {
    if (this.captch_input != this.resultCode) {
      this.captchService.setCaptchaStatus(false);
      
    } else  {
      this.captchService.setCaptchaStatus(true);
    }
  }
}

```
