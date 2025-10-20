### Access Token Management

Token disimpan di cookies menggunakan `js-cookie`:

```typescript
import Cookies from "js-cookie";

// Set token (biasanya setelah login)
Cookies.set("access_token", token);

// Get token (otomatis di request.ts)
const access_token = Cookies.get("access_token");

// Remove token (logout)
Cookies.remove("access_token");
```

**Catatan:** Semua request functions di `request.ts` otomatis mengambil dan menambahkan token ke header:

```typescript
const config = { 
  headers: { Authorization: `Bearer ${access_token}` } 
};
```