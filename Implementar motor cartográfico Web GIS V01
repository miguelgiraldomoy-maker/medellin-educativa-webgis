
// Medellín Educativa - Web GIS V01
// Inicialización del mapa

const mapa = L.map('map').setView([6.25, -75.58], 12);

// Mapa base de OpenStreetMap

L.tileLayer(
    'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
    {
        maxZoom: 19,
        attribution: '&copy; OpenStreetMap contributors'
    }
).addTo(mapa);

// Escala cartográfica

L.control.scale({
    imperial: false,
    position: 'bottomleft'
}).addTo(mapa);

// Grupos de capas

const comunas = L.featureGroup().addTo(mapa);
const principales = L.featureGroup().addTo(mapa);
const secundarias = L.featureGroup().addTo(mapa);

// Selector de capas

L.control.layers(null, {
    'Sedes principales': principales,
    'Sedes secundarias': secundarias,
    'Comunas y corregimientos': comunas
}).addTo(mapa);

// Variables de trabajo

let registros = [];

const buscador = document.getElementById('buscador');
const filtroComuna = document.getElementById('comuna');
const filtroTipo = document.getElementById('tipo');
const contador = document.getElementById('contador');
const resultados = document.getElementById('resultados');

// Normalizar texto para facilitar las búsquedas

function normalizar(texto) {
    return String(texto || '')
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .toLowerCase()
        .trim();
}

// Evitar interpretar atributos como código HTML

function seguro(valor) {
    const elemento = document.createElement('span');
    elemento.textContent = valor ?? 'No disponible';
    return elemento.innerHTML;
}

// Construir la ficha de cada sede

function ficha(p, lat, lon) {

    const enlace = 
        `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`;

    return `
        <strong>${seguro(p.nombre_est)}</strong>
        <hr>
        <b>Sede:</b> ${seguro(p.sede_educa)}<br>
        <b>Tipo:</b> ${seguro(p.tipo_sede)}<br>
        <b>Comuna:</b> ${seguro(p.nombre_com)}<br>
        <b>Barrio:</b> ${seguro(p.nombre_bar)}<br>
        <b>DANE:</b> ${seguro(p.codigo_dan)}<br>
        <hr>
        <a href="${enlace}" target="_blank"
           rel="noopener noreferrer">
            Cómo llegar — Google Maps
        </a>
    `;
}

// Representación de las sedes educativas

function crearPunto(feature) {

    const p = feature.properties;
    const [lon, lat] = feature.geometry.coordinates;

    const principal =
        normalizar(p.tipo_sede) === 'principal';

    const color = principal
        ? '#17634D'
        : '#C18D45';

    const marcador = L.circleMarker([lat, lon], {
        radius: principal ? 6 : 4,
        color: '#FFFFFF',
        weight: 1,
        fillColor: color,
        fillOpacity: 0.9
    });

    marcador.bindPopup(ficha(p, lat, lon));

    marcador.bindTooltip(
        seguro(p.etiqueta || p.sede_educa || p.nombre_est)
    );

    return marcador;
}

// Actualizar el mapa y los resultados

