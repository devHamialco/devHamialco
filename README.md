<div align="center">
  <img src="./assets/banner.jpeg" alt="Miriam Alanis — devHamialco | Ingeniería de Software" width="100%" />

  <br />

  [![Correo](https://img.shields.io/badge/Correo-dev.hamialco%40gmail.com-00B4D8?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dev.hamialco@gmail.com)
  [![Ubicación](https://img.shields.io/badge/Ubicaci%C3%B3n-Mazatl%C3%A1n%2C%20MX-0A192F?style=for-the-badge&logo=googlemaps&logoColor=00B4D8)](https://github.com/devHamialco)
  [![Carrera](https://img.shields.io/badge/Ingenier%C3%ADa_de_Software-UAdeO-0077B6?style=for-the-badge&logo=academia&logoColor=white)](https://github.com/devHamialco)
  [![Enfoque](https://img.shields.io/badge/Enfoque-Arquitectura_%E2%80%A2_Compiladores_%E2%80%A2_Sistemas_Multiagente-03045E?style=for-the-badge)](#filosofía-de-ingeniería)
</div>

---

### Hola, soy **Miriam Alanis** (`@devHamialco`)

Estudiante de **Ingeniería de Software** con acentuación en **Desarrollo de Productos de Software Comercial y de Entretenimiento** en la *Universidad Autónoma de Occidente (UAdeO)*.

> **Ingeniería más allá de redactar prompts:** Hoy cualquiera puede pedirle un fragmento de código a un modelo de IA; **la Ingeniería de Software formal diseña arquitecturas deterministas, especificaciones verificables (`SRS`, `SAD`, `STP`), compiladores, transacciones relacionales atómicas y flujos multiagente controlados** capaces de sostenerse en producción.

---

## Filosofía de Ingeniería

Mi trabajo conecta **fundamentos formales de ciencias de la computación** con el **desarrollo integral de productos web, móviles e interactivos**:

- **Arquitectura y Diseño Formal Primero:** Arquitectura Limpia por capas, MVVM con `StateFlow` unidireccional, modelado C4, contratos OpenAPI y decisiones arquitectónicas documentadas (ADRs) antes de escribir código.
- **Sistemas e Internals de Lenguajes:** Análisis léxico, construcción de AST, análisis semántico, generación de bytecode propio, máquinas virtuales de pila y bucles de simulación determinista a `60 Hz` desacoplados del motor gráfico.
- **Calidad de Software (QA) y Seguridad por Diseño:** Suites automatizadas de pruebas unitarias y de integración (`Jest`, `Supertest`, `JUnit`, `unittest`), SQL parametrizado sin puntos ciegos de ORMs, autenticación RBAC con cookies `HttpOnly` JWT y pipelines de moderación con hashing perceptual (`dHash`).
- **Ingeniería Agéntica y Sistemas Multiagente (I+D Activo):** Diseño de arquitecturas orquestadas con múltiples agentes, ejecución interactiva en navegador (WASM / WebGL) y sistemas autoverificables donde la IA opera como un subsistema acotado y auditable, nunca como sustituto del rigor ingenieril.

---

## Casos de Estudio de Ingeniería Destacados

| Proyecto | Dominio y Arquitectura | Retos de Ingeniería Resueltos | Stack |
| :--- | :--- | :--- | :--- |
| **[Mural Maz Lince](https://github.com/devHamialco/MuralMazLince)** | **PWA Full-Stack y Moderación Híbrida**<br/>Monolito Modular + `SRS`/`SAD`/`STP` formales | Autenticación `HttpOnly` JWT multi-rol, esquema PostgreSQL de 12 tablas con SQL parametrizado, enrutamiento privado de contacto en servidor, moderación híbrida (`dHash` perceptual de 64 bits + Cloud Vision) y despliegue Docker multi-stage. | `React 18` `Node.js` `Express` `PostgreSQL 15` `Docker` `Jest` |
| **[Avellana](https://github.com/devHamialco/Avellana)** | **Lenguaje de Programación, Compilador y VM**<br/>Pipeline de Compilación en 5 Etapas + IDE | Lexer sensible a indentación con regex, Parser recursivo constructor de AST, Analizador Semántico de tipos/alcance, generador de Bytecode intermedio propio y Máquina Virtual de pila integrada con un IDE de escritorio. | `Python` `Compiladores` `AST` `Bytecode VM` `Tkinter` |
| **[Shoppiapp](https://github.com/devHamialco/Shoppiapp)** | **Plataforma Móvil Nativa de Comercio**<br/>MVVM Limpio + `StateFlow` Unidireccional | SQLite relacional multicuenta (migraciones `v1→v4`) con transacciones atómicas de checkout, precisión monetaria en centavos enteros, hashing de credenciales con salt, motor de reglas de cupones y geocodificación con mapas Nominatim/CARTO. | `Kotlin` `Jetpack Compose` `SQLite` `Coroutines` `JUnit 4` |
| **[ORIVEX: Protocolo de Retorno](https://github.com/devHamialco/Orivex-Protocolo-de-retorno)** | **Simulación Arcade de Escritorio**<br/>Arquitectura Limpia Estricta por Capas | Dominio de simulación determinista a `60 Hz` independiente del renderizado, cinemática orbital polar, subsistemas tácticos en tiempo real, pipeline de audio normalizado a `-16.0 dBFS` y empaquetado standalone con PyInstaller. | `Python 3.12` `Pygame` `NumPy` `FFmpeg` `unittest` |
| **[ECLIPSE](https://github.com/devHamialco/Eclipse)** & **[Señor Redención](https://github.com/devHamialco/Sr.Redencion)** | **Sistemas de Videojuegos Móviles Nativos y en Motor**<br/>Simulación `Canvas` con `deltaTime` y 2D Procedimental | **ECLIPSE:** Físicas en coordenadas polares a 60 FPS sobre `Canvas` de Jetpack Compose sin motores externos + `TextureView` por hardware.<br/>**Sr. Redención:** Generador procedimental de niveles en 6 canales con reglas de validación, control por acelerómetro y reciclaje de nodos en Godot 4.6. | `Kotlin` `Compose Canvas` `Godot 4.6` `GDScript` `Android` |
| **[MYR2D2](https://github.com/devHamialco/MYR2D2)** & **[EyMV](https://github.com/devHamialco/EyMV)** | **Automatización Determinista y Gráficos 3D Web**<br/>Máquina de Estados Local y WebGL | **MYR2D2:** Asistente local de WhatsApp sin APIs externas, impulsado por máquinas de estado deterministas con expresiones regulares y planificadores Pomodoro/cron.<br/>**EyMV:** Entornos y mundos virtuales 3D interactivos en navegador con `Three.js` y WebSockets. | `Node.js` `Three.js` `WebSockets` `Vite` |

---

## Matriz Técnica y Base Académica

Respaldada por un plan de estudios universitario de Ingeniería de Software que abarca **Sistemas Operativos, Arquitectura de Computadoras, Electrónica y Robótica Aplicada, Redes I–II, Ingeniería de Software I–III, Calidad de Software (10/10), Procesadores de Lenguaje, Sistemas Inteligentes, Programación Gráfica en 3D, Reconocimiento de Imágenes, Desarrollo de Inteligencia de Negocios (10/10) y Seguridad Informática**:

```text
Lenguajes y Compiladores :: Python • Kotlin • JavaScript (ES2024+) • GDScript • SQL • Lexers / AST / Stack VMs
Sistemas Web y Backend   :: React 18 • Vite • Node.js • Express • REST / OpenAPI • WebSockets • Three.js (3D/WebGL)
Móvil y Videojuegos      :: Android SDK • Jetpack Compose • Godot Engine 4 (2D/3D) • Pygame • Generación Procedimental
Datos e Infraestructura  :: PostgreSQL • SQLite (Migraciones y Transacciones Atómicas) • Docker (Multi-Stage) • Linux • Git
QA y Ciclo de Vida       :: SRS / SAD / DDC / PMP / STP • Jest & Supertest • JUnit • unittest • CI/CD & Calidad de Código
```

---

## Roadmap Actual de Ingeniería

Actualmente estoy diseñando y desarrollando una **Plataforma Interactiva de Portafolio e Ingeniería Multiagente** que integra:
1. **Orquestación Técnica Multiagente:** Agentes especializados para auditar artefactos arquitectónicos, telemetría de código y documentación técnica bajo límites deterministas.
2. **Ejecución Interactiva sin Instalación:** Llevando simulaciones de escritorio/móvil y pipelines de compilación (como *Avellana* y *ORIVEX*) directamente al navegador mediante sandboxes interactivos / WebAssembly para pruebas en vivo.
3. **Trazabilidad Completa del Ciclo de Vida y Panel Administrativo:** Vinculando productos funcionales con sus artefactos reales de ingeniería (`PRD`, `TRD`, `SAD`, esquemas relacionales y reportes de QA) gestionados desde un plano de control autenticado.

---

<details>
<summary><b>🌐 Read English Version — Software Engineering Profile</b></summary>

<br />

### Hi, I'm **Miriam Alanis** (`@devHamialco`)

**Software Engineering Undergraduate** specializing in **Commercial & Entertainment Software Products** at *Universidad Autónoma de Occidente (UAdeO)*, Mazatlán, Sinaloa, Mexico.

#### Engineering Philosophy
Anyone can ask an LLM to generate a code snippet; **formal Software Engineering designs deterministic architectures, verifiable specifications (`SRS`, `SAD`, `STP`), compilers, atomic relational transactions, security-by-design, and bounded multi-agent workflows** built for real-world reliability.

#### Featured Engineering Case Studies
- **[Mural Maz Lince](https://github.com/devHamialco/MuralMazLince):** Full-Stack campus PWA featuring multi-role `HttpOnly` JWT auth, a 12-table parameterized PostgreSQL schema, privacy-preserving server-side contact routing, hybrid AI + 64-bit perceptual `dHash` moderation, Jest/Supertest suites, and multi-stage Docker deployment.
- **[Avellana](https://github.com/devHamialco/Avellana):** Custom Spanish-syntax programming language with a complete 5-stage compilation architecture: indentation-aware Lexer, recursive AST Parser, Semantic type/scope analyzer, custom Bytecode generator, stack-based Virtual Machine, and integrated desktop IDE.
- **[Shoppiapp](https://github.com/devHamialco/Shoppiapp):** Native Android commerce app (`Kotlin` + `Jetpack Compose`) built on Clean MVVM & unidirectional `StateFlow`, featuring multi-account transactional SQLite (`v1→v4` migrations), integer-cent monetary precision, coupon engine, and OpenStreetMap/CARTO geocoding.
- **[ORIVEX: Protocolo de Retorno](https://github.com/devHamialco/Orivex-Protocolo-de-retorno):** Python desktop arcade simulation engineered with strict Clean Layered Architecture (`60 Hz` deterministic simulation domain decoupled from Pygame), real-time tactical subsystems, and a `-16.0 dBFS` normalized audio pipeline.
- **[ECLIPSE](https://github.com/devHamialco/Eclipse) & [Señor Redención](https://github.com/devHamialco/Sr.Redencion):** Zero-engine 60 FPS polar-coordinate simulation on Jetpack Compose `Canvas` (*ECLIPSE*) and constraint-based 6-channel procedural level generation with accelerometer physics in Godot 4.6 (*Señor Redención*).
- **[MYR2D2](https://github.com/devHamialco/MYR2D2) & [EyMV](https://github.com/devHamialco/EyMV):** Zero-API deterministic regex state-machine WhatsApp assistant in Node.js (*MYR2D2*) and interactive WebGL/Three.js 3D virtual environments (*EyMV*).

#### Contact
- **Email:** [dev.hamialco@gmail.com](mailto:dev.hamialco@gmail.com)
- **Location:** Mazatlán, Sinaloa, Mexico

</details>
