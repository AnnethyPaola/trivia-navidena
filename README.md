# Trivia Navideña

Juego de trivia y encuestas en vivo estilo Kahoot, con tema navideño. La anfitriona proyecta la partida y las jugadoras responden desde su celular con un PIN o un código QR, sin crear cuenta.

## Cómo se usa

- **Jugadoras:** abren el link del sitio (o escanean el QR) y escriben el PIN.
- **Anfitriona:** abre `tu-sitio/#anfitriona` y entra con su correo y contraseña de Firebase.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app (no necesita compilarse). |
| `config.js` | Conexión con Firebase (datos públicos por diseño, sin contraseñas). |
| `netlify.toml` | Le dice a Netlify que publique la raíz y que no guarde en caché la app ni la configuración. |

## Servicios

- **Netlify:** publica el sitio cada vez que hay un cambio en este repositorio.
- **Firebase (plan gratis):** Authentication (anónima para las jugadoras, correo y contraseña para la anfitriona) y Realtime Database para las partidas en vivo y para guardar juegos, preguntas y fotos. Las reglas de la base de datos están en la app, en **⚙️ Conexión → Copiar reglas**.

## Seguridad

- Ninguna contraseña está en este repositorio ni en la página: la cuenta de la anfitriona vive en Firebase Authentication.
- Las reglas de la base de datos solo dejan que cada anfitriona lea y escriba su propia biblioteca (`libs/{uid}`), y solo una cuenta con correo y contraseña puede abrir partidas.
- Después de crear la cuenta de anfitriona, desactiva el registro de cuentas nuevas en Authentication → Configuración → Acciones del usuario.
