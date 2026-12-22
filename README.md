# Problema 6. Derivaciones: clasificar y priorizar con IA

## Idea central
Comparar una regla simple con el significado en contexto. La urgencia se da por un síntoma **afirmado y completo**. La especialidad depende del **sistema del cuerpo** con el que se relaciona el síntoma.

Dado que el desafío se plantea usando condiciones ficticias y que no soy médico, diseñé un proceso que permite evaluar resultados e identificar puntos débiles para proponer mejoras. Confío en esta metodología porque es un símil del proceso de investigación y desarrollo al enfrentarse a un problema que está fuera del dominio propio.

## Cómo ejecutar
Abrir `derivaciones_p6.ipynb` en Colab y ejecutar todo. Si no encuentra `problema-6.zip`, lo pide. Solo usa Python y matplotlib. Genera `salida.csv` y este README.

## Resultados (40 etiquetadas)
| Métrica | 1. Regla simple | 2. Vocabulario | 3. Contexto | 4. Prudencia |
|---|---|---|---|---|
| Urgentes marcadas Regular (debe ser 0) | 4 | 0 | 0 | 0 |
| Urgentes detectadas (Urgente o revisión) | 4/8 | 8/8 | 8/8 | 8/8 |
| Sensibilidad Urgente estricta | 0.5 | 1.0 | 1.0 | 1.0 |
| Precisión Urgente | 0.333 | 0.571 | 1.0 | 1.0 |
| F1 macro urgencia | 0.517 | 0.794 | 1.0 | 0.99 |
| Exactitud urgencia (revisión humana = error) | 0.55 | 0.8 | 1.0 | 0.975 |
| Cobertura (casos decididos, sin revisión) | 40/40 | 40/40 | 40/40 | 39/40 |
| F1 macro especialidad | 0.944 | 1.0 | 1.0 | 1.0 |
| Exactitud especialidad | 0.95 | 1.0 | 1.0 | 1.0 |

El componente es la versión 4.

Métrica principal: Urgentes que salen Regular (R3). Revisión humana cuenta como resultado seguro, no como acierto. No coinciden con la etiqueta: DER-074.

## Cómo llegué a la versión final
1. **Regla simple:** falla porque busca palabras literales.
2. **Vocabulario:** con sinónimos no pierde Urgentes, pero da falsas alarmas.
3. **Contexto:** al exigir que el signo esté afirmado y completo, acierta 40 de 40. Con textos distintos, falla.
4. **Prudencia:** lo que no se entiende deja de ser Regular y lo ve una persona.

| versión | Urgente→Regular | falsas Urgentes | a revisión | urgencia correcta |
|---|---|---|---|---|
| 1. Regla simple | 4 de 8 | 8 | 0 | 22 de 40 |
| 2. Vocabulario | 0 de 8 | 6 | 0 | 32 de 40 |
| 3. Contexto | 0 de 8 | 0 | 0 | 40 de 40 |
| 4. Prudencia | 0 de 8 | 0 | 1 | 39 de 40 |

## Con 20 frases nuevas
| versión | Urgente→Regular | signo incompleto→Regular | falsas Urgentes | a revisión | urgencia correcta |
|---|---|---|---|---|---|
| 1. Regla simple | 7 de 8 | 3 de 4 | 4 | 0 | 4 de 20 |
| 2. Vocabulario | 4 de 8 | 2 de 4 | 4 | 0 | 10 de 20 |
| 3. Contexto | 4 de 8 | 3 de 4 | 0 | 2 | 12 de 20 |
| 4. Prudencia | 0 de 8 | 0 de 4 | 0 | 10 | 14 de 20 |

Las escribió una IA y son difíciles a propósito. **La versión 3 acierta 40 de 40 en las oficiales y aquí deja 4 de 8 Urgentes como Regular.** La versión 4 lo corrige mandando más casos a una persona.

**Los ceros de la versión 4 no son una prueba independiente.** Después de ver estos resultados se exigió entender cada cláusula, se pidió completos el dolor de pecho y la erupción, y se corrigieron cuatro etiquetas (N04, N05, N08 y N12) de Urgente a revisión humana, porque su signo está incompleto. Las 40 oficiales no se tocaron.

## De dónde sale cada decisión
- **Guía:** los 7 signos de urgencia, que un síntoma negado no cuenta y que la duda va a revisión humana.
- **Datos:** la negación separa mejor que la palabra (Regulares con alarma: 7 de 18 sin mirarla, 1 de 18 mirándola). La especialidad sigue el sistema del cuerpo y no la palabra: con palabras sueltas, al dejar un caso fuera, se acierta 23 de 40.
- **Decisión del autor:** leer la guía así: la coma separa signos y basta uno; dentro de un signo, todas las partes van juntas; si está incompleto, revisión humana. También los sinónimos, las 31 palabras de especialidad que no están en los datos, los valores de confianza y mandar a revisión lo que no se entiende.

