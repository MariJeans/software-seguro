# Software Seguro — Ciberseguridad

Repositorio de documentación técnica del curso de **Ciberseguridad / Software Seguro**. Reúne mi trabajo práctico resolviendo objetivos y laboratorios: reconocimiento de red, interceptación con proxy, manipulación de peticiones HTTP, fuerza bruta, gestión de sesiones y JWT, fallas de lógica de negocio e inyecciones (SQLi, XSS, CSRF, SSRF), cada uno documentado paso a paso con su resolución, evidencia (capturas y scripts) e informes de pentesting.

## Temas y habilidades demostradas

### Módulo I — Fundamentos, reconocimiento y ataques web básicos
- **Mapeo lógico de aplicaciones** y diagramación de arquitecturas (Mermaid).
- **Reconocimiento de red:** puertos y servicios, escaneo con **Nmap**, enumeración de subdominios.
- **TLS:** análisis del handshake y del cifrado en tránsito.
- **Proxy de interceptación:** instalación y configuración (**Burp Suite**).
- **Manipulación manual de peticiones** con Repeater.
- **Automatización y fuerza bruta** con Intruder, ataques por diccionario y generación de hashes (Python).
- **Manipulación de sesión y control de acceso:** bypass de validaciones del lado cliente (cookies de control, cabecera `X-Forwarded-For` para evadir el bloqueo por IP).
- **Criptografía aplicada:** descifrado de archivos ZIP protegidos (AES) con script en Python y diccionario de candidatos.

### Módulo II — Vulnerabilidades, configuración insegura y sesiones
- **Estandarización de vulnerabilidades:** diferencias entre **CVE** y **CWE**, rol de las CNA y bases públicas (NVD, cve.org, MITRE).
- **Tríada CIA** con un ejemplo de vulnerabilidad web por pilar (IDOR, Mass Assignment, Fuerza Bruta/DoS).
- **Reportería de pentesting:** plantilla profesional e informes completos de laboratorio (PDF).
- **Security Misconfiguration:** cookies sin `Secure`, ausencia de HSTS, *directory listing* y manejo inseguro de errores.
- **Enumeración de usuarios por timing attack** (script en Python).
- **Gestión de sesiones:** auditoría de atributos de cookies en sitios reales, almacenamiento del lado cliente (`localStorage`/cookies).
- **JWT:** ingeniería inversa de tokens, ataque `alg: none` y forja de tokens con `SECRET_KEY` filtrada.
- **Broken Authentication:** token de recuperación predecible (Lab SnowStorm, script en Python), IDOR y Mass Assignment.

### Módulo III — Lógica de negocio e inyecciones
- **Fallas de lógica de negocio:** manipulación transaccional (cantidades negativas), **race conditions**, enumeración cross-tenant (script de Postman), punto ciego de los escáneres automatizados y el "espejismo" del cifrado en el cliente.
- **SQL Injection:** inyección ciega (Blind SQLi), **sqlmap** vs. explotación manual y mitigación con *prepared statements*.
- **XSS:** evasión de filtros/WAF, DOM XSS y defensa en profundidad (output encoding + **CSP**).
- **CSRF y SSRF:** anatomía de CSRF, SSRF en entornos cloud, comparación XSS vs. CSRF y explotación de SSRF con bypass de blacklist (Lab Cotizaciones Dólar).

## Estructura

El curso se organiza en módulos; cada módulo agrupa sus clases (numeradas de forma correlativa a lo largo del curso) y cada clase contiene un subdirectorio por objetivo con su `.md` de desarrollo y la evidencia asociada.

