# Documentación de Datos

## Estructura de Datos

### Dataset Principal (train.csv)
- **Registros**: 25,847 clientes
- **Variables**: 22 columnas
- **Período**: Datos históricos hasta corte de análisis
- **Target**: Variable binaria (0=No Fuga, 1=Fuga)
- **Desbalance**: Ratio 34:1 (No Fuga:Fuga)

### Dataset de Prueba (test.csv)
- **Registros**: 8,616 clientes
- **Variables**: 20 columnas (sin target ni retención)
- **Propósito**: Evaluación final del modelo

### Dataset Demográfico (train_test_demograficas.xlsx)
- **Registros**: 34,463 clientes
- **Variables**: 10 columnas sociodemográficas
- **Cobertura**: 100% de clientes train+test

### Dataset Subsidios (train_test_subsidios.xlsx)
- **Registros**: 34,463 clientes
- **Variables**: 4 columnas de beneficios
- **Cobertura**: 100% de clientes train+test

## Diccionario Completo de Variables

### Variables de Identificación y Control

| Variable | Descripción | Tipo | Rango/Valores | Fuente |
|----------|-------------|------|---------------|--------|
| `id` | Identificador único del cliente | Entero | Valores únicos | Train/Test |
| `Target` | Indicador de fuga (0=No, 1=Sí) | Binario | 0, 1 | Solo Train |
| `Retencion` | Indicador de retención aplicada | Categórico | Sí, No, NULL | Solo Train |

### Variables Temporales y de Proceso

| Variable | Descripción | Tipo | Formato | Observaciones |
|----------|-------------|------|---------|---------------|
| `Fecha.Expedicion` | Fecha de expedición del producto | Fecha | DD/MM/YYYY | Puede tener nulos |
| `Fecha.Proceso` | Fecha de procesamiento del registro | Fecha | DD/MM/YYYY | Corte de información |
| `ANO_MES` | Período de referencia | Entero | YYYYMM | Período del análisis |

### Variables de Gestión Comercial

| Variable | Descripción | Tipo | Valores | Interpretación |
|----------|-------------|------|---------|----------------|
| `Cancelacion` | Estado de cancelación | Categórico | Activo, Cancelado, NULL | Estado del producto |
| `Gestionable` | Cliente gestionable comercialmente | Categórico | Sí, No, NULL | Disponibilidad para contacto |
| `TIPO` | Tipo de producto crediticio | Categórico | Cupo, Consumo, Hipotecario | Línea de negocio |

### Variables Financieras Principales

| Variable | Descripción | Tipo Original | Rango Típico (COP) | Características |
|----------|-------------|---------------|-------------------|-----------------|
| `Saldo` | Saldo actual utilizado del crédito | Texto* | $0 - $50,000,000 | Requiere limpieza monetaria |
| `Limite.Cupo` | Límite de crédito aprobado | Texto* | $500,000 - $100,000,000 | Cupo máximo autorizado |
| `Edad.Mora` | Días en mora actual | Entero | 0 - 365+ | 0 = Al día |
| `Vr.Mora` | Valor total en mora | Entero | $0 - $10,000,000 | Monto vencido |

*Formato texto con separadores de miles y símbolos monetarios

### Variables de Comportamiento Transaccional

| Variable | Descripción | Tipo Original | Rango Típico (COP) | Período |
|----------|-------------|---------------|-------------------|---------|
| `Pagos.Mes.Ant` | Pagos realizados mes anterior | Texto* | $0 - $5,000,000 | Mes previo al corte |
| `Vtas.Mes.Ant` | Compras/ventas mes anterior | Texto* | $0 - $10,000,000 | Actividad transaccional |
| `Saldos.Mes.Ant` | Saldo promedio mes anterior | Texto* | $0 - $50,000,000 | Saldo histórico |

### Variables de Productos y Servicios

| Variable | Descripción | Tipo Original | Rango Típico (COP) | Uso |
|----------|-------------|---------------|-------------------|-----|
| `Disponible.Avances` | Cupo disponible para avances | Texto* | $0 - $20,000,000 | Liquidez disponible |
| `Limite.Avances` | Límite máximo para avances | Texto* | $0 - $20,000,000 | Restricción de avances |
| `Total.Intereses` | Total intereses acumulados | Texto* | $0 - $2,000,000 | Rentabilidad del cliente |

### Variables de Gestión de Pagos

| Variable | Descripción | Tipo Original | Rango Típico (COP) | Observaciones |
|----------|-------------|---------------|-------------------|---------------|
| `Pago.del.Mes` | Pago realizado en el mes actual | Texto* | $0 - $3,000,000 | Pago efectivo |
| `Pago.Minimo` | Pago mínimo requerido | Texto* | $20,000 - $500,000 | Obligación mínima |
| `Vr.Cuota.Manejo` | Valor cuota de manejo | Texto* | $15,000 - $200,000 | Costo administrativo |

### Variables Demográficas (train_test_demograficas.xlsx)

| Variable | Descripción | Tipo | Valores/Rango | Completitud |
|----------|-------------|------|---------------|-------------|
| `edad` | Edad del cliente en años | Entero | 18 - 85 | 92% |
| `segmento` | Segmentación comercial del cliente | Categórico | Segmento_Alto, Segmento_Medio, Segemnto_Basico, Segmento_Joven | 88% |
| `estrato` | Estrato socioeconómico | Entero | 1 - 6 | 85% |
| `Genero` | Género del cliente | Categórico | M, F | 95% |
| `nivel_educativo` | Nivel educativo alcanzado | Categórico | Primaria, Bachillerato, Técnico, Universitario, Posgrado | 78% |
| `estado_civil` | Estado civil del cliente | Categórico | Soltero, Casado, Unión Libre, Divorciado, Viudo | 82% |
| `contrato` | Tipo de contrato laboral | Categórico | Indefinido, Temporal, Independiente, Pensionado | 80% |
| `PAC` | Indicador PAC (específico Colsubsidio) | Categórico | Activo, Inactivo, NULL | 65% |
| `categoria` | Categoría del afiliado | Categórico | A, B, C, Beneficiario | 70% |

### Variables de Beneficios Colsubsidio (train_test_subsidios.xlsx)

| Variable | Descripción | Tipo | Valores | Impacto en Retención |
|----------|-------------|------|---------|----------------------|
| `cuota_monetaria` | Subsidio monetario mensual activo | Binario | 0, 1 | Alto |
| `sub_vivenda` | Subsidio de vivienda activo | Binario | 0, 1 | Medio |
| `bono_lonchera` | Bono lonchera escolar activo | Binario | 0, 1 | Bajo |

## Calidad y Completitud de Datos

### Completitud por Grupo de Variables

| Grupo de Variables | Completitud | Estado | Acciones Requeridas |
|-------------------|-------------|--------|---------------------|
| **Identificación** | 100% | Excelente | Ninguna |
| **Variables Financieras** | 95-98% | Muy Bueno | Imputación por lógica de negocio |
| **Variables Transaccionales** | 92-96% | Bueno | Imputación con 0 (sin actividad) |
| **Variables Demográficas** | 70-95% | Variable | Imputación por segmento |
| **Variables de Beneficios** | 100% | Excelente | Ninguna |

### Problemas de Calidad Identificados

#### Variables Financieras (Formato Texto)