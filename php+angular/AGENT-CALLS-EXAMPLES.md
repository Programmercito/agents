# Ejemplos de Llamadas de Agentes

## Estructura de Agentes

```
AGENTES PRINCIPALES (que orquestan)
├── @fullstack-agent (completa features end-to-end)
└── @architecture-agent (diseña arquitecturas)

SUBAGENTES (especializados, llamados por agentes principales)
├── @angular-agent (frontend Angular 21)
├── @laravel-agent (backend Laravel 12)
├── @testing-agent (tests y QA)
└── @devops-agent (CI/CD e infraestructura)
```

---

## EJEMPLO 1: Construir una Feature Completa

### Escenario: Crear sistema de carrito de compras

```
Usuario: "@fullstack-agent Build complete shopping cart feature:
- Users can add/remove products
- Real-time price calculation
- Checkout with payment
- Store orders in database
- Loading states and error handling
- Full test coverage (>85%)
- CI/CD pipeline"
```

### Lo que hace @fullstack-agent:

1. **Primero, valida el diseño:**
```
Internamente llama:
@architecture-agent Design shopping cart architecture:
- Entity relationships (Cart, CartItems, Orders, OrderItems)
- State management strategy
- API contracts
- Payment flow design
```

2. **Luego, orquesta los subagentes:**

```
@angular-agent Build shopping cart components:
- CartComponent (display cart items)
- CheckoutComponent (payment form)
- OrderListComponent (user's orders)
- Product selection with add to cart
- Real-time price updates
- Full tests (>80% coverage)
- OnPush change detection, Signals for state

@laravel-agent Build shopping cart API:
- POST /api/cart/items (add to cart)
- DELETE /api/cart/items/{id} (remove)
- GET /api/cart (view cart)
- POST /api/orders (checkout)
- GET /api/orders (user's orders)
- Validation, authorization, stock checking
- Feature tests (>80% coverage)
- Transaction handling for payments

@testing-agent Test shopping cart feature:
- Current coverage: 0%
- Target: 85% coverage
- Test all workflows: add, remove, checkout
- Test error scenarios: out of stock, payment failed
- Test edge cases: empty cart, invalid quantities
- E2E tests for complete user journey

@devops-agent Deploy shopping cart:
- GitHub Actions CI/CD
- Test on every PR
- Build Docker images
- Deploy to staging on merge
- Run E2E tests in staging
- Manual approval for production
- Rollback on failure
```

3. **El resultado es:**
- ✅ Frontend totalmente funcional
- ✅ Backend con todos los endpoints
- ✅ Tests comprensivos en ambos lados
- ✅ Deploy automatizado con CI/CD
- ✅ Arquitectura validada

---

## EJEMPLO 2: Solicitar Diseño Arquitectónico

### Cuando NO sabes cómo diseñar algo:

```
Usuario: "@architecture-agent Design authentication system:
- Support multiple providers (email, Google, GitHub)
- JWT tokens for API authentication
- Refresh token rotation
- Session management
- Security considerations
- Scaling to millions of users

Provide:
1. Entity design
2. API endpoints
3. Token strategy
4. Authorization patterns
5. Security checklist
6. How to test"
```

### Lo que devuelve @architecture-agent:

```
Devuelve un ADR (Architecture Decision Record) con:
- Decisiones de diseño explicadas
- Pros y contras de cada opción
- Entity relationship diagram
- API contract examples
- Security patterns
- Escalabilidad consideraciones
```

### Luego pasas el resultado a @fullstack-agent:

```
Usuario: "@fullstack-agent Based on this architecture, 
build the authentication system:
[Paste architecture from previous response]

Include:
- All provider implementations
- Refresh token rotation
- Feature tests
- Deployment setup"
```

---

## EJEMPLO 3: Mejorar Componente Angular

### Cuando necesitas expertise específica en frontend:

```
Usuario: "@angular-agent Refactor user dashboard component:
- Currently has 300 lines, too complex
- Has memory leaks (subscriptions not cleaned up)
- Poor performance with 10k+ users
- No tests

Requirements:
- Split into smaller components
- Optimize with OnPush change detection
- Use Signals instead of BehaviorSubject
- Add comprehensive tests (>85%)
- Virtual scrolling for large lists"
```

### Lo que devuelve @angular-agent:

```
1. Refactored component structure
2. Optimized service layer
3. Test suite with 85%+ coverage
4. Memory leak fixes
5. Performance improvements explained
```

---

## EJEMPLO 4: Optimizar API Laravel

### Cuando el backend es lento:

```
Usuario: "@laravel-agent Optimize slow order API:
- GET /api/orders taking 3+ seconds
- Database has 1M orders
- Server has N+1 query problems
- No caching

Provide:
- Query optimization (eager loading, indexes)
- Caching strategy (Redis)
- Load testing results
- Performance benchmarks
- Scaled to handle 10k req/s"
```

### Lo que devuelve @laravel-agent:

```
1. Optimized queries with eager loading
2. Redis caching layer
3. Database indexes added
4. Load testing script
5. Before/after performance numbers
6. Scaling recommendations
```

