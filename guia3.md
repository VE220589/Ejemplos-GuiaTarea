# Guía 3 — Creación de Componentes React, Parte I
**Diseño y Programación de Software Multiplataforma · DPS104 · Ciclo II-2026**
Universidad Don Bosco · Ing. Rafael Alexander Torres Rodríguez, MGTR

---

## I. Objetivos

Que el estudiante sea capaz de:

- Diseñar y construir **componentes React reutilizables** usando TypeScript e interfaces tipadas.
- Aplicar el sistema de **props tipadas** para comunicar datos entre componentes padre e hijo.
- Gestionar el **estado local** con el hook `useState<T>` genérico en componentes funcionales.
- Construir **formularios con validación en tiempo real** usando tipos de unión y manejo de errores tipado.
- Implementar **composición de componentes** y comunicación hijo→padre mediante props de función.

---

## II. Introducción Teórica

### ¿Qué es un Componente React?

Un componente React es una **función TypeScript que retorna JSX**. Es la unidad mínima e independiente de la interfaz: encapsula su propia lógica, estilos y marcado, y puede reutilizarse en cualquier parte de la aplicación pasándole distintos datos mediante **props**.

En 2026, la forma estándar de escribir componentes es con **funciones y hooks**. Los componentes de clase quedaron obsoletos desde React 17 y no deben usarse en proyectos nuevos.

### Anatomía de un componente funcional tipado

```mermaid
flowchart LR
    A["interface ProfileProps\n{ nombre: string\n  edad: number\n  avatar?: string }"] -->|"tipa"| B["const ProfileCard =\n({ nombre, edad }: ProfileProps)\n: JSX.Element => { ... }"]
    B -->|"retorna"| C["JSX\n<div>\n  <h2>{nombre}</h2>\n  <p>{edad} años</p>\n</div>"]
    C -->|"Virtual DOM diff"| D["DOM Real\nUI en navegador"]

    style A fill:#0d1117,stroke:#6c3eb5,color:#d2a8ff
    style B fill:#003f7f,stroke:#fdb913,color:#fff
    style C fill:#001f3f,stroke:#79c0ff,color:#79c0ff
    style D fill:#001f3f,stroke:#00a651,color:#00a651
```

### Props vs State — diferencias clave

| Concepto | Props | State |
|---|---|---|
| **Origen** | Vienen del componente padre | Se generan dentro del componente |
| **Mutabilidad** | Solo lectura — el hijo no las modifica | Mutable con `setState` |
| **Tipado** | `interface NombreProps { ... }` | `useState<T>(valorInicial)` |
| **Cuándo usar** | Pasar datos de padre a hijo | Datos que cambian con el tiempo |
| **Re-render** | Sí, cuando el padre las actualiza | Sí, cuando el estado cambia |

### ¿Por qué TypeScript en React?

TypeScript agrega **tipado estático** a JavaScript. En React, esto significa:

- VSCode marca errores de props **antes de ejecutar** el código
- Autocompletado de props al usar un componente
- Refactoring seguro — si cambias una `interface`, TypeScript señala todos los usos afectados
- Documentación implícita — la `interface` describe qué espera el componente

```tsx
// ✗ JavaScript — el error aparece en tiempo de ejecución
function Card({ nombre }) { return <h2>{nombre.toUpperCase()}</h2> }
<Card /> // nombre es undefined — crash silencioso

// ✓ TypeScript — el error aparece en el editor, antes de correr
interface CardProps { nombre: string }
const Card = ({ nombre }: CardProps): JSX.Element => <h2>{nombre.toUpperCase()}</h2>
<Card /> // Error: falta la prop requerida 'nombre' ← VSCode lo marca en rojo
```

### App Router y "use client"

Next.js 15 usa el **App Router** donde todos los componentes son **Server Components** por defecto (se renderizan en el servidor). Para usar `useState`, eventos del DOM o cualquier API del navegador, debes agregar `"use client"` al inicio del archivo:

```tsx
"use client"; // ← obligatorio para hooks y eventos
import { useState } from "react";

export default function Contador() {
  const [n, setN] = useState<number>(0);
  return <button onClick={() => setN(n + 1)}>Clicks: {n}</button>;
}
```

---

## III. Requisitos

| N° | Cantidad | Descripción |
|---|---|---|
| 1 | 1 | PC con **Visual Studio Code** instalado |
| 2 | 1 | **Node.js 20 LTS** instalado — verificar con `node --version` |
| 3 | 1 | **npm 10+** incluido con Node.js — verificar con `npm --version` |
| 4 | 1 | Guía 2 completada |
| 5 | 1 | Cuenta de **GitHub** |
| 6 | 1 | Conexión a Internet |

---

## IV. Procedimiento — Configuración del entorno

### Paso 1 — Crear el proyecto

Abre **Visual Studio Code**, luego la terminal integrada con `Ctrl + `` ` `` ` y ejecuta:

```bash
npx create-next-app@latest guia03-componentes
```

El asistente hará preguntas. Responde exactamente así:

| Pregunta | Respuesta |
|---|---|
| Would you like to use TypeScript? | **Yes** |
| Would you like to use ESLint? | **Yes** |
| Would you like to use Tailwind CSS? | **No** |
| Would you like to use the `src/` directory? | **Yes** |
| Would you like to use App Router? | **Yes** |
| Would you like to customize the import alias? | **No** |

> ⚠️ **Importante:** Selecciona **Yes en TypeScript** y **No en Tailwind CSS**. Usaremos CSS Modules para los estilos.

### Paso 2 — Abrir el proyecto y revisar la estructura

En VSCode: `File → Open Folder` y selecciona `guia03-componentes`. Verás esta estructura:

```
guia03-componentes/
├── src/
│   ├── app/
│   │   ├── page.tsx         ← componente raíz (lo modificamos en cada ejercicio)
│   │   ├── layout.tsx       ← layout global
│   │   └── page.module.css  ← estilos del page
│   └── components/          ← CREAR esta carpeta
│       ├── ProfileCard.tsx   ← Ejercicio 1
│       ├── ProductList.tsx   ← Ejercicio 2
│       ├── RegisterForm.tsx  ← Ejercicio 3
│       └── ShoppingCart.tsx  ← Ejercicio 4
├── tsconfig.json
└── package.json
```

### Paso 3 — Limpiar estilos base

Abre `src/app/page.module.css`, borra todo el contenido y pega:

```css
/* ── Estilos base Guía 3 ── */
.main {
  background-color: #f4f6f9;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-family: 'Inter', sans-serif;
}

