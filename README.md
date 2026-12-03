# 1. Función que clasifica cada sesión según su duración y número de clics
def clasificar_compromiso(duracion, clics):
    # Se evalúa primero "Alto" porque exige cumplir ambas condiciones estrictamente (> 180 y > 8)
    if duracion > 180 and clics > 8:
        return "Alto"
    # Luego se evalúa "Bajo" si cumple al menos una condición de baja actividad (< 60 o < 3)
    elif duracion < 60 or clics < 3:
        return "Bajo"
    # Cualquier otro caso (incluyendo los valores límite exactos) cae en "Medio"
    else:
        return "Medio"


# 2. Datos de prueba en una matriz (incluyendo casos límite exactos)
# Formato: [ID del Cliente, Duración (segundos), Número de clics]
sesiones = [
    ["CLI-01", 220, 12],  # Categoría Alto (> 180 seg y > 8 clics)
    ["CLI-02", 40, 5],  # Categoría Bajo (< 60 seg)
    ["CLI-03", 120, 6],  # Categoría Medio (valores intermedios)
    ["CLI-04", 180, 10],  # Caso límite: exactamente 180 seg (no es > 180) -> Medio
    ["CLI-05", 200, 3],  # Caso límite: exactamente 3 clics (no es < 3 ni > 8) -> Medio
    ["CLI-06", 60, 2],  # Caso límite: 60 seg exactos, pero < 3 clics -> Bajo
    ["CLI-07", 181, 9],  # Caso límite: justo por encima del umbral -> Alto
]

# 3. Salida: Informe final recorriendo la matriz fila por fila
print("=== INFORME FINAL DE COMPROMISO DE SESIONES ===")
print(f"{'ID Cliente':<12} | {'Duración (s)':<14} | {'Clics':<7} | {'Clasificación'}")
print("-" * 55)

for fila in sesiones:
    id_cliente = fila[0]
    duracion = fila[1]
    clics = fila[2]

    clasificacion = clasificar_compromiso(duracion, clics)
    print(f"{id_cliente:<12} | {duracion:<14} | {clics:<7} | {clasificacion}")
