# 2026_PE_T1_250110205
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Clasificación de Datos Estadísticos</title>

<style>
    body {
        font-family: Arial, sans-serif;
        background-color: #f4f6f9;
        margin: 20px;
    }

    h1 {
        text-align: center;
    }

    section {
        padding: 15px;
        margin-bottom: 20px;
        border-radius: 8px;
    }

    .cualitativos { background-color: #e3f2fd; }
    .discretos { background-color: #e8f5e9; }
    .continuos { background-color: #fff3e0; }

    .datos-box {
        background-color: #ffffff;
        border: 1px solid #ccc;
        height: 100px;
        overflow-y: scroll;
        padding: 10px;
        margin-top: 10px;
        font-size: 14px;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 10px;
        background-color: white;
    }

    th, td {
        border: 1px solid #999;
        padding: 5px;
        text-align: center;
    }

    th { background-color: #ddd; }

    button {
        margin-top: 10px;
        padding: 5px 10px;
        cursor: pointer;
    }
</style>
</head>

<body>

<h1>Clasificación de Datos Estadísticos</h1>

<section class="cualitativos">
    <h2>Datos Cualitativos</h2>
    <p>Son datos que describen cualidades o categorías y no se expresan con números.</p>
    <p><strong>Ejemplo:</strong> Estado civil.</p>
    <button onclick="generarCualitativos()">Generar 100 Datos</button>
    <div class="datos-box" id="datosCualitativos"></div>
    <div id="tablaCualitativos"></div>
</section>

<section class="discretos">
    <h2>Datos Cuantitativos Discretos</h2>
    <p>Son datos numéricos que se pueden contar y toman valores enteros.</p>
    <p><strong>Ejemplo:</strong> Número de hijos.</p>
    <button onclick="generarDiscretos()">Generar 100 Datos</button>
    <div class="datos-box" id="datosDiscretos"></div>
    <div id="tablaDiscretos"></div>
</section>

<section class="continuos">
    <h2>Datos Cuantitativos Continuos</h2>
    <p>Son datos numéricos que se miden y pueden incluir decimales.</p>
    <p><strong>Ejemplo:</strong> Peso en kilogramos.</p>
    <button onclick="generarContinuos()">Generar 100 Datos</button>
    <div class="datos-box" id="datosContinuos"></div>
    <div id="tablaContinuos"></div>
</section>

<script>
function generarTabla(frecuencias) {
    let tabla = "<table><tr><th>Valor</th><th>Frecuencia</th></tr>";
    for (let valor in frecuencias) {
        tabla += `<tr><td>${valor}</td><td>${frecuencias[valor]}</td></tr>`;
    }
    tabla += "</table>";
    return tabla;
}

function generarCualitativos() {
    const categorias = ["Soltero", "Casado", "Divorciado", "Viudo"];
    let datos = [];
    let frecuencias = {};

    for (let i = 0; i < 100; i++) {
        let valor = categorias[Math.floor(Math.random() * categorias.length)];
        datos.push(valor);
        frecuencias[valor] = (frecuencias[valor] || 0) + 1;
    }

    document.getElementById("datosCualitativos").innerText = datos.join(", ");
    document.getElementById("tablaCualitativos").innerHTML = generarTabla(frecuencias);
}

function generarDiscretos() {
    let datos = [];
    let frecuencias = {};

    for (let i = 0; i < 100; i++) {
        let valor = Math.floor(Math.random() * 6);
        datos.push(valor);
        frecuencias[valor] = (frecuencias[valor] || 0) + 1;
    }

    document.getElementById("datosDiscretos").innerText = datos.join(", ");
    document.getElementById("tablaDiscretos").innerHTML = generarTabla(frecuencias);
}

function generarContinuos() {
    let datos = [];
    let frecuencias = {};

    for (let i = 0; i < 100; i++) {
        let valor = (50 + Math.random() * 50).toFixed(1);
        datos.push(valor);
        frecuencias[valor] = (frecuencias[valor] || 0) + 1;
    }

    document.getElementById("datosContinuos").innerText = datos.join(", ");
    document.getElementById("tablaContinuos").innerHTML = generarTabla(frecuencias);
}
</script>

</body>
</html>
