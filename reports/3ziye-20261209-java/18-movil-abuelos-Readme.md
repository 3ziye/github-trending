<p align="center">
  <img src="docs/banner.png" alt="AbueloOS: un móvil que tus abuelos sí saben usar. Android para ellos, iPhone o Android para la familia. Gratis y open source." width="100%">
</p>

<p align="center">
  <a href="https://github.com/htsecurity/movil-abuelos/releases/latest"><img alt="Última versión" src="docs/badges/version.svg"></a>
  <a href="LICENSE"><img alt="Licencia MIT" src="docs/badges/licencia.svg"></a>
  <a href="#compilar"><img alt="Su móvil: Android 9 o superior" src="docs/badges/su-movil.svg"></a>
  <a href="#compilar"><img alt="La familia: iPhone con iOS 17 o Android 8" src="docs/badges/familia.svg"></a>
</p>

https://github.com/user-attachments/assets/cc6efa2a-49cb-4e83-a5f3-008a96c46759

<sub>1 minuto enseñando cómo funciona, con capturas reales y datos de ejemplo. Música original. Si no se reproduce: [descargar el vídeo](docs/abueloos-promo.mp4).</sub>

AbueloOS convierte un Android normal en un teléfono sencillo para personas mayores:
botones enormes con dibujos, las caras de la familia arriba, y nada que se pueda romper o desconfigurar.
AbueloOS Familia (iPhone o Android) deja a hijos y nietos ver cómo está y cambiarle cosas a distancia.

> *English:* AbueloOS turns a stock Android phone into a big-button, can't-break-it phone for elderly
> people, plus a family app (iPhone or Android) to check on it and change its settings remotely. MIT licensed.

**¿Lo quieres ya preparado?** Si no te apetece montarlo tú, apúntate a la
[lista de espera del móvil ya preparado](https://htsecurity.github.io/movil-abuelos/#lista) con tu correo o tu teléfono:
no pagas nada ahora, te contactamos cuando esté listo y decides entonces. **¿Te atascas montándolo?** Abre un
[issue](https://github.com/htsecurity/movil-abuelos/issues/new/choose) y te ayudamos. Los issues son públicos:
no pongas en ellos tu correo, tu teléfono ni datos de tu familia.

![AbueloOS en Android y AbueloOS Familia en iPhone](docs/capturas.jpg)

## Qué hace

**En su móvil (Android, AbueloOS)**

- Pantalla de inicio con 3 caras de la familia (marcación directa) y botones grandes:
  LLAMAR, FOTOS, CÁMARA, RADIO, WHATSAPP (si está instalado) y, si queda un hueco, AYUDA (llama al primer contacto).
- Pulsación «anti-roce»: un botón solo responde si se aprieta de verdad (≥ 95 ms), con clic y vibración.
- Teléfono a pantalla completa con letra gigante; manos libres al contestar.
- Si llama alguien de la familia marcado como «descolgar solo», lo anuncia en voz alta y descuelga.
- Bloqueo opcional de números desconocidos y ocultos, con «espera al médico» (3 h sin bloqueo).
- Avisos de medicinas a pantalla completa («¿Te la has tomado ya?»), con aviso suave después de una llamada.
- Cámara de 2 botones, con lupa 3× y linterna para leer letra pequeña.
- Radio de 4 emisoras con un solo toque.
- Modo silencio automático en lugares marcados (misa, médico) y vuelta al sonido al salir.
- Como «propietario del dispositivo» impide cambiar el idioma, poner modo avión, desinstalar apps o resetearlo.

**En el móvil de la familia (AbueloOS Familia, iPhone o Android)**

- Batería, si ya ha usado el móvil hoy y, si lo permite, dónde está.
- Contactos y orden de las caras de marcación rápida.
- Medicinas con su hora.
- Botones de su pantalla (radio, banco, WhatsApp) con vista previa en directo.
- Llamadas: manos libres, bloqueo de desconocidos, «espera al médico» y palabra secreta contra estafas.

Los cambios hechos en la app de la familia llegan a su móvil en el siguiente sincronizado (cada 3 minutos).

![AbueloOS Familia en Android: estado, contactos, medicinas y vista previa de su pantalla](docs/familia-android.jpg)

## ¿No sabes programar?

Puedes configurarlo con ayuda de [freevibe](https://github.com/htsecurity/freevibe), un agente de IA para la terminal
que funciona con modelos gratis, sin cuenta, sin clave y sin tarjeta. Ábrelo en la carpeta de este proyecto y pídele, por ejemplo,
«ayúdame a compilar AbueloOS y preparar el móvil de mi abuela». Por defecto te pide permiso antes de cambiar archivos o ejecutar comandos.

freevibe todavía está en desarrollo y le falta mucho trabajo. La idea es que programar con IA sea accesible para todo el mundo,
así que cualquier feedback es bienvenido: en sus [issues](https://github.com/htsecurity/freevibe/issues) o en los de este proyecto.

> *English:* not a developer? [freevibe](https://github.com/htsecurity/freevibe) is a free AI coding agent for the terminal
> that can walk you through the setup. It is still early and needs a lot of work; feedback is very welcome.

## Estructura

| Carpeta | Qué hay |
| --- | --- |
| `android/` | AbueloOS (Java, sin Gradle). `build.sh` compila con aapt2/javac/d8 en segundos. |
| `ios/` | AbueloOS Familia para iPhone (SwiftUI, iOS 17). Proyecto generado con XcodeGen. |
| `familia-android/` | AbueloOS Familia para Android 8 o superior (Java, sin Gradle, igual que `android/`). |
| `backend/supabase/migrations/` | Esquema de la base de datos (Supabase / Postgres). |
| `script