# Tutorial de MultiPDF

MultiPDF es una app para trabajar con archivos PDF desde el navegador. Tiene 14 herramientas: unir, dividir, extraer, eliminar, rotar, organizar, convertir y editar PDF.

Todo el procesamiento ocurre en tu equipo. Los archivos no se suben a ningún servidor ni salen de tu navegador.

---

## 1. Cómo iniciar la app

### Opción recomendada: `iniciar.bat`

1. Abre la carpeta `MultiPDF`.
2. Haz doble clic en `iniciar.bat`.
3. Se abre una ventana negra y, a los pocos segundos, el navegador muestra `http://127.0.0.1:8137/`.
4. Deja la ventana negra abierta mientras usas la app. Para cerrar la app, cierra esa ventana o pulsa `Ctrl+C`.

Requisitos: tener Node.js instalado. Si no lo tienes, el `.bat` muestra un aviso con el enlace de descarga.

### Opción alternativa: abrir `index.html`

Puedes hacer doble clic en `index.html`. La app se abre sin servidor, pero algunas funciones (como el visor o las vistas previas) pueden fallar según el navegador. Si eso pasa, usa `iniciar.bat`.

### Si el puerto ya está ocupado

Si la ventana dice que el puerto 8137 está en uso, probablemente MultiPDF ya está abierto. Entra en `http://127.0.0.1:8137/`.

---

## 2. Privacidad

- La app es estática: HTML, CSS y JavaScript.
- Las librerías (pdf-lib, PDF.js y JSZip) están dentro de la carpeta `libs/`, así que funciona sin internet.
- Los archivos se leen y procesan en la memoria del navegador.
- Los resultados se descargan directamente a tu carpeta de descargas.

---

## 3. La interfaz

- **Barra lateral izquierda**: menú con Inicio y las herramientas agrupadas en Organizar, Convertir, Editar y Ver.
- **Inicio**: panel con tarjetas de acceso rápido a cada herramienta.
- **Pantalla pequeña**: el menú se abre con el botón ☰ de arriba.
- **Zona de carga**: en cada herramienta puedes **arrastrar** un archivo o **hacer clic** para elegirlo.
- **Resultado**: cuando termina el proceso aparece un botón con el nombre del archivo de salida. Haz clic en él para descargarlo.
- **Botón "Limpiar"**: está en todas las herramientas. Borra el archivo cargado, las vistas previas y el resultado, sin recargar la app. Así puedes empezar otro trabajo al instante.
- **Avisos**: los errores aparecen como un mensaje pequeño en una esquina.

---

## 4. Rangos de páginas

Algunas herramientas usan un campo de rangos. La sintaxis es:

| Escribes | Significa |
|----------|-----------|
| `3` | Solo la página 3 |
| `1-3` | De la página 1 a la 3 |
| `1-3,5` | Páginas 1, 2, 3 y 5 |
| `8-` | De la página 8 hasta la última |
| `-3` | De la primera página hasta la 3 |

Los rangos se ordenan y no se repiten. Si escribes un rango inválido, la app muestra un aviso.

---

## 5. Herramientas

### Organizar

#### Unir PDFs
1. Añade dos o más PDF (arrastrando o haciendo clic).
2. Ordena la lista con ↑ y ↓. Quita archivos con ✕.
3. Pulsa **Unir PDFs**.
4. Se descarga `unido.pdf`.

#### Dividir PDF
1. Añade un PDF.
2. Elige el modo:
   - **Una página por archivo**: un PDF por cada página (`nombre_pag1.pdf`, `nombre_pag2.pdf`, …).
   - **Cada N páginas**: partes de N páginas (`nombre_parte1.pdf`, …).
   - **Rangos personalizados**: un solo PDF con las páginas del rango (`nombre_extraido.pdf`).
3. Pulsa **Dividir**.
4. Si se genera un solo archivo, se descarga directo. Si son varios, se descargan juntos en `nombre_dividido.zip`.

#### Extraer páginas
1. Añade un PDF. Verás la cuadrícula de páginas.
2. Haz clic en las páginas que quieres conservar (o usa **Seleccionar todo**).
3. Pulsa **Procesar**.
4. Se descarga `nombre_extraido.pdf`.

#### Eliminar páginas
1. Añade un PDF.
2. Haz clic en las páginas que quieres quitar.
3. Pulsa **Procesar**.
4. Se descarga `nombre_sin_paginas.pdf`. No se pueden eliminar todas las páginas.

#### Rotar páginas
1. Añade un PDF.
2. Elige el ángulo: 90°, 180° o 270°.
3. Elige a qué páginas: **seleccionadas** (haz clic en la cuadrícula) o **todas**.
4. Pulsa **Rotar**.
5. Se descarga `nombre_rotado.pdf`.

#### Organizar páginas
1. Añade un PDF. Verás las miniaturas.
2. Arrastra las miniaturas para cambiar el orden.
3. En cada miniatura tienes botones:
   - ↺ y ↻: girar a la izquierda o a la derecha.
   - ⧉: duplicar la página.
   - ✕: quitar la página.
4. Pulsa **Guardar orden**.
5. Se descarga `nombre_organizado.pdf`.

