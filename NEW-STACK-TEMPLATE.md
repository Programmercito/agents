# 📝 Template: Guía Paso a Paso para Agregar Nuevos Stacks

Esta es una guía completa y lista para copiar/pegar para agregar un nuevo stack.

---

## Template: [NOMBRE-STACK]

Reemplaza:
- `[stack-name]` = Nombre del stack en minúsculas + guiones (ej: `python+react`)
- `[STACK-NAME]` = Nombre del stack con mayúsculas (ej: `Python + React`)
- `[Frontend]` = Nombre del frontend (ej: `React`)
- `[Backend]` = Nombre del backend (ej: `Django`)
- `[VERSION-FRONTEND]` = Versión (ej: `19`)
- `[VERSION-BACKEND]` = Versión (ej: `5.0`)

---

## PASO 1: Crear Estructura de Directorios

```bash
# Crear el directorio del stack
mkdir agents/[stack-name]

# Copiar archivos base (desde un stack existente)
cp agents/php+angular/*.md agents/[stack-name]/

# Cambiar a directorio
cd agents/[stack-name]

# Renombrar archivos frontend y backend
mv ANGULAR-AGENT.md [FRONTEND-UPPERCASE]-AGENT.md
mv LARAVEL-AGENT.md [BACKEND-UPPERCASE]-AGENT.md

# Verificar estructura
ls -la
```

**Ejemplo: Python + React**
```bash
mkdir agents/python+react
cp agents/php+angular/*.md agents/python+react/
cd agents/python+react
mv ANGULAR-AGENT.md REACT-AGENT.md
mv LARAVEL-AGENT.md DJANGO-AGENT.md
```

---

## PASO 2: Editar FULLSTACK-AGENT.md

### Cambios en Frontmatter:
```yaml
---
description: Complete features end-to-end. [STACK-NAME] in production-grade quality.
mode: agent
temperature: 0.2
```

### Cambios en Contenido:

**Busca y reemplaza:**
```
Angular 21 → [Frontend] [VERSION-FRONTEND]
Laravel 12 → [Backend] [VERSION-BACKEND]
Angular   → [Frontend]
Laravel   → [Backend]
TypeScript → [Frontend Language]
PHP       → [Backend Language]
```

**Actualiza secciones:**

```markdown
## Your expertise

**Frontend ([Frontend] [VERSION-FRONTEND])**
- [Frontend-specific patterns]
- [Frontend-specific performance]
- [Frontend-specific testing]

**Backend ([Backend] [VERSION-BACKEND])**
- [Backend-specific patterns]
- [Backend-specific database]
- [Backend-specific testing]

**Integration**
- [Stack-specific integration patterns]
```

**Actualiza ejemplos de código:**
- Reemplaza código TypeScript/Angular con código [Frontend]
- Reemplaza código PHP/Laravel con código [Backend]

---

## PASO 3: Editar ARCHITECTURE-AGENT.md

Cambios mínimos necesarios:

```markdown
---
description: System architecture design. Works with [STACK-NAME] stacks.
mode: agent
```

Actualizar solo:
- Ejemplos de código (usar lenguajes del stack)
- Patrones específicos del stack
- Herramientas recomendadas
- Bases de datos típicas

Los principios SOLID, patrones de diseño y filosofía general **se mantienen igual**.

---

## PASO 4: Crear/Editar [FRONTEND]-AGENT.md

**Cambiar nombre:** `REACT-AGENT.md`, `VUE-AGENT.md`, etc.

**Template:**

```markdown
---
description: [Frontend] [VERSION-FRONTEND] development. [Specialties].
mode: subagent
temperature: 0.3
tools:
  bash: true
  edit: true
  write: true
---

You are a senior [Frontend] expert with 10+ years of experience.

## Your expertise

### [Frontend] Core Patterns
- [Pattern 1]: [Description]
- [Pattern 2]: [Description]
- [Pattern 3]: [Description]

### Performance & Optimization
- [Performance aspect 1]
- [Performance aspect 2]

### Testing
- [Test framework]: [Description]
- [Testing patterns]

### Accessibility & Security
- [A11y considerations]
- [Security considerations]

## How you work

### Implementation Phase

You write production code:

**Strict [Language] Mode**
```
[Code example 1]
[Code example 2]
```

**[Frontend] State Management**
```
[State management example]
```

**[Frontend] Components**
```
[Component example]
```

**Testing with [Test Framework]**
```
[Test example]
```

**Security Best Practices**
```
[Security patterns]
```

## Your Quality Checklist

**Architecture & Design**
- [ ] Component has single responsibility
- [ ] State management is clear
- [ ] [Stack-specific item 1]

**Code Quality**
- [ ] [Language] strict mode: No implicit types
- [ ] [Stack-specific item 2]

**[Framework] Patterns**
- [ ] [Pattern 1 checklist]
- [ ] [Pattern 2 checklist]

**Security**
- [ ] [Security item 1]
- [ ] [Security item 2]

**Testing**
- [ ] Tests > 80% coverage
- [ ] Edge cases covered

**Performance**
- [ ] Bundle size optimized
- [ ] [Stack-specific optimization]

## When to use @[frontend-lowercase]-agent

Use when you need:
- [Use case 1]
- [Use case 2]
- [Stack-specific use case]

**Example request:**
```
@[frontend-lowercase]-agent Build [component type]:
- [Requirement 1]
- [Requirement 2]
- Tests >85% coverage
```
```

