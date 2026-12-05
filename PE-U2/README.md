# GA-PE-02 - SUM — Práctica experimental Unidad II

## Datos informativos

| Campo | Información |
|---|---|
| Universidad | Universidad Técnica Estatal de Quevedo |
| Facultad | Ciencias de la Computación |
| Carrera | Software |
| Asignatura | Ingeniería de Requerimientos (ISR-401) |
| Nivel | Cuarto nivel |
| Paralelo | A |
| Docente | Gleiston Cicerón Guerrero Ulloa, PhD |
| Grupo | CEV |
| Período | 2026-2027 SPA |
| Responsable | Contreras Chávez Kevin Germán |
| Fecha límite según SGA | 5 de diciembre de 2026, 00:00 |

## Estado del equipo

| Integrante | Estado |
|---|---|
| Contreras Chávez Kevin Germán | Activo |
| Espinoza Pivaque Angelo Maximiliano | Retirado |
| Vaca Romero David Octavio | Retirado |

Debido al retiro comunicado de los dos integrantes, Contreras Chávez Kevin Germán asumió la preparación e integración de la presente actividad.

Se conservan los aportes anteriores y el historial de contribuciones del repositorio. La modalidad individual queda sujeta a la autorización del docente.

## Proyecto

Sistema para la identificación temprana de dificultades académicas mediante el análisis de indicadores de rendimiento estudiantil.

## Objetivo

Aplicar técnicas de elicitación, clasificación, análisis, priorización y modelado de requisitos, manteniendo la trazabilidad de la información obtenida.

## Resultados obtenidos

- Una entrevista documentada mediante audio, transcripción y consentimiento informado.
- Diez respuestas completas al cuestionario.
- Evaluación de cinco características mediante el modelo Kano.
- Treinta requisitos candidatos clasificados.
- Priorización preliminar mediante MoSCoW.
- Matriz de poder e interés.
- Modelo conceptual de nueve clases.
- Modelos estratégicos i* SD y SR.
- Diagrama UML con diez casos de uso.
- Tres especificaciones de casos de uso.
- Cinco historias de usuario con criterios BDD.
- Dos conflictos potenciales con estrategias de resolución.
- Fundamentación teórica con diez referencias bibliográficas.
- Informe LaTeX compilado de diecisiete páginas.

## Estructura del proyecto

| Archivo o carpeta | Contenido |
|---|---|
| [main.tex](main.tex) | Código fuente del informe |
| [main.pdf](main.pdf) | Informe compilado |
| [referencias.bib](referencias.bib) | Bibliografía |
| [datos/](datos/) | Resultados, requisitos y análisis Kano |
| [evidencias/](evidencias/) | Instrumentos y registros anonimizados |
| [modelos/](modelos/) | Diagramas editables y figuras |

## Requisitos de compilación

- Distribución: TeX Live o MiKTeX.
- Compilador: pdfLaTeX.
- Procesador bibliográfico: Biber.
- Archivo principal: main.tex.
- Codificación: UTF-8.
- Estilo bibliográfico: IEEE.

### Paquetes LaTeX

- inputenc
- fontenc
- babel
- geometry
- lmodern
- xcolor
- array
- tabularx
- longtable
- amssymb
- graphicx
- hyperref
- csquotes
- biblatex
- biblatex-ieee

## Procedimiento de compilación

Descargar o clonar el repositorio completo en una carpeta nueva.

Desde la raíz del repositorio, ejecutar:

```bash
cd PE-U2
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado se genera en el archivo main.pdf.

### Compilación en Overleaf

1. Crear un proyecto nuevo.
2. Importar el contenido completo de PE-U2.
3. Mantener la estructura original de las carpetas.
4. Seleccionar main.tex como documento principal.
5. Seleccionar pdfLaTeX como compilador.
6. Recompilar y verificar las referencias bibliográficas.

El archivo referencias.bib y las cinco imágenes PNG de la carpeta modelos son necesarios para reproducir correctamente el informe.

## Evidencias y protección de datos

Los registros públicos se encuentran anonimizados.

Los audios originales, consentimientos firmados y datos personales deben conservarse en un espacio institucional privado con acceso autorizado al docente.

El archivo evidencias/MANIFIESTO.md contiene la identificación y las huellas SHA-256 de los archivos originales.

## Limitaciones del estudio

El análisis se realizó con una entrevista y diez respuestas al cuestionario. Estos resultados tienen carácter exploratorio y no representan a toda la población estudiantil.

La modalidad de la entrevista requiere confirmación. Los modelos, las prioridades y las estrategias de resolución constituyen propuestas pendientes de validación.

No se realizaron negociaciones definitivas con docentes y responsables académicos.

## Uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo para la organización documental, formulación de requisitos candidatos, análisis de datos, elaboración de modelos, fundamentación teórica y revisión técnica de LaTeX.

La declaración detallada se encuentra en el informe.

## Estado de la actividad

Informe integrado y compilado en Overleaf, con los resultados disponibles de elicitación y análisis de requisitos.

Se mantiene pendiente la comprobación de compilación desde una copia limpia del repositorio publicado y la validación de las limitaciones académicas descritas.

## Repositorio

https://github.com/Espinoza-A-1006/ISR401-CEV