```
software-seguro/
├── Modulo_I/
│   ├── 1/                                        # Clase 1 — Fundamentos y proxy
│   │   ├── Objetivo_1_Mapeo_Logico/              # Diagrama de arquitectura (Mermaid)
│   │   ├── Objetivo_2_Laboratorios/              # Labs: Turnero, Ventas, Presupuesto, Gran Rifa
│   │   ├── Objetivo_3_Handshake_TLS/             # El handshake TLS
│   │   └── Objetivo_4_Instalacion_Proxy/         # Instalación del proxy
│   │
│   ├── 2/                                        # Clase 2 — Reconocimiento de red
│   │   ├── Objetivo_1_Puertos_ServiciosEscenciales/
│   │   ├── Objetivo_2_Escaneo_de_Red/            # Escaneo con Nmap
│   │   └── Objetivo_3_Subdominios/               # Reconocimiento de subdominios
│   │
│   └── 3/                                        # Clase 3 — Ataques a aplicaciones web
│       ├── Objetivo_2_Manipulacion_Manual_De_Peticiones/   # Repeater
│       ├── Objetivo_3_Automatizacion_y_Fuerza_Bruta/       # Fuerza bruta vs. diccionario
│       └── Objetivo_4_Labs/
│           ├── Lab_apagar-ia/                    # Fuerza bruta de hashes (informe + script + capturas)
│           ├── Lab-secreto.zip/                  # Descifrado de ZIP (AES) con Python y diccionario
│           ├── Lab-votacion/                     # Voto múltiple borrando la cookie de control (Intruder)
│           └── Lab-VotacionNuevaVersion/         # Bypass del bloqueo por IP con X-Forwarded-For
│
├── Modulo_II/
│   ├── 4/                                        # Clase 4 — Vulnerabilidades y reportería
│   │   ├── Objetivo_1_CVE_CWE/                   # CVE vs. CWE, CNA y bases públicas
│   │   ├── Objetivo_2_Triada_CIA/                # Tríada CIA con una vulnerabilidad por pilar
│   │   ├── Objetivo_3_Plantilla_Reporte/         # Plantilla de informe de pentesting (PDF)
│   │   └── Objetivo_4_Reporte_Lab/               # Reporte del Lab Turnero (PDF)
│   │
│   ├── 5/                                        # Clase 5 — Security Misconfiguration
│   │   ├── Objetivo_1_Reporte_Misconfiguration/  # Cookie sin Secure + HSTS (PDF)
│   │   ├── Objetivo_2_Lab_Asistencia_Reporte/    # Enumeración por timing (PDF + script Python)
│   │   ├── Objetivo_3_Investigacion_DirectoryListing/
│   │   └── Objetivo_4_Manejo_Inseguro_Errores/
│   │
│   └── 6/                                        # Clase 6 — Sesiones, cookies y JWT
│       ├── Objetivo_1_Auditoria_Cookie/          # Auditoría de cookies en sitios reales
│       ├── Objetivo_2_Ing_Inversa_a_JWT/         # Ingeniería inversa de JWT
│       ├── Objetivo_3_Labs/                      # SnowStorm, Local Storage & Cookie + informes PDF
│       │                                         #   (Multas: forja JWT, ECommerce: IDOR + Mass Assignment,
│       │                                         #    Notas Universitarias: Admin Django + IDOR)
│       └── Objetivo_4_Analisis_AtaqueNone/       # Ataque alg: none en JWT
│
└── Modulo_III/
    ├── 7/                                        # Clase 7 — Lógica de negocio
    │   ├── Objetivo_1_Labs/                      # Venta de Autos (cross-tenant) y El Analista (race condition)
    │   ├── Objetivo_2_Analisis_Manipulacion_Transaccional/   # Cantidades negativas
    │   ├── Objetivo_3_Race_Condition/
    │   ├── Objetivo_4_Punto_Ciego_De_Escaneres_Automatizados/
    │   └── Objetivo_5_Espejismo_Del_Cifrado_En_El_Cliente/
    │
    ├── 8/                                        # Clase 8 — SQL Injection
    │   ├── Objetivo_1_Inyeccion_Ciega_Blind_SQLi/
    │   ├── Objetivo_2_Automatizacion_vs_Explotacion_Manual_sqlmap/
    │   ├── Objetivo_3_Mitigacion_Definitiva_Prepared_Statements/
    │   └── Objetivo_4_Labs/                      # Lab NSA — Inyección SQL (PDF)
    │
    ├── 9/                                        # Clase 9 — Cross-Site Scripting
    │   ├── Objetivo_1_Evasion_de_Filtros_WAF_Bypass/
    │   ├── Objetivo_2_Anatomia_del_DOM_XSS/
    │   ├── Objetivo_3_Defensa_en_Profundidad_Encoding_y_CSP/
    │   └── Objetivo_4_Labs/                      # Búsqueda de usuarios — XSS reflejado (PDF)
    │
    └── 10/                                       # Clase 10 — CSRF y SSRF
        ├── Objetivo_1_Anatomia_CSRF/
        ├── Objetivo_2_SSRF_Peligro_en_la_Nube/
        ├── Objetivo_3_XSS_vs_CSRF/
        └── Objetivo_4_Labs/                      # Lab Cotizaciones Dólar — SSRF
```

## Cómo navegar el repositorio

Cada objetivo se lee de forma independiente: entrá a la carpeta del objetivo y abrí su archivo `.md`, que incluye el contexto, la resolución y las capturas. Las carpetas de laboratorios (`Objetivo_X_Labs/`) incluyen además los artefactos usados (scripts en Python o Postman, archivos de hashes, evidencia en capturas) y, a partir del Módulo II, los **informes de pentesting en PDF** de cada lab.

## Convención para nuevos módulos

Al sumar módulos se replica la misma lógica: una carpeta `Modulo_N/`, dentro una carpeta por clase (numeración correlativa del curso) y, dentro de cada clase, un subdirectorio `Objetivo_X_<nombre_corto>/` por cada objetivo.

---

**Autora:** Maria Acuña · Repositorio de prácticas del curso de Ciberseguridad.
