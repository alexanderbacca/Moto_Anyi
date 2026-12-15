# 🏍️ Moto_Anyi — Catálogo Interactivo de Motos (Colombia)

Aplicación web estática, autocontenida y optimizada para móviles (*mobile-first*) para comparar, clasificar, priorizar y evaluar en grupo **35 referencias de motocicletas disponibles en Colombia**, organizadas en 6 grupos de marcas:

1. **Auteco y TVS (y Victory)** — 8 referencias
2. **AKT Motos (y NIU)** — 7 referencias
3. **Hero Honda (incluye Kymco Agility 125)** — 8 referencias
4. **Fratelli** — 6 referencias
5. **Suzuki** — 4 referencias
6. **Yamaha** — 2 referencias

## ✨ Funcionalidades Principales

- **Clasificación persistente (`localStorage`):** marca cada moto como ❤️ *Me gusta*, ⭐ *Interesante*, ✖ *Descartada* o ⚪ *Sin clasificar*. Todo se guarda automáticamente en el navegador (`motos_col_statuses_v1`).
- **Orden de prioridad (`🎯 Mi Prioridad`):** las motos marcadas como *Me gusta* o *Interesante* ingresan automáticamente a tu lista personal (#1, #2, #3...) en `motos_col_priority_v1`, reordenable con `▲`, `▼` o selector numérico.
- **Filtros, buscador y ordenamiento móvil:** pestañas con contadores en tiempo real, buscador instantáneo, filtros por marca y transmisión, y ordenamiento por precio, altura del sillín o despegue del suelo.
- **Precios y reseñas:** comparación entre Precio Almacén y Precio En Línea (incluyendo bonos y financiación ProgreSER / Brilla) más enlace directo a reseñas en YouTube.
- **Historial, Deshacer y Modo Claro/Oscuro:** registro cronológico de cambios, notificación flotante (*Toast*) con botón *Deshacer*, exportación de favoritas y cambio de tema persistente.

## 🤝 Cómo Compartir y Evaluar en Grupo (`#voto=...`)

1. Clasifica al menos una motocicleta en el catálogo.
2. Pulsa **Compartir** para generar un enlace directo con tu clasificación y orden de prioridad codificados en Base64 URL-safe (`#voto=MOTO1:...`) o un código compacto para copiar y pegar. En móviles también puedes usar el botón nativo de compartir (`navigator.share`).
3. Cuando otra persona abre el enlace compartido (o pega el enlace/código en **Votos → 📥 Pegar enlace/código**), el sistema muestra una vista previa y pide asignar un nombre para guardar o actualizar su votación.
4. En **Votos → 👥 Clasificaciones** puedes ver el resumen y Top 3 de cada participante, borrar votos o pulsar **🔄 Pedir actualización** para copiar un mensaje listo para WhatsApp.
5. En **Votos → 🏆 Resumen Promedio** se calcula automáticamente el ranking grupal con la fórmula ponderada:
   - ❤️ *Me gusta*: `+3.0` puntos + bono de prioridad (hasta `+2.0` proporcional a su posición `#1 ... #N`).
   - ⭐ *Interesante*: `+1.5` puntos + bono de prioridad (hasta `+2.0` proporcional a su posición `#1 ... #N`).
   - ✖ *Descartada*: `-2.0` puntos.
   - Puntaje final: promedio \(\bar{P} = \frac{\sum P}{N_{\text{participantes}}}\) con desglose individual por persona.

## 🚀 Despliegue Automático

### GitHub Pages
Este repositorio incluye `.nojekyll` y un flujo de GitHub Actions (`.github/workflows/deploy-pages.yml`) para publicar el sitio estático automáticamente desde la rama `main`:
1. Ve a **Settings → Pages** en este repositorio.
2. En **Source**, selecciona **GitHub Actions** (o **Deploy from a branch → `main` / `(root)`**).
3. El sitio quedará disponible en `https://alexanderbacca.github.io/Moto_Anyi/` y conservará intactos los enlaces compartidos `#voto=...`.

### Cloudflare Pages
Para tener despliegue automático también en Cloudflare Pages:
1. Inicia sesión en [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages → Create → Pages → Connect to Git**.
2. Selecciona el repositorio `alexanderbacca/Moto_Anyi`.
3. En configuración de compilación (*Build settings*):
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(dejar vacío)*
   - **Build output directory:** `/` *(o `.`)*
4. Haz clic en **Save and Deploy**. Cada `git push` a `main` actualizará automáticamente tu sitio en Cloudflare Pages (`*.pages.dev`).
