1er paso: He creado el prompt para crear la aplicación. El prompt es:

Crea una aplicación web estática para guiar una rutina de relajación de 10 minutos diseñada para reducir el estrés y promover el bienestar mental. 
La rutina de relajación está formada por cuatro pasos:
1. Respiración profunda** (3 min): Técnica de respiración 4-2-6 con animación visual
2. Relajación muscular** (3 min): Tensión y relajación progresiva de grupos musculares
3. Atención plena** (3 min): Ejercicio de mindfulness y concentración
4. Cierre positivo** (1 min): Reflexión de gratitud y cierre emocional
En cada paso, indica una breve descripción sobre el objetivo de ese paso y que beneficio se espera.
La aplicación debe tener los siguientes controles intuitivos:
1. Iniciar/Pausar/Continuar**: Control total del flujo de la rutina
2. Reiniciar**: Volver al inicio en cualquier momento
3. Progreso en tiempo real**: Barra de progreso y tiempo restante
4. Los tiempos predeterminados para cada paso debería ser diferentes dependiendo del momento del dia en que estamos abriendo la aplicación (mañana, mediodía, tarde o noche).
Debe proporcionar una série de ajustes personalizables:
- Sonidos: Activar/desactivar notificaciones de audio
- Notificaciones: Alertas del navegador al completar pasos
- Vibración: Feedback táctil en dispositivos móviles
- Duraciones: Personalizar la duración de cada paso (1-10 minutos)
- Tema: Modo claro/oscuro
Los ajustes se deben almacenar en LocalStorage
Requisitos de diseño de la aplicación web:
- Diseño responsive (optimizado para móvil y pc)
- Accesibilidad: compatible con lectores de pantalla y navegación por teclado.
- Usar CSS Grid y Flexbox cargando los ficheros desde un CDN.
- Web Audio API (para sonidos)
- Funcionar completamente en el lado del cliente, usando LocalStorage para los datos. Sin servidor web.
- Cualquier libreria, o fichero de fuentes, etc.. cargadas por CDN.
- Usar un diseño intuitivo y responsivo, con fuentes personalizadas vía google fonts, una paleta de colores profesional y basada en tonos de grises y azules oscuros. 7. Incluir todo el código HML, CSS y JavaScript en un solo archivo.
- Proporcionar instrucciones claras sobre cómo abrir y usar la aplicación 


Genera el código completo y asegúrate de que se pueda ejecutar haciendo doble clic en el archivo HTML resultante.

2o paso: Antes de ejecutar el prompt en la IA, he decidido pedir a ChatGPT que lo analice para validar si es suficientemente óptimo o hay puntos a mejorar.
El prompt usado ha sido:
Tienes un perfil de Software composer, y debes analizar este prompt para crear una aplicación y debes analizarlo para validar que es lo más óptimo posible para poder ejecutarlo y obtener lo que esperamos a partir de él. Analízalo y proponme las mejoras para optimizarlo de forma que pueda obtener la mejor solución posible. El prompt es: <<PROMPT del paso1>>

El resultado a este analisis por parte de ChatGPT ha sido:
Voy a revisar el prompt como si fuera una especificación de producto y de implementación: detectaré ambigüedades, riesgos técnicos al ejecutarlo en un único HTML local, y te devolveré una versión optimizada para que un generador de código produzca algo más sólido y predecible.

Pensó durante 8s

Sí. El prompt está bastante bien encaminado, pero mezcla objetivos funcionales, decisiones técnicas y requisitos ambiguos que pueden hacer que el generador produzca una app “bonita” pero no necesariamente robusta, accesible o coherente al ejecutarse con doble clic sobre un .html.

Lo que haría como Software composer es separar el análisis en 3 partes: lo que está bien, lo que puede fallar, y cómo reescribirlo para maximizar la probabilidad de obtener una solución correcta.

Análisis del prompt actual
Lo que está bien definido

Tu prompt ya acierta en varios puntos importantes:

Define claramente el objetivo funcional: una rutina guiada de relajación de 10 minutos.

Divide la experiencia en 4 pasos con duraciones base.

Pide controles principales de flujo.

Añade personalización persistente con LocalStorage.

Exige responsive, accesibilidad, funcionamiento 100% client-side y archivo único.

Pide compatibilidad con apertura por doble clic, lo cual es una restricción muy útil.

Eso da una buena base.

Problemas y ambigüedades del prompt

Aquí es donde conviene afinarlo.

1. Hay contradicción entre “10 minutos” y “duraciones personalizables 1-10 minutos”

Dices que la rutina está diseñada para durar 10 minutos, pero luego permites que cada paso pueda durar entre 1 y 10 minutos. Eso puede llevar a rutinas totales de 4 a 40 minutos.

