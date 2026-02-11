# Huerto Inteligente – Requerimientos Completos

> Documento de planeación estratégica.
> Estos requerimientos no forman parte obligatoria del MVP actual, pero sirven como base para futuras versiones del producto.

---

# 1. Requerimientos Funcionales

## 1.1 Gestión de Usuarios

1. El sistema deberá permitir a los usuarios registrarse e iniciar sesión.
2. El sistema deberá soportar acceso basado en roles (por ejemplo: administrador, operador, visualizador).
3. El sistema deberá permitir a los usuarios gestionar su información de perfil.
4. El sistema deberá permitir a los usuarios administrar múltiples huertos bajo una sola cuenta.

## 1.2 Gestión de Estructura del Huerto

5. El sistema deberá permitir crear y configurar múltiples huertos.
6. El sistema deberá permitir crear torres dentro de un huerto.
7. El sistema deberá permitir definir slots dentro de cada torre.
8. El sistema deberá permitir que cada torre tenga un código único.
9. El sistema deberá permitir que cada slot tenga un código único.
10. El sistema deberá permitir asignar metadatos en formato JSON a huertos, torres y slots.
11. El sistema deberá permitir definir tipos de contenedores para los slots.

## 1.3 Gestión de Cultivos

12. El sistema deberá permitir registrar especies de plantas.
13. El sistema deberá permitir asignar una planta a un slot específico.
14. El sistema deberá almacenar la fecha de siembra por slot.
15. El sistema deberá permitir definir la fecha estimada de cosecha.
16. El sistema deberá rastrear el estado de crecimiento de la planta.
17. El sistema deberá permitir marcar una planta como cosechada.
18. El sistema deberá almacenar la cantidad cosechada.
19. El sistema deberá permitir definir categorías de plantas (hojas, hierbas, frutos, etc.).

## 1.4 Gestión de Sensores

20. El sistema deberá permitir registrar sensores en el sistema.
21. El sistema deberá asociar sensores a una torre o slot específico.
22. El sistema deberá almacenar lecturas de sensores (temperatura, humedad, humedad del suelo, etc.).
23. El sistema deberá registrar marca de tiempo en todas las lecturas.
24. El sistema deberá soportar diferentes tipos de sensores.
25. El sistema deberá permitir parámetros de calibración por sensor.
26. El sistema deberá permitir almacenar datos crudos y procesados.

## 1.5 Gestión de Actuadores

27. El sistema deberá permitir registrar actuadores (bombas, válvulas solenoides, luces, ventiladores).
28. El sistema deberá permitir asociar actuadores a una torre o slot.
29. El sistema deberá permitir activación y desactivación manual de actuadores.
30. El sistema deberá permitir programar operaciones de actuadores.
31. El sistema deberá permitir definir reglas de automatización basadas en sensores.
32. El sistema deberá registrar todas las activaciones de actuadores.

## 1.6 Automatización

33. El sistema deberá permitir definir reglas de automatización.
34. El sistema deberá permitir reglas basadas en umbrales.
35. El sistema deberá permitir automatización basada en tiempo.
36. El sistema deberá permitir combinar múltiples condiciones (lógica AND/OR).
37. El sistema deberá permitir habilitar o deshabilitar reglas.
38. El sistema deberá registrar eventos de ejecución de reglas.

## 1.7 Visualización de Datos

39. El sistema deberá mostrar datos de sensores en tiempo real.
40. El sistema deberá mostrar gráficos históricos.
41. El sistema deberá permitir filtrar por rango de fechas.
42. El sistema deberá permitir filtrar por huerto, torre o slot.
43. El sistema deberá permitir exportar datos en formato CSV.

## 1.8 Notificaciones

44. El sistema deberá enviar alertas cuando se superen umbrales.
45. El sistema deberá permitir configurar umbrales de alerta.
46. El sistema deberá soportar notificaciones push.
47. El sistema deberá permitir notificaciones por correo electrónico.
48. El sistema deberá registrar todas las alertas.

## 1.9 Inventario

49. El sistema deberá permitir registrar fertilizantes y nutrientes.
50. El sistema deberá permitir rastrear niveles de inventario.
51. El sistema deberá registrar aplicaciones de nutrientes por slot.
52. El sistema deberá notificar cuando los insumos estén bajos.

## 1.10 Integración

53. El sistema deberá recibir datos de sensores mediante API.
54. El sistema deberá permitir monitoreo remoto vía aplicación móvil.
55. El sistema deberá funcionar localmente sin conexión a internet.
56. El sistema deberá sincronizar datos cuando la conexión sea restaurada.

## 1.11 Mantenimiento

57. El sistema deberá registrar todos los eventos del sistema.
58. El sistema deberá permitir visualizar el estado de salud de los dispositivos.
59. El sistema deberá permitir seguimiento de actualizaciones de firmware.
60. El sistema deberá almacenar datos de diagnóstico.

---

# 2. Requerimientos No Funcionales

## 2.1 Rendimiento

61. El sistema deberá procesar datos de sensores en menos de 2 segundos.
62. El sistema deberá soportar al menos 100 lecturas por minuto.
63. El panel deberá cargar en menos de 3 segundos.
64. Las reglas deberán ejecutarse en menos de 1 segundo.
65. El sistema deberá soportar al menos 10 usuarios concurrentes.

## 2.2 Disponibilidad

66. El sistema deberá mantener 99% de disponibilidad.
67. El sistema deberá operar sin internet.
68. El sistema no deberá perder datos ante fallas temporales.
69. El sistema deberá reintentar comandos fallidos.
70. El sistema deberá registrar fallos.