.container {
  width: 100%;
  max-width: 960px;
}

.title {
  font-size: 1.8rem;
  font-weight: 800;
  color: #001f3f;
  margin-bottom: 8px;
}

.subtitle {
  font-size: 0.95rem;
  color: #5a6a7e;
  margin-bottom: 32px;
}

.error {
  color: #c0392b;
  background: #fdf0ee;
  border-left: 4px solid #c0392b;
  padding: 8px 14px;
  border-radius: 0 6px 6px 0;
  font-size: 0.88rem;
}
```

### Paso 4 — Crear la carpeta components

En VSCode, clic derecho sobre la carpeta `src` → **New Folder** → escribe `components`. Aquí vivirán todos los componentes de esta guía.

> ✅ **Entorno listo.** Ejecuta `npm run dev` y abre `http://localhost:3000` para verificar que el proyecto corre correctamente antes de continuar.

---

## Ejercicio 1 — Tarjeta de Perfil: interfaces y props tipadas

> Construir un componente `ProfileCard` que recibe datos de un usuario mediante props tipadas y los presenta en una tarjeta visual. El objetivo es entender cómo `interface` define el contrato entre componente padre e hijo.

### Concepto clave — interface

Una `interface` en TypeScript define la **forma exacta** que deben tener las props de un componente. Si el padre pasa un dato del tipo incorrecto, o falta una prop requerida, VSCode lo marca en rojo **antes de ejecutar el código**.

```tsx
interface ProfileProps {
  nombre: string;       // requerida — string
  rol: string;          // requerida — string
  tecnologias: string[]; // requerida — arreglo de strings
  avatar?: string;      // opcional — el ? lo indica
  disponible?: boolean; // opcional con valor por defecto
}
```

### Flujo del ejercicio

```mermaid
flowchart TD
    A["page.tsx\nperfiles: ProfileProps[]\ndatos hardcoded"] -->|"props por .map()"| B["ProfileCard.tsx\n({ nombre, rol,\ntecnologias, disponible })"]
    B --> C["Avatar\nuseURL o placeholder"]
    B --> D["Badge\n✓ Disponible / ✗ No disponible\nrenderizado condicional"]
    B --> E["Chips de tecnologías\n.map() sobre string[]"]

    I["interface ProfileProps\nnombre · rol · tecnologias[]\navatar? · disponible?"] -.->|"tipa props"| B

    style A fill:#001f3f,stroke:#fdb913,color:#fdb913
    style B fill:#003f7f,stroke:#fdb913,color:#fff
    style C fill:#0d1117,stroke:#79c0ff,color:#79c0ff
    style D fill:#0d1117,stroke:#ffa657,color:#ffa657
    style E fill:#0d1117,stroke:#7ee787,color:#7ee787
    style I fill:#0d1117,stroke:#6c3eb5,color:#d2a8ff
```

### Paso 1 — Crear ProfileCard.tsx

Dentro de `src/components/` crea el archivo `ProfileCard.tsx` y pega:

```tsx
// src/components/ProfileCard.tsx

// Interface: define exactamente qué props acepta este componente
interface ProfileProps {
  nombre: string;
  rol: string;
  tecnologias: string[];
  avatar?: string;          // opcional
  disponible?: boolean;     // opcional
}

// Componente funcional — retorna JSX.Element
const ProfileCard = ({
  nombre,
  rol,
  tecnologias,
  avatar,
  disponible = true,        // valor por defecto si no se pasa la prop
}: ProfileProps): JSX.Element => {
  return (
    <div style={{
      border: '2px solid #003f7f', borderRadius: '12px',
      padding: '20px', maxWidth: '300px', background: '#fff',
      boxShadow: '0 2px 8px rgba(0,63,127,.08)'
    }}>

      {/* Avatar — operador ?? para valor de respaldo */}
      <img
        src={avatar ?? `https://ui-avatars.com/api/?name=${nombre}&background=003f7f&color=fff`}
        alt={nombre}
        style={{ width: '72px', height: '72px', borderRadius: '50%', border: '3px solid #fdb913' }}
      />

      <h3 style={{ margin: '12px 0 4px', color: '#001f3f' }}>{nombre}</h3>
      <p style={{ color: '#5a6a7e', margin: '0 0 12px', fontSize: '.9rem' }}>{rol}</p>

      {/* Renderizado condicional con operador ternario */}
      <span style={{
        background: disponible ? '#edfaf3' : '#fdf0ee',
        color: disponible ? '#007a3d' : '#c0392b',
        padding: '3px 12px', borderRadius: '20px', fontSize: '.75rem', fontWeight: 600
      }}>
        {disponible ? '✓ Disponible' : '✗ No disponible'}
      </span>

      {/* Renderizado de arreglo con .map() */}
      <div style={{ marginTop: '14px', display: 'flex', flexWrap: 'wrap', gap: '6px' }}>
        {tecnologias.map((tech: string) => (
          <span key={tech} style={{
            background: '#e6f1fb', color: '#003f7f',
            padding: '2px 8px', borderRadius: '4px', fontSize: '.73rem', fontWeight: 600
          }}>
            {tech}
          </span>
        ))}
      </div>
    </div>
  );
};

export default ProfileCard;
```

### Paso 2 — Usar ProfileCard en page.tsx

Abre `src/app/page.tsx`, borra todo el contenido y pega:

```tsx
// src/app/page.tsx
import styles from "./page.module.css";
import ProfileCard from "../components/ProfileCard";

