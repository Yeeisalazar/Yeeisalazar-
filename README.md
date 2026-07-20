# ¡Hola! Soy Yeimy Salazar 👋

### Desarrollo soluciones digitales y automatizaciones para problemas reales

Me interesa transformar procesos repetitivos en herramientas simples, especialmente cuando una persona debe registrar la misma información más de una vez, trabajar desde el teléfono o convertir datos dispersos en una acción concreta.

He construido productos para **salud domiciliaria**, **microemprendimientos**, **gestión de redes sociales** y **servicios de formación**. Trabajo desde la comprensión del problema hasta una versión funcional, publicada y lista para probar con usuarios.

Actualmente desarrollo con JavaScript y TypeScript, React, Next.js, Supabase, PostgreSQL, funciones serverless, PWA e integraciones con modelos de IA.

---

## Proyectos destacados

### 🍽️ LUA POS — Plataforma integral para restaurantes

Mi proyecto más grande: un sistema POS multiempresa que conecta la operación completa de un restaurante, desde la toma del pedido hasta el cierre de caja y el análisis del negocio.

**Problema que resuelve:** evita administrar pedidos, cocina, cobros e inventario en herramientas separadas. Cada rol trabaja en su propia vista y la información avanza por un flujo operativo común.

- Toma de pedidos por mesa, retiro o despacho desde la vista de garzón.
- Gestión de cocina con estados pendiente, en preparación y listo.
- Módulo de retiro y entrega de pedidos.
- Apertura, cobro, emisión de tickets, cierre y cuadratura de caja.
- Inventario de insumos, recetas y alertas de stock bajo.
- Menú editable y carta digital mediante código QR.
- Usuarios con roles de administración, garzón, cocina y caja.
- Administración multiempresa y configuración por negocio.
- Paneles de ventas, métricas operativas y analítica SaaS.
- Envío del reporte de cierre de caja por correo.

**Stack:** Next.js, React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Zustand, Recharts, Resend y Vercel.

**Estado:** plataforma funcional en evolución. El código se mantiene privado mientras continúa su desarrollo.

---

### 🩺 Ronda — Asistente para visitas domiciliarias en Atención Primaria

> **Prototipo en prueba.** Herramienta personal para asistir al profesional de salud durante visitas domiciliarias en Atención Primaria (APS), reduciendo la carga administrativa sin reemplazar el criterio clínico.

Ronda acompaña al profesional **antes, durante y después** de una visita domiciliaria: prepara el resumen del paciente, permite registrar la atención en segundos —por voz o texto— y genera una nota de evolución estructurada lista para copiar al sistema de registro.

**Problema que resuelve:** en Atención Primaria, gran parte del tiempo se destina a evoluciones manuales, registros duplicados, seguimientos y documentación. Ronda busca devolver ese tiempo: ordena, resume y prepara borradores, pero el profesional siempre revisa, corrige y aprueba.

**Flujo:** preparación del paciente → registro guiado durante la visita → revisión profesional → nota estructurada → resumen para SAC.

