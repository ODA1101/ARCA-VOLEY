<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARCA VOLEY - Marcador Oficial</title>
    <style>
        :root {
            --bg-color: #121212;
            --card-bg: #1e1e1e;
            --primary-color: #007bff;
            --primary-hover: #0056b3;
            --danger-color: #dc3545;
            --danger-hover: #c82333;
            --text-color: #ffffff;
            --accent-color: #ffcc00;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            padding: 20px;
        }

        .marcador-container {
            width: 100%;
            max-width: 600px;
            background-color: var(--card-bg);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            text-align: center;
            border: 1px solid #333;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 5px;
            letter-spacing: 2px;
            color: var(--text-color);
        }

        .sub-titulo {
            font-size: 1rem;
            color: #888;
            margin-bottom: 30px;
            text-transform: uppercase;
        }

        .pantalla-partido {
            display: flex;
            justify-content: space-between;
            gap: 20px;
            margin-bottom: 30px;
        }

        .equipo-card {
            flex: 1;
            background: rgba(255, 255, 255, 0.03);
            padding: 20px;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .nombre-equipo {
            font-size: 1.4rem;
            font-weight: bold;
            letter-spacing: 1px;
            margin-bottom: 10px;
            color: #aaa;
        }

        .puntos {
            font-size: 6rem;
            font-weight: 800;
            line-height: 1;
            margin: 15px 0;
            color: var(--accent-color);
            text-shadow: 0 0 10px rgba(255, 204, 0, 0.2);
            user-select: none;
        }

        .controles-puntos {
            display: flex;
            gap: 10px;
            width: 100%;
        }

        button {
            font-family: inherit;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .btn-sumar {
            flex: 2;
            padding: 15px;
            font-size: 1.2rem;
            background-color: var(--primary-color);
            color: white;
        }

        .btn-sumar:hover {
            background-color: var(--primary-hover);
            transform: translateY(-2px);
        }

        .btn-sumar:active, .btn-restar:active, .btn-reset:active {
            transform: translateY(0);
        }

        .btn-restar {
            flex: 1;
            padding: 15px;
            font-size: 1.2rem;
            background-color: #444;
            color: #ccc;
        }

        .btn-restar:hover {
            background-color: #555;
            color: white;
        }

        .btn-reset {
            width: 100%;
            padding: 12px;
            font-size: 1rem;
            background-color: transparent;
            color: #888;
            border: 1px solid #444;
            margin-top: 15px;
        }

        .btn-reset:hover {
            background-color: var(--danger-color);
            color: white;
            border-color: var(--danger-color);
        }

        /* Ajustes para pantallas pequeñas (Celulares) */
        @media (max-width: 480px) {
            h1 { font-size: 2rem; }
            .pantalla-partido { flex-direction: column; gap: 15px; }
            .puntos { font-size: 5rem; }
            .nombre-equipo { font-size: 1.2rem; }
        }
    </style>
</head>
<body>

    <div class="marcador-container">
        <h1>ARCA VOLEY</h1>
        <div class="sub-titulo">Marcador Digital de Cancha</div>
        
        <div class="pantalla-partido">
            <!-- EQUIPO LOCAL -->
            <div class="equipo-card">
                <div class="nombre-equipo">LOCAL</div>
                <div class="puntos" id="puntosLocal">0</div>
                <div class="controles-puntos">
                    <button class="btn-sumar" onclick="modificarPuntos('Local', 1)">+1</button>
                    <button class="btn-restar" onclick="modificarPuntos('Local', -1)">-1</button>
                </div>
            </div>

            <!-- EQUIPO VISITANTE -->
            <div class="equipo-card">
                <div class="nombre-equipo">VISITANTE</div>
                <div class="puntos" id="puntosVisitante">0</div>
                <div class="controles-puntos">
                    <button class="btn-sumar" onclick="modificarPuntos('Visitante', 1)">+1</button>
                    <button class="btn-restar" onclick="modificarPuntos('Visitante', -1)">-1</button>
                </div>
            </div>
        </div>

        <!-- REINICIAR -->
        <button class="btn-reset" onclick="reiniciarMarcador()">Reiniciar Partido</button>
    </div>

    <script>
        // Variables globales de control de puntuación
        let marcador = {
            Local: 0,
            Visitante: 0
        };

        // Función unificada para modificar puntuaciones de forma segura
        function modificarPuntos(equipo, cambio) {
            // Evitar que los puntos bajen de cero
            if (marcador[equipo] + cambio >= 0) {
                marcador[equipo] += cambio;
                actualizarPantalla(equipo);
            }
        }

        // Renderizado dinámico en el documento HTML
        function actualizarPantalla(equipo) {
            const elementoContador = document.getElementById(`puntos${equipo}`);
            if (elementoContador) {
                elementoContador.innerText = marcador[equipo];
            }
        }

        // Restablecer el juego con confirmación de seguridad
        function reiniciarMarcador() {
            const confirmar = confirm("¿Estás seguro de que deseas reiniciar el partido? Se perderán los puntos actuales.");
            if (confirmar) {
                marcador.Local = 0;
                marcador.Visitante = 0;
                actualizarPantalla('Local');
                actualizarPantalla('Visitante');
            }
        }
    </script>
</body>
</html>

