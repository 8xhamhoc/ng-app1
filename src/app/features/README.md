# Features Directory

This directory contains lazy-loaded feature modules organized by domain.

## Structure

```
features/
├── home/
│   ├── home.component.ts
│   ├── home.component.html
│   ├── home.component.scss
│   └── home.routes.ts
├── dashboard/
│   ├── dashboard.component.ts
│   ├── dashboard.component.html
│   ├── dashboard.component.scss
│   └── dashboard.routes.ts
└── [feature-name]/
    └── ...
```

## Creating a New Feature

1. Create a new folder: `features/[feature-name]/`
2. Generate the main component: `ng g c features/[feature-name]/[feature-name]`
3. Create feature routes in `[feature-name].routes.ts`
4. Import the feature routes in `app.routes.ts` as a lazy-loaded route

## Example: Lazy Loaded Route

In `app.routes.ts`:

```typescript
export const routes: Routes = [
  {
    path: 'dashboard',
    loadChildren: () => import('./features/dashboard/dashboard.routes').then(m => m.DASHBOARD_ROUTES),
  },
];
```

## Best Practices

- Keep features self-contained and independent
- Use feature-specific services in the feature folder
- Lazy-load features to improve initial load time
- Share components through the `shared/` directory
- Use route guards for feature access control