// Reutilizamos la interface — en un proyecto real estaría en types/index.ts
interface ProfileProps {
  nombre: string;
  rol: string;
  tecnologias: string[];
  avatar?: string;
  disponible?: boolean;
}

// Datos hardcoded — en ejercicios futuros vendrán de una API
const perfiles: ProfileProps[] = [
  {
    nombre: "Ana García",
    rol: "Frontend Developer",
    tecnologias: ["React", "TypeScript", "Next.js"],
    disponible: true,
  },
  {
    nombre: "Carlos Mejía",
    rol: "Full Stack Developer",
    tecnologias: ["Node.js", "React", "PostgreSQL"],
    disponible: false,
  },
  {
    nombre: "María Torres",
    rol: "UI/UX Designer & Dev",
    tecnologias: ["Figma", "React", "CSS Modules"],
    disponible: true,
  },
];

export default function Home() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <h1 className={styles.title}>Directorio de Perfiles</h1>
        <p className={styles.subtitle}>Componentes reutilizables con props tipadas</p>
        <div style={{ display: 'flex', flexWrap: 'wrap', gap: '20px' }}>
          {perfiles.map((perfil) => (
            <ProfileCard
              key={perfil.nombre}
              nombre={perfil.nombre}
              rol={perfil.rol}
              tecnologias={perfil.tecnologias}
              disponible={perfil.disponible}
            />
          ))}
        </div>
      </div>
    </main>
  );
}
```

### Paso 3 — Probar

```bash
npm run dev
```

Abre `http://localhost:3000`. Deberías ver tres tarjetas con avatar, nombre, rol, badge de disponibilidad y chips de tecnologías.

### Notas clave

- **`interface` vs `type`**: Se prefiere `interface` para props de componentes porque soporta extensión con `extends`. Usa `type` para uniones (`"a" | "b"`) o tipos de utilidad.
- **Props opcionales `?`**: Si no se pasa la prop, su valor es `undefined`. Puedes definir un valor por defecto en la desestructuración: `disponible = true`.
- **`key` en `.map()`**: React la necesita para identificar qué elementos cambiar en el Virtual DOM. Debe ser única y estable — nunca uses el índice del arreglo como key en listas que pueden reordenarse.
- **Operador `??`**: `avatar ?? fallback` retorna `fallback` solo si `avatar` es `null` o `undefined`. Diferente a `||` que también activa con `""` o `0`.
- **Renderizado condicional**: El ternario `condicion ? a : b` es el patrón idiomático en JSX para alternar contenido o estilos.

> 🧪 **Simulador — ProfileCard:** La guía HTML incluye un simulador interactivo donde puedes ingresar nombre, rol, tecnologías y disponibilidad para ver la tarjeta renderizada en tiempo real sin necesidad de correr el proyecto.

---

## Ejercicio 2 — Lista de Productos con Filtro: useState y .filter()

> Construir un componente `ProductList` que muestra una lista de productos y permite filtrarlos por categoría en tiempo real usando `useState<string>`.

### Concepto clave — useState genérico

`useState<T>` es un Hook que agrega estado local a un componente funcional. El genérico `<T>` indica el tipo del estado:

```tsx
const [categoria, setCategoria] = useState<string>("todas");
// categoria: string  — valor actual
// setCategoria: (val: string) => void  — función para actualizarlo
```

Cuando llamas a `setCategoria("electronica")`, React re-renderiza el componente con el nuevo valor.

### Flujo del ejercicio

```mermaid
flowchart TD
    A["productos: Producto[]\ndatos hardcoded"] --> B["useState&lt;string&gt;\ncategoria = 'todas'"]
    B --> C{"filtrar\n.filter()"}
    C -->|"categoria === 'todas'"| D["Mostrar todos"]
    C -->|"categoria específica"| E["Mostrar solo esa categoría"]
    D --> F["productosFiltrados.map()\n=> ProductCard"]
    E --> F
    G["Botones de categoría\nonClick → setCategoria"] --> B

    style A fill:#001f3f,stroke:#fdb913,color:#fdb913
    style B fill:#003f7f,stroke:#79c0ff,color:#79c0ff
    style C fill:#0d1117,stroke:#ffa657,color:#ffa657
    style D fill:#0d1117,stroke:#7ee787,color:#7ee787
    style E fill:#0d1117,stroke:#7ee787,color:#7ee787
    style F fill:#001f3f,stroke:#00a651,color:#00a651
    style G fill:#003f7f,stroke:#fdb913,color:#fdb913
```

### Paso 1 — Crear ProductList.tsx

Crea `src/components/ProductList.tsx`:

