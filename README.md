<h1 align="center">Hola, soy Jose Carlos 👋</h1>
<h3 align="center">Desarrollador full-stack · <code>cHeKaDev</code></h3>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Ionic-3880FF?style=flat&logo=ionic&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI%20%2F%20DeepSeek-412991?style=flat&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/AL%20%2F%20Business%20Central-002050?style=flat&logo=microsoft&logoColor=white" />
</p>

Desarrollo software de principio a fin. Soy Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM) y tengo un Máster en Desarrollo con IA de BigSchool, certificado por la Universidad Isabel I. Desde junio de 2026 trabajo en mi propio estudio, ChekNologies, ayudando a economizar recursos y buscando soluciones a tareas complejas o repetitivas en empresas.

Antes de dedicarme al desarrollo pasé más de quince años entre sistemas informáticos y producción industrial, nueve de ellos dirigiendo equipos y digitalizando procesos.

La mayoría de mis repositorios son **privados** (código de clientes/proyectos propios), pero aquí abajo tienes el detalle real de cada uno. Si quieres ver código, escríbeme y te doy acceso. Abiertos ya: [D&D con IA como Master](https://github.com/checacs/TFM_dnd_IA-Master_Game), [gestión documental con LLM](https://github.com/checacs/Gestion_Documental_base_LLM_OpenAI) y [ejercicios de Java desde cero](https://github.com/checacs/Ejercicios_desde_0_Java).

---

### 🐾 VetClinic — TFG
Mi primer proyecto y al que más cariño le tengo ya que está desarrollado enteramente por mí con muchísimas horas dedicadas (quebraderos de cabeza y mucha ansiedad hasta conseguir un resultado óptimo) y para un sector que me toca muy de cerca.

Suite de tres repos: `apiclinica` (NestJS + MongoDB, JWT + roles Admin/Trabajador/Cliente, módulo de IA con vector store de OpenAI), `clinica_crud` (panel Angular) y `appMovil` (app Ionic/Angular para clientes, con chat IA). Trabajo Fin de Grado — proyecto académico, sin el mismo proceso de specs que los demás.

---

## 🤖 Cómo trabajo con IA
Los proyectos marcados con 🤖 están construidos con IA como colaborador de desarrollo, no como autocompletado. El proceso es siempre el mismo y queda en el propio repo:

- **Se especifica antes de programar**: objetivo, quién lo usa y criterios de aceptación numerados. La spec manda; si algo no encaja al implementar, se cambia la spec primero.
- **Por fases cerradas**: no se empieza la siguiente hasta que la anterior está hecha, probada y comiteada aparte.
- **TDD de verdad**, no tests al final.
- **Arquitectura hexagonal** en todos: cambiar de proveedor —modelo de IA, base de datos, pasarela de pago— es escribir un adaptador, no tocar el negocio.
- **Y lo que no se ha medido, no se afirma.** Cada decisión queda escrita con su porqué y la medición que la justifica.

Hasta dónde llega esto: **CodeConsensus** —ahí abajo— automatiza este mismo proceso de revisión con varias IAs discutiendo entre ellas.

---

## 🧩 Ecosistema ChekNologies

Tres repos independientes que forman el mismo producto: captación (web + agente de voz IA), gestión interna (ERP) y trabajo en calle (app móvil).

### 🌐 Web ChekNologies 🤖
Landing page en Next.js (App Router) + TypeScript, sin librerías de UI — CSS puro con variables de marca. Integra un **agente de voz y chat con IA** —Retell o ElevenLabs, intercambiables sin tocar la web— y los leads que capta llegan solos al ERP interno. Tiene además un blog propio que publica por calendario.

### 🏢 CRM/ERP interno 🤖 (`demo-crm-erp`)
Panel interno para gestionar los leads que entran por el agente de voz, más clientes, proveedores, productos con inventario, pedidos y facturación.

Empezó entero en Next.js y **rehice el backend en Spring Boot a propósito**, para acercarlo al stack real de un puesto de backend Java — decisión documentada, no casualidad.


### 📱 CRM Móvil 🤖
App Android para que el equipo comercial consulte leads, clientes y agenda desde la calle. Cada comercial tiene su propia sesión, revocable sin tocar a los demás, y según el rol se entra o no se entra aunque la contraseña sea correcta.

Expo / React Native.

### 🖥️ Infraestructura propia: todo el ecosistema corre en mi homelab
Casi nada de esto vive en un PaaS de terceros: corre en un servidor propio con Ubuntu Server administrado por mí, expuesto por HTTPS sin abrir ni un puerto del router. La web pública se queda deliberadamente en Vercel, para no arriesgar la disponibilidad de lo que ve un cliente.

---

## 🧪 Más productos propios

### 🧾 BCMio — ERP de contabilidad y facturación para pymes españolas 🔒 🤖
**En desarrollo activo, y el más grande de todos.** Un programa de gestión con la contabilidad de verdad debajo: contabilidad, ventas, compras, inventario y tesorería, donde cada factura, cada cobro y cada cierre dejan su asiento y el libro diario cuadra. Está hecho a imagen del núcleo de **Microsoft Dynamics 365 Business Central** con localización española, así que es también con lo que estoy aprendiendo cómo funciona un ERP por dentro.

Lleva el IVA español entero —no solo el 21 %: recargo de equivalencia, inversión del sujeto pasivo, intracomunitarias, exportaciones, importaciones con DUA y bienes de inversión—, los **modelos 303, 349, 111 y 190 con su fichero oficial de presentación**, los **libros registro de facturas expedidas y recibidas con el XML del suministro inmediato (SII)**, la retención de IRPF, el cierre del ejercicio y la **conciliación bancaria** del extracto que descarga cualquier banco.

Las facturas se corrigen como manda la ley: abonos totales o parciales, rectificar solo el precio, un abono que rectifica varias facturas, rappels por volumen y la modificación de la base por impago o concurso del cliente. El libro diario es inmutable: un asiento no se edita ni se borra nunca, se anula con su contrario y los dos se quedan. Cada usuario ve solo las áreas que tiene asignadas.

Más de 2.100 tests unitarios y más de 300 de integración contra base de datos real.

---

### 🧰 MicroApps — [apps.cheknologies.com.es](https://apps.cheknologies.com.es) 🔒 🤖
Una web con varias apps que se usan desde el navegador, sin instalar nada: una cuenta, carrito y **pago real con PayPal**. En producción.

**Para profesionales y autónomos** — *Mis clientes*, la libreta de clientes de verdad (lo que hablaste con cada uno y qué toca hacer con él), y *Vencimientos*, que avisa por correo antes de que caduquen seguros, ITV, revisiones o contratos.

**Para cualquiera** — *Impostor*, *Estudia con tu mascota*, *Cuentas claras* y *Equipos*.

---

### 📈 Broker — inversión automatizada 🔒 🤖
Sistema que aplica una estrategia de inversión por su cuenta y enseña en todo momento qué hace y por qué. **Ninguna variante opera con dinero real**: están midiéndose en papel, en paralelo, para saber si la estrategia aguanta antes de arriesgar nada. Proyecto de aprendizaje con capital pequeño — no es asesoramiento financiero ni promete beneficios.


---

### 🩺 Asistente veterinario de apoyo al diagnóstico 🔒 🤖
**En desarrollo.** El veterinario describe un caso y la herramienta le devuelve diagnósticos diferenciales y opciones de tratamiento **sacados únicamente de una biblioteca de obras de referencia veterinarias**, cada afirmación con su libro, su edición y su **página**. La decisión clínica es siempre del veterinario.

Lo que define este proyecto no es lo que hace: es lo que se niega a hacer. Lo que no se puede señalar en una página concreta de un libro no se responde; si dos libros discrepan se enseñan las dos posturas; y si la biblioteca no da para contestar, la respuesta es que no da. Nada sale a internet: ni la biblioteca, ni los casos consultados.

---

### 📄 RAG de Facturas con IA 🔒 🤖
Banco de pruebas del módulo de IA documental de ChekNologies: subes facturas, las indexa y responde preguntas sobre ellas en lenguaje natural, con un mapa visual para ver cómo se agrupan los documentos. Lee también las escaneadas.

Integrado con el ERP interno.

### 🛒 TPV Tienda 🔒 🤖
Punto de venta con control de stock para un PC con Windows, con **instalador nativo propio**: doble clic y se queda corriendo como servicio, sin pedirle nada a quien lo usa. Emite tickets y facturas en PDF y lee códigos de barras. También está desplegado en el homelab, porque existen las dos opciones.

Preparado de cara a la normativa **Veri\*Factu**, obligatoria en España en 2027.

---

### 🐾 El universo BloxPet — [bloxpet.cheknologies.com.es](https://bloxpet.cheknologies.com.es/) 🔒 🤖
**Tu imaginación tiene poderes.** Un pequeño mundo de fantasía donde las criaturas no vienen hechas: las inventa tu hijo. Las diseña, las colecciona y las saca a combatir.

**Pensado para niños y para jugar en familia**: se juega desde el navegador, sin instalar nada.

Qué criaturas hay, qué saben hacer y qué pasa cuando dos se encuentran en la arena o las historias con las que puedes interactuar no las voy a contar aquí. **[Entra y descúbrelo →](https://bloxpet.cheknologies.com.es/)**

En desarrollo aunque funcional.

---

## 🧰 Otros proyectos

- **🤝 CodeConsensus** 🔒 🤖 — varias IAs locales debaten un problema, una propone código y las demás lo critican y votan; nada se da por bueno si no pasa sus tests y su linter en un sandbox de verdad.
- **🎲 [D&D con IA como Master](https://github.com/checacs/TFM_dnd_IA-Master_Game)** 🤖 — Trabajo Fin de Máster: una partida de rol dirigida por IA, con las reglas de combate aplicadas por código y no dejadas al criterio del modelo. **Repo público.**
- **📣 Agente de visibilidad** 🔒 🤖 — redacta las publicaciones de la marca, yo las apruebo a mano y entonces las publica él solo en LinkedIn, Instagram y Facebook según calendario.
- **🎨 Generación de imágenes en local** 🤖 — modelos de difusión corriendo en mi propia GPU, con un chat propio por delante, para no pagar por un servicio de imágenes.
- **💬 Mensajería interna de clínica** 🔒 🤖 — chat en tiempo real para una clínica veterinaria, con los mensajes y las imágenes cifrados.
- **🎙️ Actas** 🔒 🤖 — grabas la reunión desde el móvil y te despreocupas: el teléfono solo graba, y en cuanto hay WiFi sube el audio él solo. En el servidor se transcribe, **se separa quién dice cada cosa** y se devuelve el acta —decisiones, tareas, plan, puntos clave, dudas abiertas y riesgos—, donde **cada punto cita la línea exacta de la conversación en la que se apoya**: las citas que no existen se tiran, y lo que se queda sin ninguna se marca como afirmación del modelo, no de los presentes. Transcripción, separación de voces y redacción del acta corren en mi propia GPU, sin pagar por API.

---

## 📊 Actividad

<p align="center">
  <img src="https://github-readme-stats-seven-pi-94.vercel.app/api?username=checacs&show_icons=true&count_private=true&theme=default&cache_bust=1" />
</p>

---

## 📫 Contacto

- ✉️ checacs@gmail.com
- 💻 [github.com/checacs](https://github.com/checacs)
