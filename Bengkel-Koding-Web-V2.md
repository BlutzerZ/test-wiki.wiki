# Developer Guide - Bengkel Koding Frontend

## Pendahuluan

Project ini merupakan aplikasi frontend berbasis **Next.js** (App Router) yang berfungsi sebagai platform Learning Management System (LMS) untuk Bengkel Koding. Aplikasi ini menggunakan **React**, **TypeScript**, dan **Axios** untuk komunikasi dengan backend REST API.

**Teknologi Utama:**
- Next.js (App Router)
- React dengan TypeScript
- Axios untuk HTTP requests
- Tailwind CSS untuk styling
- js-cookie untuk manajemen cookies

---

## Struktur Folder

### Root Directory

```
├── app/                    # Direktori utama aplikasi (Next.js App Router)
├── public/                 # Asset statis (gambar, file, dll)
├── middleware.ts           # Middleware Next.js untuk autentikasi/routing
├── next.config.mjs         # Konfigurasi Next.js
├── tailwind.config.ts      # Konfigurasi Tailwind CSS
├── tsconfig.json           # Konfigurasi TypeScript
└── package.json            # Dependencies dan scripts
```

### Struktur `app/`

```
app/
├── api/                    # Layer API services (Axios wrappers)
│   ├── request.ts          # Base request functions (GET, POST, PUT, PATCH, DELETE)
│   ├── auth.ts             # Authentication endpoints
│   ├── student/            # Student-specific endpoints
│   ├── admin/              # Admin-specific endpoints
│   ├── dosen/              # Lecturer-specific endpoints
│   └── ...                 # Endpoint modules lainnya
│
├── (auth)/                 # Route group untuk halaman authentication
├── (dashboard)/            # Route group untuk halaman dashboard
├── (landing)/              # Route group untuk halaman landing page
│
├── component/              # Reusable components
│   ├── general/            # Komponen umum (Breadcrumb, Button, dll)
│   ├── dashboard/          # Komponen khusus dashboard
│   ├── kelas/              # Komponen terkait kelas
│   └── ...
│
├── interface/              # TypeScript interfaces
│   ├── Kelas.ts
│   ├── Absence.ts
│   └── ...
│
├── lib/                    # Utility functions
│   ├── formatDate.ts
│   ├── getRolePath.ts
│   └── ...
│
├── data/                   # Data dummy/mock untuk development
├── layout.tsx              # Root layout
└── page.tsx                # Homepage
```

---

## Konvensi Kode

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

---

## Pola Penggunaan Axios

### Base Request Functions (`app/api/request.ts`)

Project ini menggunakan wrapper functions untuk semua HTTP requests:

#### 1. **GET Request dengan Auth**

```typescript
export const createRequest = async (url: string): Promise<AxiosResponse>
```

**Contoh penggunaan:**

```typescript
const response = await createRequest(`/api/v1/student/course/${course_id}/articles`);
```

#### 2. **POST Request dengan Auth**

```typescript
export const createPostRequest = async (
  url: string,
  data?: Record<string, any> | FormData
): Promise<AxiosResponse>
```

**Contoh penggunaan:**

```typescript
const response = await createPostRequest(`/api/v2/courses`, {
  title: "Judul Course",
  description: "Deskripsi",
  level: "Beginner"
});
```

#### 3. **PUT Request**

```typescript
export const createPutRequest = async (
  url: string,
  data: any
): Promise<AxiosResponse>
```

#### 4. **PATCH Request**

```typescript
export const createPatchRequest = async (
  url: string,
  data: any
): Promise<AxiosResponse>
```

#### 5. **DELETE Request**

```typescript
export const deleteRequest = async (url: string): Promise<AxiosResponse>
```

#### 6. **Request tanpa Auth**

```typescript
export const createRequestNoAuth = async (url: string): Promise<AxiosResponse>
export const createPostRequestNoAuth = async (url: string, data?: any): Promise<AxiosResponse>
```

Digunakan untuk endpoint publik seperti halaman landing.

#### 7. **Download File**

```typescript
export const createRequestDownload = async (
  url: string,
  config?: AxiosRequestConfig
): Promise<AxiosResponse>
```

### Membuat API Service Module

Setiap fitur memiliki file API service sendiri di `app/api/[nama-fitur].ts`:

