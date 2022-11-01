# State management
ngx-base-state is the library that helps you to work with states as easily as it possible.

This is NO-REDUX state management based on RxJS BehaviorSubject.

You don't need to create a boilerplate and think about what is: action, reducer, selector, store, etc...

Need to store some data? Great!

1. Create a new class for your data;
2. Extend from the specific base class of ngx-base-state;
3. Add @NgxState decorator on your class;

DONE!

# Idea
The main idea of this library is remove useless code from class.
Usually, state services violate [DRY pattern](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)  
This library will help to create state in 3 lines.