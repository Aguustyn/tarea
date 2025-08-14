<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Encuesta sobre Derechos del Niño</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 30px;
      background-color: #f2f2f2;
    }
    h1 {
      color: #333;
    }
    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }
    textarea, input[type="text"], input[type="number"], select {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
    }
    .opciones {
      margin-top: 5px;
    }
    .opciones label {
      font-weight: normal;
    }
    button {
      margin-top: 20px;
      padding: 10px 15px;
      background-color: #007BFF;
      color: white;
      border: none;
      cursor: pointer;
    }
    button:hover {
      background-color: #0056b3;
    }
  </style>
</head>
<body>

  <h1>Encuesta sobre los Derechos del Niño</h1>

  <form id="formulario">

    <!-- Edad -->
    <label for="edad">¿Cuál es tu edad?</label>
    <input type="number" id="edad" min="1" max="120" required>

    <!-- Preguntas Abiertas -->
    <label for="puedeNoPuede">¿Cuáles son las cosas que el niño puede y no puede hacer?</label>
    <textarea id="puedeNoPuede" rows="3" required></textarea>

    <label for="seRespetan">¿Sabes si esos derechos se respetan?</label>
    <textarea id="seRespetan" rows="3" required></textarea>

    <label for="masImportantes">¿Cuáles son los derechos más importantes del niño?</label>
    <textarea id="masImportantes" rows="3" required></textarea>

    <label for="segunTu">¿Cuáles son los derechos del niño según tú?</label>
    <textarea id="segunTu" rows="3" required></textarea>

    <!-- Pregunta Múltiple Opción -->
    <label>¿Cuál es el principal tratado internacional que protege los derechos de los niños?</label>
    <div class="opciones">
      <label><input type="radio" name="tratado" value="Convención sobre los Derechos del Niño" required> a Convención sobre los Derechos del Niño</label><br>
      <label><input type="radio" name="tratado" value="Declaración Universal de los Derechos Humanos"> b Declaración Universal de los Derechos Humanos</label><br>
      <label><input type="radio" name="tratado" value="Pacto Internacional de Derechos Civiles y Políticos"> c Pacto Internacional de Derechos Civiles y Políticos</label><br>
      <label><input type="radio" name="tratado" value="Carta de las Naciones Unidas"> d Carta de las Naciones Unidas</label>
    </div>

    <!-- Verdadero o Falso -->
    <label>V/F: Todos los niños tienen derecho a vivir sin violencia.</label>
    <select id="vf1" required>
      <option value="">--Selecciona--</option>
      <option value="Verdadero">Verdadero</option>
      <option value="Falso">Falso</option>
    </select>

    <label>V/F: Los derechos del niño solo aplican a niños mayores de 12 años.</label>
    <select id="vf2" required>
      <option value="">--Selecciona--</option>
      <option value="Verdadero">Verdadero</option>
      <option value="Falso">Falso</option>
    </select>

    <label for="importancia">¿Por qué es importante proteger los derechos de los niños?</label>
    <textarea id="importancia" rows="3" required></textarea>

    <label>A V/F: La Convención sobre los Derechos del Niño protege a todos los niños del mundo.</label>
    <select id="vf3" required>
      <option value="">--Selecciona--</option>
      <option value="Verdadero">Verdadero</option>
      <option value="Falso">Falso</option>
    </select>

    <button type="submit">Enviar respuestas</button>
  </form>

  <script>
    document.getElementById('formulario').addEventListener('submit', function(e) {
      e.preventDefault();

      const datos = {
        edad: document.getElementById('edad').value,
        puedeNoPuede: document.getElementById('puedeNoPuede').value,
        seRespetan: document.getElementById('seRespetan').value,
        masImportantes: document.getElementById('masImportantes').value,
        segunTu: document.getElementById('segunTu').value,
        tratado: document.querySelector('input[name="tratado"]:checked')?.value || '',
        vf1: document.getElementById('vf1').value,
        vf2: document.getElementById('vf2').value,
        importancia: document.getElementById('importancia').value,
        vf3: document.getElementById('vf3').value
      };

      fetch("https://script.google.com/macros/s/AKfycbzTKMtrSrX-S4Z1x37ClgngcX-HeZGr1vpyATa-I2rrCyEGsLPSJfxIAmmKCV2fCqXa/exec", {
        method: "POST",
        body: JSON.stringify(datos),
        headers: {
          "Content-Type": "application/json"
        }
      })
      .then(response => {
        if (response.ok) {
          alert("¡Gracias! Tus respuestas fueron enviadas correctamente.");
          document.getElementById('formulario').reset();
        } else {
          alert("Error al enviar el formulario fijate si esta bien echo el formulario,crack.");
        }
      })
      .catch(error => {
        console.error("Error:", error);
        alert("ADIVINA!!se cayo la pagina,culpa ala ia no a mi,na mentira hubo un herror al enviar los datos.");
      });
    });
  </script>

</body>
</html>