Eso no es necesariamente malo, pero hay que decidir una de estas opciones:

Opción A: la rutina base es de 10 minutos, pero el usuario puede personalizarla libremente.

Opción B: el total siempre debe seguir siendo 10 minutos y al cambiar un paso se redistribuyen los demás.

Opción C: hay una duración recomendada de 10 minutos, pero se muestra el total real personalizado.

Ahora mismo no está especificado, y eso puede generar implementaciones inconsistentes.

Recomendación: indicar explícitamente qué debe pasar cuando el usuario cambie duraciones.

2. “Tiempos predeterminados diferentes según momento del día” está incompleto

Pides que las duraciones por defecto cambien según mañana, mediodía, tarde o noche, pero no defines:

qué rangos horarios corresponden a cada momento,

qué duración debe tener cada paso en cada franja,

si el total debe seguir siendo 10 minutos,

si esos valores se aplican solo la primera vez o en cada carga.

Sin eso, el modelo inventará una lógica arbitraria.

Recomendación: definir las franjas y los tiempos exactos.

Ejemplo:

Mañana: 06:00–11:59

Mediodía: 12:00–15:59

Tarde: 16:00–20:59

Noche: 21:00–05:59

Y luego dar un reparto concreto.

3. “Usar CSS Grid y Flexbox cargando los ficheros desde un CDN” no es técnicamente correcto

CSS Grid y Flexbox no se “cargan desde un CDN”; son características nativas del navegador.

Aquí parece que querías decir una de estas cosas:

usar layout con Grid y Flexbox,

cargar una librería CSS desde CDN,

o usar una fuente desde Google Fonts vía CDN.

Tal como está redactado, puede inducir a error.

Recomendación: cambiarlo por:

“Usar CSS Grid y Flexbox para el layout. Se permiten recursos externos únicamente vía CDN, como Google Fonts o iconos.”

4. “Sin servidor web” + “notificaciones del navegador” + “doble clic” puede tener limitaciones reales

Si abres un HTML con file://, algunas APIs del navegador pueden comportarse distinto según el navegador:

Notifications API normalmente requiere permiso explícito y puede tener restricciones.

Algunas funciones pueden requerir origen seguro en ciertos navegadores.

Web Audio API suele funcionar, pero a menudo necesita interacción del usuario antes del primer sonido.

Recursos CDN sí pueden cargar, pero solo si hay conexión a internet.

Esto no invalida la app, pero conviene dejarlo claro para que la implementación sea tolerante a fallos.

Recomendación: exigir manejo de degradación elegante:

si no hay permisos de notificación, mostrar alerta visual interna,

si no hay vibración, ignorarla sin error,

si el audio no puede inicializarse hasta interacción, activarlo al pulsar “Iniciar”.

5. Falta definir el comportamiento exacto del temporizador

No está detallado:

si al pausar se congela exactamente el segundo actual,

si al continuar retoma el paso actual,

si al reiniciar vuelve también a los valores por defecto o conserva ajustes,

si al terminar un paso avanza automáticamente al siguiente,

qué pasa al completar toda la rutina,

si se puede saltar un paso manualmente.

Un generador hará suposiciones.

Recomendación: especificarlo.

6. La accesibilidad está pedida, pero no concretada

“Compatible con lectores de pantalla y navegación por teclado” es correcto, pero insuficiente para que el resultado sea realmente accesible.

Faltaría indicar, por ejemplo:

uso de aria-live para anunciar cambios de paso,

foco visible,

etiquetas en controles,

contraste suficiente,

no depender solo del color,

soporte para prefers-reduced-motion.

Recomendación: convertir accesibilidad en requisitos verificables.

7. No se define la estructura visual mínima

Pides diseño intuitivo y profesional, pero un modelo puede producir algo demasiado simple o excesivamente decorativo.

Conviene definir una composición mínima:

encabezado,

tarjeta del paso actual,

animación/guía,

barra de progreso,

controles,

panel de ajustes,

resumen final.

8. No se define cómo debe ser la animación de respiración

Solo dices “animación visual” para 4-2-6. Eso puede salir de muchas formas. Para obtener algo consistente, conviene especificarlo.

Ejemplo:

un círculo que se expande 4 s,

mantiene tamaño 2 s,

se contrae 6 s,

acompañado de texto “Inhala / Mantén / Exhala”.

9. No se define qué sonidos deben existir

Pides activar/desactivar sonidos, pero no concretas si son:

sonido al iniciar,

sonido al completar fase de respiración,

sonido al cambiar de paso,

sonido final.

Recomendación: especificar un conjunto mínimo.

