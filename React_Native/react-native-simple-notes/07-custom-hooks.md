# Custom Hooks

**What:** a function starting with `use` that reuses stateful logic. State is not shared between callers.

**Rules:** call hooks at the top level, only from components or other hooks.

```ts
function useFetch<T>(url: string) {
  const [data, setData] = useState<T>();
  const [error, setError] = useState<Error>();
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError(undefined);
    fetch(url, { signal: controller.signal })
      .then(r => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json(); })
      .then(setData)
      .catch(e => { if (!controller.signal.aborted) setError(e); })
      .finally(() => { if (!controller.signal.aborted) setLoading(false); });
    return () => controller.abort();
  }, [url]);

  return { data, error, loading };
}
```
**Other ideas:** `useAuth` (read from context), `useForm` (values and errors).

**Hook vs utility:** uses React state or effects, make it a hook. Pure calculation, make it a normal function.