[Ver aplicación](https://ronda-yei.vercel.app/)

<details>
<summary><strong>Ver funcionalidades, privacidad y detalles técnicos</strong></summary>

#### Funcionalidades

- **Ficha de paciente** con nombres, apellidos, RUT, edad, contacto, dirección y antecedentes.
- **Importación desde foto:** lectura mediante visión por IA del listado de pacientes por visitar, con revisión manual obligatoria antes de agregar.
- **Registro rápido:** botones de estado —paciente o familiar presente, educación realizada y derivación— y captura de signos vitales.
- **Alertas de signos vitales:** marca presión arterial, glicemia, saturación, frecuencia cardíaca y temperatura fuera de rango como orientación para que el profesional evalúe.
- **Relato por voz o texto:** dictado mediante reconocimiento de voz del navegador o escritura manual para registrar con discreción.
- **Nota de evolución estructurada:** genera un borrador con motivo, hallazgos, signos vitales, acciones y pendientes, siempre editable antes de guardar.
- **Derivación por profesional:** permite elegir enfermera, médico, nutricionista, psicólogo/a, asistente social, TENS, dentista, kinesiólogo/a, matrona u otro destino y genera el seguimiento pendiente.
- **Resumen listo para SAC:** produce un informe con identificación, listo para copiar, exportar a PDF o descargar como archivo `.txt`.
- **Historial de visitas** por paciente.

#### Privacidad y límites del prototipo

La privacidad de los datos de salud se trató como una decisión de diseño consciente:

- Los datos se guardan localmente en el navegador mediante `localStorage`, sin servidor central ni base de datos compartida.
- Compartir el enlace no expone la información registrada: cada navegador comienza con la aplicación vacía.
- La IA no reemplaza el criterio clínico. Solo organiza, resume, recuerda y propone borradores.
- Una versión productiva o compartida requeriría autenticación, almacenamiento seguro, control de acceso, trazabilidad y cumplimiento de la **Ley 21.719** y la **Ley 20.584** en Chile.

**Apto para pruebas personales con datos ficticios; no apto para usar datos reales de terceros hasta resolver el marco de cumplimiento.**

#### Stack y funcionamiento

- **Frontend:** HTML, CSS y JavaScript vanilla en un archivo autocontenido.
- **Voz:** Web Speech API del navegador.
- **IA opcional:** API de Anthropic para leer listados desde fotografías y mejorar notas.
- **Modo local:** las notas estructuradas, el registro y la exportación funcionan sin IA.
- **Despliegue:** Vercel con función serverless como proxy, evitando exponer la API key en el frontend.

**Estado:** prototipo funcional en prueba en terreno. Los próximos pasos incluyen pautas estructuradas por tipo de visita y análisis del marco de cumplimiento para un eventual uso institucional.

</details>

---

### 🧺 [FeriAPP](https://github.com/Yeeisalazar/FeriAPP) — Cuaderno inteligente para feriantes

PWA para microemprendedores que centraliza el registro de productos, ventas y sobrantes. Convierte esos datos en métricas y recomendaciones para decidir cuánto preparar en la próxima jornada.

- Funciona desde el teléfono y mantiene un modo local/offline.
- Sincroniza información con Supabase al iniciar sesión.
- Integra Google OAuth, PostgreSQL y un panel administrativo.
- Protege la integración de IA mediante una función serverless con validación de sesión.
- Incluye recomendaciones por reglas cuando la IA no está disponible.

**Stack:** HTML, CSS, JavaScript, PWA, Service Worker, Supabase, PostgreSQL y API de Anthropic.

[Ver demo](https://feri-app-gamma.vercel.app/) · [Ver código](https://github.com/Yeeisalazar/FeriAPP)

---

### 📣 Empleado Digital — CM con IA *(en desarrollo)*

Aplicación para ayudar a pequeños negocios a organizar la creación de contenido para redes sociales. El onboarding registra información del negocio, público objetivo y tono de marca para construir una memoria reutilizable y generar contenido más coherente.

- Registro e inicio de sesión.
- Onboarding guiado de tres pasos.
- Perfil de negocio y voz de marca persistidos en Supabase.
- Base preparada para generación de contenido con IA e imágenes.

**Stack:** Next.js, React, TypeScript, Tailwind CSS, Supabase, Anthropic SDK y Replicate.

**Estado:** prototipo en construcción; autenticación y onboarding implementados.

---

### 🎓 [Yeshivah Nezer](https://github.com/Yeeisalazar/Yeshivah-Nezer)

Sitio institucional para programas de formación, servicios, testimonios, donativos y solicitudes de inscripción. Incluye carrito de solicitudes, formularios conectados a correo y respaldo mediante WhatsApp.

**Stack:** HTML, CSS, JavaScript, funciones serverless, Resend y Vercel.

[Ver sitio](https://yeshivah-nezer.vercel.app/) · [Ver código](https://github.com/Yeeisalazar/Yeshivah-Nezer)

---

## Cómo trabajo

1. Entiendo el proceso actual y dónde se repite trabajo.
2. Diseño un flujo corto que funcione desde el dispositivo real del usuario.
3. Construyo un prototipo y lo conecto con datos, correo o IA cuando agrega valor.
4. Publico una versión funcional para probarla y mejorarla con feedback.

## Tecnologías

![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

## Contacto

[GitHub](https://github.com/Yeeisalazar) · [Correo](mailto:yeimysalazarduran@gmail.com)

> “Construir software también es escuchar bien el problema antes de escribir la primera línea.”
