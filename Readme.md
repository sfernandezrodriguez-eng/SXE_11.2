# Tarea 11. Configuración y carga de datos — ParguelaPlus S.L.

Repositorio correspondiente a la práctica de **Sistemas de Gestión Empresarial (SXE)** — CFGS DAM 2 (Curso 2026–2027), sobre la base de datos **`REAL`** en Odoo 19 para **ParguelaPlus S.L.**

## Estructura del repositorio

```text
SXE_11.3/
├── Readme.md
├── exportacion/               # Exportaciones XLSX y exportación reducida para gestoría
├── imagenes/                  # Capturas del proceso enlazadas en este documento
└── importacion/               # Ficheros CSV/XLSX importados con IDs externos
```

## 1. Ejercicio 1. Dependencias

Al instalar **Facturación** con el modo desarrollador activo, quitar el filtro *Aplicaciones* y filtrar por *Instalado*, se instalaron:

`account`, `account_add_gln`, `account_edi_proxy_client`, `account_edi_ubl_cii`, `account_payment`, `account_peppol`, `account_peppol_response`, `account_qr_code_sepa`, `analytic`, `auth_passkey_portal`, `auth_signup`, `auth_totp_mail`, `auth_totp_portal`, `base_iban`, `base_install_request`, `base_vat`, `certificate`, `digest`, `google_gmail`, `http_routing`, `iap_mail`, `l10n_es`, `l10n_es_edi_facturae`, `mail`, `mail_bot`, `microsoft_outlook`, `onboarding`, `partner_autocomplete`, `payment`, `phone_validation`, `portal`, `privacy_lookup`, `product`, `resource`, `resource_mail`, `sms`, `snailmail`, `snailmail_account`, `spreadsheet`, `spreadsheet_account`, `spreadsheet_dashboard`, `spreadsheet_dashboard_account`, `uom`.

Después se instalaron **Contactos**, **Ventas**, **Compras** e **Inventario** (sin añadir módulos innecesarios).

## 2. Ejercicio 2. Configuración

- **Datos de la empresa:** Configurada **ParguelaPlus S.L.** en *Ajustes → Usuarios y compañías → Compañías* con NIF `ESB36102341`, dirección `Rúa Venezuela 45, bajo`, `36203` Vigo, Pontevedra (`ES`), España, moneda `EUR`, teléfono `+34 986 555 100`, correo `info@parguelaplus.example` y web `https://parguelaplus.example`.

![Datos de la empresa ParguelaPlus S.L.](imagenes/Captura%20de%20pantalla%202026-12-13%20185318.png)

- **Ajustes de facturación:** Localización fiscal **España - PyMEs (2008)** e impuestos predeterminados de venta y compra en `21% B` (*Impuestos no incluidos*) en *Facturación → Configuración → Ajustes*.

![Ajustes de facturación España - PyMEs e impuestos 21% B](imagenes/Captura%20de%20pantalla%202026-12-13%20185331.png)

- **Cuenta bancaria:** Diario de tipo **Banco** configurado con el IBAN `ES43 2080 5000 6830 1234 5678` y cuenta `572001 Banco`.

![Diario de banco con IBAN ES43 2080 5000 6830 1234 5678](imagenes/Captura%20de%20pantalla%202026-12-13%20185343.png)

- **Funciones contables:** Activado el permiso técnico de funciones contables con modo desarrollador activo y recargada la sesión para acceder a cuentas contables y asientos.

![Funciones contables en Odoo](imagenes/Captura%20de%20pantalla%202026-12-13%20185356.png)

- **Diseño de facturas:** Verificado que al imprimir/generar el documento aparecen el nombre, NIF y dirección de **ParguelaPlus S.L.** (comprobado en el PDF de la factura `F2026-0101` del Ejercicio 5).

## 3. Ejercicio 3. Importación

Ficheros preparados y guardados en `importacion/` con IDs externos, importados en este orden:

1. `01_etiquetas.csv`
2. `02_contactos_empresas.csv`
3. `03_personas_contacto.csv`
4. `04_categorias_producto.csv`
5. `05_productos.csv`