## Tres errores explicados
1. **Signo incompleto que sale Regular (abierto).** «Control de lumbago conocido y se orina sin darse cuenta desde ayer.» sale **Regular** y debía ir a revisión humana: hay compromiso de esfínteres sin pérdida de fuerza. «Control» se refiere al lumbago, pero sin una coma vale por toda la frase, y «se orina sin darse cuenta» no está en el vocabulario. *Qué cambiaría:* separar también por «y», y sumar un modelo de lenguaje que solo pueda subir la urgencia.
2. **Lo que no se entendía salía Regular (corregido).** «Dice que ya no vale la pena vivir y regaló sus cosas; control de depresión.» salía **Regular** en la versión 3, porque no aparece ninguna palabra de alarma conocida. La versión 4 exige entender cada cláusula y sale **Revisión humana**. *Costo:* DER-074, un dolor de talón Regular, va a revisión.
3. **Especialidad sin pista (abierto).** «Defeca sangre roja desde ayer y está pálido.» va a **Otra** y es Gastroenterología: no contiene ninguna palabra conocida. La urgencia queda segura (Revisión humana). *Qué cambiaría:* un vocabulario validado por un médico o una terminología estándar (SNOMED CT).

## Errores de urgencia por tipo de derivación (40 oficiales)
| tipo de derivación | casos | 1. Regla simple | 2. Vocabulario | 3. Contexto | 4. Prudencia |
|---|---|---|---|---|---|
| Cardiología | 8 | 5 | 3 | 0 | 0 |
| Traumatología | 9 | 2 | 1 | 0 | 1 |
| Dermatología | 6 | 3 | 0 | 0 | 0 |
| Gastroenterología | 7 | 5 | 1 | 0 | 0 |
| Salud mental | 5 | 3 | 3 | 0 | 0 |
| Otra | 5 | 0 | 0 | 0 | 0 |
| Total | 40 | 18 | 8 | 0 | 1 |

Ir a revisión humana cuenta aquí como error, aunque sea un resultado seguro. Con 5 a 9 casos por tipo, no es un ranking de especialidades. El detalle con las frases nuevas está en la sección 9.3 del cuaderno.

## Límites
- **Solo 8 Urgentes, una por signo salvo sangrado digestivo.** Cero errores en 8 casos independientes sería compatible con fallar hasta en un 31% de las Urgentes (95 % de confianza), y estos se usaron para construir.
- **El azar también separa:** una frase sobre peso y talla aparece en 6 de 8 Urgentes y 8 de 32 del resto, sin razón clínica.
- **Son plantillas:** hay 49 motivos distintos en 120 derivaciones. No se probó con textos reales.
- Las frases administrativas se reconocen por estar en estos datos. Con otra redacción, más casos irían a revisión.
- Ningún médico validó los sinónimos, el criterio de especialidad ni mi lectura de la guía. Exigir el signo completo manda a revisión casos como «dolor de pecho con náuseas».

## Privacidad
Teléfonos, correos, RUT y nombres se ocultan antes de todo. Una frase con un dato personal se enmascara, no se borra, para no perder el síntoma. No se ocultan nombres en mayúsculas ni los que no vienen tras «Paciente», «Sr.», «Sra.», «Don» o «Doña».

## Costo y respaldo (R6)
No se usa IA externa, por lo que cada derivación cuesta $0. El componente está preparado para conectar una. Si esa IA no responde, se devuelve la regla simple marcada como respaldo, como pide el enunciado (R6); por seguridad, un «Regular» del respaldo pasa a revisión humana. Si responde, no puede bajar la urgencia que dan las reglas.

## Uso de IA
Un asistente de IA revisó mi primera versión, escribió gran parte del código y los textos de este cuaderno, propuso los sinónimos y escribió las 20 frases nuevas.

Definí mi proceso y usé IA para depurarlo e implementarlo en código. Luego usé IA para probar distintas opciones, generar sinónimos y escribir casos de prueba. En particular, le pedí a la IA que nunca me diera en el gusto porque sí: su deber es cuestionar ideas y ayudar a encauzar la búsqueda y el refinamiento de la solución. Yo definí el proceso y tomé las decisiones; la IA propuso alternativas, las cuestionó y generó el código.

La decisión final siempre es de una persona. No es una indicación médica.
