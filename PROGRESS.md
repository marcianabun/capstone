# Bitácora - ShelfVision AI

La Etapa 1 cerró con la Evaluación 2 (Avance) de la Fase 2 (semana del
2026-10-28) y el primer demo ante Walmart (2026-10-26). Lo que sigue
cierra con la entrega final de la Fase 2: 2026-11-20 a las 12:00, con
el 100% de los C.U resueltos, manuales de usuario (uno por perfil) y
manual de instalación; antes, el GitHub al día para la revisión final
de Walmart (2026-11-16) y la entrega del MVP al cliente (a más tardar
la semana del 2026-11-16). Ver `docs/curso.md`.

Cada ítem tiene un número fijo (**#N**) que no cambia al reordenar: los
PR y otros documentos lo citan. Para tomar un ítem, agregar
`(dueño: <nombre>)` antes de empezar; al terminarlo, marcarlo `[x]` y
moverlo a "Hecho" en el mismo PR, editando solo las líneas de ese ítem
(ver "Trabajo en equipo" en `CLAUDE.md`).

## Estado actual

| Etapa | Estado | Ítems |
| --- | --- | --- |
| `src/preprocessing/` | Hecho: corrección de imagen, segmentación de góndola y recorte de ROI | #1, #2, #3, #4 |
| `src/models/` | Hecho: `ProductDetector` y detector `yolo26s` entrenado (mAP50-95 0.610 en test de SKU-110K; fuera de dominio, en Kaggle, mAP50 0.713 y R 0.644; el fine-tuning `yolo26s-finetune` lo sube a 0.854 / 0.809 en las 12 fotos de prueba) | #5, #33, #34 |
| `src/postprocessing/` | Hecho: disponibilidad medida a lo largo de cada repisa; se informan solo la alerta (libre >= 30%) y el % libre de la góndola completa | #6, #40 |
| `src/reporting/` | En desarrollo: vista anotada hecha (`annotate.py`); faltan los reportes Excel, CSV y PDF | #8, #7 |
| `scripts/run_pipeline.py` | Hecho: pipeline completo por foto, vista limpia, JSON y evaluación por lotes con IoU (CU07) | #8 |
| Datasets | 5 descargados y convertidos al estándar, con descarga reproducible | #10, #11, #12 |
| CI | Hecho: pytest + `docker build` en cada PR, `main` protegida | #13 |
| `web/` | Hecho: app web Django con login por perfil (CU00), usuarios y roles (CU06) y análisis de fotos (CU01) | #28 |

## Plan de trabajo por fases (2026-09-27)

1. [x] (dueño: Francisco) Terreno común: subir las ramas y abrir los PR
       #3, #4 y #5 (encadenados); flujo de trabajo en equipo en
       `CLAUDE.md`; `graphify-out/` fuera de git y regenerado
       localmente; setup de entorno nuevo en el README.
2. [x] (dueño: Mariana) CI con GitHub Actions (pytest + `docker build`)
       y protección de `main` (PR + revisión + CI en verde). Ítem #13.
3. [x] (dueño: Francisco) Buscar datasets que simulen cámaras de
       seguridad de sala. Candidatos registrados en `docs/datasets.md`
       (sección "Candidatos tipo cámara de sala"); descargarlos y
       evaluarlos sigue en el ítem #14.
4. [x] (dueño: Francisco) Recomendar skills de Claude Code aplicables
       al proyecto (`/skill-finder`). Recomendadas: plugins
       `yolo@ultralytics` (entrenamiento, tuning e inferencia de YOLO26)
       y `superpowers@superpowers-marketplace` (TDD, depuración
       sistemática, verificación antes de cerrar), más las ya incluidas
       `/code-review`, `/security-review`, `/simplify`, `xlsx`, `pdf` y
       `dataviz` (reportes, ítem #7). Los dos plugins quedan
       compartidos en `.claude/settings.json` (`extraKnownMarketplaces`
       + `enabledPlugins`): Claude Code los ofrece instalar al abrir el
       proyecto. Ojo: la skill
       `finishing-a-development-branch` de superpowers ofrece mergear
       localmente a `main`; elegir siempre la opción de Pull Request.
5. [x] (dueño: Francisco) Resolver limitaciones de la segmentación. Ítem
       #15: F1 de repisas en SHARD 0.758 -> 0.823 (holdout); lo que
       sigue, en #17.

## Pendientes (priorizados)

Los ítems #59 a #68 y #69 a #75 (auditoría N.º 4) responden a los mensajes del profesor del 2026-11-02
al 2026-11-13: GitHub al día para la revisión final de Walmart el
2026-11-16, entrega del MVP al cliente esa misma semana y entrega final
de la Fase 2 el 2026-11-20 a las 12:00 (ver "Próximos hitos" en
`docs/curso.md`). Los cuatro siguientes responden al mensaje de la
semana 8, y los demás hasta el #39, al del 2026-10-16.

- [x] **#59** (dueño: Francisco) Subir al repositorio el mejor modelo del
      detector que tiene el equipo. Hecho (2026-11-14, PR #86):
      `weights/yolo26s-finetune.pt` (20 MB; mAP50 0.854 / R 0.809 en las 12
      fotos de Kaggle, contra 0.713 / 0.644 de `yolo26s`; ver DET-07 en
      `docs/test-plan.md`) con excepción en `.gitignore`. Quedó por decisión de
      Francisco, que cambia la regla de "los pesos no se versionan": parte
      de SKU-110K (licencia académica y no comercial) y el repo es público.
      La segunda corrida (`yolo26s-finetune2`: mAP50 0.834 / 0.823 / 0.805)
      se descartó. En este PC no hay un modelo entrenado con ruido de
      cámara: los PR de `feat/ruido-camara` (#55) y
      `feat/camara-sala-simulada`, y las métricas de ese modelo, siguen en
      #68.
- [x] **#68** (dueño: Francisco) Lo que #59 no cubrió: abrir los PR de
      `feat/ruido-camara` (#55) y `feat/camara-sala-simulada`, subidas el
      2026-11-09 desde un PC de Duoc con la identidad "AO-Alumno" (antes de
      commitear en esos PC, `git config user.name` y `user.email` con su
      cuenta, o no le cuentan en GitHub), y registrar en `docs/test-plan.md`
      y aquí las métricas del modelo con ruido contra `yolo26s-finetune`.
      Antes del 2026-11-16 (revisión de Walmart).
      **Hecho (2026-11-15)**: PR #90 (`feat/camara-sala-simulada`) y este PR
      (`feat/ruido-camara`); métricas en DET-08 y en el ítem #55.
- [x] **#76** (dueño: Francisco) Corregir el ruido de `degrade()` (#55): la
      persona u objeto tapaba productos pero dejaba sus cajas, y el modelo
      aprendía a marcar lo que no se ve (reportado por Francisco,
      2026-11-15). **Hecho (2026-11-15)**: auditoría con las mismas
      semillas: la mancha tapa el 9 % de la imagen en las que la tienen (46 %
      de las de entrenamiento y 36 % de las de validación) y deja tapadas más del
      80 % al 2.7 % de las cajas de entrenamiento y al 2.2 % de las de
      validación; esas cajas explican 1.2 de los 5.9 puntos de recall que se
      pierden con ruido, y el modelo con ruido (v1) acertaba 34 % de ellas
      contra 14 % del base. Cambios: `degrade()` devuelve también la máscara
      de lo que tapa, `hidden_fraction()` y `MAX_HIDDEN = 0.8` descartan esas
      cajas en entrenamiento y validación, y la validación con ruido se separa
      en óptico (sin oclusión) y oclusión. Reentrenado como
      `yolo26s-finetune-ruido-v2`: mAP50 con ruido 0.804 (base 0.792; óptico
      0.823 contra 0.815; oclusión 0.763 contra 0.746), limpias 0.839 y
      SKU-110K `test` 0.939; solo acierta 11 % de las cajas tapadas. Detalle en
      DET-08. DET-07 no cambia: usa las validaciones limpias. Se mantiene
      `yolo26s-finetune` como modelo versionado. Queda fuera: una persona
      tapando la góndola se mide hoy como espacio libre (falsa alerta); se
      resolvería en el pipeline detectando la oclusión.
- [x] **#77** (dueño: Francisco) Falsa alarma por oclusión: una persona, un carro o una caja
      frente a la góndola tapa productos, el detector no los marca (con
      razón: no se ven) y el hueco se mide como espacio libre, así que puede
      saltar una alerta de quiebre que no existe (hallazgo de #76,
      2026-11-15; el modelo tapado no se arregla en el modelo, ver DET-08).
      Resolverlo en el pipeline: detectar la oclusión (por ejemplo, con
      detecciones de persona, o zonas que cambian entre fotos seguidas de
      la misma cámara) y no contar esas zonas como espacio libre ni
      alertar si la oclusión es grande; informar "góndola tapada" en vez
      de una alerta. Medir con fotos de Kaggle CC0 con personas pegadas
      (nunca SKU-110K) y con `degrade()` (la máscara de oclusión ya sale
      de ahí). Puede decidirse en el pipeline o en la app web (si la
      cámara repite la foto a los pocos minutos).
      **Avance (2026-11-15)**: la medición y el cableado están hechos y
      probados; falta validarlos con personas reales. Desde el 2026-11-15
      el detector de personas va **activo por defecto** (`weights/yolo26n.pt`
      versionado; `--sin-oclusion` y `SHELFVISION_PERSON_WEIGHTS` vacía lo
      apagan). `compute_availability(..., occluders=)` mide solo
      el frente visible (lo tapado no es libre ni ocupado) y con más de 50 %
      tapado devuelve `inconclusive` y no alerta; `run_image(...,
      occluder_detector=)` lo alimenta; `PersonDetector`
      (`src/models/people.py`, pesos de COCO) filtra a la persona alta
      (>= 40 % del alto, ancho <= alto) porque las caras impresas en las
      cajas salen como "persona" (45 fotos de Kaggle: 4 con falsos positivos
      sin filtro, 0 con él). En `run_pipeline.py` y en la app web (la foto tapada se
      rechaza como la foto sin productos, #52, sin tocar la alerta abierta);
      la vista dibuja lo que tapa en ámbar. AV-07 en `docs/test-plan.md`.
      Falta: fotos de góndola con clientes para medir cuántas personas se
      encuentran y cuántas falsas alarmas se evitan; carros y cajas no son
      "persona" (COCO no tiene carro).
      **Hecho (2026-11-16)**: PR #99 y #101 integrados a `main`. Medir con
      fotos de clientes reales queda como límite conocido (sin fotos de
      tienda, ver #32).
- [x] **#78** (dueño: Francisco) Medir el detector por tipo y nivel de ruido
      (pendiente de #55): un efecto a la vez (ruido del sensor, JPEG, baja
      resolución, desenfoque, poca luz, mucha luz y oclusión) en 3 niveles
      sobre las 12 fotos de prueba de Kaggle, con `yolo26s-finetune`, para
      saber qué efecto y desde qué nivel baja el mAP50 de 0.70 (RNF02).
      Resultado en DET-09 de `docs/test-plan.md`.
      **Hecho (2026-11-15)**: `scripts/measure_noise.py` (3 tests). Solo el
      desenfoque de movimiento fuerte (largo 31) baja de 0.70 (0.577); el de
      foco con sigma 5 queda al borde (0.712). Sensor, JPEG, poca luz y baja
      resolución casi no afectan; la oclusión resta ~0.035. Siguiente paso, si
      se quiere más robustez: sumar desenfoque más fuerte al entrenamiento.
- [x] **#79** (dueño: Francisco) Entrenar con desenfoque más fuerte (pedido de
      Francisco, 2026-11-15): DET-09 (#78) mostró que el detector solo cae
      bajo mAP50 0.70 con desenfoque de movimiento de 31 px (0.577) y al
      borde con desenfoque de foco sigma 5 (0.712). `degrade()` llega a sigma
      3 y a 14 px, así que el entrenamiento nunca vio eso: se sube a sigma 5
      y 31 px, y se reentrena como `yolo26s-finetune-ruido-v3` con 2 copias con
      ruido por vista. Se compara contra `yolo26s-finetune` en DET-09 y en
      DET-08.
      **Hecho (2026-11-15)**: `yolo26s-finetune-ruido-v3` (30 épocas) mejora
      todas las filas de DET-09: desenfoque de foco sigma 5 de 0.712 a 0.756
      y de movimiento de 31 px de 0.577 a 0.647 (sigue bajo 0.70); limpias
      0.844 contra 0.836 y SKU-110K `test` 0.935 contra 0.940. Detalle en
      DET-10. Cambiar el modelo versionado por este queda a decisión del
      equipo (otro commit de 20 MB al repo público).
- [x] **#80** (dueño: Francisco) Reemplazar el modelo versionado por
      `yolo26s-finetune-ruido-v3` (pedido de Francisco, 2026-11-15, tras
      DET-10). **Hecho (2026-11-15)**: `weights/yolo26s-finetune-ruido-v3.pt`
      (20 MB) sustituye a `weights/yolo26s-finetune.pt`, que sigue en el
      historial de git (el repo es público, no se reescribe). Se actualizan
      la excepción de `.gitignore`, `CLAUDE.md`, README, `docs/training.md`,
      `docs/especificacion-tecnica.md` y el valor por defecto de
      `scripts/measure_noise.py`, y los pesos por defecto de `run_pipeline.py` y
      de la app web ahora son los versionados (antes apuntaban a un
      `best.pt` que solo existe en el PC que entrenó). Mismas condiciones que #59: parte de
      SKU-110K, uso académico y no comercial. Mejoras y límites en DET-10.
- [x] **#81** (dueño: Mariana) Revisar los documentos de la auditoría N.º 4
      (#70 a #75) y las reflexiones de Francisco (#69) antes de la revisión
      de Walmart (2026-11-16), y corregir lo que no calce con el
      repositorio. **Hecho (2026-11-15)**: el Listado de Tareas se regeneró
      desde este archivo (decía 66 ítems y tenía 79, con textos viejos como
      el #59 y el #39 "Hecho" estando descartado); el Plan por Etapas, las
      las lecciones aprendidas, los criterios de terminado, los requisitos no funcionales,
      la innovación y el alcance del MVP pasan al 2026-11-15 (ruido de cámara
      de sala medido en DET-08 a DET-10, oclusión #77, 276 pruebas, PR #87 a
      #96). Los diagramas UML, `docker-compose.yml` y la sección
      Tecnologías del README calzan con el código. Las reflexiones de
      Francisco no se tocaron (son personales): sus dudas quedan en el PR.
- [x] **#82** (dueño: Francisco) Desenfoque de movimiento fuerte (pedido de
      Francisco, 2026-11-15, tras DET-10): con la v3 el mAP50 con movimiento
      de 31 px es 0.647, bajo 0.70 (RNF02). `degrade()` solo lo aplicaba
      cuando no había desenfoque de foco (18 % de las fotos); pasa a
      aplicarse aparte en el 30 % y hasta 41 px. Reentrenar como
      `yolo26s-finetune-ruido-v4` y medirlo en DET-09 y DET-08. Si sube de
      0.70, decidir si reemplaza al versionado.
      **Hecho (2026-11-15), sin mejora real**: `yolo26s-finetune-ruido-v4`
      da 0.652 con movimiento de 31 px (v3: 0.647; sigue bajo 0.70) y el
      realce (unsharp mask) antes de detectar no ayuda (0.622). Un desenfoque
      de 31 px es 1.2 % del ancho de la foto: la información no está en la
      imagen. Se acepta como límite (RNF02 parcial) y se mantiene la v3 como
      modelo versionado. DET-11 en `docs/test-plan.md`. Para una cámara real,
      lo que importa es que no desenfoque tanto: pedir a Walmart la
      resolución y la velocidad de obturación (#24).
- [x] **#86** (dueño: Nicko) Limpieza y tope de píxeles de la foto (auditoría
      ponytail del repo, 2026-11-15). (1) `occupied_fraction`
      (`ShelfAvailability` y `GondolaAvailability`) no lo usa nada del
      sistema, solo un test. (2) El formulario de subida limita la foto a
      20 MB, pero un PNG casi vacío de 12.000 x 12.000 px pesa unos KB y
      decodificado ocuparía cientos de MB (estimado, no medido), con un solo
      worker; suben fotos solo el Administrador y el Jefe de Salón, así que
      el riesgo es bajo. **Hecho (2026-11-16)**: se borran las dos
      propiedades y la línea de test que las usaba, y `PhotoForm` rechaza
      fotos de más de 50 megapíxeles (`MAX_PHOTO_MEGAPIXELS`; una foto de
      celular de 12 MP o las de Kaggle de 21 MP pasan). Prueba nueva en
      `tests/test_web.py` con un PNG de 56 megapíxeles; `pytest` 301 pasan.
      README, especificación técnica y diccionario de datos citan el tope.
- [x] **#83** (dueño: Nicko) Error «Se necesita al menos un nivel (o la ROI
      como unico nivel)» al analizar una foto (reportado por Nicko,
      2026-11-15): foto de pasillo en ángulo de 400 x 300 px, con persona y
      carro, donde el detector halla 1 producto. La segmentación deja una
      sola repisa y ningún producto sobre ella; `shelf_levels()` necesita dos
      bordes para armar un nivel, devolvía `()` y `compute_availability()`
      lanzaba `ValueError`. **Hecho (2026-11-15)**: si no queda ningún nivel,
      `shelf_levels()` devuelve la ROI como único nivel (lo que ya decía su
      contrato); prueba nueva en `tests/test_shelf_levels.py`. Ojo: con tan
      pocos productos el resultado (0 % libre) no es confiable: la foto es
      de baja resolución y el detector casi no ve productos.
- [x] **#84** (dueño: Mariana) CU06 sin correo (decidido 2026-11-15, auditoría ponytail del
      repo: no se usará SMTP). Hoy, en Docker, el correo del enlace para
      definir la contraseña solo se imprime en la consola del servidor
      (`MAILERS` solo lee el *backend*, sin `OPTIONS` de host ni clave) y
      la pantalla igual dice «Se envió el enlace»: el usuario nuevo queda
      sin contraseña (hallazgo 16 de `docs/auditoria-app-web.md`, que quedó
      sin dueño al descartarse el #39). Cambio: al crear un usuario, o con
      «Generar enlace nuevo» (hoy «Reenviar enlace»), el Administrador ve
      el enlace de un solo uso **en pantalla**, una sola vez, y se lo
      entrega al usuario; se mantienen el token de Django y la ruta
      `definir_clave`. Mostrarlo en la misma respuesta, no en un mensaje
      (viaja en una cookie). Pasos: (1) pruebas primero, en
      `tests/test_web.py` (hoy usan `mailoutbox`): crear usuario muestra un
      enlace que sirve una sola vez, «Generar enlace nuevo» es solo del
      Administrador y no se envía ningún correo; (2) código: sacar
      `send_mail` de `web/views.py` (`send_password_link` devuelve la URL),
      textos y botón de `web/templates/web/usuario_form.html`, borrar
      `MAILERS` y `DEFAULT_FROM_EMAIL` de `web/settings.py`, comentario de
      `web/forms.py`; (3) documentación: README (CU06 y variable
      `DJANGO_EMAIL_BACKEND`), `docs/especificacion-tecnica.md`,
      `docs/cambios-cu.md`, `docs/auditoria-app-web.md` (hallazgo 16:
      cerrado por decisión), `PRODUCT.md`, `Diccionario de Datos.md`,
      `Plantilla de C.U 06.docx` y `Diagrama C.U 06` (.mmd y PNG), y las
      notas de #53 y #39 de este archivo; (4) avisar que el Manual de
      usuario del Administrador y el video tutorial (#61) dependen de este
      flujo. No necesita migración. Plazo: antes de grabar el video de #61
      (2026-11-18). Dueña propuesta: Mariana, que se lo asigna al tomarlo.
      **Hecho (2026-11-16)**: al crear un usuario, o con «Generar enlace
      nuevo» en «Editar», el Administrador ve el enlace de un solo uso en
      una página propia (`web/templates/web/usuario_enlace.html`, con botón
      «Copiar enlace»); `send_mail`, `MAILERS` y `DEFAULT_FROM_EMAIL` se
      borran. Pruebas primero en `tests/test_web.py` (el enlace sale en
      pantalla, sirve una vez, no se envía correo y solo el Administrador
      lo genera); 303 pasan. Al día: README, especificación técnica,
      `docs/cambios-cu.md`, auditoría (hallazgo 16), diccionario de datos,
      plantilla y diagrama del C.U 06 (PNG regenerado), los tres manuales de
      usuario (capturas nuevas del Administrador) y el instructivo de
      instalación (sección 5.2 sin el registro del servidor). El video de
      #61 debe mostrar este flujo.
- [x] **#87** (dueño: Mariana) Cámara defectuosa (excepción 1a de CU01,
      lo único que le falta al CU01): si la foto tiene colores imposibles
      (por ejemplo, toda verde o violeta, o casi de un solo color), no se
      analiza y se avisa «posible cámara defectuosa, revisar». Va en
      `src/preprocessing/` con pruebas primero; medir con las fotos de
      Kaggle que no rechace góndolas con mucho envase de un mismo color.
      Actualizar la plantilla del C.U 01 y `docs/cambios-cu.md`.
      **Hecho (2026-11-16)**: `camera_fault()` (`src/preprocessing/camera_check.py`)
      rechaza la foto si un canal domina más de 2 veces a los otros: toda
      verde (verde / máx(rojo, azul)) o toda magenta (mín(rojo, azul) /
      verde). Umbral medido en 4.800 fotos reales (Kaggle, SHARD, Roboflow,
      UniDataPro y SKU-110K): el tinte llega a 1,16 (verde) y 1,42 (magenta).
      En la app web, la foto no se analiza, se avisa «Posible cámara
      defectuosa», queda una advertencia en el registro y no se toca la
      alerta abierta. Pruebas primero (`tests/test_camera_check.py` y
      `tests/test_web.py`); 309 pasan. COR-05 en `docs/test-plan.md`: 0 de
      2.808 fotos reales rechazadas; 45 de 45 fotos de Kaggle teñidas de verde
      y 45 de 45 de magenta detectadas. Una foto negra o plana sigue el
      camino de «sin productos» (#52). Al día: plantilla y diagrama del C.U 01,
      `docs/cambios-cu.md`, especificación técnica, README, `PRODUCT.md`,
      auditoría, los manuales del Administrador y del Jefe de Salón (además,
      con el aviso de «góndola tapada» del #77, que faltaba) y el instructivo
      de instalación. CU01 al 100% en la hoja 8 del Excel de avance.
- [x] **#88** (dueño: Mariana) Alcance de CU02 y CU05 en las plantillas,
      para cerrar los C.U al 100% en la entrega final (2026-11-20): la
      notificación push al teléfono (CU02) y el tiempo de tolerancia (CU05)
      quedan fuera de alcance, como mejoras futuras. Motivos: la página
      «Alertas» se recarga sola cada minuto; el push necesita HTTPS,
      service worker y permisos en cada teléfono; las fotos las sube una
      persona a propósito, y la falsa alarma más común (una persona que
      tapa la góndola) ya la evita el #77. Actualizar las plantillas de
      C.U 02 y 05, sus diagramas si lo nombran y `docs/cambios-cu.md`.
      **Hecho (2026-11-16)**: las plantillas del C.U 02 y 05 marcan el push
      y el tiempo de tolerancia como fuera del alcance del MVP, con el
      motivo; los diagramas del C.U 02 y 05 (fuentes `.mmd` y PNG
      regenerados) dicen lo mismo y el del CU05 ya no guarda «tolerancia»;
      al día `docs/cambios-cu.md` y `PRODUCT.md`. Los manuales no los
      mencionaban. En la hoja 8 del Excel de avance, CU02 y CU05 al 100%.
- [x] **#89** (dueño: Mariana) Archivo txt «Repositorio GitHub del proyecto documentado»
      en `Fase 2/Evidencias Proyecto/Evidencias de sistema/Aplicación/`,
      que pide la entrega final (2026-11-20): enlace al repositorio y
      cómo está organizado. **Hecho (2026-11-17)**: `Repositorio GitHub
      del proyecto documentado.txt` con el enlace, dónde está la
      documentación, la estructura de carpetas (código y evidencias) y
      cómo ejecutarlo; el `README.md` de esa carpeta lo menciona.
- [x] **#90** (dueño: Mariana) Revisión general de documentos, backlog y
      diagramas contra el repositorio (pedido de Mariana, 2026-11-16).
      **Hecho (2026-11-16)**: `PROGRESS.md`, el Listado de Tareas, el Plan por
      Etapas y la Carta Gantt coinciden (89 ítems más este); no hay enlaces
      rotos en los `.md`. Se corrigió lo desactualizado tras #77, #80 y #84:
      requisitos no funcionales (RNF02, RNF05, RNF08 ahora **Cumple** por la
      instalación probada del #60, RNF09 con los pesos v3 y `yolo26n`),
      innovación y Criterios de Terminado (303 pruebas), README (estado operativo
      al 2026-11-16 y limitaciones), `PRODUCT.md` y la auditoría de la app
      (CITT descartado), la especificación técnica (oclusión del #77 y campos
      del JSON) y los diagramas UML de clases, secuencia y componentes (detector
      de personas y pesos dentro de la imagen; PNG regenerados con el tema
      oscuro, más legibles). Quedan para decidir (Mariana, dueña de los C.U):
      `Lista de C. U..xlsx` no tiene el CU07 y su CU02 dice «disponibilidad
      bajo 30%» (la regla es espacio libre >= 30% de la góndola completa), y
      `Lista de Requerimientos.xlsx` (copia de la Fase 1) tiene RF04 y RF07
      con la misma regla vieja, RF01 con «2 a 5 s por imagen» como intervalo
      de captura y RNF04 con JWT. Sin fila en la Carta Gantt (quedan fuera,
      por ser mejoras sin fecha o ya cerradas): #14, #17, #18, #20, #21, #24,
      #31, #32, #41, #46, #47 y #56.
- [x] **#91** (dueño: Mariana) Corregir `Lista de C. U..xlsx` y `Lista de
      Requerimientos.xlsx` (hallazgos de #90; van en la entrega final,
      2026-11-20): agregar el CU07, la regla de quiebre actual (espacio
      libre >= 30% de la góndola completa) en CU02, RF04 y RF07, y alinear
      con la app web lo que cambió desde la Fase 1 (RF01 como tiempo de
      análisis, RNF04 con sesiones de Django en vez de JWT, actores y
      descripciones de CU01, CU03 y CU05).
      **Hecho (2026-11-16)**: `Lista de C. U..xlsx` agrega el CU07 (con el
      formato de las demás filas) y corrige CU00 (app web, RUT o correo),
      CU01 (actor Jefe de Salón o Administrador y etapas reales), CU02
      (espacio libre >= umbral, página «Alertas»), CU03 (estado por la última
      foto), CU04 (Excel, CSV o PDF) y CU05 (sin «sensibilidad del
      algoritmo», que no existe). `Lista de Requerimientos.xlsx` corrige
      RF01, RF03 (se mide por repisa y se informa la góndola completa, #40),
      RF04, RF05, RF07, RF08 y RNF04; se editaron solo los textos, sin tocar
      sus dibujos ni comentarios.
- [x] **#92** (dueño: Mariana) Quitar de la documentación toda
      referencia a SCRUM: el equipo usa la metodología tradicional o en
      cascada (indicación de Francisco, 2026-11-16). Los documentos de
      `Gestion/` pasan a `Metodologia Cascada.md`, `Plan por Etapas.md`,
      `Lecciones Aprendidas.md`, `Listado de Tareas.md` y `Criterios de
      Terminado.md`; `Documentacion SCRUM.docx` se elimina (no aplica a
      los grupos en cascada) y se quita de los entregables en
      `docs/curso.md` (Francisco, PR #117; se lo pasó a Mariana el
      2026-11-17). **Hecho (2026-11-17)**: Carta
      Gantt editada en su XML (sin openpyxl): fila del #63 descartada y
      sin «SCRUM», filas del #81 y el #90 sin «backlog», la Evaluación 2
      sin «Sprint 1»; hitos ya pasados en Cumplido (informe intermedio,
      Evaluación 2, revisión de Walmart), filas nuevas del #92, #93 y #95,
      dueños del #64 y #65 y corte al 2026-11-17. Listado de Tareas
      regenerado, Plan por Etapas con #92 a #97, Criterios de Terminado
      con 314 pruebas. También en la Gantt: #57 y #69-#75
      pasan a Atrasado (su fin ya pasó y siguen abiertos) y #61, #64 y
      #65 a En curso (tienen dueño). El Informe Final (#65) quedó
      congruente con el repositorio: metodología en cascada (sin
      Scrumban, sprints ni documentación SCRUM), los 8 C.U implementados
      (CU02 sin push y CU06 sin correo, #84, #87, #88), 314 pruebas, los
      conteos de la Gantt y de commits al 2026-11-17, responsables del
      #64, #65 y #67 y el anexo A hasta el PR #122; índice actualizado
      en Word.
- [x] **#85** (dueño: Nicko) Rendimiento de la app web (auditoría ponytail
      del repo, 2026-11-15). (1) El dashboard «Góndolas» (CU03) buscaba la
      última foto de cada góndola con una subconsulta sin índice, y crecía
      con el cuadrado del historial: medido en una copia de la base con 21
      góndolas, 1.000 análisis tardaban 73 ms, 5.000 1,7 s y 15.000 **15 s**
      (con una foto cada 10 minutos por góndola se llega en unos 5 días).
      (2) El reporte (CU04) traía el JSON `result` de cada análisis
      (10 a 20 KB por foto en los datos de prueba) sin usarlo, con meses de
      historial agotaría la memoria del único worker. **Hecho (2026-11-16)**:
      índice `analysis_gondola_fecha` en (`pasillo`, `gondola`,
      `-created_at`) con la migración `0007` (también en `shelfvision.sql` y
      en `Modelo Relacional.md`): 15.000 análisis bajan de 15.034 ms a **7 ms**
      y 50.000 tardan 24 ms; y `.defer("result")` en `reportes()`. Dos
      pruebas nuevas en `tests/test_web.py` (el reporte no pide la columna
      `result` y existe el índice); `pytest` 302 pasan.
- [x] **#60** (dueño: Mariana) Manuales de usuario (uno por perfil: Administrador, Jefe de
      Salón y Reponedor) y manual de instalación (instructivo del plan
      de instalación y PDF de implementación del ambiente de desarrollo).
      Los pide la entrega del MVP al cliente (semana del 2026-11-16) y la
      final; hay ejemplos en Drive (mensaje del profesor del 2026-11-06).
      La instalación hoy está solo en el README.
      **Hecho (2026-11-14)**: los tres manuales de usuario en
      `Fase 2/Evidencias Proyecto/Evidencias de documentación/Manual de usuario/` (Word, con índice y capturas de la app
      con usuarios ficticios y fotos CC0 de Kaggle, nunca SKU-110K).
      Con el #66, los manuales pasaron a `Fase 2/Evidencias
      Proyecto/Evidencias de documentación/Manual de usuario/`.
      **Hecho (2026-11-15)**: `Instructivo plan de instalación - ShelfVision
      AI.docx` en `Evidencias de documentación/Manual de instalación/`
      (plan por etapas, requisitos, Docker Compose y Python, configuración
      inicial, HTTPS, prueba de aceptación, respaldo, borrado de fotos,
      variables y problemas frecuentes) y `Implementación ambiente de
      desarrollo - ShelfVision AI.pdf` en `Evidencias de sistema/Aplicación/`.
      Probado con `docker compose up --build` en un Mac M1 (Docker con 4 GB),
      de nuevo después del #80 (los pesos ya vienen en la imagen y no se
      copian a mano): imagen de 2.6 GB, análisis en 2.2 a 7.5 s, reportes y
      datos que sobreviven al reinicio. `web-data/` pasa a `.gitignore`. Hallazgos que
      quedan anotados en el instructivo: los correos (enlace para definir la
      contraseña) solo se escriben en el registro, partidos en
      quoted-printable, porque `web/settings.py` no lee un servidor SMTP, y
      todo `docker compose` exige el `.env` con `DJANGO_SECRET_KEY`.
- [x] **#61** (dueño: Nicko) Video tutorial con audio (solo la ejecución de los
      módulos, sin código) y entrega del MVP al cliente: módulos,
      funcionalidades, instrucciones de acceso, video, manuales y
      agradecimiento al cliente. **El equipo no le escribe al cliente**
      (indicación del profesor, comunicada por Mariana el 2026-11-17):
      se le manda al profesor por mensaje de AVA y él la hace llegar a
      Walmart. Ver si sirve el video de #36. Nicko hace el video
      (2026-11-16). El video debe mostrar el CU06 sin correo (#84).
      **Hecho (2026-11-19)**: Nicko subió el video (PR #130): reemplaza a
      `Aplicación/Video Modelo.mp4` (4:32 min, 1080p, con audio, solo la
      app y sin código; fotos de Kaggle y de internet, ninguna de
      SKU-110K) y está en «Video de tutorial» del Drive. El profesor
      indicó que no hace falta mandar un mensaje con el video
      (comunicado por Mariana el 2026-11-20).
- [x] **#62** (dueño: Francisco) Script SQL que crea la estructura de la base y la puebla con
      datos de prueba, coherente con `web/models.py` (incluye `Config`,
      `Camera` y `User.locked_until`). Va en "Evidencias de sistema / Base
      de datos" de la entrega final.
      **Hecho (2026-11-15)**: `Fase 2/Evidencias Proyecto/Evidencias de sistema/Base de
      datos/shelfvision.sql` (SQLite: estructura de `migrate` y datos ficticios);
      `tests/test_sql_script.py` comprueba que coincida con `migrate`.
- [x] **#63** (descartado 2026-11-16: el equipo usa metodología en
      cascada y la Documentación SCRUM solo aplicaba a los grupos que
      usaron esa metodología, ver #92) Documentación SCRUM de la
      entrega final: análisis del caso; épicas, sprints e historias de
      usuario; priorización de las H.U. Se había entregado el
      2026-11-15 como `Documentacion SCRUM.docx`; el #92 la elimina.
- [x] **#64** (dueño: Francisco y Nicko) Diagramas de actividad de los C.U (los pide la entrega
      final; no están en el repositorio). **Hecho (2026-11-19)**: Nicko
      subió `Diagrama de Actividad CU00.png` a `CU07.png` en `Diseño/`
      (PR #132) y en «Diagramas de actividad» del Drive; coinciden con
      la app actual (CU06 sin correo, CU02 sin push).
- [x] **#65** (dueño: Francisco y Nicko) Informe final de la Fase 2 (`PTY4478 APT2.0 FASE 2 Informe
      Final`) y presentación final (ppt). Las pautas de reflexión
      individuales pasan a un ítem por integrante: #101 (Mariana), #102
      (Francisco) y #103 (Nicko). Entrega 2026-11-20 a las 12:00.
      **Hecho (2026-11-20)**: presentación subida por Nicko (PR #131);
      se corrigieron la lámina 10 (cifras del modelo final: mAP50 0,935
      en SKU-110K y 0,844 fuera de dominio) y la 15 (8 casos de uso, no
      7) y se renombró a `Fase 2/Evidencias Proyecto/Presentación
      Proyecto.pptx`, como pide el orden de carpetas. El Informe Final
      dice qué quedó entregado al 2026-11-20 (video, diagramas,
      presentación y Excel) y que solo faltan las pautas. Basta el Informe Final (la guía
      2.6 no se llena aparte) y va en español: el profesor no le exige
      inglés a este grupo (respuesta del 2026-11-18).
- [x] **#66** (dueño: Mariana) Reordenar las carpetas del GitHub según la imagen del
      profesor ("orden de carpetas GitHub (COMPLETO)", mensaje del
      2026-11-13), sin cambiar nombres ni ubicaciones pedidas. Antes del
      2026-11-16. **Hecho (2026-11-14)**: `Anexos/` pasó a `Fase 2/Evidencias
      Proyecto/` (Diseño, Gestion y manuales a `Evidencias de
      documentación/`; la base de datos a `Evidencias de sistema/Base de
      datos/`), las guías 2.4 y 2.6 con "(Español)", el informe intermedio,
      la formativa 2.3 y la planilla del avance a `Fase 2/Evidencias
      Grupales/`, y el video a `Evidencias de sistema/Aplicación/` (con un
      README que apunta al código). Rutas al día en CLAUDE.md, README y
      `docs/`. `Fase 1/` no se tocó (regla de CLAUDE.md), aunque sus
      nombres difieren de la imagen: queda como pregunta en
      `docs/curso.md`. `Presentación Proyecto.pptx` llega con el #65.
- [x] **#67** (dueño: Mariana) Hojas semanales del Excel "RESUMEN Estado de Avance Casos
      de Uso" desde la semana del 2026-10-26 (va en la raíz del Drive
      compartido con el profesor) y su versión para la entrega final.
      Avance (2026-11-16): hojas 5 a 8 (26-10 al 20-11) agregadas al Excel
      (no se versiona; cada integrante lo sube al Drive). Los porcentajes
      salen de lo integrado a `main`: del 26-10 al 13-11 no entró nada (el
      #55 y el #58 quedaron en ramas hasta el 15-11), y lo del 14 y 15-11
      va en la hoja del 16 al 20-11: CU00 y CU04 al 100%, CU01 al 95% (falta
      la cámara defectuosa, excepción 1a), CU07 al 85%; CU02 (push), CU03,
      CU05 (tiempo de tolerancia) y CU06 (SMTP) sin cambios. Falta
      actualizar la hoja del 16 al 20-11 con lo que se integre hasta la
      entrega final y subir el Excel al Drive. **Hecho (2026-11-19)**:
      hoja 8 al día con lo integrado al 2026-11-17 (8 C.U al 100%; lo
      que se integró después son documentos, sin cambios en la app) y
      el Excel en el Drive, en la raíz de CAPSTONE y en FINAL FASE 2.

- [x] **#69** (descartado 2026-11-19: Mariana indica que es la misma
      evidencia que la pauta de reflexión de Francisco, que sigue en el
      #102) (dueño: Francisco) Evidencias que faltan (Reporte de Auditoría N.º 4,
      2026-10-25): `Sandoval_Francisco_1.3_APT122_AutoevaluacionFase1.docx`
      (Fase 1, individuales), `Sandoval_Francisco_2.1_APT122_DiarioReflexionFase2.docx`
      (Fase 2, individuales; cruza con #37) y `Presentación Proyecto.pptx`
      (Fase 1, grupal: hoy hay un `Presentación Idea de Proyecto.docx` con
      otro nombre y formato). "Fase 1/" no se modifica: solo se agregan los
      archivos que faltan, y el nombre de la presentación se confirma con el
      profesor.
      Avance (2026-11-14): `Presentación Proyecto.pptx` llega con el #65. Borradores de las dos reflexiones de Francisco puestos en su carpeta (`Fase 1/Evidencias Individuales/Sandoval_Francisco_1.3_...docx` y `Fase 2/Evidencias Individuales/Sandoval_Francisco_2.1_...docx`, con las plantillas oficiales del 2026-11-14). Falta que Francisco los revise y complete lo marcado entre corchetes en el 2.1 (causa de las semanas con poco avance); la presentación llega con el #65.
- [x] **#70** (dueño: Francisco) README (auditoría N.º 4: 6 de 7 elementos, falta
      "tecnologías"): sección explícita de Tecnologías (Python, Django,
      OpenCV, YOLO26/Ultralytics, SQLite, Docker, GitHub Actions, Pytest) y
      un manual técnico completo (hoy solo hay una guía de instalación); el
      auditor también detectó por el README React, Angular, Flask, FastAPI y
      Node.js, que no se usan: aclarar que son alternativas descartadas.
      Hecho (2026-11-14): sección "Tecnologías" en el README, con tabla por capa y la aclaración de las alternativas descartadas. El manual técnico completo no se escribió: queda como mejora (la guía de instalación y `docs/especificacion-tecnica.md` cubren lo técnico).
- [x] **#71** (dueño: Francisco) Metodología documentada (auditoría N.º 4: faltan
      metodología declarada y justificada, Listado de Tareas, Plan por Etapas,
      Criterios de Terminado y lecciones aprendidas, y el alcance MVP de la guía 1.5).
      `PROGRESS.md` hace de
      listado de tareas pero el auditor no lo reconoce por nombre. Criterios de Terminado
      desde las reglas de `CLAUDE.md`; el alcance MVP va aquí, no en `Fase 1/`.
      Hecho (2026-11-14): `Fase 2/Evidencias Proyecto/Evidencias de documentación/Gestion/` con `Metodologia Cascada.md` (declaraba Scrumban; el #92 la reescribió a cascada), `Listado de Tareas.md` (copia de este archivo), `Plan por Etapas.md`, `Criterios de Terminado.md`, `Lecciones Aprendidas.md` (reconstruidas desde git y marcadas así; las acciones "por confirmar" las decide el equipo) y `Alcance MVP.md`. Lo decidió el llm-council (una sola fuente en la carpeta de la Fase 2, Markdown).
- [x] **#72** (dueño: Francisco) Documento de requisitos no funcionales (auditoría N.º 4: no
      existe): umbral de alerta y precisión del detector, tiempo de análisis,
      seguridad (#50, #51, #57), licencias de datos, profundidad fija de 25
      cm y despliegue en Docker y CITT, cada uno medible y con cómo se verifica.
      Hecho (2026-11-14): `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Requisitos No Funcionales.md` (RNF01 a RNF06 de la Fase 1 con criterio medible y estado, más RNF07 a RNF10).
- [x] **#73** (dueño: Francisco) Diagramas UML de clases, secuencia (análisis de una foto) y
      componentes (auditoría N.º 4: solo hay casos de uso y arquitectura).
      Fuente Mermaid junto a los demás diagramas. Cruza con #64 (actividad).
      Hecho (2026-11-14): `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Diagramas UML.md` con clases, secuencia y componentes en Mermaid, y sus `.mmd` y PNG junto a los demás diagramas.
- [x] **#74** (dueño: Francisco) `docker-compose.yml` (auditoría N.º 4: Docker 3 de 4): servicio
      `web` con el `Dockerfile`, volumen `/data`, `.env.example` y puerto
      8000; documentar `docker compose up` en el README.
      Hecho (2026-11-14): `docker-compose.yml` en la raíz y su uso en el README. Validado con `docker compose config`; `up` sin probar porque Docker Desktop no arranca en el PC de Francisco (ver #57).
- [x] **#75** (dueño: Francisco) Documento de Innovación (auditoría N.º 4: solo se menciona
      en la Fase 1): qué aporta frente a la auditoría manual de góndolas, el
      enfoque híbrido OpenCV + YOLO26, la ROI automática y los niveles
      híbridos, con las métricas medidas.

      Hecho (2026-11-14): `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Documento de Innovacion.md`, con las métricas ya medidas y los límites.
- [x] **#27** (dueño: Francisco) Informe de estado de avance para el
      profesor, con los puntos que pidió su correo de la semana 7. Ya
      atrasado: el profesor lo está esperando. Ahora es el informe
      intermedio que pide el cliente, entrega 2026-10-21 (puntos en
      "Requisitos vigentes" de `docs/curso.md`). Formato Word, lo arma
      Francisco. Carta Gantt actualizada: `Fase 2/Evidencias Proyecto/Evidencias de documentación/Gestion/Carta Gantt
      Fase 2.xlsx` (copia de la Iteración 1, por semana, con estado de
      cada actividad; corte 2026-10-19). Las fechas de #7 y #37 son
      propuestas, a confirmar por sus dueñas. Puntos 2, 3 y 6 del
      informe salen de #35, #34 y #36. Avance (2026-10-20): borrador en
      `Fase 2/Evidencias Grupales/Informe intermedio de avance - ShelfVision AI.docx` con el
      formato de las pautas 2.2 y 2.3 (portada, índice, resumen y
      abstract, Calibri 11, número de página): estado por módulo y por
      C.U, Gantt, riesgos, próximos pasos, decisiones técnicas,
      datasets, métricas medidas, reproducibilidad, commits por
      integrante, conclusiones en inglés, bibliografía y anexo de PR.
      La sección 3 ya tiene los 20 casos con lámina y el análisis
      comparativo (#34). Falta (resaltado en amarillo en el Word): el
      enlace al video (#36) y las reflexiones individuales en inglés de
      cada integrante.
      Actualización (2026-10-20): README (#35) integrado, anexo de PR
      al día, video (#36) a cargo de Nicko y borrador de la reflexión de
      Francisco. Falta el enlace al video y las reflexiones de Nicko y
      Mariana (resaltadas en amarillo).
      Actualización (2026-10-21): reflexión de Mariana agregada y plan de
      mejoras (#26) corregido a cumplido (Tabla 11, resumen de la Gantt y
      retrasos). Falta el enlace al video y la reflexión de Nicko.
      Actualización (2026-10-21, versión final): estado por módulo y por
      C.U al día (CU04 y reportes #7, plantillas y diagramas #42, 5 de 8
      C.U), Carta Gantt de 49 actividades (36 cumplidas), riesgos y
      próximos pasos con los hallazgos de la auditoría (#49 a #54) y el #55
      (responsables y fechas propuestos, a confirmar por cada dueño),
      fine-tuning (#33, DET-07) en 3.2 y 3.5 (los 20 casos se midieron con
      el `yolo26s` original), PR hasta el #57 y commits por integrante.
      Sigue abierto: enlace al video (#36, Nicko), reflexión de Nicko y
      revisión de la reflexión de Francisco.
      Idioma (2026-10-21): el informe queda todo en español (se quitó el
      abstract en inglés; ningún mensaje del profesor ni del cliente pide
      inglés). Las pautas 2.2 y 2.3 sí lo piden para las evidencias de
      avance (#37): pregunta abierta en `docs/curso.md`.
      Hecho (2026-10-22): entregado el 2026-10-21; queda de seguimiento
      el enlace al video (#36) y la reflexión de Nicko.
- [x] **#29** Primer demo operativo ante Walmart, a más
      tardar 2026-10-31 (también se muestra en la Evaluación 2, semana
      del 2026-10-28): detector entrenado (#5), pipeline completo (#8)
      y reportes (#7), integrados con la aplicación web (#28). Para la
      demo, solo fotos que se pueden mostrar a terceros (no SKU-110K).
      **Hecho**: el avance se entregó finalmente como el informe intermedio
      (#27), según confirmó Mariana el 2026-11-16.
- [x] **#35** (dueño: Francisco) README completo para el informe intermedio (2026-10-21) y
      las evidencias de avance (2026-10-26): descripción de la solución,
      estrategia técnica y justificación de cada decisión (OpenCV antes
      de YOLO26, cabeza sin NMS, niveles híbridos, profundidad fija,
      umbral del 30%), diagramas de componentes y del flujo, datasets
      (origen, cantidad de imágenes, limpieza, etiquetado y
      preparación), estado operativo y pendiente, e instrucciones con
      un ejemplo para que un externo reproduzca la ejecución. Se cruza
      con #9. Hecho (2026-10-20): README con "La solución en
      breve", diagramas Mermaid del flujo y de los componentes, tabla de
      decisiones técnicas con su evidencia (incluye que las repisas son
      método de medición, no salida), tabla de datasets (origen, cantidad,
      limpieza, etiquetado y preparación), "Estado operativo y pendiente"
      y un ejemplo reproducible con fotos Kaggle CC0 (verificado: foto 026
      da 2% libre, sin alerta). Los pesos no se publican (licencia de
      SKU-110K): se piden al equipo o se entrenan con `docs/training.md`.
- [x] **#36** (dueño: Nicko) Video de demostración de 5 a 10 minutos (entrega
      2026-10-21): solo funcionalidades implementadas y resultados que
      la aplicación genera hoy, con fotos que se pueden mostrar (no
      SKU-110K). El pipeline (#8) y la app web (#28) ya están en `main`.
      **Hecho (2026-10-21)**: `Video Modelo.mp4` (5 min 11 s, con audio), en
      `Fase 2/Evidencias Proyecto/Evidencias de sistema/Aplicación/`. Muestra
      el login, la gestión de usuarios, el análisis de una foto con quiebre,
      las alertas y los reportes, tal como estaba la app ese día: no incluye
      Góndolas (CU03), Configuración (CU05) ni la detección de personas
      (#77), y muestra código unos segundos. Por eso no reemplaza al video
      tutorial del MVP (#61).
- [x] **#37** (dueño: Mariana) Evidencias de avance de la Fase 2, a más tardar
      2026-10-26: diario de reflexión 2.1, guía 2.4 (resumen del
      avance, plan de trabajo con estado y ajustes) e informe con el
      formato de las pautas 2.2 y 2.3 (abstract en español e inglés;
      conclusiones y reflexiones individuales en inglés). Todo en Git
      con la estructura y nombres pedidos; la planilla de avance da 15%
      al aporte de cada integrante visible en el repositorio. Detalle
      en "Requisitos vigentes" de `docs/curso.md`. Avance (2026-10-20):
      guía 2.4 llenada en su plantilla oficial (`Fase 2/2.4_GuiaEstudiante_Fase
      2_DesarrolloProyecto APT.docx`); contenido y borrador del diario 2.1
      en `docs/evidencias-avance.md`. Falta la plantilla 2.1 (no venía en
      el PR #42) y las partes de opinión del equipo (autoevaluación,
      evaluación del trabajo en grupo y causa de la semana del 12 al 16
      de octubre sin avances).
      Actualización (2026-10-21): guía 2.4 y `docs/evidencias-avance.md`
      al corte del 21-10 (CU04, #42 y #33 hechos, 233 pruebas, Gantt y PR).
      Actualización (2026-10-22): diario 2.1 y autoevaluación 2.2 de
      Mariana llenados en `Fase 2/Evidencias Individuales/` (plantillas de
      la carpeta de AVANCE); partes de opinión de
      `docs/evidencias-avance.md` completadas. Nicko subió su diario 2.1
      a la misma carpeta. Falta el de Francisco y recalcular las cifras
      antes de entregar (2026-10-26).
      **Hecho (revisado el 2026-11-16)**: en el repositorio están el diario
      2.1 y la autoevaluación 2.2 de Mariana (`Fase 2/Evidencias
      Individuales/`), la guía 2.4, la formativa 2.3 y el informe intermedio
      (`Fase 2/Evidencias Grupales/`), completos y con datos al 21-22 de
      octubre. Ojo para el informe final (#65): el informe intermedio no
      tiene abstract en inglés, sus conclusiones y reflexiones están en
      español (la pauta 2.2 las pide en inglés) y la reflexión de Nicko dice
      «Pendiente.».
- [x] **#38** (descartado 2026-11-16: acordado con el profesor, según Mariana) Feria de informática (semana del 2026-10-26; día y hora
      por informar): definir qué integrante va (al menos uno) y qué se
      muestra.
- [x] **#93** (dueño: Francisco) Documentar la inicialización del entorno en
      una PC de la sala de clases (pedido de Francisco, 2026-11-16).
      **Hecho (2026-11-16)**: `docs/inicializacion-sala-de-clases.md` con
      los pasos, los problemas (Python 3.15 alfa sin wheels, resuelto con
      uv y Python 3.13), los links de las descargas, la carga de los
      usuarios de prueba y la cámara simulada. La Carta Gantt queda para
      editarla a mano en Excel (openpyxl borra sus validaciones).
- [x] **#39** (descartado 2026-11-15: Francisco indicó que ya no es
      necesario) Instalar la aplicación en el servidor del CITT. Estaba
      bloqueado: las instrucciones por sección no llegaron. Punto
      de partida: la imagen Docker que ya construye la CI (#13). Para la
      app web (#28): copiar los pesos `yolo26s` al volumen `/data`,
      configurar SMTP para los correos de CU06 (ya no: #84, sin correo) y servir con HTTPS
      (cookies seguras). Hallazgos 15, 16 y 18 de
      `docs/auditoria-app-web.md`.
- [x] **#42** (dueño: Mariana) Rehacer las plantillas de C.U, sus diagramas de secuencia
      y el diagrama de arquitectura según la app web Django (#28): sin
      API REST, JWT ni React; sesiones, formularios y plantillas HTML.
      Qué cambiar en cada uno: `docs/cambios-cu.md`. Hacerlo antes de
      las evidencias de avance (2026-10-26), donde se comparan diseño y
      sistema. Hecho (2026-10-21): plantillas CU00, CU01, CU02 y CU06
      corregidas (CU03-CU05 no nombraban JWT ni API); fuentes Mermaid de
      CU00-CU06 y nueva fuente del diagrama de arquitectura
      (`Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Diagramas fuente (Mermaid)/`), con sus PNG
      regenerados con mermaid-cli. Verificado contra `web/` (login con
      RUT o correo, bloqueo tras 5 intentos, vista por rol, alertas).
- [x] **#43** (dueño: Mariana) Dashboard de disponibilidad (CU03, RF05): estado de cada
      góndola según su última foto (verde con menos de la mitad del
      umbral, amarillo hasta el umbral, rojo con alerta, "Sin datos" sin
      foto reciente) e historial de capturas. Con el pasillo y la
      góndola de cada análisis (#28) es una consulta por góndola.
      Hallazgo 12 de `docs/auditoria-app-web.md`.
      Hecho (2026-10-22): página "Góndolas" (los tres perfiles; el Jefe
      de Salón entra ahí, como anticipaba CU00) con una tarjeta por
      góndola agrupada por pasillo, en orden natural: Disponible, En
      riesgo (desde la mitad del umbral configurado, #44), Quiebre (la
      última foto tiene alerta) y Sin datos (sin foto en 24 h,
      `views.RECENT`, o cámara sin fotos). Una consulta con subconsulta
      trae la última foto de cada góndola, sin cargar `result`. Detalle
      por góndola con su historial (30 capturas). Plantilla y diagrama
      de CU00 y diagrama de arquitectura al día. 5 tests nuevos. El plazo
      de 24 h lo eligió el equipo: ni el ítem ni CU03 lo definen.
- [x] **#44** (dueño: Mariana) Configuración del umbral y de las cámaras (CU05, RF07):
      umbral de espacio libre entre 1% y 100% (hoy fijo en 30%,
      `AvailabilityParams.critical_free_fraction`) y cámaras asociadas a
      pasillo y góndola con su calibración de lente. Hallazgo 14.
      Hecho (2026-10-22): `run_image()` recibe `critical_free_fraction`
      (None: 30%, así el CLI y CU07 no cambian); modelos `Config` (una
      fila, umbral 1-100) y `Camera` (nombre, pasillo, góndola y
      calibración JSON de OpenCV validada con `LensCalibration`),
      migración 0004; página "Configuración" (solo Administrador) con
      "Umbral inválido" y "Parámetros actualizados"; al analizar, el
      umbral configurado y la calibración de la cámara de esa góndola.
      Alertas muestra el umbral configurado. 11 tests nuevos. De paso, el
      menú del Administrador en el teléfono se desliza en vez de empujar
      la página (desde #7 tapaba el botón de salir). Fuera del ítem: el
      "tiempo de tolerancia" de la plantilla de CU05, borrar cámaras y
      más de una cámara por góndola (hoy una, con restricción única).
- [x] **#56** (dueño: Mariana) Que Claude Code no se agregue como
      coautor: los commits con `Co-Authored-By: Claude` le dan a "claude"
      77 commits en el gráfico de contribuidores de GitHub (66 de
      Francisco y 11 de Mariana, todos hasta el 2026-10-20), y la
      planilla de avance mide el aporte de cada integrante. Hecho
      (2026-10-22): `"attribution": {"commit": "", "pr": ""}` en
      `.claude/settings.json`, que vale para todo el equipo (desde
      Claude Code v2.0.62; la forma `"attribution": false` pide v2.1.281
      y en versiones anteriores invalida el archivo entero). Los commits
      ya publicados no cambian: reescribir `main` lo prohíbe la regla 5.
- [x] **#94** (dueño: Nicko) Botones de navegación sobre la foto del análisis, para
      moverse entre análisis y alertas de góndolas sin volver a la lista
      (pedido de Francisco, 2026-11-16). Diseño propuesto, dentro de
      `DESIGN.md` (skills impeccable y front-design-taste no están
      instaladas; no se usaron):
      - Anterior y Siguiente a los lados de la foto en escritorio:
        botones redondos de 44 px, grafito al 72% con flecha blanca (sin
        rojo ni color solo) y anillo de foco verde azulado; un contador
        «3 de 12» abajo al centro de la foto. En el teléfono van en una
        barra bajo la foto, mitad y mitad de 52 px, para no tapar huecos
        en los bordes.
      - Un selector «Esta góndola · Alertas abiertas» sobre la foto elige
        qué recorren los botones (análisis de la misma góndola por fecha,
        o alertas abiertas en el orden de CU02); el modo viaja en
        `?desde=`. Teclas ← y →.
      - Tras «Marcar repuesta», pasa a la siguiente alerta abierta (una
        acción por pantalla del Reponedor, `PRODUCT.md`).
      - Viable sin modelos ni dependencias nuevas: el índice
        `analysis_gondola_fecha` ya sirve a «anterior y siguiente» de una
        góndola y las alertas abiertas son pocas. Falta agregar al sprite
        de íconos `caret-left` y `caret-right` de Phosphor (servidos desde
        la app, sin CDN) y un script corto, como el de `analisis.html`.
      - Viables después, de menor a mayor costo: enlace «← Alertas» o
        «← Góndola» en el encabezado (el ícono `arrow-left` ya existe),
        enlace de la tarjeta de alerta a su góndola, filtros por
        estado y pasillo en Análisis y Alertas, y comparar dos fotos.
        Zoom de la foto exige vendorizar una librería. Fuera de alcance:
        notificaciones push (#88).
      - Con TDD en `tests/` y la regla de `PRODUCT.md`/`DESIGN.md` leída
        antes de tocar `web/templates`.
      - **Hecho (2026-11-16):** barra «‹ Anterior · 3 de 12 · Siguiente ›»
        con botones de texto sobre la foto (52 px en el teléfono), deslizar
        la foto con el dedo, teclas ← y →, y el modo «Alertas abiertas»
        (`?desde=alertas`, orden de CU02): la lista de Alertas abre la
        foto en ese modo y «Tomar alerta» vuelve en el mismo modo; desde
        Análisis recorre las fotos de la misma góndola. Íconos `caret-left` y `caret-right` en el sprite. Falta,
        para otra vez: pasar a la siguiente alerta tras «Marcar repuesta»
        y los enlaces «← Alertas» / «← Góndola».
      - **Auditoría de accesibilidad (2026-11-16), corregido:** enlace
        «Saltar al contenido»; contador de alertas legible para lector de
        pantalla (antes `aria-label` en un `span`); botón de cerrar sesión
        de 44 px; errores de formulario con `role="alert"`; botones «Tomar
        alerta» y «Marcar repuesta» con la góndola en su nombre; `h1` y
        `autocomplete` en el login; una `}` suelta en `app.css` que anulaba
        la regla `.facts` (ahora un test cuenta las llaves). Sin corregir:
        la recarga automática cada 60 s de Alertas (WCAG 2.2.1; exige
        reemplazarla por una consulta con JavaScript) y los errores de campo
        sin `aria-describedby`.
- [ ] **#46** (dueño: Francisco) Falsas alertas en refrigeradores con puerta de vidrio
      (#34, fotos 020 y 003 de Kaggle): el reflejo y el desenfoque de la
      puerta en primer plano, los marcos entre puertas y una repisa en
      sombra cuentan como huecos. Propuesta: excluir zonas desenfocadas
      (nitidez local) y acotar la góndola a la parte enfocada; tratar los
      marcos de puerta. Es la condición más parecida a una cámara de sala
      que falla dentro del alcance.
      Avance (2026-11-22): con `yolo26s-finetune-ruido-v3` las dos fotos ya
      no alertan (003: 41% -> 18%; 020: 34% -> 29%, a 1 punto del umbral; la
      anotación a mano da 11%). **No sirve como prueba de que esté resuelto**:
      003 y 020 están en `TRAIN_PHOTOS` del fine-tuning
      (`prepare_finetune_dataset.py`), así que el modelo las vio. En 020 lo
      que sigue contando como hueco es la puerta borrosa del primer plano
      (~40% del ancho), los marcos entre puertas y los carteles de precio.
      Prototipo de nitidez local (razón entre la varianza del Laplaciano y la
      del contraste, por celdas de 48 px, en `Supermarket shelves`): con
      umbral 0.01 marca 13% de 020, pero también 29% de 039 y 31% de 045, y
      un umbral más alto marca 5 a 30% de fotos nítidas; separa mal y no hay
      forma de afinarlo con una sola foto mala. Una repisa vacía también es
      lisa, así que un filtro de nitidez podría tapar quiebres reales. Sin
      código. Falta: fotos de refrigeradores con vidrio que el modelo no haya
      visto (Roboflow, SHARD o propias) para medir antes y después; con ellas,
      decidir si se filtra por nitidez (reusando `occluders`) o se cierra el
      ítem por el fine-tuning.
- [x] **#45** (dueño: Mariana) Privacidad de las fotos (RNF05): las fotos guardadas
      pueden mostrar clientes. Proponer a Walmart (#24) borrarlas tras N
      días o difuminar rostros antes de guardarlas. Hallazgo 17.
      Hecho (2026-10-22): comando `python manage.py borrar_fotos --dias N`
      (30 por defecto, >= 1) que borra el archivo de las fotos más
      antiguas y conserva el análisis (% libre, alerta, estado,
      historial); el detalle muestra "La foto se borró" y la imagen
      responde 404. Se eligió borrar y no difuminar rostros: los
      detectores clásicos confunden las caras impresas en los envases y
      no ven clientes de perfil. Falta: que Walmart confirme el plazo
      (#24) y programarlo una vez al día en el servidor del CITT (#39).
      2 tests nuevos.
- [x] **#48** (dueño: Nicko) Modelar el diagrama de la base de datos (entidad-relación) a partir de
      `web/models.py` (`User`, perfiles como grupos de Django, `Analysis`)
      y dejarlo en `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Diagramas fuente (Mermaid)/` (`erDiagram`).
      Las filas de modelamiento de la Carta Gantt figuran cumplidas (#28)
      pero no hay diagrama. Incluir las tablas que traerían #43 y #44
      (cámaras, configuración) si se decide su diseño. Cruza con #42.
      Actualización (2026-11-14): Nicko hizo el modelo lógico, el
      relacional y el diccionario (`Fase 2/Evidencias Proyecto/Evidencias de sistema/Base de datos/`), pero
      no incluyen las tablas `Config` y `Camera` (#44) ni el campo
      `User.locked_until` (#51), ni la normalización de pasillo y góndola
      (#49). Actualizarlos para la revisión de Walmart (2026-11-16) y la
      entrega final.
      **Hecho (2026-11-15)**: `Modelo Logico.md`, `Modelo Relacional.md` y
      `Diccionario de Datos.md` en esa carpeta, al día con `web/models.py` y las
      migraciones 0001 a 0006 (12 tablas, con `Config`, `Camera`,
      `locked_until`, el ciclo de la alerta y la estructura de los JSON). El
      diccionario se comparó con el esquema real de SQLite, sin diferencias.
      Reemplazan al `.pdf` y los dos `.docx` anteriores, que se borraron (siguen
      en el historial de git). El diagrama `erDiagram` quedó en
      `Diagramas fuente (Mermaid)/Diagrama Entidad-Relacion.mmd`, sin PNG.
- [x] **#47** (dueño: Francisco) Auditoría de commits de GitHub: `.mailmap`
      que unifica las identidades (hoy 6 autores para 3 personas) y
      commits y PR sin la línea `Co-Authored-By` ni el pie de Claude
      Code. Los commits ya publicados no se reescriben (regla 5).
- [x] **#49** (dueño: Mariana) Alertas atómicas en la app web (auditoría 2026-10-21, `web/views.py`
      `analyze()` y `alerta_accion()`): hoy cerrar la alerta anterior,
      guardar la foto y crear el análisis no van en una transacción. Si
      falla el guardado, la alerta vieja queda cerrada y no hay otra; con
      dos fotos de la misma góndola a la vez quedan dos abiertas; y
      "Tomar" justo después de un reemplazo reabre la alerta
      reemplazada. Arreglo: `transaction.atomic()`, guardar el archivo
      antes de cerrar la alerta vieja y `filter(pk, estado=...).update()`
      mirando cuántas filas cambió. Incluir normalizar pasillo y góndola
      (`strip().upper()`: "a1" y "A1" hoy son góndolas distintas). Con test.
      Hecho (2026-10-22): la foto se guarda antes de tocar las alertas y
      cerrar la alerta vieja y crear el análisis van en
      `transaction.atomic()` (si falla, se borra la foto huérfana);
      SQLite en modo `IMMEDIATE` (`settings.py`) toma el bloqueo al
      empezar la transacción, así dos fotos de la misma góndola van una
      tras otra (con dos hilos y la transacción forzada a durar 0,3 s:
      una alerta abierta por góndola; sin el modo, "database is locked");
      tomar y completar usan `filter(pk, estado=...).update()`; los
      formularios de foto y de cámara normalizan pasillo y góndola, y la
      migración 0005 normaliza lo ya guardado (si dos cámaras chocan, la
      segunda queda como estaba). 3 tests nuevos.
- [x] **#50** (dueño: Francisco) Configuración segura de la app web antes de instalarla (auditoría
      2026-10-21; se cruza con #39): `DJANGO_DEBUG` vale "1" si no se
      define (con la clave pública de desarrollo), faltan
      `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE` y
      `SECURE_SSL_REDIRECT`, y el contenedor corre como root. Arreglo:
      debug apagado por defecto, cookies seguras y HTTPS cuando
      `DEBUG` es falso, y `USER` sin privilegios en el Dockerfile con
      `/data` escribible.
      Hecho (2026-10-22): `DJANGO_DEBUG` vale 0 si no se define (en
      desarrollo, `DJANGO_DEBUG=1`); sin debug, cookies de sesión y CSRF
      seguras y redirección a https, con `DJANGO_HTTPS=0` para un servidor
      sin TLS y `SECURE_PROXY_SSL_HEADER` para un proxy que termina TLS.
      La imagen corre como `app` (uid 10001) y solo `/data` es
      escribible. Los tests usan `web/settings_test.py`. Pendiente de
      verificar en su notebook: `docker build` y arrancar el contenedor
      (Docker Desktop no corre en el PC de Francisco; lo cubre el CI).
- [x] **#51** (dueño: Mariana) Bloqueo de cuentas (CU00, auditoría 2026-10-21, `web/auth.py`):
      con solo saber el RUT se bloquea la cuenta de cualquiera, también la
      del único Administrador (nadie puede reactivarla desde la
      interfaz), y `failed_logins += 1` no es atómico, así que intentos
      en paralelo pasan de 5. Propuesta: contar con `F()` y bloquear por
      tiempo (ej. 15 min) en vez de desactivar la cuenta. Requiere
      confirmar el cambio de CU00 con el equipo.
      Hecho (2026-10-23): tras 5 intentos fallidos seguidos la cuenta se
      bloquea 15 minutos (campo `locked_until`, migración 0006) y se
      desbloquea sola; ya no se desactiva. Los intentos se suman en la
      base (`F()`): con 4 y 8 intentos simultáneos no se perdió ninguno.
      Los intentos con la cuenta bloqueada no alargan el bloqueo. El
      Administrador la desbloquea antes al guardarla en "Editar". El
      mensaje de error es el mismo para todos (no delata si el RUT
      existe). Cambio de CU00 propuesto en el ítem y asignado por
      Francisco; plantilla y diagrama de CU00 al día. 3 tests (reemplazan
      al del bloqueo por desactivación). Las cuentas que ya estaban
      desactivadas por intentos siguen así hasta que el Administrador las
      reactive.
- [x] **#52** (dueño: Mariana) Foto sin productos detectados (auditoría 2026-10-21): con 0
      detecciones, `compute_availability()` da 100% libre y alerta
      crítica (foto tapada, oscura o sin góndola). Rechazar el análisis
      en la app web ("no se detectaron productos") y definir qué
      informa `run_pipeline.py` en ese caso. Cruza con #24 (alcance).
      Hecho (2026-10-22): la app web rechaza la foto con un aviso, sin
      guardar el análisis ni tocar la alerta abierta de la góndola;
      `run_pipeline.py` la anota en la tabla ("sin productos detectados")
      sin % libre ni alerta y sin escribir su vista ni su JSON, pero si
      tiene anotación entra igual en las métricas (sacarla inflaría el
      recall). `compute_availability()` no cambia: el rechazo va en
      quien informa el resultado. Un test en la app y otro en el CLI.
- [x] **#53** (dueño: Mariana) Rendimiento y robustez de la app web (auditoría 2026-10-21): las
      listas de análisis y de alertas cargan el JSON `result` de cada
      fila sin usarlo (`.defer("result")`); y si el correo del enlace de
      contraseña falla al crear un usuario, queda creado sin contraseña
      y un error 500 (capturar el error y ofrecer reenviar el enlace).
      Hecho (2026-10-22): si el correo falla, la cuenta queda creada con
      un aviso (sin error 500, el error queda en el log) y el
      Administrador reenvía el enlace desde «Editar» mientras el usuario
      no defina su contraseña (`usuarios/<pk>/enlace/`, solo POST y
      solo Administrador; desde el #84, 2026-11-16, ya no hay correo: el
      enlace se muestra en pantalla). El `.defer("result")` **no se aplicó**: las
      dos listas sí usan `result`, porque dibujan el fleje de cada
      góndola (`Analysis.strips` en `_fleje.html`); diferirlo agregaría
      una consulta por fila. Si las listas se ponen lentas, guardar las
      franjas en su propio campo. Dos tests nuevos en `tests/test_web.py`.
- [x] **#54** (dueño: Mariana) Limpieza (auditoría 2026-10-21): `free_volume_cm3()` solo la
      usan los tests (Nivel 1 no se informa, #40) y `openpyxl` y `fpdf2`
      están en `requirements.txt` sin que nada los importe (los traerá
      #7: si #7 no los usa, quitarlos). Fijar por commit las acciones de
      `.github/workflows/ci.yml`.
      Hecho (2026-10-23): se borró `free_volume_cm3()` y su test (la
      constante de 25 cm queda, con su test, porque es el acuerdo con
      Walmart de CLAUDE.md); `openpyxl` y `fpdf2` se quedan porque desde
      #7 los usan los reportes; las 4 acciones del CI van fijadas por
      commit con la versión en un comentario (checkout v7.0.1,
      setup-python v7.1.0, setup-buildx-action v4.4.1 y build-push-action
      v7.4.0).
- [x] **#55** (dueño: Francisco) Entrenar y medir el detector con ruido visual de cámara de sala
      (pedido de Francisco, 2026-10-21): el mismo ruido que produce una
      cámara fija apuntando a una góndola de supermercado. Hoy ni el
      entrenamiento ni las pruebas lo tienen (SKU-110K y Kaggle son fotos
      limpias). Ruidos a simular: ruido del sensor (gaussiano y de
      poca luz), compresión JPEG fuerte, baja resolución, desenfoque de
      movimiento y de foco, cambios de exposición y contraluz, reflejos
      y brillo en puertas de vidrio (#46), distorsión de lente
      (`LensCalibration`, #3) y personas o carros que tapan parte de la
      góndola. Pasos: (1) función de degradación en
      `src/datasets/synthetic.py` (junto a `oblique_view()`, con test);
      (2) medir primero el `yolo26s-finetune` con las 12 fotos de prueba
      de Kaggle degradadas, por tipo y nivel de ruido, y registrarlo en
      `docs/test-plan.md` (DET-07); (3) si cae bajo mAP50 0.70, un nuevo
      fine-tuning (`prepare_finetune_dataset.py`) con las 24 fotos de
      entrenamiento degradadas al azar; (4) comparar contra el modelo
      sin ruido. Solo con fotos que se pueden modificar (Kaggle CC0,
      SHARD y Roboflow CC BY 4.0): nunca degradar SKU-110K para generar
      imágenes (licencia). Se cruza con #14 (imágenes tipo CCTV
      sintéticas), #33 y #46; los parámetros reales de la cámara de
      Walmart (#24) afinarían los niveles de ruido.
      Ampliación (2026-11-09, pedido de Francisco): el objetivo es un
      modelo más robusto, así que el reentrenamiento con imágenes con ruido
      se hace siempre (no solo si cae bajo mAP50 0.70) y se mide contra el
      modelo sin ruido. Sumar a lo simulado: personas pasando (siluetas
      sintéticas con desenfoque de movimiento), objetos cerca de la cámara
      (carros, cajas, manos: manchas grandes y desenfocadas que tapan parte
      de la góndola) y variaciones de luminosidad (día, noche, luz
      fluorescente, sombras).
      Avance (2026-11-09): pasos (1) y la generación del (3) hechos:
      `degrade()` en `src/datasets/synthetic.py` (ruido del sensor, poca
      luz y contraluz, JPEG, baja resolución, desenfoque de foco y de
      movimiento, reflejo, persona u objeto que tapa; al azar y con
      semilla) y `prepare_finetune_dataset.py --ruido N` (default 1) suma
      N copias con ruido de cada vista de entrenamiento, con las mismas
      cajas; la validación queda limpia. 3 tests nuevos. Falta: medir el
      modelo con fotos degradadas (2), entrenar (necesita GPU) y comparar (4).
      Para retomar: `python scripts/prepare_finetune_dataset.py` (con los
      datasets de `scripts/download_datasets.py` y
      `scripts/prepare_datasets.py`) arma el dataset con ruido; entrenar
      con `docs/training.md`. Para el paso (2), degradar las 12 fotos de
      prueba con `degrade()` y medir con `train_detector.py val`.
      **Hecho (2026-11-15)**: `prepare_finetune_dataset.py` arma además
      las 12 fotos de prueba degradadas (`val-*-ruido`, `data-*-ruido.yaml`,
      otra semilla que el entrenamiento). Resultado (DET-08 de
      `docs/test-plan.md`): `yolo26s-finetune` pierde 0.05 de mAP50 con
      ruido (0.836 -> 0.788, sigue sobre 0.70); el reentrenamiento con una
      copia con ruido por vista (`yolo26s-finetune-ruido`, 30 épocas, ~25
      min en la RTX 5060) llega a 0.801 con ruido, 0.840 sin ruido y
      0.939 en SKU-110K `test`. La mejora es chica y sale de 12 fotos:
      se mantiene `yolo26s-finetune` como modelo versionado (cifras corregidas
      en #76: la validación incluía cajas tapadas). Falta, y
      queda fuera de este ítem: medir por tipo y nivel de ruido, y con una
      cámara real (#24).
- [x] **#57** (dueño: Francisco) Auditoría de seguridad por las vulnerabilidades
      de lenguajes y librerías publicadas la semana del 2026-10-19 (pedido
      de Francisco, 2026-10-22). Investigar cuáles afectan a lo que usa el
      sitio (Python, Django, Pillow, OpenCV, ultralytics y PyTorch, fpdf2,
      openpyxl, la imagen base del Dockerfile y las acciones del CI),
      comparar con las versiones de `requirements.txt` y del contenedor, y
      registrar el análisis en `docs/auditoria-seguridad.md`: qué
      vulnerabilidad, si nos alcanza y cómo (CVE, versión corregida,
      exposición real en la app). Aplicar los arreglos (subir versiones,
      configuración) con test, o abrir un ítem por cada uno que sea
      grande. Cruza con #50 (configuración segura), #51 (bloqueo de
      cuentas) y #54 (acciones del CI fijadas por commit).
      Avance (2026-10-22): análisis en `docs/auditoria-seguridad.md`.
      Nos alcanzaba Pillow 12.3.0 (validación de la foto subida, ~35 CVE,
      arreglo en 13.0.0) y certifi; se subieron en `requirements.txt`.
      Django 6.1.2 ya traía los arreglos del 2026-10-06; PHP, Node y Java no
      están en la pila. Falta: `docker build` local (Docker Desktop no
      arranca en este PC, error de WSL; lo corre Francisco desde su notebook;
      mientras tanto lo cubre el job `docker` del CI), escáner de imagen y `pip-audit` en el CI, y revisar
      torch/torchvision, que `pip-audit` no cubre.
      Avance (2026-11-22): `pip-audit` encontró filelock 3.32.3 (13 avisos),
      brotli 1.2.0 y setuptools 78.1.0 (solo el `.venv`): pisos
      `filelock>=4.2.1` y `brotli>=1.2.1` en `requirements.txt`, setuptools
      84.2.1, `pip-audit` sin hallazgos y 322 tests en verde. torch,
      torchvision, OpenCV y ultralytics revisados a mano en los avisos de
      GitHub: ninguno vigente. Nuevo `.github/workflows/auditoria.yml`
      (pip-audit y Trivy sobre la imagen, cada lunes y en los PR que tocan
      `requirements.txt` o el `Dockerfile`; no es check obligatorio). Falta:
      ver el primer resultado de Trivy en el CI (Docker no corre en este PC).
      Primer resultado: zlib1g de Debian y setuptools, wheel y
      jaraco.context de la imagen base de Python; arreglados con
      `apt-get upgrade` y `pip install --upgrade pip setuptools wheel` en
      el `Dockerfile`; un setuptools 70.3.0 sin archivo (de la capa de la base)
      va en `.trivyignore` con su motivo. **Hecho (2026-11-22)**: con eso, los
      jobs `pip-audit` e `imagen` de la auditoría pasan en el CI.
- [x] **#58** (dueño: Francisco) Cámara de sala simulada para comprobar la
      app web con el flujo de una cámara fija (pedido de Francisco,
      2026-11-09). Hecho (2026-11-09): `python manage.py simular_camara
      CARPETA --pasillo 3 --gondola 14B [--espera 10]` registra la cámara
      (CU05) y analiza una por una las fotos de la carpeta, degradadas como
      una cámara de sala (640 px, 70% de luz, ruido, JPEG calidad 35), con
      el mismo `analyze()` de la página: se ven en Góndolas, Alertas y
      Análisis, sin usuario (`created_by` vacío). Probado con 6 fotos Kaggle
      CC0 y el detector real; 2 tests nuevos. La degradación es mínima y
      fija: la medición por tipo y nivel de ruido sigue en #55.
- [x] **#7** (dueño: Mariana) Implementar generación de reportes (Excel, CSV, PDF) en
      `src/reporting/`. Contenido mínimo (#30, acuerdos con Walmart en el
      README): % libre de la góndola completa (#40) y alerta sí/no; así sirve
      para cualquiera de las dos lecturas del umbral (#24). Walmart no
      pide un formato: dejar en el README por qué se eligieron estos.
      Hecho (2026-10-21): `src/reporting/export.py` (openpyxl, csv y
      fpdf2, ya en `requirements.txt`) y página "Reportes" de la app web
      (CU04: período, pasillo o góndola opcionales y formato; sin datos
      avisa y no genera archivo). Una fila por análisis: fecha, pasillo,
      góndola, % libre, alerta, estado y quién subió la foto. Por qué
      estos formatos: tabla de decisiones técnicas del README.
- [x] **#95** (dueño: Francisco) Analizar fotos indicando la ruta o la URL de un dataset, en
      vez de subirlas una por una (pedido de Francisco, 2026-11-16). Hoy
      «Análisis» (`PhotoForm`, `analyze()`) solo recibe un archivo subido.
      Dónde quedan las imágenes hoy: solo la foto **anotada** (con huecos
      en rojo) se guarda, en `<SHELFVISION_DATA_DIR>/media/analisis/
      <uuid>.jpg` (por defecto `data/processed/web/media/analisis/`; en
      Docker, `/data/media/analisis/`), y se sirve con sesión por
      `analisis_imagen`; la foto original no se guarda, solo su nombre en
      `photo_name`. `borrar_fotos` las borra a los 30 días (RNF05).
      Propuesta: un campo «Ruta o URL» alternativo a «Foto», para una foto
      o una carpeta, que llama a `analyze()` por cada imagen (lo mismo que
      hace `simular_camara`); mostrar la ruta de las anotadas en el
      detalle del análisis y en el README.
      Cuidados: una ruta escrita por el usuario permite leer archivos del
      servidor, así que solo se aceptan rutas dentro de una carpeta
      permitida (por ejemplo `data/raw/`, resuelta con `resolve()` para
      impedir `..`) y solo para Administrador y Jefe de Salón; una URL
      permite pedirle al servidor que abra direcciones internas (SSRF), así
      que solo `http`/`https`, sin direcciones privadas, con tiempo máximo
      y el tope de 20 MB y 50 megapíxeles de hoy; las fotos de SKU-110K no
      se pueden mostrar a terceros (`CLAUDE.md`, licencias). Decidir con el
      equipo si la URL es de una foto o de un dataset completo.
      **Hecho (2026-11-22)**, alcance decidido por Francisco: solo ruta, sin
      URL (que quedaría como ítem aparte si hace falta). En Análisis, el
      campo «Ruta de una foto o carpeta» reemplaza a subir la foto: una foto
      o las `.jpg`/`.png` de una carpeta (hasta 20, sin subcarpetas), con el
      pasillo y la góndola del formulario para todas. Solo se leen rutas
      dentro de `SHELFVISION_PHOTOS_DIR` (`data/raw/` por defecto), resueltas
      con `resolve()`; solo Administrador y Jefe de Salón (ya lo eran); mismos
      topes de 20 MB y 50 megapíxeles por foto; una foto mala se informa por
      nombre y no frena a las demás. 8 tests nuevos (322 en total) y WEB-10 en
      `docs/test-plan.md`. No se muestra la ruta de la foto anotada en el
      detalle (revelaría la estructura del servidor): queda en el README.
- [x] **#96** (dueño: Nicko) Paginación de la lista «Últimos análisis» (pedido de
      Francisco, 2026-11-16). Hoy `analisis()` corta en 50 con
      `[:50]` y no hay cómo ver los anteriores. Propuesta: `Paginator` de
      Django con 25 por página y `?pagina=N`; bajo la tabla, «Anterior»,
      «Página 2 de 7» y «Siguiente» con objetivos de 44 px (52 px en el
      teléfono), como los botones de `DESIGN.md`. El `.select_related`
      y el índice `analysis_gondola_fecha` ya sirven; la cuenta total es
      una consulta más. El historial de `gondola_detalle` también corta en
      30 (`[:30]`): usar el mismo componente. No cambia la navegación
      Anterior/Siguiente del #94, que consulta aparte. Con TDD en `tests/`.
      **Hecho (2026-11-16)** solo para «Últimos análisis» (25 por página,
      `?pagina=N`, parcial `_paginacion.html`); el historial de
      `gondola_detalle` sigue cortando en 30 (`[:30]`).
- [x] **#97** (dueño: Nicko) Ajustes de la app web para el teléfono, de la
      auditoría de 2026-11-16: el menú pasa a una segunda fila (con
      Administrador y Jefe ya no se escondían Reportes ni Alertas con su
      contador), se desliza con el borde difuminado y abre centrado en la
      sección actual; el formulario de Reportes usa 3 columnas bajo 1100 px
      (antes se superponían los campos); bordes de campos y botones
      «quiet» con contraste 3:1 (`--control`); en Góndolas y Alertas toda
      la tarjeta es el enlace (objetivo táctil de 44 px). Corrige además un
      `sr-only` del contador que ensanchaba la página. **Hecho (2026-11-16).**
      Sin tocar (se decidió dejarlo): el aviso de «Copiar enlace» sin
      HTTPS (hallazgo 3) y el resto de la auditoría (errores de campo,
      nombres repetidos, «Volver», refresco de Alertas cada 60 s).
- [x] **#98** (dueño: Mariana) Detalles de documentación para la entrega
      final (revisión del 2026-11-18): `Documento de Innovacion.md` y
      `Requisitos No Funcionales.md` (RNF08) decían 303 pruebas (hoy
      314); el estado del README, al 2026-11-16, no tenía la cámara
      defectuosa (#87) ni la navegación, paginación y ajustes para el
      teléfono (#94, #96, #97); y las carpetas «APK sistema» y «NO SQL»
      de la entrega no aplican (app web con SQLite; respuestas
      comunicadas por Mariana el 2026-11-18). **Hecho (2026-11-18)**:
      números y README al día, `docs/curso.md` con las respuestas y
      dos txt para el Drive: `Evidencias de sistema/Aplicación/APK
      sistema - no aplica.txt` y `Evidencias de sistema/Base de
      datos/NoSQL - no aplica.txt`.
- [x] **#99** (dueño: Mariana) Plan de pruebas en Word para ANEXOS de la
      entrega final (carpeta FINAL FASE 2 del Drive, «c. Plan de
      pruebas»). `docs/test-plan.md` no tenía la app web ni los C.U, decía
      RF05 pendiente y su último registro era del 2026-10-20. **Hecho
      (2026-11-18)**: sección 8 nueva (WEB-01 a WEB-09, un caso de uso por
      fila con sus pruebas de `tests/test_web.py`), DET-05 y AV-04 al
      día, trazabilidad de RF04 a RF06 y registro del 2026-11-18 (314
      pruebas). El Word, generado desde ese archivo en A4 horizontal,
      queda en `Fase 2/Evidencias Proyecto/Evidencias de
      documentación/Plan de pruebas/Plan de pruebas - ShelfVision AI.docx`.
- [x] **#100** (dueño: Mariana) Armar la carpeta FINAL FASE 2 del Drive
      compartido con el profesor (estructura del PDF del 2026-11-06, ver
      `docs/curso.md`), con los archivos del repositorio en su carpeta y
      sin enlaces en archivos versionados. Los documentos `.md` de base de
      datos van en PDF (con sus diagramas como imagen). Plazo: entrega
      final, 2026-11-20 a las 12:00. **En curso (2026-11-18)**: PDF del
      Modelo Lógico, Modelo Relacional y Diccionario de Datos generados
      fuera del repositorio; ZIP del código (sin las carpetas de
      evidencias) para «Código sistema»; `Documentación SCRUM - no
      aplica.txt` en `Gestion/` para la carpeta «Documentación SCRUM»
      (el equipo usa cascada, #92). «PTY4478 APT2.0 FASE 2.docx» no se
      sabe qué es: queda fuera por ahora (Mariana, 2026-11-18). El
      Excel de avance de C.U se copió además a la raíz de CAPSTONE (el
      Drive del equipo compartido con el profesor, #67) el 2026-11-19.
      **2026-11-19**: carpeta ordenada con Google Drive para escritorio,
      con la estructura del PDF (`FASE 2/` con las evidencias
      individuales y grupales; `Evidencias proyecto/` con Presentación,
      Evidencias de documentación en sus 5 carpetas, ANEXOS a-d y
      Evidencias de sistema). Se reemplazaron las copias del 2026-11-17
      que habían quedado viejas (Informe Final, Carta Gantt, RNF e
      Innovación), los `.md` pasaron a PDF y el resto de Diseño quedó en
      «Otros diagramas y diseño». Faltan en el Drive: las 3 pautas de
      reflexión, la Evaluación formativa final, los diagramas de
      actividad (#64), el video tutorial (#61) y la presentación final
      si cambia (#65). Las pautas son los ítems #101 a #103.
      **2026-11-20**: ya están en el Drive los diagramas de actividad,
      el video, la presentación corregida, las planillas de evaluación,
      la formativa 2.3 y la guía 2.4 (Nicko las subió el 19-11) y las
      autoevaluaciones 2.2 de Nicko y Mariana; el Informe Final, la
      Carta Gantt y la presentación se reemplazaron por las versiones al
      2026-11-20. Solo falta la autoevaluación 2.2 de Francisco (#102).
      **Hecho (2026-11-22)**: subida la autoevaluación 2.2 de Francisco
      (`Sandoval_Francisco_2.2_APT122_AutoevaluacionAvanceFase2.docx`, la
      misma del repositorio) a FINAL FASE 2 / FASE 2 / Evidencias
      individuales. La carpeta queda con las pautas 2.1 y 2.2 de los tres
      integrantes.
- [x] **#101** (dueño: Mariana) Pauta de reflexión y autoevaluación individuales de Mariana
      para la entrega final (2026-11-20, 12:00; «pautas» son las dos,
      según Mariana, 2026-11-20: el diario de reflexión 2.1 y la
      autoevaluación 2.2). **Hecho (2026-11-20)**: las dos completas, en
      el repositorio y en el Drive. Van en FINAL FASE 2 / FASE 2 /
      Evidencias individuales del Drive.
- [x] **#102** (dueño: Francisco) Pauta de reflexión y autoevaluación individuales de Francisco
      para la entrega final (2026-11-20, 12:00; «pautas» son las dos,
      según Mariana, 2026-11-20: el diario de reflexión 2.1 y la
      autoevaluación 2.2). Su diario 2.1 ya estaba completo (repositorio y
      Drive). **Hecho (2026-11-22)**: la autoevaluación 2.2
      (`Sandoval_Francisco_2.2_APT122_AutoevaluacionAvanceFase2.docx`), con
      la misma plantilla y marcas «(X)» que las de Nicko y Mariana. Marcó:
      1, 2, 3 y 4 «Completamente logrado»; 5, 6 y 7 «Logrado»; 8 (inglés)
      «No logrado», porque el profesor no lo exige a este grupo (2026-11-18),
      igual que sus compañeros. Total 82% (formativa, sin nota). Va en FINAL
      FASE 2 / FASE 2 / Evidencias individuales del Drive. Reemplaza al #69.
- [x] **#103** (dueño: Nicko) Pauta de reflexión y autoevaluación individuales de Nicko
      para la entrega final (2026-11-20, 12:00; «pautas» son las dos,
      según Mariana, 2026-11-20: el diario de reflexión 2.1 y la
      autoevaluación 2.2). **Hecho (2026-11-20)**: las dos completas, en
      el repositorio y en el Drive. Van en FINAL FASE 2 / FASE 2 /
      Evidencias individuales del Drive.
- [x] **#104** (dueño: Francisco) Repositorio de código para que Walmart
      revise los algoritmos (mensaje del profesor, 2026-11-22): repositorio
      nuevo en GitHub solo con el código fuente (`src/`, `web/`,
      `scripts/`, `tests/`, `Dockerfile`), un `README.md` (descripción,
      estructura, algoritmos, instalación y ejecución) y la documentación
      técnica de la lógica de la solución. Sin documentos académicos ni
      administrativos de las Fases 1, 2 y 3 (`Fase 1/`, `Fase 2/`), ni
      minutas, bitácora, Carta Gantt ni archivos de Claude Code
      (`CLAUDE.md`, `.claude/`). Al terminar, enviarle el enlace al
      profesor. **Cuándo**: no se empieza hasta que el MVP esté terminado
      al 100% y pulido (indicación de Francisco, 2026-11-22), para que el
      repositorio muestre la versión final. **Autoría**: Claude no figura
      como coautor del repositorio (ni `Co-Authored-By` ni pie en PR).
      Fecha límite: por definir (pregunta abierta en `docs/curso.md`:
      también si es público o privado y si lleva los pesos del detector,
      de SKU-110K, de licencia académica).
      **Hecho (2026-11-22)**: repositorio público
      https://github.com/fsandovalva-dev/capstone-shelfvision-walmart, con
      commits solo a nombre de Francisco (sin Claude como coautor; el 2026-11-23
      se sumaron el inicio rápido con Docker y `.env.example`) y 158
      archivos: `src/`, `web/`, `scripts/`, `tests/`, `Dockerfile`, un
      README reescrito y la documentación técnica de `docs/` (más
      `docs/decisiones-de-diseno.md`, con las reglas de código de
      `CLAUDE.md`). Incluye los dos pesos, como indicó Francisco. Se
      excluyó todo lo de las Fases 1 y 2, `PROGRESS.md`, `CLAUDE.md`,
      `.claude/` y las minutas; 318 pruebas pasan (se quitó
      `tests/test_sql_script.py`, que leía el SQL de `Fase 2/`). Falta
      enviarle el enlace al profesor.
- [ ] **#105** (dueño: Francisco) Comparar el detector YOLO26 con otros
      modelos de detección. Hoy solo hay evidencia de `yolo26s` contra
      `yolo26s-p2` (DET-03) y del efecto de la cabeza sin NMS; no hay una
      comparación contra otras familias de modelos, y la comisión puede
      preguntar por qué YOLO26 y no otro. Comparar, en las mismas
      condiciones (mismos datos de entrenamiento de SKU-110K, `max_det`
      1000, `imgsz` 1280, y el NMS que corresponda a cada modelo): `yolo26n`,
      `yolo26s` y `yolo26m`; una generación anterior de YOLO del mismo
      tamaño; un detector basado en transformers (ej. RT-DETR); y, si hay
      tiempo, uno de dos etapas (ej. Faster R-CNN). Medir en el *test* de
      SKU-110K y en las 12 fotos de prueba de Kaggle: mAP50, mAP50-95,
      recall, segundos por foto en CPU y tamaño de los pesos; anotar también
      la licencia de cada uno. El entrenamiento va en el PC con GPU NVIDIA
      (el laptop no tiene; `yolo26s` tarda ~7,5 h): reservarlo y empezar
      ya, porque son varias corridas. Entregable: filas nuevas `DET-xx` en
      `docs/test-plan.md`, la decisión en `docs/decisiones-de-diseno.md` y la
      tabla de decisiones del README. Debe estar listo antes de la
      presentación ante la comisión (2026-12-02, según el equipo; `docs/curso.md`
      aún dice 2026-12-03 o 2026-12-04, por confirmar). Si una comparación no
      alcanza a entrenarse, declararla como limitación en vez de omitirla.
- [ ] **#106** (dueño: Francisco) Justificar todas las decisiones de
      arquitectura, stack, modelos y diseño para la presentación ante la
      comisión (2026-12-02, según el equipo). Cada decisión debe tener su
      alternativa descartada, el criterio y la evidencia (medida o una
      fuente); la que no tenga evidencia se mide, o se declara como
      limitación. Entregable: `docs/justificacion-decisiones.md`, con una
      tabla decisión / alternativas / criterio / evidencia / límite, y
      preguntas probables de la comisión con su respuesta. Decisiones a
      cubrir: (1) **arquitectura**: pipeline modular de cuatro etapas,
      enfoque híbrido OpenCV antes de YOLO26, orden dewarping, CLAHE,
      segmentación y recorte, ROI automática, niveles de repisa híbridos,
      góndola acotada a lo detectado, alerta por góndola completa, análisis
      2D con profundidad de 25 cm, una sola clase de producto, hueco de al
      menos un ancho de producto, oclusión por personas y cámara defectuosa;
      (2) **modelos**: YOLO26 (ver #105), tamaño `yolo26s`, cabeza sin NMS,
      `imgsz` 1280, `max_det` 1000, `conf` 0,25, fine-tuning y sus datos,
      `yolo26n` para personas, segmentación clásica y no aprendida, CLAHE
      (`clip_limit` 2,0 y bloques de 8x8) y el dewarping, que sin
      calibración de lente real solo aplica CLAHE; (3) **stack**: Python
      3.13, Django contra FastAPI y React, SQLite contra PostgreSQL,
      sesiones contra JWT, bcrypt, openpyxl y fpdf2, Docker, gunicorn con un
      worker, pytest, GitHub Actions, pip-audit y Trivy; (4) **negocio y
      datos**: umbral de 30% (sentido invertido, simulación con recall 0,9,
      87% de quiebres detectados), formato de los reportes, perfiles y
      roles, SKU-110K, Kaggle, SHARD y Roboflow con sus licencias, y los
      límites de la evaluación (12 fotos de prueba y un solo quiebre real).
      También resolver las cifras de la lámina 10 de la presentación que no
      coinciden con sus notas (mAP50 de SKU-110K 0,935 contra 0,950, y 0,844
      contra 0,854 en fotos que el modelo no vio) y la lámina 7, que dice que
      se corrige la lente aunque hoy solo corre CLAHE.
- [x] **#107** (dueño: Mariana) Ajustes de contenido de la presentación tras el ensayo del
      2026-11-23 (comentarios recibidos en el ensayo, anotados por Mariana),
      para la presentación ante la comisión (2026-12-02, 09:00):
      - Marcar con **negritas** las palabras clave de cada lámina.
      - Lámina 4 (Alcances): dividirla en dos mitades, a la izquierda lo
        que el sistema cubre y a la derecha lo que queda fuera del alcance.
      - Agregar cuántos datasets se usaron y cuántas imágenes tiene cada
        uno (datos en `docs/datasets.md`).
      **No se modifica** (el ensayo los dio por buenos): el diseño, que se
      ve sobrio; la lámina 9 (Decisiones que mejoraron el resultado); la 10
      (Resultados), salvo lo que corrija el #106; y la 15 (Retrospectiva).
      La presentación es un `.pptx` binario: quien la edite parte de la
      versión de `main` y los PR del #107 al #109 se mergean de a uno.
      **Hecho (2026-11-24)**: negritas en las palabras clave (láminas 2,
      3, 6, 7, 8 y 12 a 15); la lámina 4 en dos mitades, «Qué cubre» (✓) y
      «Fuera del alcance» (✕), con frases de una línea y el detalle en las
      notas del orador; y una lámina nueva, la 9, «Datasets: 6 fuentes y
      37.887 fotos», con las fotos y el uso de cada dataset (cifras del
      README). La línea de hitos de la lámina 6 agrega la comisión del 2
      dic. La presentación pasa de 16 a 17 láminas: desde la 9 los números
      corren en uno (Francisco 7 a 12, Mariana 4 a 6 y 13 a 15, Nicko 1 a 3,
      16 y 17). Revisada exportándola a PDF desde PowerPoint; la copia del
      Drive (FINAL FASE 2) quedó igual a la del repositorio.
- [x] **#108** (dueño: Mariana) Diagramas para la presentación (ensayo del 2026-11-23): un
      **dibujo de la arquitectura** del sistema (sus componentes: cámaras o
      fotos, pipeline de visión, app web, base de datos y usuarios) y un
      **diagrama de flujo** de lo que pasa con una foto (el flujo escrito
      solo con texto no sirve, prefieren el diagrama). Se agregan a la
      presentación con el mismo diseño sobrio. Punto de partida: los
      diagramas de componentes, de secuencia y de arquitectura de
      `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/`.
      **Hecho (2026-11-30)**: la lámina 7 pasa a «Arquitectura del
      sistema», un dibujo con las fotos y la evaluación por lotes (CU07), el
      servidor Docker con la app web, el pipeline de visión en sus tres
      etapas, la base de datos y las fotos anotadas, y los tres perfiles y
      los reportes; y una lámina nueva, la 8, «Flujo de una foto», con las
      decisiones del código (cámara defectuosa, sin productos o góndola
      tapada, umbral de 30 %, alerta que se abre o se cierra). Los dos con
      la paleta y la letra de la presentación y con notas del orador. La
      presentación queda en 18 láminas (Nicko 1 a 3, 17 y 18; Mariana 4 a 6
      y 14 a 16; Francisco 7 a 13). La lámina 7 ya no dice que siempre se
      corrige el lente (lo que observaba el #106). Revisada exportándola a
      PDF desde PowerPoint; la copia del Drive quedó igual a la del
      repositorio.
- [x] **#111** (dueño: Mariana) Quitar de la presentación la lámina «3.
      Demo: flujo completo», porque el diagrama «Flujo de una foto» (#108)
      ya muestra ese recorrido (pedido de Mariana, 2026-11-30). **Hecho
      (2026-11-30)**: la presentación queda en 17 láminas (Nicko 1 a 3, 16
      y 17; Mariana 4 a 8, 14 y 15; Francisco 9 a 13). Revisada abriéndola
      en PowerPoint; la copia del Drive quedó igual a la del repositorio.
- [x] **#112** (dueño: Mariana) Cambios a la presentación pedidos en el
      ensayo del 2026-11-30: el diagrama de arquitectura con menos texto
      (solo títulos e íconos), letra más grande en el diagrama de flujo, y
      sacar las láminas de demo y dejar una lista para el video de
      demostración de Nicko. **Hecho (2026-12-01)**: lámina 7 con títulos e
      íconos; lámina 8 con letra de 31 px (frases más cortas: «Corregir
      imagen», «¿Foto válida?», «Abrir alerta»...); las dos demos se
      reemplazan por una sola, la 14, «3. Video Demo», con el video que
      Nicko insertó en el Drive la noche del 2026-11-30 (un recuadro que
      abre el video de Google Drive al hacer clic). La presentación queda
      en 16 láminas: Nicko 1 a 3, 14, 15 y 16; Mariana 4 a 8; Francisco 9 a
      13. Revisada exportándola a PDF desde PowerPoint; la copia del Drive
      quedó igual a la del repositorio. Nota: la versión del Drive de Nicko
      se había reemplazado por error y se recuperó del historial de
      versiones antes de combinarla.
- [x] **#109** (dueño: Mariana) Logos en la lámina 8 (Stack tecnológico), para que todos
      identifiquen cada tecnología: Python, OpenCV, NumPy, YOLO26
      (Ultralytics), PyTorch, Django, SQLite, openpyxl, fpdf2, pytest,
      Docker y GitHub Actions (ensayo del 2026-11-23). Usar los logos
      oficiales de cada proyecto, respetando sus reglas de uso.
      **Hecho (2026-11-24)**: logos oficiales sobre cada tarjeta (Simple
      Icons y el logo de Ultralytics); openpyxl y fpdf2 no tienen logo, así
      que llevan íconos de archivo Excel, PDF y CSV (Phosphor). Va en el
      mismo PR del #107 porque los dos cambian el mismo `.pptx`.
- [x] **#110** (dueño: Francisco) Documentar qué algoritmo y qué configuración se usaron para
      entrenar el detector, para responder a la comisión (pedido del
      2026-11-23). Lo que ya se sabe (de `scripts/train_detector.py`,
      `docs/training.md` y los parámetros guardados en
      `weights/yolo26s-finetune-ruido-v3.pt`): aprendizaje supervisado con
      transferencia de aprendizaje desde `yolo26s.pt` (preentrenado en
      COCO), reentrenado en SKU-110K con una sola clase («producto»), hasta
      50 épocas, `imgsz` 1280 y parada temprana tras 15 épocas sin mejora;
      el ajuste fino usa SGD (lr0 0,002, momentum 0,937, weight decay
      0,0005, 3 épocas de calentamiento), 30 épocas, batch 2, aumentación
      mosaic, volteo horizontal y brillo, y copias con ruido de cámara.
      **Falta**: el optimizador del entrenamiento base sobre SKU-110K
      (Ultralytics usa `optimizer=auto` y elige uno según el largo del
      entrenamiento): sacarlo del `args.yaml` o del registro de esa
      corrida, que quedó en el PC de entrenamiento de Francisco. Va en
      `docs/training.md` y en el #106.
      **Hecho (2026-11-25)**: sección 8 de `docs/training.md`, sacada de
      los registros y `args.yaml` de las corridas. El entrenamiento base usó
      **AdamW** (lr 0,002, momentum 0,9), no MuSGD, porque fueron 6.450
      iteraciones (menos de 10.000). Para el #106: las 12 fotos de Kaggle
      eligieron `best.pt` y la variante final, así que su mAP50 0,844 no es
      una prueba independiente; y el entrenamiento base tomó ~9,7 h según
      `results.csv`, no las ~7,5 h anotadas.
- [x] **#31** (descartado 2026-11-19: el equipo ya no lo considera; el proyecto se presenta formalmente el 2026-12-03 o 2026-12-04, indicación de Mariana) Excluir de la medición la bodega de reserva que hay sobre
      la góndola de venta (Walmart no la evalúa; acuerdo del 2026-09-16
      en el README). Hoy `compute_availability()` acota la góndola "del
      primer al último nivel con productos", y las cajas de la bodega
      cuentan como productos: sus huecos pueden disparar alertas falsas.
      Opciones: descartar el nivel sobre la última repisa de venta, o
      cortar por altura en la imagen. Las islas del pasillo tampoco se
      miden (ya quedó en el README).
- [x] **#32** (descartado 2026-11-19: el equipo ya no lo considera; el proyecto se presenta formalmente el 2026-12-03 o 2026-12-04, indicación de Mariana) Fotos propias de góndolas en tienda (con permiso),
      clasificadas por ángulo (frontal, lateral, desde arriba, gran
      angular), y un set chico anotado a mano en el formato estándar.
      Las pide el acta de la primera reunión con Walmart y sirven para:
      (1) medir IoU contra anotación a mano, como evaluará Walmart
      (agregarlo a `docs/test-plan.md`, #19); (2) control con ángulo real,
      que #22 no tiene; (3) demos sin SKU-110K. Probar CU07 con este set.
- [x] **#9** (dueño: Mariana) Documentar especificaciones técnicas y diagramas en `docs/`.
      Hecho (2026-10-22): `docs/especificacion-tecnica.md`, sacado del
      código y no del diseño de la Fase 1: convenciones de coordenadas,
      diagrama del flujo de datos, contrato de cada etapa (entrada,
      salida y estructuras), parámetros con sus valores, formato del JSON
      de salida, rutas y permisos de la app web, modelo de datos, reglas
      de negocio por caso de uso y comandos. Enlazado desde el README.
- [x] **#14** (descartado 2026-11-19: el equipo ya no lo considera; el proyecto se presenta formalmente el 2026-12-03 o 2026-12-04, indicación de Mariana) Datasets con imágenes tipo cámara de seguridad (vista alta,
      oblicua, gran angular/fisheye, pasillo completo) para validar
      dewarping y segmentación en condiciones parecidas a Walmart.
      Candidatos en `docs/datasets.md` ("Candidatos tipo cámara de
      sala"): ninguno público combina cámara de sala real con anotación
      de productos. Siguientes pasos: (1) descargar SHARD; (2) pedir
      MMPTrack (entorno *retail*, cámaras fijas calibradas); (3) generar
      imágenes "tipo CCTV" sintéticas a partir de SHARD y Kaggle (no de
      SKU-110K: su licencia prohíbe modificar sus fotos)
      (distorsión fisheye con `LensCalibration`, homografía oblicua,
      baja resolución, compresión JPEG, ruido), transformando también
      sus anotaciones. Walmart no comparte fotogramas reales de sus
      cámaras (#21), así que el paso (3) es ahora el principal sustituto
      de la cámara de sala y sube de prioridad.
- [x] **#17** (descartado 2026-11-19: el equipo ya no lo considera; el proyecto se presenta formalmente el 2026-12-03 o 2026-12-04, indicación de Mariana) Limitaciones de la segmentación que siguen tras #15 (F1
      de repisas 0.82 en SHARD):
      - Líneas sobre filas de productos iguales (bandas de color o
        bordes superiores alineados de bolsas y cajas apiladas): los
        chequeos clásicos probados en #15 no las separan de las
        repisas. Atacarlas en `src/postprocessing/` con el detector
        (#5): una línea que cruza por el medio de productos detectados
        no es repisa.
      - Recall 0.85: el soporte de borde descarta repisas reales tapadas
        en parte (postes, productos colgantes).
      - Localización: la diferencia con la altura anotada en SHARD está
        centrada (mediana +0.5% del alto) pero dispersa (desv. estándar
        2%), por el grosor del borde de repisa y el ruido de anotación;
        con tolerancia 5% el F1 es 0.88.
      - Fotos con perspectiva fuerte y primeros planos de productos
        colgantes (sin repisas).
      - ROI casi igual a la imagen en primeros planos y validación con
        cámaras de sala: siguen en #14. Para lo que SHARD no cubre
        (repisas inclinadas, contorno de la góndola), set chico
        etiquetado a mano (polilíneas, ej. en CVAT o Label Studio).
- [x] **#24** (descartado 2026-11-19: el equipo ya no lo considera; el proyecto se presenta formalmente el 2026-12-03 o 2026-12-04, indicación de Mariana) Preguntas para la próxima reunión con
      Walmart (fecha: por definir). Hasta ahora no han dicho nada de sus
      cámaras, y del Dataset Oculto probablemente no puedan decir nada
      (#21):
      - ¿Aceptan correr el sistema (imagen Docker) en sus instalaciones
        con el Dataset Oculto y entregarnos solo las métricas?
      - Si no pueden mostrar el Dataset Oculto, ¿pueden describirlo sin
        imágenes (cantidad de fotos, tipo de góndolas, condiciones)?
      - Cámaras: modelo de cámara y lente, campo de visión, altura y
        ángulo de montaje, resolución y compresión de los fotogramas.
      - ¿Tienen parámetros de calibración de lente (ej. con tablero de
        ajedrez)? Los usaría `LensCalibration` (#3).
      - Umbral: el acta de la primera reunión dice "menos del 30% de
        productos disponibles", y el sistema alerta con espacio libre
        >= 30%. ¿Cuál de las dos lecturas quieren? (#30)
      - Alcance: la primera reunión propuso pan y pollo "en principio".
        ¿Aceptan no perecibles?
      - Medidas estándar de la góndola que iban a enviar (profundidad,
        alto y ancho de módulo). El ancho de módulo daría la escala cm/px
        del Nivel 1.
      - Su IoU, ¿se mide sobre los productos o sobre los espacios vacíos?
      - El par de imágenes de ejemplo difíciles que ofrecieron.
      - ¿Qué hito es "antes del 18" (mencionado en la reunión del
        2026-09-30)?

## Hecho

- [x] **#33** (dueño: Francisco) Verificar el detector `yolo26s` fuera de SKU-110K, en las
      condiciones con que evaluará Walmart (IoU contra anotación a mano;
      fotos frontales, en ángulo y desde arriba). Hoy solo está medido en
      el test de SKU-110K, que es igual al entrenamiento. Depende del modo
      por lotes de #8 (CU07). Con datos ya descargados:
      (1) Kaggle supermarket-shelves (45 fotos con productos anotados,
      CC0, no usadas al entrenar): P, R, mAP50 y mAP50-95;
      (2) las mismas fotos giradas con `oblique_view()` a 20° y 35° (#22);
      (3) Roboflow Out Of Stock y Empty Shelf (espacios vacíos anotados):
      IoU entre los huecos de `compute_availability()` y los vacíos
      anotados; (4) revisión a ojo de botellas y envases cilíndricos
      frente a cajas (los datos no etiquetan la forma). Después, el set
      propio de #32. Criterio: reentrenar (fine-tuning con Kaggle CC0,
      fotos propias y aumentación de giros chicos, color y ruido) solo si
      alguna medición queda bajo mAP50 0.70 (referencia de Walmart: con
      ~70% el problema está casi resuelto); nunca generar imágenes
      sintéticas desde SKU-110K (licencia). Primera prueba de humo con #8
      (2026-10-10, 6 fotos de Kaggle, ver `docs/test-plan.md`): R 0.425
      por la foto 030 (verduras sueltas, fuera del alcance: 21 de 546);
      sin ella, R 0.70. Falsa alerta en la 020 (refrigeradores llenos,
      34% libre contra 11% de la anotación): los marcos entre puertas,
      letreros y vidrio borroso cuentan como huecos de al menos un ancho
      de producto (criterio de #6). Registrar los resultados en
      `docs/test-plan.md` (#19). Paso (1) hecho en #34 (2026-10-20, 45
      fotos): mAP50 0.713 (justo sobre 0.70), mAP50-95 0.423, R 0.644;
      el recall en envasados (0.71) causa casi todas las falsas alertas,
      así que se recomienda el fine-tuning aunque el mAP50 pase el
      criterio. Las 45 fotos ya se usaron para evaluar: para afinar con
      ellas, separar entrenamiento y prueba. Pasos (2) y (3) hechos (2026-10-20, detalle en el registro de
      `docs/test-plan.md`): Kaggle girado, mAP50 0.704 de frente, 0.688 a
      20° y **0.637 a 35°** (bajo el criterio 0.70; mAP50-95 de 0.41 a 0.21:
      se pierde la localización, no el recall). Roboflow Out Of Stock
      (200 fotos): IoU de huecos 0.106, 24 falsas alertas y 2 quiebres
      (2 detectados); Empty Shelf (60): IoU 0.162, 3 falsas alertas. Sus
      espacios vacíos son chicos y no comparables con huecos de un ancho
      de producto. Con 35° se cumple el criterio: toca el fine-tuning
      (Kaggle CC0 separado en entrenamiento y prueba, aumentación de giros,
      color y ruido). Paso (4) hecho (2026-10-20, a ojo y con las métricas por foto de
      #34): de frente, las botellas (026, R 1.00) y las latas y potes
      (R 0.93 a 0.98) se detectan igual de bien que las cajas (017, R
      0.94); el IoU de las latas es menor (0.72 a 0.77 contra 0.89) por
      cómo se cortan las pilas. El único fallo claro (028, R 0.27) es
      oclusión y ángulo, no la forma. Los envasados con recall bajo son
      botellas chicas y lejanas (013, 022), lácteos (032) y el
      refrigerador (020). Pendiente: el set propio (#32) y el
      fine-tuning, que no es urgente (se dejó para cuando el PC esté
      libre). Plan, ya probado hasta el arranque: Kaggle CC0 sin las 8
      fotos de frutas y verduras sueltas (005, 007, 014, 023, 029, 030,
      033, 034), separado por foto en 24 de entrenamiento y 12 de prueba
      (001, 004, 009, 012, 016, 019, 022, 026, 031, 037, 040, 043);
      entrenamiento con las 24 más sus vistas giradas a 20° y 35° (15°
      hacia abajo, `oblique_view()`) y 300 fotos de SKU-110K `train` para
      no olvidar; desde `yolo26s/weights/best.pt`, 30 épocas, SGD lr0
      0.002, `imgsz=1280`, batch 2, `nms=False`, `max_det=1000`, giro 3°,
      perspectiva 0.0005, saturación 0.7. Reducir las fotos de Kaggle a
      2560 px de lado mayor antes: a tamaño completo (5616 x 3744) la
      carga de datos da ~10 s por iteración; reducidas, ~4 s (unos 12 min
      por época con 2 procesos de carga). Línea base en las 12 fotos de
      prueba (`yolo26s` actual), mAP50 / mAP50-95: de frente 0.809 /
      0.481; 20° 0.781 / 0.334; 35° 0.703 / 0.217. Aceptar el modelo
      nuevo solo si mejora esas cifras y no baja el mAP50-95 de 0.610 en
      el `test` de SKU-110K; con 12 fotos de prueba, el resultado es
      orientativo hasta tener el set propio (#32).
      Primer fine-tuning (2026-10-21, `scripts/prepare_finetune_dataset.py`
      y `train_detector.py finetune`; 30 épocas en ~8 min, 7,5 it/s, mejor
      época 27): **NO se acepta**. Mejora las 12 fotos de prueba, mAP50 /
      mAP50-95 (antes -> ahora): de frente 0.809 / 0.493 -> 0.854 / 0.540;
      20° 0.778 / 0.334 -> 0.837 / 0.530; 35° 0.701 / 0.225 -> 0.818 /
      0.488. Pero en el `test` de SKU-110K el mAP50-95 baja de 0.610 a
      **0.533** (mAP50 0.950 -> 0.940, R 0.885 -> 0.877), bajo el criterio.
      Las 12 fotos también eligieron el `best.pt` y las vistas giradas de
      prueba usan la misma homografía que las de entrenamiento, así que la
      mejora en 20° y 35° es optimista. Siguiente prueba: más fotos de
      SKU-110K para no olvidar (ej. 1500), lr0 menor o menos épocas.
      Segundo fine-tuning (2026-10-21, 1500 fotos de SKU-110K, lr0 0.0005,
      30 épocas, mejor época 25): tampoco pasa. Kaggle de prueba, mAP50 /
      mAP50-95: de frente 0.834 / 0.531, 20° 0.823 / 0.503, 35° 0.805 /
      0.447 (menos que el primero, aún sobre la línea base). `test` de
      SKU-110K: mAP50 0.943, R 0.880, **mAP50-95 0.548** (bajo 0.610). Lo
      que se pierde es localización (mAP50 casi igual), consistente con que
      las cajas de Kaggle se dibujan más sueltas que las de SKU-110K.
      **Decisión (2026-10-21, Francisco): se acepta el primer fine-tuning**
      (`yolo26s-finetune`, 300 fotos de SKU-110K, lr0 0.002) y se relaja el
      criterio: SKU-110K no es el dominio de Walmart; el mAP50 en su `test`
      casi no cambia (0.950 -> 0.940) y en fotos fuera de dominio sube 4 a 12
      puntos, sobre todo en ángulo. El mAP50-95 en SKU-110K (0.533) se
      informa, y se revisa con el set propio (#32). Los pesos
      (`data/processed/training/yolo26s-finetune/weights/best.pt`) se
      comparten por Drive como `yolo26s`; `run_pipeline.py` y la app web los
      usan con `--weights` y `SHELFVISION_WEIGHTS`. Reproducir:
      `prepare_finetune_dataset.py --sku-images 300` y `train_detector.py
      finetune` (docs/training.md). Resultados en DET-07 de `docs/test-plan.md`.
- [x] **#34** (dueño: Francisco) Análisis de resultados del informe
      intermedio (2026-10-20), en `docs/analisis-resultados.md` y la
      sección 3 del informe (#27). Pipeline completo en CPU sobre las 45
      fotos de Kaggle (CC0, no usadas al entrenar) con su anotación
      (`run_pipeline.py --annotations`); el resultado esperado es la
      anotación medida con el mismo pipeline (`measure_boxes()`). 10
      mejores y 10 peores casos con lámina (entrada | sistema |
      esperado) en `docs/analisis-resultados/`, causa y propuesta.
      Detector (Ultralytics `val`): P 0.843, R 0.644, mAP50 0.713,
      mAP50-95 0.423 (en test de SKU-110K, 0.950 / 0.610). Sistema, 44
      fotos únicas (la 035 repite la 004): P 0.889, R 0.555, alerta
      correcta 84%, error medio de % libre 9.6 pts; envasados (36): P
      0.900, R 0.713, alerta 92%, 6.2 pts; frutas y verduras sueltas (8,
      fuera del alcance): R 0.156, 4 de las 6 falsas alertas. Mediana de
      0.51 s por foto. Patrones: el recall fuera de dominio crea huecos
      falsos (6 de 7 errores de alerta son falsas alertas); vidrio,
      sombra y desenfoque en refrigeradores (#46); pocos productos por
      repisa (011, el único quiebre real del set, queda 3 puntos bajo el
      umbral). Acciones: fine-tuning (#33), declarar fuera del alcance lo
      que va a granel (#24), #46 y medir quiebres reales (Roboflow, #32).
- [x] **#28** (dueño: Francisco) Aplicación web mínima en `web/`
      (Django 6.1 + SQLite; stack elegido el 2026-10-18 con un consejo
      de 5 perspectivas: Django trae login, roles, bcrypt, CSRF, ORM y
      migraciones probados, y React duplicaba el trabajo para una
      interfaz que Walmart considera opcional; justificación en el
      README, "Estrategia Algorítmica y Arquitectura"). CU00: login con
      RUT o correo, vista principal por perfil (Administrador ->
      Usuarios, Jefe de Salón -> Análisis, Reponedor -> Alertas) y
      bloqueo tras 5 intentos fallidos. CU06: el Administrador crea y
      edita usuarios con rol y estado; la contraseña la define el
      usuario con un enlace de un solo uso (sin contraseñas por correo)
      y desactivar una cuenta cierra sus sesiones. Los usuarios se
      desactivan, no se borran. CU01 desde la web: subir una foto,
      correr `run_image()` y guardar en la base el % libre de la góndola
      completa, la alerta y la foto anotada (solo visible con sesión).
      Imagen Docker con gunicorn (1 worker: cada uno cargaría su copia
      de YOLO26) y volumen `/data` para la base, las fotos y los pesos.
      Tests: 10 en `tests/test_web.py` (pytest-django); suite completa
      203 OK. Prueba manual de punta a punta con YOLO real (pesos
      `smoke`, foto Kaggle 039): login, crear usuario, análisis en
      7,4 s con la carga del modelo. Auditoría antes de publicar
      (2026-10-19, `docs/auditoria-app-web.md`, contra RF, RNF, CU y
      mockups) y rediseño con las skills `design-taste-frontend` e
      `impeccable` (contexto en `PRODUCT.md`, sistema en `DESIGN.md`):
      mundo "fleje de góndola" elegido por el usuario entre 6
      direcciones (cada góndola dibujada como sus repisas, con los
      huecos en su posición real), estilos, fuente e íconos servidos
      desde la app sin CDN (whitenoise). P0 resueltos: pasillo y
      góndola al subir la foto; ciclo de la alerta (Activa, En proceso
      con quién y desde cuándo, Completada; una foto nueva reemplaza la
      alerta abierta o confirma la reposición); vista de alertas para
      el teléfono con recarga cada minuto; estados vacíos y páginas
      403/404/500; sesión que expira tras 2 h sin uso; foto de hasta
      20 MB; dígito verificador del RUT; el Administrador no puede
      desactivarse; el modelo se precarga al arrancar el servidor.
      Adaptado al alcance por góndola completa (#40, 2026-10-19): el
      fleje muestra solo la geometría de los huecos, sin % ni quiebre
      por repisa. Tests: 22 en `tests/test_web.py`. Pendiente: confirmar con el
      profesor que Django + SQLite cuenta como "estándar de la
      industria" y CU06 como implementado; los P1 de la auditoría
      quedan en #7, #39, #43, #44 y #45.
- [x] **#1** (dueño: Francisco) Implementar
      `src/preprocessing/roi_filter.py`: recortador de región de interés
      (ROI) sobre la góndola detectada, incluyendo normalización de
      coordenadas `[x_min, y_min, x_max, y_max]`. API: `normalize_roi()`
      (ordena, redondea hacia afuera, recorta a la imagen), `crop_roi()`
      -> `RoiCrop` (copia del recorte + ROI usada) y
      `RoiCrop.to_original()` para devolver detecciones del recorte a
      coordenadas de la imagen original. ROI parcialmente fuera se
      recorta; totalmente fuera, imagen None o vacía -> `ValueError`. La
      ROI llega como parámetro; la entrega la segmentación automática de
      la góndola (ítem #4).
- [x] **#2** (dueño: Francisco) Implementar pruebas unitarias en
      `tests/test_preprocessing.py` para `roi_filter.py` (casos: ROI
      dentro de límites, ROI fuera de límites, imagen vacía/None) — 16
      tests, suite completa 24/24 OK.
- [x] **#3** (dueño: Francisco) Implementar filtros CLAHE y dewarping en
      `src/preprocessing/`: `image_correction.py` con `correct_image()`
      (dewarping y luego CLAHE) -> `CorrectedImage` (imagen +
      calibración usada, con `to_original()`/`to_original_points()` para
      devolver detecciones a coordenadas de la imagen original).
      `dewarp()` corrige solo la distorsión de lente (modelo pinhole o
      fisheye de OpenCV) y conserva el tamaño y la matriz de cámara.
      `apply_clahe()` ecualiza solo la luminancia (Lab) para no alterar
      colores. `LensCalibration.approximate(k1)` da una calibración
      genérica mientras no existan las reales. 21 tests en
      `tests/test_image_correction.py` (entre ellos, una repisa curvada
      con distorsión sintética que vuelve a quedar recta). Validaciones
      de imagen compartidas en `_validation.py`. Pendiente: pedir a
      Walmart el modelo de cámara y lente, o los parámetros de
      calibración si ellos calibran con un tablero de ajedrez (no
      comparten imágenes de sus cámaras, #21). Los datasets públicos no traen
      distorsión de lente: con ellos se usa solo CLAHE (sin
      calibración).
- [x] **#4** (dueño: Francisco) Implementar la segmentación automática
      de la góndola y sus repisas en `src/preprocessing/` (cambio de
      alcance 2026-09-27: ningún usuario define la ROI). Visión clásica,
      antes de YOLO26. Hecho: `gondola_segmentation.py` con
      `segment_gondola()` -> `GondolaSegmentation` (ROI, `ShelfLine` por
      repisa, bbox por nivel y `found`). Método: saltos del brillo
      promedio por fila en franjas verticales, enlazados entre franjas
      (permite repisas inclinadas por perspectiva). Se descartó Canny +
      Hough: el texto de las etiquetas dominaba y cada fila de cajas
      salía como repisa. Sin repisas detectadas -> imagen completa con
      `found=False` (contingencia de análisis global). Visor:
      `scripts/visualize_segmentation.py` (láminas + `metrics.csv` en
      `data/processed/segmentation_preview/`). Métricas aproximadas en
      `src/evaluation/segmentation_proxy.py`, que usan las anotaciones
      existentes como evidencia indirecta. Línea base (100 imágenes por
      dataset): 99-100% de las anotaciones (incluidos los espacios
      vacíos) quedan dentro de la ROI; en SKU-110K la ROI ocupa el 91%
      del área, el 52% de los productos queda apoyado sobre una repisa
      detectada y el 76% de las repisas detectadas tiene productos
      encima. La métrica de repisas con productos subestima: el borde
      superior de la góndola y las repisas vacías son líneas correctas
      sin productos encima. Limitaciones conocidas y cómo atacarlas: ver
      ítem #15. Pendientes: set de validación con góndolas/repisas, y
      evaluarlo en condiciones de cámara de sala (imágenes sintéticas,
      #14; Walmart no comparte imágenes reales, #21).
      Especificación original: debe entregar la ROI de la góndola
      (entrada de `crop_roi()`) y, para el Nivel 1, los límites de cada
      repisa. Corre después de `correct_image()`, sobre la imagen
      corregida (decidido 2026-09-27: con lente fisheye las líneas de
      repisa se ven curvas). La corrección de perspectiva por ángulo
      oblicuo (llevar el contorno de la góndola a un rectángulo) va
      aquí, porque necesita ese contorno; `image_correction.py` no la
      hace.
- [x] **#5** (dueño: Francisco) Integrar inferencia YOLO26 en `src/models/` (se decidió
      YOLO26 sobre YOLOv8/YOLO11 por su cabeza sin NMS y mejor manejo de
      objetos chicos, clave en productos apilados). Validado en local:
      `ultralytics` 8.4.164 + `yolo26n.pt` corre sobre SKU-110K y se
      encadena con `crop_roi()`/`to_original()`; `tests/test_models.py`
      fija el contrato (versión >= 8.4.0, `nms=False` activa el modo
      end-to-end y respeta `max_det`). Hecho (2026-09-29): inferencia en
      `src/models/detector.py` (`ProductDetector.detect()` -> lista de
      `Detection` con bbox estándar, fija `nms=False`, `max_det=1000` e
      `imgsz=1280`, y rechaza modelos sin cabeza sin NMS). Dataset YOLO con
      `scripts/prepare_yolo_dataset.py` (`xyxy_to_yolo()` en
      `converters.py`). Las imágenes se enlazan desde `data/raw/`; los 712
      JPEG truncados de SKU-110K se copian, porque Ultralytics los
      reescribe al repararlos. Entrenamiento, reanudación y evaluación en
      `scripts/train_detector.py` (variantes `yolo26s` y `yolo26s-p2`,
      entrena y valida con `nms=False` y `max_det=1000`: por defecto
      Ultralytics mide la cabeza con NMS y corta en 300 cajas). Guía para
      el PC con GPU en `docs/training.md`. Todo el flujo verificado con
      una prueba corta en CPU (16 imágenes, 1 época). Para 8 GB bajo
      Windows (2026-10-01): límite de VRAM con asignador en CPU ante OOM
      (`src/models/vram.py`), EcoQoS desactivado (`src/models/power.py`) y
      `resume --batch`.
      Entrenado (2026-09-30 a 2026-10-07) en RTX 5060 8 GB, 50 épocas,
      `imgsz=1280`, SKU-110K (mejor época de ambas: 40):

      | Variante | Batch | Tiempo aprox. | P | R | mAP50 | mAP50-95 |
      | --- | --- | --- | --- | --- | --- | --- |
      | `yolo26s` (val) | 2 | ~7,5 h (~9 min/época) | 0.915 | 0.884 | 0.947 | **0.606** |
      | `yolo26s-p2` (val) | 1 | ~17 h (~20 min/época, 6 tramos) | 0.910 | 0.879 | 0.941 | 0.596 |
      | `yolo26s` (test, 2.935 imágenes) | 2 | - | 0.915 | 0.885 | 0.950 | **0.610** |

      Ganadora: `yolo26s` (mejor mAP50-95 y recall en val; la cabeza P2,
      pensada para objetos chicos, no mejora en SKU-110K y cuesta el doble).
      Inferencia en GPU: ~15 ms por imagen a 1280. Los pesos (`best.pt`) se
      comparten solo con el equipo (Drive/OneDrive), no en git: uso
      académico y no comercial por venir de SKU-110K.
- [x] **#15** (dueño: Francisco) Limitaciones de la segmentación (ítem
      #4), medidas contra las repisas anotadas de SHARD. Hecho: SHARD en
      el catálogo (`shard`: figshare, CC BY 4.0, `.7z` de 3.6 GB que se
      descomprime con `py7zr`, más `annotation.csv`; 22,743 fotos
      verificadas con `--check` y MD5 de figshare). Evaluador
      `src/evaluation/shelf_evaluation.py`: cada `ShelfLine` se reduce a
      su Y promedio (en una recta, la Y en el centro del tramo) como
      fracción del alto y se empareja 1 a 1 con las repisas anotadas con
      tolerancia configurable (3% del alto por defecto); precisión,
      recall y F1 por imagen y en total. CLI `scripts/evaluate_shard.py`
      (fotos barajadas con semilla 0: "dev" = primeras 1000, para
      ajustar; "holdout" = siguientes 1000, para confirmar) y
      `visualize_segmentation.py --dataset shard` (lámina con las
      repisas anotadas en verde). Resultados con tolerancia 3%
      (precisión / recall / F1):
      línea base dev 0.661 / 0.888 / 0.758, holdout 0.660 / 0.890 /
      0.758; final dev 0.793 / 0.851 / 0.821, holdout 0.796 / 0.851 /
      0.823. Cambios adoptados, medidos uno a uno en dev:
      (1) soporte de borde a lo largo de toda la recta (subfranjas de
      1/4 de franja; el 70% debe tener un salto de al menos 0.5 veces
      la referencia de su franja): F1 0.758 -> 0.796, elimina la mayoría
      de las diagonales falsas; (2) un borde a menos de la separación
      mínima entre repisas (7% del alto) del borde superior de la foto
      no se informa como repisa (sin espacio para productos encima;
      SHARD anota ahí el 0.1% de sus repisas y el método ponía 536
      líneas en 1000 fotos, ~1% correctas), pero sigue limitando la ROI:
      -> 0.821; (3) la ROI se extiende de a una franja hacia los lados
      mientras haya textura (antes era la unión de los tramos de las
      líneas y, con menos líneas, quedaba a media imagen): no cambia el
      F1 y mantiene las anotaciones dentro de la ROI en 0.99-1.00.
      Descartados porque bajan el F1: coherencia de la pendiente con las
      repisas vecinas (ajuste ángulo vs. altura; con umbral de 1-3°, F1
      0.695-0.790: las pendientes ajustadas con 6 puntos son ruidosas),
      patrón de franja de repisa (dos bordes cercanos de signo opuesto:
      no separa repisas de filas de productos, AUC 0.50; uniformidad y
      saturación de la franja: AUC 0.62-0.67, todo umbral baja el F1),
      más franjas, menor `min_edge` y menor separación mínima. Métricas
      aproximadas en los otros 5 datasets (100 fotos c/u): anotaciones
      dentro de la ROI y área de la ROI sin cambios; repisas con
      productos encima sube (SKU-110K 0.76 -> 0.80) y productos
      apoyados en una repisa baja (0.52 -> 0.48), coherente con más
      precisión y algo menos de recall. Una foto de Out Of Stock (de
      100) queda sin repisas (`found=False`, contingencia de análisis
      global). Lo que sigue: ítem #17.
- [x] **#6** (dueño: Francisco) Cálculo de disponibilidad y alerta de
      quiebre de stock en `src/postprocessing/availability.py`:
      `compute_availability(productos, niveles)` ->
      `GondolaAvailability` (espacio libre de la góndola, alerta y
      `ShelfAvailability` por repisa con sus huecos, área libre en px y
      `level_index`) y `free_volume_cm3()` (área libre x 25 cm, cuando
      haya escala cm/px). Recibe cajas y niveles como tuplas o arrays
      (no importa `src/preprocessing` ni `src/models`); sin repisas, la
      ROI es el único nivel. Criterio (decidido 2026-09-30, reemplaza
      "disponibilidad < 30%", que leído al pie de la letra alertaba con la
      góndola llena): alerta si el espacio **libre** es >= 30% del
      frente de la góndola. Métrica: cobertura horizontal por repisa;
      hueco = tramo sin producto de al menos 1 ancho de producto (mediana
      de la repisa). No mide la altura de los productos: pilas con pocas
      unidades o productos bajos siguen disponibles, y el eje vertical es
      el que más deforma una cámara de sala. Una caja cubre todo nivel
      con el que comparte >= 30% del alto menor, así una repisa falsa a
      media altura de una fila de productos (#17) no crea un nivel vacío.
      La góndola se acota a los productos (del primer al último nivel con
      productos, y del producto más a la izquierda al más a la derecha):
      la ROI de la segmentación incluye pasillo, techo y carteles. Medido
      con `scripts/evaluate_availability.py` (SKU-110K `val`, 300 fotos,
      anotaciones como detector y recall simulado 0.9): falsas alertas
      con la góndola llena 24.7% con la ROI -> 4.0% acotada; quiebre
      simulado en el interior de 30% del frente detectado 87%, de 40%
      99.7%. Umbral: 20% / 25% / 30% / 35% dan 20.7% / 8.7% / 4.0% / 1.0%
      de falsas alertas; se mantiene 30%. Costo del acotado: una repisa
      extrema vacía entera, o una franja vacía en todas las repisas en un
      extremo, no se cuentan (quiebre de 40% en cualquier parte: 88%).
      24 tests en `tests/test_availability.py`. Pendiente: medir con el
      detector entrenado (#5) y con fotos de cámaras de sala (#14).
- [x] **#10** (dueño: Francisco) Descargar datasets candidatos (ver
      `docs/datasets.md`): SKU-110K, grocery-shelves (UniDataPro),
      supermarket-shelves (Kaggle), Out Of Stock detection y Empty Shelf
      Detector (Roboflow) — los 5 ya están en `data/raw/`.
- [x] **#11** (dueño: Francisco) Escribir conversores de anotaciones a
      nuestro estándar `[x_min, y_min, x_max, y_max]`: lógica pura en
      `src/datasets/converters.py` (probada en
      `tests/test_dataset_converters.py`, 8/8 tests OK) + CLI
      `scripts/prepare_datasets.py` que recorre `data/raw/` y escribe
      `data/processed/annotations/<dataset>.csv` + `all_annotations.csv`
      (1,760,633 anotaciones combinadas de los 5 datasets). No
      versionado (`data/processed/*` en `.gitignore`).
- [x] **#12** (dueño: Francisco) Script de descarga reproducible:
      `scripts/download_datasets.py` (`--list`, `--check`, `--dataset`,
      `--force`, `--keep-archives`) con el catálogo en
      `src/datasets/sources.py` (URLs y versiones fijas, licencia, si se
      puede compartir y cantidad de archivos esperada por dataset).
      SKU-110K y Kaggle bajan como archivo comprimido (SKU-110K con
      tamaño verificado y descarga reanudable), UniDataPro archivo por
      archivo desde Hugging Face, y Roboflow por su API con
      `ROBOFLOW_API_KEY`. Extracción protegida contra rutas que escapan
      de la carpeta; el zip de Kaggle trae una carpeta raíz extra que
      se quita (`archive_root`). 17 tests en
      `tests/test_dataset_sources.py`. Verificado: `--check` valida los
      5 datasets locales; descarga real de UniDataPro y Kaggle idéntica
      a la copia local, y reanudación real de una descarga cortada. Sin
      probar: la descarga de Roboflow (nadie tiene API key aún) y la
      de SKU-110K completa (solo URL y reanudación).
- [x] **#13** (dueño: Mariana) CI en GitHub Actions: correr
      `pytest tests/` y `docker build` en cada PR, y proteger `main`
      (merge solo por PR con una revisión y CI en verde). Hecho:
      `.github/workflows/ci.yml` con los jobs `tests` (Python 3.10,
      PyTorch CPU) y `docker` (build sin publicar + pytest dentro de la
      imagen), en `ubuntu-24.04` fijo (`ubuntu-latest` pasa a Ubuntu 26
      el 2026-10-19 y puede no traer Python 3.10). Protección de `main`
      aplicada: PR obligatorio, 1 aprobación, checks `tests` y `docker`,
      también para admins, sin force push ni borrado.
- [x] **#16** (dueño: Mariana) Corregir datos desactualizados de
      `docs/datasets.md` (licencias, tamaño de grocery-shelves y estado
      de descarga). Licencias: supermarket-shelves es CC0 1.0 y los dos
      de Roboflow CC BY 4.0, igual que `src/datasets/sources.py`;
      grocery-shelves ocupa ~37 MB en disco (no 71 MB); el estado de
      los 5 indica su clave en `scripts/download_datasets.py`.
- [x] **#18** (dueño: Francisco) Notas de instalación en un entorno
      nuevo (Windows): README explica cómo detectar una copia vieja de
      `graphify` que tapa la 0.9.70 en el `PATH`, y que SKU-110K y SHARD
      se reanudan volviendo a correr el script si la descarga se corta;
      `docs/datasets.md` explica la descarga manual de los 2 datasets
      de Roboflow (sin API key) y dónde descomprimirlos.
- [x] **#19** (dueño: Francisco) Plan de pruebas en `docs/test-plan.md`:
      para cada etapa ya hecha, qué requisito cumple, cómo se prueba,
      criterio de aceptación y resultado actual; trazabilidad con
      RF01-RF05 y lo que aún no se puede probar. Primera ejecución
      completa tras mergear #6 (2026-09-30, `main` 9cd8286): 131 tests
      OK; SEG-02 F1 0.823, SEG-03 0.99-1.00, AV-02 4.0% y AV-03 99.7%,
      todo dentro de criterio (detalle en el registro del plan).
      Volver a ejecutarlo con el detector entrenado (#5) y con el
      pipeline completo (#8).
- [x] **#22** (dueño: Francisco) Repisas inclinadas (fotos en ángulo
      o cámara de sala). Problema: con perspectiva, `segment_gondola()`
      pierde repisas (acepta 8° de inclinación como máximo y en vista
      oblicua cada repisa da varios bordes: superficie, borde frontal y
      sombra) y sus niveles son rectángulos horizontales que se meten en
      los niveles vecinos: los productos de una repisa tapan los huecos
      de otra y aparecen huecos falsos. Hecho: `src/postprocessing/
      shelf_levels.py` con `shelf_levels(productos, líneas de la
      segmentación, ROI)` -> niveles como franjas inclinadas
      (cuadriláteros de lados verticales), y `compute_availability()`
      acepta esas franjas además de los bbox (cobertura medida a lo largo
      de la repisa). Repisas = (1) filas de productos: rectas por las
      bases de al menos 3 productos (búsqueda tipo Hough en la pendiente,
      hasta 35°), descartando las que cruzan productos por la mitad, las
      capas de una pila (la mayoría de sus productos apoyados directo
      sobre otro, sin borde de repisa) y las que no calzan con un mismo
      punto de fuga (pendiente lineal en la altura; tolerancia 3°); más
      (2) las líneas de la segmentación que no cruzan productos (ataca la
      primera limitación de #17) ni quedan a menos del 40% de la
      distancia típica entre filas (la tira de precios bajo los
      productos), que aportan las repisas vacías. Cada nivel se mide solo
      donde su línea central queda dentro de la ROI (la repisa puede
      salir de la foto) y se descartan los niveles vacíos de menos de la
      mitad del alto típico (bordes de repisa). Vistas en ángulo
      sintéticas: `src/datasets/synthetic.py` (`oblique_view()`: giro de
      cámara como homografía K R K^-1, anotaciones transformadas,
      recortada sin bordes negros); solo con fotos que se pueden
      modificar (Kaggle CC0): la licencia de SKU-110K prohíbe obras
      derivadas. `scripts/evaluate_availability.py` ahora acepta
      `--dataset kaggle`, `--yaw`/`--pitch` y compara la variante
      `hibrido` con `segmentacion` (anotaciones como detector, ver #6).
      Resultados, alerta con libre >= 30% (híbrido / segmentación):
      SKU-110K `val` de frente (300 fotos usadas para ajustar / 288 de
      control), recall 0.9: falsas alertas con la góndola llena 6% / 4%
      y 6% / 3%; quiebre de 30% en el interior detectado 93% / 87% y
      94% / 88%. Kaggle (45 fotos), recall 0.9: de frente, falsas
      alertas 4% / 2% y quiebre de 30% 71% / 53%; girada 20° y 15° hacia
      abajo, 2% / 2% y 69% / 67%; girada 35° y 15° hacia abajo, 2% / 7%
      y 38% / 33% (quiebre de 40%: 91% / 93%). En resumen: de frente
      detecta más quiebres con algo más de falsas alertas (sus niveles
      no esconden huecos); con ángulo, la alerta global queda pareja,
      pero los niveles siguen las repisas, así que el detalle por repisa
      (Nivel 1) deja de mezclarlas. Foto real en ángulo (Kaggle 039, con
      `yolo26s` entrenado): 3 franjas que siguen las repisas, 5% libre y
      sin alerta (con la segmentación sola: 5 niveles cruzados, huecos
      falsos de 77% y 36%). Tests: 28 nuevos (18 en
      `tests/test_shelf_levels.py`, 6 en `tests/test_synthetic_views.py`
      y 4 nuevos en `tests/test_availability.py`). Limitaciones: el
      espacio libre se mide en píxeles de la imagen, y con perspectiva
      el tramo lejano de la repisa pesa menos que el cercano (corregirlo
      pide enderezar la góndola, la opción 3 que quedó pendiente); una
      última repisa con menos de 3 productos y sin borde visible no se
      mide; parámetros ajustados con las mismas fotos de SKU-110K y
      Kaggle (las 288 de control confirman SKU-110K de frente, pero no
      hay control con ángulo). Pendiente: usar `shelf_levels()` en
      `scripts/run_pipeline.py` (#8) y medir con el detector entrenado y
      fotos reales en ángulo.
- [x] **#21** (dueño: Francisco) Ajustar la documentación a que Walmart
      Chile no puede compartir imágenes reales de sus cámaras de
      seguridad, por privacidad (informado 2026-10-01). README
      ("Estrategia de Datos y Evaluación"), `docs/datasets.md` y los
      ítems #3, #4 y #14: la validación en condiciones de cámara de sala
      se hace con imágenes sintéticas tipo CCTV generadas desde datasets
      públicos (#14, paso 3), y la prueba ciega con el Dataset Oculto
      solo es posible si Walmart corre el sistema en sus instalaciones
      y entrega las métricas. Por confirmar con Walmart: si aceptan esa
      modalidad, y qué datos sin imágenes pueden entregar (modelo de
      cámara y lente, campo de visión, altura y ángulo de montaje,
      resolución y compresión de los fotogramas).
- [x] **#20** (dueño: Francisco) Dejar el repositorio listo para clonar
      e inicializar en un PC nuevo (Nicko, 2026-10-01). README: versión de
      Python, graphify con `uv tool` fuera del venv (instalado en el venv,
      los hooks de Claude Code no lo encuentran), `.env.example` para
      `ROBOFLOW_API_KEY`, activar el venv en PowerShell, `Integrante:
      <nombre>` en `CLAUDE.local.md`, PyTorch con CUDA solo para entrenar,
      y que `run_pipeline.py` aún no corre (#8). `CLAUDE.md`: cada sesión
      se orienta por `PROGRESS.md` (ítem en curso de la persona o el
      siguiente sin dueño; nada fuera del backlog). `docs/training.md` ya
      no manda a la rama del PR #15 (mergeada). Verificado con un clon
      limpio, venv nuevo en Python 3.14 y `pip install -r
      requirements.txt` (torch 2.14.1 CPU, ultralytics 8.4.171, pandas
      3.0.6): imports de todas las librerías y de `src/`, `--help` de los
      7 scripts, `graphify update .` y `pytest tests/` 137 OK. En un PR
      aparte, `tests/test_models.py` deja de fallar en PCs con GPU NVIDIA
      (`.cpu().numpy()`).
- [x] **#23** (dueño: Francisco) Fechas de entregas y plazos en
      `README.md` y `PROGRESS.md`, en formato YYYY-MM-DD en la línea de
      la tarea: Evaluación 2 (Avance) de la Fase 2 y cierre de la Etapa 1
      la semana del 2026-10-28, Fase 3 por definir, y decidir la versión
      de Python de la imagen a más tardar 2026-10-16.
- [x] **#25** (dueño: Francisco) Registro de requisitos y plazos del
      curso en `docs/curso.md` (próximos hitos, requisitos vigentes,
      anuncios pendientes, preguntas abiertas y registro por semana),
      con la skill `/mensaje-profesor` que normaliza cada mensaje del
      profesor. Flujo en `CLAUDE.md` ("Mensajes del profesor"). Primer
      mensaje registrado: semana 8 (Evaluación 2 y documentos de la Fase
      2). Los enlaces no se versionan (repositorio público): se anota la
      fecha del mensaje que los trae.
- [x] **#8** (dueño: Francisco) `scripts/run_pipeline.py`: pipeline
      completo sobre fotos o carpetas. `src/pipeline.py` (`run_image()`)
      encadena `correct_image()` -> `segment_gondola()` -> `crop_roi()` ->
      detector -> `shelf_levels()` -> `compute_availability()` y lleva el
      resultado a la foto original (polígonos densificados: con lente,
      repisas y huecos se ven curvos). `src/reporting/annotate.py`
      dibuja la vista limpia (huecos en rojo, % libre por repisa, cartel
      de alerta). Por foto: `<nombre>.jpg` y `<nombre>.json`, más una
      tabla de segundos por etapa. Incluye la evaluación por lotes de
      CU07 (RF06): `--annotations` (CSV estándar) compara por IoU
      (`src/evaluation/detection_metrics.py`) y la alerta con la de la
      anotación (`measure_boxes()`), y escribe `metrics.csv`. Tests: 28
      nuevos (góndola sintética y detector falso por color en
      `tests/pipeline_fixtures.py`); INT-02 e INT-03 pasan. RF01 en CPU:
      mediana 0.70 s por foto (6 fotos de Kaggle). Diseño en
      `docs/superpowers/specs/2026-10-07-run-pipeline-design.md`.
- [x] **#30** (dueño: Francisco) Documentación alineada con las
      reuniones con Walmart (2026-09-03, 2026-09-16 y 2026-09-30). Las
      minutas no se versionan (son confidenciales y el repositorio es
      público): el README resume los acuerdos sin transcribirlos.
      README: supuestos de fachada visible, sin apilamiento, una sola
      clase y qué se mide (sin bodega superior ni islas); profundidad de
      25 cm a la espera de las medidas estándar; tabla "Acuerdos con el
      Cliente" con fecha y estado (el sentido del umbral y el alcance
      quedan por confirmar, #24); RF01 acepta lotes de fotos; RF04 alerta
      por góndola; RF05 con contenido mínimo; RF06 nuevo (evaluación por
      lotes); evaluación de Walmart por IoU y fotos propias (#32).
      Casos de uso (`Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Plantilla de C.U 0X.docx`): CU01 con
      el pipeline real (YOLO26, segmentación, sin bodega ni islas,
      excepciones de góndola no encontrada y cámara defectuosa) y sin
      exigir 1 cámara = 1 góndola; CU02 y CU03 con el umbral expresado
      como espacio libre configurable, canal de alerta definido,
      confirmación de la reposición con la captura siguiente y
      postcondición propia; CU03 sin "tiempo real"; CU04 sin
      "categoría" (el detector tiene una sola clase), con el actor del
      diagrama y una excepción; CU05 con calibración de lente y
      profundidad fija; CU06 sin enviar contraseñas por correo; CU07
      nuevo: evaluar el sistema con un lote de imágenes (cubre el
      Dataset Oculto). Los textos se editaron sin cambiar el formato y
      los 8 archivos se verificaron abriéndolos en Word. Diagramas
      regenerados (CU00 sin cambios): el general, con CU07, CU02
      `<<extend>>` de CU01 y CU07 `<<include>>` de CU01, y los de
      secuencia de CU01 a CU07, alineados con las plantillas (CU05 ya no
      dibuja ROI). Sus fuentes quedan en `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Diagramas fuente
      (Mermaid)/` (`.drawio` del general y `.mmd` de cada C.U, con
      `LEEME.md`); `.gitignore` deja versionar los PNG de `Fase 2/`.
      `docs/curso.md` lista los 8 C.U. Ítems
      nuevos: #31 (bodega superior), #32 (fotos propias y set anotado)
      y #33 (verificar el detector fuera de SKU-110K). Se numeraron
      primero #26-#29 y se renumeraron (#30-#33) porque el PR de la semana
      8 usó esos números al mismo tiempo.
- [x] **#40** (dueño: Francisco) Quiebre de stock por góndola completa
      (cambio de alcance del profesor, 2026-10-19). La alerta y el %
      libre que se informan son solo los de la góndola completa; la
      medición no cambia (`shelf_levels()` y la cobertura a lo largo de
      cada repisa). Código: `ShelfAvailability` sin `critical` (su %
      libre queda como dato interno de medición) y sin
      `GondolaAvailability.critical_shelves`; `ShelfResult` y su JSON
      solo con geometría (`level_index`, `polygon`, `gaps`,
      `product_count`); la vista mantiene los huecos en rojo, el
      contorno de cada repisa y el cartel de la góndola, sin la etiqueta
      "Repisa N - x% libre". Tests primero (TDD): una repisa sobre el
      umbral no alerta si la góndola no lo alcanza, el JSON por repisa
      no trae % ni alerta y la vista no tiene etiquetas por repisa;
      `pytest` 195 passed. Pipeline real en CPU (`yolo26s`) sobre 3
      fotos de Kaggle (003, 017, 031): 003 da una falsa alerta (41%
      libre; refrigerador con la fila de abajo llena marcada como
      hueco), hallazgo para #34/#33. Casos de uso CU01 a CU04 (solo el
      texto de los `<w:t>`, verificados en Word) y diagramas de CU01,
      CU02, CU03, CU04 y CU07 (fuentes `.mmd` y PNG regenerados con
      mermaid-cli, tema oscuro; configuración en
      `mermaid-config.json`). README ("Ejecución local") y
      `docs/test-plan.md` (AV-01, RF04 y registro). Sigue pendiente,
      en otros ítems: ítem #35 (justificar que las repisas son método de
      medición, no salida) y las preguntas abiertas de `docs/curso.md`
      (si una foto con varias góndolas o módulos da una o varias
      alertas; si sigue el umbral de 30%).
- [x] **#41** (dueño: Francisco) Plugin `ponytail` para el trabajo con
      código (pedido de Francisco, 2026-10-19): skill `/ponytail` de
      github.com/DietrichGebert/ponytail (MIT), compartida en
      `.claude/settings.json` y fija en v5.3.2. Revisados sus *hooks*
      antes de instalar: corren Node en local (reglas y mapa del repo al
      iniciar la sesión); el registro de costos (`ledger`) queda
      desactivado y el *webhook* vacío. Regla de uso en `CLAUDE.md`
      ("Reglas de código" y regla 9) y paso de instalación en el README.

- [x] **#26** (dueño: Mariana) Plan de mejoras de la Fase 1, en
      `docs/plan-de-mejoras.md` (2026-10-20; el plazo era 2026-10-09).
      La Fase 1 tuvo nota 7,0 sin observaciones escritas, así que el
      plan contrasta lo comprometido en la guía 1.5 y los anexos con el
      proyecto actual y con la pauta de avance de la Fase 2. Define 10
      mejoras (M1 a M10) con acciones, responsables, fechas, evidencia
      y estado: objetivos medibles, metodología ajustada, riesgos
      reales, evidencias, monitoreo del plan, diseño alineado con la app
      Django, competencias, inglés, aporte visible de cada integrante y
      validación fuera de SKU-110K. Varias ya están en curso; los
      responsables de las que no tienen ítem con dueño son propuestos,
      a confirmar por el equipo. El seguimiento se hace en la columna
      "Estado" del documento.

## Notas

- Cambio de alcance (2026-09-27): la ROI de la góndola la segmenta el
  sistema automáticamente (antes el Administrador la definía a mano) y la
  profundidad de góndola es constante, de 20-30 cm. Ya están actualizados
  README, CLAUDE.md, `docs/datasets.md` y `roi_filter.py`. Siguen
  desactualizados estos anexos de diseño, que no se modificaron:
  `Fase 2/Evidencias Proyecto/Evidencias de documentación/Diseño/Mockups/Mockup Admin-1.jpg` (pantalla "Editor de Región
  de Interés (ROI)" con el botón "Guardar Máscara ROI"),
  y `Mockup Admin-4.jpg` (log "Actualizó máscara ROI"). Actualizarlos
  quedó postergado para más adelante (decidido 2026-09-27). Las
  plantillas de C.U ya están al día (#30).
- Riesgos de Docker resueltos y verificados con `docker build` real
  (2026-09-27, Docker Desktop 4.92): imagen de 2.49 GB, 27/27 tests OK
  dentro del contenedor. El build real destapó un cuarto problema: el pip
  23.0.1 de la imagen base rechazaba wheels del índice de PyTorch, así que
  el Dockerfile ahora actualiza pip antes de instalar. Detalle de los
  otros tres:
  - OpenCV: se usa solo `opencv-python>=4.8,<5` (ultralytics lo exige; el
    `-headless` duplicaba `cv2`). Tope `<5` porque pip ya resolvía
    OpenCV 5.0 sin validar.
  - Base fijada a `python:3.10-slim-trixie` (Debian 13): `libgl1-mesa-glx`
    y `libglib2.0-0` no existen ahí. Paquetes de sistema derivados de las
    dependencias ELF reales del wheel de OpenCV 4.14 (`readelf` en WSL) y
    verificados en el archivo de Debian trixie.
  - PyTorch CPU desde `download.pytorch.org/whl/cpu`: desde PyPI en Linux
    arrastraba CUDA 13 + cuDNN (varios GB). Resolución final verificada
    con `uv pip compile` para Linux/py3.10: `torch 2.14.0+cpu`,
    `ultralytics 8.4.164`, `opencv-python 4.14.0.94`, sin paquetes CUDA.
- Python de la imagen y del CI: 3.13 (decidido 2026-10-18, #28). 3.10
  termina su soporte en octubre de 2026 y Django 6.1 exige 3.12 o
  superior; la suite ya corría en 3.14 en local.
- La carpeta `Fase 1/` (entregables de la Fase 1 académica) no se toca.
- README.md se actualizará incrementalmente a medida que se implementen
  los módulos.
- Los 2 datasets de Roboflow se descargaron manualmente (export ZIP en
  formato COCO). `scripts/download_datasets.py` los descarga si cada
  integrante configura su API key personal de Roboflow en
  `ROBOFLOW_API_KEY` o `.env`; sin key, se pueden copiar desde otro
  integrante (CC BY 4.0) y validar con `--check`.
