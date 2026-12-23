---
name: clima-local
description: Consulta el clima actual y el pronóstico de los próximos días para Ciudad de México (CDMX) por defecto, o para la ciudad que el usuario indique. Úsala cuando pida el clima, la temperatura, si va a llover, el pronóstico o "cómo está el tiempo".
argument-hint: "[ciudad opcional, ej. Madrid]"
allowed-tools: Bash(curl *)
---

# Clima local

Obtiene el clima desde [wttr.in](https://wttr.in), que no necesita API key. Responde siempre en español.

## Ubicación

- **Por defecto es Ciudad de México (CDMX), México.** Si el usuario no pasa nada, usa `Mexico+City`. No preguntes ni autodetectes la ubicación por IP.
- Si el usuario pasa una ciudad o lugar como argumento (`$ARGUMENTS`), úsala en lugar de la de por defecto.
- No uses datos personales del usuario (email, nombre, rutas del proyecto) en la petición. Solo se envía la ubicación.
- Codifica los espacios como `+` (por ejemplo `Buenos+Aires`).

## Pasos

1. Pide los datos en JSON, sustituyendo `<ubicacion>` por el argumento del usuario o por `Mexico+City` si no hay argumento:

   ```bash
   curl -s --max-time 15 "https://wttr.in/<ubicacion>?format=j1&lang=es"
   ```

   Ejemplo por defecto (CDMX):

   ```bash
   curl -s --max-time 15 "https://wttr.in/Mexico+City?format=j1&lang=es"
   ```

2. Si `curl` falla, da timeout o la respuesta no es JSON válido, dilo claramente y sugiere indicar la ciudad a mano. No inventes datos.

3. Del JSON usa estos campos:
   - `nearest_area[0]`: `areaName[0].value`, `region[0].value` y `country[0].value` para indicar qué ubicación se resolvió. Muéstrala siempre.
   - `current_condition[0]`: `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `winddir16Point`, `precipMM`, `uvIndex` y `lang_es[0].value` (o `weatherDesc[0].value`) para la descripción.
   - `weather[0..2]`: `date`, `mintempC`, `maxtempC` y `hourly[*].chanceofrain` (usa el máximo del día) para el pronóstico de 3 días.

## Formato de la respuesta

Breve y fácil de leer:

```
📍 <Ciudad, Región, País>
Ahora: <descripción>, <temp>°C (sensación <feels>°C)
Humedad <h>% · Viento <v> km/h <dir> · Lluvia <mm> mm · UV <uv>

Próximos días
- <fecha>: <min>°C – <max>°C, lluvia hasta <p>%
- <fecha>: ...
- <fecha>: ...
```

Termina con una línea de consejo solo si aplica, por ejemplo llevar paraguas si la probabilidad de lluvia es mayor al 50%, o protector solar si el UV es 6 o más.
