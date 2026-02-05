# Modelo de Base de Datos – Parte 1

## Proyecto: Huerto Inteligente

Este documento describe **la primera etapa del diseño de la base de datos** del proyecto *Huerto Inteligente*. En esta fase se define la **estructura física y organizacional** del huerto, estableciendo una base sólida, clara y escalable sobre la cual se construirán las siguientes etapas (cultivos, sensores, automatización, etc.).

El modelo está diseñado para:
- Soportar **múltiples huertos**
- Representar distintas **estructuras físicas** (torres, camas, macetas, etc.)
- Manejar **espacios plantables (slots)** de forma uniforme
- Ser **extensible sin refactorizaciones costosas**
- Aprovechar capacidades avanzadas de **PostgreSQL**

---

## 1. Principios de Diseño

1. **Todo espacio plantable es un Slot**  
   No existen tipos de slot. Su significado depende únicamente del contenedor al que pertenecen.

2. **Los Contenedores definen la estructura física**  
   Torres, camas de torre, macetas y camas exteriores son todos contenedores.

3. **Jerarquía de contenedores**  
   Un contenedor puede depender de otro (por ejemplo, una cama pertenece a una torre).

4. **Códigos globales y legibles**  
   Todos los elementos tienen un código único y autoexplicativo:
   - `H1T2C1-1`

5. **Flexibilidad mediante metadata**  
   Se utilizan campos `jsonb` para almacenar información variable sin romper el modelo.

---

## 2. Convención de Códigos

| Elemento | Ejemplo | Significado |
|--------|--------|------------|
| Huerto | `H1` | Huerto 1 |
| Torre | `H1T2` | Torre 2 del huerto 1 |
| Cama de torre | `H1T2C1` | Cama 1 de la torre 2 |
| Slot | `H1T2C1-1` | Slot 1 de la cama |
| Slot lateral | `H1T2-3` | Slot 3 lateral de la torre |

Todos los códigos son **globalmente únicos**.

---

## 3. Entidades del Modelo

### 3.1 Huertos
Representan una instalación completa (casa, invernadero, laboratorio, etc.).

**Campos principales**:
- Código (`H#`)
- Nombre
- Estado
- Metadata libre

**Ejemplo de metadata**:
```json
{
  "clima": "templado",
  "altitud_msnm": 1540,
  "uso": "experimental"
}
```

---

### 3.2 Contenedores
Representan estructuras físicas que contienen slots.

**Ejemplos**:
- Torre
- Cama de torre
- Maceta
- Cama exterior

Un contenedor puede tener un **contenedor padre**, permitiendo jerarquía.

**Ejemplo de metadata (torre)**:
```json
{
  "modelo": "VerticalGrow v2",
  "caras": 4,
  "slots_por_cara": 10,
  "altura_cm": 180
}
```

**Ejemplo de metadata (cama)**:
```json
{
  "area_cm2": 2400,
  "profundidad_cm": 25
}
```

---

### 3.3 Slots
Representan espacios individuales donde se puede plantar.

- No tienen tipo
- Están numerados secuencialmente dentro de un contenedor

**Ejemplo de metadata**:
```json
{
  "orientacion": "norte",
  "diametro_cm": 5
}
```

---

## 4. Uso de Metadata (`jsonb`)

Se utiliza `jsonb` para:
- Dimensiones físicas
- Modelos
- Materiales
- Notas técnicas
- Información experimental

**Buenas prácticas**:
- Siempre usar `DEFAULT '{}'`
- No guardar información crítica para joins
- Indexar solo cuando sea necesario

---

## 5. Tipos Enumerados

Se utilizan ENUMs para mantener integridad y simplicidad:
- Estados
- Tipos de contenedor

Esta decisión permite validación fuerte sin agregar complejidad innecesaria.

---

# SECCIÓN EJECUTABLE

⚠️ **El siguiente bloque SQL es completamente ejecutable en PostgreSQL**  
Crea toda la base de datos correspondiente a la *Parte 1* del proyecto.

---

```sql
-- Extensiones necesarias
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- ENUMS
CREATE TYPE huerto_estado_enum AS ENUM (
    'activo',
    'inactivo'
);

CREATE TYPE contenedor_tipo_enum AS ENUM (
    'torre',
    'cama_torre',
    'maceta',
    'cama'
);

CREATE TYPE contenedor_estado_enum AS ENUM (
    'activo',
    'mantenimiento',
    'baja'
);

CREATE TYPE slot_estado_enum AS ENUM (
    'libre',
    'ocupado',
    'bloqueado'
);

-- TABLA HUERTOS
CREATE TABLE huertos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo TEXT NOT NULL UNIQUE,
    nombre TEXT NOT NULL,
    estado huerto_estado_enum NOT NULL DEFAULT 'activo',
    metadata JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- TABLA CONTENEDORES
CREATE TABLE contenedores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    huerto_id UUID NOT NULL REFERENCES huertos(id),
    parent_contenedor_id UUID REFERENCES contenedores(id),
    tipo contenedor_tipo_enum NOT NULL,
    codigo TEXT NOT NULL UNIQUE,
    index_en_padre INT,
    capacidad_slots INT,
    metadata JSONB NOT NULL DEFAULT '{}',
    estado contenedor_estado_enum NOT NULL DEFAULT 'activo',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (capacidad_slots IS NULL OR capacidad_slots > 0),
    CHECK (index_en_padre IS NULL OR index_en_padre > 0)
);

-- TABLA SLOTS
CREATE TABLE slots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contenedor_id UUID NOT NULL REFERENCES contenedores(id),
    slot_num INT NOT NULL,
    codigo TEXT NOT NULL UNIQUE,
    metadata JSONB NOT NULL DEFAULT '{}',
    estado slot_estado_enum NOT NULL DEFAULT 'libre',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (slot_num > 0),
    UNIQUE (contenedor_id, slot_num)
);

-- ÍNDICES
CREATE INDEX idx_contenedores_huerto ON contenedores (huerto_id);
CREATE INDEX idx_contenedores_parent ON contenedores (parent_contenedor_id);
CREATE INDEX idx_slots_contenedor ON slots (contenedor_id);
CREATE INDEX idx_contenedores_metadata ON contenedores USING GIN (metadata);
CREATE INDEX idx_slots_metadata ON slots USING GIN (metadata);
```

---

## Fin de la Parte 1

Este modelo establece una base **robusta, extensible y coherente** para el proyecto *Huerto Inteligente*. A partir de aquí, el sistema está listo para integrar:
- Ciclos de cultivo
- Sensores y actuadores
- Automatización y reglas
- Analítica y telemetría

---

**Siguiente paso sugerido:**  
➡️ Parte 2 – Cultivos, ciclos y ocupación histórica de slots

