# Taller React · Catálogo
Requisitos: Node.js 22.12+ (o Node 20.19+), npm y navegador.

```bash
npm install
npm run dev
```
Abre la URL que aparece en terminal y F12 → Consola. El reloj comienza pausado. Pulsa Cambiar padre +1 o Iniciar reloj. Cambia la categoría para comprobar un recálculo legítimo. El tiempo mostrado es el del último cálculo, no el del render completo. Los logs cuentan ejecuciones; Profiler mide trabajo de render, no modificaciones DOM.

El proyecto inicial no usa las cuatro APIs estudiadas. Buscar/Cancelar tiene un fallo intencionado y Enfocar está pendiente. La carga artificial es únicamente didáctica. No se activa StrictMode ni React Compiler para aislar las mediciones; en aplicaciones reales conviene StrictMode. Recarga tras editar para comparar desde cero. Si la carga es demasiado baja, aumenta 3500000 a 15000000.

Documentación: https://es.react.dev/reference/react/memo · https://es.react.dev/reference/react/useMemo · https://es.react.dev/reference/react/useCallback · https://es.react.dev/reference/react/useRef

## Estilos con Emotion
El proyecto utiliza TypeScript (TSX), `@emotion/react` y `@emotion/styled`. Los estilos están en `src/styles.ts`; los componentes estilizados se declaran fuera de App para conservar su identidad entre renders. No se necesita configuración especial de JSX porque se usa `styled` y el componente `Global`. Los ejercicios y las mediciones de la guía siguen siendo los mismos.

## Adaptación a TypeScript
La guía PDF sigue siendo válida: `App.jsx` pasa a `App.tsx` y `main.jsx` a `main.tsx`. Conserva los tipos al modificar las funciones. Para el reto de referencias, utiliza `useRef<HTMLInputElement>(null)` y `useRef<ReturnType<typeof setTimeout> | null>(null)`; comprueba que el identificador no sea null antes de cancelar. Ejecuta `npm run typecheck` para revisar tipos y `npm run build` para generar la compilación.

Q1. ¿Por qué se ejecuta calculate si solo cambia el reloj?
Porque cuando cambia el estado seconds del reloj, React vuelve a ejecutar el componente App. Al ejecutarse de nuevo, también se vuelve a llamar a la función calculate, aunque los productos y la categoría no hayan cambiado. Esto provoca un cálculo innecesario.
Q2. ¿Se ha modificado necesariamente el DOM de Summary? Distingue cálculo, render y commit.
No, no necesariamente se ha modificado el DOM de Summary.
Cálculo: se ejecuta la función calculate para filtrar los productos y obtener los resultados.
Render: React vuelve a ejecutar los componentes para comprobar qué debe mostrarse en pantalla.
Commit: React aplica al DOM los cambios necesarios si detecta que algo ha cambiado.
En este caso, aunque React vuelva a renderizar Summary, si su contenido sigue siendo el mismo, no tiene por qué modificar el DOM.


Q3. a) ¿Qué diferencia hay entre un cálculo de 0 ms y uno no ejecutado?
b) ¿Por qué pueden variar los tiempos del mismo cálculo?

a) Un cálculo de 0 ms significa que la función se ha ejecutado, pero ha tardado tan poco que el tiempo medido aparece como 0 ms. Si no se ha ejecutado, significa que la función no se ha llamado.

b) Los tiempos pueden variar dependiendo de la carga del ordenador, los procesos que estén ejecutándose, el navegador y las optimizaciones de JavaScript.

**Q4. Escribe los cuatro resultados de Object.is y explica la diferencia entre comparar valores simples y referencias de objetos o funciones.**

Los resultados son: true, false, false y true.

Los valores simples, como las cadenas de texto, se comparan por su valor. En cambio, los arrays y las funciones se comparan por su referencia en memoria. Aunque tengan el mismo contenido o código, pueden ser objetos diferentes.

**Q5. ¿Por qué memo puede funcionar con Summary pero todavía no con ProductList?**

Memo funciona con Summary porque recibe una cadena de texto llamada category, que mantiene la misma referencia mientras no cambie la categoría.

ProductList sigue ejecutándose porque recibe dos propiedades que cambian de referencia en cada render de App: items, que es un array nuevo creado por calculate mediante filter, y onAdd, que es una función nueva declarada dentro de App.

Por eso memo detecta cambios en las propiedades y vuelve a ejecutar ProductList.

**useMemo: ¿Qué problema resuelve?**

useMemo permite memorizar el resultado de un cálculo y reutilizarlo mientras sus dependencias no cambien.

En esta práctica hemos utilizado:

`const result = useMemo(() => calculate(PRODUCTS, category), [category]);`

Así evitamos ejecutar calculate cuando cambia el reloj o la cesta. El cálculo solamente vuelve a ejecutarse cuando cambia la categoría.


**Q6. ¿Qué diferencia existe entre useMemo y useCallback?**

useMemo memoriza el resultado de un cálculo y devuelve ese resultado mientras sus dependencias no cambien.

useCallback memoriza una función y conserva su referencia entre renderizados mientras sus dependencias no cambien.

En esta práctica, useMemo evita repetir el cálculo del catálogo y useCallback evita crear una nueva función add en cada renderizado.