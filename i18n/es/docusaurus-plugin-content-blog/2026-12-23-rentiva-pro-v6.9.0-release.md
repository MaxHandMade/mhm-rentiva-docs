---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Precios por periodo para un vehículo y días mínimos por periodo"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

La versión 6.9.0 se apoya en el calendario de precios de MHM Rentiva 6.7.0: un vehículo puede tener su propio precio en una temporada o un periodo especial, y un periodo puede exigir un número mínimo de días de alquiler. **Actualiza primero MHM Rentiva (Lite) a la 6.7.0 y después Pro:** junto a un Lite anterior, Pro 6.9.0 se desactiva con un aviso. Pro no ejecuta ningún paso de base de datos en esta actualización. Los sitios con licencia ven en la pantalla Plugins, debajo de MHM Rentiva Pro, que la 6.9.0 está disponible; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Precios por periodo para un vehículo

La pantalla de edición del vehículo tiene una nueva caja **Precios por periodo**. En cada temporada y cada periodo especial próximo, el vehículo sigue la regla general, tiene su propio multiplicador (de 0,1 a 100) o un precio diario fijo. El resultado de un día se muestra mientras escribes.

![Cuadro Precios por periodo de un vehículo: precio diario fijo en verano y otro multiplicador en Navidad](/img/docs/screens/pricing-calendar-vehicle-periods-es.webp)

Ejemplo: un vehículo cuesta 1950 al día y tiene un precio fijo de verano de 2800. Cinco días en julio cuestan 14 000. Al precio fijo no se le aplica el multiplicador del día de la semana, y el vehículo necesita su propio precio diario.

## Días mínimos de un periodo

Los formularios de temporada y de periodo especial tienen el campo **Días mínimos**. Un alquiler con al menos un día cobrado en el periodo necesita esa cantidad de días; si toca más de un periodo, se aplica el valor más alto. Con 3 días para el verano, se rechaza un alquiler de dos días en julio.

Ambas opciones solo se aplican mientras los precios de temporada están activados en el calendario. Consulta [Pro: días mínimos y precios por periodo de cada vehículo](/docs/features-usage/pricing-calendar#pro).

## Cambios de vehículo

Un cambio se rechaza cuando el nuevo vehículo incumple la duración mínima o máxima que el anterior cumplía. El mensaje remite a la pantalla de edición de la reserva, donde el personal puede guardar fuera de las reglas. Los traslados están exentos.

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
