
### Instalar Forms.md vía NPM
Además se copia los módulos de node_modules para exportarlos

```bash
npm i formsmd
mkdir -p public/formsmd
cp -r node_modules/formsmd/dist public/formsmd
```

### Modificar HTML

```html
<link rel="stylesheet" href="./public/formsmd/dist/css/formsmd.min.css">
<script src="./public/formsmd/dist/js/composer.bundle.min.js"></script>
<script src="./public/formsmd/dist/js/formsmd.bundle.min.js"></script>
```