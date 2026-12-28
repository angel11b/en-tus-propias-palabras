<p align="center">
<img src="docs/assets/hero.svg" alt="En tus propias palabras: Claude te dice qué entendió y espera tu sí" width="820">
</p>

## About

Skill para Claude que evita trabajos mal entendidos. Antes de empezar un encargo, Claude te dice **con sus propias palabras** qué entendió y espera tu «sí».

Responde seis puntos: **Tu meta · El problema · Lo que voy a hacer · Lo que no voy a hacer · Lo que supuse · Me falta saber** (máximo tres preguntas).

## Inicio rápido

En una sesión de Claude Code:

```
/plugin marketplace add angel11b/en-tus-propias-palabras
/plugin install en-tus-propias-palabras@adsmastery-palabras
```

**En claude.ai:** Personalizar → Plugins → Agregar marketplace → pega la URL de este repositorio.

**A mano:** copia la carpeta `skills/en-tus-propias-palabras/` en `~/.claude/skills/`.

## Cuándo se activa

| Sí | No |
|---|---|
| Instrucciones largas, con varias partes o de dos lecturas | Charla y preguntas de dato |
| Trabajos que cuesta rehacer | Tareas claras de un paso que se rehacen fácil |
| Cuando preguntas «¿me entendiste?» | |

Si dices **«dale sin preguntar»**, trabaja directo. Eso no autoriza gastar, publicar, enviar ni borrar.

El ejemplo completo está en [`SKILL.md`](skills/en-tus-propias-palabras/SKILL.md).

## Licencia

MIT — Úsala, regálala, adáptala.

---

<sub>Hecha por **Angel · Adsmastery** · Hecha en Perú</sub>
