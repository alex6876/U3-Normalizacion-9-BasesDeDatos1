# Normalización de Bases de Datos 9

## Descripción

Este documento detalla el proceso de normalización de bases de datos para una plataforma de cursos en línea y evaluaciones, recorriendo desde la forma no normalizada (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando instructores, cursos, módulos, lecciones, estudiantes, inscripciones, evaluaciones, preguntas e intentos.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_instructor`, `instructor_datos`, `id_CodigoCurso`, `Curso_titulo / precio`, `Curso_desc / nivel`, `id_Modulo`, `Modulo_datos / orden`, `id_Leccion`, `Leccion_datos / tipo`, `id_Estudiante`, `Estudiante_datos / Email`, `Inscripcion_datos`, `id_Evaluacion`, `Evaluacion_datos / tipo`, `id_Pregunta`, `Pregunta_enunciado / opciones`, `id_Intento / resultado`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_instructor`, `instructor_nombre`, `id_CodigoCurso`, `Curso_titulo`, `precio`, `id_Modulo`, `Modulo_nombre`, `id_Leccion`, `Leccion_titulo`, `id_Estudiante`, `Estudiante_nombre`, `Porcentaje_avance`, `Estado_finalizacion`, `id_Evaluacion`, `Evaluacion_titulo`, `id_Pregunta`, `Enunciado`, `id_Intento`, `Calificacion`, `Estado_intento`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Instructores_2FN

* **PK (Clave Primaria):** `id_instructor`
* **Atributos:**
* `nombre`
* `biografia`
* `especialidad`
* `contacto`





### 2. Cursos_2FN

* **PK (Clave Primaria):** `id_CodigoCurso`
* **FK (Claves Foráneas):** `id_instructor` (asociado a Instructores)
* **Atributos:**
* `titulo`
* `precio`
* `descripción`
* `nivelDificultad`





### 3. Modulos_2FN

* **PK (Clave Primaria):** `id_Modulo`
* **FK (Claves Foráneas):** `id_codigo_curso` (asociado a Cursos)
* **Atributos:**
* `nombre`
* `descripción`
* `orden_Secuencial`





### 4. Lecciones_2FN

* **PK (Clave Primaria):** `id_Leccion`
* **FK (Claves Foráneas):** `id_Modulo` (asociado a Modulos)
* **Atributos:**
* `titulo`
* `tipo`
* `duracion_estimada`
* `enlace_contenido`





### 5. Estudiantes_2FN

* **PK (Clave Primaria):** `id_Estudiante`
* **Atributos:**
* `nombre`
* `apellido`
* `Email`
* `Fecha_registro`





### 6. Inscripciones_2FN

* **FK (Claves Foráneas):**
* `id_Estudiante` (asociado a Estudiantes)
* `id_codigo_curso` (asociado a Cursos)


* **Atributos:**
* `fecha_alta`
* `Porcentaje_avance`
* `Estado_finalizacion`





### 7. Evaluaciones_2FN

* **PK (Clave Primaria):** `id_Evaluacion`
* **FK (Claves Foráneas):** `id_codigo_curso` (asociado a Cursos)
* **Atributos:**
* `titulo`
* `tipo`
* `Fecha_creación`





### 8. Preguntas_2FN

* **PK (Clave Primaria):** `id_Pregunta`
* **FK (Claves Foráneas):** `id_Evaluacion` (asociado a Evaluaciones)
* **Atributos:**
* `Enunciado`
* `OpcionA`
* `OpcionB`
* `OpcionC`
* `Opcion_correcta`





### 9. Intentos_2FN

* **PK (Clave Primaria):** `id_Intento`
* **FK (Claves Foráneas):**
* `id_Estudiante` (asociado a Estudiantes)
* `id_Evaluacion` (asociado a Evaluaciones)


* **Atributos:**
* `FechaIntento`
* `Calificacion`
* `Estado`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Instructores_3FN

* **PK (Clave Primaria):** `id_instructor`
* **Atributos:**
* `nombre`
* `biografia`
* `especialidad`
* `contacto`





### 2. Cursos_3FN

* **PK (Clave Primaria):** `id_CodigoCurso`
* **FK (Claves Foráneas):** `id_instructor` (asociado a Instructores)
* **Atributos:**
* `titulo`
* `precio`
* `descripción`
* `nivelDificultad`





### 3. Modulos_3FN

* **PK (Clave Primaria):** `id_Modulo`
* **FK (Claves Foráneas):** `id_codigo_curso` (asociado a Cursos)
* **Atributos:**
* `nombre`
* `descripción`
* `orden_Secuencial`





### 4. Lecciones_3FN

* **PK (Clave Primaria):** `id_Leccion`
* **FK (Claves Foráneas):** `id_Modulo` (asociado a Modulos)
* **Atributos:**
* `titulo`
* `tipo`
* `duracion_estimada`
* `enlace_contenido`





### 5. Estudiantes_3FN

* **PK (Clave Primaria):** `id_Estudiante`
* **Atributos:**
* `nombre`
* `apellido`
* `Email`
* `Fecha_registro`





### 6. Inscripciones_3FN

* **FK (Claves Foráneas):**
* `id_Estudiante` (asociado a Estudiantes)
* `id_codigo_curso` (asociado a Cursos)


* **Atributos:**
* `fecha_alta`
* `Porcentaje_avance`
* `Estado_finalizacion`





### 7. Evaluaciones_3FN

* **PK (Clave Primaria):** `id_Evaluacion`
* **FK (Claves Foráneas):** `id_codigo_curso` (asociado a Cursos)
* **Atributos:**
* `titulo`
* `tipo`
* `Fecha_creación`





### 8. Preguntas_3FN

* **PK (Clave Primaria):** `id_Pregunta`
* **FK (Claves Foráneas):** `id_Evaluacion` (asociado a Evaluaciones)
* **Atributos:**
* `Enunciado`
* `OpcionA`
* `OpcionB`
* `OpcionC`
* `Opcion_correcta`





### 9. Intentos_3FN

* **PK (Clave Primaria):** `id_Intento`
* **FK (Claves Foráneas):**
* `id_Estudiante` (asociado a Estudiantes)
* `id_Evaluacion` (asociado a Evaluaciones)


* **Atributos:**
* `FechaIntento`
* `Calificacion`
* `Estado`





---

## Relaciones Principales

* **Instructores y Cursos:** Cada curso es impartido o gestionado por un instructor identificado mediante `id_instructor`.
* **Cursos y Modulos:** Un curso se organiza en módulos vinculados mediante `id_codigo_curso`.
* **Modulos y Lecciones:** Cada módulo agrupa lecciones asociadas a través de `id_Modulo`.
* **Estudiantes y Cursos (`Inscripciones`):** Los estudiantes se inscriben en los cursos registrando avance y estado mediante `id_Estudiante` e `id_codigo_curso`.
* **Cursos y Evaluaciones:** Las evaluaciones se vinculan a un curso específico a través de `id_codigo_curso`.
* **Evaluaciones y Preguntas:** Cada evaluación contiene preguntas asociadas mediante `id_Evaluacion`.
* **Estudiantes, Evaluaciones e Intentos:** Los intentos de resolución de evaluaciones por parte de los alumnos se registran en `Intentos` vinculando `id_Estudiante` e `id_Evaluacion`.




<img width="2792" height="942" alt="Normalizacion 9 drawio" src="https://github.com/user-attachments/assets/a4445e25-ad7c-4bbc-9cb6-6ad34639f3b5" />
