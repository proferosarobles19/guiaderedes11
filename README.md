# guiaderedes11
Examen Trimestral de Redes
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guía de Estudios: Redes de Computadoras 11° - Colegio Ingeniero Tomás Guardia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; scroll-behavior: smooth; }
        
        /* Banner Cálido y Llamativo */
        .warm-banner {
            background: linear-gradient(135deg, #f59e0b 0%, #ef4444 50%, #db2777 100%);
            position: relative;
            overflow: hidden;
        }
        
        .warm-banner::before {
            content: "";
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background-image: url("https://www.transparenttextures.com/patterns/cubes.png");
            opacity: 0.15;
        }

        .floating-shape {
            position: absolute;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            filter: blur(40px);
            z-index: 1;
        }

        .card-hover:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        
        .timeline-line {
            width: 4px;
            background: linear-gradient(to bottom, #f59e0b, #ef4444);
            position: absolute;
            left: 20px;
            top: 0;
            bottom: 0;
            border-radius: 2px;
        }

        .feedback-card {
            border: 2px solid #fee2e2;
            background: #fff;
            transition: all 0.3s ease;
        }

        .feedback-card:hover {
            border-color: #fca5a5;
            background-color: #fffaf0;
        }

        .highlight-text {
            background: linear-gradient(120deg, rgba(245, 158, 11, 0.2) 0%, rgba(245, 158, 11, 0.2) 100%);
            background-repeat: no-repeat;
            background-size: 100% 0.3em;
            background-position: 0 88%;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- Hero Section con Colores Cálidos -->
    <header class="warm-banner text-white py-24 px-6 relative">
        <div class="floating-shape w-64 h-64 -top-20 -left-20 bg-yellow-300"></div>
        <div class="floating-shape w-96 h-96 -bottom-20 -right-20 bg-pink-400"></div>
        
        <div class="max-w-6xl mx-auto text-center relative z-10">
            <div class="inline-block bg-white/20 backdrop-blur-md text-white text-xs font-black px-4 py-1.5 rounded-full mb-6 tracking-widest uppercase border border-white/30">
                🚀 Nivel 11° - Bachiller en Informática
            </div>
            <h1 class="text-5xl md:text-7xl font-extrabold mb-6 tracking-tight leading-tight">
                Domina el Mundo de las <br><span class="text-yellow-200">Redes Digitales</span>
            </h1>
            <p class="text-xl md:text-2xl text-white/90 font-medium mb-10 max-w-3xl mx-auto">
                Prepárate para conectar el futuro. Guía interactiva del Colegio Ingeniero Tomás Guardia.
            </p>
            
            <div class="flex flex-wrap justify-center gap-4 text-sm mb-12">
                <div class="bg-black/20 backdrop-blur-lg px-5 py-2.5 rounded-2xl border border-white/10 font-bold">
                    <i class="fas fa-id-badge mr-2"></i> Profa. Rosa Robles Pino
                </div>
                <div class="bg-black/20 backdrop-blur-lg px-5 py-2.5 rounded-2xl border border-white/10 font-bold">
                    <i class="fas fa-calendar-check mr-2"></i> Año Lectivo 2026
                </div>
            </div>

            <nav class="flex flex-wrap justify-center gap-3 overflow-x-auto py-2">
                <a href="#concepto" class="px-6 py-2.5 bg-white text-orange-600 font-bold rounded-xl hover:scale-105 transition shadow-lg text-sm">¿Qué es Red?</a>
                <a href="#historia" class="px-6 py-2.5 bg-white/10 hover:bg-white/20 rounded-xl transition font-bold text-sm">Evolución</a>
                <a href="#componentes" class="px-6 py-2.5 bg-white/10 hover:bg-white/20 rounded-xl transition font-bold text-sm">Hardware</a>
                <a href="#tipos" class="px-6 py-2.5 bg-white/10 hover:bg-white/20 rounded-xl transition font-bold text-sm">Tipos</a>
                <a href="#panama" class="px-6 py-2.5 bg-white/10 hover:bg-white/20 rounded-xl transition font-bold text-sm">En Panamá</a>
            </nav>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-6 py-20 space-y-32">

        <!-- Sección 01: Concepto -->
        <section id="concepto" class="scroll-mt-28">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
                <div class="space-y-6">
                    <div class="inline-flex items-center justify-center w-12 h-12 rounded-2xl bg-orange-100 text-orange-600 font-bold text-xl mb-2">01</div>
                    <h2 class="text-4xl font-extrabold text-slate-900 leading-tight">
                        ¿Qué es realmente una <span class="text-orange-500">Red de Computadoras</span>?
                    </h2>
                    <p class="text-lg text-slate-600 leading-relaxed">
                        Es mucho más que cables y Wi-Fi. Es un <span class="highlight-text font-bold">sistema de comunicación</span> diseñado para compartir el recurso más valioso de nuestra era: <span class="font-bold">La Información</span>. Imagina que cada dispositivo es un ciudadano y la red es el lenguaje que les permite colaborar.
                    </p>
                    <div class="p-6 bg-gradient-to-r from-orange-50 to-red-50 border-l-8 border-orange-500 rounded-xl">
                        <p class="text-orange-900 font-bold italic">
                            "Sin redes, no habría TikTok, no habría Instagram, ni podrías jugar online con tus amigos."
                        </p>
                    </div>
                </div>
                
                <!-- Espacio de Retroalimentación Interactiva -->
                <div class="feedback-card p-10 rounded-[3rem] shadow-xl border-t-8 border-t-orange-400">
                    <div class="flex items-center gap-4 mb-6">
                        <div class="bg-orange-500 text-white p-3 rounded-full shadow-lg shadow-orange-200">
                            <i class="fas fa-brain fa-lg"></i>
                        </div>
                        <h3 class="text-2xl font-black text-slate-800 tracking-tight">Zona de Reflexión</h3>
                    </div>
                    <div class="space-y-6">
                        <div class="p-4 bg-slate-50 rounded-2xl">
                            <label class="block text-sm font-bold text-slate-500 mb-2 uppercase tracking-widest">Reto Mental:</label>
                            <p class="text-slate-800 font-semibold leading-snug">
                                Si mañana despertaras y no existieran las redes, ¿cuál sería la tarea cotidiana que más te costaría realizar?
                            </p>
                        </div>
                        <div class="p-4 bg-orange-50 rounded-2xl border border-orange-100">
                            <p class="text-sm text-orange-700 italic">
                                💡 <span class="font-bold">Tip:</span> Piensa en servicios como el GPS, la banca móvil o las notas digitales de tu escuela.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Sección 02: Historia -->
        <section id="historia" class="scroll-mt-28">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-16 text-center">Viaje en el Tiempo: <span class="text-red-500">De ARPANET a la IA</span></h2>
            
            <div class="max-w-4xl mx-auto relative space-y-12 pl-16 md:pl-24">
                <div class="timeline-line"></div>
                
                <!-- 1969 -->
                <div class="relative group">
                    <div class="absolute -left-[66px] md:-left-[82px] top-0 w-12 h-12 bg-white border-4 border-orange-500 rounded-full flex items-center justify-center text-orange-600 font-bold z-10 transition group-hover:scale-125 group-hover:bg-orange-500 group-hover:text-white shadow-lg">
                        <i class="fas fa-rocket text-sm"></i>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100 group-hover:border-orange-200 transition">
                        <span class="text-orange-500 font-black text-xl">1969</span>
                        <h4 class="font-bold text-xl text-slate-800 mb-2">El Big Bang: ARPANET</h4>
                        <p class="text-slate-600">Nace el concepto de enviar datos en "paquetes" pequeños. Fue un proyecto militar y científico.</p>
                    </div>
                </div>

                <!-- 1983 -->
                <div class="relative group">
                    <div class="absolute -left-[66px] md:-left-[82px] top-0 w-12 h-12 bg-white border-4 border-red-500 rounded-full flex items-center justify-center text-red-600 font-bold z-10 transition group-hover:scale-125 group-hover:bg-red-500 group-hover:text-white shadow-lg">
                        <i class="fas fa-language text-sm"></i>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100 group-hover:border-red-200 transition">
                        <span class="text-red-500 font-black text-xl">1983</span>
                        <h4 class="font-bold text-xl text-slate-800 mb-2">Protocolo TCP/IP</h4>
                        <p class="text-slate-600">Se crea el "idioma universal" para que todas las computadoras del mundo se entiendan.</p>
                    </div>
                </div>

                <!-- 2007 -->
                <div class="relative group">
                    <div class="absolute -left-[66px] md:-left-[82px] top-0 w-12 h-12 bg-white border-4 border-pink-500 rounded-full flex items-center justify-center text-pink-600 font-bold z-10 transition group-hover:scale-125 group-hover:bg-pink-500 group-hover:text-white shadow-lg">
                        <i class="fas fa-mobile-alt text-sm"></i>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100 group-hover:border-pink-200 transition">
                        <span class="text-pink-500 font-black text-xl">2007</span>
                        <h4 class="font-bold text-xl text-slate-800 mb-2">Redes en tu bolsillo</h4>
                        <p class="text-slate-600">Con el iPhone y los smartphones, la red deja de estar pegada a un escritorio y se vuelve móvil.</p>
                    </div>
                </div>
            </div>

            <!-- Feedback Historia -->
            <div class="mt-16 p-8 bg-gradient-to-r from-slate-900 to-slate-800 text-white rounded-[3rem] shadow-2xl relative overflow-hidden">
                <div class="absolute top-0 right-0 p-10 opacity-10"><i class="fas fa-history fa-8x"></i></div>
                <h4 class="text-2xl font-bold mb-6 text-yellow-400">🔥 Desafío Cronológico</h4>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 relative z-10">
                    <p class="text-slate-300">Entrevistaste a tus padres y te dijeron que en su juventud "no había Internet en las casas". ¿Cómo crees que ha cambiado la educación en el Colegio Tomás Guardia desde entonces?</p>
                    <div class="space-y-4">
                        <div class="flex items-start gap-4">
                            <div class="w-8 h-8 rounded-full bg-white/10 flex-shrink-0 flex items-center justify-center text-xs">A</div>
                            <p class="text-sm">¿Cómo enviaban sus tareas antes de Google Classroom?</p>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-8 h-8 rounded-full bg-white/10 flex-shrink-0 flex items-center justify-center text-xs">B</div>
                            <p class="text-sm">¿Qué tipo de red crees que se usaba en las oficinas panameñas en los 90?</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Sección 03: Componentes (Hardware) -->
        <section id="componentes" class="scroll-mt-28">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-12">Los Guerreros del <span class="text-orange-500">Hardware</span></h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Tarjeta Switch -->
                <div class="p-8 bg-white border-2 border-slate-100 rounded-[2.5rem] card-hover relative overflow-hidden group">
                    <div class="w-16 h-16 bg-blue-100 text-blue-600 rounded-2xl flex items-center justify-center mb-6 text-3xl group-hover:bg-blue-600 group-hover:text-white transition-colors duration-300">
                        <i class="fas fa-project-diagram"></i>
                    </div>
                    <h3 class="font-black text-2xl mb-3">El Switch</h3>
                    <p class="text-slate-500 leading-relaxed mb-6">El cerebro local. Sabe exactamente a quién entregarle cada paquete de datos sin causar caos.</p>
                    <div class="text-xs font-bold uppercase tracking-widest text-blue-600 bg-blue-50 py-2 px-4 rounded-full inline-block">Nivel 2: Enlace</div>
                </div>

                <!-- Tarjeta Router -->
                <div class="p-8 bg-white border-2 border-slate-100 rounded-[2.5rem] card-hover relative overflow-hidden group">
                    <div class="w-16 h-16 bg-red-100 text-red-600 rounded-2xl flex items-center justify-center mb-6 text-3xl group-hover:bg-red-600 group-hover:text-white transition-colors duration-300">
                        <i class="fas fa-route"></i>
                    </div>
                    <h3 class="font-black text-2xl mb-3">El Router</h3>
                    <p class="text-slate-500 leading-relaxed mb-6">El guía turístico. Conecta tu red interna con la inmensa selva de Internet.</p>
                    <div class="text-xs font-bold uppercase tracking-widest text-red-600 bg-red-50 py-2 px-4 rounded-full inline-block">Nivel 3: Red</div>
                </div>

                <!-- Tarjeta Punto de Acceso -->
                <div class="p-8 bg-white border-2 border-slate-100 rounded-[2.5rem] card-hover relative overflow-hidden group">
                    <div class="w-16 h-16 bg-orange-100 text-orange-600 rounded-2xl flex items-center justify-center mb-6 text-3xl group-hover:bg-orange-600 group-hover:text-white transition-colors duration-300">
                        <i class="fas fa-wifi"></i>
                    </div>
                    <h3 class="font-black text-2xl mb-3">Access Point</h3>
                    <p class="text-slate-500 leading-relaxed mb-6">El liberador de cables. Convierte la señal física en ondas para que te muevas libre.</p>
                    <div class="text-xs font-bold uppercase tracking-widest text-orange-600 bg-orange-50 py-2 px-4 rounded-full inline-block">Capa Física</div>
                </div>
            </div>
            
            <!-- Feedback Hardware -->
            <div class="mt-12 p-8 border-4 border-dashed border-slate-200 rounded-[3rem] text-center">
                <h5 class="text-xl font-bold text-slate-800 mb-4">🔍 Actividad de Inspección en Clase</h5>
                <p class="text-slate-600 max-w-2xl mx-auto">
                    Abre la configuración de red de tu smartphone. Encuentra la <span class="font-bold">Puerta de enlace predeterminada</span>. 
                    Ese número es la dirección de tu <span class="text-red-500 font-bold">Router</span>. ¿Sabrías explicar por qué todos los dispositivos necesitan la misma puerta?
                </p>
            </div>
        </section>

        <!-- Sección 04: Tipos de Redes -->
        <section id="tipos" class="scroll-mt-28">
            <h2 class="text-4xl font-extrabold text-slate-900 mb-12">Escalando la Conectividad</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
                <!-- PAN/LAN -->
                <div class="bg-orange-50 p-8 rounded-[3rem] border border-orange-100">
                    <h4 class="text-2xl font-black text-orange-700 mb-4">Pequeña Escala (PAN/LAN)</h4>
                    <p class="text-slate-700 mb-6 font-medium leading-relaxed">
                        Desde tu reloj inteligente hasta el laboratorio de informática. Son redes bajo tu control absoluto, rápidas y seguras.
                    </p>
                    <div class="bg-white p-4 rounded-2xl shadow-sm space-y-3">
                        <div class="flex justify-between items-center text-sm font-bold text-slate-600">
                            <span>Bluetooth (PAN)</span>
                            <span class="text-orange-500">10 metros</span>
                        </div>
                        <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                            <div class="bg-orange-400 h-full w-[10%]"></div>
                        </div>
                        <div class="flex justify-between items-center text-sm font-bold text-slate-600">
                            <span>Wi-Fi Laboratorio (LAN)</span>
                            <span class="text-orange-500">100 metros</span>
                        </div>
                        <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                            <div class="bg-orange-500 h-full w-[40%]"></div>
                        </div>
                    </div>
                </div>

                <!-- WAN -->
                <div class="bg-red-50 p-8 rounded-[3rem] border border-red-100">
                    <h4 class="text-2xl font-black text-red-700 mb-4">Gran Escala (WAN/Global)</h4>
                    <p class="text-slate-700 mb-6 font-medium leading-relaxed">
                        Conecta países y continentes. Es el sistema circulatorio del mundo. Panamá es un punto clave aquí por su posición geográfica.
                    </p>
                    <div class="grid grid-cols-2 gap-4">
                        <div class="p-4 bg-white rounded-2xl text-center shadow-sm">
                            <i class="fas fa-water text-red-500 mb-2"></i>
                            <p class="text-xs font-black text-slate-500">Cables Submarinos</p>
                        </div>
                        <div class="p-4 bg-white rounded-2xl text-center shadow-sm">
                            <i class="fas fa-satellite text-red-500 mb-2"></i>
                            <p class="text-xs font-black text-slate-500">Starlink / Satélites</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Sección 05: Panamá (Cierre Impactante) -->
        <section id="panama" class="scroll-mt-28 bg-gradient-to-br from-red-600 to-orange-500 p-12 rounded-[4rem] text-white shadow-2xl relative overflow-hidden">
            <div class="absolute top-0 right-0 w-64 h-64 bg-white/10 rounded-full blur-3xl -mr-20 -mt-20"></div>
            
            <div class="relative z-10">
                <h2 class="text-4xl font-black mb-8">Panamá: El Corazón de los Datos</h2>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                    <div>
                        <p class="text-xl text-white/90 leading-relaxed mb-8 font-medium">
                            ¿Sabías que Panamá es un <span class="text-yellow-300 font-black">Digital Hub</span>? Por debajo de nuestras costas pasan los cables de fibra óptica más importantes que conectan a Sudamérica con Norteamérica y Europa.
                        </p>
                        <ul class="space-y-4">
                            <li class="flex items-center gap-4 bg-white/10 p-4 rounded-2xl backdrop-blur-sm border border-white/20">
                                <i class="fas fa-check-circle text-yellow-300"></i>
                                <span>7 Cables Submarinos internacionales aterrizan aquí.</span>
                            </li>
                            <li class="flex items-center gap-4 bg-white/10 p-4 rounded-2xl backdrop-blur-sm border border-white/20">
                                <i class="fas fa-bolt text-yellow-300"></i>
                                <span>Contamos con el IXP nacional (Intercambio de tráfico).</span>
                            </li>
                        </ul>
                    </div>
                    
                    <div class="bg-white/10 p-8 rounded-[3rem] border border-white/30 backdrop-blur-md">
                        <h4 class="text-2xl font-bold mb-4 text-yellow-300 italic underline">Pregunta de Debate Final</h4>
                        <p class="text-white mb-6">
                            "Si Panamá perdiera su conectividad internacional mañana, ¿crees que el Canal de Panamá podría seguir operando normalmente?"
                        </p>
                        <div class="p-4 bg-white text-orange-600 font-black text-center rounded-2xl text-sm">
                            ANOTA TUS ARGUMENTOS PARA LA SIGUIENTE CLASE
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-slate-950 text-white py-20 px-6 border-t border-white/5">
        <div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-12">
            <div class="space-y-6">
                <p class="font-black text-3xl text-orange-500">C.I.T.G. 🎓</p>
                <p class="text-slate-400 text-sm max-w-xs font-medium">
                    Impulsando el talento tecnológico en La Chorrera. Departamento de Informática.
                </p>
                <div class="flex gap-4">
                    <a href="#" class="w-12 h-12 bg-white/5 rounded-2xl flex items-center justify-center hover:bg-orange-500 transition-all shadow-lg"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="w-12 h-12 bg-white/5 rounded-2xl flex items-center justify-center hover:bg-orange-500 transition-all shadow-lg"><i class="fab fa-facebook"></i></a>
                </div>
            </div>
            <div class="space-y-6 md:text-right">
                <p class="text-xs text-slate-500 uppercase tracking-[0.3em] font-black">Guía Interactiva 2026</p>
                <p class="text-2xl font-bold">Profa. Rosa Robles Pino</p>
                <div class="inline-block py-2 px-6 bg-green-500/10 text-green-400 border border-green-500/20 rounded-full font-bold text-xs uppercase tracking-widest">
                    Estado: Actualizada
                </div>
            </div>
        </div>
        <div class="max-w-6xl mx-auto mt-20 pt-8 border-t border-white/5 text-center text-slate-600 text-xs">
            © 2026 Colegio Ingeniero Tomás Guardia. Diseñado para el éxito del estudiante panameño.
        </div>
    </footer>

</body>
</html>