```tsx
// src/components/ProductList.tsx
"use client"; // necesario para useState
import { useState } from "react";

// Interfaces tipadas
interface Producto {
  id: number;
  nombre: string;
  precio: number;
  categoria: string;
  enStock: boolean;
}

// Datos hardcoded
const productosData: Producto[] = [
  { id: 1, nombre: "Laptop Pro 15",      precio: 1299, categoria: "electronica", enStock: true  },
  { id: 2, nombre: "Mouse Inalámbrico",  precio: 35,   categoria: "electronica", enStock: true  },
  { id: 3, nombre: "Camiseta Básica",    precio: 18,   categoria: "ropa",        enStock: true  },
  { id: 4, nombre: "Jeans Slim",         precio: 45,   categoria: "ropa",        enStock: false },
  { id: 5, nombre: "Silla Ergonómica",   precio: 280,  categoria: "muebles",     enStock: true  },
  { id: 6, nombre: "Escritorio Standing",precio: 450,  categoria: "muebles",     enStock: false },
  { id: 7, nombre: "Teclado Mecánico",   precio: 95,   categoria: "electronica", enStock: true  },
  { id: 8, nombre: "Audífonos BT",       precio: 79,   categoria: "electronica", enStock: true  },
];

// Categorías únicas derivadas de los datos
const categorias: string[] = ["todas", ...Array.from(new Set(productosData.map(p => p.categoria)))];

export default function ProductList(): JSX.Element {
  // Estado del filtro — string tipado
  const [categoriaActiva, setCategoriaActiva] = useState<string>("todas");

  // Filtrado derivado del estado — no necesita otro useState
  const productosFiltrados: Producto[] = categoriaActiva === "todas"
    ? productosData
    : productosData.filter((p: Producto) => p.categoria === categoriaActiva);

  return (
    <div>
      <h2 style={{ color: '#001f3f', marginBottom: '16px' }}>Catálogo de Productos</h2>

      {/* Botones de filtro */}
      <div style={{ display: 'flex', gap: '10px', flexWrap: 'wrap', marginBottom: '24px' }}>
        {categorias.map((cat: string) => (
          <button
            key={cat}
            onClick={() => setCategoriaActiva(cat)}
            style={{
              padding: '6px 18px', borderRadius: '20px', border: '2px solid #003f7f',
              background: categoriaActiva === cat ? '#003f7f' : 'transparent',
              color: categoriaActiva === cat ? '#fff' : '#003f7f',
              fontWeight: 600, cursor: 'pointer', textTransform: 'capitalize',
              transition: 'all .2s'
            }}
          >
            {cat}
          </button>
        ))}
      </div>

      {/* Contador de resultados */}
      <p style={{ color: '#5a6a7e', fontSize: '.88rem', marginBottom: '16px' }}>
        Mostrando <strong>{productosFiltrados.length}</strong> producto(s)
      </p>

      {/* Grid de productos */}
      <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fill, minmax(220px, 1fr))', gap: '16px' }}>
        {productosFiltrados.map((producto: Producto) => (
          <div key={producto.id} style={{
            background: '#fff', border: '1px solid #e2e8f0', borderRadius: '10px',
            padding: '18px', boxShadow: '0 2px 6px rgba(0,63,127,.06)'
          }}>
            <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'flex-start' }}>
              <span style={{
                background: '#e6f1fb', color: '#003f7f',
                padding: '2px 8px', borderRadius: '4px', fontSize: '.7rem', fontWeight: 700,
                textTransform: 'capitalize'
              }}>
                {producto.categoria}
              </span>
              <span style={{
                fontSize: '.7rem', fontWeight: 700,
                color: producto.enStock ? '#007a3d' : '#c0392b'
              }}>
                {producto.enStock ? '● En stock' : '○ Agotado'}
              </span>
            </div>
            <h4 style={{ margin: '12px 0 6px', color: '#1a2332', fontSize: '.95rem' }}>
              {producto.nombre}
            </h4>
            <p style={{ color: '#003f7f', fontWeight: 800, fontSize: '1.1rem', margin: 0 }}>
              ${producto.precio.toLocaleString()}
            </p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Paso 2 — Actualizar page.tsx

```tsx
// src/app/page.tsx
import styles from "./page.module.css";
import ProductList from "../components/ProductList";

export default function Home() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <h1 className={styles.title}>Tienda Online</h1>
        <p className={styles.subtitle}>Lista de productos con filtro por categoría</p>
        <ProductList />
      </div>
    </main>
  );
}
```

### Paso 3 — Probar

```bash
npm run dev
```

Prueba hacer clic en los botones de categoría. El listado debe actualizarse en tiempo real sin recargar la página.

### Notas clave

- **Estado derivado**: `productosFiltrados` se calcula directamente de `categoriaActiva` y `productosData` — no necesita su propio `useState`. Si algo puede calcularse de otro estado, no lo pongas en estado.
- **`Array.from(new Set(...))`**: Forma idiomática para obtener valores únicos de un arreglo en TypeScript.
- **`"use client"` es obligatorio**: Sin esta directiva, Next.js 15 lanza un error al usar `useState` en un Server Component.
- **`.filter()` no muta**: Siempre retorna un nuevo arreglo — nunca modifica el original. Es la forma segura de trabajar con estado en React.

> 🧪 **Simulador — Lista con Filtro:** La guía HTML incluye un simulador interactivo con los botones de categoría funcionando. Haz clic en cada categoría para ver cómo `useState<string>` y `.filter()` actualizan el listado en tiempo real.

---

## Ejercicio 3 — Formulario de Registro con Validación: useState múltiple y type de unión

> Construir un formulario de registro con múltiples campos, validación en tiempo real y mensajes de error tipados. Se usa `type` de unión para los campos y `Record<Campo, string>` para los errores.

### Concepto clave — type de unión y Record

```tsx
// type de unión — solo estos valores son válidos como campo
type Campo = "nombre" | "email" | "password" | "confirmar";

// Record<K, V> — objeto con claves del tipo K y valores del tipo V
// Garantiza que el objeto tenga EXACTAMENTE las claves del tipo Campo
const errores: Record<Campo, string> = {
  nombre: "",
  email: "",
  password: "",
  confirmar: "",
};
```

### Flujo del ejercicio

```mermaid
flowchart TD
    A["Usuario escribe\nen un campo"] --> B["onChange dispara\nhandleChange(campo, valor)"]
    B --> C["setFormData()\nuseState&lt;Record&lt;Campo,string&gt;&gt;"]
    C --> D["validarCampo(campo, valor)"]
    D --> E{"¿Válido?"}
    E -->|"No"| F["setErrores()\nmensaje de error"]
    E -->|"Sí"| G["setErrores()\nerror = ''"]
    F --> H["Mostrar en rojo\nbajo el input"]
    G --> I["Input con borde verde"]

    J["Usuario presiona\nRegistrar"] --> K["validarTodo()"]
    K --> L{"¿Sin errores?"}
    L -->|"Sí"| M["setExito(true)\nFormulario enviado"]
    L -->|"No"| N["Mostrar todos\nlos errores"]

    style A fill:#001f3f,stroke:#fdb913,color:#fdb913
    style B fill:#003f7f,stroke:#79c0ff,color:#79c0ff
    style C fill:#003f7f,stroke:#79c0ff,color:#79c0ff
    style D fill:#003f7f,stroke:#d2a8ff,color:#d2a8ff
    style E fill:#0d1117,stroke:#ffa657,color:#ffa657
    style F fill:#0d1117,stroke:#ff7b72,color:#ff7b72
    style G fill:#0d1117,stroke:#7ee787,color:#7ee787
    style M fill:#001f3f,stroke:#00a651,color:#00a651
    style N fill:#0d1117,stroke:#ff7b72,color:#ff7b72
