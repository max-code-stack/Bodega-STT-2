[index.html.html](https://github.com/user-attachments/files/25182629/index.html.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vorwerk Master - QR & Multi-List</title>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        body {
            background: #f0f4f8 url('https://www.vorwerk.cl/wp-content/uploads/2021/05/logo-vorwerk.png') no-repeat center fixed;
            background-size: 20%; background-blend-mode: soft-light;
        }
        .glass { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(10px); }
        .tab-active { border-bottom: 4px solid #007a33; color: #007a33; font-weight: bold; background: #f0fdf4; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
    </style>
</head>
<body class="p-2 md:p-6 pb-24">

<div id="app" class="max-w-2xl mx-auto">
    <header class="glass p-4 rounded-2xl shadow-xl mb-4 flex justify-between items-center border-b-4 border-[#007a33]">
        <div class="flex items-center gap-2">
            <img src="https://www.vorwerk.cl/wp-content/uploads/2021/05/logo-vorwerk.png" class="h-10">
            <h1 class="text-lg font-black text-gray-800 tracking-tighter">VORWERK SYSTEM</h1>
        </div>
        <button @click="crearNuevaLista" class="bg-[#007a33] text-white px-4 py-2 rounded-full text-xs font-bold hover:scale-105 transition">+ Nueva Lista</button>
    </header>

    <div class="flex gap-2 overflow-x-auto mb-4 pb-2 no-scrollbar">
        <div v-for="(lista, index) in todasLasListas" :key="index" class="relative group">
            <button @click="listaActivaIndex = index"
                :class="['px-5 py-2 rounded-xl glass shadow-sm transition flex items-center gap-2', listaActivaIndex === index ? 'ring-2 ring-[#007a33] bg-white text-[#007a33] font-bold' : 'text-gray-500']">
                📂 {{ lista.nombre }}
                <span @click.stop="borrarLista(index)" class="text-red-300 hover:text-red-600 font-bold ml-1">×</span>
            </button>
        </div>
    </div>

    <nav class="flex glass rounded-2xl mb-6 shadow-lg overflow-hidden border border-gray-100">
        <button @click="vista = 'productos'" :class="['flex-1 py-4 text-xs font-bold', vista === 'productos' ? 'tab-active' : '']">PRODUCTOS</button>
        <button @click="vista = 'carrito'" :class="['flex-1 py-4 text-xs font-bold relative', vista === 'carrito' ? 'tab-active' : '']">
            CARRITO <span v-if="carrito.length" class="absolute top-2 right-2 bg-red-600 text-white text-[9px] px-1.5 rounded-full pulse">{{ carrito.length }}</span>
        </button>
        <button @click="vista = 'tecnicos'" :class="['flex-1 py-4 text-xs font-bold', vista === 'tecnicos' ? 'tab-active' : '']">TÉCNICOS</button>
        <button @click="vista = 'bitacora'" :class="['flex-1 py-4 text-xs font-bold', vista === 'bitacora' ? 'tab-active' : '']">HISTORIAL</button>
    </nav>

    <div v-if="vista === 'productos'" class="space-y-4">
        <div class="glass p-4 rounded-2xl shadow border-l-4 border-green-600">
            <h3 class="text-xs font-bold text-gray-400 mb-3 uppercase tracking-widest">Añadir a: {{ listaActual.nombre }}</h3>
            <input v-model="nuevoP.nombre" placeholder="Nombre del Producto" class="w-full mb-2 p-3 border rounded-xl bg-gray-50">
            <div class="flex gap-2 mb-3">
                <input v-model="nuevoP.linkN" placeholder="Nombre Link" class="flex-1 p-3 border rounded-xl text-sm bg-gray-50">
                <input v-model="nuevoP.linkU" placeholder="URL Web" class="flex-1 p-3 border rounded-xl text-sm bg-gray-50">
            </div>
            <button @click="añadirProducto" class="w-full bg-gray-800 text-white py-3 rounded-xl font-bold">GUARDAR EN LISTA</button>
        </div>

        <div v-for="p in listaActual.items" :key="p.id" class="glass p-4 rounded-2xl shadow flex items-center justify-between gap-4">
            <div class="flex-1">
                <p class="font-bold text-gray-800">{{ p.nombre }}</p>
                <a :href="p.linkU" target="_blank" class="text-blue-500 text-[10px] uppercase font-bold tracking-tighter">{{ p.linkN || 'Ver Link' }}</a>
            </div>
            <div class="flex items-center gap-2">
                <input type="number" v-model.number="p.tempCant" class="w-12 p-2 border rounded-lg text-center font-bold" min="1">
                <button v-if="!p.esperando" @click="iniciarEspera(p)" class="bg-green-100 text-green-700 px-4 py-2 rounded-xl font-bold text-sm">Añadir</button>
                <button v-else @click="p.esperando = false" class="bg-red-500 text-white px-3 py-2 rounded-xl text-[10px] animate-pulse">CANCELAR ({{ p.timer }}s)</button>
            </div>
            <button @click="eliminarP(p.id)" class="text-gray-300 hover:text-red-500">🗑️</button>
        </div>
    </div>

    <div v-if="vista === 'carrito'" class="space-y-4 text-center">
        <div class="glass p-5 rounded-3xl shadow-xl border-t-8 border-blue-600 text-left">
            <label class="text-[10px] font-black text-gray-400 mb-2 block uppercase">Asignar Técnico Responsable</label>
            <div class="flex gap-2">
                <select v-model="tecnicoSeleccionado" :disabled="tecnicoBloqueado" class="flex-1 p-3 border rounded-xl bg-white shadow-inner font-bold text-gray-700">
                    <option value="">-- Seleccionar --</option>
                    <option v-for="t in listaTecnicos" :key="t.id" :value="t.nombre">{{ t.nombre }}</option>
                </select>
                <button v-if="!tecnicoBloqueado && tecnicoSeleccionado" @click="bloquearT" class="bg-blue-600 text-white px-6 rounded-xl font-bold">FIJAR</button>
                <button v-if="tecnicoBloqueado" @click="quitarT" class="bg-red-50 text-red-600 px-4 rounded-xl text-[10px] font-black border border-red-100">
                    {{ countdownT > 0 ? 'BLOQUEADO ' + countdownT + 's' : 'LIBERAR TÉCNICO' }}
                </button>
            </div>
        </div>

        <div v-for="(c, i) in carrito" :key="i" class="glass p-3 rounded-xl flex justify-between items-center bg-white/80 shadow-sm border border-gray-100">
            <div class="flex items-center gap-3">
                <span class="bg-green-700 text-white px-3 py-1 rounded-lg font-black text-sm">{{ c.cant }}</span>
                <div class="text-left">
                    <p class="font-bold text-gray-800 text-sm">{{ c.nombre }}</p>
                    <p class="text-[9px] text-gray-400 uppercase tracking-widest">{{ c.deLista }}</p>
                </div>
            </div>
            <button @click="quitarDelCarrito(i)" class="text-red-300 text-xl px-2">×</button>
        </div>

        <div v-if="carrito.length && tecnicoBloqueado" class="mt-6 p-6 glass rounded-3xl border-2 border-dashed border-gray-300 flex flex-col items-center">
            <button @click="generarQR" class="bg-black text-white px-8 py-4 rounded-2xl font-black mb-4 flex items-center gap-2">
                <span class="text-xl">📷</span> GENERAR QR DE PEDIDO
            </button>
            <div id="qrcode" class="p-4 bg-white rounded-xl shadow-lg mb-4"></div>
            <p v-if="qrGenerado" class="text-[10px] text-gray-500 italic">Escanear para ver detalles del pedido en otro móvil</p>
        </div>
    </div>

    <div v-if="vista === 'tecnicos'" class="space-y-4">
        <div class="glass p-4 rounded-2xl shadow">
            <h3 class="text-xs font-black text-gray-400 mb-3 uppercase">Registro de Técnicos</h3>
            <div class="flex gap-2">
                <input v-model="nuevoTecnicoNombre" placeholder="Nombre completo..." class="flex-1 p-3 border rounded-xl">
                <button @click="añadirTecnico" class="bg-blue-600 text-white px-6 rounded-xl font-bold">+</button>
            </div>
        </div>

        <div v-for="t in listaTecnicos" :key="t.id" class="glass p-4 rounded-2xl shadow flex justify-between items-center border-l-4 border-blue-400">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center font-bold">T</div>
                <p class="font-bold text-gray-700">{{ t.nombre }}</p>
            </div>
            <button @click="notificarTecnico(t.nombre)" class="bg-yellow-400 text-black px-4 py-2 rounded-xl text-[10px] font-black uppercase">Notificar</button>
        </div>
    </div>

    <div v-if="vista === 'bitacora'" class="glass p-4 rounded-2xl shadow max-h-[60vh] overflow-y-auto">
        <div v-for="l in logs" class="text-[10px] border-b border-gray-50 py-3 flex gap-3">
            <span class="text-gray-400 font-mono">{{ l.h }}</span>
            <span><b class="text-[#007a33] uppercase">{{ l.u }}:</b> {{ l.a }}</span>
        </div>
    </div>
</div>

<script>
const { createApp, ref, reactive, computed, watch } = Vue;

createApp({
    setup() {
        const vista = ref('productos');
        const listaActivaIndex = ref(0);
        const todasLasListas = ref(JSON.parse(localStorage.getItem('v3_listas')) || [{nombre: 'Pestañas', items: []}]);
        const listaTecnicos = ref(JSON.parse(localStorage.getItem('v3_tecnicos')) || []);
        const logs = ref(JSON.parse(localStorage.getItem('v3_logs')) || []);
        const carrito = ref(JSON.parse(localStorage.getItem('v3_cart')) || []);
        
        const tecnicoSeleccionado = ref('');
        const tecnicoBloqueado = ref(false);
        const countdownT = ref(0);
        const qrGenerado = ref(false);
        
        const nuevoP = reactive({ nombre: '', linkN: '', linkU: '' });
        const nuevoTecnicoNombre = ref('');

        const listaActual = computed(() => todasLasListas.value[listaActivaIndex.value]);

        const registrar = (a) => {
            logs.value.unshift({ h: new Date().toLocaleTimeString(), u: tecnicoSeleccionado.value || 'Admin', a });
        };

        const crearNuevaLista = () => {
            const n = prompt("Nombre del nuevo listado:");
            if(n) todasLasListas.value.push({ nombre: n, items: [] });
        };

        const añadirProducto = () => {
            if(!nuevoP.nombre) return;
            listaActual.value.items.push({ ...nuevoP, id: Date.now(), tempCant: 1, esperando: false, timer: 60 });
            registrar(`Agregó ${nuevoP.nombre} a ${listaActual.value.nombre}`);
            nuevoP.nombre = ''; nuevoP.linkN = ''; nuevoP.linkU = '';
        };

        const iniciarEspera = (p) => {
            p.esperando = true; p.timer = 60;
            const t = setInterval(() => {
                if(!p.esperando) { clearInterval(t); return; }
                p.timer--;
                if(p.timer <= 0) {
                    carrito.value.push({ nombre: p.nombre, cant: p.tempCant, deLista: listaActual.value.nombre });
                    p.esperando = false;
                    registrar(`Carrito: +${p.nombre} (x${p.tempCant})`);
                    alertarSeguridad();
                    clearInterval(t);
                }
            }, 1000);
        };

        const bloquearT = () => {
            tecnicoBloqueado.value = true;
            countdownT.value = 60;
            const t = setInterval(() => {
                if(countdownT.value > 0) countdownT.value--;
                else { alertarSeguridad(); clearInterval(t); }
            }, 1000);
            registrar(`Fijó técnico: ${tecnicoSeleccionado.value}`);
        };

        const generarQR = () => {
            const el = document.getElementById("qrcode");
            el.innerHTML = "";
            const datos = `PEDIDO VORWERK\nTecnico: ${tecnicoSeleccionado.value}\nItems:\n` + 
                          carrito.value.map(c => `- ${c.nombre} (x${c.cant})`).join('\n');
            new QRCode(el, { text: datos, width: 180, height: 180 });
            qrGenerado.value = true;
            registrar(`Generó QR de Pedido`);
        };

        const alertarSeguridad = () => {
            try { 
                window.navigator.vibrate(300); 
                const ctx = new AudioContext();
                const o = ctx.createOscillator();
                o.connect(ctx.destination);
                o.start(); o.stop(ctx.currentTime + 0.3);
            } catch(e) {}
        };

        const borrarLista = (i) => {
            if(confirm("¿Eliminar lista?")) todasLasListas.value.splice(i, 1);
        };

        const añadirTecnico = () => {
            if(nuevoTecnicoNombre.value) {
                listaTecnicos.value.push({ id: Date.now(), nombre: nuevoTecnicoNombre.value });
                nuevoTecnicoNombre.value = '';
            }
        };

        const quitarT = () => { if(countdownT.value <= 0) { tecnicoBloqueado.value = false; tecnicoSeleccionado.value = ''; qrGenerado.value = false; document.getElementById("qrcode").innerHTML = ""; } };
        const eliminarP = (id) => { listaActual.value.items = listaActual.value.items.filter(x => x.id !== id); };
        const quitarDelCarrito = (i) => carrito.value.splice(i, 1);
        const notificarTecnico = (n) => { alert(`Mensaje enviado a ${n}`); registrar(`Notificó a ${n}`); };

        watch([todasLasListas, listaTecnicos, carrito, logs], () => {
            localStorage.setItem('v3_listas', JSON.stringify(todasLasListas.value));
            localStorage.setItem('v3_tecnicos', JSON.stringify(listaTecnicos.value));
            localStorage.setItem('v3_cart', JSON.stringify(carrito.value));
            localStorage.setItem('v3_logs', JSON.stringify(logs.value));
        }, { deep: true });

        return {
            vista, listaActivaIndex, todasLasListas, listaActual, nuevoP, logs, 
            carrito, listaTecnicos, nuevoTecnicoNombre, tecnicoSeleccionado,
            tecnicoBloqueado, countdownT, qrGenerado,
            crearNuevaLista, borrarLista, añadirProducto, eliminarP, iniciarEspera,
            añadirTecnico, notificarTecnico, bloquearT, quitarT, quitarDelCarrito, generarQR
        }
    }
}).mount('#app')
</script>
</body>
</html>