## 2.3 Escalabilidad

71. El sistema deberá soportar hasta 50 huertos.
72. La arquitectura deberá permitir escalamiento horizontal.
73. La base de datos deberá soportar alto volumen histórico.
74. El sistema deberá permitir nuevos tipos de sensores sin cambios mayores.
75. El sistema deberá permitir integración futura con servicios externos.

## 2.4 Seguridad

76. Todas las APIs deberán requerir autenticación.
77. El sistema deberá usar comunicación cifrada (HTTPS).
78. Las contraseñas deberán almacenarse de forma segura.
79. El acceso deberá ser basado en roles.
80. Los datos sensibles no deberán almacenarse en texto plano.
81. El sistema deberá soportar autenticación por tokens.
82. El sistema deberá prevenir vulnerabilidades comunes.

## 2.5 Usabilidad

83. La interfaz deberá ser responsiva.
84. El sistema deberá mostrar jerarquía clara huerto → torre → slot.
85. El sistema deberá mostrar estados claros de sensores y actuadores.
86. El sistema deberá mostrar mensajes de error comprensibles.
87. El sistema deberá soportar inglés y español.

## 2.6 Mantenibilidad

88. La arquitectura deberá ser modular.
89. El backend deberá seguir buenas prácticas.
90. El sistema deberá incluir documentación de API.
91. El sistema deberá incluir logging estructurado.
92. El sistema deberá permitir cambios de configuración sin modificar código.
93. La base de datos deberá permitir metadatos en JSON.

## 2.7 Portabilidad

94. El sistema deberá ejecutarse en Raspberry Pi.
95. El backend deberá ser desplegable con Docker.
96. El sistema deberá ser compatible con navegadores modernos.
97. La aplicación móvil deberá soportar Android.
98. La arquitectura deberá permitir despliegue en la nube.

## 2.8 Integridad de Datos

99. Todas las lecturas deberán incluir marca de tiempo.
100. El sistema deberá garantizar integridad referencial.
101. El sistema deberá validar datos entrantes.
102. El sistema deberá prevenir duplicidad de eventos.
103. El sistema deberá mantener histórico sin sobrescribir datos.

## 2.9 Respaldo

104. El sistema deberá permitir respaldos automáticos.
105. El sistema deberá permitir restauración.
106. La frecuencia de respaldo deberá ser configurable.
107. El sistema deberá permitir exportación manual de datos.

## 2.10 Documentación

108. El sistema deberá incluir documentación técnica.
109. El sistema deberá documentar lógica de automatización.
110. El sistema deberá versionar endpoints de API.

---

# 3. Requerimientos de Dominio

111. El sistema deberá soportar ciclos de crecimiento.
112. El sistema deberá permitir definir rangos óptimos por especie.
113. El sistema deberá prevenir sobre riego.
114. El sistema deberá soportar rotación de cultivos.
115. El sistema deberá permitir recomendaciones estacionales.
116. El sistema deberá soportar densidad de plantación.
117. El sistema deberá considerar evapotranspiración (futuro).
118. El sistema deberá soportar zonas de riego.
119. El sistema deberá prevenir sobrecarga eléctrica.
120. El sistema deberá definir duraciones mínimas y máximas de riego.
121. El sistema deberá soportar configuración por goteo.
122. El sistema deberá registrar consumo total de agua.
123. El sistema deberá bloquear riego si humedad es alta.
124. El sistema deberá permitir override manual.
125. El sistema deberá monitorear temperatura por especie.
126. El sistema deberá soportar umbrales de humedad ambiental.
127. El sistema deberá rastrear exposición a luz.
128. El sistema deberá soportar monitoreo de CO2.
129. El sistema deberá alertar riesgo de heladas.
130. El sistema deberá registrar mínimos y máximos diarios.
131. El sistema deberá soportar calendario de fertilización.
132. El sistema deberá registrar fertilizantes por slot.
133. El sistema deberá prevenir sobredosificación.
134. El sistema deberá registrar concentraciones de nutrientes.
135. El sistema deberá soportar configuraciones hidropónicas y de suelo.
136. El sistema deberá respetar jerarquía huerto → torre → slot.
137. El sistema deberá respetar capacidad física de torres.
138. Cada slot deberá tener solo una planta activa.
139. El sistema deberá considerar gravedad en torres verticales.
140. El sistema deberá permitir orientación física.
141. El sistema deberá soportar configuraciones multinivel.
142. El sistema deberá considerar limitaciones físicas de sensores.
143. El sistema deberá manejar ruido en sensores.
144. El sistema deberá permitir calibración periódica.
145. El sistema deberá considerar retrasos mecánicos.
146. El sistema deberá soportar apagado seguro.
147. El sistema deberá sincronizar tras reinicio.
148. El sistema deberá evitar condiciones dañinas.
149. El sistema deberá prevenir pudrición de raíces.
150. El sistema deberá registrar enfermedades.
151. El sistema deberá permitir marcar cuarentena.
152. El sistema deberá registrar detección de plagas.
153. El sistema deberá priorizar eficiencia hídrica.
154. El sistema deberá optimizar riego con histórico.
155. El sistema deberá minimizar consumo energético.
156. El sistema deberá soportar estrategias adaptativas.
157. El sistema deberá permitir trazabilidad de producción.
158. El sistema deberá soportar seguimiento orgánico.
159. El sistema deberá registrar datos de cosecha.
160. El sistema deberá permitir generar reportes de producción.

---

# Total de requerimientos definidos: 160