```

### Paso 1 — Crear RegisterForm.tsx

Crea `src/components/RegisterForm.tsx`:

```tsx
// src/components/RegisterForm.tsx
"use client";
import { useState } from "react";

// type de unión — los únicos valores válidos para identificar un campo
type Campo = "nombre" | "email" | "password" | "confirmar";

// Tipos para el estado del formulario y los errores
type FormData   = Record<Campo, string>;
type FormErrors = Record<Campo, string>;

// Estado inicial tipado — vacío pero con todas las claves
const initialData: FormData = { nombre: "", email: "", password: "", confirmar: "" };
const initialErrors: FormErrors = { nombre: "", email: "", password: "", confirmar: "" };

// ── Función de validación pura (fuera del componente) ────────
function validarCampo(campo: Campo, valor: string, formData: FormData): string {
  switch (campo) {
    case "nombre":
      if (!valor.trim()) return "El nombre es obligatorio";
      if (valor.trim().length < 3) return "El nombre debe tener al menos 3 caracteres";
      return "";
    case "email":
      if (!valor.trim()) return "El email es obligatorio";
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(valor)) return "Ingresa un email válido";
      return "";
    case "password":
      if (!valor) return "La contraseña es obligatoria";
      if (valor.length < 8) return "Mínimo 8 caracteres";
      if (!/[A-Z]/.test(valor)) return "Debe incluir al menos una mayúscula";
      if (!/[0-9]/.test(valor)) return "Debe incluir al menos un número";
      return "";
    case "confirmar":
      if (!valor) return "Confirma tu contraseña";
      if (valor !== formData.password) return "Las contraseñas no coinciden";
      return "";
    default:
      return "";
  }
}

export default function RegisterForm(): JSX.Element {
  const [formData, setFormData]   = useState<FormData>(initialData);
  const [errores, setErrores]     = useState<FormErrors>(initialErrors);
  const [exito, setExito]         = useState<boolean>(false);

  // Actualiza un campo y valida en tiempo real
  const handleChange = (campo: Campo, valor: string): void => {
    const nuevoFormData: FormData = { ...formData, [campo]: valor };
    setFormData(nuevoFormData);
    setErrores(prev => ({ ...prev, [campo]: validarCampo(campo, valor, nuevoFormData) }));
  };

  // Valida todos los campos antes del submit
  const handleSubmit = (): void => {
    const nuevosErrores: FormErrors = {
      nombre:    validarCampo("nombre",    formData.nombre,    formData),
      email:     validarCampo("email",     formData.email,     formData),
      password:  validarCampo("password",  formData.password,  formData),
      confirmar: validarCampo("confirmar", formData.confirmar, formData),
    };
    setErrores(nuevosErrores);

    const sinErrores = Object.values(nuevosErrores).every(e => e === "");
    if (sinErrores) setExito(true);
  };

  // Estilos reutilizables
  const inputStyle = (campo: Campo): React.CSSProperties => ({
    width: '100%', padding: '10px 14px', borderRadius: '8px',
    border: `2px solid ${errores[campo] ? '#c0392b' : formData[campo] ? '#00a651' : '#e2e8f0'}`,
    fontSize: '0.9rem', outline: 'none', boxSizing: 'border-box', marginTop: '6px',
    transition: 'border-color .2s'
  });

  if (exito) {
    return (
      <div style={{ background: '#edfaf3', border: '2px solid #00a651', borderRadius: '12px', padding: '32px', textAlign: 'center' }}>
        <p style={{ fontSize: '2rem', margin: '0 0 12px' }}>✅</p>
        <h3 style={{ color: '#007a3d', margin: '0 0 8px' }}>¡Registro exitoso!</h3>
        <p style={{ color: '#5a6a7e' }}>Bienvenido/a, <strong>{formData.nombre}</strong></p>
        <button onClick={() => { setFormData(initialData); setErrores(initialErrors); setExito(false); }}
          style={{ marginTop: '16px', padding: '8px 24px', background: '#003f7f', color: '#fff', border: 'none', borderRadius: '8px', cursor: 'pointer', fontWeight: 600 }}>
          Nuevo registro
        </button>
      </div>
    );
  }

  return (
    <div style={{ background: '#fff', border: '1px solid #e2e8f0', borderRadius: '12px', padding: '32px', maxWidth: '460px', boxShadow: '0 2px 12px rgba(0,63,127,.08)' }}>
      <h2 style={{ color: '#001f3f', marginBottom: '24px' }}>Crear cuenta</h2>

      {/* Campo Nombre */}
      <div style={{ marginBottom: '18px' }}>
        <label style={{ fontWeight: 600, color: '#1a2332', fontSize: '.9rem' }}>Nombre completo</label>
        <input
          type="text"
          value={formData.nombre}
          onChange={(e: React.ChangeEvent<HTMLInputElement>) => handleChange("nombre", e.target.value)}
          placeholder="Ana García"
          style={inputStyle("nombre")}
        />
        {errores.nombre && <p style={{ color: '#c0392b', fontSize: '.78rem', margin: '4px 0 0' }}>⚠ {errores.nombre}</p>}
      </div>

      {/* Campo Email */}
      <div style={{ marginBottom: '18px' }}>
        <label style={{ fontWeight: 600, color: '#1a2332', fontSize: '.9rem' }}>Email</label>
        <input
          type="email"
          value={formData.email}
          onChange={(e: React.ChangeEvent<HTMLInputElement>) => handleChange("email", e.target.value)}
          placeholder="ana@email.com"
          style={inputStyle("email")}
        />
        {errores.email && <p style={{ color: '#c0392b', fontSize: '.78rem', margin: '4px 0 0' }}>⚠ {errores.email}</p>}
      </div>

      {/* Campo Password */}
      <div style={{ marginBottom: '18px' }}>
        <label style={{ fontWeight: 600, color: '#1a2332', fontSize: '.9rem' }}>Contraseña</label>
        <input
          type="password"
          value={formData.password}
          onChange={(e: React.ChangeEvent<HTMLInputElement>) => handleChange("password", e.target.value)}
          placeholder="Mínimo 8 caracteres"
          style={inputStyle("password")}
        />
        {errores.password && <p style={{ color: '#c0392b', fontSize: '.78rem', margin: '4px 0 0' }}>⚠ {errores.password}</p>}
      </div>

      {/* Confirmar Password */}
      <div style={{ marginBottom: '24px' }}>
        <label style={{ fontWeight: 600, color: '#1a2332', fontSize: '.9rem' }}>Confirmar contraseña</label>
        <input
          type="password"
          value={formData.confirmar}
          onChange={(e: React.ChangeEvent<HTMLInputElement>) => handleChange("confirmar", e.target.value)}
          placeholder="Repite tu contraseña"
          style={inputStyle("confirmar")}
        />
        {errores.confirmar && <p style={{ color: '#c0392b', fontSize: '.78rem', margin: '4px 0 0' }}>⚠ {errores.confirmar}</p>}
      </div>

      <button
        onClick={handleSubmit}
        style={{ width: '100%', padding: '12px', background: '#003f7f', color: '#fff', border: 'none', borderRadius: '8px', fontSize: '1rem', fontWeight: 700, cursor: 'pointer' }}
      >
        Registrarse
      </button>
    </div>
  );
}
```

### Paso 2 — Actualizar page.tsx

```tsx
// src/app/page.tsx
import styles from "./page.module.css";
import RegisterForm from "../components/RegisterForm";

