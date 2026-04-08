# Angular 20 Server-Side Rendering (SSR) Zoneless Application

This is a modern, fully configured Angular 20 application built with the latest framework standards, featuring **zoneless change detection**, **standalone components**, and **server-side rendering (SSR)**.

## 🚀 Modern Angular 20 Features Implemented

### 1. **Zoneless Change Detection**
- Replaces Zone.js with Angular's native change detection
- Improves performance by eliminating Zone.js overhead
- Better startup time and reduced memory footprint
- Configuration: `provideZonelessChangeDetection()` in `app.config.ts` (Stable API in v20)

### 2. **Standalone Components**
- All components use the standalone API (no NgModules required)
- Modern, simplified component structure
- Easier tree-shaking and bundle optimization
- Default component generation format in Angular 20

### 3. **Server-Side Rendering (SSR)**
- Pre-renders components on the server
- SEO-friendly out of the box
- Faster initial page loads
- Configured in `main.server.ts` and `server.ts`

### 4. **Signals API for State Management**
- Reactive, fine-grained reactivity
- Observable-like patterns without RxJS complexity
- Type-safe state management
- Use `signal()`, `computed()`, and `effect()` for state

### 5. **SCSS Styling**
- Pre-processed CSS for better maintainability
- Variables, mixins, and nesting support
- Global styles in `src/styles.scss`
- Component-scoped styles with `.scss` files

## 📁 Project Structure

```
src/app/
├── core/                    # Singleton services and global providers
│   ├── services/           # Application-wide services
│   ├── guards/             # Route guards and authentication
│   └── interceptors/       # HTTP interceptors
├── features/               # Lazy-loaded feature modules
│   └── [feature-module]/   # Example: home, dashboard, etc.
├── shared/                 # Reusable UI components
│   ├── components/         # UI components library
│   ├── pipes/              # Custom pipes
│   └── directives/         # Custom directives
├── app.ts                  # Root component
├── app.config.ts           # Application configuration
├── app.routes.ts           # Router configuration
└── app.config.server.ts    # Server-side configuration
```

## 🛠️ Getting Started

### Prerequisites
- Node.js (v20 or higher)
- npm (v11 or higher)

### Installation

```bash
# Install dependencies
npm install
```

### Development Server

```bash
# Start the development server
ng serve

# Navigate to http://localhost:4200/
```

### Build

```bash
# Build for production
ng build

# Build with SSR
npm run build
```

### Server-Side Rendering (SSR)

```bash
# Run the SSR development server
npm run serve:ssr

# Build and start SSR production server
npm run build
npm run serve:ssr
```

## 📋 Key Configuration Files

### `src/app/app.config.ts` - Application Configuration
- **Zoneless Change Detection**: `provideZonelessChangeDetection()` (Stable in v20)
- **Routing**: `provideRouter(routes)`
- **Hydration**: `provideClientHydration(withEventReplay())`
- **Error Listeners**: `provideBrowserGlobalErrorListeners()`

### `src/app/app.routes.ts` - Routing Configuration
Define lazy-loaded feature routes here. Example:

```typescript
export const routes: Routes = [
  { path: '', component: HomeComponent },
  { 
    path: 'dashboard', 
    loadComponent: () => import('./features/dashboard/dashboard.component').then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },
];
```

## 🎯 Best Practices Used

### Standalone Components
Create components without decorators:
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-example',
  standalone: true,
  template: `<div>{{ message }}</div>`,
})
export class ExampleComponent {}
```

### Signals for State Management
```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <button (click)="count.update(v => v + 1)">Count: {{ count() }}</button>
    <p>Double: {{ doubled() }}</p>
  `,
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
}
```

### OnPush Change Detection
```typescript
import { Component, ChangeDetectionStrategy } from '@angular/core';

@Component({
  selector: 'app-example',
  standalone: true,
  template: `...`,
  changeDetection: ChangeDetectionStrategy.OnPush, // Required with zoneless
})
export class ExampleComponent {}
```

### Reactive Forms
```typescript
import { Component } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';

@Component({
  selector: 'app-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `<form [formGroup]="form">...</form>`,
})
export class FormComponent {
  form = this.fb.group({
    name: [''],
    email: [''],
  });

  constructor(private fb: FormBuilder) {}
}
```

## 🧪 Testing

```bash
# Run unit tests
ng test

# Run end-to-end tests
ng e2e
```

## 📚 Documentation & Resources

- [Angular Documentation](https://angular.dev)
- [Angular CLI Documentation](https://angular.dev/cli)
- [Signals API Guide](https://angular.dev/guide/signals)
- [SSR Guide](https://angular.dev/guide/ssr)
- [Zoneless Change Detection](https://angular.dev/guide/zoneless)

## 🚀 Production Build

```bash
# Build optimized production bundle
ng build --configuration production

# Analyze bundle size
npm run build -- --stats-json
npm run bundle-report
```

## 📦 Package.json Scripts

| Command | Purpose |
|---------|---------|
| `ng serve` | Start development server |
| `ng build` | Build for production |
| `npm run serve:ssr` | Run SSR development server |
| `ng test` | Run unit tests |
| `ng lint` | Lint code |

## 📝 Next Steps

1. **Create Core Services**: Add singleton services in `src/app/core/services/`
2. **Build Features**: Create lazy-loaded feature modules in `src/app/features/`
3. **Develop Shared Components**: Create reusable components in `src/app/shared/components/`
4. **Configure Routing**: Update `app.routes.ts` with your feature routes
5. **Add Authentication**: Implement guards in `src/app/core/guards/`
6. **Set Up HTTP Interceptors**: Add interceptors in `src/app/core/interceptors/`

## 🔗 Architecture Benefits

- **Performance**: Zoneless detection eliminates Zone.js overhead
- **Bundle Size**: Standalone components enable better tree-shaking
- **Type Safety**: Full TypeScript support with strict typing
- **Scalability**: Modular folder structure supports growth
- **SEO**: SSR enables search engine indexing
- **Development Experience**: Modern tooling and faster builds

---

**Created with Angular 20** - The latest and greatest in modern web development! 🎉
