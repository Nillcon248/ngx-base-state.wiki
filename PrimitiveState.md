# Description

Extend your class from `PrimitiveState` to store the: `number`, `string`, `boolean`, `enum`, `type` etc...

Contains all fields and methods like at `BaseState` and currently nothing else.

# Examples

Example of the random local state:

``` typescript
import { Injectable } from '@angular/core';
import { NgxState, PrimitiveState } from 'ngx-base-state';

@NgxState()
@Injectable()
export class SearchStringState extends PrimitiveState<string> {}
```

Example of random global state:

``` typescript
import { Injectable } from '@angular/core';
import { NgxState, PrimitiveState } from 'ngx-base-state';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class UserAuthorizationStatusState extends PrimitiveState<boolean> {}
```
