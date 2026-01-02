<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pablo & Darleny - Nuestra Boda</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background: linear-gradient(135deg, #faf8f5 0%, #f5f0eb 100%);
            color: #5a5a5a;
            overflow-x: hidden;
        }

        .serif-font {
            font-family: 'Cormorant Garamond', serif;
        }

        /* Animaciones */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 1s ease, transform 1s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .zoom-in {
            opacity: 0;
            transform: scale(0.9);
            animation: zoomIn 1.5s ease forwards;
        }

        @keyframes zoomIn {
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .float-animation {
            animation: float 3s ease-in-out infinite;
        }

        /* Aro floral */
        .floral-ring {
            position: relative;
            width: 320px;
            height: 320px;
            border-radius: 50%;
            border: 3px solid rgba(198, 167, 154, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 40px rgba(198, 167, 154, 0.2);
            background: rgba(255, 255, 255, 0.5);
            backdrop-filter: blur(10px);
        }

        .floral-ring::before,
        .floral-ring::after {
            content: '🌸';
            position: absolute;
            font-size: 40px;
            filter: opacity(0.8);
        }

        .floral-ring::before {
            top: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .floral-ring::after {
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .floral-accent {
            position: absolute;
            font-size: 30px;
            filter: opacity(0.7);
        }

        .floral-accent:nth-child(1) { top: 20px; left: 20px; }
        .floral-accent:nth-child(2) { top: 20px; right: 20px; }
        .floral-accent:nth-child(3) { bottom: 20px; left: 20px; }
        .floral-accent:nth-child(4) { bottom: 20px; right: 20px; }

        /* Contador regresivo */
        .countdown-box {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            min-width: 80px;
        }

        /* Botones elegantes */
        .elegant-btn {
            background: linear-gradient(135deg, #c6a79a 0%, #d4b5a8 100%);
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            display: inline-block;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(198, 167, 154, 0.3);
            font-weight: 400;
        }

        .elegant-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(198, 167, 154, 0.5);
        }

        .elegant-btn-secondary {
            background: white;
            color: #c6a79a;
            border: 2px solid #c6a79a;
        }

        /* Decoraciones */
        .divider {
            width: 80px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #c6a79a, transparent);
            margin: 20px auto;
        }

        .section-padding {
            padding: 80px 20px;
        }

        @media (max-width: 768px) {
            .floral-ring {
                width: 260px;
                height: 260px;
            }
            
            .section-padding {
                padding: 60px 20px;
            }
        }
    </style>
</head>
<body>

    <!-- SECCIÓN 1: PORTADA (HERO) -->
    <section class="min-h-screen flex items-center justify-center relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-10 left-10 text-6xl">🌿</div>
            <div class="absolute top-20 right-20 text-5xl">🌸</div>
            <div class="absolute bottom-20 left-20 text-5xl">🌺</div>
            <div class="absolute bottom-10 right-10 text-6xl">🍃</div>
        </div>
        
        <div class="text-center z-10 zoom-in">
            <!-- Aro floral -->
            <div class="floral-ring mx-auto mb-8 float-animation">
                <span class="floral-accent">🌹</span>
                <span class="floral-accent">🌹</span>
                <span class="floral-accent">🌿</span>
                <span class="floral-accent">🌿</span>
                
                <div class="text-center px-6">
                    <h1 class="serif-font text-4xl md:text-5xl font-light text-gray-700 mb-2">Pablo Matus</h1>
                    <p class="text-3xl md:text-4xl text-rose-300 my-3">&</p>
                    <h1 class="serif-font text-4xl md:text-5xl font-light text-gray-700">Darleny  Aguilar</h1>
                </div>
            </div>
            
            <div class="divider"></div>
            <p class="serif-font text-xl md:text-2xl text-gray-600 mt-6">Nos casamos</p>
            <p class="text-lg md:text-xl text-gray-500 mt-2">29 de Octubre, 2026</p>
        </div>
    </section>

    <!-- SECCIÓN 2: TEXTO BÍBLICO -->
    <section class="section-padding bg-white bg-opacity-60 fade-in" id="verse">
        <div class="max-w-3xl mx-auto text-center px-4">
            <div class="text-5xl mb-6">✨</div>
            <blockquote class="serif-font text-3xl md:text-4xl font-light text-gray-700 italic leading-relaxed">
                "Dos son mejor que uno"
            </blockquote>
            <p class="text-gray-500 mt-4 text-sm md:text-base">Eclesiastés 4:9</p>
            <div class="mt-8 flex justify-center gap-4 text-3xl">
                <span>🌿</span>
                <span>🌸</span>
                <span>🌿</span>
            </div>
        </div>
    </section>

    <!-- SECCIÓN 3: DETALLES DEL EVENTO -->
    <section class="section-padding fade-in" id="details">
        <div class="max-w-4xl mx-auto px-4">
            <h2 class="serif-font text-4xl md:text-5xl text-center text-gray-700 mb-12">Detalles del Evento</h2>
            <div class="divider"></div>
            
            <div class="grid md:grid-cols-3 gap-8 mt-12">
                <!-- Lugar -->
                <div class="text-center bg-white bg-opacity-80 p-8 rounded-lg shadow-lg">
                    <div class="text-5xl mb-4">📍</div>
                    <h3 class="serif-font text-2xl text-gray-700 mb-3">Lugar</h3>
                    <p class="text-gray-600 leading-relaxed mb-4">Salón del Reino de los Testigos de Jehová</p>
                    <p class="text-sm text-gray-500 mb-4">Contiguo a la Alcaldía de Rivas, Rivas</p>
                    <a href="https://maps.google.com/?q=Salón+del+Reino+Testigos+de+Jehová+Rivas+Nicaragua" 
                       target="_blank" 
                       class="text-rose-400 hover:text-rose-600 text-sm underline">
                        Ver en el mapa
                    </a>
                </div>

                <!-- Fecha -->
                <div class="text-center bg-white bg-opacity-80 p-8 rounded-lg shadow-lg">
                    <div class="text-5xl mb-4">📅</div>
                    <h3 class="serif-font text-2xl text-gray-700 mb-3">Fecha</h3>
                    <p class="text-gray-600 text-lg">Jueves</p>
                    <p class="text-gray-700 text-xl font-semibold">29 de Octubre</p>
                    <p class="text-gray-600 text-lg">2026</p>
                </div>

                <!-- Hora -->
                <div class="text-center bg-white bg-opacity-80 p-8 rounded-lg shadow-lg">
                    <div class="text-5xl mb-4">⏰</div>
                    <h3 class="serif-font text-2xl text-gray-700 mb-3">Hora</h3>
                    <p class="text-gray-700 text-3xl font-light serif-font">3:00 p.m.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SECCIÓN 4: CONTADOR REGRESIVO -->
    <section class="section-padding bg-gradient-to-r from-rose-100 to-amber-50 fade-in" id="countdown">
        <div class="max-w-4xl mx-auto px-4 text-center">
            <h2 class="serif-font text-4xl md:text-5xl text-gray-700 mb-4">Faltan</h2>
            <div class="divider"></div>
            
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 mt-12 max-w-2xl mx-auto">
                <div class="countdown-box">
                    <div id="days" class="serif-font text-4xl md:text-5xl text-rose-400 font-semibold">0</div>
                    <div class="text-gray-600 text-sm md:text-base mt-2">Días</div>
                </div>
                <div class="countdown-box">
                    <div id="hours" class="serif-font text-4xl md:text-5xl text-rose-400 font-semibold">0</div>
                    <div class="text-gray-600 text-sm md:text-base mt-2">Horas</div>
                </div>
                <div class="countdown-box">
                    <div id="minutes" class="serif-font text-4xl md:text-5xl text-rose-400 font-semibold">0</div>
                    <div class="text-gray-600 text-sm md:text-base mt-2">Minutos</div>
                </div>
                <div class="countdown-box">
                    <div id="seconds" class="serif-font text-4xl md:text-5xl text-rose-400 font-semibold">0</div>
                    <div class="text-gray-600 text-sm md:text-base mt-2">Segundos</div>
                </div>
            </div>
        </div>
    </section>

    <!-- SECCIÓN 5: SECCIÓN DECORATIVA -->
    <section class="section-padding fade-in">
        <div class="max-w-3xl mx-auto px-4 text-center">
            <div class="text-6xl mb-8">💍</div>
            <p class="serif-font text-2xl md:text-3xl text-gray-700 italic leading-relaxed mb-6">
                "El amor es paciente, el amor es bondadoso"
            </p>
            <div class="flex justify-center gap-6 text-4xl my-8">
                <span class="float-animation" style="animation-delay: 0s;">🌹</span>
                <span class="float-animation" style="animation-delay: 0.3s;">🌸</span>
                <span class="float-animation" style="animation-delay: 0.6s;">🌺</span>
            </div>
            <p class="text-gray-600 text-lg leading-relaxed max-w-xl mx-auto">
                Queremos compartir este momento tan especial contigo. Tu presencia será el mejor regalo en nuestro día más importante.
            </p>
        </div>
    </section>

    <!-- SECCIÓN 6: CONFIRMACIÓN DE ASISTENCIA (RSVP) -->
    <section class="section-padding bg-white bg-opacity-70 fade-in" id="rsvp">
        <div class="max-w-2xl mx-auto px-4 text-center">
            <h2 class="serif-font text-4xl md:text-5xl text-gray-700 mb-6">Confirma tu Asistencia</h2>
            <div class="divider"></div>
            
            <p class="text-gray-600 text-lg mt-8 mb-10 leading-relaxed">
                Nos encantaría contar con tu presencia en este día tan especial. Por favor, confírmanos tu asistencia.
            </p>
            
            <div class="space-y-4">
                <a href="https://wa.me/50557661272?text=Confirmo%20mi%20asistencia%20a%20su%20boda" 
                   target="_blank" 
                   class="elegant-btn block md:inline-block">
                    📱 Confirmar por WhatsApp
                </a>
                
                <div class="text-gray-500 my-4">o</div>
                
                <a href="mailto:pablormlopez.com" 
                   class="elegant-btn elegant-btn-secondary block md:inline-block">
                    ✉️ Confirmar por Correo
                </a>
            </div>
        </div>
    </section>

    <!-- SECCIÓN 7: MUESTRAS DE CARIÑO -->
    <section class="section-padding fade-in">
        <div class="max-w-3xl mx-auto px-4 text-center">
            <h2 class="serif-font text-4xl md:text-5xl text-gray-700 mb-6">Muestras de Cariño. </h2>
            <div class="divider"></div>
            
            <div class="bg-white bg-opacity-80 p-10 md:p-12 rounded-lg shadow-xl mt-12">
                <div class="text-6xl mb-6">💝</div>
                <p class="text-gray-700 text-lg md:text-xl leading-relaxed mb-6">
                    Tu presencia es el mejor regalo que podemos recibir, pero si deseas tener un detalle con nosotros...
                </p>
                <p class="serif-font text-2xl md:text-3xl text-rose-400 mb-6 italic">
                    Preferimos muestras de cariño en efectivo
                </p>
                <div class="flex justify-center gap-4 text-4xl my-6">
                    <span class="float-animation">💌</span>
                    <span class="float-animation" style="animation-delay: 0.3s;">🎁</span>
                    <span class="float-animation" style="animation-delay: 0.6s;">💝</span>
                </div>
                <p class="text-gray-600 leading-relaxed">
                    Esto nos ayudará a comenzar nuestra nueva vida juntos de la mejor manera.
                </p>
            </div>
        </div>
    </section>

    <!-- SECCIÓN 8: DETALLES ADICIONALES -->
    <section class="section-padding fade-in">
        <div class="max-w-3xl mx-auto px-4 text-center">
            <div class="bg-white bg-opacity-80 p-10 md:p-12 rounded-lg shadow-xl">
                <div class="text-5xl mb-6">💐</div>
                <p class="serif-font text-2xl md:text-3xl text-gray-700 italic mb-6 leading-relaxed">
                    "Hoy comenzamos una nueva historia juntos, y queremos que seas parte de ella"
                </p>
                <div class="flex justify-center gap-4 text-3xl my-8">
                    <span>🤍</span>
                    <span>🌿</span>
                    <span>🤍</span>
                </div>
                <p class="text-gray-600 leading-relaxed">
                    Gracias por acompañarnos en este momento único. Tu presencia hará que nuestro día sea aún más memorable.
                </p>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="py-12 bg-gradient-to-b from-transparent to-rose-50">
        <div class="text-center">
            <p class="serif-font text-2xl text-gray-600 mb-2">Con amor,</p>
            <p class="serif-font text-3xl text-gray-700">Pablo & Darleny </p>
            <div class="text-4xl mt-4">💕</div>
            <p class="text-gray-500 text-sm mt-6">29 de Octubre, 2026</p>
        </div>
    </footer>

    <!-- JAVASCRIPT -->
    <script>
        // Contador regresivo
        function updateCountdown() {
            const weddingDate = new Date('2026-10-29T15:00:00').getTime();
            const now = new Date().getTime();
            const distance = weddingDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById('days').textContent = days;
            document.getElementById('hours').textContent = hours;
            document.getElementById('minutes').textContent = minutes;
            document.getElementById('seconds').textContent = seconds;

            if (distance < 0) {
                document.getElementById('countdown').innerHTML = '<p class="serif-font text-4xl text-gray-700">¡Hoy es nuestro día especial! 💍</p>';
            }
        }

        setInterval(updateCountdown, 1000);
        updateCountdown();

        // Animaciones al hacer scroll
        function revealOnScroll() {
            const elements = document.querySelectorAll('.fade-in');
            
            elements.forEach(element => {
                const elementTop = element.getBoundingClientRect().top;
                const windowHeight = window.innerHeight;
                
                if (elementTop < windowHeight - 100) {
                    element.classList.add('visible');
                }
            });
        }

        window.addEventListener('scroll', revealOnScroll);
        window.addEventListener('load', revealOnScroll);
    </script>

</body>
</html>
