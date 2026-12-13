# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Spring Boot 3.5.7 admin application for an investment homepage system. It depends on a shared library `investment-homepage-common:1.0` from mavenLocal that contains shared entities and common functionality.

**Key Technologies:**
- Java 17
- Spring Boot 3.5.7 (Web, JPA, Security, Thymeleaf)
- QueryDSL 5.0.0
- JWT (jjwt 0.12.5)
- Jsoup 1.17.2 (web scraping for news articles)
- MariaDB
- Gradle

## Build and Run Commands

### Build the project
```bash
./gradlew build
```

### Clean build (removes QueryDSL generated classes)
```bash
./gradlew clean build
```

### Run the application (local profile)
```bash
./gradlew bootRun
```

### Run with specific profile
```bash
./gradlew bootRun -Pprofile=local
```

### Run tests
```bash
./gradlew test
```
> **Note:** No test classes exist in this project — `./gradlew test` completes without running any tests.

## Project Structure

```
src/main/java/san/investment/admin/
├── config/          - Configuration classes (Security, JPA, QueryDSL, Beans)
├── controller/
│   ├── api/         - REST API controllers (@RestController), organized by domain (auth/, company/, menu/, portfolio/)
│   └── view/        - View controllers (@Controller) for Thymeleaf pages
├── dto/             - Data Transfer Objects
├── filter/          - Servlet filters (AuthenticationFilter)
├── http/            - Custom HTTP wrappers (CustomHttpServletRequest)
├── repository/      - JPA repositories
├── security/        - Security components (CustomUserDetailService)
├── service/         - Business logic services
├── utils/           - Utility classes (JWTUtil, FileUtil, PageableUtil, WebCrawlingUtil)
├── constants/       - Admin-specific constants (AdminConstants)
└── enums/           - Enums (SearchType)
```

## Architecture Notes

### Multi-Module Structure
- This admin application depends on `investment-homepage-common:1.0` which must be installed in mavenLocal
- Rebuild common first when entities change: `cd ../common && ./gradlew clean build publishToMavenLocal`
- Shared entities are located in `san.investment.common.entity` package (from common module)
- Shared components and utilities are in `san.investment.common` package
- Shared constants (ApiConstants, ExceptionCode, etc.) are in the common module
- `@EntityScan` scans `san.investment.common.entity` for entities
- `@ComponentScan` scans both `san.investment.admin` and `san.investment.common` for Spring components

### Profile-Based Configuration
- Profile is set via `ext.profile` in build.gradle (defaults to `'local'` if not specified)
- Default profile is 'local'
- Resources are loaded from `src/main/resources/{profile}/`
- Environment variables required:
  - Database: `MARIADB_URL`, `MARIADB_USERNAME`, `MARIADB_PASSWORD`
  - JWT: `JWT_SECRET_KEY` (used for token signing)
  - File Upload: `FILE_SAVE_URL` (base directory for uploaded files)
  - External URL: `company.output.url` in `application.yml` (hardcoded per profile — `http://localhost:8090/business/card/verify` in local, `https://saninvestment.kr/business/card/verify` in prod)
  - Cookie: `auth.cookie.secure` — sets the `Secure` flag on the `token` cookie (`false` in local for plain-http dev, `true` in prod)
  - Reverse proxy: `server.forward-headers-strategy: native` — production runs behind nginx, which terminates HTTPS and passes `X-Forwarded-Proto`/`X-Forwarded-For`; this makes the app see `https`, so CORS same-origin checks and redirects (`/login`) work. Removing it makes HTTPS login POSTs fail with 403 (Invalid CORS request)

### QueryDSL Setup
- Generated Q-classes are placed in `src/main/generated`
- Clean task removes all generated Q-classes (`clean { delete file('src/main/generated') }` in build.gradle)
- JPAQueryFactory is configured in QueryDSLConfig.java

### QueryDSL Custom Repository Pattern
Each entity with complex queries uses a three-class pattern:
1. `{Entity}CustomRepository` — interface defining the custom query methods
2. `{Entity}RepositoryImpl` — implements the interface using `JPAQueryFactory`
3. `{Entity}Repository` — extends both `JpaRepository<Entity, ID>` and `{Entity}CustomRepository`

