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