### Convertir

#### Imágenes a PDF
1. Añade una o más imágenes (JPG, PNG, WebP, GIF, BMP).
2. Ordena la lista con ↑ y ↓, o quita con ✕.
3. Ajusta:
   - **Tamaño de página**: A4, Letter o Tamaño de imagen.
   - **Orientación**: automática, vertical u horizontal.
   - **Margen (px)**.
4. Pulsa **Crear PDF**.
5. Se descarga `imagenes.pdf`.

#### PDF a imágenes
1. Añade un PDF.
2. Elige:
   - **Formato**: PNG o JPG.
   - **Resolución**: 1x, 1.5x, 2x (recomendado) o 2.5x.
   - **Páginas**: vacío para todas, o un rango como `1-3,5`.
3. Pulsa **Exportar**.
4. Una página se descarga como imagen. Varias páginas se descargan en `nombre_imagenes.zip` (`nombre_pag1.png`, …).

#### PDF a texto
1. Añade un PDF.
2. Elige el formato: TXT o Markdown.
3. Pulsa **Extraer texto**.
4. Verás una vista previa del texto (los primeros 4000 caracteres).
5. Se descarga `nombre.txt` o `nombre.md`.

Nota: solo se extrae texto real del PDF. Un PDF escaneado como imagen no tiene texto; para eso haría falta OCR, que esta app no incluye.

### Editar

#### Marca de agua
1. Añade un PDF.
2. Ajusta el texto (por defecto `CONFIDENCIAL`), el color, la opacidad, el ángulo y el tamaño.
3. Opcional: escribe las páginas donde aplicarla. Vacío = todas.
4. Pulsa **Aplicar**.
5. Se descarga `nombre_marca.pdf`. El texto sale en diagonal sobre el centro de cada página. Si es muy largo, se reduce para caber.

#### Números de página
1. Añade un PDF.
2. Elige el formato (`1`, `Pagina 1`, `Pagina 1 de N`, `1 de N`, `1/N`).
3. Elige la posición (las 6 esquinas o centros de arriba y abajo), el número inicial, el tamaño y el margen.
4. Pulsa **Numerar**.
5. Se descarga `nombre_numerado.pdf`.

#### Metadatos
1. Añade un PDF. Verás su título, autor, asunto, palabras clave, creador, productor, número de páginas y fechas.
2. Edita los campos que quieras.
3. Pulsa **Guardar cambios** para descargar `nombre_meta.pdf`.
4. O pulsa **Quitar metadatos** para borrarlos y descargar `nombre_sinmeta.pdf`.
5. Las palabras clave se separan con comas.

#### Comprimir PDF
1. Añade un PDF.
2. Elige la calidad JPG (baja, media, alta) y la resolución (1x, 1.5x, 2x).
3. Pulsa **Comprimir**.
4. Se descarga `nombre_comprimido.pdf`.

Importante: para comprimir, la app convierte cada página en una imagen JPG. El archivo pesa menos, pero el texto deja de ser seleccionable. Si necesitas texto seleccionable, usa otra herramienta.

### Ver

#### Visor PDF
1. Añade un PDF. Se oculta la zona de carga y aparece la barra de herramientas.
2. Controles:
   - ◀ y ▶, o las flechas ← y → del teclado (también PageUp y PageDown): cambiar de página.
   - Campo numérico + **Ir**: saltar a una página.
   - **Ajustar ancho**: adapta la página al ancho disponible.
   - **+** y **-**: acercar y alejar. El porcentaje se muestra al lado.
   - **Limpiar**: vuelve al estado inicial para abrir otro PDF.

---

## 6. Consejos y solución de problemas

- **PDF con contraseña**: no se puede procesar. La app muestra "El PDF está protegido con contrasena". Quita la contraseña con el programa que lo creó y vuelve a intentarlo.
- **Un archivo aparece con "Sin vista previa"**: la miniatura no se pudo dibujar, pero el archivo se puede procesar igual.
- **Archivos grandes**: todo se procesa en tu equipo. Un PDF de muchas páginas o en 2.5x puede tardar y usar bastante memoria. Ten paciencia y evita otras pestañas pesadas.
- **"No es PDF" o "No es imagen"**: la herramienta rechaza archivos de otro tipo. Revisa la extensión.
- **Usa un navegador actualizado**: Chrome, Edge o Firefox recientes funcionan mejor.
- **¿Quieres empezar de nuevo?**: pulsa **Limpiar** en la herramienta, o cambia a otra herramienta y vuelve; la herramienta arranca vacía.

---

## 7. Estructura de la carpeta

```
MultiPDF/
├─ iniciar.bat      Arranca el servidor local y abre el navegador
├─ server.js        Servidor local en 127.0.0.1:8137
├─ index.html       Página principal
├─ styles.css       Estilos
├─ app.js           Lógica de la app y de las 14 herramientas
├─ libs/            Librerías locales (pdf-lib, PDF.js, JSZip)
└─ TUTORIAL.md      Este archivo
```

Para usar la app no necesitas tocar estos archivos. Solo abre `iniciar.bat`.
