# GetName
```typescript
getNames(): Observable<Name[]> {
    return this.http.get<name[]>(`${environment.url}/names`);
  }
```
# GetById
```typescript
getNameById(id: number | string): Observable<Name> {
    return this.http.get<Name>(`${environment.url}/names/${id}`)
  }
```