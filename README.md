# worddatabase-es

Lista de 20.000 palabras en español ordenadas por frecuencia, lista para word-games (por ejemplo WordBomb).

- `20k_es.txt` — una palabra por línea, orden de frecuencia descendente.
- Normalización aplicada sobre la lista de frecuencia original:
  - minúsculas, sin tildes (á→a, é→e...), ñ conservada
  - solo letras `a-z` + `ñ`, largo 3–16
  - deduplicada después de normalizar (colisiones por tildes fusionadas)

## Fuente

Derivada de la lista de frecuencia en español `es_50k.txt` del proyecto
[FrequencyWords](https://github.com/hermitdave/FrequencyWords) (corpus
OpenSubtitles + Wikipedia), recortada a las 20.000 primeras entradas útiles
tras la normalización. Verificá la licencia de esa fuente antes de
redistribuir.

## Uso

URL raw (mismo formato que worddatabase de its-jonas):

```
https://raw.githubusercontent.com/<tu-usuario>/worddatabase-es/main/20k_es.txt
```

Una palabra por línea, sin comas ni espacios.
