# Load Item Names 
01. Add the code below to the pageName.ts file of the page that should load the item Names
```typescript
export class NamesPage implements OnInit {

  names: Name[] = [];

  constructor(private service: NameService) { }

  ngOnInit() {
    this.loadNames();
  }

  loadNames() {
    this.service.getNames().subscribe({
      next: names => this.names = names
    });
  }
```


***


# Load Item Details
01. Add the code below to the pageName.ts file of the page that should load the item Details
```typescript
export class NameDetailsPage implements OnInit {

  name: Name = {} as Name;

  constructor(private service: NameService,
    private ActivatedRoute: ActivatedRoute) { }

  ngOnInit() {
    const id = this.ActivatedRoute.snapshot.params['id'];

    if (id) {
      this.service.getNameById(id).subscribe({
        next: name=> this.name = name
      })
    }
  }
```