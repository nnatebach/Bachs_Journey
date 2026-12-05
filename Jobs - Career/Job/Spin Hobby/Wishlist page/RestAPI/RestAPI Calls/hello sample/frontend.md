**1. Create `helloApi.ts`** next to `glossaryApi.ts`

```ts
import { api } from "../../lib/api";

/** `GET /hello`: returns a message from the server. */
export async function fetchHello(): Promise<string> {
  const res = await api<{ success: true; message: string }>("/hello");
  return res.message;
}
```

**2. Create `Hello.tsx`** next to `Glossary.tsx`

```tsx
import { useCallback, useEffect, useState } from "react";
import { fetchHello } from "./helloApi";

export default function Hello() {
  const [message, setMessage] = useState<string | null>(null);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(() => {
    setError(null);
    fetchHello()
      .then((m) => {
        console.log("response from server:", m);
        setMessage(m);
      })
      .catch((e: unknown) =>
        setError(e instanceof Error ? e.message : "Request failed.")
      );
  }, []);

  useEffect(load, [load]);

  return (
    <main>
      <h1>REST API sample</h1>
      {error ? <p>Error: {error}</p> : <p>{message ?? "Loading..."}</p>}
    </main>
  );
}
```

**3. Edit the router** (the file where `/glossary` is registered). Add the import and a route in the same style as the glossary one:

```tsx
import Hello from "./pages/hello/Hello"; // adjust the path to where you put it

<Route path="/hello" element={<Hello />} />
```

### If `access.ts` or `lib/api.ts` is missing on staging

- **Server:** delete the `Access` import line and the `@Access('public')` line from `hello.controller.ts`.
- **Front end:** in `helloApi.ts`, replace the `api` import and call with:

```ts
export async function fetchHello(): Promise<string> {
  const res = await fetch("http://localhost:3000/hello"); // use your server's real port
  const data = await res.json();
  return data.message;
}
```