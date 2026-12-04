
# GA-EXP-02 - FORM: Coevaluación de exposiciones

## Información académica

- **Universidad:** Universidad Técnica Estatal de Quevedo.
- **Carrera:** Ingeniería de Software.
- **Asignatura:** ISR-701 Aplicaciones Distribuidas.
- **Estudiante:** Belinda Betzabeth Toaquiza Zambrano.
- **Periodo académico:** SPA 2026-2027.
- **Modalidad:** Individual.

## Descripción

Repositorio correspondiente a la actividad de coevaluación
de exposiciones de la asignatura Aplicaciones Distribuidas.

El informe consolida las evaluaciones de los equipos
observados, considerando las seis dimensiones establecidas
en la guía-rúbrica GA-EXP-02, el cálculo de la nota sugerida
y la retroalimentación correspondiente.

## Equipos evaluados

| Equipo | Tema | Fecha |
|---|---|---|
| GGHL | T7 - Computación paralela | 26/11/2026 |
| CCEG | T6 - Servicios y microservicios SOAP/REST | 03/12/2026 |
| EJPZ | T4 - Sockets TCP/UDP y WebSockets | 03/12/2026 |
| MPSZ | T5 - Pub/Sub MQTT y JMS | 03/12/2026 |

## Estructura del repositorio

```text
.
├── main.tex
├── main.pdf
├── README.md
└── hojas_campo/
```

- `main.tex`: código fuente del informe consolidado en LaTeX.
- `main.pdf`: documento compilado.
- `README.md`: descripción e instrucciones de compilación.
- `hojas_campo/`: anotaciones registradas durante las exposiciones.

## Evidencias

Las observaciones de campo fueron registradas mediante
anotaciones digitales durante las exposiciones. Su aceptación
como alternativa a las hojas manuscritas queda sujeta
al criterio del docente.

## Requisitos de compilación

- MiKTeX o TeX Live.
- Motor de compilación pdfLaTeX.

No se requiere Perl ni latexmk.

## Instrucciones de compilación

1. Clonar el repositorio:

```bash
git clone https://github.com/BelindaTZ/GA-EXP-02--FORM---Coevaluaci-n-de-la-exposici-n.git
```

2. Acceder al directorio del repositorio:

```bash
cd GA-EXP-02--FORM---Coevaluaci-n-de-la-exposici-n
```

3. Compilar el documento:

```bash
pdflatex main.tex
pdflatex main.tex
```

4. Abrir el archivo `main.pdf` generado en la raíz
   del repositorio.

## Informe final

[Consultar informe compilado (PDF)](main.pdf)
