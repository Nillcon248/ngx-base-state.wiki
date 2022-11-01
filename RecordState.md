# Description

Extend your class from `RecordState` to store the `object` with the `Record` interface.

Store data in `key -> value` format.

Contains all fields and methods like at `BaseState`, and also:

| Name              | Arguments                  | Description                                                         |
|:----------------- |:---------------------------|:--------------------------------------------------------------------|
| keys$             |                            | stream with all keys of your Record object                          |
| keys              |                            | all keys of your Record object                                      |
| values            |                            | all values of your Record object                                      |
| values$           |                            | stream with all values of your Record object                        |
| setItem           | key: TKey, value: TValue   | set item by key into state's object                                 |
| removeItem        | key: TKey                  | remove item by key from state's object                              |
| removeAllItems    |                            | remove all items from state's object                                |

# Examples

bookmarked-videos.state.ts
``` typescript
import { RecordState, NgxState } from 'ngx-base-state';
import { BookmarkEnum } from '../enums';

/** Key - filmId; Value - Array of bookmarks */
@NgxState()
@Injectable({
    providedIn: 'root'
})
export class BookmarkedFilmsState extends RecordState<string, BookmarkEnum[]> {}
```

bookmarked-videos.service.ts
``` typescript
import { Injectable } from '@angular/core';
import { Observable, tap } from 'rxjs';
import { BookmarkEnum } from '../../bookmark';
import { BookmarkedFilmsApi } from '../api';
import { BookmarkedFilmsState } from '../states';

@Injectable({
    providedIn: 'root'
})
export class BookmarkedFilmsService {
    public readonly data$ = this.bookmarkedFilmsState.data$;

    constructor(
        private readonly bookmarkedFilmsApi: BookmarkedFilmsApi,
        private readonly bookmarkedFilmsState: BookmarkedFilmsState
    ) {}

    public updateDictionary(): Observable<Record<string, BookmarkEnum[]>> {
        return this.bookmarkedFilmsApi.getAsDictionary()
            .pipe(
                tap((data) => this.bookmarkedFilmsState.set(data))
            );
    }

    public add(kinopoiskId: string, bookmarkId: BookmarkEnum): Observable<unknown> {
        return this.bookmarkedFilmsApi.add(kinopoiskId, bookmarkId)
            .pipe(
                tap(() => this.bookmarkedFilmsState.add(kinopoiskId, bookmarkId))
            );
    }

    public remove(kinopoiskId: string, bookmarkId: BookmarkEnum): Observable<unknown> {
        return this.bookmarkedFilmsApi.remove(kinopoiskId, bookmarkId)
            .pipe(
                tap(() => this.bookmarkedFilmsState.remove(kinopoiskId, bookmarkId))
            );
    }
}
```
