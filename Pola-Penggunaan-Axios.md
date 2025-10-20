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