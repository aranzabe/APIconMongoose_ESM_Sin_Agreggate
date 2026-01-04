
---

# 🔄 ¿Proceso de pasar de SQL a MongoDB?

El proceso se conoce principalmente como:

## ✅ **Modelado orientado a documentos**

y, más específicamente, como:

### 📌 **Desnormalización de datos**

(en contraposición a la **normalización** del modelo relacional)

Otros términos que verás en documentación y diseño:

* **Schema redesign**
* **Data modeling for NoSQL**
* **Relational-to-Document mapping**
* **Embedding vs Referencing**

👉 **La idea clave**:
En MongoDB **no intentamos copiar las tablas tal cual**, sino **replantear el modelo según cómo se consultan los datos**.

---

# 🧠 Diferencia mental clave:

| MySQL (relacional)        | MongoDB (documental)    |
| ------------------------- | ----------------------- |
| Tablas                    | Colecciones             |
| Filas                     | Documentos              |
| JOINs                     | Embedding o $lookup     |
| Normalización             | Desnormalización        |
| Optimizado para escritura | Optimizado para lectura |

---

# 📊 Modelo relacional original (MySQL)

Supongamos estas tablas:

## usuarios

```text
id | nombre | email | edad
```

## roles

```text
id | nombre
```

## usuarios_roles

```text
usuario_id | rol_id
```

## comentarios

```text
id | usuario_id | texto | fecha
```

---

# 🔁 Paso 1 – Pensar cómo se usa la aplicación

Pregunta clave (esto es diseño NoSQL):

> ❓ *Cuando pido un usuario, ¿quiero también sus roles y comentarios?*

En **90% de apps web**:
✔️ **Sí**

➡️ Entonces **EMBEBEMOS** (desnormalizamos).

---

# 📦 Modelo documental (MongoDB)

## 🧩 Opción recomendada (documental pura)

### Colección: `usuarios`

```js
{
  _id: ObjectId("..."),
  id: 1,
  nombre: "DAW2",
  email: "daw2@email.com",
  edad: 25,

  roles: [
    { id: 1, nombre: "Admin" },
    { id: 2, nombre: "User" }
  ],

  comentarios: [
    {
      id: 101,
      texto: "Me encanta la app",
      fecha: ISODate("2025-01-10")
    },
    {
      id: 102,
      texto: "Falta documentación",
      fecha: ISODate("2025-01-12")
    }
  ]
}
```

### 🟢 Ventajas

* Una sola consulta
* Sin JOINs
* Muy rápido en lectura
* Ideal para Node + API REST

---

# 🔄 Relación directa SQL → MongoDB

| MySQL          | MongoDB               |
| -------------- | --------------------- |
| usuarios       | usuarios              |
| roles          | roles embebidos       |
| usuarios_roles | array `roles[]`       |
| comentarios    | array `comentarios[]` |

---

# 🧪 Inserción de ejemplo en MongoDB

```js
db.usuarios.insertOne({
  id: 1,
  nombre: "DAW2",
  email: "daw2@email.com",
  edad: 25,
  roles: [
    { id: 1, nombre: "Admin" },
    { id: 2, nombre: "User" }
  ],
  comentarios: [
    {
      id: 101,
      texto: "Me encanta la app",
      fecha: new Date()
    }
  ]
})
```

---

# 🧩 Modelo alternativo (HÍBRIDO: embedding + referencia)

Útil si hay **muchísimos comentarios**.

### usuarios

```js
{
  id: 1,
  nombre: "DAW2",
  roles: ["Admin", "User"]
}
```

### comentarios

```js
{
  id: 101,
  usuarioId: 1,
  texto: "Me encanta la app",
  fecha: new Date()
}
```

➡️ Aquí usarías `$lookup` **solo cuando haga falta**.

---

# 🔗 Aggregate equivalente al JOIN de MySQL

```js
db.usuarios.aggregate([
  {
    $lookup: {
      from: "comentarios",
      localField: "id",
      foreignField: "usuarioId",
      as: "comentarios"
    }
  }
])
```

---

# 🧠 Regla de oro:

> **En MongoDB no preguntamos “qué tablas tengo”, sino “qué necesito leer junto”**

---

# 🎓 Resumen didáctico rápido

- El proceso se llama **desnormalización / modelado documental**
- No se copia el modelo SQL, se **rediseña**
- Los JOINs se sustituyen por:

* 📦 **Embedding** (preferido)
* 🔗 **Referencing + aggregate** (casos especiales)
  - MongoDB optimiza **lectura**, no teoría relacional

---

