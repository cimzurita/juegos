# Juegos

Página central de Monstruos del Clóset, Tercia y Tuercas: elegir juego, amigos, buzón, perfil, avatar, partidas de todos los juegos y ranking (por juego y global).

- `cuenta.js`: la única copia de las cuentas, amigos, partidas, ranking y repeticiones. Los juegos la cargan con `../juegos/cuenta.js`, así que esta página se publica antes que cualquier juego que dependa de un cambio suyo.
- `avatar.js` y `supabase-config.js`: los mismos que en los juegos.
- Ranking global: función `ranking_global` del esquema (`monstruos-closet/supabase/esquema.sql`): promedio del Elo de cada juego con 5 partidas en línea o más en el periodo.
- Al cambiar algo, sube `VERSION` en `sw.js` y `APP_VERSION` en `index.html`.
