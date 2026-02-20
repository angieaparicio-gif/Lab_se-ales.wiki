# LABORATORIO 1  
# Análisis Estadístico y Evaluación de Ruido en Señales Fisiológicas
## 1. Introducción
En este laboratorio se realizó el análisis estadístico de señales fisiológicas
empleando Python como herramienta de procesamiento numérico.
Se trabajó con:
- Archivo binario: `rec_1.dat`
- Archivo de texto: `senal.txt`
El objetivo principal fue:
- Calcular estadísticos descriptivos manualmente
- Validarlos usando funciones de NumPy y SciPy
- Analizar la relación señal-ruido (SNR)
- Evaluar el efecto de distintos tipos de ruido sobre la señal
## 2. Marco Teórico
El análisis estadístico de señales permite caracterizar su comportamiento
en términos de dispersión, simetría y forma de la distribución.
Los parámetros fundamentales calculados fueron:
### Media (μ)
\[
\mu = \frac{1}{N} \sum_{i=1}^{N} x_i
\]
Representa el valor promedio de la señal.
### Desviación estándar muestral (σ)
\[
\sigma = \sqrt{\frac{1}{N-1} \sum (x_i - \mu)^2}
\]
Mide la dispersión respecto a la media.
### Coeficiente de variación (CV)
\[
CV = \frac{\sigma}{\mu} \times 100
\]
Permite evaluar variabilidad relativa.
### Asimetría (Skewness)
\[
\gamma_1 = \frac{\frac{1}{N} \sum (x_i - \mu)^3}{\sigma^3}
\]
Indica si la distribución está sesgada hacia la derecha o izquierda.
### Curtosis
\[
\gamma_2 = \frac{\frac{1}{N} \sum (x_i - \mu)^4}{\sigma^4} - 3
\]
Evalúa qué tan apuntada o achatada es la distribución.
## 3. Metodología
El código implementado realizó:
1. Lectura de archivos binarios usando `np.fromfile`
2. Lectura robusta de archivos .txt con `np.loadtxt` y `np.genfromtxt`
3. Cálculo manual de estadísticos mediante ciclos `for`
4. Validación con funciones:
   - `np.mean()`
   - `np.std(ddof=1)`
   - `skew()`
   - `kurtosis()`
5. Cálculo de SNR
6. Generación de ruido:
   - Gaussiano
   - Impulso
   - Artefacto senoidal
7. Visualización con `matplotlib`
## 4. Análisis del archivo `rec_1.dat`
Se calcularon estadísticos manualmente y con funciones.
Se observó que:
- Los valores manuales coinciden con los obtenidos por funciones.
- La diferencia es mínima y se debe a redondeo numérico.
La relación señal-ruido fue estimada a partir del coeficiente de variación:
\[
SNR = 20 \log_{10}\left(\frac{1}{CV/100}\right)
\]
Se generaron:
- Señal en el dominio del tiempo
- Histograma con densidad de probabilidad
## 5. Análisis del archivo `senal.txt`
Se repitió el procedimiento estadístico obteniendo:
- Media
- Desviación estándar
- Coeficiente de variación
- Asimetría
- Curtosis
- SNR
Este archivo permitió posteriormente evaluar el efecto de ruido.
## 6. Evaluación de Ruido
Para analizar robustez de la señal se añadieron distintos tipos de ruido.
### 6.1 Ruido Gaussiano
Se generó con:
```python
np.random.normal(0, sigma, N)