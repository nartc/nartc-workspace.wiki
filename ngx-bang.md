Welcome to the `ngx-bang` wiki. This wiki will act as the documentation for the library.

## Features
- Push-based
- Both mutability and immutability work
- Utilities that enhance the experience like `effect` and `watch`
- Ability to compute derived states with `derive`
- Automatic clean up listeners on state changes

## Usages

`ngx-bang` has two different workflows for two different state management strategies:
- Component
- Component Provider

### Component

Before we get into `ngx-bang`, let's take a look at the following component:

```ts
@Component({
   template: ``
})
export class CounterComponet {}
```

