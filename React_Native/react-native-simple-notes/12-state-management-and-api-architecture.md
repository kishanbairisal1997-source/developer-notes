# State Management and API Architecture

| State | Where |
|---|---|
| One component | `useState` |
| App-wide client state | Redux Toolkit |
| Server data | RTK Query |

```ts
export const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: 'https://api.example.com/' }),
  tagTypes: ['Cart'],
  endpoints: build => ({
    getCart: build.query<Cart, void>({ query: () => 'cart', providesTags: ['Cart'] }),
    addItem: build.mutation<void, string>({
      query: id => ({ url: 'cart', method: 'POST', body: { id } }),
      invalidatesTags: ['Cart'],
    }),
  }),
});
```
**Layers:** screen, hook, API service, server.

**Errors:** handle network, 401 (refresh once, then log out), validation and server errors separately.

**Mistake:** copying server data into many slices.