export default function Home() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <h1 className={styles.title}>Registro de Usuario</h1>
        <p className={styles.subtitle}>Formulario con validación en tiempo real</p>
        <RegisterForm />
      </div>
    </main>
  );
}
```

### Notas clave

- **`type` de unión**: `type Campo = "nombre" | "email" | ...` limita los valores válidos. TypeScript lanza error si intentas usar `"apellido"` como campo.
- **`Record<K, V>`**: Tipo utilitario que garantiza que el objeto tenga **exactamente** las claves del tipo `K`. Invaluable para formularios con campos conocidos.
- **Validación pura fuera del componente**: La función `validarCampo` no tiene efectos secundarios — toma datos, retorna un string. Esto la hace fácil de testear y reutilizar.
- **Spread operator en estado objeto**: `{ ...formData, [campo]: valor }` crea un nuevo objeto con todos los campos anteriores más el campo actualizado. Nunca mutes el estado directamente.
- **`React.CSSProperties`**: Tipo de TypeScript para objetos de estilo inline — activa autocompletado en VSCode.

> 🧪 **Simulador — Formulario con Validación:** La guía HTML incluye el formulario completamente funcional. Prueba ingresar datos incorrectos para ver los mensajes de error en tiempo real, y datos válidos para ver el mensaje de éxito.

---

## Ejercicio 4 — Carrito de Compras: composición de componentes y comunicación hijo→padre

> Construir una aplicación de carrito usando **composición de componentes**: un componente padre `ShoppingCart` gestiona el estado, y los hijos `ProductItem` y `CartSummary` reciben props y funciones para comunicarse hacia arriba.

### Concepto clave — comunicación hijo→padre

En React, los datos fluyen **de padre a hijo** mediante props. Para que un hijo actualice el estado del padre, el padre le pasa una **función como prop**:

```mermaid
flowchart LR
    A["ShoppingCart\nEstado: carrito[]"] -->|"onAgregar: fn"| B["ProductItem\nhijo"]
    A -->|"onEliminar: fn"| C["CartSummary\nhijo"]
    B -->|"llama onAgregar(producto)"| A
    C -->|"llama onEliminar(id)"| A

    style A fill:#003f7f,stroke:#fdb913,color:#fff
    style B fill:#0d1117,stroke:#79c0ff,color:#79c0ff
    style C fill:#0d1117,stroke:#7ee787,color:#7ee787
```

### Flujo completo del ejercicio

```mermaid
flowchart TD
    A["catalogo: Producto[]\ndatos fijos"] -->|"props"| B["ProductItem\nTarjeta de producto"]
    B -->|"onClick → onAgregar(producto)"| C["ShoppingCart\nuseState&lt;ItemCarrito[]&gt;"]
    C -->|"spread operator\nagregar / incrementar"| C
    C -->|"carrito[]"| D["CartSummary\nResumen del carrito"]
    D -->|"onClick → onEliminar(id)"| C
    C -->|"calcular total"| E["Total\n.reduce()"]

    style A fill:#001f3f,stroke:#fdb913,color:#fdb913
    style B fill:#0d1117,stroke:#79c0ff,color:#79c0ff
    style C fill:#003f7f,stroke:#fdb913,color:#fff
    style D fill:#0d1117,stroke:#7ee787,color:#7ee787
    style E fill:#001f3f,stroke:#00a651,color:#00a651
```

### Paso 1 — Crear ShoppingCart.tsx

Crea `src/components/ShoppingCart.tsx`:

```tsx
// src/components/ShoppingCart.tsx
"use client";
import { useState } from "react";

// ── Interfaces ────────────────────────────────────────────────
interface Producto {
  id: number;
  nombre: string;
  precio: number;
  emoji: string;
}

interface ItemCarrito extends Producto {
  cantidad: number; // extiende Producto agregando cantidad
}

// Props de los sub-componentes
interface ProductItemProps {
  producto: Producto;
  onAgregar: (producto: Producto) => void; // función como prop
}

interface CartSummaryProps {
  carrito: ItemCarrito[];
  onEliminar: (id: number) => void;
  onLimpiar: () => void;
}

