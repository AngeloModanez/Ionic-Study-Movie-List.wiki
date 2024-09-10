# Enviroment - URL
01. To make it easier, add the code below in environment.ts
```
url: "http://localhost:3000"
```

```typescript
export const environment = {
  production: false,
  url: "http://localhost:3000"
};
```

# HttpClient
02. Add the code below in app.module.ts
```
provideHttpClient(withInterceptorsFromDi())
```

```typescript
@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, IonicModule.forRoot(), AppRoutingModule],
  providers: [{ provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
  provideHttpClient(withInterceptorsFromDi())],
  bootstrap: [AppComponent],
})
```