Spring Data detects `RepositoryImpl` by naming convention and wires it automatically.

### Security Architecture
- JWT-based authentication (stateless sessions)
- Custom AuthenticationFilter validates JWT on every request
- CustomHttpServletRequest wrapper injects admin info into request headers
- Public endpoints: `/js/**`, `/css/**`, `/image/**`, `/scss/**`, `/uploads/**`, `/favicon.ico`, `/.well-known/**`
- Public routes: `GET /`, `GET /login`, `GET /company`, `POST /v1/auth/login`, `POST /v1/auth/logout`, `GET /v1/auth/password`
- All other endpoints require authentication
- CORS configured with `http://localhost:8080` (SecurityConfig.java)
- BCrypt password encoding

### JWT Implementation
- Access token expiration: 30 minutes (1,800 seconds)
- Secret key loaded from environment variable `JWT_SECRET_KEY`
- Access token contains: loginId (subject), id (claim), adminName (claim)
- JWTUtil provides `getExpirationAsLocalDateTime()` to extract expiration from tokens
- **Timezone**: Token expiration dates are converted to "Asia/Seoul" timezone

### Authentication Flow
1. **Login:**
   - User submits credentials to `/v1/auth/login`
   - AuthService validates against database (BCrypt)
   - JWT generated with 30-minute expiration containing loginId, id, adminName
   - Token stored in HttpOnly cookie named `token` (`Secure` when `auth.cookie.secure=true`; logout and invalid-token cookie deletion use the same flag)
   - SecurityContext populated with authentication

2. **Logout:**
   - Client calls `/v1/auth/logout`
   - SecurityContext cleared
   - Token cookie deleted (maxAge=0)
   - **Note:** Token remains valid until expiration (stateless JWT limitation)

3. **Protected Requests:**
   - Token sent via cookie
   - AuthenticationFilter intercepts and validates JWT (AuthenticationFilter.java:82)
   - If invalid, redirects to `/login` and clears cookie
   - If valid, extracts loginId and adminName from JWT
   - CustomHttpServletRequest wraps original request and injects headers:
     - `ApiConstants.REQUEST_HEADER_ADMIN_ID` - Admin login ID
     - `ApiConstants.REQUEST_HEADER_ADMIN_NAME` - Admin name
   - SecurityContext populated with UserDetails
   - Request proceeds with injected admin info in headers

4. **Accessing Admin Info in Controllers:**
   - View controllers can access admin info from request headers:
     ```java
     String adminName = request.getHeader(ApiConstants.REQUEST_HEADER_ADMIN_NAME);
     model.addAttribute("adminName", adminName);
     ```

## Development Notes

### When Working with Entities
- Entity classes are in the common module (`san.investment.common.entity`)
- Do not create entity classes in this module - they belong in the common module
- After modifying entities in the common module:
  1. Build the common module and install to mavenLocal: `./gradlew publishToMavenLocal`
  2. Rebuild this admin module with QueryDSL Q-classes: `./gradlew clean build`
- For composite primary keys, use either `@IdClass` or `@EmbeddedId` approach

### When Working with Security
- AuthenticationFilter is fully implemented with JWT validation
- JWTUtil provides token generation and validation utilities
- Use CustomHttpServletRequest to inject custom headers in filters
- Access admin info from request headers using ApiConstants from common module

### Database
- JPA auditing is enabled (JpaConfig.java)
- Hibernate DDL auto is set to 'none' - database schema is managed manually
- SQL logging is enabled in local profile (includes SQL, bind parameters, and result extraction)
- HikariCP connection pooling configured (min idle 5, idle timeout 60000ms)
- **Important**: All date/time operations use Asia/Seoul timezone

