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

