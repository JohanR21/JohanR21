# Johan Rave Trochez

Ingeniería web defensiva · arquitectura estática segura · verificación por caja negra (OWASP ASVS).

Construyo sitios con la menor superficie de ataque posible y documento cada control para que cualquiera
pueda comprobarlo desde afuera, sin acceso al código ni al servidor.

## Proyecto destacado

### Obsidiana Barber Club · Web Blindada (`v1.0.1`)

Plantilla web estática con meta OWASP ASVS 4.0.1 Nivel 1, verificable por caja negra.

- [Demo en vivo](https://obsidiana-barber-demo.pages.dev/)
- [Caso de estudio](https://johanrave-portfolio.pages.dev/proyectos/obsidiana-web-blindada)
- [Repositorio del portafolio](https://github.com/JohanR21/johanrave-portfolio)

**Arquitectura**

- Sitio estático en Astro: sin login, base de datos, formularios ni backend.
- Cloudflare Pages con despliegue manual y manifiesto SHA-256 por release.
- CSP `script-src 'self'` + Trusted Types `'none'`; cero terceros, cero cookies.
- 7,6 KB de JS propio como mejora progresiva: todo funciona sin JavaScript.
- El build falla ante scripts inline, `innerHTML`, URLs fuera de lista blanca o metadatos en imágenes.

**Resultados verificables** (`v1.0.1`, 19-dic-2026)

| Verificación | Resultado |
| --- | --- |
| Mozilla HTTP Observatory | A+ (125/100, 12/12 pruebas) |
| PageSpeed Insights (móvil y escritorio) | 100 en Rendimiento, Accesibilidad y Recomendaciones |
| Integridad remota vs. manifiesto | 54/54 archivos coinciden (producción y preview) |
| Pruebas automatizadas | 376/376 |
| Metadatos en imágenes (incl. C2PA) | 0 en 37 imágenes |

Incluye modelo de amenazas STRIDE, pruebas pasivas bajo un acuerdo de alcance alineado con la
Ley N.º 21.459 y registro explícito de desvíos y riesgos residuales.

## Stack y herramientas

- **Web:** Astro, HTML/CSS/JS moderno, Node.js
- **Despliegue:** Cloudflare Pages
- **Seguridad:** OWASP ASVS 4.0.1, CSP, Trusted Types
- **Verificación:** `openssl`, `curl`, `exiftool`
- **Entorno:** Linux, Git

## En construcción

**Obsidiana V2:** reservas con Cloudflare Workers + D1, con meta OWASP ASVS 5.0 Nivel 2.

## Contacto

- Portafolio: [johanrave-portfolio.pages.dev](https://johanrave-portfolio.pages.dev)
