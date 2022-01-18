Welcome to the `ngx-bang` wiki. This wiki will act as the documentation for the library.

`"bang" (pronoucned: ɓaːŋ˧˧) is the other part of the word "tiểu bang" (pronounced: tiə̰w˧˩˧ ɓaːŋ˧˧) means "state" as in The United States`

## Features
- Push-based
- Both mutability and immutability work
- Utilities that enhance the experience like `effect` and `watch`
- Ability to compute derived states with `derive`
- Automatic clean up listeners on state changes

## TL;DR

There are two approaches: Component and Component Provider

### Component

- Use `state()` to create your Component's state with a `Proxy`
- Use `snapshot()` to read the state from `Proxy`
- Use `effect()` to invoke and clean up side-effects on state changes.
- Wrap your template with `*stateful` directive to make the `Proxy` aware of Change Detection and Component life-cycle.
- **RULE OF THUMB: Read from `snapshot`, write to `state`**

```ts
interface CounterState {
    count: number;
    incrementCount: number;
    decrementCount: number;
}

@Component({
    template: `
        <ng-container *stateful="state; let snapshot">
            <button (click)="onDecrement()">-</button>
            <p>{{snapshot.count}}</p>
            <button (click)="onIncrement()">+</button>
            <p>You have clicked increment: {{snapshot.incrementCount}}</p>
            <p>You have clicked decrement: {{snapshot.decrementCount}}</p>
        </ng-container>
    `
})
export class CounterComponent implements OnInit {
    state = state<CounterState>({count: 0, incrementCount: 0, decrementCount: 0});
    
    ngOnInit() {
        effect(this.state, ['count'], () => {
            // execute some side-effect when "count" changes
            const sub = interval(1000)
                .pipe(map(tick => tick + 1))
                .subscribe((tick) => {
                    console.log(`It has been ${tick}s since the last time you changed "count"`);
                });
            return () => {
                // clean up side-effect with the previous "count" value
                // clean up function is invoked the last time when Component's destroyed
                sub.unsubscribe();
            }
        });
    }
    
    onIncrement() {
        const { count, incrementCount } = snapshot(this.state);
        this.state.count = count + 1;
        this.state.incrementCount = incrementCount + 1;
    }
    
    onDecrement() {
        const { count, decrementCount } = snapshot(this.state);
        this.state.count = count - 1;
        this.state.decrementCount = decrementCount + 1;
    }
}
```

### Component Provider

- Have your `Injectable` extending `State<TState>`
- Different from **Component** approach, inject `ChangeDetectorRef` then call `super(cdr, initialState)` to initialize the state
- Provide the `Injectable` in the component's `providers` array
- Inject the `Injectable` in the component to use

```ts
interface CounterState {
    count: number;
    incrementCount: number;
    decrementCount: number;
}

@Injectable()
export class CounterStore extends State<CounterState> {
    constructor(cdr: ChangeDetectorRef) {
        super(cdr, {count: 0, incrementCount: 0, decrementCount: 0});
    }

    setupInterval() {
        effect(this.state, ['count'], () => {
            // execute some side-effect when "count" changes
            const sub = interval(1000)
                .pipe(map(tick => tick + 1))
                .subscribe((tick) => {
                    console.log(`It has been ${tick}s since the last time you changed "count"`);
                });
            return () => {
                // clean up side-effect with the previous "count" value
                // clean up function is invoked the last time when Component's destroyed
                sub.unsubscribe();
            }
        });
    }

    increment() {
        this.state.count = this.snapshot.count + 1;
        this.state.incrementCount = this.snapshot.incrementCount + 1;
    }

    decrement() {
        this.state.count = this.snapshot.count - 1;
        this.state.decrementCount = this.snapshot.decrementCount + 1;
    }
}

@Component({
    template: `
        <!-- no stateful directive needed -->
        <button (click)="onDecrement()">-</button>
        <p>{{snapshot.count}}</p>
        <button (click)="onIncrement()">+</button>
        <p>You have clicked increment: {{snapshot.incrementCount}}</p>
        <p>You have clicked decrement: {{snapshot.decrementCount}}</p>
    `,
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers: [TodoStore]
})
export class CounterComponent implements OnInit {

    constructor(public store: TodoStore) {
    }

    ngOnInit() {
        this.store.setupInterval();
    }

    onIncrement() {
        this.store.increment();
    }

    onDecrement() {
        this.store.decrement();
    }
}
```

## Usages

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

This simple `CounterComponent` works as intended with plain TypeScript by using Class's properties. 