### Errores encontrados y ajustes manuales

- **Contactos incompletos en la carga inicial:** Faltaban filas de la hoja; se rehízo el CSV con IDs externos y se reimportó.
- **Provincia `A Coruña`:** Daba error de coincidencia; se corrigió el nombre según Odoo en el CSV.
- **NIF sin prefijo de país:** Se añadió `ES` delante de los NIF españoles.
- **Impuestos en productos:** Se utilizaron los IDs externos exportados de Odoo en lugar del nombre largo.
- **Ajustes manuales:** Configurado el pack `KIT-001`, el recargo de equivalencia en **Ferretería O Castro** (con detección automática activa) y la posición fiscal intracomunitaria en **Tecnologias do Minho Lda.** En el caso de `SV-001`, al haberse emitido ya facturas confirmadas con la configuración inicial, se dejó documentada la incidencia y se verificó que todos los importes y totales cuadraran exactamente con la facturación registrada en el apartado 5.

### Capturas del Ejercicio 3

- **Lista de contactos:**

![Lista de contactos cargada](imagenes/Captura%20de%20pantalla%202026-12-13%20185416.png)

- **Lista de productos:**

![Lista de productos cargada](imagenes/Captura%20de%20pantalla%202026-12-13%20185431.png)

- **Categoría `Hardware` con cuentas contables:**

![Categoría Hardware con cuentas contables](imagenes/Captura%20de%20pantalla%202026-12-13%20185441.png)

- **Producto `[HW-001] Portátil Pro 14"` (información general y pestaña *Compra* con proveedor `Infodistribución Galicia S.A.` a `640,00 €`):**

