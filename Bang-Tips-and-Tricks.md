### Work with Array

`ngx-bang` works with both mutability and immutability. If you prefer to use mutability approach, you should build your APIs in a way that work with Index rather than a Unique ID

```ts
@Component({
    template: `
        <todo-list 
            [todos]="snapshot.todos" 
            (toggleComplete)="onToggle($event)"
        ></todo-list>
    `
})
export class TodoComponent {
    state = state<{todos: Todo[]}>({todos: []});
    
    //        👇 use index here instead of some unique ID
    onToggle(index: number) {
        this.state.todos[index].completed = !snapshot(this.state).todos[index].completed
    }
}
```

### Composing and Split States

You can split `StateProxy` from an original `StateProxy`

```ts
interface State {
    products: Product[];
    selectedProducts: Record<string, Product>;
}

const state = state<ProductState>({ 
    products: [],
    selectedProducts: {}
});

const productsState = state.products; // StateProxy<Product>[];
const selectedProductsState = state.selectedProducts; // StateProxy<Record<string, Product>>;
```

You can also combine them

```ts
interface ProductState {
    products: Product[];
    selectedProducts: Record<string, Product>;
}

const productsState = state<ProductState['products']>([]);
const selectedProductsState = state<ProductState['selectedProducts']>({});

const state = state({
    products: productsState as ProductState['products'], 
    selectedProducts: selectedProductsState as ProductState['selectedProducts']
});
```

### Resetting states

Sometimes you would like to reset the `StateProxy` to its initial state. This is not straightforward because `StateProxy` needs to be reconstructed in the case of reset.

It is best to create a utility function with some `cloneDeep` logic.

```ts
const initialObj = {
  text: 'hello',
  arr: [1, 2, 3],
  obj: { a: 'b' },
}

const state = state(initialObj);

const reset = () => {
  const resetObj = _.cloneDeep(initialObj);
  Object.keys(resetObj).forEach((key) => {
    state[key] = resetObj[key]
  });
}
```