// ── Catálogo de productos ──────────────────────────────────────
const catalogo: Producto[] = [
  { id: 1, nombre: "Laptop Pro",       precio: 1299, emoji: "💻" },
  { id: 2, nombre: "Mouse Gamer",      precio: 55,   emoji: "🖱️"  },
  { id: 3, nombre: "Teclado Mecánico", precio: 95,   emoji: "⌨️"  },
  { id: 4, nombre: "Monitor 4K",       precio: 480,  emoji: "🖥️"  },
  { id: 5, nombre: "Auriculares BT",   precio: 79,   emoji: "🎧" },
  { id: 6, nombre: "Webcam HD",        precio: 65,   emoji: "📷" },
];

// ── Sub-componente: tarjeta de producto ───────────────────────
const ProductItem = ({ producto, onAgregar }: ProductItemProps): JSX.Element => (
  <div style={{
    background: '#fff', border: '1px solid #e2e8f0', borderRadius: '10px',
    padding: '16px', textAlign: 'center', boxShadow: '0 2px 6px rgba(0,63,127,.06)'
  }}>
    <div style={{ fontSize: '2.5rem', marginBottom: '8px' }}>{producto.emoji}</div>
    <h4 style={{ margin: '0 0 6px', color: '#001f3f', fontSize: '.9rem' }}>{producto.nombre}</h4>
    <p style={{ color: '#003f7f', fontWeight: 800, margin: '0 0 12px' }}>
      ${producto.precio.toLocaleString()}
    </p>
    {/* Al hacer clic, llama a la función del padre pasando este producto */}
    <button
      onClick={() => onAgregar(producto)}
      style={{
        width: '100%', padding: '7px', background: '#003f7f', color: '#fff',
        border: 'none', borderRadius: '6px', cursor: 'pointer', fontWeight: 600, fontSize: '.85rem'
      }}
    >
      + Agregar
    </button>
  </div>
);

// ── Sub-componente: resumen del carrito ───────────────────────
const CartSummary = ({ carrito, onEliminar, onLimpiar }: CartSummaryProps): JSX.Element => {
  // .reduce() para calcular el total
  const total: number = carrito.reduce(
    (acc: number, item: ItemCarrito) => acc + item.precio * item.cantidad, 0
  );
  const totalItems: number = carrito.reduce((acc, item) => acc + item.cantidad, 0);

  if (carrito.length === 0) {
    return (
      <div style={{ textAlign: 'center', padding: '32px', color: '#5a6a7e' }}>
        <p style={{ fontSize: '2rem' }}>🛒</p>
        <p>El carrito está vacío</p>
      </div>
    );
  }

  return (
    <div>
      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '16px' }}>
        <h3 style={{ margin: 0, color: '#001f3f' }}>Tu carrito ({totalItems} items)</h3>
        <button onClick={onLimpiar}
          style={{ padding: '4px 14px', background: '#fdf0ee', color: '#c0392b', border: '1px solid #c0392b', borderRadius: '6px', cursor: 'pointer', fontSize: '.8rem', fontWeight: 600 }}>
          Vaciar
        </button>
      </div>

      {carrito.map((item: ItemCarrito) => (
        <div key={item.id} style={{
          display: 'flex', alignItems: 'center', gap: '12px',
          padding: '10px 0', borderBottom: '1px solid #e2e8f0'
        }}>
          <span style={{ fontSize: '1.5rem' }}>{item.emoji}</span>
          <div style={{ flex: 1 }}>
            <p style={{ margin: 0, fontWeight: 600, fontSize: '.88rem', color: '#1a2332' }}>{item.nombre}</p>
            <p style={{ margin: 0, fontSize: '.78rem', color: '#5a6a7e' }}>
              ${item.precio} × {item.cantidad} = <strong>${(item.precio * item.cantidad).toLocaleString()}</strong>
            </p>
          </div>
          <button onClick={() => onEliminar(item.id)}
            style={{ background: 'none', border: 'none', cursor: 'pointer', color: '#c0392b', fontSize: '1.1rem' }}>
            ✕
          </button>
        </div>
      ))}

      <div style={{ marginTop: '16px', padding: '14px', background: '#e6f1fb', borderRadius: '8px' }}>
        <div style={{ display: 'flex', justifyContent: 'space-between' }}>
          <span style={{ fontWeight: 700, color: '#001f3f' }}>Total:</span>
          <span style={{ fontWeight: 800, fontSize: '1.15rem', color: '#003f7f' }}>
            ${total.toLocaleString()}
          </span>
        </div>
        <button style={{
          width: '100%', marginTop: '12px', padding: '10px',
          background: '#00a651', color: '#fff', border: 'none',
          borderRadius: '8px', fontWeight: 700, cursor: 'pointer', fontSize: '.95rem'
        }}>
          Proceder al pago →
        </button>
      </div>
    </div>
  );
};

// ── Componente padre — gestiona el estado del carrito ─────────
export default function ShoppingCart(): JSX.Element {
  const [carrito, setCarrito] = useState<ItemCarrito[]>([]);

  // Agregar producto: si ya existe, incrementa cantidad; si no, lo agrega
  const agregarAlCarrito = (producto: Producto): void => {
    setCarrito((prev: ItemCarrito[]) => {
      const existe = prev.find(item => item.id === producto.id);
      if (existe) {
        // spread operator — crea nuevo arreglo actualizando solo la cantidad
        return prev.map(item =>
          item.id === producto.id
            ? { ...item, cantidad: item.cantidad + 1 }
            : item
        );
      }
      // Si no existe, lo agrega con cantidad 1
      return [...prev, { ...producto, cantidad: 1 }];
    });
  };

  // Eliminar producto del carrito
  const eliminarDelCarrito = (id: number): void => {
    setCarrito((prev: ItemCarrito[]) => prev.filter(item => item.id !== id));
  };

  // Vaciar todo el carrito
  const limpiarCarrito = (): void => setCarrito([]);

  return (
    <div style={{ display: 'grid', gridTemplateColumns: '1fr 360px', gap: '28px', alignItems: 'start' }}>
      {/* Catálogo */}
      <div>
        <h2 style={{ color: '#001f3f', marginBottom: '16px' }}>Catálogo</h2>
        <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fill, minmax(160px, 1fr))', gap: '14px' }}>
          {catalogo.map((producto: Producto) => (
            <ProductItem
              key={producto.id}
              producto={producto}
              onAgregar={agregarAlCarrito} // pasamos la función al hijo
            />
          ))}
        </div>
      </div>

      {/* Carrito */}
      <div style={{ background: '#fff', border: '1px solid #e2e8f0', borderRadius: '12px', padding: '20px', boxShadow: '0 2px 10px rgba(0,63,127,.08)' }}>
        <CartSummary
          carrito={carrito}
          onEliminar={eliminarDelCarrito}
          onLimpiar={limpiarCarrito}
        />
      </div>
    </div>
  );
}
```

### Paso 2 — Actualizar page.tsx

```tsx
// src/app/page.tsx
import styles from "./page.module.css";
import ShoppingCart from "../components/ShoppingCart";

