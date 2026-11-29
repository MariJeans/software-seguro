# Lab: Local Storage and Cookie — Inspector Challenge

**Plataforma:** Software Seguro (softwareseguro.com.ar)
**Categoría:** Client-Side Security — manipulación de almacenamiento del lado cliente
**Enunciado:** Modificar la **cookie** y el valor almacenado en **local storage** usando el inspector del navegador para que contengan el **hash md5 de `"hackertech"`**.

---

## 1. Análisis

El reto valida estado guardado **del lado del cliente**: una cookie y una clave de `localStorage`. Ambos son datos que el navegador almacena localmente y que el usuario controla por completo, así que alcanza con editarlos desde las herramientas de desarrollo (F12).

El valor esperado es el MD5 del texto exacto `hackertech` (sin espacios ni salto de línea):

```
md5("hackertech") = 6397550e14d36fc51b5049e28c40876f
```

## 2. Explotación (paso a paso, con el inspector)

1. Abrir el lab y apretar **F12** → pestaña **Almacenamiento** (Storage).
2. **Almacenamiento local (localStorage):** seleccionar el dominio del lab, hacer doble clic en el valor de la clave y reemplazarlo por `6397550e14d36fc51b5049e28c40876f`.
3. **Cookies:** seleccionar el mismo dominio, doble clic en el valor de la cookie (`cookie_challenge`) y poner el mismo hash `6397550e14d36fc51b5049e28c40876f`.
4. Apretar **Validar**.

Alternativa por consola (hace lo mismo de una sola vez, pisando todas las claves y cookies):

```js
const h = "6397550e14d36fc51b5049e28c40876f";
Object.keys(localStorage).forEach(k => localStorage.setItem(k, h));
document.cookie.split(";").forEach(c => {
  const name = c.split("=")[0].trim();
  if (name) document.cookie = name + "=" + h + "; path=/";
});
```

## 3. Resultado

Cookie y localStorage quedaron con el valor `6397550e14d36fc51b5049e28c40876f`. La plataforma validó el reto:

```
DESAFÍO RESUELTO: 2a67fed05c1362c6f39e7ddb95d96101
```

![Evidencia — Inspector Challenge resuelto: cookie con el md5 de "hackertech" y mensaje "DESAFÍO RESUELTO"](localandcookies_evidencia.png)

## 4. Clasificación y lección

| Aspecto | Categoría |
|---|---|
| Confianza en datos del lado cliente (cookie / localStorage) para una decisión de seguridad | A04:2021 — Insecure Design / A05:2021 — Security Misconfiguration |
| Falta de validación en servidor de valores manipulables por el usuario | CWE-602 (Client-Side Enforcement of Server-Side Security) / CWE-565 (Reliance on Cookies without Validation) |

**Lección:** nunca confiar en valores de `localStorage` o cookies para controles de seguridad. El usuario los edita libremente desde el inspector. Toda validación sensible (autenticación, autorización, flags de acceso) debe hacerse y verificarse **del lado del servidor**; las cookies de sesión deben ir firmadas/encriptadas (`HttpOnly`, `Secure`, `SameSite`) y nunca contener lógica que el cliente pueda falsificar.