function actualizar() {

    principales.clearLayers();
    secundarias.clearLayers();
    resultados.replaceChildren();

    const consulta = normalizar(buscador.value);
    const territorio = filtroComuna.value;
    const tipo = filtroTipo.value;

    const filtrados = registros.filter(feature => {

        const p = feature.properties;

        const texto = normalizar([
            p.nombre_est,
            p.sede_educa,
            p.etiqueta,
            p.codigo_dan,
            p.nombre_bar
        ].join(' '));

        return texto.includes(consulta)
            && (!territorio || p.nombre_com === territorio)
            && (!tipo || normalizar(p.tipo_sede) === normalizar(tipo));
    });

    contador.textContent =
        `${filtrados.length} de ${registros.length} registros`;

    filtrados.forEach((feature, indice) => {

        const p = feature.properties;
        const marcador = crearPunto(feature);

        const grupo =
            normalizar(p.tipo_sede) === 'principal'
            ? principales : secundarias;

        grupo.addLayer(marcador);

        // Mostrar hasta 50 resultados en el panel

        if (indice < 50) {

            const elemento = document.createElement('div');

            elemento.className = 'resultado';
            elemento.tabIndex = 0;

            elemento.innerHTML = `
                <strong>
                    ${seguro(p.etiqueta || p.sede_educa || p.nombre_est)}
                </strong>
                <br>
                ${seguro(p.nombre_com)}
                · ${seguro(p.tipo_sede)}
            `;

            const localizar = () => {
                if (!mapa.hasLayer(grupo)) {
                    grupo.addTo(mapa);
                }
                mapa.setView(marcador.getLatLng(), 17);
                marcador.openPopup();
            };

            elemento.addEventListener('click', localizar);

            elemento.addEventListener('keydown', e => {
                if (e.key === 'Enter') localizar();
            });

            resultados.appendChild(elemento);
        }
    });

    if (filtrados.length > 50) {
        const aviso = document.createElement('p');
        aviso.textContent =
            'Se muestran los primeros 50 resultados. Usa los filtros para precisar la búsqueda.';
        resultados.appendChild(aviso);
    }
}

// Lectura de archivos GeoJSON

async function leerGeoJSON(ruta) {

    const respuesta = await fetch(ruta);

    if (!respuesta.ok) {
        throw new Error(`No se pudo cargar ${ruta}`);
    }

    return respuesta.json();
}

// Cargar información geográfica

async function iniciar() {

    try {

        const datosSedes =
            await leerGeoJSON('data/sedes.geojson');

        registros = datosSedes.features.filter(f =>
            f.geometry?.type === 'Point'
        );

        if (!registros.length) {
            throw new Error('No se encontraron puntos educativos.');
        }

        // Comprobar coordenadas geográficas

        const validas = registros.every(f => {
            const [lon, lat] = f.geometry.coordinates;
            return Number.isFinite(lon)
                && Number.isFinite(lat)
                && Math.abs(lon) <= 180
                && Math.abs(lat) <= 90;
        });

        if (!validas) {
            throw new Error(
                'Las sedes deben exportarse en EPSG:4326.'
            );
        }

        // Crear listado de comunas

        const territorios = [...new Set(
            registros.map(f => f.properties.nombre_com)
            .filter(Boolean)
        )].sort((a, b) => a.localeCompare(b, 'es'));

        territorios.forEach(nombre => {

            const opcion = document.createElement('option');

            opcion.value = nombre;
            opcion.textContent = nombre;

            filtroComuna.appendChild(opcion);
        });

        actualizar();

        // Ajustar el mapa a las sedes

        const extension = L.geoJSON(datosSedes).getBounds();

        if (extension.isValid()) {
            mapa.fitBounds(extension, {
                padding: [20, 20]
            });
        }

        // Cargar límites administrativos

        try {

            const datosComunas =
                await leerGeoJSON('data/comunas.geojson');

            L.geoJSON(datosComunas, {

                style: {
                    color: '#8C9691',
                    weight: 1,
                    fillColor: '#F4F3ED',
                    fillOpacity: 0.08
                },

                interactive: false

            }).addTo(comunas);

            comunas.eachLayer(capa => capa.bringToBack());

        } catch (error) {

            contador.textContent +=
                ' · No se cargaron los límites territoriales';

            console.error(error);
        }

    } catch (error) {

        contador.textContent = error.message;
        console.error(error);
    }
}

// Eventos de búsqueda y filtrado

buscador.addEventListener('input', actualizar);
filtroComuna.addEventListener('change', actualizar);
filtroTipo.addEventListener('change', actualizar);

// Restablecer filtros

document.getElementById('limpiar')
    .addEventListener('click', () => {

        buscador.value = '';
        filtroComuna.value = '';
        filtroTipo.value = '';

        actualizar();

        if (registros.length) {
            const extension = L.geoJSON({
                type: 'FeatureCollection',
                features: registros
            }).getBounds();

            if (extension.isValid()) {
                mapa.fitBounds(extension, {
                    padding: [20, 20]
                });
            }
        }
    });

// Ejecutar la aplicación

iniciar();
