PROMPT 1:

Actúa como desarrollador frontend especializado en HTML y CSS.

Estoy realizando una prueba técnica de HTML y CSS. Uno de los criterios me pide declarar variables CSS base dentro de :root. Este es el criterio completo de la prueba:

Sistema de diseño (tokens obligatorios).
Token Valor Color Uso
--color-bg #0D121C Fondo general
--color-surface #1C2333 Tarjetas de testimonios
--color-footer #1E293B Pie de página
--color-accent #D6F98A Botones, íconos, etiquetas, título destacado
--color-text #FFFFFF Títulos y texto principal
--color-muted #8A93A6 Párrafos secundarios
--color-on-accent #0D121C Texto sobre fondo lima
--color-error #FF6B6B Campo de correo inválido
Tipografía Inter Google Fonts, pesos 400 · 500 · 600 · 700, en todo el
sitio
Radio "píldora" 999px Botones, inputs, etiquetas
Radio tarjeta 24px Tarjetas e imagen de "Nosotros

Escribe un bloque :root que incluya todas las variables exigidas por ese criterio. Respeta los nombres y valores que indique el enunciado. Si el enunciado deja alguno a elección, propón un valor coherente con el diseño e indica cuál elegiste.

Usa CSS puro y limita la solución a las variables base solicitadas. Declara cada variable en su propia línea.

Ejemplo de sintaxis: --color-primario: #1e7a4f; Usa este ejemplo como referencia de escritura. El nombre y el valor deben salir del criterio de la prueba o de una decisión justificada cuando el enunciado los deje a elección.

Entrega primero el bloque :root en un bloque de código CSS listo para copiar. Después, muestra un solo ejemplo de cómo usar una de las variables con var() y menciona brevemente cualquier nombre o valor que hayas elegido.

// La respuesta fue el bloque exacto del root con sus correspondientes variables declaradas y el ejemplo de uso solicitado. Conservé el bloque completo ya que no tiene errores y agiliza el proceso de redacción del css base.

PROMPT 2: Resplandor radial para el fondo

OBJETIVO:
Acercar el fondo de la landing page a la referencia visual con un resplandor verde oscuro y sutil, conservando el fondo azul marino.

PROMPT EXACTO (SIMULADO):
Actúa como desarrollador frontend especializado en HTML y CSS.

Contexto: Estoy rediseñando una landing page con CSS vanilla. El fondo base del sitio es #0D121C y quiero que se acerque a una referencia oscura que tiene un resplandor verde tenue detrás del contenido.

Tarea: Añade un resplandor radial verde oscuro al fondo general de la página usando CSS, sin modificar la estructura HTML ni la distribución de los elementos.

Restricciones: Conserva el color de fondo base, usa únicamente CSS propio, no agregues JavaScript, frameworks, imágenes ni dependencias. El efecto debe ser sutil.

Formato de salida: Entrega primero el bloque CSS listo para copiar y pegar y luego explica brevemente qué hace el gradiente y qué color elegiste.

TÉCNICA APLICADA:
- Rol: desarrollador frontend especializado en HTML y CSS.
- Contexto: landing page oscura con fondo azul marino y una referencia visual con resplandor verde.
- Tarea: aplicar un gradiente radial al fondo global sin cambiar el layout.
- Restricciones: CSS vanilla; sin JavaScript, frameworks, imágenes ni dependencias; mantener el fondo base.
- Formato de salida: CSS copiable seguido de una explicación breve.
- Ejemplo de salida:

```css
body {
  background-color: var(--color-bg);
  background-image: radial-gradient(ellipse at 8% 45%, #1B2A25, transparent 45%);
}
```

RESUMEN DE LO QUE RESPONDIÓ LA IA:
Se añadió una capa radial-gradient al fondo del body. El gradiente crea una transición ovalada desde el tono verde oscuro #1B2A25 hasta transparente, dejando visible el color base --color-bg. No se modificaron el HTML ni la distribución del contenido.