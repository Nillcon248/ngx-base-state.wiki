# Description

This library doesn't provide meanings like "action", "selector", "reducer" etc... You just create a class and define your fields & methods.

# Examples

## Custom Actions

counter.state.ts
``` typescript
import { Injectable } from '@angular/core';
import { NgxState, PrimitiveState } from 'ngx-base-state';

@NgxState()
@Injectable()
export class CounterState extends PrimitiveState<number> {
    constructor() {
        super(0);
    }

    // This is your custom "Action" which changes state. It will be shown as "action" in the extension when this method will be called somewhere.
    public increment(): void {
        const newData = (this.data! + 1);

        this.set(newData);
    }

    // Same. This is your other custom "action".
    public decrement(): void {
        const newData = (this.data! - 1);

        this.set(newData);
    }
}
```

## Custom Selectors

``` typescript
import { Injectable } from '@angular/core';
import { Observable, map } from 'rxjs';
import { NgxState, ArrayState } from 'ngx-base-state';
import { Product } from '../interfaces';
import { ProductCategoryEnum } from '../enums';

@NgxState()
@Injectable({
    providedIn: 'root'
})
export class ProductsState extends ArrayState<Product> {
    // This is your custom "Selector"
    public readonly allWithDiscount$ = this.data$
        .pipe(
            map((products) => products.filter((product) => product.hasDiscount))
        );

    // This is also your custom "Selector" which receives some parameter
    public getAllByCategory(category: ProductCategoryEnum): Observable<Product[]> {
        return this.data$
            .pipe(
                map((products) => products.filter((product) => (product.category === category)))
            );
    }
}
```