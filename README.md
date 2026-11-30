# ==============================================================================
# PL2 - LABORATORIO DE ESTADÍSTICA (UAH)
# Estudio sobre afluencia, conectividad, incidencias y renta en Cercanías Madrid
# Luis Enrique Esandi Castro y Oliver Isaias Colque Blas 
# ==============================================================================

datos <- read.table("datos.csv", header = TRUE, sep = ",", dec = ".")

# Resumen general
summary(datos)

estacion        <- datos$estacion
viajeros_dia    <- datos$viajeros_dia
num_lineas      <- datos$num_lineas
num_incidencias <- datos$num_incidencias
renta_mediana   <- datos$renta_mediana

# Número total de observaciones
n <- length(viajeros_dia)

# =====================================
# 1. ESTUDIO ESTADÍSTICO UNIDIMENSIONAL
# =====================================

# --- VARIABLE 1: viajeros_dia ---
summary(viajeros_dia)
mean(viajeros_dia, na.rm = TRUE)                                # Media
median(viajeros_dia, na.rm = TRUE)                              # Mediana
quantile(viajeros_dia, probs = seq(0, 1, 0.25), na.rm = TRUE)   # Cuantil
diff(range(viajeros_dia, na.rm = TRUE))                         # Rango
IQR(viajeros_dia, na.rm = TRUE)                                 # Rango intercuartílico
var(viajeros_dia, na.rm = TRUE)                                 # Cuasi-varianza
var(viajeros_dia, na.rm = TRUE) * ((n - 1) / n)                 # Varianza
sd(viajeros_dia, na.rm = TRUE)                                  # Cuasi-desviación típica
(sd_viaj <- sd(viajeros_dia, na.rm = TRUE) * sqrt((n - 1) / n)) # Desviación típica
sd_viaj / mean(viajeros_dia, na.rm = TRUE)                      # Coeficiente de variación
boxplot.stats(viajeros_dia)$out                                 # Valores atípicos

# --- VARIABLE 2: num_lineas ---
summary(num_lineas)
mean(num_lineas, na.rm = TRUE)
median(num_lineas, na.rm = TRUE)
quantile(num_lineas, probs = seq(0, 1, 0.25), na.rm = TRUE)
diff(range(num_lineas, na.rm = TRUE))
IQR(num_lineas, na.rm = TRUE)
var(num_lineas, na.rm = TRUE)
var(num_lineas, na.rm = TRUE) * ((n - 1) / n)
sd(num_lineas, na.rm = TRUE)
(sd_lineas <- sd(num_lineas, na.rm = TRUE) * sqrt((n - 1) / n))
sd_lineas / mean(num_lineas, na.rm = TRUE)
boxplot.stats(num_lineas)$out

# --- VARIABLE 3: num_incidencias ---
summary(num_incidencias)
mean(num_incidencias, na.rm = TRUE)
median(num_incidencias, na.rm = TRUE)
quantile(num_incidencias, probs = seq(0, 1, 0.25), na.rm = TRUE)
diff(range(num_incidencias, na.rm = TRUE))
IQR(num_incidencias, na.rm = TRUE)
var(num_incidencias, na.rm = TRUE)
var(num_incidencias, na.rm = TRUE) * ((n - 1) / n)
sd(num_incidencias, na.rm = TRUE)
(sd_inc <- sd(num_incidencias, na.rm = TRUE) * sqrt((n - 1) / n))
sd_inc / mean(num_incidencias, na.rm = TRUE)
boxplot.stats(num_incidencias)$out

# --- VARIABLE 4: renta_mediana ---
summary(renta_mediana)
mean(renta_mediana, na.rm = TRUE)
median(renta_mediana, na.rm = TRUE)
quantile(renta_mediana, probs = seq(0, 1, 0.25), na.rm = TRUE)
diff(range(renta_mediana, na.rm = TRUE))
IQR(renta_mediana, na.rm = TRUE)
var(renta_mediana, na.rm = TRUE)
var(renta_mediana, na.rm = TRUE) * ((n - 1) / n)
sd(renta_mediana, na.rm = TRUE)
(sd_renta <- sd(renta_mediana, na.rm = TRUE) * sqrt((n - 1) / n))
sd_renta / mean(renta_mediana, na.rm = TRUE)
boxplot.stats(renta_mediana)$out