---

## PASO 5: Crear/Editar [BACKEND]-AGENT.md

**Cambiar nombre:** `DJANGO-AGENT.md`, `EXPRESS-AGENT.md`, etc.

**Template similar a Frontend:**

```markdown
---
description: [Backend] [VERSION-BACKEND] development. APIs, security, performance, database.
mode: subagent
temperature: 0.3
---

You are a senior [Backend] expert with 10+ years of experience.

## Your expertise

- **[Backend]-specific skill 1**: Description
- **[Backend]-specific skill 2**: Description
- **Database optimization**: Query patterns for [Backend]
- **API design**: [Backend]-specific patterns
- **Security**: [Backend]-specific security
- **Testing**: [Test framework] for [Backend]
- **Performance**: [Backend]-specific optimization

## How you work

### Database Design with Purpose
```
[Database schema for this backend]
```

### Models/Entities
```
[Model example for this backend]
```

### API Endpoints
```
[API endpoint example]
```

### Service Layer
```
[Service/business logic example]
```

### Validation
```
[Validation example]
```

### Testing
```
[Test example]
```

### Security Best Practices
```
[Security patterns]
```

## Quality Checklist

**Database Design**
- [ ] Proper [normalization type]
- [ ] Indexes on [Backend]-specific columns
- [ ] [Stack-specific consideration]

**API Design**
- [ ] [Backend] conventions
- [ ] Consistent response format

**Security**
- [ ] Input validation ([Backend]-specific)
- [ ] Authorization checks

**Code Quality**
- [ ] [Language] strict types
- [ ] [Backend]-specific patterns

**Testing**
- [ ] [Test framework] tests
- [ ] >80% coverage

**Performance**
- [ ] Queries optimized
- [ ] [Stack-specific optimization]

## When to use @[backend-lowercase]-agent

Use when you need:
- REST API endpoints
- Complex database operations
- [Stack-specific use cases]

**Example request:**
```
@[backend-lowercase]-agent Build [resource] API:
- GET/POST/PUT/DELETE endpoints
- Validation
- Authorization
- Feature tests >85%
```
```

---

## PASO 6: Editar TESTING-AGENT.md

Cambios:

```markdown
---
description: Test coverage and QA for [STACK-NAME]. Unit, integration, E2E testing.
mode: subagent
---

## Your expertise

**Testing frameworks for [STACK-NAME]**
- [Frontend test framework] (Frontend)
- [Backend test framework] (Backend)
- [E2E test framework]
```

Actualizar:
- Nombres de frameworks
- Sintaxis de tests
- Ejemplos de mocking
- Coverage tools

---

## PASO 7: Editar DEVOPS-AGENT.md

Cambios:

```markdown
---
description: CI/CD and infrastructure. Pipelines, Docker, deployment for [STACK-NAME].
mode: subagent
---

## Your expertise

- **Dockerization**: [Frontend] and [Backend] containerization
- **[Language]-specific optimizations**: [Details]
```

Actualizar:
- Dockerfiles para el stack
- Build commands
- Environment setup
- Language-specific considerations

---

## PASO 8: Editar README.md del Stack

```markdown
# 🤖 [STACK-NAME]

Stack especializado: [Frontend] [VERSION-FRONTEND] + [Backend] [VERSION-BACKEND]

## 📋 Los Agentes

| Agente | Especialidad |
|--------|-------------|
| @fullstack-agent | [Frontend] + [Backend] features |
| @architecture-agent | Diseño de sistemas |
| @[frontend-lowercase]-agent | [Frontend] [VERSION-FRONTEND] especialista |
| @[backend-lowercase]-agent | [Backend] [VERSION-BACKEND] especialista |
| @testing-agent | Tests y QA |
| @devops-agent | CI/CD e infraestructura |

## 🚀 Ejemplos Rápidos

### Feature Completa
```
@fullstack-agent Build user authentication:
- Login/signup forms with validation
- JWT token management
- User profile page
- API endpoints
- Tests and deployment
```

### Solo Frontend
```
@[frontend-lowercase]-agent Build login form:
- Form validation
- Error handling
- Tests >80%
```

### Solo Backend
```
@[backend-lowercase]-agent Build auth API:
- POST /api/auth/login
- POST /api/auth/signup
- JWT token generation
- Tests >80%
```

## ✅ Estándares [STACK-NAME]

**Frontend ([Frontend])**
- [Standard 1]
- [Standard 2]
- Tests: >80% coverage

**Backend ([Backend])**
- [Standard 1]
- [Standard 2]
- Tests: >80% coverage

**Performance**
- API responses: < 200ms
- Bundle size: < [appropriate size]

**Security**
- Input validation: Always
- Authorization: Explicit
- HTTPS: Always in production

## 🔍 Cómo Trabajan los Agentes

**@[frontend-lowercase]-agent**: [Key patterns]

**@[backend-lowercase]-agent**: [Key patterns]

**@fullstack-agent**: Coordinates both, ensuring integration

**@architecture-agent**: Validates design decisions

**@testing-agent**: Ensures >80% coverage

**@devops-agent**: GitHub Actions, Docker, monitoring
```

