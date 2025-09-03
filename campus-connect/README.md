campus-connect/
│
├── src/
│   ├── app/
│   │   ├── auth/                   # Authentication module
│   │   │   ├── login/              # Login component files
│   │   │   ├── register/           # Register component files
│   │   │   ├── auth.service.ts     # Auth service for login/logout
│   │   │   ├── auth.guard.ts       # Route guard for role-based access
│   │   │   └── auth.module.ts      # Optional: Auth module if modularizing
│   │   │
│   │   ├── dashboard/              # Dashboards for different user roles
│   │   │   ├── student/            # Student dashboard and related components
│   │   │   │   ├── project-submission/
│   │   │   │   ├── assignments/
│   │   │   │   └── courses/
│   │   │   │
│   │   │   ├── teacher/            # Teacher dashboard and components
│   │   │   │   ├── task-posts/    # Upload tasks, PDFs by student year/domain
│   │   │   │   └── other-materials/
│   │   │   │
│   │   │   ├── admin/              # Admin dashboard and control components
│   │   │   │   ├── user-management/
│   │   │   │   └── content-approval/
│   │   │
│   │   ├── shared/                 # Shared components, directives, pipes
│   │   ├── core/                   # Core services, models, and universal parts
│   │   ├── app-routing.module.ts  # Main routing configuration
│   │   ├── app.component.ts        # Root app component
│   │   └── app.module.ts           # Root app module
│   │
│   ├── assets/                    # Static assets like images, PDFs
│   ├── environments/              # Environment config files
│   └── styles/                   # Global styles (scss files)
│
├── angular.json                  # Angular CLI configuration
├── package.json                  # Project dependencies and scripts
├── tsconfig.json                 # TypeScript config
└── README.md                    # Project overview and setup instructions
