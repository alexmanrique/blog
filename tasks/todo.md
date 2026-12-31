# Pendiente del blog (a 2026-12-08)

## Bugs
- [ ] Disqus: `_config_prod.yml` usa el shortname `disqus_ToBQPiwQxS` y `_config.yml` usa `alexman`. Confirmar el real en el panel de Disqus.

## SEO y contenido
- [ ] Enviar `https://alexmanrique.com/blog/sitemap.xml` en Search Console (manual).
- [ ] Añadir `description` a los posts (ninguno de 96 la tiene). Empezar por los más visitados.
- [ ] Repartir categorías (81 de 96 son `development`). Ojo: cambiar la categoría cambia la URL.
- [ ] Añadir `image` a los 30 posts que no la tienen.

## Diseño y rendimiento
- [ ] Comprimir imágenes pesadas (`images/retrospective.png` 3,5 MB y otras de 1 MB o más).
- [ ] Formulario de Mailchimp con fondo blanco sobre el tema oscuro.

## Limpieza y seguridad
- [ ] Revisar alertas de Dependabot (15: 2 altas, 3 moderadas, 10 bajas).
- [ ] Revisar los 17 borradores de `_drafts/`.
- [ ] `_pages/` no se publica: revisar y borrar.
- [ ] `CLAUDE.md` modificado sin commit; además dice Jekyll 3.9 y ahora es 3.10.

## Comprobar en la web publicada
- [ ] Portada muestra la lista de posts con fecha.
- [ ] `/blog/tasks/todo.html` y `/blog/CLAUDE.html` dan 404.

## Decidido, no tocar
- Mailchimp (formulario y script `mcjs`) se queda.
- Analytics y `mcjs` siguen cargando sin consentimiento previo (decisión del 2026-12-08).
