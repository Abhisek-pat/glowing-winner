# Architecture Draft

## MVP Architecture

```mermaid
flowchart LR
    A[Android Flutter App] --> B[Local SQLite Database]
    A --> C[Photo Storage On Device]
    D[WhatsApp Share Sheet] --> A
    A --> E[Dashboard Engine]
    E --> F[Daily Weekly Monthly Yearly Views]
    E --> G[Weekly Status Draft]
    C --> H[Photo Of The Day]
    H --> I[Weekly Photo Recommendation]
```

## Cloud And Automation Architecture

```mermaid
flowchart LR
    A[Android App] --> B[Supabase Auth]
    A --> C[Supabase Database]
    A --> D[Supabase Storage]
    E[Scheduled Weekly Job] --> C
    E --> D
    E --> F[Generate Weekly Summary And Caption]
    F --> G[Approval Screen]
    G --> H[Instagram Graph API]
    I[WhatsApp Business Cloud API] --> J[Webhook]
    J --> C
```

## Recommended Folder Structure

```text
life_tracker/
  app/
    lib/
      features/
        today/
        planner/
        logging/
        dashboard/
        photos/
        insights/
        settings/
      data/
        local/
        remote/
        models/
      theme/
      routing/
  backend/
    supabase/
      migrations/
      functions/
  docs/
```

## Privacy And Safety

- Keep health and activity data private by default.
- Do not post photos without explicit approval in v1.
- Store access tokens securely.
- Make export and delete-account flows available before broad release.
- Avoid reading notification contents for WhatsApp because it is fragile and privacy-sensitive.

