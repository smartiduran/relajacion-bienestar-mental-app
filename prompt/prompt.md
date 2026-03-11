Crea una **aplicación web estática en un único archivo HTML** que guíe una **rutina de relajación y bienestar mental**. Debe poder ejecutarse **haciendo doble clic sobre el archivo HTML**, sin servidor, sin instalación y sin pasos adicionales de configuración.

La solución debe estar pensada para ser **usable, accesible, robusta y fácil de mantener**, no solo visualmente atractiva.

---

## Objetivo general

La aplicación debe ofrecer una rutina guiada de relajación compuesta por 4 pasos, con temporizador, progreso en tiempo real, controles de reproducción, ajustes persistentes y diseño responsive.

Debe funcionar completamente en el lado del cliente y guardar la configuración del usuario en `LocalStorage`.

---

## Estructura de la rutina

La rutina debe contener exactamente estos 4 pasos, en este orden:

### 1. Respiración profunda
- Duración base recomendada: **3 minutos**
- Técnica: **respiración 4-2-6**
- Debe mostrar una **animación visual clara y suave**:
  - expandir durante la inhalación,
  - mantener durante la pausa,
  - contraer durante la exhalación
- Debe mostrar instrucciones dinámicas visibles:
  - **Inhala**
  - **Mantén**
  - **Exhala**
- Debe incluir una breve descripción del objetivo del paso y el beneficio esperado

### 2. Relajación muscular
- Duración base recomendada: **3 minutos**
- Debe guiar una secuencia sencilla de tensión y relajación progresiva de grupos musculares
- Debe incluir una breve descripción del objetivo del paso y el beneficio esperado

### 3. Atención plena
- Duración base recomendada: **3 minutos**
- Debe guiar un ejercicio simple de mindfulness y concentración en la respiración, el cuerpo o el momento presente
- Debe incluir una breve descripción del objetivo del paso y el beneficio esperado

### 4. Cierre positivo
- Duración base recomendada: **1 minuto**
- Debe guiar una breve reflexión de gratitud y cierre emocional
- Debe incluir una breve descripción del objetivo del paso y el beneficio esperado

---

## Adaptación por momento del día

Cuando la aplicación se abra por primera vez, o cuando no existan duraciones personalizadas guardadas, debe asignar automáticamente duraciones predeterminadas según la hora local del usuario.

Usa estas franjas horarias:

- **Mañana:** 06:00–11:59
- **Mediodía:** 12:00–15:59
- **Tarde:** 16:00–20:59
- **Noche:** 21:00–05:59

Usa esta distribución por defecto:

- **Mañana**
  - Respiración profunda: 2 min
  - Relajación muscular: 3 min
  - Atención plena: 3 min
  - Cierre positivo: 2 min

- **Mediodía**
  - Respiración profunda: 3 min
  - Relajación muscular: 2 min
  - Atención plena: 3 min
  - Cierre positivo: 2 min

- **Tarde**
  - Respiración profunda: 3 min
  - Relajación muscular: 3 min
  - Atención plena: 2 min
  - Cierre positivo: 2 min

- **Noche**
  - Respiración profunda: 4 min
  - Relajación muscular: 3 min
  - Atención plena: 2 min
  - Cierre positivo: 1 min

Estas duraciones deben sumar siempre **10 minutos**.

Una vez que el usuario personalice las duraciones, la aplicación debe usar esas duraciones personalizadas en las siguientes aperturas.

---

## Controles principales

La aplicación debe tener controles intuitivos, visibles y accesibles para:

- **Iniciar**
- **Pausar**
- **Continuar**
- **Reiniciar**

### Comportamiento esperado
- **Iniciar** debe comenzar la rutina desde el primer paso
- **Pausar** debe detener el temporizador exactamente en el punto actual
- **Continuar** debe reanudar desde el mismo punto
- **Reiniciar** debe volver al inicio de la rutina y reiniciar el estado temporal
- Al terminar un paso, la aplicación debe pasar automáticamente al siguiente
- Al finalizar toda la rutina, debe mostrarse un estado final con un mensaje positivo de cierre y la opción de volver a empezar

---

## Información visible en tiempo real

La interfaz debe mostrar de forma clara y actualizada:

- el **nombre del paso actual**
- el **número de paso actual y el total de pasos**
- la **descripción breve del objetivo**
- el **beneficio esperado**
- el **tiempo restante del paso actual**
- el **tiempo restante total de la rutina**
- una **barra de progreso global**
- un **indicador o barra de progreso del paso actual**

---

## Ajustes personalizables

La aplicación debe incluir un panel de ajustes accesible y responsive con persistencia en `LocalStorage`.

### Ajustes requeridos

- **Sonidos**
  - activar/desactivar sonidos
  - implementar sonidos suaves usando **Web Audio API**

- **Notificaciones**
  - activar/desactivar alertas del navegador al completar cada paso y al finalizar la rutina

