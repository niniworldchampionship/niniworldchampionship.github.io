# Nini World Championship · estadísticas

Web de estadísticas de la liga: **https://niniworldchampionship.github.io**

Se reconstruye sola cada noche, justo después de cerrar el juego del día, y otra vez cuando el pipeline
oficial publica los resultados de la mañana. Este repo solo tiene los workflows: el que la construye
(`.github/workflows/web.yml`), el pipeline diario (`pipeline.yml`) y el que guarda el documento del cierre del
juego (`cierre.yml`); el código está en un repo privado.
