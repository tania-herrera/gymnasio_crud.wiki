<img width="800" height="600" alt="diagrama_er_gimnasio" src="https://github.com/user-attachments/assets/505d6e79-573d-48fb-9761-7e051fbc6038" />


Entidades y atributos

### socio
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del socio |
| ... | ... | ... | ... |

### sede
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### plan_cuota
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### contratacion
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| socio_id | INT | FK → socio | |
| plan_cuota_id | INT | FK → plan_cuota | |
| ... | ... | ... | ... |

### pago
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| contratacion_id | INT | FK → contratacion | |
| ... | ... | ... | ... |

### control_acceso
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| socio_id | INT | FK → socio | Socio que accede |
| empleado_id | INT | FK (nullable) | Empleado que autoriza un acceso manual |
| metodo_acceso | ... | | Cómo se registró el acceso |
| motivo_manual | ... | | Motivo si el acceso fue manual |
| ... | ... | ... | ... |

### entrenador
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### clase
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| entrenador_id | INT | FK → entrenador | |
| ... | ... | ... | ... |

## 4. Relaciones y cardinalidad
| Relación | Cardinalidad | Explicación |
|---|---|---|
| socio → contratacion | 1 a N | Un socio puede tener varias contrataciones a lo largo del tiempo |
| plan_cuota → contratacion | 1 a N | Un plan puede contratarlo muchos socios |
| contratacion → pago | 1 a N | Cada contratación genera uno o varios pagos |
| socio → control_acceso | 1 a N | Un socio puede registrar muchos accesos |
| entrenador → clase | 1 a N | Un entrenador puede impartir varias clases |

## 5. Reglas de negocio reflejadas en el modelo
- Un socio solo puede acceder si tiene una **contratación activa**.
- El acceso manual requiere `empleado_id` y `motivo_manual`.
- _(añade aquí otras reglas)_

## 6. Decisiones de diseño
- **Pulsera:** queda fuera de esta versión. Se añadirá si hay tiempo, y entonces `control_acceso` pasará a asociarse con ella.
- **Normalización:** _(indica el nivel y por qué)_
- **Restricciones:** _(claves únicas, NOT NULL, ON DELETE, etc.)_

## 7. Pendiente / mejoras futuras
- Incorporar la tabla `pulsera`.
- _(otras ideas)_