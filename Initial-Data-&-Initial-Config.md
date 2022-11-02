# Description

You can set the initial data for your state.

You can set the initial configuration for your state.

# Examples

``` typescript
import { Injectable } from '@angular/core';
import { NgxState, PrimitiveState } from 'ngx-base-state';
import { Video } from '@features/video';

@NgxState()
@Injectable()
export class SelectedTabIndexState extends PrimitiveState<number> {
    // First parameter: initial data; Second parameter: initial config;
    constructor(0, { context: 'applications page' }) {}
}
```

## What is "Initial Config"?

Right now initial config contains one parameter: "context".

Context - additional description of your state which will show in ngx-base-state DevTools near the name of your state.

![context in extension](https://user-images.githubusercontent.com/28815991/199286295-a523fbc3-642f-474e-8c40-43c1ef5fb87e.png)
