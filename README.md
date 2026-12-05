# Páginas legales para Meta for Developers

Sitio estático con los tres documentos que pide el App Dashboard de Meta antes de publicar una app:

| Documento | Archivo | Campo en Meta |
|---|---|---|
| Política de Privacidad | `privacidad.html` | Privacy Policy URL |
| Términos del Servicio | `terminos.html` | Terms of Service URL |
| Eliminación de datos | `eliminar-datos.html` | User Data Deletion / Data Deletion Instructions URL |

`index.html` es el índice que enlaza los tres.

## Personalizar

Los textos son genéricos: no mencionan una marca ni un producto. El correo de contacto ya está configurado como `tifloleo@gmail.com` en los cuatro archivos HTML. Si cambia, reemplazalo preservando UTF-8 (PowerShell 5.1 `Set-Content` escribe ANSI y rompe los acentos; usá `[IO.File]::WriteAllText` con `UTF8Encoding($false)`).

Después ajustá lo que no aplique a tu caso:

- `privacidad.html` §6: proveedores que realmente usás (hosting, email, analítica, pagos).
- `privacidad.html` §8: plazos de conservación según tu operación.
- `terminos.html` §8 y §10: condiciones comerciales y de reembolso.
- `terminos.html` §16: ley y jurisdicción aplicables.

Los documentos son una base razonable, no asesoramiento legal. Si operás en varias jurisdicciones o tratás datos sensibles, hacelos revisar por un profesional.

## Ícono de la app

`app-icon.png` es el ícono que Meta exige en **Settings → Basic → App Icon**: 1024×1024 px, PNG, fondo oscuro a sangre, sin marcas ni logos de Meta. Se sube arrastrando el archivo en el App Dashboard, no por URL.

## Publicar en GitHub Pages

El sitio ya está servido desde la rama `main`, carpeta raíz (`/`). Para republicar después de un cambio:

```bash
git add -A
git commit -m "docs: update legal pages"
git push
```

GitHub Pages tarda hasta 10 minutos en reflejar el cambio.

## Estructura

```
.
├── index.html
├── privacidad.html
├── terminos.html
├── eliminar-datos.html
├── app-icon.png
├── assets/
│   └── styles.css
└── .nojekyll
```

Sin dependencias, sin build, sin JavaScript. Cualquier hosting estático sirve (Netlify, Cloudflare Pages, Vercel) si más adelante querés moverlo.
