# FilaLab

Simulador sencillo para comparar líneas de espera. Abre `index.html` en un navegador; no requiere instalar nada.

## Uso

1. Indica llegadas (λ), servicio (μ), servidores y duración.
2. Pulsa **Simular y comparar los 4 modelos**. La animación inicia despacio; usa el control de velocidad para ajustarla entre ×0.1 y ×5.
3. Elige FIFO, LIFO, SIRO o Prioridad para ver la animación.
4. Descarga el CSV o imprime el reporte como PDF.

## Qué incluye

- Animación más pausada: los clientes llegan, avanzan por la fila, pasan a un servidor y salen al ser atendidos. Ajusta la velocidad desde ×0.1 (más lenta) hasta ×5 (más rápida).
- Colores por prioridad: alta en rojo, media en amarillo y baja en azul.
- Distribución aleatoria de prioridades: 20% alta, 30% media y 50% baja.
- Comparación de clientes atendidos, espera media, servicio, tiempo total y fila máxima.
- Tiempos por cliente: llegada, inicio de servicio, espera y permanencia.
- Indicadores M/M/c: λ, μ, ρ, P₀, P₁, P₂, L, Lq, W y Wq.
- Conclusión sobre la estabilidad del sistema.

Las simulaciones usan llegadas Poisson, servicio exponencial y hasta 8 servidores. Se generan hasta 2,000 clientes por ejecución. Si ρ ≥ 1, el sistema no tiene estado estable.

## Subir a GitHub Pages

Sube `index.html` y `README.md` a la raíz de un repositorio. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.