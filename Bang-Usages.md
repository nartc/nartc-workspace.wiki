`ngx-bang` has two different workflows for two different state management strategies:
- Component
- Component Provider

### Component

Before we get into `ngx-bang`, let's take a look at the following component:

```ts
@Component({
   template: `
    <button (click)="onDecrement()">-</button>
    <p>{{count}}</p>
    <button (click)="onIncrement()">+</button>
    <p>You have clicked increment: {{incrementCount}}</p>
    <p>You have clicked decrement: {{decrementCount}}</p>
   `,
    changeDetection: ChangeDetectionStategy.OnPush
})
export class CounterComponet {
    count = 0;
    incrementCount = 0;
    decrementCount = 0;
    
    onIncrement() {
        this.count += 1;
        this.incrementCount += 1;
    }
    
    onDecrement() {
        this.count -= 1;
        this.decrementCount += 1;
    }
}
```

This simple `CounterComponent` works as plain TypeScript by using Class's properties. Now let's add a requirement: "_Logging to Console how many seconds have passed since the last time `count` changes?_". Managing states with Class properties becomes tricky when you add some "Observability" requirements. If you're familiar with Angular, you might do something like the following:

```ts
@Component({
   template: `
    <button (click)="onDecrement()">-</button>
    <!--   👇 use the Observable with async pipe -->
    <p>{{count$ | async}}</p>
    <button (click)="onIncrement()">+</button>
    <p>You have clicked increment: {{incrementCount}}</p>
    <p>You have clicked decrement: {{decrementCount}}</p>
   `,
    changeDetection: ChangeDetectionStategy.OnPush
})
export class CounterComponet {
    // 👇 no longer a primitive value
    // count = 0;
    //                 👇 count is now a BehaviorSubject (from rxjs) that you can observe for changes
    private readonly $count = new BehaviorSubject(0);
    //         👇 create a readonly-Observable from BehaviorSubject
    readonly count$ = this.$count.asObservable();
    //         👇 declare a Subscription to hold "$count" value listener
    private countSubscription?: Subscription;

    incrementCount = 0;
    decrementCount = 0;

    ngOnInit() {
        this.countSubscription = this.count$.pipe(
            // 👇 introduce "hard" RxJs operator (read more about switchMap on RxJs https://rxjs.dev)
            switchMap(() => interval(1000).pipe(map(tick => tick + 1)))
        ).subscribe((seconds) => {
            console.log(`It has been ${seconds}s since the last time you changed "count"`);
        });
    }

    ngOnDestroy() {
        //     👇 clean up subscription on destroy
        this.countSubscription?.unsubscribe();
    }
    
    onIncrement() {
        // this.count += 1;
        //           👇 updating the BehaviorSubject value
        this.$count.next(this.$count.getValue() + 1);
        this.incrementCount += 1;
    }
    
    onDecrement() {
        // this.count -= 1;
        //           👇 updating the BehaviorSubject value
        this.$count.next(this.$count.getValue() - 1);
        this.decrementCount += 1;
    }
}
```

You can see that the code has become a lot more complex with just one small requirement, and the crux of this requirement is all about "listen for `count` changes". RxJS is a powerful library, and sometimes it is needed for complex Asynchronous flows, but "_Great power comes great responsibilities_".

Let's see how `ngx-bang` can help.

```diff
import { state, snapshot, effect } from 'ngx-bang';

@Component({
   template: `
      <!-- we'll get back to the template later -->
   `,
    changeDetection: ChangeDetectionStategy.OnPush
})
export class CounterComponet {
-    private readonly $count = new BehaviorSubject(0);
-    readonly count$ = this.$count.asObservable();
-    private countSubscription?: Subscription;
-
-    incrementCount = 0;
-    decrementCount = 0;
+    state = state({count: 0, incrementCount: 0, decrementCount: 0})

+   /* we'll get back to this later
    ngOnInit() {
        this.countSubscription = this.count$.pipe(
            switchMap(() => interval(1000).pipe(map(tick => tick + 1)))
        ).subscribe((seconds) => {
            console.log(`It has been ${seconds}s since the last time you changed "count"`);
        });
    }

    ngOnDestroy() {
        this.countSubscription?.unsubscribe();
-   }
+   } */

    onIncrement() {
-        this.$count.next(this.$count.getValue() + 1);
-        this.incrementCount += 1;
+        const { count, incrementCount } = snapshot(this.state);
+        this.state.count = count + 1;
+        this.state.incrementCount = incrementCount + 1;
    }
    
    onDecrement() {
-        this.$count.next(this.$count.getValue() - 1);
-        this.decrementCount += 1;
+        const { count, decrementCount } = snapshot(this.state);
+        this.state.count = count - 1;
+        this.state.decrementCount = decrementCount + 1;
    }
}
```