- **Vibración**
  - activar/desactivar feedback táctil en dispositivos compatibles

- **Duraciones**
  - permitir personalizar la duración de cada paso entre **1 y 10 minutos**

- **Tema**
  - permitir cambiar entre **modo claro y modo oscuro**

### Reglas de comportamiento
- Todos los ajustes deben guardarse automáticamente en `LocalStorage`
- Los ajustes deben cargarse automáticamente al abrir la aplicación
- Si el navegador no soporta notificaciones, vibración o alguna API usada, la aplicación no debe fallar ni mostrar errores críticos
- Si el usuario activa notificaciones, solicitar permiso solo en ese momento o al iniciar la rutina si fuera necesario
- Si el navegador deniega permisos, mostrar una alternativa visual no intrusiva dentro de la aplicación

---

## Requisitos de diseño

La interfaz debe ser limpia, profesional, intuitiva y relajante.

### Requisitos visuales
- diseño **responsive**, optimizado para móvil y escritorio
- paleta basada en **grises y azules oscuros**
- tipografía moderna y legible cargada desde **Google Fonts**
- uso de **CSS Grid y Flexbox** para la maquetación
- botones amplios y claros
- panel de ajustes cómodo de usar en móvil
- tarjetas o bloques visuales bien separados
- animaciones suaves y no agresivas
- soporte para `prefers-reduced-motion`

### Estructura visual recomendada
La aplicación debe incluir como mínimo estas áreas:
- encabezado con título y subtítulo breve
- bloque principal con el paso actual
- área de animación o guía visual
- temporizadores y progreso
- zona de controles
- panel de ajustes
- mensaje o pantalla final de cierre

---

## Accesibilidad

La aplicación debe ser usable con teclado y compatible con lectores de pantalla.

### Requisitos mínimos de accesibilidad
- usar **HTML semántico**
- navegación completa por teclado
- foco visible en todos los controles interactivos
- etiquetas claras y accesibles en botones, switches e inputs
- usar `aria-live="polite"` para anunciar cambios importantes como cambio de paso o fin de rutina
- la barra de progreso debe tener atributos ARIA adecuados
- contraste suficiente entre texto y fondo
- no depender exclusivamente del color para indicar estados
- incluir textos comprensibles para tecnologías de asistencia

---

## Requisitos técnicos

### Restricciones obligatorias
- Incluir **todo el HTML, CSS y JavaScript en un solo archivo**
- No usar frameworks
- No usar procesos de build
- No usar backend
- No usar almacenamiento remoto
- Debe funcionar completamente del lado del cliente
- Debe ser compatible con apertura directa mediante `file://`
- Todos los recursos externos permitidos deben cargarse por **CDN**
- No usar `fetch` para cargar archivos locales
- No usar módulos o dependencias que impidan ejecutar el archivo con doble clic

### Compatibilidad esperada
El resultado debe funcionar razonablemente bien en navegadores modernos como:
- Chrome
- Edge
- Firefox
- Safari

---

## Sonidos y feedback

Implementar sonidos suaves con **Web Audio API** para:
- inicio de rutina
- cambio de paso
- final de rutina

Implementar vibración breve:
- al cambiar de paso
- al finalizar la rutina

La vibración debe ejecutarse solo si:
- el dispositivo la soporta
- el usuario la ha activado

---

## Persistencia en LocalStorage

Guardar de forma estructurada al menos:
- tema
- sonidos activados/desactivados
- notificaciones activadas/desactivadas
- vibración activada/desactivada
- duraciones personalizadas de cada paso

Usar claves claras y consistentes en `LocalStorage`.

---

## Robustez y calidad del código

Organiza el JavaScript en funciones o bloques claramente separados para:

- inicialización de la aplicación
- gestión del estado
- temporizador
- gestión de pasos
- renderizado de interfaz
- persistencia en `LocalStorage`
- audio
- notificaciones
- vibración
- gestión de eventos de usuario

Además:

- valida todas las entradas del usuario
- evita errores en consola
- maneja con seguridad los casos en que alguna API no esté disponible
- evita duplicar lógica innecesariamente
- usa nombres de variables y funciones claros
- añade comentarios breves y útiles en las partes importantes del código
- mantén una estructura limpia, legible y mantenible

---

## Entrega esperada

Genera el **código completo** listo para guardar como un archivo llamado, por ejemplo, `relajacion.html`.

Debe poder ejecutarse haciendo doble clic sobre el archivo HTML.

Al final del archivo, incluye una sección visible con **instrucciones claras de uso** explicando:
- cómo abrir la aplicación
- cómo iniciar la rutina
- cómo pausar, continuar y reiniciar
- cómo cambiar los ajustes
- qué hacer si el navegador bloquea las notificaciones

---

## Instrucción final al generador

Genera una solución completa, funcional, accesible, robusta y bien estructurada.  
No entregues pseudocódigo ni explicaciones generales: entrega directamente el **archivo HTML completo con todo el CSS y JavaScript embebido**.