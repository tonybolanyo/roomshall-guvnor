# Roomshall Guv'nor - Especificaciones Técnicas

## Arquitectura

```text
Guitarra → VOL → Guv'nor Preamp (OPA2134)
   ↓
Tone Stack (B/M/T) → MASTER → LM386 Power (0.5W)
   ↓
Direct Out → Tarjeta Sonido (grabación)
```


## Rendimiento

- Potencia: 0.5W RMS @ 8Ω
- Respuesta: 80Hz-8kHz (-3dB)
- Distorsión: <1% clean, 20-40% crunch
- Alimentación: 9V DC (pila)
