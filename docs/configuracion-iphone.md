# Configurar la cuenta de correo en iPhone

Guía para añadir la cuenta **guidraulic@gmail.com** en la app **Mail** del
iPhone/iPad. Al ser una cuenta de Gmail, tienes dos opciones. La **opción A**
(recomendada) es la más sencilla y segura.

---

## Opción A — Añadir Gmail automáticamente (recomendado)

1. Abre **Ajustes** (Settings) en el iPhone.
2. Baja hasta **Aplicaciones → Mail** (en iOS antiguos: **Contraseñas y cuentas**
   o **Mail → Cuentas**).
3. Pulsa **Cuentas → Añadir cuenta**.
4. Selecciona **Google**.
5. Introduce la dirección: `guidraulic@gmail.com` y pulsa **Siguiente**.
6. Escribe la contraseña de la cuenta de Google.
   - Si tienes la **verificación en dos pasos** activada, Google te pedirá
     confirmar en tu dispositivo o introducir un código.
7. Elige qué quieres sincronizar (**Mail**, Contactos, Calendarios, Notas) y
   pulsa **Guardar**.

La cuenta aparecerá en la app **Mail** en unos segundos.

---

## Opción B — Configuración manual (IMAP/SMTP)

Usa esta opción solo si necesitas configurar los servidores a mano.

### Requisito: contraseña de aplicación

Gmail **no** permite usar tu contraseña normal en configuraciones IMAP manuales
si tienes la verificación en dos pasos. Debes generar una **contraseña de
aplicación**:

1. Entra en <https://myaccount.google.com/security> desde un navegador.
2. Activa la **Verificación en dos pasos** si no lo está.
3. Ve a **Contraseñas de aplicaciones** y genera una para "Correo / iPhone".
4. Google te dará una contraseña de 16 caracteres. **Úsala en lugar de tu
   contraseña** en los pasos siguientes.

### Pasos en el iPhone

1. **Ajustes → Aplicaciones → Mail → Cuentas → Añadir cuenta → Otra**.
2. Pulsa **Añadir cuenta de correo** e introduce:
   - **Nombre**: el nombre que verán los destinatarios.
   - **Correo**: `guidraulic@gmail.com`
   - **Contraseña**: la contraseña de aplicación de 16 caracteres.
   - **Descripción**: p. ej. `Gmail`.
3. Pulsa **Siguiente** y selecciona **IMAP**.

### Servidor de correo entrante (IMAP)

| Campo                | Valor              |
|----------------------|--------------------|
| Nombre del host      | `imap.gmail.com`   |
| Nombre de usuario    | `guidraulic@gmail.com` |
| Contraseña           | contraseña de aplicación |
| Puerto               | `993`              |
| SSL/TLS              | Activado           |

### Servidor de correo saliente (SMTP)

| Campo                | Valor              |
|----------------------|--------------------|
| Nombre del host      | `smtp.gmail.com`   |
| Nombre de usuario    | `guidraulic@gmail.com` |
| Contraseña           | contraseña de aplicación |
| Puerto               | `465` (SSL) o `587` (TLS) |
| SSL/TLS              | Activado           |

4. Pulsa **Siguiente**; el iPhone verificará la configuración y guardará la
   cuenta.

---

## Comprobación

1. Abre la app **Mail**.
2. Selecciona la cuenta y desliza hacia abajo para actualizar la bandeja de
   entrada.
3. Envía un correo de prueba a ti mismo para verificar el envío (SMTP) y la
   recepción (IMAP).

---

## Problemas frecuentes

- **"No se puede verificar la identidad del servidor"**: acepta el certificado o
  revisa que los nombres de host sean exactamente `imap.gmail.com` y
  `smtp.gmail.com`.
- **Contraseña rechazada**: casi siempre es porque estás usando la contraseña
  normal en vez de una **contraseña de aplicación** (Opción B).
- **No se envían correos**: revisa que el puerto SMTP sea `465` o `587` y que
  SSL esté activado.
- **Correo antiguo no aparece**: en **Ajustes → Mail → Cuentas → (la cuenta) →
  Mail** puedes ajustar cuántos días de correo sincronizar.