### File Upload Architecture
- **Storage**: Files are physically saved to `${FILE_SAVE_URL}/subdirectory/filename`
- **URL Mapping**: WebMvcConfig maps `/uploads/**` to the file system directory
- **FileUtil**: Returns web-accessible paths (e.g., `/uploads/company/1/logo.png`) instead of absolute file system paths
- **Security**: `/uploads/**` is publicly accessible (configured in SecurityConfig)
- **Multipart Config**: Max file size 500MB, max request size 500MB (application.yml)
- **Path Convention**:
  - `file.company.url: company/` - subdirectory for company-related files
  - `file.portfolio.url: portfolio/` - subdirectory for portfolio-related files

**File Upload Pattern:**
```java
// Controller
@PutMapping
public ResponseEntity<String> updateCompany(
    @RequestPart(value = "logoFile", required = false) MultipartFile logoFile,
    @RequestPart(value = "mainFile", required = false) MultipartFile mainFile,
    @RequestPart(value = "jsonBody") String jsonBody) {
    // Parse JSON and call service
}

// Service
String subDirectory = companyUrl.concat(String.valueOf(companyNo)); // "company/1"
String fileUrl = fileUtil.saveFile(file, subDirectory); // Returns "/uploads/company/1/filename.ext"
entity.changeLogoUrl(fileUrl); // Save web path to database
```

### Web Crawling (News Articles)
- **WebCrawlingUtil** extracts metadata from news article URLs using Jsoup
- Parses Open Graph meta tags (`og:title`, `og:site_name`, `og:url`)
- Falls back to Twitter meta tags (`twitter:title`, `twitter:creator`) for Naver news articles
- If `og:url` is missing, uses the original target URL as the link
- Endpoint: `GET /v1/portfolio/news/crawling?url={targetUrl}`
- Returns `PortfolioNewsCrawlingResDto` with `newsTitle`, `newsAgency`, `newsLink`

### Admin Constants and Enums
- `AdminConstants.COMPANY_ID = 1` - Single-company system, always uses company ID 1
- `SearchType` enum: `MENU_NAME("menuName")`, `PORTFOLIO_TITLE("portfolioTitle")` - used for dynamic search filtering in QueryDSL repositories
- `PageableUtil.createPageable(sort, direction, page, size)` - Static factory for creating Spring `Pageable` objects with sorting
- `QuerySpec.getOrderSpecifiers(pageable, path)` - Converts Spring `Pageable` sort into QueryDSL `OrderSpecifier` list; supports `createdDate` and `orderNum` fields

### REST API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/auth/login` | Login (public) |
| POST | `/v1/auth/logout` | Logout (public) |
| GET | `/v1/auth/password` | Password utility (public) |
| GET | `/v1/company` | Get company info |
| PUT | `/v1/company` | Update company (multipart) |
| PUT | `/v1/company/business/card` | Update business card (multipart) |
| GET | `/v1/company/generate/url` | Generate external URL |
| GET | `/v1/menu/list` | List menus (with search/filter) |
| PUT | `/v1/menu` | Update menu |
| GET | `/v1/portfolio/list` | List portfolios (paginated) |
| GET | `/v1/portfolio/{portfolioNo}` | Get portfolio detail |
| POST | `/v1/portfolio` | Create portfolio (multipart) |
| PUT | `/v1/portfolio` | Update portfolio (multipart) |
| PATCH | `/v1/portfolio/type/update` | Update portfolio type |
| DELETE | `/v1/portfolio/{portfolioNo}` | Delete portfolio |
| GET | `/v1/portfolio/main/list` | List main portfolios (paginated) |
| POST | `/v1/portfolio/main` | Register main portfolio |
| PUT | `/v1/portfolio/main` | Update main portfolio |
| DELETE | `/v1/portfolio/main/{portfolioMainNo}` | Delete main portfolio |
| GET | `/v1/portfolio/{portfolioNo}/news/list` | List portfolio news (paginated) |
| GET | `/v1/portfolio/news/crawling?url=` | Crawl news URL metadata |
| POST | `/v1/portfolio/{portfolioNo}/news` | Add news article |
| PUT | `/v1/portfolio/news` | Update news article |
| DELETE | `/v1/portfolio/news/{portfolioNewsNo}` | Delete news article |

