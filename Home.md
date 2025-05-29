# 🧠 Bienvenido a QuizByte

## 🎮 ¿Qué es QuizByte?

QuizByte es una aplicación de trivia inspirada en juegos como Preguntados, pero con un enfoque innovador: el uso de **inteligencia artificial** para generar preguntas completamente personalizadas según los videojuegos seleccionados por el usuario.

La aplicación permite a los usuarios construir su propia **librería de juegos** y disfrutar de partidas de preguntas generadas dinámicamente con base en esa selección. ¡Incluso puedes **jugar contra otra persona**!

## 🎯 Objetivos del Proyecto

- Generar preguntas personalizadas y difíciles basadas en la colección de videojuegos del usuario.
- Permitir la creación de una librería de juegos, accediendo a una base de datos real de títulos disponibles.
- Reconocimiento visual de juegos mediante análisis de imágenes usando IA.
- Fomentar la jugabilidad entre dos jugadores, para enfrentar conocimientos en partidas de trivia.
- Brindar una experiencia de trivia única y dinámica utilizando tecnologías modernas y modelos generativos.

## 🧰 Tecnologías Utilizadas

| **Tecnología**            | **Descripción**                                                                 |
|---------------------------|---------------------------------------------------------------------------------|
| **React Native con Expo Go** | Framework y entorno para el desarrollo de la app móvil multiplataforma.        |
| **Gemini API (Vision + Text)** | Utilizada para el reconocimiento de texto en imágenes y generación de preguntas a partir de contexto de videojuegos. |
| **IGDB API**              | Base de datos de videojuegos usada para obtener nombres y portadas de juegos, con filtros de categoría aplicados. |
| **Node.js**               | Plataforma de ejecución del backend.                                           |
| **Express.js**            | Framework para la creación de endpoints REST de la API.                        |
| **JavaScript (ES6+)**     | Lenguaje principal del backend de la aplicación.                               |
| **FormData & Fetch**      | Para manejo de archivos de imagen y comunicación entre cliente y servidor.     |