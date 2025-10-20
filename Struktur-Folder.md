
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