## Frontend Architecture

### Template Structure (Thymeleaf)
- Templates located in `src/main/resources/templates/`
- Fragment system for reusable components:
  - `fragments/common.html` - Head section with CSS/font imports
  - `fragments/header.html` - Sidebar and navbar fragments
  - `fragments/scripts.html` - JavaScript imports
- Main pages: `login/login.html`, `company/company.html`, `company/company_update.html`, `company/business_card.html`, `menu/menu.html`, `portfolio/portfolio_list.html`, `portfolio/portfolio_register.html`, `portfolio/portfolio_update.html`, `portfolio/portfolio_main.html`, `portfolio/portfolio_news.html`

### Menu System (header.html)
- Dynamic menu activation using Thymeleaf conditionals:
  - `${menuActive}` - Determines which top-level menu is expanded
  - `${subMenuActive}` - Determines which sub-menu item is highlighted
- Example menu item with icon:
  ```html
  <a data-bs-toggle="collapse" href="#company" class="nav-link text-dark">
      <i class="material-symbols-rounded opacity-5">enterprise</i>
      <span class="nav-link-text ms-1 ps-1">회사</span>
  </a>
  ```

### Icon System
- **Material Symbols Rounded** - Primary icon system loaded from Google Fonts (common.html:16)
  - Usage: `<i class="material-symbols-rounded">icon_name</i>`
  - Icon names from https://fonts.google.com/icons
  - Examples: `enterprise`, `logout`, `corporate_fare`
- **Font Awesome 6.7.1** - Secondary icon system via CDN (common.html:14)
  - Usage: `<i class="fa fa-icon-name"></i>`

### JavaScript Organization
```
src/main/resources/static/js/
├── api.js                           - API request utilities (api object)
├── common.js                        - SweetAlert2 wrapper utilities (san object)
├── auth.js                          - Authentication helpers
├── common/navbar.js                 - Navbar event handlers (logout, etc.)
├── login/login.js                   - Login page logic
├── dashboard/dashboard.js           - Dashboard page logic
├── company/company.js               - Company info page
├── company/company_update.js        - Company update logic
├── company/business_card.js         - Business card management
├── menu/menu.js                     - Menu management page
├── portfolio/portfolio.js           - Portfolio list page
├── portfolio/portfolio_register.js  - Portfolio registration
├── portfolio/portfolio_update.js    - Portfolio update
├── portfolio/portfolio_main.js      - Portfolio main exposure management
└── portfolio/portfolio_news.js      - Portfolio news article management
```

### Frontend Utilities

**san object** (common.js) - SweetAlert2-based dialogs:
- `san.warningAlert(message)` - Warning dialog
- `san.errorAlert(message)` - Error dialog
- `san.successAlert(message, callback)` - Success dialog with optional callback
- `san.infoAlert(message)` - Info dialog
- `san.confirm(message, confirmCallback, cancelCallback)` - Confirmation dialog
- `san.toast(message, icon, timer, position)` - Non-blocking toast notification (defaults: icon='success', timer=3000, position='top-end')

**Custom styling:** SweetAlert2 uses custom classes defined in `custom.css`:
- `.swal-popup-custom` - Popup container
- `.swal-text-default` - Text content
- `.btn-alert` - Button styling

**api object** (api.js) - HTTP request wrapper:
```javascript
// GET request
api.get('/endpoint')

// POST request with JSON
api.post('/endpoint', { data: 'value' })

// PUT request with FormData (for file uploads)
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('jsonBody', new Blob([JSON.stringify(data)], { type: 'application/json' }));
api.put('/endpoint', formData)

// Other methods: api.patch(), api.delete()
```
- Base URL: `/v1`
- Automatically includes `credentials: 'same-origin'` to send JWT cookies
- Auto-detects FormData vs JSON and sets appropriate Content-Type
- For FormData: Browser automatically sets `multipart/form-data` with boundary
- For JSON: Sets `Content-Type: application/json` and stringifies body
- Returns parsed JSON response
- Throws errors for non-OK responses

