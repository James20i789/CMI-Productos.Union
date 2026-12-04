# Cuadro de Mando Integral de Productos Unión

Tablero interactivo para dar seguimiento a la estrategia de Productos Unión con el enfoque de Cuadro de Mando Integral (CMI). El caso plantea aumentar la participación en el mercado de alimentos y bebidas saludables para elevar los ingresos y sostener la rentabilidad.

[Ver el manual del CMI (PDF)](docs/proceso-integral-cmi-productos-union.pdf) · [Descargar PDF](docs/proceso-integral-cmi-productos-union.pdf?raw=true)

El tablero vincula **10 objetivos estratégicos con 10 indicadores e iniciativas**. Los organiza en cuatro perspectivas. La lectura del mapa va de Aprendizaje y Crecimiento a Procesos Internos, Clientes y Financiera.

| Perspectiva | Indicadores |
| --- | --- |
| Financiera | F1 · Retorno sobre la inversión (ROI), F2 · Crecimiento en ventas |
| Clientes | C1 · Retención, C2 · Satisfacción, C3 · Recordación de marca |
| Procesos Internos | P1 · Pedidos perfectos (OTIF), P2 · Nuevos productos o mejoras de proceso |
| Aprendizaje y Crecimiento | A1 · Cobertura del plan de incentivos, A2 · Clima laboral, A3 · Capacitaciones por empleado |

## Cómo abrir el tablero

Clona el repositorio y abre `CMI-ProductosUnión.html` en un navegador con JavaScript habilitado. [Archivo HTML del tablero](CMI-ProductosUni%C3%B3n.html)

```bash
git clone https://github.com/James20i789/CMI-Productos.Union.git
cd CMI-Productos.Union
```

La aplicación funciona en el navegador y prescinde de instalación, compilación y servidor de aplicación. Carga Tailwind CSS, Chart.js 4.4.1 y las tipografías de Google Fonts desde Internet.

## Vistas del tablero

| Vista | Qué puedes hacer |
| --- | --- |
| Dashboard CMI | Comparar valores actuales y metas con gráficos de barras y radar, consultar el semáforo y las fichas técnicas, ajustar indicadores y simular escenarios. |
| Gestión y Registro en Vivo | Editar indicadores por área, consultar la bitácora en horario de Lima (PET), exportar el estado a JSON o restablecer los valores iniciales. |
| Procesos e Iniciativas | Explorar los 3 macroprocesos y marcar el avance de los 30 hitos de las 10 iniciativas. |
| Mapa Estratégico | Seleccionar objetivos y recorrer las hipótesis de causa y efecto H1, H2 y H3. |
| Matriz y Metodología | Consultar fórmulas, frecuencias, fuentes y responsables, exportar la matriz a CSV y recorrer los ocho pasos de diseño del CMI. |

## Datos y simulación

- El tablero parte de los valores del caso. El modo **Pulso ERP/CRM** genera actualizaciones simuladas cada cinco segundos en el navegador. Las fuentes ERP, CRM y WMS descritas en el manual corresponden al modelo operativo.
- El selector de roles habilita la edición por perspectiva en **Gestión y Registro en Vivo**. Los valores modificados, los hitos y la bitácora se guardan en el almacenamiento local del navegador (`localStorage`).
- El simulador de efecto cascada proyecta cambios en Clientes y Finanzas al ajustar los indicadores de Aprendizaje y Crecimiento y de Procesos Internos. Aplicar el escenario actualiza los valores del tablero con la proyección.
- El tablero calcula la brecha como valor actual menos meta y promedia el cumplimiento de los 10 indicadores. Con los valores iniciales del HTML, muestra **53,5 %** de cumplimiento global. El manual indica **59,1 %** en la sección 4.1.

## Manual del CMI

El manual describe el ciclo operativo de seis etapas, los ocho pasos de diseño, las reglas de medición, los macroprocesos, las hipótesis del mapa estratégico y la matriz de indicadores.

## Autor

<table>
  <tr>
    <td align="center" valign="middle" width="120">
      <a href="https://github.com/James20i789"><img src="https://avatars.githubusercontent.com/u/197356014?v=4" width="92" height="92" alt="Avatar de James Rios"></a>
    </td>
    <td valign="middle">
      <strong><code>@author JamesRios</code></strong><br>
      Programador en desarrollo y autor de este proyecto <strong> CMI-ProductosUnión | DASHBOARD</strong>.
      <br><br>
      <a href="https://github.com/James20i789">@James20i789</a> · <a href="https://www.instagram.com/jamechouu.rs__/">Instagram</a> · <a href="https://web.facebook.com/james.alfredo.3979489/">Facebook</a>
    </td>
  </tr>
</table>

<sub>© 2026 James Rios</sub>
