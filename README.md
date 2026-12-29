<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/portada-oscuro.svg">
  <img src=".github/readme/portada-claro.svg" alt="Seguidor de línea" width="100%">
</picture>
</p>

Programa en Python con el que un dron DJI Tello sigue una pista por su cuenta, usando solo su cámara.

<p>
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/tecnologias-movil.svg">
  <img src=".github/readme/tecnologias.svg" alt="Python, OpenCV, NumPy, DJI Tello">
</picture>
</p>

[Cómo funciona](#como-funciona) · [Cómo volarlo](#como-volarlo)

![Un DJI Tello en vuelo junto a la línea amarilla de la pista](.github/readme/pista.jpg)

## <img src=".github/readme/icono-dron.svg" alt="" width="30" align="top"> Qué es

Lo programamos para la categoría de seguidor de línea con drones del **Mechatronics Grand Prix** (MGP), un torneo de drones y robótica que organiza el Tecnológico de Monterrey en distintos campus. El dron despega, baja cerca del piso y recorre la pista sin que nadie lo controle.

Competimos en dos ediciones y subimos al podio en ambas:

| 🥉 3.er lugar | 🥈 2.º lugar | El pizarrón de Toluca |
|:---:|:---:|:---:|
| <img src=".github/readme/podio.jpg" alt="El equipo con playeras de Borregos y sus medallas en el campus San Luis Potosí"> | <img src=".github/readme/equipo.jpg" alt="El equipo de San Luis Potosí con sus medallas en el campus Toluca"> | <img src=".github/readme/pizarron.jpg" alt="El equipo junto al pizarrón de resultados, donde Drone4All de San Luis Potosí aparece en segundo lugar"> |
| Campus San Luis Potosí<br>Febrero-junio 2023 | Campus Toluca<br>Agosto-diciembre 2023 | Resultados de la pista<br>de drones autónomos |

<a name="como-funciona"></a>

## <img src=".github/readme/icono-camara.svg" alt="" width="30" align="top"> Cómo funciona

Con cada imagen de la cámara, el programa:

1. **Separa la línea del piso** por su color, con los valores HSV de la calibración.
2. **Busca su centro** y mueve el dron de lado para quedar encima.
3. **Divide la imagen en tres sensores** y mira en cuáles aparece la línea para decidir el giro.

| Sensores | Giro |
|:---:|---|
| <img src=".github/readme/icono-sensor-100.svg" alt="100" width="56"> | Fuerte a la izquierda |
| <img src=".github/readme/icono-sensor-110.svg" alt="110" width="56"> | Suave a la izquierda |
| <img src=".github/readme/icono-sensor-010.svg" alt="010" width="56"> | Sigue derecho |
| <img src=".github/readme/icono-sensor-011.svg" alt="011" width="56"> | Suave a la derecha |
| <img src=".github/readme/icono-sensor-001.svg" alt="001" width="56"> | Fuerte a la derecha |

Si la línea no aparece o cubre los tres sensores, el dron sigue sin girar.

<a name="como-volarlo"></a>

## <img src=".github/readme/icono-despegue.svg" alt="" width="30" align="top"> Cómo volarlo

Necesitas Python 3 y un DJI Tello con batería. Conecta la computadora a la red wifi del dron.

```bash
git clone https://github.com/ErickinSegura/seguidor-de-linea.git
cd seguidor-de-linea
pip install djitellopy opencv-python numpy
```

1. **Calibra el color:** corre `python colorpicker.py` y mueve los controles hasta que solo se vea la línea. La terminal muestra los seis valores; cópialos y cierra con `Ctrl + C`.
2. **Pégalos** en `hsvVals`, al inicio de `seguidor.py`.
3. **Despega:** coloca el dron sobre la línea y corre `python seguidor.py`.

> [!WARNING]
> El programa no aterriza solo. Para terminar, deténlo con `Ctrl + C` y corre `python Muerte.py`, que hace aterrizar el dron.

Ayuda tener buena luz y un piso que no refleje. Para ajustar el vuelo, cambia `fSpeed` (velocidad), `sensibilidad` (movimiento lateral) y `weights` (fuerza de los giros).

## <img src=".github/readme/icono-equipo.svg" alt="" width="30" align="top"> Equipo

[Erick Segura Sánchez](https://github.com/ErickinSegura), [Abdiel Vicencio Antonio](https://github.com/Pezcadoo31), [Andrés Daniel Barker Narváez](https://github.com/ADBarNar) y [Sergio Aarón Hernández Orta](https://github.com/DarkFireM9).

![El equipo de drones con la mascota de los Borregos, bajo la Campana de la Victoria](.github/readme/campana.jpg)

*Todo el equipo de drones, no solo el de seguidor de línea, en la Campana de la Victoria del campus San Luis Potosí.*

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pie-oscuro.svg">
  <img src=".github/readme/pie-claro.svg" alt="" width="100%">
</picture>
</p>
