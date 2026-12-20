# Lotería Navidad (PWA, antes «Mis Décimos»)

- perfil: web-spa · estándares: v0.2.0
- Proyecto nuevo, personal. Angular 22 (standalone, signals, OnPush) + Dexie (IndexedDB) + Service Worker (`@angular/pwa`).
- Datos solo en el móvil (IndexedDB); nada se sube. La app no hace llamadas de red de datos (sin cámara ni OCR: se retiró porque no funcionaba en el móvil).
- Importes SIEMPRE en céntimos enteros (`importeCent`); formato con `formatoEuros`.
- Lógica pura en `src/app/core` (reparto, backup) con tests `*.spec.ts`; las páginas en `src/app/pages`.
- Textos de UI y errores en castellano; código en inglés/castellano de dominio como el existente.
- «Comprobar décimos» se eliminó a petición del usuario; el premio se introduce a mano en la ficha.
- Favorito = décimo que se juega todos los años: al crear un sorteo nuevo se copian como pendiente de compra (`favoritosParaAnio`).
- Compartir décimo usa la plantilla real `public/plantilla-decimo.png` (coordenadas en `PLANTILLA`, core/compartir.ts); sin imagen dibuja una tarjeta genérica.
- Comandos: `npm start`, `npm test -- --watch=false`, `npm run build`.
- Persona con `soyYo`: totales de Inicio e Informe cuentan solo mi parte (`miParteCent`/`miPremioCent`); lo sin asignar cuenta como mío; sin ninguna marcada se cuenta el décimo entero.
- Táctil: botones ≥ 44 px y `touch-action: manipulation` (global); los campos de importe guardan el texto escrito (no recalcular el `value` al teclear).
- Pestaña «Navidad»: primeros premios del sorteo en `Sorteo.premios`; reglas e importes por décimo de 20 € en `core/premios.ts` (sin pedrea), escalados al importe jugado. Se puede eliminar un sorteo (y sus décimos) desde Ajustes salvo el último.
- Reparto a grupo con `excluidos` (ids de miembros que no juegan ese décimo): usar siempre `miembrosActivos` en los cálculos. Compartir en Resumen es por persona.