10. No se define cómo debe almacenarse LocalStorage

No es obligatorio, pero ayuda mucho pedir nombres de clave y estructura de datos para evitar resultados desordenados.

Qué mejoraría para hacerlo más óptimo
Mejoras funcionales

Añadiría estas precisiones:

La rutina tiene una duración base de 10 minutos, pero puede personalizarse.

El total mostrado debe recalcularse automáticamente según ajustes.

Cada paso debe avanzar automáticamente al siguiente al terminar.

Al finalizar la rutina, mostrar una pantalla final con mensaje positivo y opción de reiniciar.

Los ajustes se cargan al iniciar y se guardan automáticamente al cambiar.

Mejoras técnicas

Pondría estas restricciones para que el código generado sea más fiable:

HTML semántico.

CSS y JS embebidos en el mismo archivo.

Sin dependencias de build.

Sin frameworks.

Solo recursos externos por CDN para fuentes e iconos.

Debe funcionar en Chrome, Edge, Firefox y Safari modernos.

Debe degradar correctamente si Notifications/Vibration no están disponibles.

Mejoras UX

Pediría explícitamente:

texto claro por paso,

transición visual suave entre pasos,

indicador del paso actual y total de pasos,

temporizador global y temporizador del paso actual,

panel de ajustes colapsable en móvil,

botones grandes y accesibles.

Mejoras de accesibilidad

Añadiría:

navegación total por teclado,

aria-live="polite" para cambios de paso y tiempo importante,

role="progressbar" con atributos ARIA,

contraste AA,

soporte prefers-reduced-motion,

etiquetas visibles y accesibles para todos los controles.

Riesgos técnicos que conviene cubrir en el prompt

Para ejecutar por doble clic, yo incluiría estas condiciones explícitas:

No usar fetch local, módulos JS externos ni rutas relativas complejas.

No depender de backend.

No usar Service Worker.

No requerir instalación.

Manejar errores silenciosamente si una API no existe.

Solicitar permisos solo cuando haga falta, no al cargar la página.

Versión optimizada del prompt

Aquí te dejo una versión mucho más precisa y orientada a obtener una implementación buena a la primera.




Prompt optimizado

Crea una aplicación web estática en un único archivo HTML que guíe una rutina de relajación y bienestar mental. Debe poder ejecutarse haciendo doble clic sobre el archivo HTML, sin servidor y sin pasos de instalación.

Objetivo

La aplicación debe ofrecer una rutina guiada compuesta por 4 pasos, con temporizador, controles de reproducción, ajustes personalizables persistentes y diseño responsive y accesible.

Requisitos funcionales

La rutina tendrá estos 4 pasos, mostrados en este orden:

Respiración profunda

Duración base recomendada: 3 minutos

Técnica: respiración 4-2-6

Mostrar una animación visual clara: expandir al inhalar, mantener, contraer al exhalar

Mostrar instrucciones dinámicas: “Inhala”, “Mantén”, “Exhala”

Incluir una breve descripción del objetivo y beneficio esperado

Relajación muscular

Duración base recomendada: 3 minutos

Guiar tensión y relajación progresiva de grupos musculares

Incluir una breve descripción del objetivo y beneficio esperado

Atención plena

Duración base recomendada: 3 minutos

Guiar un ejercicio simple de mindfulness y concentración

Incluir una breve descripción del objetivo y beneficio esperado

Cierre positivo

Duración base recomendada: 1 minuto

Guiar una breve reflexión de gratitud y cierre emocional

Incluir una breve descripción del objetivo y beneficio esperado

Temporización adaptativa por momento del día

Al abrir la aplicación, si el usuario no ha personalizado duraciones, aplicar duraciones predeterminadas distintas según la hora local:

Mañana (06:00–11:59)
Respiración 2 min, Relajación muscular 3 min, Atención plena 3 min, Cierre positivo 2 min

Mediodía (12:00–15:59)
Respiración 3 min, Relajación muscular 2 min, Atención plena 3 min, Cierre positivo 2 min

Tarde (16:00–20:59)
Respiración 3 min, Relajación muscular 3 min, Atención plena 2 min, Cierre positivo 2 min

Noche (21:00–05:59)
Respiración 4 min, Relajación muscular 3 min, Atención plena 2 min, Cierre positivo 1 min

Estas duraciones deben sumar siempre 10 minutos.
Una vez que el usuario personalice las duraciones, usar las suyas y guardarlas en LocalStorage.

Controles de la rutina

Implementar controles intuitivos y visibles:

Iniciar

Pausar

Continuar

Reiniciar

Comportamiento esperado:

Al pulsar Iniciar, comienza la rutina desde el primer paso

