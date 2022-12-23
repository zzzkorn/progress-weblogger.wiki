Переходим в папку

```bash
cd frontend/ng-prj
```

Создание нового модуля:
```bash
 ng g m message 
```
Создание компонента внутри модуля:
```bash
ng g c message/list
```
Получаем структуру:

<img width="316" alt="image" src="https://user-images.githubusercontent.com/57369109/209396896-4dff73b6-1636-430d-9b03-bc37990550b5.png">

В файле `frontend/ng-prj/src/app/api.service.ts` добавляем функцию которая запрашивает данные с бэка. Урл можно узнать из свагера.
```js
export class ApiService {

  constructor(private http: HttpClient) { }
  
  ..........
  
  getMessageList(params: any) {
    if (params.hasOwnProperty('device')) {
      return this.http.get(
        `${environment.backendUrl}v1/logger/messages/?device=${params.device}`
      );
    }
    return this.http.get(`${environment.backendUrl}v1/logger/messages/`);
  }
}
```

В файле `frontend/ng-prj/src/app/app-routing.module.ts` добавляем новый роут:

```js
const routes: Routes = [

  ........................
  
  {
    path: 'messages',
    loadChildren: () => import('./message/message.module').then((x) => x.MessageModule),
  },
];
```

Теперь на сервере фронта по урлу `http://localhost:4200/messages` будет вызываться `MessageModule`

В файле `frontend/ng-prj/src/app/message/message.module.ts` прописываем новые урлы:

```js
import { ListComponent } from './list/list.component';

const routes: Routes = [
  {
    path: '',
    component: ListComponent,
  },
  {
    path: 'device/:deviceId',
    component: ListComponent,
  },
];
```
т е по урлам 
```
http://localhost:4200/messages
http://localhost:4200/messages/device/26
```

будет вызываться компонент `frontend/ng-prj/src/app/message/list/list.component.ts`

```js
import { ApiService } from './../../api.service';

export class ListComponent implements OnInit {
  constructor(private apiService: ApiService, private route: ActivatedRoute) {
    this.route.params.subscribe((params) => {
      if (params.hasOwnProperty('deviceId')) {
        this.getMessageList({ device: params['deviceId'] });
      } else {
        this.getMessageList({});
      }
    });
  }

  ngOnInit(): void {}

  messageList = { results: [] };

  getMessageList(params: any) {
    this.apiService.getMessageList(params).subscribe((res: any) => {
      this.messageList = res;
    });
  }
}
```

Соответственно запросы к бэкэнду будут

```
/v1/logger/devices/
/v1/logger/messages/?device=29
```
В файле `frontend/ng-prj/src/app/message/list/list.component.html` будет доступ к переменной `messageList`:

```html
<mat-list *ngFor="let message of messageList.results">
    <mat-list-item class="message">
    <span matListItemLine>{{ message["timestamp"] }}</span>
    <span matListItemLine>{{ message["data"] }}</span>
    </mat-list-item>
</mat-list>
```