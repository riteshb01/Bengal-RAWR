# Contributing to Bengal RAWR

Contributions, bug reports, and feature requests are welcome.

## Development Workflow

1. **Fork & clone** the repository:
   ```bash
   git clone git@github.com:riteshb01/Bengal-RAWR.git
   cd Bengal-RAWR
   ```
2. **Create a feature branch**:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Backend checks & tests**:
   ```bash
   cd bengal_rawr/backend
   python manage.py check
   pytest apps/syllabus/tests/ -v
   ```
4. **Frontend build check**:
   ```bash
   cd bengal-rawr-dashboard
   npm install
   npm run build
   ```
5. **Open a Pull Request** with a clear summary of changes.
