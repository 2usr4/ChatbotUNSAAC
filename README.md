# Chatbot Académico — EIIS UNSAAC

Chatbot universitario basado en Gestión del Conocimiento, desarrollado en Python con
Programación Orientada a Objetos (POO) y técnicas de Procesamiento de Lenguaje Natural
(TF-IDF + Similitud Coseno) para responder consultas frecuentes de los estudiantes de la
Escuela Profesional de Ingeniería Informática y de Sistemas (EIIS) de la Universidad
Nacional de San Antonio Abad del Cusco (UNSAAC).

**Repositorio:** https://github.com/2usr4/ChatbotUNSAAC

**Asignatura:** IF651 Inteligencia Artificial
**Docente:** Jisbaj Gamarra Salas

## Integrantes

|Código|Nombre|
|-|-|
|191978|Domingo de Guzman Quispe Mamani|
|215274|Fredy Jhon Choquemaqui Chinchercoma|
|225465|Raul Franshesco Vasquez Mamani|
|204800|George Ivanok Muñoz Castillo|

## Descripción

El sistema utiliza como fuente de conocimiento un repositorio en formato JSON construido a
partir de tres documentos institucionales oficiales de la UNSAAC: el Reglamento de Tutoría
Académica (Resolución CU-0220-2017), la Malla Curricular 2025 de Ingeniería Informática e
Ingeniería de Sistemas, y el Manual de Usuario Alumno del Sistema Académico. Ante una
consulta del usuario, el chatbot la compara contra las preguntas del repositorio mediante
vectorización TF-IDF y similitud coseno, y devuelve la respuesta más relevante si supera un
umbral mínimo de confianza.

## Arquitectura (POO)

|Clase|Responsabilidad|
|-|-|
|`EntradaConocimiento`|Encapsula un par pregunta–respuesta con su categoría y subcategoría.|
|`RepositorioConocimiento`|Carga el JSON y construye la colección de entradas de conocimiento.|
|`NormalizadorTexto`|Normaliza texto, expande sinónimos coloquiales y convierte números en palabras a dígitos.|
|`BuscadorSemantico`|Vectoriza las preguntas con TF-IDF y calcula la similitud coseno para encontrar la mejor coincidencia.|
|`RegistroConversacion`|Gestiona el historial de mensajes y las estadísticas de la sesión.|
|`Chatbot`|Orquesta el repositorio, el buscador y el registro para responder al usuario.|
|`InterfazColab`|Interfaz visual basada en `ipywidgets` para usar el chatbot dentro de Google Colab.|

## Contenido del repositorio

```
.
├── chatbot\_academico\_unsaac.py   # Código fuente del chatbot (clases + interfaz)
├── repositorio.json  # Repositorio de conocimiento (preguntas y respuestas)
└── README.md                     # Este archivo
```

## Requisitos

* Python 3.7 o superior
* `scikit-learn`
* `ipywidgets` (solo si se usa la interfaz visual en Colab)

## Instalación y ejecución en Google Colab

1. Sube `chatbot\_academico\_unsaac.py` y `repositorio\_actualizado.json` a tu entorno de Colab.
2. Instala las dependencias:

```python
   !pip install scikit-learn ipywidgets
   ```

3. Ejecuta el contenido del archivo `.py` en una celda.
4. Para usar la interfaz visual:

```python
   bot\_ui = InterfazColab(bot)
   bot\_ui.mostrar()
   ```

5. Alternativamente, modo consola:

```python
   bot.iniciar\_consola()
   ```

   O uso programático:

   ```python
   resultado = bot.responder("¿Qué es la tutoría académica?")
   print(resultado\["texto"])
   ```

   ## Ejecución local

   ```bash
git clone https://github.com/2usr4/ChatbotUNSAAC.git
cd ChatbotUNSAAC

   pip install scikit-learn ipywidgets
python chatbot\_academico\_unsaac.py
```

   ## Fuentes documentales del repositorio de conocimiento

1. Universidad Nacional de San Antonio Abad del Cusco. (2017). *Reglamento de Tutoría
Académica UNSAAC* (Resolución CU-0220-2017). Cusco, Perú.
2. Escuela Profesional de Ingeniería Informática y Sistemas — UNSAAC. (2025). *Malla
Curricular de Ingeniería Informática e Ingeniería de Sistemas 2025*. UNSAAC, Cusco, Perú.
3. Universidad Nacional de San Antonio Abad del Cusco. (2025). *Manual de Usuario Alumno —
Sistema Académico UNSAAC*. Dirección de Tecnologías de la Información, Cusco, Perú.