# --- GRÁFICOS UNIDIMENSIONALES (Sesión 3) ---
par(mfrow = c(2, 4))

# Histogramas
hist(viajeros_dia, main = "Histograma: Viajeros/día", xlab = "Viajeros", col = "steelblue")
hist(num_lineas, main = "Histograma: Nº Líneas", xlab = "Líneas", col = "goldenrod")
hist(num_incidencias, main = "Histograma: Incidencias", xlab = "Incidencias", col = "indianred")
hist(renta_mediana, main = "Histograma: Renta Mediana", xlab = "Euros", col = "seagreen")

# Diagramas de caja y bigotes
boxplot(viajeros_dia, main = "Boxplot: Viajeros/día", ylab = "Viajeros", col = "steelblue")
boxplot(num_lineas, main = "Boxplot: Nº Líneas", ylab = "Líneas", col = "goldenrod")
boxplot(num_incidencias, main = "Boxplot: Incidencias", ylab = "Incidencias", col = "indianred")
boxplot(renta_mediana, main = "Boxplot: Renta Mediana", ylab = "Euros", col = "seagreen")

# Agruparlo en una sola pantalla
par(mfrow = c(1, 1))

# ====================================
# 2. ESTUDIO ESTADÍSTICO BIDIMENSIONAL
# ====================================

# Variable dependiente (Y): viajeros_dia
# Variables independientes (X): num_lineas, num_incidencias, renta_mediana

# PAR 1: Viajeros/día (Y) frente a Número de líneas (X)
mod_viaj_lineas <- lm(formula = viajeros_dia ~ num_lineas, data = datos)
mod_viaj_lineas
summary(mod_viaj_lineas)
cor(viajeros_dia, num_lineas)

# PAR 2: Viajeros/día (Y) frente a Número de incidencias (X)
mod_viaj_inc <- lm(formula = viajeros_dia ~ num_incidencias, data = datos)
mod_viaj_inc
summary(mod_viaj_inc)
cor(viajeros_dia, num_incidencias)

# PAR 3: Viajeros/día (Y) frente a Renta Mediana (X)
mod_viaj_renta <- lm(formula = viajeros_dia ~ renta_mediana, data = datos)
mod_viaj_renta
summary(mod_viaj_renta)
cor(viajeros_dia, renta_mediana)

# --- GRÁFICOS DE DISPERSIÓN Y RECTAS DE REGRESIÓN ---
par(mfrow = c(1, 3))

plot(num_lineas, viajeros_dia, main = "Viajeros vs Líneas",
     xlab = "Número de líneas", ylab = "Viajeros / día", pch = "+", cex = 2)
abline(mod_viaj_lineas, col = "blue", lwd = 2)

plot(num_incidencias, viajeros_dia, main = "Viajeros vs Incidencias",
     xlab = "Nº Incidencias", ylab = "Viajeros / día", pch = "+", cex = 2)
abline(mod_viaj_inc, col = "red", lwd = 2)

plot(renta_mediana, viajeros_dia, main = "Viajeros vs Renta",
     xlab = "Renta mediana", ylab = "Viajeros / día", pch = "+", cex = 2)
abline(mod_viaj_renta, col = "green", lwd = 2)

par(mfrow = c(1, 1))

# --- SIMULACIÓN DE PREDICCIONES BIDIMENSIONALES ---
predict(mod_viaj_lineas, newdata = data.frame(num_lineas = c(1, 3, 8)))
predict(mod_viaj_inc, newdata = data.frame(num_incidencias = c(10, 40, 120)))
predict(mod_viaj_renta, newdata = data.frame(renta_mediana = c(15000, 28000, 40000)))

# ================================
# 3. ESTUDIO DE REGRESIÓN MÚLTIPLE
# ================================
# Variable dependiente (Y): viajeros_dia
# Variables explicativas (X): num_lineas + num_incidencias + renta_mediana

modelo_multiple <- lm(formula = viajeros_dia ~ num_lineas + num_incidencias + renta_mediana, data = datos)
summary(modelo_multiple)

# Simulación de predicción múltiple
escenarios <- data.frame(
  num_lineas      = c(1, 3, 6),
  num_incidencias = c(15, 25, 100),
  renta_mediana   = c(20000, 26000, 31000)
)
predict(modelo_multiple, newdata = escenarios)