### CSS Structure
- `material-dashboard.css` - Main Material Dashboard theme styles
- `nucleo-icons.css`, `nucleo-svg.css` - Nucleo icon sets
- `custom.css` - Project-specific overrides and SweetAlert2 custom styles
- Page-specific CSS files in `/css/portfolio/`, `/css/company/`, etc.

### CSS Architecture and Responsive Design
- **Desktop-first approach**: Base styles for desktop, media queries for smaller screens
- **Breakpoints**: 1024px (tablet), 768px (mobile), 480px (small mobile)
- **Badge components**: Shared `.status-badge` and `.type-badge` classes with unified styles
- **Z-index hierarchy**: Modals (9999), SweetAlert2 (10000) - alerts always appear above modals
- **Responsive patterns**:
  - Desktop tables → Mobile card layouts (`.modal-cards-container` shown on mobile, `.modal-table-container` hidden)
  - Search areas adapt: horizontal on desktop → vertical on mobile
  - Pagination: flexbox with wrap for mobile, page info moves to separate row

### Modal Patterns
- **Desktop**: Draggable modals (drag by header, but not on close button)
- **Mobile**: Fixed position, dragging disabled (window.innerWidth <= 768)
- **Structure**: `.modal-overlay` → `.modal-container` → `.modal-header` + `.modal-content` + `.modal-footer`
- **Dual rendering**: Both table and card views rendered simultaneously, CSS controls visibility
- **Selection sync**: Table row selection syncs with card selection and vice versa

### Pagination Implementation
- JavaScript-driven pagination (not DataTables)
- Variables: `currentPage`, `pageSize`, `totalPages`, `totalElements`
- API response format: `{ data: { content: [...], totalPages: N, totalElements: M } }`
- UI elements: Previous/Next buttons, page number buttons (showing currentPage ±2), page info display
- Resets to page 0 when: search performed, page size changed, filters modified

### Pagination Fields in Response DTOs
`PortfolioResDto` and `PortfolioMainResDto` embed pagination metadata directly (`totalPages`, `totalElements`, `currentPage`, `pageSize`) rather than using a generic wrapper. When building list endpoints, the service sets these fields on the first element of the list (see existing portfolio services for the pattern).

## Common Patterns

### Adding New API Endpoints
1. Create DTO in `dto/` package
2. Add controller method in `controller/api/`
3. Implement service logic in `service/`
4. Update SecurityConfig if public endpoint needed
5. Use `ApiResponseDto.makeResponse()` for consistent responses (from common module)

### Working with QueryDSL
```java
// Inject JPAQueryFactory (configured in QueryDSLConfig)
private final JPAQueryFactory queryFactory;

// Use Q-classes from common module
QEntity entity = QEntity.entity;
List<Entity> results = queryFactory
    .selectFrom(entity)
    .where(entity.field.eq(value))
    .fetch();
```

### Adding Menu Items to Sidebar
1. Edit `src/main/resources/templates/fragments/header.html`
2. Add menu item with Material Symbol icon:
   ```html
   <li class="nav-item">
       <a data-bs-toggle="collapse" href="#menuId" class="nav-link text-dark">
           <i class="material-symbols-rounded opacity-5">icon_name</i>
           <span class="nav-link-text ms-1 ps-1">메뉴명</span>
       </a>
   </li>
   ```
3. Use `th:classappend` for dynamic menu activation based on `menuActive` and `subMenuActive`

### Frontend API + Alert Pattern
```javascript
// API calls always use error.message for user-facing errors
api.get('/endpoint')
    .then(data => { /* handle data.data */ })
    .catch(error => san.errorAlert(error.message || '오류가 발생했습니다.'));

// File upload with multipart/form-data
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('jsonBody', new Blob([JSON.stringify(data)], { type: 'application/json' }));
api.put('/endpoint', formData)
    .then(() => san.successAlert('저장되었습니다.', () => window.location.reload()))
    .catch(error => san.errorAlert(error.message));
```

