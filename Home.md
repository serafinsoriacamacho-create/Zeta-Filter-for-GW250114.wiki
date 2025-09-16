Welcome to the Zeta-Filter-for-GW250114 wiki!
# filtro_zeta_GW250114.py
import numpy as np
import scipy.fft as fft
import mpmath as mp

# Parámetros de GW250114
M_solar = 60  # Masa total en masas solares
G = 6.67430e-11
c = 2.99792458e8
t_scale = G * M_solar * 1.989e30 / c**3  # Escala de tiempo (~10^-3 s)

# Ceros no triviales de Riemann
t_n = [14.134725, 21.022039, 25.010858]  # t_1, t_2, t_3
f_n = [t / (2 * np.pi * t_scale) for t in t_n]  # Frecuencias escaladas

# Waveform base (chirp + ringdown simplificado)
t = np.linspace(0, 0.1, 10000)  # 100 ms de datos
h_chirp = np.sin(2 * np.pi * (10 + 2000 * t**2))  # Chirp de 10 a 200 Hz
h_ringdown = np.exp(-10 * t) * np.sin(2 * np.pi * 200 * t)  # Modo QNM

# Filtro zeta: modulación con ceros
alpha = 0.1  # Factor de acoplamiento
zeta_mod = 1 + alpha * sum(np.cos(2 * np.pi * f * t) for f in f_n)
h_modulated = h_chirp * zeta_mod + h_ringdown

# Análisis espectral
freqs = fft.fftfreq(len(t), t[1] - t[0])
spectrum = np.abs(fft.fft(h_modulated))

# Buscar valles en frecuencias t_n
for f, t in zip(f_n, t_n):
    idx = np.argmin(np.abs(freqs - f))
    print(f"Cero t={t:.3f}, Valle en {freqs[idx]:.2f} Hz: Amplitud {spectrum[idx]:.2e}")

# Guardar resultados para visualización
np.savetxt("gw250114_zeta_spectrum.txt", np.column_stack((freqs, spectrum)))