### Checklist Menambah Fitur

#### 1. Buat Interface (jika perlu)

```typescript
// app/interface/NewFeature.ts
export interface NewFeature {
  id: number;
  name: string;
  // ...
}
```

#### 2. Buat API Service

```typescript
// app/api/newFeature.ts
import { AxiosResponse } from "axios";
import { createRequest, createPostRequest } from "./request";

export const getNewFeatureList = async (): Promise<AxiosResponse> =>
  createRequest(`/api/v1/new-feature`);

export const createNewFeature = async (data: any): Promise<AxiosResponse> =>
  createPostRequest(`/api/v1/new-feature`, data);
```

#### 3. Buat Komponen React

```typescript
// app/(dashboard)/dashboard/new-feature/page.tsx
"use client";
import { useEffect, useState } from "react";
import { getNewFeatureList } from "@/app/api/newFeature";

const NewFeaturePage = () => {
  const [data, setData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await getNewFeatureList();
        setData(response.data);
      } catch (error) {
        setError(error.message);
      }
      setIsLoading(false);
    };
    fetchData();
  }, []);

  if (isLoading) return <div>Loading...</div>;
  if (error) return <p>{error}</p>;

  return (
    <div>
      {/* Render data */}
    </div>
  );
};

export default NewFeaturePage;
```

#### 4. Routing

Next.js App Router menggunakan file-based routing:
- `app/(dashboard)/dashboard/new-feature/page.tsx` → `/dashboard/new-feature`
- Dynamic route: `app/kursus/[id]/page.tsx` → `/kursus/123`
- Route groups (tidak muncul di URL): `app/(auth)/masuk/page.tsx` → `/masuk`