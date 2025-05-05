# Roadmap

## Version 1.1.0 (Next Release)
### New Features
- **Admin Dashboard**:
  - Role-based access control to view and manage all users’ attendance records.
  - Filters for date range, user, and status (checked-in, checked-out).
  - Exportable CSV/PDF reports directly from the dashboard.
- **CSV Export**:
  - Export attendance logs for any date range.
  - Backend endpoint `GET /export?from=YYYY-MM-DD&to=YYYY-MM-DD`.
  - Downloadable CSV file with columns: User, Check-In Time, Check-Out Time, Duration.
- **Dockerization**:
  - Provide a `Dockerfile` and `docker-compose.yml` for containerized deployment.
  - Include environment variable configuration and data volume mounts.
  - Instructions for building and running containers.

### UI/UX Enhancements
- Responsive design improvements for mobile and tablet views.
- Add **Progress Indicators** during check-in/out operations.
- **User Profile** page for personal details and attendance statistics.

## Version 1.2.0 (Mid Term)
### Feature Extensions
- **Geolocation Verification**:
  - Enforce check-in/out only within a configurable geofence.
  - Store GPS coordinates with each attendance record.
- **Biometric Integration**:
  - Support fingerprint or facial recognition hardware integration.
  - Sample configuration and integration code.
- **Notifications & Reminders**:
  - Automated email/SMS reminders for missed check-in/out.
  - Scheduled daily summaries for managers.

### Performance & Security
- Optimize database queries and implement pagination in the history view.
- Add rate limiting to check-in/out endpoints.
- Enable HTTPS with environment-based configuration for secrets.

## Future Roadmap (1.3.0+)
- **Analytics Dashboard**:
  - Visual charts for weekly/monthly attendance trends.
  - Exportable analytics reports.
- **Third-Party HR System Integration**:
  - Connect via APIs to systems like BambooHR or Workday.
- **Multi-Tenancy Support**:
  - Separate data by organization.
  - Role-based access for super-admins and organization admins.
- **Plugin System**:
  - Allow community-developed extensions (e.g., payroll connectors, badge readers).
- **Internationalization (i18n)**:
  - Support multiple languages and timezones.

_Contributions to any of these roadmap items are greatly appreciated!_