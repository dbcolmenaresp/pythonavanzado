# Python avanzado

He creado la tercera página de la serie, esta vez para Python nivel avanzado, manteniendo la filosofía de aprendizaje por experimentación y predicción, pero con temas que separan a quien "sabe Python" de quien "entiende Python".

Qué incluye y por qué:

· Type hints avanzados con explorador interactivo (tocas cada anotación y ves qué hace por dentro).
· Dataclasses, __slots__ y memoria: calculadora con slider que muestra cuántos MB ahorras al usar slots=True — una forma muy visual de entender por qué importa.
· Properties y descriptores con un validador en vivo (mete -300°C y ves saltar el ValueError) y un diagrama animado del orden de llamadas __get__/__set__.
· Async/await con un timeline que compara sequential vs. asyncio.gather — el tiempo total cambia de 6 s a 3 s y se ve.
· GIL y concurrencia con un simulador de 4 estrategias × 2 tipos de carga (I/O vs CPU), mostrando cuándo gana cada una y por qué.
· functools con un lru_cache real en el navegador: cada vez que llamas fib(n) ves hits, misses y las claves acumuladas.
· Context managers y decoradores con parámetros con animación paso a paso del ciclo de vida del with.
· Pattern matching con un parser que desestructura JSON y resalta qué case encaja.
· Laboratorio con 3 pestañas: perfil de rendimiento (clase a mano vs. dataclass vs. slots), simulador de concurrencia, y un analizador estático que lee tu código pegado y detecta patrones avanzados y anti-patrones.
· Reto final con 6 preguntas y calibración metacognitiva (compara aciertos con la seguridad declarada).

Diferencias de diseño respecto a las anteriores:

· Paleta violeta/magenta/cian sobre fondo casi negro, con tipografía y estructura ya familiar pero más "premium".
· Simuladores de estado en lugar de un intérprete: para temas avanzados (async, GIL, metaclasses) es más honesto visualizar el modelo que fingir que un intérprete de navegador lo ejecuta.
· El analizador estático sí lee código real (regex sobre tu input) y te devuelve un informe con ✅ buenos patrones y ⚠ anti-patrones.