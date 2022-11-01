# Description

Extend your class from `ObjectState` to store the `object`.

Contains all fields and methods like at `BaseState`, and also:

| Name              | Arguments                  | Description                                                         |
|:----------------- |:---------------------------|:--------------------------------------------------------------------|
| updateWithPartial | value: Partial\<T\>        | update state by merging current state with new partial object       |

# Examples

user.state.ts
``` typescript
import { ObjectState, NgxState } from 'ngx-base-state';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class UserState extends ObjectState<User> {}
```

downloaded-film-filters.state.ts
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

Usage on the service level:

downloaded-film-filters.service.ts
``` typescript
@Injectable({
    providedIn: 'root'
})
export class DownloadedFilmFiltersService {
    public readonly data$ = this.downloadedFilmFiltersState.data$;

    constructor(
        private readonly downloadedFilmFiltersState: DownloadedFilmFiltersState
    ) {}

    public update(filters: Partial<Filters>): void {
        this.downloadedFilmFiltersState.updateWithPartial(filters);
    }
}
```
