Buat file `.env.local` di root project:

```bash
NEXT_PUBLIC_API_URL_BENGKEL_KODING=https://api.example.com
```

Akses di kode:

```typescript
const API_URL = process.env.NEXT_PUBLIC_API_URL_BENGKEL_KODING || "";
```

**Catatan:** Prefix `NEXT_PUBLIC_` diperlukan untuk variabel yang diakses di client-side.