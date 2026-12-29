# State Management and API Architecture

## 1. Introduction

A production app contains different kinds of state. Treating all state as one global object creates unnecessary complexity. Senior developers classify state and choose the smallest suitable owner.

## 2. State categories

| State type | Examples | Suitable owner |
|---|---|---|
| Local UI | Modal open, selected tab | Component state |
| Shared client state | Theme, active session metadata | Context or Redux |
| Server state | Orders, profile, inventory | RTK Query / query cache |
| Persistent offline data | Drafts, cached entities | SQLite |
| Sensitive secrets | Refresh token, key material | Keychain/Keystore |

## 3. Redux Toolkit

Redux Toolkit reduces Redux boilerplate through `configureStore`, `createSlice`, and Immer-powered update logic.

```ts
import {createSlice, PayloadAction} from '@reduxjs/toolkit';

type CartState = {quantity: number};
const initialState: CartState = {quantity: 0};

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    itemAdded(state) {
      state.quantity += 1;
    },
    quantitySet(state, action: PayloadAction<number>) {
      state.quantity = Math.max(0, action.payload);
    },
  },
});

export const {itemAdded, quantitySet} = cartSlice.actions;
export default cartSlice.reducer;
```

The apparent mutation syntax is safely translated into immutable updates by Immer. Do not mutate objects outside the Immer reducer context.

## 4. RTK Query

RTK Query is designed for server state: fetching, caching, request lifecycle, mutation handling, and cache invalidation.

```ts
const ordersApi = createApi({
  reducerPath: 'ordersApi',
  baseQuery: fetchBaseQuery({baseUrl: 'https://api.example.com'}),
  tagTypes: ['Order'],
  endpoints: builder => ({
    getOrders: builder.query<Order[], void>({
      query: () => '/orders',
      providesTags: ['Order'],
    }),
    updateOrder: builder.mutation<Order, Partial<Order> & Pick<Order, 'id'>>({
      query: ({id, ...body}) => ({
        url: `/orders/${id}`,
        method: 'PATCH',
        body,
      }),
      invalidatesTags: ['Order'],
    }),
  }),
});
```

The example omits auth refresh and error normalization for clarity. Add them centrally in `baseQuery` or a wrapper.

## 5. API architecture

A maintainable structure separates:
- API transport/client configuration.
- Endpoint definitions.
- DTO and domain types.
- Feature-level hooks.
- Error normalization.
- Authentication refresh coordination.
- Logging/telemetry with sensitive-data redaction.

Do not put raw `fetch` calls in every screen.

## 6. Error handling

Distinguish:
- Network unavailable / timeout.
- Authentication failure (401).
- Authorization failure (403).
- Validation failure (400/422).
- Not found (404).
- Rate limit (429).
- Server failure (5xx).
- Business-level rejection.

Show user-friendly messages, preserve diagnostic context, and never display raw stack traces or sensitive backend messages.

## 7. Token refresh

Use one refresh operation at a time. Queue or await concurrent requests, replace credentials atomically, retry each original request once, and clear the session on refresh failure. Never let an interceptor recursively refresh its own refresh request.

## 8. Common mistakes

- Putting every server response in Redux slices manually.
- Duplicating server state in multiple stores.
- Using global state for local modal flags.
- Retrying all failures indiscriminately.
- Treating 403 and 401 as identical.
- Logging full request headers.
- Allowing refresh interceptors to loop.

## 9. Interview questions

**Q1. Redux Toolkit vs RTK Query?**  
Redux Toolkit is the general Redux development toolset for client/application state. RTK Query is its data-fetching and caching solution for server state. They complement each other.

**Q2. Where should API data live?**  
Usually in a server-state cache such as RTK Query. Persist only what the product requires, and use SQLite for durable/offline workflows.

**Q3. How do you handle multiple simultaneous 401 responses?**  
Use a single-flight refresh lock or shared promise. Other requests wait for the same refresh result. Retry each request once; if refresh fails, clear credentials and transition to signed-out state.

## 10. Quick revision cheat sheet

- Separate UI, client, server, durable, and secret state.
- Redux Toolkit for shared client state.
- RTK Query for server state.
- SQLite for durable offline data.
- Secure storage for secrets.
- Normalize API errors centrally.
- Refresh tokens with single-flight coordination.
