# Sistema de Atención Automatizada para Alumnos (n8n + IA)

Sistema modular de soporte estudiantil desarrollado en **n8n** que centraliza consultas recibidas por **Telegram** y **Gmail**, valida la identidad del alumno contra una planilla de inscripciones, delega la respuesta a profesores virtuales especializados según el curso, registra la interacción en **Google Sheets** y responde adaptando el formato a cada canal.

---

## Arquitectura y Flujos

El proyecto está estructurado en un flujo orquestador principal y tres subflujos especializados:

* **`Atención para alumnos automatizada.json` (Flujo Principal):**
  * **Entrada:** Escucha mensajes entrantes desde *Telegram Trigger* y correos no leídos desde *Gmail Trigger*, normalizando los datos de cada canal.
  * **Procesamiento:** Verifica si el alumno está registrado y extrae su información de inscripción y consulta.
  * **Funcionalidad núcleo:** Invoca al subflujo de asignación de profesor IA y guarda el historial (fecha, alumno, curso, pregunta y respuesta) en **Google Sheets**.
  * **Salida:** Envía la respuesta por Telegram o formatea el texto en **HTML con CSS inline** mediante un nodo de IA antes de responder por Gmail.
* **`Verificar identidad.json`:** Subflujo que recibe un correo electrónico, busca coincidencias en la planilla de alumnos en Google Sheets y devuelve los datos de inscripción (`Nombre completo`, `Curso al que pertenece`, `Correo`) junto con el estado de registro.
* **`Solicitar correo by Telegram.json`:** Subflujo específico para Telegram que solicita el correo al alumno mediante un formulario interactivo, valida su identidad y reintenta si no figura registrado.
* **`Asignar un profesor IA.json`:** Subflujo que enruta la consulta mediante un *Switch* según el curso del alumno y activa un prompt especializado con su rol, tono didáctico y restricciones de formato (*Introducción a n8n*, *Ventas de automatizaciones* u *Orquestación de agentes*).

---

## Stack y Servicios Integrados
* **n8n** (orquestación de flujos, subflujos, condicionales, *Switch* y nodos LangChain/OpenAI).
* **OpenAI / LLMs** (respuestas docentes por curso y formateo HTML para email).
* **Telegram Bot API** & **Gmail API** (canales de entrada y salida).
* **Google Sheets** (base de inscripciones y registro histórico de preguntas/respuestas).

---

## Configuración e Importación
1. Importá los cuatro archivos `.json` en tu instancia de n8n.
2. Configurá tus propias credenciales en los nodos de **Telegram**, **Gmail**, **Google Sheets** y **OpenAI**.
3. Verificá que los nodos *Execute Workflow* apunten a los IDs correspondientes de cada subflujo en tu entorno.
