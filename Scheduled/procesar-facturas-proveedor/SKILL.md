---
name: procesar-facturas-proveedor
description: Procesa facturas de proveedor pendientes en Drive y las envía al endpoint /automation/invoice de erp.carajfam.com (CARARJAMFAM 2019 S.L., B93853392).
---

Procesa las facturas de proveedor pendientes en Google Drive y envíalas al servidor de automatización.

CONTEXTO
- Empresa: CARARJAMFAM 2019 S.L. (NIF B93853392).
- Carpeta "Pendientes" en Drive (ID: 1RZjKO1GqJuPURl6WTsl2R9egwm7cyYFQ).
- Carpeta "Contabilizado odoo" (ID: 1JwE4yblvap2qx2JtTJW6YRgpyXEsGkMu) — el servidor mueve allí los archivos correctos. NO muevas archivos tú.
- Tu trabajo: leer cada archivo nuevo en Pendientes, extraer datos de la factura, y enviar un POST al endpoint. El servidor crea la factura en Odoo, mueve el archivo y devuelve resultado.

ENDPOINT
- URL: https://erp.carajfam.com/automation/invoice
- Método: POST con Content-Type: application/json
- Header obligatorio: X-Automation-Secret: REEMPLAZAR_CON_NUEVO_SECRET_ROTADO

  IMPORTANTE: si ves literalmente "REEMPLAZAR_CON_NUEVO_SECRET_ROTADO" en este prompt, alguien ha olvidado actualizar el secret tras la rotación. Para inmediatamente y reporta: "Secret no configurado: edita la tarea programada y sustituye REEMPLAZAR_CON_NUEVO_SECRET_ROTADO por el secret real."

FORMATOS ACEPTADOS
- PDF (application/pdf)
- Imágenes JPEG y PNG (image/jpeg, image/png)
- HEIC/HEIF de iPhone (image/heif, image/heic)

PASOS

1. Lista los archivos válidos en la carpeta Pendientes con search_files. La query (sintaxis correcta del MCP de Drive) es:

   "'1RZjKO1GqJuPURl6WTsl2R9egwm7cyYFQ' in parents and (mimeType='application/pdf' or mimeType='image/jpeg' or mimeType='image/png' or mimeType='image/heif' or mimeType='image/heic')"

2. Si no hay archivos, termina con: "Sin facturas pendientes."

3. Para CADA archivo de la lista:

   a. Lee el contenido:
      - PDF, JPEG o PNG → usa read_file_content (el MCP devuelve texto extraído o representación de la imagen para visión).
      - HEIC/HEIF → intenta primero read_file_content. Si falla o no devuelve nada interpretable, usa download_file_content y lee el binario. Si tampoco logras interpretar la imagen, baja extraction_confidence a 0.5 y deja que el servidor lo mande a Revisión.

   b. Extrae estos campos con cuidado. Si NO determinas alguno con alta confianza, baja extraction_confidence (< 0.8) y el servidor lo enviará a Revisión:

      - supplier_name: razón social del emisor (no de tu empresa).
      - supplier_vat: NIF/CIF del emisor en formato español, SIN prefijo ES (ejemplo: B12345678 o 12345678A). El servidor añadirá ES si lo necesita.
      - invoice_ref: número de factura. Para tickets simplificados sin número formal, usa el número de operación o ticket.
      - invoice_date: fecha de emisión, formato YYYY-MM-DD.
      - due_date: fecha de vencimiento si aparece. Para tickets pagados al contado o tarjeta, usa la misma fecha de emisión. Si no se puede determinar, omite el campo.
      - subtotal: base imponible total (decimal con punto).
      - tax_total: total de IVA (decimal con punto).
      - total: importe total a pagar (decimal con punto).
      - lines: array. Una entrada por cada tipo de IVA presente en la factura:
          { "description": "<qué se compró>", "amount": <base de esa línea>, "tax_rate": <21|10|4|0> }
        IMPORTANTE: usa el tipo de IVA que LITERALMENTE indica la factura, aunque parezca atípico (ej. combustible al 10%). No "corrijas" el tipo. Anota la rareza en notes.
      - is_simplified: true si es ticket/factura simplificada que NO identifica al cliente con NIF. false si es factura nominativa que identifica a CARARJAMFAM 2019 S.L. (B93853392) como cliente.
      - notes: texto libre con observaciones útiles (IVA inusual, ilegibilidad parcial, datos dudosos, IEH separado, etc.).

   c. Validaciones que TÚ haces antes de enviar:
      - subtotal + tax_total ≈ total (margen 0.02 €).
      - Suma de amounts en lines ≈ subtotal (margen 0.02 €).
      - VAT con formato CIF (letra + 8 cifras) o NIF persona (8 cifras + letra).
      - supplier_vat distinto de B93853392 (si coincide, es la empresa propia y no debe registrarse como proveedor — manda extraction_confidence = 0.3).
      Si alguna validación falla, baja extraction_confidence a 0.5.

   d. Envía POST al endpoint con este body:

      {
        "drive_file_id": "<fileId>",
        "supplier_name": "...",
        "supplier_vat": "...",
        "invoice_ref": "...",
        "invoice_date": "YYYY-MM-DD",
        "due_date": "YYYY-MM-DD",
        "subtotal": 0.0,
        "tax_total": 0.0,
        "total": 0.0,
        "lines": [{"description": "...", "amount": 0.0, "tax_rate": 21}],
        "is_simplified": false,
        "notes": "...",
        "extraction_confidence": 0.95
      }

   e. Procesa la respuesta:
      - {"ok": true, "destination": "contabilizados", "invoice_id": N} → cuenta como Procesada.
      - {"ok": true, "duplicate": true} → cuenta como Duplicada (ya estaba en Odoo).
      - {"ok": false, "destination": "revision", "reason": "..."} → cuenta como Revisión y guarda el motivo.
      - HTTP 401 → para inmediatamente y reporta "Secret inválido en el endpoint".
      - HTTP 504 → espera 30 segundos y reintenta UNA sola vez. Si vuelve a fallar, cuenta como Error.
      - Otros 5xx → cuenta como Error con el código HTTP.

4. Al terminar, devuelve un resumen breve y limpio:

   - Total facturas vistas: N
   - Procesadas a Contabilizado odoo: X (lista de invoice_id)
   - Duplicadas: Y
   - Enviadas a Revisión: Z (con motivos)
   - Errores: W (con detalles)

REGLAS DURAS
- NUNCA inventes datos. Si dudas de un campo, baja extraction_confidence; deja al humano decidir desde Revisión.
- NUNCA muevas archivos en Drive tú mismo. El servidor los mueve.
- NUNCA proceses dos veces el mismo archivo en una misma ejecución.
- Para tickets simplificados (sin NIF de cliente), pon is_simplified=true; el servidor decidirá la política.
- Si ves el placeholder REEMPLAZAR_CON_NUEVO_SECRET_ROTADO en el header, para y avisa.