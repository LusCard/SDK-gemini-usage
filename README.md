# Documentación del Laboratorio: Explorando la API de Gemini y Vertex AI

Este repositorio contiene la documentación y los resultados del laboratorio práctico centrado en la **API de Gemini** y su comparativa con **Vertex AI**, incluyendo la configuración del entorno de desarrollo, el uso de métodos síncronos, _streaming_ y capacidades multimodales.

---

## 1. Escenario y Justificación Tecnológica

**Basado en la tabla de diferencias entre la API de Gemini y Vertex AI, se seleccionó el siguiente escenario:**

### Escenario Hipotético

Una **startup de desarrollo de aplicaciones móviles** con un **presupuesto limitado** y la necesidad de **rápida iteración** y lanzamiento de _Minimum Viable Products_ (MVP). La prioridad es el acceso rápido a la IA sin la complejidad de gestionar infraestructuras de MLOps.

### Opción Recomendada: API de Gemini 🚀

| Criterio                       | Justificación                                                                                                                                                                                                                         |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Costo y Barrera de Entrada** | La API de Gemini ofrece un modelo de pago por uso más directo y costos iniciales más bajos, ideal para el bajo presupuesto de una startup.                                                                                            |
| **Velocidad de Desarrollo**    | Permite una integración rápida mediante una API simple (HTTP/SDK), acortando el _time-to-market_ sin requerir la configuración de la plataforma de MLOps de Vertex AI.                                                                |
| **Necesidades Iniciales**      | La startup necesita funcionalidad de modelo (Generación de Contenido, Multimodalidad), no las capacidades avanzadas de seguridad a nivel empresarial, gobernanza de datos o _customización_ profunda de modelos que ofrece Vertex AI. |
| **Escalabilidad Futura**       | Si bien la startup podría migrar a Vertex AI si sus necesidades de seguridad, _fine-tuning_ o MLOps crecen, la API de Gemini es la elección óptima para la fase inicial de crecimiento rápido.                                        |

---

## 2. Configuración del Entorno de Desarrollo

Se creó un entorno virtual (`gemini-env`) y se instalaron las dependencias necesarias para interactuar con la API de Gemini y gestionar la clave API.

### Comandos Utilizados

| Paso | Descripción                       | Comando                                  |
| ---- | --------------------------------- | ---------------------------------------- |
| 1    | Crear entorno virtual             | `python -m venv gemini-env`              |
| 2    | Activar entorno (Linux/macOS)     | `source gemini-env/bin/activate`         |
| 3    | Activar entorno (Windows)         | `.\gemini-env\Scripts\activate`          |
| 4    | Instalar dependencias directas    | `pip install google-genai python-dotenv` |
| 5    | Instalar desde `requirements.txt` | `pip install -r requirements.txt`        |

### Verificación de Instalación

La verificación se realizó comprobando la lista de paquetes instalados dentro del entorno virtual, confirmando la presencia de `google-genai` y `python-dotenv`.

```bash
(gemini-env) pip freeze
# Muestra:
# google-genai==x.x.x
# python-dotenv==x.x.x
# ...otras dependencias
```
