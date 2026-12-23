# Gymphone
Fitness WebApp
🏋️‍♂️ GymPhone
​GymPhone es una aplicación web de entrenamiento funcional, kettlebells, calistenia e híbrido diseñada para móvil, 100 % offline y autocontenida en un único archivo HTML (index.html / GymPhone_v9_88.html).
​No requiere instalación, servidores ni conexión a internet: las ilustraciones de los ejercicios, los avisos sonoros, el control de pantalla activa y el almacenamiento de tu progreso funcionan directamente desde el navegador de tu teléfono.
​✨ Características principales
​📚 Catálogo de 140 ejercicios ilustrados
​Organizados en 6 patrones de movimiento y clasificados por nivel (Básico, Intermedio, Avanzado):
​Bisagra / Cadena Posterior
​Pierna (Sentadilla / Zancada)
​Empuje (Hombro / Pecho)
​Tracción / Potencia
​Core / Estabilidad / Carry
​Cardio / Metabólico
​Filtros de equipamiento disponibles:
​Todo (Kettlebells + Peso Corporal + Barra/Anillas + Wall Ball)
​Todas las Kettlebells (1 y 2 KB) o Solo 1 Kettlebell
​Peso Corporal / Barra y Anillas o Solo Peso Corporal (sin barra)
​TRX / Suspensión
​🎲 Modo Libre (Generador de WODs)
​Crea sesiones equilibradas al instante evitando repetir patrones o familias de movimiento en la misma rutina:
​Formatos de entrenamiento:
​EMOM (Cada minuto)
​AMRAP (Máximas rondas)
​Por Rondas (For Time)
​Tabata / Intervalos
​Series (Fuerza / Hipertrofia): con modo Normal o Superseries A/B (alterna parejas A1/A2, B1/B2... descansando al final de cada pareja).
​Estilos de selección:
​🎲 Variado (Por nivel): ruleta ponderada con variedad y ejercicios alternativos.
​🧱 Solo Básicos (Clásico): prioriza movimientos compuestos fundamentales.
​Control total: cambia cualquier ejercicio individualmente (↻), reordena tarjetas, amplía las ilustraciones y guarda tus rutinas en Favoritas.
​📅 Plan Coach (Ciclos progresivos de 8 o 12 semanas)
​Un entrenador estructurado por bloques (Base, Carga, Pico y Descarga) que se abre automáticamente al iniciar la app si tienes un plan activo:
​Programas incluidos:
​General / Híbrido (3, 4 o 5 días/semana).
​Journey Básicos (8 o 12 semanas).
​Journey HYROX (5 días/semana: 3 días de estaciones específicas con Wall Balls, Burpees y Farmer Carries + 2 días de Carrera/Bici, semana de Taper y Día de Carrera).
​Ajuste adaptativo por sensaciones (RPE): al terminar cada sesión indicas si fue Fácil, En su punto o Muy duro, y el Coach regula el volumen y la intensidad de las siguientes sesiones.
​Progresión automática de ejercicios: cadenas progresivas para pierna, empuje (suelo, barra y anillas), tracción (barra y anillas), cadena posterior en anillas, core en suspensión y kettlebells.
​WOD Benchmark: pruebas fijas de control en las semanas 4, 8 y 12 para medir tu evolución.
​Modo Express (10–12 min): versión reducida para días con poco tiempo.
​Alternativa Carrera / Bici: intercambia los días de carrera por bicicleta con un toque.
​⏱️ Modo Entrenamiento y Calentamiento a pantalla completa
​Calentamiento guiado (5 min): 15 bloques de 20 segundos (Movilidad, Cardio y Activación) adaptados automáticamente al enfoque del día (Full Body, Tren Superior o Tren Inferior). Al pulsar iniciar sesión, la app te pregunta si deseas calentar antes.
​Cronómetro inteligente: cuenta atrás de preparación, descansos automáticos, vista previa del siguiente ejercicio y avance por toque en pantalla.
​Audio offline + vibración: avisos generados mediante Web Audio API (con botón de silencio) que no interrumpen tu música.
​Pantalla siempre activa (NoSleep / Wake Lock): evita que el móvil se bloquee durante el entreno tanto en https:// (API nativa Wake Lock) como en archivos locales (vídeo mudo embebido que no pausa tu reproductor de música).
​🛠️ Personalización y registro
​🦺 Chaleco lastrado (6–20 kg): interruptor desplegable que indica y adapta los ejercicios compatibles con lastre.
​🦵 Modo «Sin impacto»: excluye saltos y rebotes con un toque y adapta también el calentamiento guiado.
​⚖️ Registro de carga por ejercicio: guarda el peso habitual de cada movimiento para verlo siempre en la tarjeta y en la pantalla de entreno.
​📖 Historial y Favoritas: guarda automáticamente los últimos 30 entrenamientos con tiempo, rondas, sensaciones y notas.
​☀️ / 🌙 Tema Claro y Oscuro: interfaz clara cálida anti-halo y modo oscuro.
​💾 Copias de seguridad: todos los datos se guardan en localStorage con soporte para exportar e importar copias en .json.
​🚀 Cómo usar GymPhone
​Opción 1: Uso local (100 % offline)
​1. Descarga el archivo GymPhone_v9_88.html en tu teléfono u ordenador.
​2. Ábrelo directamente con Chrome, Safari o tu navegador móvil habitual.
​3. (Opcional) Añádelo a la pantalla de inicio para acceder como una app nativa.
​Opción 2: Despliegue en Netlify / Web estática
​1. Utiliza el paquete GymPhone_v9_88_netlify.zip (contiene index.html en la raíz).
​2. Arrastra el .zip en Netlify Drop o súbelo a cualquier alojamiento estático (GitHub Pages, Vercel, Cloudflare Pages).
​3. Al servirse bajo https://, la app aprovechará la API nativa de Wake Lock del navegador.
​🧩 Arquitectura técnica
​Stack: HTML5, CSS3 (variables CSS + tema claro/oscuro) y JavaScript puro (Vanilla JS), sin dependencias externas.
​Almacenamiento: localStorage para planes activos, progresiones, cargas por ejercicio, favoritas, historial y preferencias (chaleco, sin impacto, estilo libre, tema).
​Portabilidad: Todo el código, estilos, audio sintético y recursos gráficos (base64) residen en un único archivo.