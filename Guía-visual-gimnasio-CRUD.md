<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gimnasio CRUD · Guía Visual para el Equipo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        .timeline-track {
            background: linear-gradient(90deg, #10b981 0%, #f59e0b 50%, #3b82f6 100%);
        }
    </style>
</head>
<body class="text-slate-800 antialiased selection:bg-indigo-100 selection:text-indigo-900">

    <!-- Navegación rápida superior -->
    <nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 font-extrabold text-lg text-slate-900">
                <span class="bg-indigo-600 text-white p-1.5 rounded-lg text-sm">🏋️‍♂️</span>
                <span>Gimnasio <span class="text-indigo-600">CRUD</span></span>
            </div>
            <div class="flex flex-wrap gap-2 text-xs sm:text-sm font-medium text-slate-600">
                <a href="#arquitectura" class="px-3 py-1.5 rounded-lg hover:bg-slate-100 transition">1. Arquitectura</a>
                <a href="#calendario" class="px-3 py-1.5 rounded-lg hover:bg-slate-100 transition">2. Línea de Tiempo</a>
                <a href="#bloques" class="px-3 py-1.5 rounded-lg hover:bg-slate-100 transition">3. Semanas y Glosario</a>
                <a href="#equipo" class="px-3 py-1.5 rounded-lg hover:bg-slate-100 transition">4. Equipo y Checklist</a>
            </div>
        </div>
    </nav>

    <!-- Cabecera Principal (Hero) -->
    <header class="bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900 text-white py-12 sm:py-16 px-4 relative overflow-hidden">
        <div class="max-w-5xl mx-auto relative z-10">
            <div class="flex flex-wrap gap-2 mb-4">
                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-indigo-500/20 text-indigo-300 border border-indigo-400/30">👥 4 Integrantes</span>
                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">🐍 Python + Django + Ninja</span>
                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-rose-500/20 text-rose-300 border border-rose-400/30">🏁 Entrega: 19 Dic 2026</span>
            </div>
            <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight mb-4">
                Mapa Visual del Proyecto <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-cyan-300">Gimnasio CRUD</span>
            </h1>
            <p class="text-slate-300 text-base sm:text-lg max-w-2xl leading-relaxed">
                ¡Hola equipo! 👋 Esta guía transforma nuestro plan técnico en dibujos, analogías cotidianas y una ruta visual para que los 4 entendamos exactamente qué vamos a construir y cuándo.
            </p>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 py-10 space-y-16">

        <!-- SECCIÓN 1: ARQUITECTURA CON DIBUJOS SVG -->
        <section id="arquitectura" class="scroll-mt-20">
            <div class="mb-6">
                <span class="text-xs font-bold uppercase tracking-wider text-indigo-600">Paso 1 · Entendiendo el Motor</span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">¿Cómo funciona nuestro sistema por dentro?</h2>
                <p class="text-slate-600 mt-1">No haremos pantallas visuales (Frontend), sino el <strong>cerebro invisible (Backend)</strong>. Imagina nuestro código como un restaurante:</p>
            </div>

            <!-- Diagrama Visual Tipo Restaurante -->
            <div class="bg-white rounded-2xl p-6 sm:p-8 shadow-sm border border-slate-200">
                <div class="grid grid-cols-1 md:grid-cols-4 gap-4 items-center text-center">
                    
                    <!-- Caja 1: Cliente -->
                    <div class="p-4 rounded-xl bg-sky-50 border border-sky-200 flex flex-col items-center">
                        <svg class="w-16 h-16 mb-3 text-sky-600" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5">
                            <rect x="12" y="14" width="40" height="28" rx="4" fill="#e0f2fe"/>
                            <path d="M8 46h48" stroke-linecap="round"/>
                            <circle cx="32" cy="28" r="5" fill="#0284c7"/>
                        </svg>
                        <h3 class="font-bold text-slate-900">1. El Exterior</h3>
                        <p class="text-xs text-slate-600 mt-1">App móvil, web o Swagger pidiendo datos (ej. <em>"Dame la ficha del socio"</em>).</p>
                    </div>

                    <!-- Caja 2: Django Ninja -->
                    <div class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 flex flex-col items-center relative">
                        <svg class="w-16 h-16 mb-3 text-emerald-600" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5">
                            <circle cx="32" cy="32" r="20" fill="#d1fae5"/>
                            <path d="M22 30h20M26 30v4M38 30v4" stroke-linecap="round"/>
                            <path d="M12 26l8 4M52 26l-8 4" stroke-linecap="round"/>
                        </svg>
                        <h3 class="font-bold text-slate-900">2. Django Ninja</h3>
                        <span class="text-[11px] font-semibold bg-emerald-200 text-emerald-900 px-2 py-0.5 rounded-full my-1">El Camarero / Aduana</span>
                        <p class="text-xs text-slate-600">Recibe la petición, revisa que los datos estén bien escritos y traduce el mensaje.</p>
                    </div>

                    <!-- Caja 3: Python + Django -->
                    <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 flex flex-col items-center">
                        <svg class="w-16 h-16 mb-3 text-amber-600" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5">
                            <circle cx="32" cy="32" r="14" fill="#fef3c7"/>
                            <path d="M32 10v6M32 48v6M10 32h6M48 32h6M16.5 16.5l4.2 4.2M43.3 43.3l4.2 4.2M47.5 16.5l-4.2 4.2M20.7 43.3l-4.2 4.2" stroke-linecap="round"/>
                        </svg>
                        <h3 class="font-bold text-slate-900">3. Python + Django</h3>
                        <span class="text-[11px] font-semibold bg-amber-200 text-amber-900 px-2 py-0.5 rounded-full my-1">El Cocinero / Lógica</span>
                        <p class="text-xs text-slate-600">Aplica las reglas del gimnasio (ej. calcular fechas de cuota o comprobar pagos).</p>
                    </div>

                    <!-- Caja 4: Base de Datos -->
                    <div class="p-4 rounded-xl bg-purple-50 border border-purple-200 flex flex-col items-center">
                        <svg class="w-16 h-16 mb-3 text-purple-600" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5">
                            <ellipse cx="32" cy="18" rx="18" ry="7" fill="#f3e8ff"/>
                            <path d="M14 18v14c0 3.8 8 7 18 7s18-3.2 18-7V18"/>
                            <path d="M14 32v14c0 3.8 8 7 18 7s18-3.2 18-7V32"/>
                        </svg>
                        <h3 class="font-bold text-slate-900">4. Base de Datos</h3>
                        <span class="text-[11px] font-semibold bg-purple-200 text-purple-900 px-2 py-0.5 rounded-full my-1">La Despensa</span>
                        <p class="text-xs text-slate-600">El archivador digital donde se guardan de forma segura todas las tablas.</p>
                    </div>
                </div>

                <!-- Mini Glosario de Arquitectura -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mt-6 pt-6 border-t border-slate-100">
                    <div class="bg-slate-50 p-3.5 rounded-xl">
                        <span class="font-bold text-indigo-700 text-sm">🔤 ¿Qué es CRUD?</span>
                        <p class="text-xs text-slate-600 mt-1">Son las 4 operaciones básicas: <strong>C</strong>rear un socio, <strong>R</strong>ead (Leer su ficha), <strong>U</strong>pdate (Actualizar teléfono) y <strong>D</strong>elete (Dar de baja).</p>
                    </div>
                    <div class="bg-slate-50 p-3.5 rounded-xl">
                        <span class="font-bold text-indigo-700 text-sm">🔌 ¿Qué es una API?</span>
                        <p class="text-xs text-slate-600 mt-1">El "menú" oficial de nuestro programa. Permite que otras apps hablen con nuestro gimnasio de forma segura.</p>
                    </div>
                    <div class="bg-slate-50 p-3.5 rounded-xl">
                        <span class="font-bold text-indigo-700 text-sm">🎯 ¿Qué es un Endpoint?</span>
                        <p class="text-xs text-slate-600 mt-1">Cada dirección URL concreta de la API. Ejemplo: <code class="bg-white px-1 py-0.5 rounded border text-pink-600">POST /api/socios</code> sirve para crear un cliente.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECCIÓN 2: CALENDARIO COMO OBJETO FÍSICO / LÍNEA DE TIEMPO -->
        <section id="calendario" class="scroll-mt-20">
            <div class="mb-6">
                <span class="text-xs font-bold uppercase tracking-wider text-emerald-600">Paso 2 · Nuestro Calendario Real</span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Línea de Tiempo: 8 Días Efectivos de Trabajo</h2>
                <p class="text-slate-600 mt-1">Hemos descontado los viernes, festivos y eventos para tener un mapa realista hasta el 19 de diciembre.</p>
            </div>

            <!-- Objeto Línea de Tiempo Visual -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-md border border-slate-200 overflow-hidden">
                
                <!-- Barra de progreso superior decorativa -->
                <div class="hidden lg:flex items-center justify-between mb-6 px-4">
                    <div class="flex items-center gap-2">
                        <span class="w-4 h-4 rounded-full bg-slate-800 inline-block"></span>
                        <span class="text-xs font-bold text-slate-700">26 Nov · Inicio</span>
                    </div>
                    <div class="flex-1 h-2 mx-4 rounded-full timeline-track opacity-80"></div>
                    <div class="flex items-center gap-2">
                        <span class="text-xs font-bold text-rose-600">19 Dic · Entrega 🚀</span>
                        <span class="w-4 h-4 rounded-full bg-rose-600 inline-block animate-pulse"></span>
                    </div>
                </div>

                <!-- Tarjetas cronológicas conectadas como estaciones de metro -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
                    
                    <!-- Estación 1: Semana 1 -->
                    <div class="relative rounded-2xl bg-emerald-50/70 border-2 border-emerald-400 p-5 flex flex-col justify-between shadow-sm">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="bg-emerald-600 text-white text-xs font-bold px-2.5 py-1 rounded-lg">SEMANA 1</span>
                                <span class="text-xs font-bold text-emerald-800">4 días útiles</span>
                            </div>
                            <h3 class="font-extrabold text-slate-900 text-lg">30 Nov – 3 Dic</h3>
                            <p class="text-xs font-semibold text-emerald-700 mb-3">Cimientos y Gestión de Socios</p>
                            <ul class="text-xs text-slate-700 space-y-2">
                                <li class="flex items-start gap-1.5"><span>🛠️</span> <span>Setup Django, Ninja, Git y <code>.env</code></span></li>
                                <li class="flex items-start gap-1.5"><span>🗄️</span> <span>Crear 5 tablas y migraciones</span></li>
                                <li class="flex items-start gap-1.5"><span>🏢</span> <span>Sedes y Planes de Cuota (US-01, 02)</span></li>
                                <li class="flex items-start gap-1.5"><span>🪪</span> <span>CRUD completo de Socios (US-03 a 06)</span></li>
                            </ul>
                        </div>
                        <div class="mt-4 pt-3 border-t border-emerald-200/80 text-[11px] text-slate-500 flex items-center gap-1">
                            <span>⏸️</span> <span><strong>4 al 8 Dic:</strong> Viernes, finde y festivos.</span>
                        </div>
                    </div>

                    <!-- Estación 2: Semana 2 -->
                    <div class="relative rounded-2xl bg-amber-50/70 border-2 border-amber-400 p-5 flex flex-col justify-between shadow-sm">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="bg-amber-500 text-white text-xs font-bold px-2.5 py-1 rounded-lg">SEMANA 2</span>
                                <span class="text-xs font-bold text-amber-800">2 días útiles</span>
                            </div>
                            <h3 class="font-extrabold text-slate-900 text-lg">9 – 10 Dic</h3>
                            <p class="text-xs font-semibold text-amber-700 mb-3">Contrataciones y Pagos</p>
                            <ul class="text-xs text-slate-700 space-y-2">
                                <li class="flex items-start gap-1.5"><span>📝</span> <span>Asignar planes a socios (US-07)</span></li>
                                <li class="flex items-start gap-1.5"><span>💳</span> <span>Registrar cobros y activar cuotas (US-08)</span></li>
                                <li class="flex items-start gap-1.5"><span>📊</span> <span>Historial y estados (US-09, 10)</span></li>
                                <li class="flex items-start gap-1.5"><span>🚫</span> <span>Cancelaciones y bajas sin borrar historial (US-21, 22)</span></li>
                            </ul>
                        </div>
                        <div class="mt-4 pt-3 border-t border-amber-200/80 text-[11px] text-slate-500 flex items-center gap-1">
                            <span>⏸️</span> <span><strong>11 al 13 Dic:</strong> Viernes y finde.</span>
                        </div>
                    </div>

                    <!-- Estación 3: Semana 3 -->
                    <div class="relative rounded-2xl bg-blue-50/70 border-2 border-blue-400 p-5 flex flex-col justify-between shadow-sm">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="bg-blue-600 text-white text-xs font-bold px-2.5 py-1 rounded-lg">SEMANA 3</span>
                                <span class="text-xs font-bold text-blue-800">2 días útiles</span>
                            </div>
                            <h3 class="font-extrabold text-slate-900 text-lg">14 y 16 Dic</h3>
                            <p class="text-xs font-semibold text-blue-700 mb-3">Calidad, Integración y Cierre</p>
                            <ul class="text-xs text-slate-700 space-y-2">
                                <li class="flex items-start gap-1.5"><span>🔍</span> <span>Filtros avanzados y Paginación</span></li>
                                <li class="flex items-start gap-1.5"><span>📥</span> <span>Exportar listados a Excel (CSV)</span></li>
                                <li class="flex items-start gap-1.5"><span>🧪</span> <span>Tests automáticos y Errores HTTP</span></li>
                                <li class="flex items-start gap-1.5"><span>📘</span> <span>Swagger, Merge final y README</span></li>
                            </ul>
                        </div>
                        <div class="mt-4 pt-3 border-t border-blue-200/80 text-[11px] text-slate-500 flex items-center gap-1">
                            <span>🏢</span> <span><strong>15 Dic:</strong> Pausa por evento presencial.</span>
                        </div>
                    </div>

                    <!-- Estación 4: Meta Final -->
                    <div class="relative rounded-2xl bg-gradient-to-br from-rose-500 to-indigo-600 text-white p-5 flex flex-col justify-between shadow-md">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="bg-white/20 text-white text-xs font-bold px-2.5 py-1 rounded-lg">META FINAL</span>
                                <span class="text-xl">🏆</span>
                            </div>
                            <h3 class="font-extrabold text-xl">19 Diciembre</h3>
                            <p class="text-xs text-rose-100 font-medium mb-3">¡Entrega Oficial del Proyecto!</p>
                            <p class="text-xs text-white/90 leading-relaxed">
                                El código queda congelado el <strong>16 de diciembre</strong>. Los días 17 y 18 son de margen (presentación de otro proyecto y viernes).
                            </p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-white/20 text-[11px] text-rose-100">
                            💡 <strong>Nota Scrum:</strong> Al tener bloques de 4, 2 y 2 días, acordaremos si usamos Sprints fijos.
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- SECCIÓN 3: GLOSARIO VISUAL DE CONCEPTOS TÉCNICOS -->
        <section id="bloques" class="scroll-mt-20">
            <div class="mb-6">
                <span class="text-xs font-bold uppercase tracking-wider text-amber-600">Paso 3 · Diccionario para el Equipo</span>
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">¿Qué significa cada palabra técnica?</h2>
                <p class="text-slate-600 mt-1">Explicación visual de todas las herramientas y conceptos que mencionaremos en nuestras reuniones.</p>
            </div>

            <!-- Subsección A: Archivos de Configuración -->
            <h3 class="text-lg font-bold text-slate-800 mb-3 flex items-center gap-2">
                <span class="bg-emerald-100 text-emerald-700 p-1.5 rounded-lg text-sm">📁</span> Archivos de Configuración (Semana 1)
            </h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <div class="flex items-center gap-3 mb-2">
                        <span class="text-2xl">🛒</span>
                        <code class="text-sm font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded">requirements.txt</code>
                    </div>
                    <p class="text-xs font-semibold text-slate-900 mb-1">La lista de la compra</p>
                    <p class="text-xs text-slate-600">Archivo que enumera las librerías de Python instaladas. Permite que los 4 instalemos exactamente lo mismo con un solo comando.</p>
                </div>

                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <div class="flex items-center gap-3 mb-2">
                        <span class="text-2xl">🔐</span>
                        <code class="text-sm font-bold text-amber-700 bg-amber-50 px-2 py-0.5 rounded">.env</code>
                    </div>
                    <p class="text-xs font-semibold text-slate-900 mb-1">La caja fuerte</p>
                    <p class="text-xs text-slate-600">Archivo privado en tu ordenador donde guardamos contraseñas de la base de datos y claves secretas para no escribirlas en el código.</p>
                </div>

                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <div class="flex items-center gap-3 mb-2">
                        <span class="text-2xl">🚫</span>
                        <code class="text-sm font-bold text-rose-700 bg-rose-50 px-2 py-0.5 rounded">.gitignore</code>
                    </div>
                    <p class="text-xs font-semibold text-slate-900 mb-1">El guardia de seguridad de GitHub</p>
                    <p class="text-xs text-slate-600">Lista de archivos que Git tiene prohibido subir a internet (como tu archivo <code>.env</code> o carpetas temporales).</p>
                </div>
            </div>

            <!-- Subsección B: Base de Datos y Esquemas -->
            <h3 class="text-lg font-bold text-slate-800 mb-3 flex items-center gap-2">
                <span class="bg-purple-100 text-purple-700 p-1.5 rounded-lg text-sm">🗄️</span> Base de Datos y Django (Semanas 1 y 2)
            </h3>
            <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm mb-8">
                <!-- Dibujo de las 5 tablas conectadas -->
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 mb-5">
                    <p class="text-xs font-bold text-center text-slate-500 uppercase tracking-wider mb-3">Nuestras 5 Tablas Conectadas (Motor BD pendiente de confirmar)</p>
                    <div class="flex flex-wrap justify-center items-center gap-3 text-xs font-bold">
                        <div class="bg-white border-2 border-indigo-400 text-indigo-900 px-4 py-2.5 rounded-xl shadow-xs">🏢 SEDE</div>
                        <span class="text-slate-400">➔</span>
                        <div class="bg-white border-2 border-emerald-400 text-emerald-900 px-4 py-2.5 rounded-xl shadow-xs">🏃‍♂️ SOCIO</div>
                        <span class="text-slate-400">➔</span>
                        <div class="bg-amber-100 border-2 border-amber-500 text-amber-950 px-4 py-2.5 rounded-xl shadow-xs">📄 CONTRATACIÓN</div>
                        <span class="text-slate-400">⬅</span>
                        <div class="bg-white border-2 border-cyan-400 text-cyan-900 px-4 py-2.5 rounded-xl shadow-xs">🏷️ PLAN_CUOTA</div>
                        <span class="text-slate-400">➔</span>
                        <div class="bg-white border-2 border-purple-400 text-purple-900 px-4 py-2.5 rounded-xl shadow-xs">💰 PAGO</div>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 text-xs">
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">🧱 Modelos (Models)</strong>
                        <span class="text-slate-600">Clases de Python que actúan como moldes para crear cada tabla y sus columnas en la base de datos.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">🔑 Clave Primaria (PK)</strong>
                        <span class="text-slate-600">El "DNI interno" único e irrepetible que identifica a cada fila (ej. Socio #1, Socio #2).</span>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">🔗 Clave Foránea (FK)</strong>
                        <span class="text-slate-600">El cable que une dos tablas. Por ejemplo, guardar el ID de la <code>SEDE</code> dentro de la ficha del <code>SOCIO</code>.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">🏗️ Migraciones (Migrations)</strong>
                        <span class="text-slate-600">Los "planos de obra". Comandos con los que Django crea o modifica las tablas reales en la base de datos.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">🛂 Esquemas (Schemas)</strong>
                        <span class="text-slate-600">Filtros de Django Ninja que definen qué datos exactos pedimos al usuario (Entrada) y qué le respondemos (Salida).</span>
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50">
                        <strong class="text-slate-900 block mb-1">👻 Borrado Lógico (Soft Delete)</strong>
                        <span class="text-slate-600">Nunca borramos un socio ni un pago de la BD. Solo marcamos su estado como <code>Cancelada</code> o <code>Baja</code> para no perder la contabilidad.</span>
                    </div>
                </div>
            </div>

            <!-- Subsección C: Calidad y Códigos HTTP -->
            <h3 class="text-lg font-bold text-slate-800 mb-3 flex items-center gap-2">
                <span class="bg-blue-100 text-blue-700 p-1.5 rounded-lg text-sm">🚦</span> Herramientas de Calidad y Códigos HTTP (Semana 3)
            </h3>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Tarjeta izquierda: Conceptos Semana 3 -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm space-y-3 text-xs">
                    <div class="p-3 rounded-xl bg-blue-50/60">
                        <strong class="text-blue-950 block mb-0.5">📑 Paginación</strong>
                        <span class="text-slate-600">Dividir resultados largos en páginas (ej. mostrar socios de 20 en 20) para no saturar el servidor si hay miles de clientes.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-blue-50/60">
                        <strong class="text-blue-950 block mb-0.5">📊 Exportación CSV</strong>
                        <span class="text-slate-600">Descargar los datos de socios o pagos en un archivo de texto separado por comas que se abre directamente en Excel.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-blue-50/60">
                        <strong class="text-blue-950 block mb-0.5">🤖 Tests Unitarios y de Integración</strong>
                        <span class="text-slate-600">Robots de prueba que verifican nuestro código. Los <em>unitarios</em> prueban piezas sueltas; los de <em>integración</em> prueban todo el flujo junto.</span>
                    </div>
                    <div class="p-3 rounded-xl bg-blue-50/60">
                        <strong class="text-blue-950 block mb-0.5">📖 Swagger / OpenAPI</strong>
                        <span class="text-slate-600">Manual web interactivo que Django Ninja crea automáticamente para probar nuestros endpoints con un clic.</span>
                    </div>
                </div>

                <!-- Tarjeta derecha: Semáforo HTTP -->
                <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <h4 class="font-bold text-slate-900 text-sm mb-3">🚦 Semáforo de Códigos HTTP (Respuestas de la API)</h4>
                    <div class="space-y-2 text-xs">
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-emerald-50 border border-emerald-200">
                            <div><span class="font-extrabold text-emerald-700">200 OK</span> · Todo perfecto</div>
                            <span class="text-slate-600">Consulta de socios exitosa.</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-emerald-50 border border-emerald-200">
                            <div><span class="font-extrabold text-emerald-700">201 Created</span> · Creado</div>
                            <span class="text-slate-600">Socio o pago registrado.</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-amber-50 border border-amber-200">
                            <div><span class="font-extrabold text-amber-700">400 Bad Request</span> · Error cliente</div>
                            <span class="text-slate-600">Falta un campo obligatorio.</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-amber-50 border border-amber-200">
                            <div><span class="font-extrabold text-amber-700">404 Not Found</span> · No existe</div>
                            <span class="text-slate-600">El DNI buscado no está en la BD.</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-orange-50 border border-orange-200">
                            <div><span class="font-extrabold text-orange-700">409 Conflict</span> · Duplicado</div>
                            <span class="text-slate-600">Intentas registrar un DNI repetido.</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-lg bg-rose-50 border border-rose-200">
                            <div><span class="font-extrabold text-rose-700">500 Server Error</span> · Fallo interno</div>
                            <span class="text-slate-600">Error inesperado en nuestro código.</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECCIÓN 4: EQUIPO Y CHECKLIST FINAL -->
        <section id="equipo" class="scroll-mt-20 grid grid-cols-1 lg:grid-cols-2 gap-8">
            
            <!-- Forma de trabajar los 4 -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
                <span class="text-xs font-bold uppercase tracking-wider text-indigo-600">Paso 4 · Organización</span>
                <h2 class="text-xl font-bold text-slate-900 mt-1 mb-4">🤝 Cómo trabajaremos los 4</h2>
                <div class="space-y-3 text-xs text-slate-700">
                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                        <strong class="text-slate-900 text-sm block mb-1">🎯 Dueños de principio a fin</strong>
                        Cada integrante asume sus Historias de Usuario (US) completas: crea el modelo, programa el endpoint, valida errores y escribe sus tests.
                    </div>
                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                        <strong class="text-slate-900 text-sm block mb-1">🌿 Git, Ramas y Pull Requests (PR)</strong>
                        Nadie sube código directo a la rama principal (<code>main</code>). Cada uno trabaja en su rama y abre un <em>Pull Request</em> para que otro compañero lo revise antes de unirlo.
                    </div>
                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                        <strong class="text-slate-900 text-sm block mb-1">👯 Pair Programming y Logging</strong>
                        Si alguien se atasca, dos compañeros programan juntos en la misma pantalla. Además, usaremos <em>Logging</em> (mensajes de registro en consola) para detectar fallos rápido.
                    </div>
                </div>
            </div>

            <!-- Checklist interactivo -->
            <div class="bg-slate-900 text-white p-6 rounded-2xl shadow-md">
                <span class="text-xs font-bold uppercase tracking-wider text-emerald-400">Meta del 16 de Diciembre</span>
                <h2 class="text-xl font-bold mt-1 mb-4">✅ Checklist de Proyecto Terminado</h2>
                <div class="space-y-2.5 text-xs">
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>El proyecto arranca limpio siguiendo el <code>README.md</code>.</span>
                    </label>
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>Las 5 tablas están creadas y relacionadas sin errores.</span>
                    </label>
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>Funcionan Sedes, Planes, Socios, Contrataciones y Pagos.</span>
                    </label>
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>Las bajas y cancelaciones conservan todo el historial.</span>
                    </label>
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>Filtros, paginación y exportación CSV operativos.</span>
                    </label>
                    <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                        <input type="checkbox" class="w-4 h-4 accent-emerald-500 rounded">
                        <span>Tests en verde, códigos HTTP claros y Swagger funcionando.</span>
                    </label>
                </div>
            </div>

        </section>

    </main>

    <footer class="text-center py-8 text-xs text-slate-400 border-t border-slate-200 mt-12">
        Documento de planificación técnica · Gimnasio CRUD · Factoría F5
    </footer>

</body>
</html>

