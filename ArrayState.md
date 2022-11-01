# Description

Extend your class from `ArrayState` to store the `array`.

Contains all fields and methods like at `BaseState`, and also:

| Name              | Arguments                   | Description                                                                      |
|:------------------|:----------------------------|:-------------------------------------------------------------------------------- |
| getItemId         | item: T                     | `protected` **method might be overridden, it used for comparing items in array** |
| set               | value: T[]                  | set new array for state                                                          |
| pushItem          | item: T                     | push new item to array                                                           |
| unshiftItem       | item: T                     | unshift item to array                                                            |
| shift             |                             | shift array                                                                      |
| pop               |                             | pop array                                                                        |
| insertItemByIndex | index: number, item: T      | insert item in array by index.                                                   |
| updateItem        | itemToUpdate: T             | update item in array                                                             |
| updateItemByIndex | item: T, index: number      | update item in array by index                                                    |
| concatWith        | array: T[]                  | concat current state with another array                                          |
| removeItem        | item: T                     | remove item from array                                                           |
| removeItemById    | itemId: unknown             | remove item from array by id (define id by overriding `getItemId` method)        |
| removeItemByIndex | index: number               | remove item from array by index                                                  |

## About getItemId method

Use this method to define the unique item's id. This method will be called by the library to compare items in other different methods, like:
**removeItem, removeItemById, updateItem**

# Examples

downloaded-films.state.ts
``` typescript
import { Injectable } from '@angular/core';
import { ArrayState, NgxState } from 'ngx-base-state';
import { DownloadedFilm } from '../interfaces';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class DownloadedFilmsState extends ArrayState<DownloadedFilm> {
    protected override getItemId(film: DownloadedFilm): string {
        return film.kinopoiskId;
    }
}
```

downloaded-films.service.ts
``` typescript
import { Injectable } from '@angular/core';
import { Observable, tap } from 'rxjs';
import { DownloadedFilmsApi } from '../api';
import { DownloadedFilm } from '../interfaces';
import { DownloadedFilmsState } from '../states';

@Injectable({
    providedIn: 'root'
})
export class DownloadedFilmsService {
    public readonly data$ = this.downloadedFilmsState.data$;

    constructor(
        private readonly downloadedFilmsApi: DownloadedFilmsApi,
        private readonly downloadedFilmsState: DownloadedFilmsState
    ) {}

    public updateAllIfAbsent(): Observable<DownloadedFilm[] | null> {
        if (!this.downloadedFilmsState.data) {
            return this.updateAll();
        }

        return this.data$;
    }

    public updateAll(): Observable<DownloadedFilm[]> {
        return this.downloadedFilmsApi.getAll()
            .pipe(
                tap((data) => this.downloadedFilmsState.set(data))
            );
    }

    public delete(kinopoiskId: string): Observable<unknown> {
        return this.downloadedFilmsApi.delete(kinopoiskId)
            .pipe(
                tap(() => this.downloadedFilmsState.removeItemById(kinopoiskId))
            );
    }
}
```