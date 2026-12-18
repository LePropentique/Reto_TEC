# Reto TEC: diseño de guías de onda para SFWM y MZI

Proyecto de fotónica integrada hecho durante el intercambio en el Tecnológico de Monterrey (2025). Tiene dos partes:

1. **Fuente de pares de fotones entrelazados.** Un algoritmo que busca la geometría de una guía de onda de Si₃N₄ que genera pares de fotones por mezcla espontánea de cuatro ondas (SFWM), con la señal en la banda C de telecomunicaciones (~1.55 µm).
2. **Interferómetro Mach-Zehnder (MZI) ajustable.** El diseño en Ansys Lumerical de acopladores direccionales y de un MZI que sirve como componente universal en computación cuántica fotónica. También incluye la simulación de una compuerta CNOT con una red de divisores de haz.

## Estructura del repositorio

```
Reto.ipynb                      Notebook principal (análisis en Python)
Scripts/                        Scripts de Lumerical (.lsf)
├── Geometria/                  Barrido de geometrías de la guía de onda (FDE)
├── Acoplador direccional/      Modos y propagación del acoplador direccional
└── MZI/                        Propagación en el Mach-Zehnder (varFDTD)
resultados/
├── Acoplador direccional/      Gráficas y video del acoplador
└── Mach Zehnder/               Gráficas y videos del MZI
```

## Flujo de trabajo

### 1. Barrido de geometrías (`Scripts/Geometria`)

`PRINCIPAL.lsf` calcula con el solver FDE de Lumerical el modo fundamental de una guía de Si₃N₄ sobre SiO₂ y silicio. Recorre:

| Parámetro | Rango | Puntos |
|---|---|---|
| Altura del Si₃N₄ | 0.4 – 0.6 µm | 10 |
| Ancho del Si₃N₄ | 0.5 – 1.0 µm | 10 |
| Longitud de onda | 0.72 – 0.89 µm | 32 |

Para cada caso guarda el índice efectivo `n_eff` y el área efectiva `A_eff` en `Datos.h5` (dataset `/A`). `Geometria.lsf` y `Mallas.lsf` ajustan la estructura y la malla FDE en cada paso del barrido.

### 2. Condiciones de SFWM y estado de dos fotones (`Reto.ipynb`)

El notebook:

- **Carga los datos** del barrido y une varios archivos `.h5` en un solo conjunto.
- **Ajusta un polinomio** `n_eff(λ)` para cada geometría.
- **Busca combinaciones** de bombeo (0.72–0.89 µm) y señal (1.53–1.57 µm), con el idler fijado por conservación de energía, `1/λi = 2/λp − 1/λs`.
- **Encuentra las intersecciones** entre la condición de *phase matching* `Δk = 2k_p − k_s − k_i = 0` y la condición de retardos de grupo `τs = −τi`.
- **Calcula la amplitud espectral conjunta (JSA)** a primer orden y hace la **descomposición de Schmidt** (número de Schmidt `K` y modos de señal e idler).
- **Modela la red de divisores de haz** de la compuerta CNOT. Usa la permanente de la matriz de modos para pasar de la base de caminos ópticos a la base computacional (éxito esperado 1/9) y muestra el efecto en la esfera de Bloch.
- **Lee los datos del acoplador** (`Datos_gap.h5`) calculados en Lumerical.

### 3. Acoplador direccional (`Scripts/Acoplador direccional`)

- **`Principal_AcopladorDireccional.lsf`** calcula con FDE los modos par e impar de dos guías acopladas (gap 0.3 µm, ancho 0.789 µm, altura 0.433 µm) en las longitudes de onda de bombeo, señal e idler. Guarda los resultados en `Datos_gap.h5`.
- **`Principal_AD_prop.lsf`** simula la propagación con varFDTD a 1.561 µm, con una longitud de acople `Lc = 0.67 × 17.21/2 µm`.

### 4. Mach-Zehnder (`Scripts/MZI`)

`Principal_MZI_prop.lsf` arma el MZI con dos acopladores direccionales. Cambia la diferencia de camino entre los brazos según la fase deseada:

```
ΔL = λ · φ / (2π Δn),     Δn = 1.6043 − 1.5196
```

`Δn` es la diferencia de índices efectivos que usa el script.

En cada fase exporta la potencia en cada brazo y la potencia máxima de salida en función de la fase.

## Resultados

Potencia en el acoplador direccional (λ = 1.561 µm):

![Potencia en el acoplador direccional](resultados/Acoplador%20direccional/pot_separador_1.561_17.21-0.5-0.67.png)

Comparación de potencia por brazo en el MZI con fase π:

![Comparación de potencia en el MZI](resultados/Mach%20Zehnder/Comparador%20Potencia%20Pi.png)

En `resultados/` también hay videos de la propagación en el acoplador y en el MZI (fases π y 2π) y gráficas para distintas razones de acople η.

## Requisitos

- **Python 3** con `numpy`, `scipy`, `matplotlib`, `pandas` y `h5py`.
- **Ansys Lumerical MODE**, para los solvers FDE y varFDTD.

Hay tres cosas que debes saber antes de correr el código:

- **Los proyectos de Lumerical (`.lms`) y los datos (`.h5`) no están en el repositorio.** Los scripts esperan objetos con nombres como `NUCLEO_Si3N4`, `SiO2`, `Silicio`, `AD`, `FDE` y `varFDTD`.
- **El notebook lee los datos de una carpeta `Datos_reto/`.** Una de las celdas usa una ruta absoluta que hay que cambiar por la tuya.
- **Todas las unidades de los scripts están en micrómetros.**

## Autor

Kenet Adrián Martínez Moya, Universidad de los Andes.
