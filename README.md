# Formulario de Registro - Vue 3

Formulario de registro simple con validación y resumen de datos utilizando Vue 3 Composition API con Vite.

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/DevsataAlbo/registro_usaurios_vue.git
cd registro_usaurios_vue
```

Instala las dependencias:

```bash
npm install
```

## Ejecutar en desarrollo

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

## Compilar para producción

```bash
npm run build
```

## Características

- Formulario de registro con tres campos (Nombre, Correo Electrónico, Edad)
- Binding de datos bidireccional con v-model
- Validación de campos completos
- Resumen de datos mostrado condicionalmente (v-if)
- Botón para limpiar formulario
- Validación en tiempo real
- Diseño responsive con Bootstrap

## Funcionalidades

### Campos del Formulario
- **Nombre**: Campo de texto requerido
- **Correo Electrónico**: Campo email con validación
- **Edad**: Campo numérico (1-120 años)

### Validaciones
- Todos los campos son requeridos
- El botón de envío se deshabilita si faltan campos
- Validación visual de campos completos

### Resumen de Datos
- Se muestra solo cuando todos los campos están completos
- Aparece después de enviar el formulario
- Puede cerrarse con el botón "Cerrar Resumen"

### Limpiar Formulario
- Reinicia todos los campos a su estado inicial
- Oculta el resumen de datos

## Tecnologías

- Vue 3.4+ con Composition API
- Vite 5.0+ (build tool)
- Bootstrap 5.3.0
- JavaScript ES6+

## Estructura del Proyecto

```
Tarea 02/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── style.css
│   └── components/
└── public/
```

## Conceptos Vue Implementados

- **script setup**: Sintaxis moderna de Composition API
- **v-model**: Binding bidireccional en campos del formulario
- **v-if**: Renderizado condicional del resumen
- **computed**: Validación de formulario completo
- **ref**: Datos reactivos
- **@submit.prevent**: Manejo de eventos de formulario
- **@click**: Eventos de botones
- **:disabled**: Binding de atributos dinámicos
- **Scoped styles**: Estilos específicos del componente
