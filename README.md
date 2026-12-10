# NemesIIS Scanner | OCS Ciberseguridad

**Herramienta de comprobación de exposición para IIS / ASP.NET Framework**  
**Identificador evaluado por el script:** `CVE-2026-142748`  
**Desarrollado y publicado por:** [OCS Ciberseguridad](https://ocsciber.com)

> [!IMPORTANT]
> **Verificación del identificador:** este README documenta la referencia `CVE-2026-142748` que figura en el código suministrado. Su existencia, descripción oficial, alcance y estado de los parches **no se han contrastado aquí con una fuente oficial**. No utilices únicamente este repositorio para afirmar que un sistema está afectado por esa CVE.

## Descripción

**NemesIIS Scanner** es una utilidad de línea de comandos escrita en Python para realizar comprobaciones **activas y autorizadas** sobre servidores web que puedan utilizar Microsoft IIS y ASP.NET Framework.

El programa intenta determinar si una secuencia específica permite ejecutar un fragmento limitado de código VB en el contexto de la aplicación. La prueba utiliza un **marcador aleatorio en una cabecera HTTP de respuesta** (`X-Nemesiis`) y comprueba su coincidencia. No incorpora funciones para abrir una shell, ejecutar comandos del sistema ni crear ficheros en el servidor objetivo.

**Esto no convierte la prueba en pasiva ni inocua:** envía solicitudes especialmente construidas para activar el comportamiento vulnerable y podría provocar errores de aplicación, alertas o efectos operativos inesperados. Úsala solo con autorización expresa y dentro de una ventana de pruebas aprobada.

## Características

- Detección preliminar mediante cabeceras HTTP y respuestas de rutas `.aspx`.
- Prueba activa con cabecera de confirmación y valor aleatorio por intento.
- Compatibilidad con direcciones URL, hosts, direcciones IP, rangos IPv4 y redes CIDR.
- Uso de HTTP y HTTPS, con puerto configurable.
- Escaneo concurrente de varios objetivos.
- Corpus integrado de componentes WinSxS y posibilidad de utilizar un listado externo.
- Profundidades de prueba configurables y reintentos ante determinadas respuestas.
- Exportación de evidencias a **JSON** y resumen a **CSV**.
- Funcionamiento con la **biblioteca estándar de Python**, sin dependencias externas.

## Requisitos

- Python 3 con soporte para las bibliotecas estándar utilizadas por el programa.
- Conectividad de red hacia los objetivos autorizados.
- Permisos y autorización para efectuar las pruebas.

> El script desactiva actualmente la verificación de certificados TLS al conectar mediante HTTPS. Por ello, **no autentica criptográficamente el servidor remoto** y los resultados pueden verse afectados por intermediarios. Esta limitación debe tenerse en cuenta antes de usarlo en un entorno profesional.

## Instalación

Clona el repositorio y entra en su directorio:

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```

Sustituye `TU_USUARIO/TU_REPOSITORIO` por la ruta real de GitHub. Coloca el archivo del escáner con el nombre `nemesiis_scanner.py`.

Comprueba que Python está disponible:

```bash
python --version
```

No se requiere ejecutar `pip install` para este script.

## Uso rápido

### Un servidor autorizado

```bash
python nemesiis_scanner.py https://servidor-ejemplo.interno
```

### Una IP

```bash
python nemesiis_scanner.py 192.0.2.10
```

Para IPs o hosts sin esquema, el protocolo predeterminado es **HTTP**.

### HTTP y HTTPS

```bash
python nemesiis_scanner.py 192.0.2.10 --scheme both
```

### Puerto específico

```bash
python nemesiis_scanner.py 192.0.2.10 --scheme https --port 8443
```

### Varios equipos de una red bajo tu administración

```bash
python nemesiis_scanner.py 192.0.2.0/29 --fast -c 3
```

`--fast` evita realizar las pruebas activas de confirmación cuando no se reconoce la tecnología mediante la identificación inicial. **Puede omitir objetivos relevantes** si un proxy o balanceador oculta las cabeceras habituales.

### Cargar objetivos desde un archivo

Crea `targets.txt` con una dirección o URL por línea. Se admiten líneas vacías y comentarios que comiencen por `#`.

```text
https://servidor1.ejemplo.interno
http://servidor2.ejemplo.interno
192.0.2.10
```

Ejecuta:

```bash
python nemesiis_scanner.py --list targets.txt
```

### Exportar resultados

```bash
python nemesiis_scanner.py https://servidor-ejemplo.interno --json resultados.json --csv resultados.csv
```

Los archivos resultantes pueden incorporarse como **evidencia técnica auxiliar** a una auditoría, siempre acompañados del contexto, autorización, fecha, configuración y validaciones adicionales.

## Opciones disponibles

| Parámetro | Función |
|---|---|
| `targets` | URL, IP, CIDR o rango de direcciones. |
| `-l`, `--list` | Leer objetivos desde un fichero. |
| `-c`, `--concurrency` | Número de objetivos procesados en paralelo; predeterminado: `10`. |
| `--scheme` | `http`, `https` o `both`; predeterminado: `http` para objetivos sin esquema. |
| `--port` | Puerto para objetivos que no son URLs completas. |
| `--winsxs-list` | Sustituir el corpus de componentes incluido por un archivo externo. |
| `--winsxs-component` | Indicar manualmente un componente; puede repetirse. |
| `--multidots` | Establecer una profundidad de prueba; puede repetirse. Predeterminadas: `8`, `12`, `16`. |
| `--retries` | Reintentos por respuesta transitoria; predeterminado: `2`. |
| `--timeout` | Tiempo máximo configurado para operaciones de red; predeterminado: `12` segundos. |
| `--skip-fingerprint` | Tratar como potencialmente en alcance los hosts accesibles aunque no se identifiquen como IIS/ASP.NET. **No elimina la solicitud inicial de identificación.** |
| `--fast`, `--strict-scope` | Limitar las pruebas activas a hosts reconocidos por la identificación preliminar. |
| `--json` | Guardar resultados y evidencias en JSON. |
| `--csv` | Guardar un resumen en CSV. |
| `-h`, `--help` | Mostrar la ayuda. |

**Precaución con la carga:** el modo predeterminado prueba múltiples combinaciones de componentes y profundidades por objetivo. Con varios equipos, la cantidad de solicitudes puede ser considerable. Empieza por uno o pocos servidores, reduce la concurrencia y supervisa el servicio.

## Interpretación de resultados

| Resultado | Significado |
|---|---|
| `CONFIRMED_VULNERABLE` | Se recibió el valor aleatorio esperado en `X-Nemesiis`, lo que respalda que la prueba activa ha conseguido ejecutar el fragmento VB previsto. Requiere análisis técnico del contexto y de la atribución de la respuesta. |
| `IN_SCOPE_UNCONFIRMED` | El servidor parece utilizar IIS/ASP.NET, pero ninguna combinación ensayada confirmó la ejecución. **No significa que esté parcheado.** |
| `OUT_OF_SCOPE` | No se identificó la tecnología esperada ni se obtuvo confirmación en las pruebas realizadas, o bien se omitieron dichas pruebas al utilizar el filtro estricto. |
| `UNREACHABLE` | No fue posible completar la conexión inicial. |
| `ERROR` | El objetivo no tiene un formato HTTP/HTTPS válido para la herramienta. |

### Limitaciones importantes

1. **Un resultado negativo no demuestra ausencia de vulnerabilidad.** Pueden intervenir configuraciones distintas, componentes no incluidos en el corpus, profundidad de rutas, balanceadores, filtros o respuestas no previstas.
2. **No verifica de forma autenticada el nivel de parche.** La comprobación de versiones y actualizaciones debe realizarse por procedimientos administrativos adecuados al entorno.
3. **La detección positiva no sustituye un análisis forense.** La respuesta puede estar influida por proxies, intermediarios o particularidades de la infraestructura.
4. **No evalúa todas las vulnerabilidades de IIS o ASP.NET.** Solo implementa la técnica de comprobación codificada en este proyecto.
5. **No garantiza disponibilidad ni ausencia de efectos adversos.** Las solicitudes de prueba son activas.
6. **No valida certificados TLS.** Evita asumir que una conexión HTTPS identifica de forma fiable al servidor deseado.

## Salida y códigos de retorno

En consola se presenta un resultado por objetivo y un resumen agregado. El código de salida implementado es:

- `0`: terminó el análisis sin obtener ningún resultado `CONFIRMED_VULNERABLE`.
- `2`: al menos un objetivo obtuvo `CONFIRMED_VULNERABLE`.

El código `0` **no equivale a «todos los servidores son seguros»**: también puede haber objetivos no alcanzables o comprobaciones sin confirmación. Los errores no controlados de ejecución pueden producir otros códigos.

El archivo JSON incluye los resultados y la evidencia registrada para cada objetivo, mientras que el CSV presenta un resumen plano de los campos más relevantes. Las evidencias deben conservarse según el procedimiento de auditoría o respuesta a incidentes aplicable.

## Recomendaciones de uso profesional

Antes de realizar un escaneo, define por escrito el alcance, titularidad de los activos, ventana horaria, contacto de emergencia y límite de concurrencia. Prueba primero en un entorno de laboratorio representativo. Durante la comprobación, monitoriza los registros de IIS, WAF y aplicación. Ante un hallazgo, confirma el estado real de parche y la configuración con acceso administrativo autorizado y documenta cualquier medida de mitigación.

## Seguridad y uso responsable

Esta herramienta está orientada a **auditorías de seguridad, validación de exposición y actividades de defensa autorizadas**. El autor no concede autorización para analizar activos de terceros. Su uso debe respetar la legislación aplicable, los contratos y las reglas de intervención acordadas.

El hecho de no incluir ejecución de comandos del sistema ni escritura de archivos en el objetivo **no elimina el carácter activo de la técnica de prueba**.

## Autoría

**OCS Ciberseguridad**  
Web: [https://ocsciber.com](https://ocsciber.com)

Proyecto orientado a la detección y verificación técnica de exposición en entornos Microsoft IIS / ASP.NET Framework.

## Licencia

**Pendiente de definir.** Añade un archivo `LICENSE` con la licencia que decidas aplicar antes de anunciar permisos de modificación, redistribución o uso comercial. La publicación del código en GitHub no implica por sí sola que tenga una licencia de software libre.

---

**Nota:** la documentación describe el comportamiento del script entregado; no constituye una certificación independiente de la CVE ni una garantía de detección infalible.
