[README_BolsaEmpleo_SPA.md](https://github.com/user-attachments/files/30723884/README_BolsaEmpleo_SPA.md)
# Bolsa de Empleo — SPA (React + API REST con JWT)

Evolución de la Bolsa de Empleo hacia una arquitectura **desacoplada**: un **backend Spring Boot** que expone una **API REST protegida con JWT**, y un **frontend en React (Vite)** que consume esa API como una *Single Page Application*. Mismo dominio de negocio que la versión anterior (empresas, oferentes/candidatos y administrador), ahora con la lógica de presentación totalmente separada del servidor.

Proyecto desarrollado para el curso **Programación IV**.

## ✨ Funcionalidades

### Público (sin autenticación)
- Página de inicio con los últimos puestos publicados.
- Búsqueda de puestos por características/habilidades requeridas.
- Registro de nuevas empresas y de nuevos oferentes (candidatos); ambos quedan pendientes de aprobación.

### Administrador
- Aprobación de empresas y oferentes pendientes.
- Gestión del árbol jerárquico de características/habilidades.
- Generación de reportes en PDF de puestos publicados por mes/año.

### Empresa
- Publicación y edición de puestos (descripción, salario, visibilidad, requisitos con nivel mínimo por característica).
- Activar/desactivar y hacer público/privado cada puesto.
- Búsqueda de candidatos por puesto, con porcentaje de compatibilidad calculado automáticamente contra las habilidades de cada oferente.
- Consulta del detalle y currículum de un candidato.

### Oferente (candidato)
- Gestión de su perfil de habilidades (característica + nivel).
- Subida y descarga de su currículum en PDF.
- Consulta de los puestos activos disponibles.

*(La lógica de negocio y el algoritmo de compatibilidad candidato-puesto son los mismos que en la versión monolítica anterior; lo que cambia aquí es cómo se expone y se consume esa lógica.)*

## 🏗️ Arquitectura

Proyecto dividido en dos aplicaciones independientes que se comunican por HTTP:

```
Proyecto2-Progra4/
├── backend/     # API REST en Spring Boot (Java)
├── fronted/     # SPA en React + Vite (JavaScript)
└── uploads/     # Currículums (PDF) subidos por los oferentes
```

### Backend (`backend/`)

```
src/main/java/proyectoiv/backend/
├── logic/          # Entidades JPA + BolsaService (lógica de negocio) + ReporteService (PDF)
├── data/            # Repositorios Spring Data JPA
├── presentation/     # Controladores REST: AuthController, AdminController, EmpresaController,
│                      #  OferenteController, PublicoController — todos bajo el prefijo /api
├── security/         # SecurityConfig (JWT/OAuth2 Resource Server), JwtConfig, TokenService
└── config/           # SpaController — sirve el frontend compilado (index.html) para las rutas de la SPA
```

- **API REST stateless**: sin sesiones de servidor; cada petición se autentica con un token **JWT** (`Authorization: Bearer <token>`), validado con Spring Security **OAuth2 Resource Server** (decodificador Nimbus, algoritmo HS256).
- **`AuthController`** (`/api/auth/login`) valida credenciales contra Administrador, Empresa u Oferente (contraseñas con BCrypt) y devuelve un JWT junto con el rol y el nombre del usuario.
- **Autorización por rol** en `SecurityConfig`: `/api/admin/**` requiere `SCOPE_ADM`, `/api/empresa/**` requiere `SCOPE_EMPRESA`, `/api/oferente/**` acepta `SCOPE_OFERENTE` o `SCOPE_EMPRESA`.
- **CORS** habilitado explícitamente para el frontend en desarrollo (`http://localhost:5173`).
- **Persistencia**: Spring Data JPA + Hibernate sobre MySQL, igual que en la versión anterior.
- **Despliegue integrado**: `SpaController` reenvía las rutas de la SPA a `index.html`, permitiendo empaquetar el frontend compilado (`dist/`) dentro del propio backend (`packaging=war`) para servir todo desde un solo proceso en producción.

### Frontend (`fronted/`)

```
src/
├── pages/            # Una página por vista, organizadas por rol (admin/, empresa/, oferente/) + públicas
├── components/        # Navbar, Footer
├── context/           # AuthContext — maneja la sesión (token JWT) en memoria/localStorage
├── services/api.js    # Cliente HTTP centralizado: agrega el token a cada petición y maneja 401 (sesión expirada)
└── App.jsx            # Enrutamiento con react-router y rutas privadas por rol (PrivateRoute)
```

- **React 18 + React Router 7**, construido con **Vite**.
- El token JWT se guarda en `localStorage` y se adjunta automáticamente a cada llamada a la API; si el backend responde `401` (token vencido/ inválido), la sesión se limpia y el usuario es redirigido a `/login`.
- En desarrollo, Vite hace **proxy** de `/api` hacia `http://localhost:8080` (el backend), evitando problemas de CORS al trabajar localmente.
- Rutas protegidas por rol mediante el componente `PrivateRoute`, que verifica la sesión activa y el rol requerido antes de renderizar cada página de Empresa, Oferente o Admin.

## 🛠️ Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 22, Spring Boot 3.3, Spring Web, Spring Data JPA, Spring Security + OAuth2 Resource Server (JWT/Nimbus), Lombok, iText 5, MySQL |
| Frontend | React 18, React Router 7, Vite, JavaScript (ES modules) |

## 🚀 Cómo ejecutar el proyecto

### Requisitos
- JDK 22 o superior
- Node.js y npm
- MySQL Server

### 1. Backend

```bash
cd backend
# Ajusta credenciales de MySQL en src/main/resources/application.properties si es necesario
./mvnw spring-boot:run
```

El backend queda disponible en **http://localhost:8080** (la base de datos `bolsaempleo` se crea automáticamente si no existe). El script `bolsaempleo.sql` también está disponible por si prefieres crear el esquema manualmente.

### 2. Frontend

```bash
cd fronted
npm install
npm run dev
```

El frontend queda disponible en **http://localhost:5173**, con las peticiones a `/api` redirigidas automáticamente al backend.

### 3. (Opcional) Build de producción integrado

```bash
cd fronted
npm run build      # genera fronted/dist
```

Copiando el contenido de `dist/` a los recursos estáticos del backend, este puede servir tanto la API como la SPA desde un único proceso en el puerto 8080 (gracias a `SpaController`).

## 👥 Roles de prueba

Para acceder como Empresa u Oferente, primero regístrate desde el frontend público (`/registro/empresa` o `/registro/oferente`) y espera a que un Administrador apruebe la cuenta desde `/admin/empresas` u `/admin/oferentes`.

## 📄 Licencia

Proyecto académico desarrollado con fines educativos.
