Extend your class from `ObjectState` to store the `object`.

Contains all fields and methods like at `BaseState`, and also:

| Name              | Arguments                  | Description                                                         |
|:----------------- |:---------------------------|:--------------------------------------------------------------------|
| updateWithPartial | value: Partial\<T\>        | update state by merging current state with new partial object       |

Examples of usage:

``` typescript
import { ObjectState, NgxState } from 'ngx-base-state';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class UserState extends ObjectState<User> {}
```

``` typescript
import { ObjectState, NgxState } from 'ngx-base-state';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class DownloadedFilmFiltersState extends ObjectState<Filters> {
    constructor() {
        super({
            query: '',
            year: '',
            page: '1',
            limit: '30'
        });
    }
}
```
