# ESTADO — nextjs-airbnb-ui-clone

_Actualizado: 30 nov 2026, 19:00 CDMX (UTC-6), por el Curador de Ramas (Ignacio Fuentes). Rama integradora `curaduria/integracion-30nov`._

## Qué es
Mobile-first Airbnb UI clone with Next.js and React — 4Geeks Academy project

## Cómo arrancarlo
no hay script de arranque en la raíz; empezar por el README

## SHA de main previsto
- main antes del integrador: `de034738abbe3653a734e4bef46442b37e19da0a`
- punta del integrador sin este archivo: `de034738abbe3653a734e4bef46442b37e19da0a`
- Al fusionar el PR integrador, main queda con el contenido de esta rama (el SHA final lo da el merge de Dominick).

## Qué entra a main con este integrador
- Solo este ESTADO.md.

## PRs y ramas que siguen vivos y por qué
- PR #2 `signal-retrofit`: cadena: su base cursor/nextjs-airbnb-ui-clone-bb3b no está en main
- PR #1 `cursor/nextjs-airbnb-ui-clone-bb3b`: trabajo fuera de main no integrable automáticamente
- rama `cursor/nextjs-airbnb-ui-clone-bb3b`: 4Geeks: rama citada por el LMS/TRACKER
- rama `signal-retrofit`: 4Geeks: rama citada por el LMS/TRACKER

## Pendiente de la decisión de Miguel (después de fusionar)
- Nada.

## Qué secretos no van en el repo
- Claves de API (OpenAI, Anthropic, ElevenLabs, Google, etc.), tokens de GitHub y contraseñas: solo en variables de entorno o en el gestor de secretos.
- Archivos `.env` reales, correos personales, IDs de voz y audios de voces: fuera del repo.
- Si hace falta un ejemplo, `.env.example` con nombres de variables y sin valores.

## Dónde se retoma
- Dominick revisa y fusiona el PR integrador (sin force push).
- Después, con el sí de Miguel, se cierran/borran los elementos marcados; los que siguen vivos esperan lo indicado arriba.
