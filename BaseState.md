# Description

Base class for all kinds of states. You can create your abstract class
based on `BaseState` to store the necessary custom data.

| Name               | Type                       |  Description                                                        |
|:-------------------|:---------------------------|:--------------------------------------------------------------------|
| data$              | Observable<T \| null>      | state data stream                                                   |
| data               | T                          | state data                                                          |
| set                | value: T (generic type)    | set new value for state                                             |
| clear              |                            | clear value in the state                                            |
| restoreInitialData |                            | restore initial data from the constructor.                          |

# Examples

If you want to store something special, you can create your abstract class based on `BaseState`!

For example, you want to create `MapState` to store the `Map` data type.

You can make it like this:

``` typescript
import { Observable, map, shareReplay } from 'rxjs';
import { BaseState, NgxState } from 'ngx-base-state';

/**
 *	@class
 *	@classdes Map state class. Used for save state with Map type.
 */
@NgxState()
export abstract class MapState<TKey, TValue> extends BaseState<Map<TKey, TValue>> {
    public get keys(): TKey[] | null {
        return (this.data) ? [...this.data.keys()] : [];
    }

    public get values(): TValue[] | null {
        return (this.data) ? [...this.data.values()] : [];
    }

    public readonly keys$: Observable<TKey[] | null> = this.data$
        .pipe(
            map(() => this.keys),
            shareReplay(1)
        );

    public readonly values$: Observable<TValue[] | null> = this.data$
        .pipe(
            map(() => this.values),
            shareReplay(1)
        );

    public setItem(key: TKey, value: TValue): void {
        this.data!.set(key, value);
        this.setNewValue(this.data);
    }

    public deleteItem(key: TKey): void {
        this.data!.delete(key);
        this.setNewValue(this.data);
    }

    public clearItems(): void {
        this.set(new Map());
    }

     protected override setNewValue(value: Map<TKey, TValue> | null): void {
        if (value) {
            super.setNewValue(new Map(value));
        } else {
            super.setNewValue(null);
        }
    }

    protected override catchError(error: Error | TypeError, actionName: string): void {
        if (error instanceof TypeError) {
            throw new Error(`\n${this.constructor.name} [${actionName}]: Firstly set Map.\n\n${error.message}`);
	}

	super.catchError(error, actionName);
    }
}
```

Great!

Then you can use your `MapState` like:

``` typescript
import { NgxState } from 'ngx-base-state';
import { MapState } from '@my-path-to-map-state';
import { ProductStatusEnum } from '../enums';

/** Key - ProductId */
@NgxState()
@Injectable({
    providedIn: 'root'
})
export class ProductStatusState extends MapState<number, ProductStatusEnum> {
    constructor() {
        super(new Map());
    }
}
```
