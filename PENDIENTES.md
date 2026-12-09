# Pendientes antes de publicar — Aviso de privacidad de Gemelo Fiscal

## 1. Datos faltantes en `index.html`

| Sección | Dato pendiente | Responsable |
| --- | --- | --- |
| 2. Datos que tratamos | Confirmar qué datos adicionales registra el servidor (IP, dispositivo, bitácoras, RFC, CFDI) o eliminar el punto | Técnico |
| 2. Datos que tratamos | Confirmar si se recaban o no datos personales sensibles | Legal / Empresa |
| 3. Finalidades | Definir finalidades secundarias que requieren consentimiento (o indicar "Ninguna") | Empresa / Legal |
| 3. Finalidades | Habilitar consentimiento expreso para datos financieros o patrimoniales en la app | Técnico / Legal |
| 4. Terceros | Proveedor de IA del chat escrito (ContaBot) y país donde procesa datos | Técnico |
| 4. Terceros | Proveedores de hospedaje y otros terceros (servicios, nube, analítica si existiera) y país | Técnico |
| 4. Terceros | Definir para cada tercero si es encargado o transferencia (y agregar casilla de aceptación si es transferencia) | Legal |
| 6. Derechos ARCO | Confirmar el plazo máximo legal de respuesta conforme a la LFPDPPP vigente | Legal |
| 7. Conservación y seguridad | Plazo de conservación de cuentas, conversaciones y respaldos | Empresa / Legal |
| 7. Conservación y seguridad | Medidas reales de seguridad del servidor y la app (cifrado en tránsito, control de acceso, etc.) | Técnico |
| 8. Inteligencia artificial | Confirmar leyenda: "Gemelo Fiscal no es el SAT ni está afiliada al gobierno" | Empresa / Legal |
| 9. Cambios al aviso | Definir si los cambios también se notifican por correo o aviso dentro de la app | Empresa / Legal |

## 2. Requisitos de Google Play y Apple App Store aún no cumplidos

### Consentimiento expreso y divulgación destacada para datos financieros
- **Brecha actual:** La app trata información fiscal, financiera o patrimonial, pero aún no muestra una divulgación destacada previa ni recaba consentimiento expreso antes de su tratamiento.
- **Qué exigen:** Google Play clasifica la información financiera como dato personal y sensible: cuando su recolección o transmisión no sea evidente o se comparta, exige una divulgación destacada (*prominent disclosure*) dentro de la app y una acción afirmativa de consentimiento antes de recolectar o enviar los datos (no basta con incluirlo en el aviso de privacidad). Además, en México la LFPDPPP exige consentimiento expreso para datos financieros o patrimoniales.
- **Fuente oficial:** [Google Play Console Help — User Data](https://support.google.com/googleplay/android-developer/answer/10144311)

### Envío de datos a inteligencia artificial de terceros
- **Brecha actual:** La voz con OpenAI ya pide consentimiento en la app, pero falta identificar al proveedor de IA del chat escrito (ContaBot), su país y obtener consentimiento explícito antes de enviar los datos del usuario a terceros de IA.
- **Qué exigen:** Apple exige informar claramente al usuario qué tercero de IA recibe los datos y qué datos se envían, y obtener permiso explícito antes de compartirlos; no basta aceptarlo en un aviso genérico al registrarse. Google Play exige declarar con exactitud el intercambio de datos en el formulario *Data safety* y reflejarlo en el aviso de privacidad.
- **Fuentes oficiales:**
  - [Apple App Review Guidelines — §5.1.2(i) Data Use and Sharing](https://developer.apple.com/app-store/review/guidelines/#data-use-and-sharing)
  - [Google Play Console Help — User Data](https://support.google.com/googleplay/android-developer/answer/10144311)

## 3. Recomendación (no obligatoria sin creación de cuenta en la app)

### Eliminación de cuenta y datos
- **Estado actual:** La app solo permite iniciar sesión con cuentas creadas fuera de ella; no incluye registro ni flujo de creación de cuenta. En `index.html` se conserva la solicitud de eliminación por correo (`app@cistem.com.mx`) para atender cancelaciones (derechos ARCO).
- **Por qué no es requisito obligatorio hoy:**
  - **Google Play:** La obligación de ofrecer eliminación dentro de la app y una URL web dedicada aplica únicamente a apps que permiten crear una cuenta desde la app (o dirigen a un flujo de creación de cuenta). En el formulario *Data safety* debe declararse que la app no permite crear cuentas; si en el futuro se agrega registro, pasará a ser obligatorio.
  - **Apple (§5.1.1(v)):** El requisito aplica a apps que soportan creación de cuentas; al no ofrecer creación de cuenta en la app, no es obligatorio bajo esta regla (aunque se recomienda ofrecerlo si en algún momento se habilita registro).
- **Fuentes oficiales:**
  - [Google Play Console Help — Understanding Google Play’s app account deletion requirements](https://support.google.com/googleplay/android-developer/answer/13327111)
  - [Apple App Review Guidelines — §5.1.1(v) Data Collection and Storage](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage)
  - [Apple Developer — Offering account deletion in your app](https://developer.apple.com/support/offering-account-deletion-in-your-app/)
