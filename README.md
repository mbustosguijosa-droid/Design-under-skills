# Design-under-skills

**Detalles de oficio:** una skill para Claude con veinte detalles de transiciones y UI/UX que hacen que una interfaz se sienta cuidada: el tema que se extiende como tinta, las cifras que ruedan, el visto que se dibuja, la ficha que crece desde su sitio…

Cada detalle trae cuándo usarlo, cómo hacerlo y qué evitar. Los dieciséis primeros traen además código que se puede copiar, probado en Chromium con ratón, dedo y teclado.

## Verlos

Descarga [`demo.html`](skills/detalles-de-oficio/assets/demo.html) y ábrelo en el navegador. Es un solo archivo, sin instalar nada.

## Instalarla

**En la app de Claude:** descarga [`detalles-de-oficio.skill`](detalles-de-oficio.skill) y súbelo donde gestionas tus skills.

**En Claude Code**, estas dos órdenes, una después de la otra:

```
/plugin marketplace add mbustosguijosa-droid/Design-under-skills
```

```
/plugin install detalles-de-oficio@detalles-de-oficio
```

**A mano:** copia la carpeta `skills/detalles-de-oficio` dentro de `~/.claude/skills/` para tenerla en todos tus proyectos, o dentro de `.claude/skills/` de un proyecto para tenerla solo en ese.

## Usarla

Claude la usa solo cuando trabajas en una interfaz. También puedes pedirla:

> Repasa esta pantalla con detalles-de-oficio y dime qué falta.

## De dónde sale

Las ideas vienen de dos vídeos de [@theecommguy](https://www.instagram.com/theecommguy/) en Instagram: «10 High Craft Transitions AI Won't Do Unless You Ask, part 2» y «10 Design tips for better UI/UX». Los textos, las medidas, los límites y el código son propios. No es un proyecto oficial suyo ni cuenta con su aval.

## Licencia

MIT. Puedes usarla, cambiarla y compartirla.
