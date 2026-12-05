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
| Período académico | 2026-2027 SPA |
| Responsable actual | Contreras Chávez Kevin Germán |
| Vencimiento según el SGA | 5 de diciembre de 2026, 00:00 |

## Estado del equipo

Los integrantes Espinoza Pivaque Angelo Maximiliano y Vaca Romero David Octavio se han retirado del equipo, según lo comunicado por el integrante activo.

Contreras Chávez Kevin Germán continúa con la preparación de la actividad. Se mantienen los registros de los aportes anteriores.

## Proyecto

Sistema para la identificación temprana de dificultades académicas mediante el análisis de indicadores de rendimiento estudiantil.

## Objetivo

Aplicar técnicas de elicitación y análisis de requisitos para identificar, clasificar, priorizar y modelar los requisitos del proyecto mediante información obtenida de fuentes verificables.

## Estructura prevista

| Archivo o carpeta | Contenido |
|---|---|
| main.tex | Código fuente del informe |
| referencias.bib | Referencias bibliográficas |
| main.pdf | Informe compilado |
| evidencias/ | Instrumentos y registros de elicitación |
| modelos/ | Diagramas y fuentes editables |
| datos/ | Datos y matrices de requisitos |
| README.md | Documentación de la actividad |

## Requisitos previstos de compilación

- Distribución: TeX Live o MiKTeX.
- Compilador: pdfLaTeX.
- Procesador bibliográfico: Biber.
- Archivo principal: main.tex.
- Codificación: UTF-8.
- Bibliografía: referencias.bib.
- Estilo bibliográfico: IEEE.

Paquetes previstos:

- inputenc
- fontenc
- babel
- geometry
- lmodern
- amssymb
- array
- tabularx
- longtable
- graphicx
- xcolor
- hyperref
- biblatex
- biblatex-ieee

## Procedimiento de compilación

Una vez incorporados los archivos fuente, descargar una copia limpia del repositorio y acceder a la carpeta PE-U2.

Ejecutar en el siguiente orden:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El archivo resultante será main.pdf.

También se puede utilizar Overleaf, seleccionando pdfLaTeX como compilador y main.tex como documento principal.

## Verificación antes de la entrega

- [ ] Código fuente completo.
- [ ] Bibliografía incluida.
- [ ] Compilación sin errores.
- [ ] Citas bibliográficas resueltas.
- [ ] Referencias cruzadas resueltas.
- [ ] Diagramas y evidencias disponibles.
- [ ] PDF correspondiente al código fuente.
- [ ] Compilación desde una copia limpia del repositorio.
- [ ] Portada del SGA con fecha límite y URL completa.

## Privacidad e integridad académica

Las evidencias de campo deben corresponder a actividades realmente realizadas.

Los audios, consentimientos firmados y datos personales de terceros se conservarán en un espacio institucional privado.

El manifiesto de evidencias registrará los archivos originales y sus huellas SHA-256.

## Estado de la actividad

En desarrollo. Las dependencias y los resultados de compilación se actualizarán después de verificar el informe definitivo.
