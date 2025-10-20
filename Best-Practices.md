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