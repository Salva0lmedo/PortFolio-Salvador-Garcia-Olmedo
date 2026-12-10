# Portfolio — Salvador García Olmedo

Portfolio personal de **Salvador García Olmedo**, Desarrollador FullStack con especialización en IA y Big Data (Estepa, Sevilla).

Sitio estático de una sola página: todo el HTML, CSS y JavaScript vive en `index.html`, sin frameworks ni proceso de build.

## Estructura

```
.
├── index.html   # Página completa (HTML + CSS + JS embebidos)
├── fotoCV.png   # Foto de perfil
└── .gitignore
```

## Secciones

| # | Sección | Contenido |
|---|---------|-----------|
| — | **Hero** | Nombre, rol animado con efecto typewriter, tagline y CTAs |
| 01 | **Sobre mí** | Perfil, estadísticas con contador animado y pills de competencias |
| 02 | **Skills** | Frontend, Backend & APIs, Cloud & DevOps, IA & Big Data |
| 03 | **Experiencia** | Timeline profesional |
| 04 | **Formación** | Estudios y certificaciones |
| 05 | **Proyectos** | Proyecto destacado + grid filtrable (Web / IA / Big Data) |
| 06 | **Contacto** | Email, GitHub, LinkedIn y formulario (Formspree) |

### Experiencia

- **Desarrollador FullStack — AuroRA Intelligent Nutrition** (jun. 2026 – actualidad)
  Plataforma interna con Angular 19 + microservicios FastAPI (SQLAlchemy 2 async, MySQL, SQL Server), integración con la API de Claude y el ERP Sage 200, workers IMAP, APScheduler, portal B2B multiempresa con i18n, aplicaciones PHP 8.2 (producción/OEE, formulación, documentación de transporte según la Ley 9/2025) y despliegue en Windows Server (NSSM, Apache).
- **Desarrollador FullStack — MaquiControl SL** (mar. – jun. 2025)
  Módulos de gestión industrial con React, microservicios Node.js/Laravel/Django, CI/CD en GCP con Docker y optimización de consultas PostgreSQL.

### Formación

- Especialización en IA y Big Data — Campus Cámara de Comercio, Sevilla
- CFGS Desarrollo de Aplicaciones Web — IES Martínez Montañés, Sevilla
- Bachillerato científico-tecnológico — IES Ostippo, Estepa
- Inglés B2

### Proyectos

| Proyecto | Descripción | Stack |
|----------|-------------|-------|
| [NexusFlow](https://github.com/Salva0lmedo/NexusFlow) ⭐ | Dashboard de monitorización de microservicios en tiempo real (WebSockets, <50 ms) | React 19, Fastify, Socket.io, Prisma, PostgreSQL, TypeScript |
| SportMeet | Red social deportiva local con mapa interactivo y chat en tiempo real | Next.js, TypeScript, Prisma, Socket.io, PostgreSQL |
| Navegación Autónoma con A* | Pathfinding en grid 2D (A*, Dijkstra, BFS, Greedy) con visualización | Python, Flask, JavaScript |
| RL Study Optimizer | Optimización de sesiones de estudio con PPO y la curva del olvido | stable-baselines3, FastAPI, React |
| [Pipeline NLP — Sector Turístico](https://github.com/Salva0lmedo/LLM-Sector-Turistico) | BERT fine-tuneado (F1 86.1 %) + TinyLlama para responder reseñas | BERT, TinyLlama, PyTorch, scikit-learn |

## Funcionalidades

- **Tema claro/oscuro**, guardado en `localStorage` (`sgo-theme`)
- **Command palette** (`Ctrl/⌘ + K`) para navegar entre secciones, abrir enlaces y lanzar acciones
- **Modo reclutador**: oculta todo salvo Hero, Sobre mí, Experiencia y Contacto
- Efecto typewriter en el rol del hero
- Animaciones de entrada con `IntersectionObserver` y contadores animados
- Cursor personalizado y efecto tilt 3D en las tarjetas de proyecto
- Filtro de proyectos por categoría
- Navbar con resaltado de la sección activa y menú móvil
- Formulario de contacto enviado por [Formspree](https://formspree.io)
- Easter egg: código Konami (↑↑↓↓←→←→BA) → confeti

## Tecnologías

- HTML5, CSS3 (variables, grid, flexbox), JavaScript vanilla
- Google Fonts: Syne, Space Mono, DM Sans
- [canvas-confetti](https://github.com/catdad/canvas-confetti) (CDN)
- Formspree para el formulario

## Uso local

No hace falta instalar nada. Abre `index.html` en el navegador o sírvelo en local:

```bash
npx serve .
# o
python -m http.server
```

## Contacto

- GitHub: [Salva0lmedo](https://github.com/Salva0lmedo)
- LinkedIn: [salvador-garcia-3937a9390](https://www.linkedin.com/in/salvador-garcia-3937a9390/)
