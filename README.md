# NETCAD ELQUI PRO — Infraestructura de Red Distribuidora Elqui SpA

🌐 **Aplicación Web Interactiva (Demo en vivo):**  
👉 **[Abrir Plataforma NETCAD ELQUI PRO](https://netcad-distribuidora-elqui.dario-carvajal-30.workers.dev)**

---

## 📋 Resumen del Proyecto

Diseño integral de infraestructura de telecomunicaciones para las dependencias de **Distribuidora Elqui SpA** (La Serena), abarcando oficinas administrativas ($28 \times 30\text{ m}$), bodega de $8\text{ m}$ de altura libre ($36 \times 30\text{ m}$) y patio de carga exterior ($12 \times 30\text{ m}$).

La plataforma web funciona como una herramienta paramétrica de ingeniería que recalcula en tiempo real metrajes, cubicación de materiales, certificación y presupuesto ante cualquier ajuste en el plano.

### ⚙️ Soluciones Técnicas Implementadas
* **Resolución del límite de 90 m (ANSI/TIA-568.2-D):** Implementación de topología estrella jerárquica mediante un **Rack Principal R1 (32U)** en el MDF y un **Rack Secundario IDF R2 (12U)** en la Oficina de Bodega, unidos por un troncal redundante $2\times\text{Cat 6}$ de $36\text{ m}$. Esto reduce el enlace más distante de $108,4\text{ m}$ a **$62,8\text{ m}$**.
* **Alcance y Conectividad:** **72 enlaces permanentes** distribuidos en 9 recintos (29 salidas dobles, 4 simples, 6 Access Points Wi-Fi 6 y 4 cámaras IP 4MP PoE+).
* **Canalización y Cableado Cat 6:**
  * *Interior:* Cable U/UTP Cat 6 **LSZH** sobre bandeja en cielo falso ($2,70\text{ m}$) y canaleta DLP en oficinas; bandeja escalerilla a $6,00\text{ m}$ en bodega.
  * *Exterior (Patio de carga):* Cable U/UTP Cat 6 cubierta **Polietileno (PE)** canalizado en tubería conduit EMT galvanizada estanca.
  * *Cubicación total:* **$2.990\text{ m}$** (11 cajas de $305\text{ m}$, incluyendo holguras de $3,0\text{ m}$ en rack, $0,30\text{ m}$ en salida y $10\%$ de merma).
* **Segmentación Lógica y Racks:** 5 VLANs configuradas (Gestión, Datos, Wi-Fi 6, CCTV aislado y Troncal LACP) y gabinetes con reserva de crecimiento superior al $30\%$ ($34,4\%$ libre en R1 y $58,3\%$ libre en R2).
* **Planificación y Presupuesto:** Ejecución en **10 días hábiles** bajo certificación 100 % Fluke DSX-5000 y presupuesto llave en mano de **$17.482.150 CLP (IVA incluido)** referenciado en Link Store Chile (`lk.cl`).

---

## 🛠️ Módulos Incluidos en la Web
1. **Plano y Trazado 2D Interactivo:** Inspección de coordenadas $(X, Y)$, medición y recálculo automático de distancias.
2. **Modelo 3D BIM y Cobertura Wi-Fi:** Visualización de cotas de altura y mapa de calor RSSI ($-50$, $-65$ y $-75\text{ dBm}$).
3. **Elevación de Racks y Plan TIA-606:** Distribución física por unidad ($U$) y tabla completa de etiquetado.
4. **Cotizador `lk.cl` y Cubicación:** Validación de stock, sustitutos compatibles y exportación a Excel/CSV.
5. **Carta Gantt, Matriz de Riesgos ($P \times I$) e Informe Técnico:** Documento consolidado listo para exportar a PDF.

---

**Autor:** Darío Carvajal — Ingeniería en Telecomunicaciones y Servicios Digitales, INACAP La Serena.
