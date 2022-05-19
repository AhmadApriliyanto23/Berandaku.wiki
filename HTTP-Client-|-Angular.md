#1. app.module.ts<br>
   `import { HttpClientModule } from '@angular/common/http';`<br>
   imports: [<br>
    BrowserModule,<br>
    AppRoutingModule,<br>
    `HttpClientModule`<br>
   ],

#2. Make service<br>
-on terminal comand `ng g service service/user`