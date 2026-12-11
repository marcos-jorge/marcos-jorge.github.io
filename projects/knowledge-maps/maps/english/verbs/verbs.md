<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mis Mapas Mentales en Inglés</title>
  <style>
    /* Dale un tamaño fijo al contenedor para que el mapa se vea bien */
    .markmap {
      width: 100%;
      height: 550px;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      margin: 20px 0;
    }
  </style>
</head>
<body>

  <h1>Tema 1: English Verb Tenses</h1>

  <!-- AQUÍ VA TU MAPA MENTAL -->
  <div class="markmap" data-theme="cards">
    <script type="text/markdown">
# English Verb Tenses
## Present
- **Present Simple**: routines & facts (*I work every day*)
- **Present Continuous**: actions happening now (*I am studying*)
## Past
- **Past Simple**: finished actions (*I visited London*)
- **Past Continuous**: action in progress in the past (*I was reading*)
## Future
- **Will**: spontaneous decisions (*I'll help you*)
- **Going to**: plans & intentions (*I'm going to travel*)
    </script>
  </div>

  <!-- SCRIPT OFICIAL DE MARKMAP (Ponlo solo una vez al final del body) -->
  <script type="module">
    import { configure } from 'https://cdn.jsdelivr.net/npm/@markmap/autoloader@1/+esm';
    configure({ toolbar: true }); // Activa los botones de zoom y pantalla completa
  </script>

</body>
</html>
