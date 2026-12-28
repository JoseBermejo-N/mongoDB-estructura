# TascaS2.03 — MongoDB

NoSQL modeling practice using collections, embedded arrays, and document references for an optics store.

## Environment

- MongoDB Community Server
- MongoDB Compass
- MongoDB Database Tools (`mongoimport`)
- Visual Studio Code

## Structure

### Nivel 1

- `ejercicio1/` (customer perspective):
  - `cul_de_ampolla_ej1.clientes.json`: buyer profile, address, referral ID, and embedded `compras` items.
  - `cul_de_ampolla_ej1.proveedores.json`: vendor tax ID, address, phone, and fax.
  - `cul_de_ampolla_ej1.gafas.json`: base eyewear items with `proveedor_id`.
  - `cul_de_ampolla_ej1.empleados.json`: seller names.
- `ejercicio2/` (glasses perspective):
  - `cul_de_ampolla_ej2.clientes.json`: buyer profile, address, and referral ID.
  - `cul_de_ampolla_ej2.proveedores.json`: vendor tax ID, address, phone, and fax.
  - `cul_de_ampolla_ej2.gafas.json`: eyewear items with `nombre_proveedor` and embedded `comprado_por` sales.
  - `cul_de_ampolla_ej2.empleados.json`: seller names.

### Nivel 2 & Nivel 3

Reserved for upcoming exercises.

## Usage

1. Clone your repo locally and open its folder.
2. Start MongoDB locally and create `optica_ej1` or `optica_ej2` with `clientes`, `proveedores`, `gafas`, and `empleados`.
3. Load each JSON array through Compass (**Add Data**) or via terminal:

```bash
mongoimport --db optica_ej1 --collection clientes --file ejercicio1/cul_de_ampolla_ej1.clientes.json --jsonArray
mongoimport --db optica_ej1 --collection proveedores --file ejercicio1/cul_de_ampolla_ej1.proveedores.json --jsonArray
mongoimport --db optica_ej1 --collection gafas --file ejercicio1/cul_de_ampolla_ej1.gafas.json --jsonArray
mongoimport --db optica_ej1 --collection empleados --file ejercicio1/cul_de_ampolla_ej1.empleados.json --jsonArray
```

For the second view, use `optica_ej2`, folder `ejercicio2/`, and `_ej2` in each filename:

```bash
mongoimport --db optica_ej2 --collection clientes --file ejercicio2/cul_de_ampolla_ej2.clientes.json --jsonArray
mongoimport --db optica_ej2 --collection proveedores --file ejercicio2/cul_de_ampolla_ej2.proveedores.json --jsonArray
mongoimport --db optica_ej2 --collection gafas --file ejercicio2/cul_de_ampolla_ej2.gafas.json --jsonArray
mongoimport --db optica_ej2 --collection empleados --file ejercicio2/cul_de_ampolla_ej2.empleados.json --jsonArray
```

   ```

Jose - [@JoseBermejo-N](https://github.com/JoseBermejo-N)
