# Lab: SnowStorm

**Plataforma:** Software Seguro (softwareseguro.com.ar)
**Categoría:** Broken Authentication — Predictable Reset Token
**Objetivo del lab:** Tomar el control de la cuenta de **Juan Pérez** (`juan.perez@hacklab.com`), cambiar su nombre visible a **"Soy un idiota"** y recuperar el **hash de validación** que devuelve la plataforma.

**Contexto dado:** una red social de laboratorio (**SnowStorm**). Se entrega una cuenta controlada por el atacante (**Carlos Ruiz**, `carlos.ruiz@hacklab.com`). El flujo de "olvidé mi contraseña" manda un token por correo.

---

## 1. Reconocimiento

Del JavaScript/HTML embebido se identifican los endpoints de la API:

```
POST /api/register/        Registro
POST /api/login/           Inicio de sesión
POST /api/forgot/          Solicitar recuperación (body JSON {"email": "..."})
GET  /recovery/?t=<token>  Validar token y mostrar formulario de cambio
POST /api/recovery/        Cambiar la contraseña (body JSON {"token": "...","password": "..."})
POST /api/user/update/     Actualizar el perfil (nombre, apellido, país)
```

Flujo normal de reset:
`POST /api/forgot/` → el servidor genera un token y lo manda al correo →
`GET /recovery/?t=<token>` → valida el token y muestra el form →
`POST /api/recovery/` → cambia la contraseña del usuario dueño de ese token.

## 2. Análisis del token de recuperación

El token tiene **32 caracteres hexadecimales** (formato de un MD5).

Se solicitaron varias recuperaciones consecutivas para un correo propio y se leyeron los tokens recibidos. Las fórmulas comunes **no** dieron coincidencia:

- `md5(email)` → no
- `md5(email + timestamp)` → no
- `md5(email + salt)` → no

Es decir, el token **no deriva del correo ni del tiempo**.

## 3. El punto clave: `token = md5(contador)`

Probando `md5(n)` para `n` entero en un rango acotado, **todos** los tokens observados coinciden. Ordenados por orden de emisión, los valores de `n` son **consecutivos** (diferencia de 1).

> **Causa raíz:** el servidor genera el token como el **MD5 de un contador global incremental** (`token = md5(n)`, con `n += 1` por cada solicitud), **sin entropía criptográfica** y **sin vincular el token al usuario destino**. Cualquiera que observe dos o más tokens consecutivos puede predecir el siguiente (`md5(n+1)`) y usarlo para resetear la contraseña de **otro** usuario.

## 4. Explotación (paso a paso)

1. Con un correo que puedas leer (tu cuenta de atacante, o un correo propio tipo yopmail que registres), llamar **4 veces** a `POST /api/forgot/` y anotar los 4 tokens recibidos en el inbox.
2. Localmente, por fuerza bruta, encontrar el `n` de cada token (`md5(str(n)) == token`). Confirmar que son **consecutivos** (`n₂ = n₁+1`, `n₃ = n₁+2`, `n₄ = n₁+3`).
3. El próximo valor que el servidor va a emitir es `n_next = n₄ + 1`.
4. **Inmediatamente** (para que nadie más incremente el contador), llamar `POST /api/forgot/` con `{"email": "juan.perez@hacklab.com"}`. El servidor genera `md5(n_next)` y lo manda al correo de Juan (al que no tenemos acceso — pero no hace falta).
5. Calcular localmente `token_calculado = md5(str(n_next))`.
6. `GET /recovery/?t=<token_calculado>` → el servidor valida el token como legítimo.
7. `POST /api/recovery/` con `{"token": "<token_calculado>", "password": "<nueva_fuerte>"}` → la contraseña de Juan queda cambiada.
8. `POST /api/login/` con `{"username": "juan.perez@hacklab.com", "password": "<nueva>"}` → sesión como Juan.
9. `POST /api/user/update/` con `{"nombre": "Soy un idiota", "apellido": "Pérez", "pais": "Argentina"}` → la respuesta del servidor **contiene el hash de validación del laboratorio**.

El script `snowstorm_attack.py` automatiza los pasos 2 a 9 (vos solo capturás los tokens del inbox, paso 1).

## 5. Resultado

```
n de los tokens observados: consecutivos (contador global confirmado)
n_next (predicho para Juan) = n₄ + 1
token_calculado = md5(str(n_next))
Contraseña de Juan reseteada → login OK → nombre = "Soy un idiota"
```

**Hash de validación (código ganador):** `17968af07cf621117b36cfbc35b51361`

El ataque resultó exitoso: la cuenta de Juan Pérez quedó tomada, su nombre visible pasó a **"Soy un idiota"** y la plataforma devolvió el mensaje *"¡Felicitaciones! El código ganador es: 17968af07cf621117b36cfbc35b51361"*.

![Evidencia — SnowStorm resuelto: nombre de la víctima cambiado a "Soy un idiota" y código ganador en pantalla](snowstorm_evidencia.png)

## 6. Clasificación OWASP

| Aspecto | Categoría |
|---|---|
| Token de reset predecible (MD5 de contador secuencial, sin entropía) | A07:2021 — Identification and Authentication Failures / CWE-330 (Use of Insufficiently Random Values) |
| El token no se vincula al usuario destino → sirve para resetear a cualquiera | A07:2021 — Broken Authentication / CWE-640 (Weak Password Recovery) |

**Severidad:** Crítica — CVSS 9.1 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`). Account Takeover de cualquier usuario sin credenciales previas.

## 7. Lecciones / remediación

- **Tokens impredecibles:** generar el token con una fuente criptográficamente segura (`secrets.token_urlsafe(32)` en Python, `crypto.randomBytes(32)` en Node), nunca `md5(contador)`.
- **Vincular el token al `user_id`** y validar esa relación al consumirlo: no debe ser un valor global reutilizable ni derivable de un contador.
- **Guardar solo el hash del token** en la base (ej. SHA-256), expiración corta (10–15 min) y **single-use**.
- **Rate limiting** en `/api/forgot/` por IP y por cuenta, para dificultar la enumeración y el análisis estadístico de tokens.
- **No revelar la existencia del usuario** en la respuesta de `/api/forgot/` (mensaje genérico siempre).
- Alinear con **OWASP ASVS v4.0.3 (V2 — Authentication)** y **OWASP Top 10 2021 — A07:2021**.