### Search + Pagination Pattern
- State variables: `currentPage` (0-indexed), `pageSize`, `totalPages`, `totalElements`
- API response format: `{ data: { content: [...], totalPages: N, totalElements: M } }`
- Always reset `currentPage = 0` on search, filter change, or page size change
- Page numbers display: `currentPage ±2` range
- See existing page JS files (e.g., `portfolio.js`, `portfolio_main.js`) for full implementation

### Modal with Dual View (Table/Card) Pattern
- Both table rows and card views are rendered simultaneously
- CSS controls visibility: tables on desktop, cards on mobile (≤768px)
- Selection must sync between table rows and cards
- See `portfolio_main.js` for full implementation reference

## Data Field Naming Conventions

**Important:** Different API endpoints use different field names for the same concept:

- **Portfolio List API** (`/portfolio/list`): Uses `title` for portfolio title
- **Portfolio Main List API** (`/portfolio/main/list`): Uses `portfolioTitle` for portfolio title
- **Portfolio Main DTOs**:
  - `PortfolioMainReqDto`: For POST (registration) - requires `portfolioNo`, `orderNum`
  - `PortfolioMainUpdDto`: For PUT (update) - requires `portfolioMainNo`, `portfolioNo`, `orderNum`
  - `PortfolioMainResDto`: Response includes `portfolioMainNo`, `portfolioNo`, `portfolioTitle`, `orderNum`

When working with portfolio main functionality:
- Store both `portfolioMainNo` (for delete/update operations) and `portfolioNo` (for portfolio selection)
- Use `data-id` for `portfolioMainNo` and `data-portfolio-no` for `portfolioNo` in table rows
- DELETE endpoint: `/portfolio/main/{portfolioMainNo}`
- PUT/POST endpoints: `/portfolio/main` with appropriate DTO structure

## Production Infrastructure

admin shares the production server with the front app. The full setup is documented in the front repository's `CLAUDE.md` ("Production Infrastructure" and "Change History"). In short:

- Path: KT router → Synology NAS → Ubuntu container `WEB-NEW` → nginx (HTTPS termination) → admin `:8080`, front `:8090`
- Domain: `https://admin.saninvestment.kr` (HTTP redirects to HTTPS)
- TLS: Let's Encrypt certificate shared with the front domains, renewed daily by the DSM Task Scheduler task `certbot-renew`
- nginx admin 443 block has `client_max_body_size 500M;` for uploads
- Build: `JAVA_HOME=$(/usr/libexec/java_home -v 17) ./gradlew clean build -Pprofile=prod` (the default JDK on the dev machine is too new for Gradle 8.14)
- Diagnose CORS/proxy issues: a login POST with `Origin: https://admin.saninvestment.kr` should return 401 (bad credentials), not 403; another origin should return 403

**2026-12-12 HTTPS migration changes in this app**:
- `server.forward-headers-strategy: native` — fixes the 403 on login POST over HTTPS
- `auth.cookie.secure: true` in prod — `token` cookie (login, logout, expired token) is HTTPS-only
- `company.output.url` → `https://saninvestment.kr/business/card/verify`

## Working Guidelines

- **Multi-Module Dependency:** Always rebuild common module before admin module when entities change
- **Security:** Public endpoints must be explicitly added to SecurityConfig
- **Timezone:** All date/time operations use Asia/Seoul timezone
- **Profile:** Default profile is 'local' - ensure environment variables are set
- **Icons:** Use Material Symbols Rounded as primary icon system for consistency
- **File Uploads:** Always use api.js with FormData - it handles credentials and Content-Type automatically
- **Image URLs:** Server returns web-accessible paths (`/uploads/...`) not file system paths
- **Inline Styles:** Avoid inline styles in HTML - use CSS classes for all styling, including widths
- **Responsive Design:** Test on desktop (>768px) and mobile (≤768px) - modals behave differently
- **Badge Styling:** Always use shared badge classes (`.status-badge`, `.type-badge`) with consistent `min-height` and `line-height`
- **Error Messages:** Always use `error.message` to extract server error messages from api.js errors
- **Toast Notifications:** Use `san.toast(message, 'success', duration)` for non-blocking success messages
