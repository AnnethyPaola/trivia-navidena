# Trivia Navideña

Juego de trivia y encuestas en vivo estilo Kahoot, con tema navideño. La anfitriona proyecta la partida y las jugadoras responden desde su celular con un PIN o un código QR, sin crear cuenta.

## Cómo se usa

- **Jugadoras:** abren el link del sitio (o escanean el QR) y escriben el PIN.
- **Anfitriona:** abre `tu-sitio/#anfitriona` y entra con su contraseña.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app (no necesita compilarse). |
| `config.js` | Conexión con Firebase y huella de la contraseña de anfitriona. Se genera desde la app en **⚙️ Conexión**. |
| `netlify.toml` | Le dice a Netlify que publique la raíz y que no guarde en caché la app ni la configuración. |

## Servicios

- **Netlify:** publica el sitio cada vez que hay un cambio en este repositorio.
- **Firebase (plan gratis):** Authentication anónima y Realtime Database para las partidas en vivo y para guardar juegos, preguntas y fotos. Las reglas de la base de datos están en la app, en **⚙️ Conexión → Copiar reglas**.
