### Lokasi dan Struktur

Semua interface disimpan di `app/interface/`:

```typescript
// app/interface/Kelas.ts
export interface Kelas {
  id: number;
  name: string;
  lecture: string;
  period: string;
  description: string;
  time_start: string;
  time_end: string;
  day: string;
  room: string;
  quota: number;
  student_count: number;
  is_active: boolean;
  // ... field lainnya
}
```

**Konvensi:**
- Satu file per domain/entity
- Export interface dengan nama PascalCase
- Field names sesuai dengan response API (snake_case dari backend)