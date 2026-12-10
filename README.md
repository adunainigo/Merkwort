<div align="center">

<img src="icons/icon-512.png" alt="Logo de Vokabeln" width="128" height="128">

# Vokabeln

**Vocabulario de alemán con repetición espaciada, en tu móvil y sin conexión.**

[![Abrir la app](https://img.shields.io/badge/Abrir_la_app-6c4cf1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://adunainigo.github.io/Merkwort/)

![PWA](https://img.shields.io/badge/PWA-instalable-6c4cf1)
![Algoritmo](https://img.shields.io/badge/algoritmo-FSRS--5-b45cf6)
![Sin dependencias](https://img.shields.io/badge/dependencias-0-success)
![Offline](https://img.shields.io/badge/funciona-sin_conexi%C3%B3n-informational)
![Idioma](https://img.shields.io/badge/interfaz-espa%C3%B1ol-f06aa6)

</div>

---

Vokabeln es una aplicación web progresiva (PWA) para aprender vocabulario de alemán. La desarrollé para preparar mis cursos de alemán (A2.2 → B1.1) con un objetivo concreto: estudiar cada día **exactamente lo que estoy a punto de olvidar**, y nada más.

Se instala desde el navegador como una app más, sin pasar por la App Store, y funciona sin conexión. No hay servidor ni cuentas: **todos los datos se guardan en el propio dispositivo**.

## Índice

- [Características](#características)
- [Empezar a usarla](#empezar-a-usarla)
- [Cómo funciona el aprendizaje](#cómo-funciona-el-aprendizaje)
- [Vocabulario incluido](#vocabulario-incluido)
- [Importar vocabulario propio](#importar-vocabulario-propio)
- [Arquitectura](#arquitectura)
- [Desarrollo](#desarrollo)
- [Despliegue y actualizaciones](#despliegue-y-actualizaciones)

## Características

- 🧠 **Repetición espaciada con FSRS-5**, el algoritmo que usa Anki, aplicado por separado a cada habilidad: reconocer la palabra, escribirla, su artículo y, en los verbos irregulares, sus formas.
- 🎯 **Calificación automática**: la app deduce lo bien que sabías la palabra por tu acierto y tu tiempo de respuesta, sin que tengas que puntuarte.
- 🎮 **Nueve modos de juego**: Tarjetas, Test, Escribir, Der · Die · Das, Contrarreloj, Agrupa sinónimos, Une antónimos, Verbos irregulares y Refuerzo.
- ⚠️ **Detección de puntos débiles**: palabras problemáticas, parejas de palabras que confundes y artículos que más fallas.
- 🗂️ **Organización por nivel, lección, tema y etiqueta**, con filtros en todos los modos de juego.
- 📈 **Estadísticas y motivación**: historial completo, XP, racha diaria, medallas y retos semanales.
- 📴 **Offline y privada**: funciona sin conexión y los datos nunca salen del dispositivo.
- 💾 **Copias de seguridad** exportables, y copias automáticas antes de cualquier migración de datos.

## Empezar a usarla

La app está publicada en **https://adunainigo.github.io/Merkwort/**.

**iPhone (Safari)**
1. Abre el enlace en **Safari**. Desde otros navegadores o desde WhatsApp no se puede instalar.
2. Toca **Compartir** (el cuadrado con la flecha hacia arriba) → **Añadir a pantalla de inicio**.
3. Abre la app desde el icono nuevo. La primera vez carga el vocabulario; a partir de ahí funciona sin conexión.

**Android (Chrome)**
1. Abre el enlace en Chrome.
2. Menú **⋮** → **Instalar app** (o **Añadir a pantalla de inicio**).

> [!IMPORTANT]
> La app instalada guarda sus datos aparte del navegador. Usa siempre el icono de la pantalla de inicio y **exporta una copia de vez en cuando** (Ajustes → Exportar copia). En iOS, si borras el icono se borran también los datos.

## Cómo funciona el aprendizaje

### Una memoria por habilidad

Reconocer *der Flohmarkt* (alemán → español), saber decirlo (español → alemán) y recordar que es *der* son habilidades distintas, así que cada una tiene su propio estado de memoria. Los verbos irregulares añaden una cuarta: sus formas (*fährt, ist gefahren*).

Las habilidades se **desbloquean en orden**. Primero se aprende a reconocer la palabra. Cuando la recuerdas un día posterior al que la aprendiste y su estabilidad es de al menos 3 días, se desbloquean la escritura, el artículo y las formas, con un máximo de 10 desbloqueos al día.

### El modelo de memoria (FSRS-5)

Para cada habilidad, la app guarda dos valores:

| Valor | Significado |
|---|---|
| **Estabilidad** | Días que el recuerdo aguanta en la memoria. |
| **Dificultad** | Lo que te cuesta esa palabra en concreto, de 1 a 10. |

Con ellos calcula la **probabilidad de que recuerdes la palabra hoy** y programa el siguiente repaso para el día en que esa probabilidad baje al **90 %** (configurable). Cada acierto aumenta la estabilidad y aleja el siguiente repaso; un fallo la reduce y lo acerca. El intervalo máximo es de 180 días, y se añade una pequeña variación aleatoria para que los repasos no se acumulen en el mismo día.

### Calificación automática

| Nota | Cuándo se aplica |
|---|---|
| 1 · Otra vez | Respuesta incorrecta. |
| 2 · Difícil | Acierto lento (más del doble de tu tiempo medio) o escrito con un error de diéresis aceptado. |
| 3 · Bien | Acierto normal. |
| 4 · Fácil | Acierto rápido escribiendo. |

El Test de cuatro opciones y Der · Die · Das nunca dan «Fácil», porque ahí acertar es más sencillo. En Contrarreloj el tiempo no cuenta, y en Tarjetas te evalúas tú con los cuatro botones.

### La sesión diaria

El **Repaso de hoy** se construye en este orden:

1. **Repasos pendientes**, empezando por lo que estás más cerca de olvidar.
2. **Hasta 10 palabras nuevas**, por orden de lección y empezando por tu nivel actual. Si hay más de 100 repasos atrasados, no entran palabras nuevas hasta que bajes la cola.
3. **Un hueco de refuerzo** con hasta 3 palabras problemáticas, aunque no les toque.

Las preguntas se mezclan evitando que salgan seguidas dos palabras del mismo tema o parecidas. Una palabra nueva o fallada se repite dentro de la misma sesión (aproximadamente al cabo de 1 y de 10 minutos) hasta que la aciertas. Si la fallas tres veces seguidas, sale de la sesión y vuelve al día siguiente. Tras un día sin estudiar, como mucho se atienden 100 repasos diarios (configurable), empezando por los más urgentes.

Con los ajustes por defecto, la simulación incluida (60 días seguidos con un 85 % de acierto) da una media de unas **115 respuestas al día, unos 17 minutos**.

### Estados de una palabra

| Estado | Criterio |
|---|---|
| **Dominada** | Alemán → español, español → alemán y artículo con estabilidad de 21 días o más. |
| **Problemática** ⚠️ | 4 olvidos o más tras haberla aprendido, o menos del 60 % de acierto en sus últimas 10 respuestas (con un mínimo de 5). Deja de serlo al recuperar el acierto y encadenar 5 aciertos seguidos. |
| **Compleja** 🧠 | Marcada a mano o en el archivo: régimen preposicional o de caso, palabras que se confunden con otras o traducciones corregidas. |

Las palabras problemáticas dan más XP, muestran más ayuda al fallarlas (ejemplo, notas y artículo en su color) y tienen su propio modo, **Refuerzo**.

### Confusiones

Si al escribir pones otra palabra de tu vocabulario, o en el Test eliges una opción equivocada, la app registra la pareja. A partir de ahí, esas palabras aparecen como distractores la una de la otra, y las parejas que confundes dos veces o más salen juntas en Refuerzo. La app también detecta si fallas sobre todo una pareja de artículos (por ejemplo, *die* y *das*) y te propone más sustantivos de esos géneros.

### Sinónimos y antónimos

En **Agrupa sinónimos** aparecen 3 o 4 grupos mezclados y hay que juntar las palabras que significan lo mismo. En **Une antónimos** se empareja cada palabra con su contrario. Los tableros se generan sin ambigüedades: nunca coinciden dos grupos que puedan confundirse (por ejemplo, *leicht/schwer* y *einfach/kompliziert* no salen juntos, porque *leicht* y *einfach* son sinónimos). Cada respuesta cuenta como un repaso de reconocimiento de las palabras que ya has empezado.

### Niveles

En **Ajustes → Niveles** se elige el nivel que estás cursando (por defecto, B1.1); sus palabras nuevas salen antes que las de otros niveles. Para un nivel anterior, **«Ya lo conozco»** pasa sus palabras a repaso en lugar de presentarlas como nuevas. Esos repasos se reparten en los meses siguientes, unos 17 al día, y sirven para comprobar que de verdad las sabes. Las palabras complejas se quedan como nuevas, y **«Deshacer»** devuelve a nuevas las que aún no hayas respondido.

## Vocabulario incluido

| Archivo | Contenido | Carga |
|---|---|---|
| `data/vokabeln.json` | 1247 palabras de nivel A2.2: lecciones 1–12 y verbos irregulares. | Al instalar la app. |
| `data/B1.1_1.json` | 121 palabras de nivel B1.1 (Kapitel 1 y 2) con la etiqueta `B1.1_1`, más 21 grupos de sinónimos y 17 parejas de antónimos. | Automática, una sola vez, al actualizar la app. |
| `data/relaciones.json` | 144 grupos de sinónimos y parejas de antónimos. | Al instalar la app. |

Para practicar solo un bloque, por ejemplo el de un examen, ve a **Jugar** y filtra por **Etiqueta → B1.1_1**. Los filtros se aplican al Repaso de hoy y a todos los modos de juego.

El vocabulario está clasificado en 11 temas: Familia, relaciones y fiestas · Sentimientos y opiniones · Estudios y aprendizaje · Trabajo y profesiones · Ocio, cultura y deporte · Medios y comunicación · Casa, hogar y animales · Ciudad, transporte y viajes · Trámites y servicios · Palabras útiles · Verbos irregulares.

## Importar vocabulario propio

Desde **Ajustes → Importar vocabulario** se puede importar un archivo, pegar el texto o indicar una URL. El formato es el mismo que el de los archivos incluidos:

```json
{
  "version": 1,
  "nivel": "B1.1",
  "palabras": [
    {
      "de": "Flohmarkt",
      "articulo": "der",
      "plural": "Flohmärkte",
      "es": "mercadillo (de segunda mano)",
      "tipo": "sustantivo",
      "lektion": 1,
      "tema": "Ocio, cultura y deporte",
      "lote": "Lektion 1",
      "ejemplo": "Am Samstag gehen wir auf den Flohmarkt.",
      "notas": null,
      "etiquetas": ["mi-etiqueta"],
      "revisar": false,
      "compleja": false
    }
  ],
  "relaciones": [
    { "tipo": "sinonimos", "significado": "empezar", "palabras": [ { "de": "anfangen", "es": "empezar" }, { "de": "beginnen", "es": "comenzar" } ] },
    { "tipo": "antonimos", "palabras": [ { "de": "billig", "es": "barato" }, { "de": "teuer", "es": "caro" } ] }
  ]
}
```

<details>
<summary><strong>Referencia de campos</strong></summary>

| Campo | Obligatorio | Valores |
|---|---|---|
| `de` | sí | La palabra en alemán. |
| `es` | sí | La traducción. |
| `articulo` | no | `der`, `die`, `das` o `null`. |
| `tipo` | no | `sustantivo`, `verbo`, `adjetivo`, `adverbio`, `expresion` u `otro` (por defecto, `otro`). |
| `nivel` | no | Formato `A2.2`, `B1.1`, `B1.2`… Puede ir en la raíz del archivo o en cada palabra. |
| `lektion` | no | Número o `null`. Las lecciones se distinguen por nivel. |
| `tema` | no | Uno de los 11 temas de la lista anterior. |
| `plural`, `lote`, `ejemplo`, `notas` | no | Texto o `null`. `ejemplo` admite varios separados por ` \| `. |
| `etiquetas` | no | Lista de textos, p. ej. `["verbo irregular"]`. |
| `revisar` | no | `true` si conviene revisar la traducción. |
| `compleja` | no | `true` si la palabra es difícil aunque sea de un nivel que ya conoces. |

**Relaciones** (opcional): `sinonimos` agrupa dos o más palabras con el mismo significado, y cada palabra debería estar en un solo grupo. `antonimos` es siempre una pareja de exactamente dos palabras. El campo `es` es opcional si la palabra ya está en el vocabulario; las que no estén valen como fichas del juego, pero no tienen repaso propio.

</details>

<details>
<summary><strong>Reglas de importación</strong></summary>

- El identificador de cada palabra es `de` (en minúsculas y sin espacios) + `articulo` + `tipo`.
- Las palabras nuevas se añaden. Las existentes actualizan sus textos y **conservan todo su progreso e historial**. Una palabra que ya existía en otro nivel conserva su nivel y su lección de origen.
- Al terminar se muestra un resumen («12 nuevas, 3 actualizadas, 1 con error»). Las palabras con errores se omiten y el resto se importa.
- Un sustantivo sin artículo se importa igualmente, pero no aparece en Der · Die · Das.
- Las formas de los verbos irregulares se leen de `notas` con el patrón `er fährt, ist gefahren` (el «er» es opcional; se pueden añadir otras notas separadas por `;`).
- Para importar desde una URL, el servidor debe permitir CORS. Los enlaces *raw* de GitHub funcionan.

</details>

<details>
<summary><strong>Instrucciones para generar archivos con una IA</strong></summary>

> Usa el formato JSON de Vokabeln. Pon `"nivel": "B1.1"` (o el que corresponda). En `tema` usa solo uno de estos: Familia, relaciones y fiestas · Sentimientos y opiniones · Estudios y aprendizaje · Trabajo y profesiones · Ocio, cultura y deporte · Medios y comunicación · Casa, hogar y animales · Ciudad, transporte y viajes · Trámites y servicios · Palabras útiles · Verbos irregulares. Marca `"compleja": true` en las palabras con régimen preposicional o de caso, en las que se confunden fácilmente con otras y en las que tengan una traducción corregida. Añade una lista `relaciones` con los grupos de sinónimos y las parejas de antónimos que aparezcan en la lección, completándolos con palabras básicas si hace falta.

</details>

Las **copias de seguridad** (Ajustes → Exportar copia) son un formato distinto: contienen las palabras, el progreso, el historial completo, las estadísticas y los retos, y se recuperan con **Restaurar copia**, que reemplaza todos los datos.

## Arquitectura

Vokabeln está hecha con HTML, CSS y JavaScript (módulos ES) sin compilar y sin dependencias externas. Lo que hay en el repositorio es exactamente lo que se sirve.

```
├── index.html, manifest.json, sw.js   Página, manifiesto PWA y service worker («cache first»)
├── css/styles.css
├── data/                              Vocabulario y relaciones incluidos
├── js/
│   ├── app.js                         Arranque y navegación
│   ├── db.js                          IndexedDB con migraciones versionadas
│   ├── modelo.js                      Utilidades puras: identificadores, fechas, comparación de texto
│   ├── srs.js                         FSRS-5 y calificación automática (funciones puras)
│   ├── scheduler.js                   Construcción de las sesiones
│   ├── history.js                     Registro de respuestas, agregados y palabras problemáticas
│   ├── stats.js, challenges.js        XP, niveles, racha, medallas y retos semanales
│   ├── import.js                      Importación, paquetes incluidos y copias de seguridad
│   ├── niveles.js                     «Ya lo conozco» y su deshacer
│   ├── relaciones.js                  Sinónimos y antónimos: validación y tableros sin ambigüedades
│   ├── games/                         Un módulo por modo de juego y sesion.js, que los ejecuta
│   └── vistas/                        Pantallas: inicio, jugar, biblioteca, ficha, estadísticas, ajustes
├── tests.html                         Batería de pruebas en el navegador
└── tools/generar-iconos.mjs           Regenera los iconos PNG (solo desarrollo)
```

**Integridad de los datos.** Como los datos solo existen en el dispositivo, la app sigue unas reglas estrictas (detalladas en [`CLAUDE.md`](CLAUDE.md)):

- El service worker solo gestiona la caché de archivos; nunca toca IndexedDB.
- Todo cambio de esquema pasa por una migración versionada que conserva los datos existentes.
- Antes de cada migración se guarda automáticamente una copia completa (se conservan las 3 últimas), restaurable desde Ajustes → Copias automáticas.
- Las actualizaciones del vocabulario incluido nunca borran palabras ni progreso, y respetan las palabras editadas a mano.

## Desarrollo

No hace falta instalar nada. Basta con servir la carpeta:

```bash
python3 -m http.server 8000
```

| URL | Contenido |
|---|---|
| `http://localhost:8000/` | La aplicación. |
| `http://localhost:8000/tests.html` | Pruebas: algoritmo, planificador, importación, migraciones, retos, sinónimos y antónimos, y una simulación de 60 días. |

Las pruebas deben pasar antes de cada commit.

## Despliegue y actualizaciones

La app se sirve desde **GitHub Pages** (Settings → Pages → *Deploy from a branch*, rama `main`, carpeta `/ (root)`). Todas las rutas son relativas, así que funciona en cualquier subdirectorio.

**Publicar una versión nueva:**

1. Sube la versión de la caché en `sw.js`: `const CACHE = 'vokabeln-v3';` → `'vokabeln-v4'`.
2. Si has añadido archivos, inclúyelos en la lista `ARCHIVOS` de `sw.js`.
3. Sube los cambios a `main`.

Al abrir la app aparecerá el aviso **«Hay una actualización, toca para recargar»**. Al tocarlo se activa la versión nueva y se elimina la caché anterior; los datos del usuario no se tocan. Si no se sube la versión de la caché, los dispositivos seguirán usando los archivos antiguos.

**Añadir un paquete de vocabulario que se cargue solo:** sube el archivo a `data/`, añade su ruta a `PAQUETES` en `js/import.js` y a `ARCHIVOS` en `sw.js`, y sube `CACHE`. Al actualizarse, la app lo importa una única vez.

**Revisar el vocabulario incluido:** `data/vokabeln.json` y `data/relaciones.json` llevan un número `revision`. Al subirlo, la app aplica los campos `tema` y `compleja` a las palabras ya instaladas sin tocar el progreso ni las palabras editadas a mano.

**Cambiar el esquema de la base de datos:** añade una función a `MIGRACIONES` en `js/db.js` y sube `VERSION_BD`.

---

<div align="center">
<sub>Hecho para aprender alemán un poco cada día · <a href="https://adunainigo.github.io/Merkwort/">adunainigo.github.io/Merkwort</a></sub>
</div>
