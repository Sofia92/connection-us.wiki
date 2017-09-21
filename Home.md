# Connection-us API


---
## Router

``` javascript
{
  path: '',
  children: [
    {path: '', redirectTo: 'chat-lists', pathMatch: 'full'},
    {path: 'chat-lists', component: ChatListsComponent},
    {path: 'friends', component: FriendsComponent},
    {path: 'user-setting', component: UserSettingComponent}
  ]
},
{
  path: 'register', component: RegisterComponent
},
{
  path: 'login', component: LoginComponent
}
```

## API