Pausar detiene el temporizador exactamente en el estado actual

Continuar retoma desde el mismo punto

Reiniciar vuelve al primer paso y reinicia el tiempo

Al terminar un paso, la aplicación avanza automáticamente al siguiente

Al terminar toda la rutina, mostrar una pantalla o mensaje final de felicitación y bienestar

Información en tiempo real

Mostrar siempre:

paso actual y total de pasos

nombre del paso actual

descripción del objetivo y beneficio

tiempo restante del paso actual

tiempo restante total de la rutina

barra de progreso general

barra o indicador de progreso del paso actual

Ajustes personalizables

Crear un panel de ajustes accesible y responsive con persistencia en LocalStorage:

Sonidos: activar/desactivar sonidos generados con Web Audio API

Notificaciones: activar/desactivar alertas del navegador al terminar cada paso y al finalizar la rutina

Vibración: activar/desactivar vibración en dispositivos compatibles

Duraciones: permitir personalizar cada paso entre 1 y 10 minutos

Tema: claro/oscuro

Reglas:

Guardar todos los ajustes en LocalStorage

Cargar automáticamente los ajustes al abrir la app

Si el navegador no soporta notificaciones o vibración, no producir errores y desactivar esa función de forma elegante

Solicitar permiso de notificaciones solo cuando el usuario active esa opción o inicie la rutina

Requisitos de diseño

Diseño responsive, optimizado para móvil y escritorio

Interfaz limpia, profesional y relajante

Usar una paleta en grises y azules oscuros

Usar Google Fonts desde CDN

Usar CSS Grid y Flexbox para el layout

Botones grandes, claros y accesibles

Panel de ajustes cómodo en móvil

Animaciones suaves, no invasivas

Respetar prefers-reduced-motion

Accesibilidad

La aplicación debe ser usable con teclado y lectores de pantalla:

HTML semántico

foco visible

etiquetas accesibles en todos los controles

aria-live="polite" para anunciar cambios de paso y finalización

barra de progreso con atributos ARIA correctos

contraste suficiente

no depender solo del color para comunicar estado

Restricciones técnicas

Incluir todo el HTML, CSS y JavaScript en un solo archivo

Sin frameworks ni procesos de build

Funcionar completamente en el cliente

Sin backend

Sin necesidad de servidor local

Compatible con apertura directa mediante file://

Todos los recursos externos permitidos deben cargarse vía CDN

No usar fetch para archivos locales ni dependencias que impidan abrir el archivo con doble clic

Sonidos y feedback

Implementar con Web Audio API sonidos simples y suaves para:

inicio de rutina

cambio de paso

final de rutina

Implementar vibración breve al cambiar de paso y al finalizar, solo si está soportado y activado.

Entrega esperada

Genera el código completo listo para guardar como relajacion.html y ejecutar con doble clic.

Al final del código, añade un pequeño bloque visible o un comentario con instrucciones claras de uso:

cómo abrirlo

cómo iniciar la rutina

cómo cambiar ajustes

qué hacer si el navegador bloquea notificaciones

Por qué esta versión es mejor

Porque reduce las decisiones arbitrarias del generador y obliga a resolver bien:

la lógica temporal,

la persistencia,

la compatibilidad con file://,

la accesibilidad,

la degradación de APIs del navegador,

y la UX mínima esperada.

Así aumentas mucho la probabilidad de que el resultado final sea realmente usable y no solo una demo superficial.

Recomendaciones extra para que salga todavía mejor

Yo añadiría una de estas dos coletillas al prompt, porque suelen mejorar bastante la calidad del código:

Opción 1: pedir estructura limpia

Organiza el código JavaScript en funciones claras y separadas para temporizador, gestión de pasos, persistencia en LocalStorage, audio, notificaciones y renderizado de interfaz.

Opción 2: pedir robustez

Evita errores en consola, valida entradas del usuario y añade comentarios breves en el código en las partes importantes.

Mi valoración final

Tu prompt original es bueno a nivel conceptual, pero todavía no es óptimo a nivel de especificación ejecutable.
Le pondría aproximadamente:

Idea funcional: 8/10

Claridad técnica: 6/10

Probabilidad de obtener una solución sólida a la primera: 6.5/10

Después de optimizarlo como arriba: 9/10

Si quieres, te preparo ahora una versión todavía más afinada orientada específicamente a que un modelo genere mejor HTML/CSS/JS, o directamente te genero ya el archivo HTML completo siguiendo la versión optimizada.


paso 3: le he pedido a chatGPT:
prepara la versión afinada incluyendo lo que has comentado de solicitar estructura limpia y con robustez.


# Prompt afinado

