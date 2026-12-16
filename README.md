<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Inventario homeopático</title>

  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

  <style>
    body { font-family: Arial, sans-serif; background: #f5f5f5; padding: 14px; text-align: center; }
    .tarjeta { background: white; max-width: 450px; margin: 12px auto; padding: 20px; border-radius: 16px; box-shadow: 0 2px 10px #00000018; }
    h2 { color: #315b48; margin-top: 0; }
    h3 { color: #315b48; margin-bottom: 5px; }
    #lector { max-width: 320px; margin: auto; }
    #mensaje { color: #555; margin: 12px; }
    #resultado { white-space: pre-line; font-size: 19px; line-height: 1.7; color: #315b48; font-weight: bold; }
    input[type=number] { padding: 12px; width: 80%; max-width: 220px; font-size: 18px; border: 1px solid #ccc; border-radius: 8px; margin: 8px; }
    button { background: #315b48; color: white; border: none; padding: 13px 22px; border-radius: 9px; font-size: 16px; margin-top: 12px; cursor: pointer; }
    button.ingreso { background: #2e7d32; }
    button.despacho { background: #a3472f; }
    button:disabled { opacity: 0.5; }
    .campo { margin: 12px; }
    .repuesto { font-size: 17px; color: #315b48; }
    #editor { display: none; margin-top: 18px; border-top: 1px solid #ddd; padding-top: 14px; }
    .separador { margin-top: 22px; border-top: 1px solid #ddd; padding-top: 14px; }
  </style>
</head>

<body>

  <div class="tarjeta">
    <h2>Inventario homeopático</h2>
    <div id="lector"></div>
    <button id="activar" onclick="iniciarLector()">Activar cámara</button>
    <p id="mensaje">Activa la cámara y escanea un QR.</p>
  </div>

  <div class="tarjeta">
    <h2>Disponibilidad</h2>
    <div id="resultado">Aquí aparecerán los datos del medicamento.</div>

    <div id="editor">
      <h3>Registrar movimiento</h3>

      <div class="campo">
        <label for="gramos">Gramos</label><br>
        <input type="number" id="gramos" min="0" step="any" inputmode="decimal">
      </div>

      <button id="btnIngreso" class="ingreso" onclick="registrarMovimiento('Ingreso')">➕ Ingreso</button>
      <button id="btnDespacho" class="despacho" onclick="registrarMovimiento('Despacho')">➖ Despacho</button>

      <div class="separador">
        <h3>Corregir cantidad (conteo de inventario)</h3>

        <div class="campo">
          <label for="cantidad">Cantidad disponible (g)</label><br>
          <input type="number" id="cantidad" min="0" step="any" inputmode="decimal">
        </div>

        <div class="campo" id="campoRepuesto">
          <label class="repuesto">
            <input type="checkbox" id="repuesto">
            Tiene repuesto (R)
          </label>
        </div>

        <button id="guardar" onclick="guardarCambios()">Guardar cambios</button>
      </div>
    </div>
  </div>

<script>
  // ▼▼▼ URL de tu implementación de Apps Script (termina en /exec) ▼▼▼
  const API_URL = "https://script.google.com/macros/s/AKfycbxPh68QNlVZi47X-1_UjXUMFvKJUV6jNiYe5rrHvcwoEoyYbeEvgWMgOe1gmyyN_xw-6g/exec";
  // ▲▲▲

  let lector = null;
  let ocupado = false;      // evita lecturas mientras se consulta o guarda
  let codigoActual = "";
  let permiteRepuesto = false;
  let ultimoCodigo = "";
  let ultimaLectura = 0;

  const el = function(id) { return document.getElementById(id); };

  // ---------- Clave de acceso (se pide una vez y se guarda en el celular) ----------
  function obtenerClave() {
    let clave = "";
    try { clave = localStorage.getItem("clave") || ""; } catch (e) {}

    if (!clave) {
      clave = prompt("Escribe la clave de acceso:") || "";
      try { if (clave) localStorage.setItem("clave", clave); } catch (e) {}
    }
    return clave;
  }

  function olvidarClave() {
    try { localStorage.removeItem("clave"); } catch (e) {}
  }

  // ---------- Llamada a Apps Script ----------
  async function llamar(datos) {
    const clave = obtenerClave();

    const respuesta = await fetch(API_URL, {
      method: "POST",
      // text/plain evita la verificación previa (CORS) que Apps Script no admite
      headers: { "Content-Type": "text/plain;charset=utf-8" },
      body: JSON.stringify(Object.assign({ clave: clave }, datos))
    });

    const r = await respuesta.json();

    if (r.error) {
      if (/clave/i.test(r.mensaje)) olvidarClave();
      throw new Error(r.mensaje);
    }
    return r;
  }

  // ---------- Cámara (escaneo continuo: no se apaga entre lecturas) ----------
  async function iniciarLector() {
    if (lector) return;

    if (!window.isSecureContext || !navigator.mediaDevices) {
      el("mensaje").textContent = "El navegador no permite usar la cámara aquí.";
      return;
    }
    if (typeof Html5Qrcode === "undefined") {
      el("mensaje").textContent = "No se pudo cargar la biblioteca del escáner.";
      return;
    }

    el("activar").disabled = true;
    el("mensaje").textContent = "Solicitando permiso para la cámara...";

    try {
      lector = new Html5Qrcode("lector");

      await lector.start(
        { facingMode: "environment" },
        { fps: 10, qrbox: { width: 220, height: 220 } },
        alLeer,
        function() {}
      );

      el("activar").style.display = "none";
      el("mensaje").textContent = "Cámara activada. Escanea un QR.";
    } catch (error) {
      lector = null;
      el("activar").disabled = false;
      el("mensaje").textContent = "Error de cámara: " + error.name + " - " + error.message;
    }
  }

  async function alLeer(codigo) {
    const ahora = Date.now();

    if (ocupado) return;
    if (codigo === ultimoCodigo && ahora - ultimaLectura < 3000) return;

    ultimoCodigo = codigo;
    ultimaLectura = ahora;

    if (navigator.vibrate) navigator.vibrate(100);

    await consultar(codigo);
  }

  // ---------- Consultar ----------
  async function consultar(codigo) {
    ocupado = true;
    codigoActual = codigo;
    el("editor").style.display = "none";
    el("mensaje").textContent = "Consultando inventario...";

    try {
      const d = await llamar({ accion: "buscar", codigo: codigo });

      if (!d.encontrado) {
        el("resultado").textContent = d.mensaje;
        el("mensaje").textContent = "No se encontró el medicamento.";
        return;
      }

      permiteRepuesto = d.permiteRepuesto;

      el("resultado").textContent =
        d.medicamento + "\n" +
        d.abreviatura + "\n" +
        d.dinamizacion + "\n\n" +
        d.cantidadValor.toLocaleString("es-CO") + " g" +
        (d.repuesto ? " R" : "") +
        (d.repuesto ? "\nR = Tiene repuesto" : "");

      el("cantidad").value = d.cantidadValor;
      el("repuesto").checked = d.repuesto;
      el("campoRepuesto").style.display = permiteRepuesto ? "block" : "none";
      el("editor").style.display = "block";
      el("mensaje").textContent = "Consulta realizada. Puedes escanear otro QR.";
    } catch (error) {
      el("resultado").textContent = "Error al consultar: " + error.message;
      el("mensaje").textContent = "No se pudo completar la consulta.";
    } finally {
      ocupado = false;
    }
  }

  // ---------- Ingreso / Despacho ----------
  async function registrarMovimiento(tipo) {
    if (ocupado || !codigoActual) return;

    const campo = el("gramos");
    const gramos = campo.value;

    if (gramos === "" || !Number.isFinite(Number(gramos)) || Number(gramos) <= 0) {
      el("mensaje").textContent = "Ingresa los gramos (mayor que cero).";
      return;
    }

    ocupado = true;
    bloquearBotones(true);
    el("mensaje").textContent = "Registrando " + tipo.toLowerCase() + "...";

    try {
      const r = await llamar({
        accion: "movimiento",
        codigo: codigoActual,
        tipo: tipo,
        gramos: gramos
      });

      campo.value = "";
      ocupado = false;
      await consultar(codigoActual);
      el("mensaje").textContent = r.mensaje;
    } catch (error) {
      el("mensaje").textContent = "Error: " + error.message;
    } finally