export default function Home() {
  return (
    <main className={styles.main}>
      <div className={styles.container}>
        <h1 className={styles.title}>Mi Tienda Tech</h1>
        <p className={styles.subtitle}>Carrito de compras con composición de componentes</p>
        <ShoppingCart />
      </div>
    </main>
  );
}
```

### Notas clave

- **Funciones como props**: `onAgregar: (producto: Producto) => void` es el patrón para comunicación hijo→padre. El hijo no sabe qué hace la función, solo la llama.
- **`interface` que extiende**: `interface ItemCarrito extends Producto` hereda todas las propiedades de `Producto` y agrega `cantidad`. Evita repetir código.
- **Spread operator en arreglos**: `[...prev, nuevoItem]` crea un nuevo arreglo con todos los elementos anteriores más el nuevo. Nunca hagas `prev.push()` — eso muta el estado.
- **Spread operator en objetos**: `{ ...item, cantidad: item.cantidad + 1 }` crea un nuevo objeto con todas las propiedades de `item` pero con `cantidad` actualizada.
- **`.reduce()`**: Acumula un valor iterando sobre un arreglo. Ideal para calcular totales: `arreglo.reduce((acumulador, elemento) => acumulador + elemento.valor, 0)`.
- **Estado funcional**: `setCarrito(prev => ...)` — pasar una función a `setState` garantiza que siempre trabajas con el valor más reciente, evitando bugs de estado obsoleto.

> 🧪 **Simulador — Carrito de Compras:** La guía HTML incluye el carrito completamente funcional. Agrega productos, observa cómo el estado del padre se actualiza cuando los hijos llaman `onAgregar` y `onEliminar`, y verifica el cálculo del total con `.reduce()`.

---

## V. Ejercicios Complementarios

### Complementario 1 — Galería de Películas con Modal

Desarrollar una aplicación que cargue información de películas desde un arreglo de objetos TypeScript. La aplicación debe:

- Mostrar las películas en un diseño tipo **grid** con imagen, título y año.
- Incluir un **modal reutilizable** tipado con `interface ModalProps` que muestre la sinopsis, director y calificación al hacer clic en una película.
- El modal debe poder cerrarse con un botón o haciendo clic fuera.

### Complementario 2 — Dashboard de Estadísticas

Construir un dashboard que muestre métricas de ventas mensuales cargadas desde un JSON local:

- Un **selector de período** (`useState<string>`) para filtrar por mes o trimestre.
- **Tarjetas de resumen** con total de ventas, promedio y mejor mes, calculados con `.reduce()` y `.filter()`.
- Una **tabla ordenable** que permita ordenar por ventas ascendente/descendente.

---

## VI. Tareas

### Tarea 1 — Aplicación de Recetas de Cocina

Crea una aplicación que gestione recetas desde un JSON con al menos 6 recetas.

- Cada receta debe mostrarse en una tarjeta con nombre, imagen, tiempo de preparación y categoría.
- Implementa un **filtro por categoría** (`useState<string>`) y un **buscador por nombre** (`useState<string>`).
- Al hacer clic en una receta, muestra los ingredientes y pasos en un **panel lateral** o modal.
- Tipado completo con `interface Receta`, `interface IngredienteProps` y `interface RecetaCardProps`.

### Tarea 2 — Gestor de Tareas con Prioridades

Desarrolla una aplicación de gestión de tareas con TypeScript:

- `type Prioridad = "alta" | "media" | "baja"` — tipo de unión para prioridades.
- `type Estado = "pendiente" | "en-progreso" | "completada"` — tipo para el estado.
- Agregar tareas con nombre, descripción, prioridad y fecha límite.
- Filtrar por estado y prioridad simultáneamente.
- Cambiar el estado de una tarea con un selector tipado.
- Mostrar el conteo de tareas por estado usando `.filter().length`.

---

## Resumen de patrones TypeScript usados

| Patrón | Ejercicio | Ejemplo |
|---|---|---|
| `interface` de props | Ej 1, 2, 3, 4 | `interface ProfileProps { nombre: string }` |
| Props opcionales `?` | Ej 1 | `avatar?: string` |
| Arreglo tipado | Ej 1, 2 | `tecnologias: string[]` |
| `useState<T>` genérico | Ej 2, 3, 4 | `useState<string>("todas")` |
| `type` de unión | Ej 3 | `type Campo = "nombre" \| "email"` |
| `Record<K, V>` | Ej 3 | `Record<Campo, string>` |
| `interface extends` | Ej 4 | `interface ItemCarrito extends Producto` |
| Función como prop | Ej 4 | `onAgregar: (p: Producto) => void` |
| Estado funcional | Ej 4 | `setCarrito(prev => [...prev, item])` |
| `React.CSSProperties` | Ej 3 | Tipado de estilos inline |
| Spread en arreglos | Ej 4 | `[...prev, nuevoItem]` |
| Spread en objetos | Ej 4 | `{ ...item, cantidad: item.cantidad + 1 }` |
| `.reduce()` tipado | Ej 4 | `carrito.reduce((acc: number, item) => acc + item.precio, 0)` |

---

*DPS104 · Universidad Don Bosco · Ciclo II-2026*
