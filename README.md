# Optimizacion de Dieta en Aves Neotropicales

Proyecto web interactivo desarrollado para la materia de **Metodos Numericos**. La aplicacion modela la optimizacion de una dieta para aves neotropicales mediante la resolucion de sistemas de ecuaciones lineales de la forma:

```text
Ax = b
```

El sistema representa el balance diario de macronutrientes, donde las variables corresponden a cantidades de alimento:

- `x1`: fuente A, proteinas.
- `x2`: fuente B, lipidos.
- `x3`: fuente C, carbohidratos.

## Descripcion

La pagina permite analizar diferentes escenarios nutricionales y ambientales para comparar el comportamiento de varios metodos numericos. Cada escenario contiene una matriz de coeficientes, un vector de requerimientos y herramientas visuales para evaluar convergencia, error y condicionamiento del sistema.

El objetivo principal es mostrar como la estabilidad numerica y la condicion de la matriz influyen en la calidad de las soluciones obtenidas por metodos directos e iterativos.

## Metodos implementados

- Factorizacion LU.
- Metodo de Jacobi.
- Metodo de Gauss-Seidel.
- Metodo SOR, con factor de relajacion `omega`.
- Gradiente Conjugado Precondicionado, PCG.

## Escenarios de analisis

- **Caso Ideal**: sistema bien condicionado, con convergencia estable.
- **Caso Bajo Estres**: variacion de requerimientos bajo condiciones ambientales exigentes.
- **Caso Mal Condicionado**: sistema sensible a pequenas perturbaciones, util para observar divergencia o inestabilidad en metodos iterativos.

## Funcionalidades

- Edicion interactiva de matrices `A` y vectores `b`.
- Resolucion automatica del sistema para cada escenario.
- Comparacion entre metodos directos e iterativos.
- Calculo de numero de condicion.
- Analisis del radio espectral.
- Visualizacion 3D de planos y punto solucion.
- Grafica de convergencia por residual.
- Analisis de sensibilidad del factor `omega` en SOR.
- Animacion paso a paso de las iteraciones.
- Exportacion de resultados en formato CSV.
- Modo claro y oscuro.
- Diseno responsivo para escritorio y dispositivos moviles.

## Tecnologias utilizadas

- HTML5.
- CSS3.
- JavaScript.
- Tailwind CSS mediante CDN.
- Plotly.js para graficas interactivas.
- Google Fonts.

## Como ejecutar el proyecto

No requiere instalacion de dependencias ni servidor local. Solo se necesita abrir el archivo:

```text
index.html
```

Tambien puede publicarse directamente con **GitHub Pages**, ya que todo el proyecto esta contenido en archivos estaticos.

## Estructura del proyecto

```text
DESAFIO1/
+-- index.html
+-- README.md
`-- desafio.pdf
```

## Uso recomendado

1. Abrir `index.html` en el navegador.
2. Seleccionar uno de los escenarios disponibles.
3. Ajustar, si se desea, los valores de la matriz y del vector independiente.
4. Ejecutar los metodos numericos.
5. Revisar los resultados, graficas de convergencia y comparativa global.
6. Exportar los resultados en CSV si se necesita documentar el analisis.

## Autor

Proyecto academico de Metodos Numericos.

## Fecha

Abril de 2026.
