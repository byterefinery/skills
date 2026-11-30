# Response Helpers

Response helpers communicate router navigations from queries/actions and can carry invalidation hints. They are normally **thrown** rather than returned, so types stay clean and it's explicit that the function ends there.

Signatures (from `src/data/response.ts`):

```ts
export function redirect(url: string, init: number | RouterResponseInit = 302);
export function reload(init: RouterResponseInit = {});
export function json<T>(data: T, init: RouterResponseInit = {});
```

## `redirect(path, options)`

Redirects to the next route:

```js
const getUser = query(() => {
  const user = await api.getCurrentUser();
  if (!user) throw redirect("/login");
  return user;
});
```

## `reload(options)`

Reloads the data on the current page. Options may include `revalidate` keys to invalidate specific cached entries:

```js
const getTodo = query(async (id: number) => {
  const todo = await fetchTodo(id);
  return todo;
}, "todo");

const updateTodo = action(async (todo: Todo) => {
  await updateTodo(todo.id, todo);
  reload({ revalidate: getTodo.keyFor(todo.id) });
});
```

## `json(data, options)`

Respond with a JSON payload plus optional router options (such as `revalidate` keys) for the action response.
