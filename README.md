# 🚀 Custom Agents Marketing - Antigravity 2.0

Arquitectura avanzada y jerárquica de **Custom Agents (Agentes Personalizados)** diseñada para **Google Antigravity 2.0 / Antigravity CLI**. Este sistema automatiza la investigación, conceptualización y creación de contenidos para estrategias de marketing digital multicanal (Instagram, TikTok y LinkedIn).

---

## 📌 Tabla de Contenidos
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Diagramas de Arquitectura y Flujos](#-diagramas-de-arquitectura-y-flujos)
  - [1. Estructura Jerárquica de Agentes](#1-estructura-jerárquica-de-agentes)
  - [2. Flujo de Ejecución y Delegación](#2-flujo-de-ejecución-y-delegación)
  - [3. Ciclo de Creación con el Agente Taller (Workshop)](#3-ciclo-de-creación-con-el-agente-taller-workshop)
- [Roles y Funciones del Equipo](#-roles-y-funciones-del-equipo)
  - [Nivel 0: Meta-Agente](#nivel-0-meta-agente-arquitecto)
  - [Nivel 1: Dirección y Orquestación](#nivel-1-dirección-y-orquestación)
  - [Nivel 2: Especialistas de Canal](#nivel-2-especialistas-de-canal)
  - [Nivel 3: Subagentes Ejecutores](#nivel-3-subagentes-ejecutores)
- [Guía de Configuración (`contexto-empresa.txt`)](#-guía-de-configuración-contexto-empresatxt)
- [Cómo Usar en Antigravity CLI](#-cómo-usar-en-antigravity-cli)

---

## 📂 Estructura del Proyecto

```text
custom-agents-marketing/
├── README.md                           # Documentación completa del sistema
├── contexto-empresa.txt                # Archivo maestro con identidad y lineamientos de marca
└── directorio-agentes/
    ├── agent-workshop.md               # Meta-Agente: Creador y Diseñador de Agentes
    ├── director-marketing.md           # Agente Maestro: Director de Marketing y Orquestador
    │
    ├── instagram/                      # Squad de Instagram
    │   ├── especialista-instagram.md   # Coordinador de Estrategia Instagram
    │   ├── investigador-instagram.md   # Investigador de Tendencias y Ganchos Virales
    │   ├── creador-reels-instagram.md  # Guionista de Reels (Retención y SEO)
    │   └── creador-carruseles-instagram.md # Diseñador de Carruseles y Prompts Visuales
    │
    ├── tiktok/                         # Squad de TikTok
    │   ├── especialista-tiktok.md      # Coordinador de Estrategia Nativa TikTok
    │   ├── investigador-tiktok.md      # Investigador de Audios y Tendencias
    │   └── creador-reels-tiktok.md     # Guionista de Videos Cortos (15-60s)
    │
    └── linkedin/                       # Squad de LinkedIn
        ├── especialista-linkedin.md    # Coordinador de Marca Personal y B2B
        ├── investigador-linkedin.md    # Investigador de Debates e Insights
        └── creador-contenidos-linkedin.md # Redactor de Storytelling y Thought Leadership
```

---

## 📊 Diagramas de Arquitectura y Flujos

### 1. Estructura Jerárquica de Agentes

```mermaid
graph TD
    classDef meta fill:#4A148C,stroke:#BA68C8,stroke-width:2px,color:#fff;
    classDef director fill:#1A237E,stroke:#5C6BC0,stroke-width:2px,color:#fff;
    classDef channel fill:#004D40,stroke:#26A69A,stroke-width:2px,color:#fff;
    classDef worker fill:#263238,stroke:#90A4AE,stroke-width:1px,color:#fff;

    Workshop["🛠️ agent-workshop<br/><b>(Meta-Agente Creador)</b>"]:::meta
    Director["👔 director-marketing<br/><b>(Agente Principal / Orquestador)</b>"]:::director
    Context[("📄 contexto-empresa.txt<br/><b>(Base de Conocimiento)</b>")]

    Context -.-> Director
    Workshop -.->|Diseña y Construye| Director

    %% Canal Instagram
    EspIG["📸 especialista-instagram<br/><b>(Líder de Canal)</b>"]:::channel
    InvIG["🔍 investigador-instagram"]:::worker
    ReelIG["🎬 creador-reels-instagram"]:::worker
    CarIG["🖼️ creador-carruseles-instagram"]:::worker

    %% Canal TikTok
    EspTT["🎵 especialista-tiktok<br/><b>(Líder de Canal)</b>"]:::channel
    InvTT["🔍 investigador-tiktok"]:::worker
    ReelTT["📱 creador-reels-tiktok"]:::worker

    %% Canal LinkedIn
    EspLI["💼 especialista-linkedin<br/><b>(Líder de Canal)</b>"]:::channel
    InvLI["🔍 investigador-linkedin"]:::worker
    PostLI["✍️ creador-contenidos-linkedin"]:::worker

    %% Relaciones
    Director --> EspIG
    Director --> EspTT
    Director --> EspLI

    EspIG --> InvIG
    EspIG --> ReelIG
    EspIG --> CarIG

    EspTT --> InvTT
    EspTT --> ReelTT

    EspLI --> InvLI
    EspLI --> PostLI
```

---

### 2. Flujo de Ejecución y Delegación

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Director as 👔 Director de Marketing
    participant Instagram as 📸 Squad Instagram
    participant TikTok as 🎵 Squad TikTok
    participant LinkedIn as 💼 Squad LinkedIn

    Usuario->>Director: Asignar objetivo de campaña / contenido
    Note over Director: Carga contexto-empresa.txt<br/>y define estrategia general
    
    par Delegación Concurrente
        Director->>Instagram: Delegar estrategia y activos visuales
        Director->>TikTok: Delegar guiones dinámicos y audios virales
        Director->>LinkedIn: Delegar artículos y posts de autoridad B2B
    end

    Note over Instagram: Investigador analiza tendencias<br/>Creadores generan Reels & Carruseles
    Note over TikTok: Investigador mapea sonidos<br/>Creador redacta videos cortos
    Note over LinkedIn: Investigador analiza debates<br/>Creador redacta copy de autoridad

    Instagram-->>Director: Entregables de Instagram validados
    TikTok-->>Director: Entregables de TikTok validados
    LinkedIn-->>Director: Entregables de LinkedIn validados

    Note over Director: Revisa coherencia de marca,<br/>ajusta y consolida resultados
    Director-->>Usuario: Entrega Plan y Contenido Integral listo para publicar
```

---

### 3. Ciclo de Creación con el Agente Taller (Workshop)

```mermaid
flowchart LR
    User([Usuario]) -->|1. Solicita nuevo equipo/rol| Workshop[🛠️ agent-workshop]
    Workshop -->|2. Define YAML, Tools y Prompts| Generator[Generación de Agentes]
    Generator -->|3. Crea archivos .md| Files[(directorio-agentes/)]
    Generator -->|4. Registra en Runtime| System[Antigravity Subagent Engine]
    System -->|5. Listo para invocar| Team[Equipo de Agentes Activo]
```

---

## 👥 Roles y Funciones del Equipo

### Nivel 0: Meta-Agente (Arquitecto)
* **`agent-workshop`**: Especializado en programar, estructurar y configurar nuevos subagentes con sus permisos, herramientas y contratos de entrada/salida.

### Nivel 1: Dirección y Orquestación
* **`director-marketing`**: Es el único punto de contacto estratégico con el usuario. Lee el contexto de la empresa, divide la carga de trabajo entre canales y produce el reporte final consolidado.

### Nivel 2: Especialistas de Canal
* **`especialista-instagram`**: Dirige la producción visual y estética (Reels, Carruseles e Historias).
* **`especialista-tiktok`**: Especialista en lenguaje nativo, retención rápida en los primeros 3 segundos y viralidad orgánica.
* **`especialista-linkedin`**: Focalizado en reputación B2B, networking profesional, debate y captación de clientes.

### Nivel 3: Subagentes Ejecutores
| Agente | Canal | Herramientas | Rol Principal |
| :--- | :--- | :--- | :--- |
| **`investigador-instagram`** | Instagram | `search`, `read_url_content` | Analiza competencia, hooks visuales y formatos en auge. |
| **`creador-reels-instagram`** | Instagram | `read`, `write` | Escribe guiones segundo a segundo con notas de edición. |
| **`creador-carruseles-instagram`** | Instagram | `read`, `write`, `generate_image` | Diseña carruseles y prompts para generación visual de imágenes. |
| **`investigador-tiktok`** | TikTok | `search`, `read_url_content` | Detecta audios en tendencia y dinámicas de retención. |
| **`creador-reels-tiktok`** | TikTok | `read`, `write` | Redacta guiones ágiles de 15-60s optimizados para retención. |
| **`investigador-linkedin`** | LinkedIn | `search`, `read_url_content` | Mapea debates del sector y estadísticas para artículos. |
| **`creador-contenidos-linkedin`** | LinkedIn | `read`, `write` | Redacta publicaciones persuasivas con formato de lectura fácil. |

---

## ⚙️ Guía de Configuración (`contexto-empresa.txt`)

Edita el archivo [`contexto-empresa.txt`](contexto-empresa.txt) para proveerle a los agentes toda la información necesaria:
1. **Identidad de Marca:** Nombre, misión, visión y valores.
2. **Propuesta de Valor:** Productos, servicios, beneficios y diferenciales.
3. **Público Objetivo:** Demografía, puntos de dolor e intereses.
4. **Tono de Voz:** Estilo comunicativo y directrices editoriales.
5. **Canales:** Enlaces y cuentas oficiales.

---

## 💻 Cómo Usar en Antigravity CLI

1. **Configurar el contexto de tu marca** en `contexto-empresa.txt`.
2. **Invocar al Director de Marketing** dándole una instrucción general:
   > *"Director de Marketing, genera la campaña de lanzamiento del producto X para el mes próximo en Instagram, TikTok y LinkedIn."*
3. El sistema activará automáticamente los subagentes en paralelo y te devolverá el plan completo con guiones, copies y prompts de diseño listos.

---
*Desarrollado con el ecosistema de Custom Agents para Google Antigravity 2.0.*
