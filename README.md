# Documentación central - SolucionesIntegrales-Juri

Bienvenido al repositorio central de documentación del grupo de proyectos de SolucionesIntegrales-Juri. Este README agrupa y centraliza la documentación principal de cada repositorio asociado y explica cómo contribuir y dónde encontrar recursos.

Tabla de contenidos
- Repositorios y enlaces
- Estructura recomendada de la documentación
- Cómo contribuir
- Notas sobre lenguajes y despliegue
- Contacto

Repositorios y enlaces
A continuación están los repositorios principales y un breve resumen. Haz clic en el enlace para ir al repositorio correspondiente.

- docs — Repositorio de documentación central (este repositorio)
  - URL: https://github.com/SolucionesIntegrales-Juri/docs
  - Descripción: Lugar central para documentación transversal, guías de usuario y guías de contribución.

- deploy
  - URL: https://github.com/SolucionesIntegrales-Juri/deploy
  - Descripción: Scripts y configuraciones para despliegue y orquestación.

- fronted
  - URL: https://github.com/SolucionesIntegrales-Juri/fronted
  - Descripción: Aplicación frontend (TypeScript, CSS). Lenguajes principales: TypeScript (77.2%), CSS (22%).

- msvc-clientes
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-clientes
  - Descripción: Microservicio de clientes (Java).
  - Lenguajes: Java 99.2%, Dockerfile 0.8%.

- eureka-server
  - URL: https://github.com/SolucionesIntegrales-Juri/eureka-server
  - Descripción: Servidor Eureka para descubrimiento de servicios.
  - Lenguajes: Java 68.2%, Dockerfile 31.8%.

- msvc-reportes
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-reportes
  - Descripción: Microservicio de generación de reportes (Java).
  - Lenguajes: Java 99.7%, Dockerfile 0.3%.

- msvc-vehiculos
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-vehiculos
  - Descripción: Microservicio de gestión de vehículos (Java).
  - Lenguajes: Java 99.5%, Dockerfile 0.5%.

- msvc-users
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-users
  - Descripción: Microservicio de usuarios (Java).
  - Lenguajes: Java 96.8%, Dockerfile 3.2%.

- msvc-oauth
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-oauth
  - Descripción: Servicio de OAuth / autenticación (Java).
  - Lenguajes: Java 97.9%, Dockerfile 2.1%.

- api-gateway
  - URL: https://github.com/SolucionesIntegrales-Juri/api-gateway
  - Descripción: Gateway de API para enrutar peticiones entre microservicios (Java).
  - Lenguajes: Java 95.5%, Dockerfile 4.5%.

- msvc-contratos
  - URL: https://github.com/SolucionesIntegrales-Juri/msvc-contratos
  - Descripción: Microservicio de contratos (Java).
  - Lenguajes: Java 99.5%, Dockerfile 0.5%.

Estructura recomendada de la documentación en este repositorio
- /docs/README.md (este archivo)
- /docs/guia-de-instalacion.md - guía de instalación general
- /docs/arquitectura.md - diagrama y explicación de la arquitectura de microservicios
- /docs/<repositorio>.md - documentación específica de cada repositorio (por ejemplo, msvc-clientes.md)
- /docs/changelog.md - cambios relevantes y versiones

Cómo contribuir
1. Crea una rama basada en main con el prefijo docs/: por ejemplo, docs/add-msvc-clientes.
2. Añade o actualiza el archivo correspondiente en la carpeta /docs (p. ej. docs/msvc-clientes.md).
3. Incluye ejemplos de configuración, variables de entorno y comandos de build/run.
4. Abre un Pull Request describiendo los cambios y asociando referencias o issues si aplica.

Plantilla mínima para docs/<repositorio>.md
- Nombre del proyecto
- Propósito breve
- Lenguajes/tecnologías usados
- Cómo ejecutar localmente (comandos, variables de entorno)
- Endpoints principales (si aplica)
- Notas de despliegue
- Enlaces externos (CI, issues relevantes, wiki)

Notas sobre lenguajes y despliegue
- La mayoría de microservicios están implementados en Java y empaquetados con Docker para despliegue.
- El frontend está en TypeScript/CSS y tiene su propio pipeline de build.
- El repo deploy contiene scripts y plantillas para orquestación (Docker Compose / Kubernetes según corresponda).

Tareas sugeridas (por hacer)
- Añadir un archivo docs/arquitectura.md con diagramas de dependencias y comunicación entre servicios.
- Generar docs para cada microservicio con ejemplos de requests y respuestas para endpoints importantes.
- Documentar el pipeline de CI/CD y credenciales requeridas (sin incluir secretos).

Contacto
Para dudas sobre la documentación, abre un issue en este repositorio o contacta al equipo de desarrollo.

---

Esta actualización agrega un README centralizado con enlaces y una guía para organizar documentación por repositorio. Si quieres que incorpore automáticamente el contenido completo de los README actuales de cada repositorio dentro de este archivo, indícamelo y lo hago en la siguiente actualización.