**Contoh: `app/api/student/course.ts`**

```typescript
import { AxiosResponse } from "axios";
import { createRequest, createPostRequest } from "../request";

const API_URL: string = process.env.NEXT_PUBLIC_API_URL_BENGKEL_KODING || "";

export const getListArticles = async (
  course_id: number
): Promise<AxiosResponse> =>
  createRequest(`/api/v1/student/course/${course_id}/articles`);

export const getClassroomDetail2 = async (
  classroom_id: number
): Promise<AxiosResponse> =>
  createRequest(`/api/v1/student/classroom/${classroom_id}`);
```

**Pattern:**
- Export named functions
- Function name: `[method][Resource][Action]` (contoh: `getListArticles`, `postAdminCourses`)
- Selalu return `Promise<AxiosResponse>`
- Gunakan base request functions dari `request.ts`

### Error Handling pada API Layer

Semua request functions sudah memiliki error handling built-in yang melempar object error dengan struktur:

```typescript
{
  message: string,    // Pesan error
  status: number,     // HTTP status code
  data: any           // Response data dari backend
}
```

---

## TypeScript Interfaces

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

---

## Menambah Fitur Baru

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

---

## Authentication Pattern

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

---

## Utility Functions (`app/lib/`)

### Contoh Utilities

**Format Date:**
```typescript
// app/lib/formatDate.ts
export const formatDate = (dateString: string) => {
  return new Date(dateString).toLocaleDateString("id-ID", {
    day: "2-digit",
    month: "long",
    year: "numeric",
  });
};
```

**Get Role Path:**
```typescript
// app/lib/getRolePath.ts
export const getRolePath = (role: string) => {
  const paths = {
    student: "/dashboard/student",
    admin: "/dashboard/admin",
    lecturer: "/dashboard/lecturer",
  };
  return paths[role] || "/";
};
```

---

## Environment Variables

Buat file `.env.local` di root project:

```bash
NEXT_PUBLIC_API_URL_BENGKEL_KODING=https://api.example.com
```

Akses di kode:

```typescript
const API_URL = process.env.NEXT_PUBLIC_API_URL_BENGKEL_KODING || "";
```

**Catatan:** Prefix `NEXT_PUBLIC_` diperlukan untuk variabel yang diakses di client-side.

---

## Menjalankan Project

### Prerequisites

- Node.js 18+ atau Bun
- npm atau bun

### Install Dependencies

```bash
npm install
# atau
bun install
```

### Development Server

```bash
npm run dev
# atau
bun dev
```

Aplikasi akan berjalan di `http://localhost:3000`

### Build Production

```bash
npm run build
npm run start
# atau
bun run build
bun start
```

---

## Best Practices

### 1. Component Organization
- Pisahkan komponen besar menjadi sub-komponen kecil
- Gunakan folder `_components` untuk private components (contoh: `[id-classroom]/_components/`)

### 2. Loading States
- Selalu tampilkan loading skeleton, bukan hanya teks "Loading..."
- Pattern: skeleton div dengan `animate-pulse` dan `bg-neutral5`

### 3. Error Handling
- Tangkap semua error dari API calls
- Tampilkan pesan error yang informatif ke user

### 4. TypeScript
- Selalu definisikan tipe untuk props dan state
- Gunakan interface untuk data structures
- Hindari `any`, gunakan tipe spesifik

### 5. API Calls
- Selalu gunakan base request functions dari `request.ts`
- Jangan hardcode URL, gunakan environment variables
- Buat API service module terpisah per fitur

### 6. Styling
- Gunakan Tailwind CSS utility classes
- Konsisten dengan design system (warna, spacing, typography)
- Responsive design: gunakan breakpoints (`lg:`, `md:`, `sm:`)

---

## Troubleshooting

### Access Token Not Found
Pastikan user sudah login dan token tersimpan di cookies.

### CORS Error
Pastikan backend sudah mengkonfigurasi CORS dengan benar untuk menerima request dari frontend.

### TypeScript Errors
Jalankan `npm run build` untuk melihat semua error TypeScript sebelum deploy.

---

## Kontak & Support

Untuk pertanyaan atau masalah terkait development, hubungi tim Bengkel Koding atau buat issue di repository project.

---

**Versi Dokumentasi:** 1.0  
**Terakhir Diperbarui:** 2025