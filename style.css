<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chatbot Veterinario 🐾</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .chat-container {
            width: 400px;
            height: 600px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .chat-header {
            background-color: #20c997;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
        }

        .chat-box {
            flex: 1;
            padding: 15px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .message {
            max-width: 75%;
            padding: 10px 15px;
            border-radius: 15px;
            font-size: 0.95rem;
            line-height: 1.4;
        }

        .bot {
            background-color: #e9ecef;
            color: #333;
            align-self: flex-start;
            border-bottom-left-radius: 2px;
        }

        .user {
            background-color: #20c997;
            color: white;
            align-self: flex-end;
            border-bottom-right-radius: 2px;
        }

        .chat-input-area {
            display: flex;
            padding: 10px;
            background-color: #f8f9fa;
            border-top: 1px solid #dee2e6;
        }

        .chat-input-area input {
            flex: 1;
            padding: 10px;
            border: 1px solid #ced4da;
            border-radius: 20px;
            outline: none;
            padding-left: 15px;
        }

        .chat-input-area button {
            background-color: #20c997;
            color: white;
            border: none;
            padding: 10px 15px;
            margin-left: 5px;
            border-radius: 50%;
            cursor: pointer;
            font-weight: bold;
        }

        .chat-input-area button:hover {
            background-color: #1aa179;
        }
    </style>
</head>
<body>

<div class="chat-container">
    <div class="chat-header">🐾 VetBot Huellitas</div>
    <div class="chat-box" id="chatBox">
        </div>
    <div class="chat-input-area">
        <input type="text" id="userInput" placeholder="Escribe un mensaje..." onkeypress="handleKeyPress(event)">
        <button onclick="sendMessage()">➔</button>
    </div>
</div>

<script>
    const chatBox = document.getElementById('chatBox');
    const userInput = document.getElementById('userInput');

    // Variables para guardar los datos de la cita
    let paso = 0;
    let datosCita = {
        nombrePerro: '',
        motivo: '',
        fecha: '',
        hora: ''
    };

    // Mensaje inicial del bot
    window.onload = () => {
        agregarMensaje("¡Hola! Bienvenidos a Veterinaria Huellitas. 🐶 Soy tu asistente virtual. ¿Cómo se llama tu perrito?", 'bot');
    };

    function handleKeyPress(event) {
        if (event.key === 'Enter') {
            sendMessage();
        }
    }

    function sendMessage() {
        const texto = userInput.value.trim();
        if (texto === "") return;

        // Mostrar mensaje del usuario
        agregarMensaje(texto, 'user');
        userInput.value = "";

        // Procesar la respuesta con un pequeño retraso para simular "escribiendo"
        setTimeout(() => {
            procesarFlujo(texto);
        }, 800);
    }

    function agregarMensaje(texto, emisor) {
        const mensajeDiv = document.createElement('div');
        mensajeDiv.classList.add('message', emisor);
        mensajeDiv.innerText = texto;
        chatBox.appendChild(mensajeDiv);
        chatBox.scrollTop = chatBox.scrollHeight; // Auto-scroll al final
    }

    function procesarFlujo(respuestaUsuario) {
        switch(paso) {
            case 0:
                datosCita.nombrePerro = respuestaUsuario;
                agregarMensaje(`¡Qué lindo nombre! ¿Cuál es el motivo de la visita de ${datosCita.nombrePerro}? (Ej: Vacunas, Consulta, Estética)`, 'bot');
                paso++;
                break;
            case 1:
                datosCita.motivo = respuestaUsuario;
                agregarMensaje("Perfecto. ¿Para qué día te gustaría agendar la cita? (Ej: Lunes 12, Mañana)", 'bot');
                paso++;
                break;
            case 2:
                datosCita.fecha = respuestaUsuario;
                agregarMensaje("¿En qué horario prefieres asistir? (Ej: 10:00 AM, 4:30 PM)", 'bot');
                paso++;
                break;
            case 3:
                datosCita.hora = respuestaUsuario;
                // Resumen final
                const resumen = `¡Excelente! La cita ha sido registrada. 🎉\n\n📌 Resumen:\n• Paciente: ${datosCita.nombrePerro} 🐕\n• Motivo: ${datosCita.motivo}\n• Fecha: ${datosCita.fecha}\n• Hora: ${datosCita.hora}\n\n¡Los esperamos pronto!`;
                agregarMensaje(resumen, 'bot');
                paso++;
                break;
            default:
                agregarMensaje("Tu cita ya está agendada. Si deseas programar otra, por favor recarga la página. ¡Gracias!", 'bot');
                break;
        }
    }
</script>

</body>
</html>