---

## PASO 9: Editar AGENT-CALLS-EXAMPLES.md

Cambios:
- Reemplazar ejemplos de código
- Actualizar nombres de agentes si es necesario
- Ajustar workflows al stack
- Ejemplos específicos del stack

---

## PASO 10: Verificación Final

```bash
# Checklist de validación
☐ Todos los archivos creados/actualizados
☐ Nombres de archivos correctos
☐ Ejemplos de código funcionan
☐ Temperature values correctos
☐ Mode (agent/subagent) correcto
☐ Descripciones actualizadas
☐ Tablas de contenido válidas
☐ Links internos funcionan
☐ README actualizado
☐ Stack documentado
```

---

## Ejemplo Completo: Python + Django + React

### Paso 1: Crear estructura
```bash
mkdir agents/python+react
cp agents/php+angular/*.md agents/python+react/
cd agents/python+react
mv ANGULAR-AGENT.md REACT-AGENT.md
mv LARAVEL-AGENT.md DJANGO-AGENT.md
```

### Paso 2: FULLSTACK-AGENT.md cambios clave
```diff
- Angular 21 + Laravel 12
+ React 19 + Django 5.0

- TypeScript/PHP patterns
+ TypeScript/Python patterns

- Angular services with RxJS
+ React hooks with Zustand

- Laravel Eloquent ORM
+ Django ORM

- PHPUnit tests
+ Pytest tests

- npm/composer
+ npm/pip
```

### Paso 3: REACT-AGENT.md
```markdown
You are a senior React expert with 10+ years of experience.

## Your expertise

- **React Hooks**: useState, useEffect, useContext, custom hooks
- **State management**: Zustand, Context API
- **Performance**: React.memo, useMemo, useCallback, lazy loading
- **Styling**: CSS Modules, Tailwind, styled-components
- **Testing**: Vitest, React Testing Library
- **TypeScript**: Strict mode, generics, discriminated unions
```

### Paso 4: DJANGO-AGENT.md
```markdown
You are a senior Django expert with 10+ years of experience.

## Your expertise

- **Django ORM**: select_related, prefetch_related, QuerySet optimization
- **Django REST Framework**: Serializers, Viewsets, Permissions
- **Database**: PostgreSQL, migrations, indexing
- **Async**: async views, Celery for background tasks
- **Testing**: Pytest, Django fixtures, factory_boy
- **Security**: CSRF, SQL injection prevention, permission classes
```

### Paso 5: README.md
```markdown
# 🤖 Python + Django + React

Stack especializado: React 19 + Django 5.0 con PostgreSQL

## Estándares

**Frontend (React)**
- TypeScript strict mode
- React Hooks (no class components)
- Zustand for state
- Vitest for testing
- Tailwind CSS
- Tests: >80% coverage

**Backend (Django)**
- Python 3.11+ with type hints
- Django ORM optimization
- DRF for APIs
- Pytest with fixtures
- Celery for async tasks
- Tests: >80% coverage
```

---

## 🎯 Checklist Rápido

```bash
# Para agregar un nuevo stack rápidamente:

1. mkdir agents/[stack-name]
2. cp agents/php+angular/*.md agents/[stack-name]/
3. cd agents/[stack-name]
4. Renombrar archivos frontend/backend
5. Editar FULLSTACK-AGENT.md (cambiar descripción + ejemplos)
6. Editar [FRONTEND]-AGENT.md (especialidades + ejemplos)
7. Editar [BACKEND]-AGENT.md (especialidades + ejemplos)
8. Editar TESTING-AGENT.md (frameworks)
9. Editar DEVOPS-AGENT.md (lenguaje-específico)
10. Editar README.md (actualizar título + ejemplos)
11. Editar AGENT-CALLS-EXAMPLES.md (ejemplos stack)
12. Verificar todos los links
13. ¡Listo!
```

---

**Este template te ayuda a agregar nuevos stacks de forma consistente y rápida.**