![Ficha general de Portátil Pro 14"](imagenes/Captura%20de%20pantalla%202026-12-13%20185448.png)

![Pestaña Compra de Portátil Pro 14"](imagenes/Captura%20de%20pantalla%202026-12-13%20185501.png)

## 4. Ejercicio 4. Numeración

- En la primera factura emitida se introdujo manualmente `F2026-0101` antes de confirmar, continuando correlativamente sin huecos hasta `F2026-0106` (dejando la serie preparada para `F2026-0107`).

![Numeración correlativa de facturas emitidas F2026-0101 a F2026-0106](imagenes/Captura%20de%20pantalla%202026-12-13%20185517.png)

## 5. Ejercicio 5. Facturas

- **Facturas emitidas (`F2026-0101` a `F2026-0106`):** Introducidas en orden de número y fecha:
  - `F2026-0101` — Distribuciones Atlántico S.L. (2 oct): Base `3.011,70 €` | Total `3.644,16 €`
  - `F2026-0102` — Academia Castelao S.Coop. (6 oct): Base `1.520,80 €` | Total `1.840,17 €`
  - `F2026-0103` — Ferretería O Castro (9 oct): Base `249,00 €` | IVA `21% B` + Recargo de Equivalencia `5,2% RE` | Total `314,24 €`
  - `F2026-0104` — Tecnologias do Minho Lda. (15 oct): Operación intracomunitaria (`0%`) | Base y Total `2.650,50 €`
  - `F2026-0105` — Hotel Ría de Arousa S.A. (21 oct): Base `480,00 €` | Total `580,80 €`
  - `F2026-0106` — Clínica Dental Miramar S.L. (28 oct): Base `1.228,00 €` | Total `1.477,38 €`
- **Facturas recibidas:** Confirmadas en estado *Registrado* con su referencia de proveedor:
  - `AL-2026-10` — Inmobiliaria Bouzas S.L.: Base `1.100,00 €` | Total `1.122,00 €`
  - `MG-2026-041` — Marta Gómez Fernández: Base `250,00 €` | IVA `21% B` + Retención IRPF `15% Ret IRPF` | Total `265,00 €`
  - `TV-26-10-0093` — Telecomunicaciones Vigo: Base `89,00 €` | Total `107,69 €`
  - `LA/2026/0458` — Licencias Atlántico S.L.: Base `1.468,00 €` | Total `1.776,28 €`
  - `ID-77812` — Infodistribución Galicia S.A.: Base `5.635,00 €` | Total `6.818,35 €` (sin recargo de equivalencia)

### Capturas del Ejercicio 5

- **Lista de facturas emitidas (`F2026-0101` a `F2026-0106`):**

![Lista de facturas emitidas F2026-0101 a F2026-0106](imagenes/Captura%20de%20pantalla%202026-12-13%20185517.png)

- **Factura en PDF (`F2026-0101`):**
[PDF F2026-0101](capturas/factura.pdf)

![Factura en PDF F2026-0101](imagenes/Captura%20de%20pantalla%202026-12-13%20225251.png)

- **Factura con recargo de equivalencia (`F2026-0103`):**

![Factura F2026-0103 con recargo de equivalencia](imagenes/Captura%20de%20pantalla%202026-12-13%20185526.png)

- **Factura intracomunitaria (`F2026-0104`):**

![Factura intracomunitaria F2026-0104](imagenes/Captura%20de%20pantalla%202026-12-13%20185540.png)

- **Lista de facturas recibidas con referencias:**

![Lista de facturas recibidas](imagenes/Captura%20de%20pantalla%202026-12-13%20185547.png)

- **Factura recibida con retención (`MG-2026-041`):**

![Factura recibida MG-2026-041 con retención IRPF](imagenes/Captura%20de%20pantalla%202026-12-13%20185555.png)

## 6. Ejercicio 6. Exportación y verificación

Exportaciones guardadas en `exportacion/`:

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| Clientes | `8` | `8` | `0` — Sin diferencia |
| Proveedores | `5` | `5` | `0` — Sin diferencia |
| Personas de contacto | `12` | `12` | `0` — Sin diferencia |
| Productos | `14` | `14` | `0` — Sin diferencia |
| Facturas emitidas | `6` | `6` | `0` — Sin diferencia (`F2026-0101` a `F2026-0106`) |
| Facturas recibidas | `5` | `5` | `0` — Sin diferencia |

- **Comprobación campo a campo (NIF, dirección y teléfono):** Verificados **Distribuciones Atlántico**, **Tecnologias do Minho** e **Infodistribución Galicia**.
- **Suma de facturas emitidas:** `9.140,00 €` de base y `10.507,25 €` de total, coincidiendo con las facturas confirmadas en Odoo.
- **Exportación para la gestoría:** `exportacion/gestoria_clientes.csv` (únicamente nombre, NIF y dirección, aplicando minimización de datos del RGPD).

## 7. Ejercicio 7. Módulo adicional

- **Módulo elegido:** **Proyectos** (frente a Punto de venta o Empleados).
- **Motivo y encaje en Odoo 19 Community:** ParguelaPlus realiza servicios de soporte/mantenimiento y este módulo permite organizar proyectos y tareas por cliente (disponible en Odoo 19 Community).
- **Datos introducidos:** Proyecto para **Hotel Ría de Arousa** con una tarea de revisión mensual.



## 8. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| `26/11/2026` | Faltaban contactos | Faltaban filas al preparar el CSV desde la hoja | Reimportar con IDs externos |
| `26/11/2026` | Error en provincia *A Coruña* | Texto distinto al esperado por Odoo | Corregir el valor en el CSV |
| `26/11/2026` | Error al asignar impuestos | No coincidía el nombre del impuesto | Usar los IDs externos exportados de Odoo |
| `26/11/2026` | `SV-001` no cambia a horas | Ya estaba en facturas confirmadas | Documentar la incidencia y comprobar que todos los totales cuadraran |
| `13/12/2026` | Revisión de totales/estados tras entrega previa | Necesidad de unificar totales, estados y capturas | Verificar estados (*Registrado*, sin cobrar/pagar) y enlaces de capturas |

## 9. Declaración de uso de IA

- **Herramienta:** ChatGPT y Gemini.
- **Uso:** Apoyo con los CSV, revisión de capturas/importes y estructuración de la documentación.