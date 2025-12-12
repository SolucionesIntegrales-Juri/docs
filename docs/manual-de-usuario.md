# Manual de Usuario - SolucionesIntegrales-Juri

Versión: 1.0
Fecha: 2025-12-07

Resumen
Este manual de usuario explica cómo interactuar con las aplicaciones y microservicios del ecosistema SolucionesIntegrales-Juri desde la perspectiva de un usuario final o administrador funcional. Incluye guías de acceso, flujos de trabajo comunes, ejemplos y resolución de problemas.

Público objetivo\- Usuarios finales que usan la aplicación frontend
- Administradores funcionales que gestionan datos (clientes, contratos, vehículos)
- Soporte técnico y QA que necesiten reproducir problemas y validar funciones

Requisitos previos\- Acceso a la aplicación web (URL del frontend)
- Credenciales de usuario (usuario/password) o instrucciones para login con OAuth
- Permisos según rol para las secciones que requieran privilegios de administración

Acceso y autenticación\1. URL de acceso: https://app.solucionesintegrales-juri.com (reemplazar por la URL pública o del entorno de pruebas).
2. Login:
   - Ingrese su correo/usuario y contraseña en la pantalla de inicio de sesión.
   - Si la instalación usa OAuth, haga clic en 'Iniciar sesión con OAuth' y siga el flujo de autorización.
3. Recuperación/Restablecimiento de contraseña: botón '¿Olvidó su contraseña?' en la pantalla de login.
4. Roles y permisos: el sistema distingue al menos entre los roles: Usuario, Operador y Administrador. Consulte con administración para asignar roles.

Estructura general de la aplicación y navegación\- Barra superior: acceso al perfil, notificaciones y ajustes.
- Menú lateral: navegación por módulos (Inicio, Clientes, Contratos, Vehículos, Reportes, Administración).
- Panel principal: contexto del módulo seleccionado con tablas/listados y acciones.

Flujos de trabajo comunes\1) Registrar un nuevo cliente\   a) Menú > Clientes > Nuevo cliente.
   b) Rellenar formulario: nombre, documento, contacto, dirección y otros campos obligatorios.
   c) Guardar y confirmar.
   d) Verificar en la lista de clientes que el registro aparece correctamente.

2) Crear un contrato\   a) Menú > Contratos > Nuevo contrato.
   b) Asociar cliente y vehículo (si aplica), definir alcance, fechas y condiciones.
   c) Adjuntar documentación (si el módulo lo permite).
   d) Guardar y revisar estado del contrato.

3) Registrar/Asignar vehículo\   a) Menú > Vehículos > Nuevo vehículo.
   b) Ingresar matrícula, modelo, cliente asociado y datos técnicos.
   c) Guardar y confirmar asignación.

4) Generar un reporte\   a) Menú > Reportes.
   b) Seleccionar tipo de reporte, filtros (fechas, cliente, estado) y formato (PDF/CSV).
   c) Ejecutar y descargar o enviar por correo si está disponible.

Ejemplos prácticos (interacción con API)\Si necesita usar la API (por ejemplo para integraciones), aquí hay ejemplos básicos (reemplazar {BASE_URL} y tokens):

- Autenticación (OAuth):
  POST {BASE_URL}/oauth/token
  Body (x-www-form-urlencoded): grant_type=password&username={user}&password={pass}&client_id={id}&client_secret={secret}

- Listar clientes (requiere token de acceso):
  GET {BASE_URL}/api/clientes
  Headers: Authorization: Bearer {access_token}

- Crear cliente:
  POST {BASE_URL}/api/clientes
  Headers: Authorization: Bearer {access_token}
  Body (JSON): { "nombre": "ACME S.A.", "documento": "12345678", "contacto": "correo@ejemplo.com" }

Notas de uso y buenas prácticas\- No comparta credenciales ni tokens.
- Antes de operaciones masivas (importación/exportación), haga respaldo de datos si el entorno lo permite.
- Utilice entornos de prueba para validar integraciones y cambios en configuraciones.

Solución de problemas comunes\- Error al iniciar sesión: verificar credenciales y que el servicio de autenticación esté disponible.
- No aparecen datos en listados: comprobar permisos de usuario y filtros aplicados.
- Error al generar reporte: revisar logs del microservicio de reportes y verificar que la cola/procesos estén activos.

Preguntas frecuentes (FAQ)\Q: ¿Cómo recuperar mi contraseña?\A: Use el enlace '¿Olvidó su contraseña?' en la pantalla de login o contacte a soporte.

Q: ¿Quién administra los roles?\A: El equipo de administración del sistema o los administradores designados por la organización.

Glosario\- Cliente: entidad que recibe el servicio.
- Contrato: acuerdo documentado entre la empresa y el cliente.
- Vehículo: recurso gestionado asociado a clientes o contratos.

Contacto y soporte\- Para reportar incidencias: abrir un issue en el repositorio correspondiente (por ejemplo, en docs para documentación o en el repositorio del servicio afectado).
- Equipo de soporte: soporte@ejemplo.com (reemplazar por la dirección real).

Historial de cambios\- 1.0 (2025-12-07) — Versión inicial del manual de usuario.

Fin del manual de usuario