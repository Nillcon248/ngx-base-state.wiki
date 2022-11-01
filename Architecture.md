# Logical Layers

### Global States

**Should be used by a chain of logical layers (via services):**

State -> Service -> Smart Component

### Local States

**Might be used in smart components directly to avoid over-engineering:**

State -> [Service: Optional] -> Smart Component

## Example of Global States usage

**UserState -> [inject] UserService -> [inject] UserComponent**

*user.state.ts*
``` typescript
import { ObjectState, NgxState } from 'ngx-base-state';

@NgxState()
@Injectable({
    providedIn: 'root'
})
class UserState extends ObjectState<User> {}
```

*user.service.ts*
``` typescript
import { User } from '../interfaces';
import { UserApi } from '../api';
import { UserState } from '../states';

// IMPORTANT: Work with states only via "Service" layer.
@Injectable({
    providedIn: 'root'
})
export class UserService {
    // Share data for components.
    public readonly data$ = this.userState.data$;

    constructor(
        private readonly userApi: UserApi,
        private readonly userState: UserState
    ) {}

    // Make your methods with business logic, which might affect states.
    // Return Observable. Components can process result by subscribing (complete/next/error).
    public update(): Observable<User> {
        return this.userApi.getCurrent()
            .pipe(
                tap((user) => this.userState.set(user))
            );
    }
}
```

*user.component.ts*
``` typescript
import { ToastService } from '@my-library';
import { UserService } from '@features/user';

// IMPORTANT: Don't inject States directly to components!
// Only services with business logic should know how to affect your states.
@Component({
    selector: 'smart-user',
    template: '{{ user$ | async | json }}'
})
class UserComponent implements OnInit {
    // Here is data from our state.
    public readonly user$ = this.userService.data$;

    constructor(
        private readonly userService: UserService,
        private readonly toastService: ToastService
    ) {}

    public ngOnInit(): void {
        this.updateUser();
    }

    // Run some services business logic from the smart component
    private updateUser(): void {
        this.userService.update()
            .pipe(
                catchError(() => this.showErrorToastAboutUserUpdatingError())
            )
            .subscribe();
    }

    // This is task of specific smart components to show UI staff, like: toasts, dialogs, bottomSheets etc...
    private showErrorToastAboutUserUpdatingError(): Observable<unknown> {
        return this.toastService.createError(`Can't update user!`);
    }
}
```

## Example of Local States usage

**SearchStringState -> [inject] SearchComponent**

*search-string.state.ts*
``` typescript
import { Injectable } from '@angular/core';
import { NgxState, PrimitiveState } from 'ngx-base-state';

@NgxState()
@Injectable()
export class SearchStringState extends PrimitiveState<string> {}
```

*search.component.ts*
``` typescript
import { ChangeDetectionStrategy, Component, ElementRef, ViewChild } from '@angular/core';
import { SearchStringState } from './states';

@Component({
    selector: 'app-video-search',
    templateUrl: './search.component.html',
    styleUrls: ['./search.component.scss'],
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers: [
        SearchStringState
    ]
})
export class SearchComponent {
    public searchString$ = this.searchStringState.data$;

    @ViewChild('input')
    private readonly inputRef!: ElementRef<HTMLInputElement>;

    constructor(
        private readonly searchStringState: SearchStringState
    ) {}

    public onInput(): void {
        this.searchStringState.set(this.inputRef.nativeElement.value);
    }

    public onClearButtonClick(): void {
        this.searchStringState.clear();
    }
}
```