---

## EJEMPLO 5: Aumentar Test Coverage

### Cuando tests están bajos:

```
Usuario: "@testing-agent Improve test coverage for PaymentService:
- Current coverage: 42%
- Target: 85%
- Missing: error scenarios, edge cases, concurrency

Analyze:
1. What's not tested?
2. What are the risks?
3. Write additional tests
4. Report coverage improvement"
```

### Lo que devuelve @testing-agent:

```
1. Coverage analysis
2. Gap identification
3. New test files
4. Coverage report
5. Test execution time
```

---

## EJEMPLO 6: Configurar Deployment

### Cuando necesitas CI/CD:

```
Usuario: "@devops-agent Set up complete CI/CD:
- Repository: GitHub
- Stack: Angular + Laravel
- Hosting: Docker + Kubernetes
- Environments: Dev, Staging, Production

Setup:
- GitHub Actions workflow
- Docker images
- Health checks
- Auto-scaling
- Monitoring
- Rollback strategy
- Security hardening"
```

### Lo que devuelve @devops-agent:

```
1. GitHub Actions workflow file
2. Dockerfile for frontend
3. Dockerfile for backend
4. Docker Compose for development
5. Kubernetes manifests (if needed)
6. Monitoring setup (Prometheus/Grafana)
7. Alert rules
8. Deployment documentation
```

---

## EJEMPLO 7: Feature Compleja con Coordinación

### El flujo real de una feature compleja:

```
Usuario: "Build real-time notification system:
- Users get instant notifications
- Notifications persist in database
- Mark as read/unread
- Filter and search
- Email digest option"
```

### @fullstack-agent hace esto internamente:

```
PASO 1: Validar diseño
  ↓
  @architecture-agent → "Use WebSocket for real-time,
                        Message queue for reliability,
                        Background jobs for email"

PASO 2: Frontend
  ↓
  @angular-agent → "Build NotificationComponent,
                    WebSocket service,
                    Real-time updates with Signals,
                    Tests with fakeAsync"

PASO 3: Backend
  ↓
  @laravel-agent → "Build notification API,
                    WebSocket server (Pusher/Soketi),
                    Background jobs for email,
                    Feature tests"

PASO 4: Testing
  ↓
  @testing-agent → "Test WebSocket connections,
                    Test email queue,
                    Integration tests,
                    E2E user workflows"

PASO 5: Deploy
  ↓
  @devops-agent → "Docker setup with Redis queue,
                   Pusher configuration,
                   Job worker deployment,
                   Monitoring notifications"

RESULTADO: Sistema completo y funcional
```

---

## MEJORES PRÁCTICAS

### ✅ BIEN - Dejar que @fullstack-agent orqueste:

```
User: "@fullstack-agent Build user management:
[completa descripción de feature]"
```

@fullstack-agent automáticamente:
- Valida el diseño con @architecture-agent
- Implementa con @angular-agent + @laravel-agent
- Testa con @testing-agent
- Deploya con @devops-agent

### ✅ BIEN - Cuando necesitas expertise específica:

```
User: "@angular-agent Fix performance issue in ProductList:
[descripción del problema]"
```

Llamadas directas a subagentes para problemas específicos.

### ❌ MAL - Llamar todos los agentes manualmente:

```
User: "@angular-agent Build form"
User: "@laravel-agent Build API"
User: "@testing-agent Write tests"
User: "@devops-agent Deploy"
```

Deja que @fullstack-agent coordine esto automáticamente.

### ❌ MAL - Perder contexto arquitectónico:

```
User: "@angular-agent Build dashboard without architectural design"
```

Siempre valida la arquitectura primero con @architecture-agent.

---

## RESUMEN

**Usa @fullstack-agent cuando:**
- Necesitas una feature completa (UI + API + DB)
- Quieres que todo esté coordinado
- Necesitas buena calidad (tests, deployment)

**Usa @architecture-agent cuando:**
- No estás seguro cómo diseñar algo
- Necesitas validar decisiones
- Necesitas escalabilidad
- Necesitas seguridad

**Usa subagentes directamente cuando:**
- Tienes un problema específico en frontend (@angular-agent)
- Tienes un problema específico en backend (@laravel-agent)
- Necesitas mejorar tests (@testing-agent)
- Necesitas arreglar deployment (@devops-agent)

---

## TEMPLATE PARA NUEVAS FEATURES

```
@fullstack-agent Build [feature name]:

DESCRIPCIÓN:
- ¿Qué problema resuelve?
- ¿Quién lo usa?
- ¿Cuál es el flujo de usuario?

REQUISITOS FUNCIONALES:
- Requirement 1
- Requirement 2
- Requirement 3

REQUISITOS NO-FUNCIONALES:
- Performance target
- Scalability expectations
- Security requirements
- Availability requirement

ESTIMACIÓN:
- Complexity: Low/Medium/High
- Time: ...
- Team size: ...

COORDINA CON:
- @architecture-agent (validar diseño)
- @angular-agent (UI)
- @laravel-agent (API/DB)
- @testing-agent (tests)
- @devops-agent (deploy)
```
