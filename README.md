# cesarpaico.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Visualizador de Vectores - AGA</title>
    <style>
        body { font-family: sans-serif; display: flex; flex-direction: column; align-items: center; background: #f0f2f5; }
        canvas { background: white; border: 2px solid #333; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        .controls { margin-top: 20px; padding: 20px; background: white; border-radius: 8px; }
        input { width: 50px; margin-right: 10px; }
    </style>
</head>
<body>

    <h1>Visualizador de Vectores (Ciencia de la Computación)</h1>
    
    <canvas id="plano" width="400" height="400"></canvas>

    <div class="controls">
        <label>X: </label><input type="number" id="vecX" value="3">
        <label>Y: </label><input type="number" id="vecY" value="2">
        <button onclick="dibujar()">Dibujar Vector</button>
    </div>

    <script>
        const canvas = document.getElementById('plano');
        const ctx = canvas.getContext('2d');
        const centro = 200;
        const escala = 40;

        function dibujar() {
            const x = parseFloat(document.getElementById('vecX').value);
            const y = parseFloat(document.getElementById('vecY').value);

            // Limpiar y dibujar plano
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Ejes
            ctx.strokeStyle = '#ccc';
            ctx.beginPath();
            ctx.moveTo(0, centro); ctx.lineTo(400, centro);
            ctx.moveTo(centro, 0); ctx.lineTo(centro, 400);
            ctx.stroke();

            // Vector (Recordar que en Canvas Y crece hacia abajo, por eso el -y)
            ctx.strokeStyle = '#ff4757';
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.moveTo(centro, centro);
            ctx.lineTo(centro + (x * escala), centro - (y * escala));
            ctx.stroke();

            // Flecha (punta)
            ctx.fillStyle = '#ff4757';
            ctx.arc(centro + (x * escala), centro - (y * escala), 5, 0, Math.PI * 2);
            ctx.fill();
        }

        dibujar(); // Dibujo inicial
    </script>
</body>
</html>
