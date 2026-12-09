# Pendientes — Gemelo Fiscal

## 1. Cambios pendientes en la app (Google Play y Apple App Store)

### Consentimiento expreso y divulgación destacada para datos financieros
- **Qué falta en la app:** Mostrar una divulgación destacada previa y recabar consentimiento expreso del usuario antes de tratar información fiscal, financiera o patrimonial.
- **Por qué se exige:** Google Play clasifica la información financiera como dato personal y sensible y exige divulgación destacada (*prominent disclosure*) y consentimiento afirmativo dentro de la app (no basta con el aviso de privacidad). En México, la LFPDPPP exige consentimiento expreso para datos financieros o patrimoniales.
- **Fuente oficial:** [Google Play Console Help — User Data](https://support.google.com/googleplay/android-developer/answer/10144311)

### Aviso y permiso antes de enviar el chat escrito a inteligencia artificial
- **Qué falta en la app:** La voz con OpenAI ya solicita consentimiento, pero falta mostrar aviso claro y pedir permiso explícito al usuario antes de enviar sus mensajes del chat escrito a terceros de inteligencia artificial.
- **Por qué se exige:** Apple (§5.1.2(i)) exige informar qué tercero de IA recibe los datos y qué datos se envían, y obtener permiso explícito antes de compartirlos. Google Play exige declarar con exactitud el intercambio de datos en *Data safety*.
- **Fuentes oficiales:**
  - [Apple App Review Guidelines — §5.1.2(i) Data Use and Sharing](https://developer.apple.com/app-store/review/guidelines/#data-use-and-sharing)
  - [Google Play Console Help — User Data](https://support.google.com/googleplay/android-developer/answer/10144311)

## 2. Nota sobre el texto de `index.html`

Por decisión del dueño se omitieron datos específicos que aún no se definían (como plazos de conservación y respuesta ARCO, proveedores de chat escrito y hospedaje, países, medidas concretas de seguridad y notificaciones adicionales) para publicar una página limpia y sin huecos. Conviene revisar el aviso con un abogado o equipo legal para validar el cumplimiento integral de la LFPDPPP y las tiendas.

## 3. Recomendación (no obligatoria sin creación de cuenta en la app)

- **Eliminación de cuenta y datos:** Al no permitir crear cuentas desde la app (solo iniciar sesión con cuentas creadas fuera), no aplica la obligación de eliminación in-app ni URL web de [Google Play (`13327111`)](https://support.google.com/googleplay/android-developer/answer/13327111) ni de [Apple §5.1.1(v)](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage) (debe declararse en *Data safety* que la app no permite crear cuentas). Se conserva en `index.html` la solicitud por correo (`app@cistem.com.mx`).
