### 1. Naming Convention

**File dan Folder:**
- Komponen React: `PascalCase.tsx` (contoh: `StudentClassroomGrades.tsx`)
- API services: `camelCase.ts` (contoh: `course.ts`, `auth.ts`)
- Interfaces: `PascalCase.ts` (contoh: `Kelas.ts`)
- Utilities: `camelCase.ts` (contoh: `formatDate.ts`)
- Folder: `kebab-case` untuk route groups (contoh: `id-classroom`)

**Variabel dan Fungsi:**
- Variabel: `camelCase` (contoh: `classroomData`, `isLoading`)
- Fungsi/Methods: `camelCase` (contoh: `fetchData`, `getClassroomDetail2`)
- Constants: `UPPER_SNAKE_CASE` (contoh: `API_URL`)
- Komponen React: `PascalCase` (contoh: `StudentClassroomPage`)

### 2. Struktur Komponen React

**Pattern Standar:**

```tsx
"use client";  // Untuk client components
import React, { useEffect, useState } from "react";
import { useParams } from "next/navigation";
import Cookies from "js-cookie";

const ComponentName = () => {
  // 1. Hooks router (useParams, useRouter, useSearchParams)
  const params = useParams();
  
  // 2. State declarations
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);
  const [data, setData] = useState({});
  
  // 3. Functions (handlers, utilities)
  const fetchData = async () => {
    try {
      const response = await apiFunction();
      setData(response.data);
    } catch (error) {
      setError(error.message);
    }
    setIsLoading(false);
  };
  
  // 4. useEffect hooks
  useEffect(() => {
    fetchData();
  }, []);
  
  // 5. Conditional rendering (loading, error)
  if (isLoading) {
    return <div>Loading skeleton...</div>;
  }
  
  if (error) {
    return <p>{error}</p>;
  }
  
  // 6. Main render
  return (
    <div>
      {/* Component JSX */}
    </div>
  );
};

export default ComponentName;
```

### 3. State Management Pattern

- Gunakan `useState` untuk state lokal komponen
- Gunakan `js-cookie` (Cookies.get/set) untuk data yang perlu persist di browser
- Naming pattern state:
  - Data: `[name]Data` (contoh: `classroomData`)
  - Loading: `isLoading`
  - Error: `error`

### 4. Error Handling Pattern

Semua komponen mengikuti pattern:

```tsx
const [error, setError] = useState(null);

try {
  // API call
} catch (error) {
  setError(error.message);
}

// Di render
if (error) {
  return <p>{error}</p>;
}
```