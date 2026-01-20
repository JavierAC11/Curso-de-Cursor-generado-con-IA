# Programar con Cursor AI: De Instalación a Proyecto Laravel + Vue.js

## Documento Técnico Profesional

---

# PORTADA

## PROGRAMAR CON CURSOR AI
### De Instalación a Proyecto Laravel + Vue.js

**Curso Técnico para Desarrolladores Web Intermedios**

Enfocado en Ubuntu/Docker | Español Neutro | 100% Práctico

---

**Versión:** 1.0  
**Fecha:** Enero 2026  
**Nivel:** Intermedio (Laravel + Vue.js)  
**Duración Estimada:** 40-50 horas  
**Stack Tecnológico:** Cursor AI, Laravel 11, Vue 3, Docker, Ubuntu/Windows

---

# TABLA DE CONTENIDOS

1. [INSTALACIÓN (Páginas 1-8)](#instalación)
2. [FUNDAMENTOS CURSOR AI (Páginas 9-18)](#fundamentos)
3. [PROYECTO PRÁCTICO: CRUD PRODUCTOS (Páginas 19-55)](#proyecto)
4. [TABLA DE REFERENCIAS RÁPIDAS](#referencias)

---

# PARTE 1: INSTALACIÓN

## 1.1 Requisitos Mínimos del Sistema

### Hardware Recomendado
- **CPU:** Intel i5/i7 o AMD Ryzen 5/7 (4+ cores)
- **RAM:** Mínimo 8GB, recomendado 16GB
- **Almacenamiento:** 20GB SSD disponible
- **GPU:** No requerida (mejora compilación opcional)

### Software Base
- **SO:** Ubuntu 22.04 LTS / Windows 11 / macOS 13+
- **Git:** v2.40+
- **Docker Desktop:** v4.20+
- **Node.js:** v18.17+ o v20 LTS
- **PHP:** v8.2+ (incluido en Docker)
- **Composer:** v2.5+

### Verificación de Requisitos en Ubuntu

```bash
# Verificar versión Ubuntu
lsb_release -a

# Verificar Git
git --version

# Verificar Node.js
node --version
npm --version

# Verificar Docker
docker --version
docker-compose --version
```

**Resultado esperado:**
```
git version 2.43.0
v20.10.0
Docker version 24.0.0
Docker Compose version 2.20.0
```

---

## 1.2 Instalación Cursor AI Paso a Paso

### Opción 1: Ubuntu/Linux (Recomendado)

#### Paso 1: Descargar Cursor
1. Accede a [cursor.sh](https://cursor.sh)
2. Descarga la versión `.deb` para Linux
3. O usa comando directo:

```bash
# Descargar última versión
wget https://download.cursor.sh/linux/appImage -O cursor.AppImage

# Hacer ejecutable
chmod +x cursor.AppImage

# Instalar en /opt (opcional, requiere sudo)
sudo mv cursor.AppImage /opt/cursor
```

#### Paso 2: Instalación desde .deb

```bash
# Si descargaste .deb
sudo apt install ./cursor_*.deb

# Verificar instalación
cursor --version
```

#### Paso 3: Integración con Entorno

```bash
# Crear alias en bashrc
echo "alias cursor='$(which cursor)'" >> ~/.bashrc

# O en zshrc (si usas zsh)
echo "alias cursor='$(which cursor)'" >> ~/.zshrc

# Recargar shell
source ~/.bashrc
```

### Opción 2: Windows 11

1. **Descargar instalador** desde [cursor.sh](https://cursor.sh)
2. **Ejecutar `cursor-setup.exe`**
3. **Seleccionar directorio** (recomendado `C:\Program Files\Cursor`)
4. **Completar instalación** y reiniciar

### Opción 3: macOS

```bash
# Usar Homebrew
brew install --cask cursor

# O descargar .dmg desde cursor.sh
```

### Paso 4: Primer Lanzamiento

```bash
# Lanzar Cursor
cursor

# O desde VS Code (si tienes instalado)
code --install-extension Cursor.cursor
```

**Verificar instalación:**
- Debería abrirse interfaz similar a VS Code
- Solicitar login/crear cuenta
- Proporcionar API key (opcional, pero recomendado)

---

## 1.3 Configuración Inicial de Herramientas

### 1.3.1 Node.js y npm (Ubuntu)

```bash
# Usando NodeSource repository (recomendado)
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verificar
node --version  # v20.x.x
npm --version   # 10.x.x

# Actualizar npm a última versión
npm install -g npm@latest

# Instalar Yarn (opcional pero recomendado)
npm install -g yarn
yarn --version
```

### 1.3.2 PHP y Composer (Instalación Local)

```bash
# Instalar PHP 8.2 + extensiones necesarias
sudo apt-get update
sudo apt-get install -y \
  php8.2 \
  php8.2-cli \
  php8.2-fpm \
  php8.2-mysql \
  php8.2-sqlite3 \
  php8.2-gd \
  php8.2-curl \
  php8.2-mbstring \
  php8.2-xml \
  php8.2-bcmath \
  php8.2-zip \
  php8.2-intl

# Verificar
php --version

# Descargar Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

### 1.3.3 Docker y Docker Compose (Ubuntu)

```bash
# Remover versiones antiguas
sudo apt-get remove docker docker-engine docker.io containerd runc

# Instalar dependencias
sudo apt-get update
sudo apt-get install -y \
  ca-certificates \
  curl \
  gnupg \
  lsb-release

# Agregar GPG key oficial Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Agregar repositorio Docker
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Agregar usuario al grupo docker (sin sudo)
sudo usermod -aG docker $USER
newgrp docker

# Verificar
docker --version
docker compose version

# Probar
docker run hello-world
```

---

## 1.4 Configuración de Cursor AI para Laravel/Vue.js

### 1.4.1 Configuración Básica en Cursor

**Abrir Cursor y acceder a Settings (Ctrl+,):**

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "[php]": {
    "editor.defaultFormatter": "bmewburn.vscode-intelephp-client",
    "editor.formatOnSave": true
  },
  "[vue]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.wordWrap": "on",
  "editor.fontSize": 14,
  "editor.fontFamily": "'Fira Code', 'Cascadia Code', monospace",
  "editor.fontLigatures": true,
  "editor.rulers": [80, 120],
  "extensions.ignoreRecommendations": false,
  "files.exclude": {
    "**/node_modules": true,
    "**/.git": true,
    "**/.env.local": true
  }
}
```

### 1.4.2 Extensiones Esenciales para Cursor

**Instalar desde Marketplace (Ctrl+Shift+X):**

| Extensión | Identificador | Función |
|-----------|--------------|---------|
| **PHP Intelephense** | `bmewburn.vscode-intelephp-client` | Autocompletado Laravel/PHP |
| **Vetur** | `octref.vetur` | Soporte Vue 2/3 (legacy) |
| **Volar** | `Vue.volar` | Vue 3 oficial |
| **Prettier** | `esbenp.prettier-vscode` | Formato código JavaScript/Vue |
| **Laravel Blade Snippets** | `onecentlin.laravel-blade` | Snippets Blade templating |
| **Tailwind CSS IntelliSense** | `bradlc.vscode-tailwindcss` | Autocompletado Tailwind |
| **DotENV** | `mikestead.dotenv` | Syntax highlighting .env |
| **Thunder Client** | `rangav.vscode-thunder-client` | Cliente HTTP integrado |
| **GitLens** | `eamodio.gitlens` | Integración Git avanzada |
| **Docker** | `ms-azuretools.vscode-docker` | Gestión Docker GUI |

**Script instalación automática:**

```bash
# Crear archivo de configuración
cat > ~/.cursor/extensions.txt << 'EOF'
bmewburn.vscode-intelephp-client
octref.vetur
Vue.volar
esbenp.prettier-vscode
onecentlin.laravel-blade
bradlc.vscode-tailwindcss
mikestead.dotenv
rangav.vscode-thunder-client
eamodio.gitlens
ms-azuretools.vscode-docker
EOF

# Instalar todas (si tienes script)
while IFS= read -r ext; do
  cursor --install-extension "$ext"
done < ~/.cursor/extensions.txt
```

### 1.4.3 Keybindings Esenciales

**Abrir Cursor > Settings > Keyboard Shortcuts (Ctrl+K Ctrl+S)**

Configuración recomendada en `keybindings.json`:

```json
[
  {
    "key": "ctrl+k ctrl+i",
    "command": "editor.action.quickFix",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+shift+l",
    "command": "editor.action.insertCursorAtEndOfEachLineSelected"
  },
  {
    "key": "alt+up",
    "command": "editor.action.moveLinesUpAction"
  },
  {
    "key": "alt+down",
    "command": "editor.action.moveLinesDownAction"
  },
  {
    "key": "ctrl+alt+l",
    "command": "editor.action.formatDocument"
  },
  {
    "key": "ctrl+shift+r",
    "command": "editor.action.refactor"
  }
]
```

---

## 1.5 Configuración Docker para Desarrollo

### 1.5.1 Docker Compose Básico (Laravel + Vue)

Crear `docker-compose.yml` en raíz del proyecto:

```yaml
version: '3.9'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel_app
    restart: unless-stopped
    working_dir: /app
    environment:
      - APP_ENV=local
      - APP_KEY=base64:${APP_KEY}
      - APP_DEBUG=true
      - DB_CONNECTION=mysql
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_DATABASE=laravel_db
      - DB_USERNAME=laravel_user
      - DB_PASSWORD=laravel_password
    volumes:
      - ./:/app
      - ./docker/nginx/conf.d/:/etc/nginx/conf.d/
    ports:
      - "8000:8000"
    depends_on:
      - mysql
    networks:
      - laravel_network
    command: >
      sh -c "composer install &&
             php artisan migrate:fresh --seed &&
             php artisan serve --host=0.0.0.0"

  mysql:
    image: mysql:8.0
    container_name: laravel_mysql
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: laravel_db
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_PASSWORD: laravel_password
      MYSQL_USER: laravel_user
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - laravel_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      timeout: 20s
      retries: 10

  node:
    build:
      context: .
      dockerfile: Dockerfile.node
    container_name: laravel_node
    working_dir: /app
    volumes:
      - ./:/app
    ports:
      - "5173:5173"
    command: npm run dev
    networks:
      - laravel_network

volumes:
  mysql_data:
    driver: local

networks:
  laravel_network:
    driver: bridge
```

### 1.5.2 Dockerfile para Laravel

Crear `Dockerfile`:

```dockerfile
FROM php:8.2-fpm

# Instalar dependencias del sistema
RUN apt-get update && apt-get install -y \
    curl \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    locales \
    zip \
    jpegoptim optipng pngquant gifsicle \
    unzip \
    git \
    supervisor \
    mysql-client

# Clear cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Instalar extensiones PHP
RUN docker-php-ext-configure gd --with-freetype --with-jpeg
RUN docker-php-ext-install -j$(nproc) gd \
    pdo \
    pdo_mysql \
    mbstring \
    zip \
    bcmath \
    intl \
    opcache

# Instalar Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /app

# Copy proyecto
COPY . .

# Instalar dependencias PHP
RUN composer install --no-interaction --prefer-dist

# Permisos
RUN chown -R www-data:www-data /app/storage /app/bootstrap/cache

EXPOSE 9000

CMD ["php-fpm"]
```

### 1.5.3 Dockerfile para Node/Vite

Crear `Dockerfile.node`:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]
```

### 1.5.4 Iniciar Contenedores

```bash
# Construir imágenes
docker compose build

# Iniciar servicios
docker compose up -d

# Ver logs
docker compose logs -f

# Ejecutar Artisan en contenedor
docker compose exec app php artisan migrate
docker compose exec app php artisan db:seed

# Detener servicios
docker compose down

# Eliminar volúmenes (CUIDADO)
docker compose down -v
```

---

# PARTE 2: FUNDAMENTOS CURSOR AI

## 2.1 Características Principales de Cursor

### 2.1.1 Composer (Completado Inteligente)

**Qué es:** Autocompletado basado en IA que entiende contexto.

**Activación:** `Ctrl+Espacio` (igual que VS Code)

**Casos de uso:**

#### Ejemplo 1: Completar método Laravel

```php
// Escribir:
$user = User::find(1);
$user-> // Presionar Ctrl+Espacio

// Cursor sugiere:
$user->email
$user->name
$user->created_at
$user->update([...])
$user->delete()
```

#### Ejemplo 2: Completar sintaxis Vue

```vue
<template>
  <div>
    <input v-model="product." <!-- Ctrl+Espacio -->
  </div>
</template>

// Sugiere:
// product.name
// product.price
// product.description
```

### 2.1.2 Chat Cursor (Cursor Chat)

**Qué es:** Ventana de chat integrada que entiende tu código.

**Acceso:** `Ctrl+L` o panel lateral

**Flujo típico:**

1. Abrir archivo o seleccionar código
2. Presionar `Ctrl+L`
3. Escribir pregunta en lenguaje natural
4. Cursor analiza código y responde

**Ejemplo conversación:**

```
TÚ: "¿Cómo hago validación de email en este Request?"

CURSOR: 
"En Laravel, usa en app/Http/Requests/StoreProductRequest.php:

public function rules()
{
    return [
        'email' => 'required|email|unique:users',
    ];
}

También puedes agregar mensajes personalizados..."
```

**Ventajas:**
- Entiende contexto del proyecto
- Sugiere código específico para tu stack
- Explica decisiones arquitectónicas

### 2.1.3 Apply (Aplicar Cambios)

**Qué es:** Generador de código que aplica cambios directamente.

**Acceso:** `Ctrl+K` en archivo actual o `Ctrl+I` en línea específica

**Flujo:**

```
1. Presionar Ctrl+K
2. Escribir instrucción en natural
3. Cursor genera código
4. Aceptar o editar cambios
5. Auto-aplica al archivo
```

**Ejemplo: Generar validación**

```
// Presionar Ctrl+K, escribir:
"Agregar validación de precio > 0 en StoreProductRequest"

// Cursor genera:
public function rules()
{
    return [
        'price' => 'required|numeric|min:0.01',
    ];
}

// Aceptas con Tab y se aplica automáticamente
```

### 2.1.4 Inline (Edición en línea)

**Qué es:** Chat contextual sin salir del editor.

**Acceso:** `Ctrl+I` (inline edit)

**Uso:**

```php
// Posicionarse en línea y presionar Ctrl+I
$query = $this->// Ctrl+I
// Escribir: "aplica filtro de búsqueda por nombre"
// Cursor escribe inline:
$query = $this->where('name', 'like', "%{$search}%")
```

---

## 2.2 Atajos Clave para Productividad

### Atajos Cursor + VS Code

| Atajo | Función | Contexto |
|-------|---------|---------|
| `Ctrl+K` | Apply (generar cambios) | Archivo abierto |
| `Ctrl+I` | Inline edit (editar línea) | En editor |
| `Ctrl+L` | Chat window | Cualquier lugar |
| `Ctrl+Shift+L` | Chat con contexto seleccionado | Código marcado |
| `Ctrl+Espacio` | Composer (autocompletado) | Dentro del editor |
| `Alt+\` | Toggle Cursor sidebar | Cualquier lugar |
| `Cmd/Ctrl+P` | Quick open files | Navegación |
| `Cmd/Ctrl+Shift+P` | Command palette | Comandos |
| `Ctrl+/` | Comentar línea | Código |
| `Alt+Up/Down` | Mover línea | Edición |

### Flujo de Trabajo Recomendado

```
1. ENTENDER ESTRUCTURA
   Ctrl+P → buscar archivo
   Ctrl+L → preguntar arquitectura

2. ESCRIBIR CÓDIGO RÁPIDO
   Ctrl+K → generar función completa
   Ctrl+I → ajustes línea por línea

3. VALIDAR Y REFINAR
   Ctrl+L → "¿Este código es correcto?"
   Ctrl+Espacio → autocompletado si necesario

4. RESOLVER ERRORES
   Ctrl+L → "¿Por qué este error?"
   Cursor propone fix → Aplicar
```

---

## 2.3 Configuración Personalizada para Laravel/Vue

### 2.3.1 Archivo .cursor/rules para Laravel

Crear `.cursor/rules.md` (personaliza comportamiento):

```markdown
# Reglas Cursor para Proyecto Laravel + Vue

## Convenciones Laravel
- Usar Eloquent models sin query builder crudo
- Validar siempre con Form Requests
- Usar Resource Controllers (CRUD estándar)
- Nombres en snake_case para migraciones
- Relations con nombres singular (user, not users)

## Convenciones Vue 3
- Usar Composition API (setup) NO Options API
- Props deben tener type validation
- Emits deben ser nombrados explícitamente
- Store con Pinia (composables)
- Componentes PascalCase en imports

## Convenciones Base de Datos
- Timestamps automáticos (created_at, updated_at)
- IDs primary key por defecto
- Foreign keys con _id suffix
- Soft deletes para datos sensibles
- Índices en campos que se filtran

## Formatting
- PHP: PSR-12 standard
- Vue: Prettier con 2 espacios
- Imports organizados (vendor, local)
- Máximo 120 caracteres por línea

## Seguridad
- Validar TODAS las requests
- Usar autorización (policies)
- Sanitizar inputs de usuario
- Proteger contra CSRF (CSRF token)
- No guardar passwords en logs

## Testing
- Feature tests para APIs
- Unit tests para lógica business
- 70%+ code coverage mínimo
- Nombres descriptivos en tests
```

### 2.3.2 Configurar .env para Cursor

Crear `.env.example` con variables importantes:

```bash
APP_NAME="CRUD Productos"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=laravel_password

FRONTEND_URL=http://localhost:5173
VITE_API_URL=http://localhost:8000

# Cursor puede interpretar estas variables para sugerencias más precisas
```

### 2.3.3 Proyectos Recomendados en Cursor

En `settings.json` de Cursor:

```json
{
  "cursor.features": {
    "composer": true,
    "chat": true,
    "apply": true,
    "codeContext": true
  },
  "cursor.doctoring": {
    "laravel": true,
    "vue3": true,
    "docker": true,
    "mysql": true
  },
  "cursor.AI.provider": "claude",
  "cursor.AI.model": "claude-3-5-sonnet",
  "cursor.suggestions": {
    "frequency": "aggressive",
    "autoShow": true,
    "debounce": 300
  }
}
```

---

## 2.4 Patrones de Uso Cursor para Desarrollo Rápido

### 2.4.1 Patrón: Generar Model + Migration

```
1. Presionar Ctrl+K
2. Escribir: "Crear model Product con migration. 
   Campos: name, price, description, stock, category_id"
3. Cursor genera:
   - app/Models/Product.php (completo)
   - database/migrations/xxxx_create_products_table.php
4. Aceptar y ejecutar: php artisan migrate
```

### 2.4.2 Patrón: Generar API Controller Completo

```
1. Con Product.php abierto, Ctrl+K
2. Escribir: "Generar ProductController con métodos index, show, 
   store, update, destroy. Usar Eloquent queries eficientes"
3. Cursor genera controller completo con validaciones
4. Ajustar con Ctrl+I en líneas específicas si es necesario
```

### 2.4.3 Patrón: Crear Componente Vue desde Spec

```
1. Ctrl+K en carpeta components
2. Escribir: "Componente ProductForm.vue. 
   Props: initialProduct (objeto), isEditing (bool)
   Emits: submit, cancel
   Formulario con TailwindCSS"
3. Cursor crea componente funcional con setup
```

### 2.4.4 Patrón: Integración API en Vue

```
1. ProductList.vue abierto
2. Ctrl+I en sección de scripts
3. "Usar Axios para consumir GET /api/products, 
   guardar en ref products, manejar errores"
4. Cursor completa el código
```

---

# PARTE 3: PROYECTO PRÁCTICO - CRUD PRODUCTOS

## 3.1 Setup Inicial del Proyecto

### 3.1.1 Crear Proyecto Laravel Nuevo

```bash
# Opción 1: Con Laravel Installer
laravel new multiprecios-productos

# Opción 2: Con Composer (en Docker)
docker run --rm -v $(pwd):/app composer create-project \
  laravel/laravel multiprecios-productos

cd multiprecios-productos
```

### 3.1.2 Estructura de Carpetas Final

```
multiprecios-productos/
├── app/
│   ├── Models/
│   │   └── Product.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── ProductController.php
│   │   └── Requests/
│   │       ├── StoreProductRequest.php
│   │       └── UpdateProductRequest.php
│   └── Resources/
│       └── ProductResource.php
├── database/
│   ├── migrations/
│   │   └── xxxx_create_products_table.php
│   └── seeders/
│       └── ProductSeeder.php
├── routes/
│   └── api.php
├── resources/
│   ├── js/
│   │   ├── components/
│   │   │   ├── ProductList.vue
│   │   │   ├── ProductForm.vue
│   │   │   └── ProductModal.vue
│   │   ├── pages/
│   │   │   ├── Dashboard.vue
│   │   │   ├── ProductsPage.vue
│   │   │   ├── CreateProduct.vue
│   │   │   └── EditProduct.vue
│   │   ├── stores/
│   │   │   └── productStore.js
│   │   ├── composables/
│   │   │   └── useProduct.js
│   │   ├── App.vue
│   │   └── main.js
│   └── css/
│       └── app.css
├── docker-compose.yml
├── Dockerfile
├── Dockerfile.node
├── package.json
├── composer.json
└── .env
```

---

## 3.2 Backend Laravel - Fase 1: Estructura Base

### 3.2.1 Configurar Database en .env

```bash
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=productos_db
DB_USERNAME=productos_user
DB_PASSWORD=secret_password
```

### 3.2.2 Crear Model Product

**Usando Cursor (Ctrl+K):**

```
Prompt: "Crear model Product con campos: 
name (string, 255), 
description (text), 
price (decimal 10,2), 
stock (integer),
category_id (unsignedBigInteger),
timestamps. 
Usar relación belongsTo Category"
```

**Resultado en `app/Models/Product.php`:**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'name',
        'description',
        'price',
        'stock',
        'category_id',
    ];

    protected $casts = [
        'price' => 'decimal:2',
        'stock' => 'integer',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
        'deleted_at' => 'datetime',
    ];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function scopeActive($query)
    {
        return $query->where('stock', '>', 0);
    }

    public function scopeByCategory($query, $categoryId)
    {
        return $query->where('category_id', $categoryId);
    }

    public function scopeSearch($query, $term)
    {
        return $query->where('name', 'like', "%{$term}%")
                     ->orWhere('description', 'like', "%{$term}%");
    }
}
```

### 3.2.3 Crear Model Category

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Category extends Model
{
    use HasFactory;

    protected $fillable = [
        'name',
        'description',
    ];

    public function products()
    {
        return $this->hasMany(Product::class);
    }
}
```

### 3.2.4 Crear Migrations

**Migration: create_categories_table**

```bash
php artisan make:migration create_categories_table
```

**Contenido en `database/migrations/xxxx_create_categories_table.php`:**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name')->unique();
            $table->text('description')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('categories');
    }
};
```

**Migration: create_products_table**

```bash
php artisan make:migration create_products_table
```

**Contenido en `database/migrations/xxxx_create_products_table.php`:**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->text('description')->nullable();
            $table->decimal('price', 10, 2);
            $table->integer('stock')->default(0);
            $table->foreignId('category_id')
                  ->constrained()
                  ->onDelete('cascade');
            $table->timestamps();
            $table->softDeletes();
            
            // Índices para búsquedas rápidas
            $table->index('name');
            $table->index('category_id');
            $table->index('created_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```

### 3.2.5 Ejecutar Migrations

```bash
# En Docker
docker compose exec app php artisan migrate

# O localmente
php artisan migrate

# Verificar en MySQL
mysql -h localhost -u productos_user -p productos_db
SHOW TABLES;
```

---

## 3.3 Backend Laravel - Fase 2: Form Requests y Resources

### 3.3.1 Crear Form Request para Validación

**`app/Http/Requests/StoreProductRequest.php`:**

```bash
php artisan make:request StoreProductRequest
```

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreProductRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255|unique:products,name',
            'description' => 'nullable|string|max:1000',
            'price' => 'required|numeric|min:0.01|max:999999.99',
            'stock' => 'required|integer|min:0|max:999999',
            'category_id' => 'required|exists:categories,id',
        ];
    }

    public function messages(): array
    {
        return [
            'name.required' => 'El nombre del producto es obligatorio',
            'name.unique' => 'Ya existe un producto con este nombre',
            'price.required' => 'El precio es obligatorio',
            'price.min' => 'El precio debe ser mayor a 0',
            'stock.required' => 'El stock es obligatorio',
            'category_id.required' => 'Debe seleccionar una categoría',
            'category_id.exists' => 'La categoría seleccionada no existe',
        ];
    }
}
```

**`app/Http/Requests/UpdateProductRequest.php`:**

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class UpdateProductRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        $productId = $this->route('product');

        return [
            'name' => "required|string|max:255|unique:products,name,{$productId}",
            'description' => 'nullable|string|max:1000',
            'price' => 'required|numeric|min:0.01|max:999999.99',
            'stock' => 'required|integer|min:0|max:999999',
            'category_id' => 'required|exists:categories,id',
        ];
    }

    public function messages(): array
    {
        return [
            'name.unique' => 'Ya existe otro producto con este nombre',
            'category_id.exists' => 'La categoría seleccionada no existe',
        ];
    }
}
```

### 3.3.2 Crear API Resource

```bash
php artisan make:resource ProductResource
```

**`app/Http/Resources/ProductResource.php`:**

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'description' => $this->description,
            'price' => (float) $this->price,
            'price_formatted' => '€ ' . number_format($this->price, 2, ',', '.'),
            'stock' => $this->stock,
            'category_id' => $this->category_id,
            'category_name' => $this->category?->name,
            'created_at' => $this->created_at?->format('d/m/Y H:i'),
            'updated_at' => $this->updated_at?->format('d/m/Y H:i'),
        ];
    }
}
```

---

## 3.4 Backend Laravel - Fase 3: API Controller

**Crear Controller:**

```bash
php artisan make:controller ProductController --api --model=Product
```

**`app/Http/Controllers/ProductController.php`:**

```php
<?php

namespace App\Http\Controllers;

use App\Models\Product;
use App\Http\Requests\StoreProductRequest;
use App\Http\Requests\UpdateProductRequest;
use App\Http\Resources\ProductResource;
use Illuminate\Http\JsonResponse;

class ProductController extends Controller
{
    // Obtener lista de productos con paginación
    public function index(): JsonResponse
    {
        $search = request('search');
        $category = request('category_id');
        $sortBy = request('sort_by', 'created_at');
        $sortOrder = request('sort_order', 'desc');
        $perPage = request('per_page', 15);

        $query = Product::query();

        // Filtros
        if ($search) {
            $query->search($search);
        }

        if ($category) {
            $query->byCategory($category);
        }

        // Orden
        $query->orderBy($sortBy, $sortOrder);

        // Paginación
        $products = $query->paginate($perPage);

        return response()->json([
            'success' => true,
            'data' => ProductResource::collection($products),
            'meta' => [
                'total' => $products->total(),
                'per_page' => $products->perPage(),
                'current_page' => $products->currentPage(),
                'last_page' => $products->lastPage(),
            ]
        ]);
    }

    // Obtener producto individual
    public function show(Product $product): JsonResponse
    {
        return response()->json([
            'success' => true,
            'data' => new ProductResource($product),
        ]);
    }

    // Crear nuevo producto
    public function store(StoreProductRequest $request): JsonResponse
    {
        try {
            $product = Product::create($request->validated());

            return response()->json([
                'success' => true,
                'message' => 'Producto creado exitosamente',
                'data' => new ProductResource($product),
            ], 201);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error al crear producto: ' . $e->getMessage(),
            ], 500);
        }
    }

    // Actualizar producto
    public function update(UpdateProductRequest $request, Product $product): JsonResponse
    {
        try {
            $product->update($request->validated());

            return response()->json([
                'success' => true,
                'message' => 'Producto actualizado exitosamente',
                'data' => new ProductResource($product),
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error al actualizar producto: ' . $e->getMessage(),
            ], 500);
        }
    }

    // Eliminar producto
    public function destroy(Product $product): JsonResponse
    {
        try {
            $product->delete();

            return response()->json([
                'success' => true,
                'message' => 'Producto eliminado exitosamente',
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error al eliminar producto: ' . $e->getMessage(),
            ], 500);
        }
    }

    // Restaurar producto (si usa soft deletes)
    public function restore($id): JsonResponse
    {
        try {
            $product = Product::withTrashed()->find($id);
            
            if (!$product) {
                return response()->json([
                    'success' => false,
                    'message' => 'Producto no encontrado',
                ], 404);
            }

            $product->restore();

            return response()->json([
                'success' => true,
                'message' => 'Producto restaurado exitosamente',
                'data' => new ProductResource($product),
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Error al restaurar producto: ' . $e->getMessage(),
            ], 500);
        }
    }
}
```

### 3.4.1 Configurar Rutas API

**`routes/api.php`:**

```php
<?php

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\ProductController;

Route::middleware('api')->group(function () {
    // Rutas públicas
    Route::apiResource('products', ProductController::class);
    
    // Ruta especial para restaurar
    Route::post('products/{id}/restore', [ProductController::class, 'restore']);
    
    // Ruta de health check
    Route::get('health', function () {
        return response()->json(['status' => 'ok']);
    });
});
```

### 3.4.2 CORS Middleware (Comunicación Front/Back)

Editar `config/cors.php`:

```php
'allowed_origins' => ['http://localhost:5173', 'http://localhost:8000'],
'allowed_methods' => ['*'],
'allowed_headers' => ['*'],
'exposed_headers' => ['Content-Disposition'],
'max_age' => 0,
'supports_credentials' => true,
```

O crear middleware personalizado en `app/Http/Middleware/CorsMiddleware.php`:

```php
<?php

namespace App\Http\Middleware;

use Closure;

class CorsMiddleware
{
    public function handle($request, Closure $next)
    {
        return $next($request)
            ->header('Access-Control-Allow-Origin', 'http://localhost:5173')
            ->header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
            ->header('Access-Control-Allow-Headers', 'Content-Type, Accept, Authorization')
            ->header('Access-Control-Allow-Credentials', 'true');
    }
}
```

---

## 3.5 Frontend Vue 3 - Configuración Base

### 3.5.1 Instalar Dependencias Vite + Vue 3

```bash
# En contenedor o localmente
npm install

# O especificar versiones
npm install vue@3 \
  vue-router@4 \
  pinia@2 \
  axios@1 \
  @headlessui/vue@1 \
  @tailwindcss/forms@0

# Instalar dev dependencies
npm install -D \
  @vitejs/plugin-vue \
  tailwindcss@3 \
  postcss \
  autoprefixer
```

### 3.5.2 Configurar Vite

**`vite.config.js`:**

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './resources/js'),
    },
  },
  server: {
    host: '0.0.0.0',
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '/api'),
      },
    },
  },
})
```

### 3.5.3 Configurar Tailwind CSS

**`tailwind.config.js`:**

```javascript
module.exports = {
  content: [
    "./index.html",
    "./resources/**/*.{vue,js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#2563eb',
        secondary: '#64748b',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
  ],
}
```

**`resources/css/app.css`:**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Estilos personalizados */
body {
  @apply bg-gray-50 text-gray-900;
}

.btn-primary {
  @apply px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition;
}

.btn-secondary {
  @apply px-4 py-2 bg-gray-300 text-gray-800 rounded-lg hover:bg-gray-400 transition;
}

.card {
  @apply bg-white rounded-lg shadow-md p-6;
}
```

### 3.5.4 Configurar Pinia Store

**`resources/js/stores/productStore.js`:**

```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import axios from 'axios'

export const useProductStore = defineStore('product', () => {
  // Estado
  const products = ref([])
  const selectedProduct = ref(null)
  const loading = ref(false)
  const error = ref(null)
  const filters = ref({
    search: '',
    category_id: null,
    sort_by: 'created_at',
    sort_order: 'desc',
    per_page: 15,
    page: 1,
  })
  const pagination = ref({
    total: 0,
    per_page: 15,
    current_page: 1,
    last_page: 1,
  })

  // Getters
  const filteredProducts = computed(() => products.value)
  const hasProducts = computed(() => products.value.length > 0)
  const totalProducts = computed(() => pagination.value.total)

  // Actions
  const fetchProducts = async () => {
    loading.value = true
    error.value = null
    try {
      const params = new URLSearchParams()
      Object.keys(filters.value).forEach(key => {
        if (filters.value[key]) {
          params.append(key, filters.value[key])
        }
      })

      const response = await axios.get(`/api/products?${params}`)
      products.value = response.data.data
      pagination.value = response.data.meta
    } catch (err) {
      error.value = err.response?.data?.message || 'Error cargando productos'
    } finally {
      loading.value = false
    }
  }

  const fetchProduct = async (id) => {
    loading.value = true
    error.value = null
    try {
      const response = await axios.get(`/api/products/${id}`)
      selectedProduct.value = response.data.data
    } catch (err) {
      error.value = err.response?.data?.message || 'Error cargando producto'
    } finally {
      loading.value = false
    }
  }

  const createProduct = async (productData) => {
    loading.value = true
    error.value = null
    try {
      const response = await axios.post('/api/products', productData)
      products.value.unshift(response.data.data)
      return response.data.data
    } catch (err) {
      error.value = err.response?.data?.message || 'Error creando producto'
      throw err
    } finally {
      loading.value = false
    }
  }

  const updateProduct = async (id, productData) => {
    loading.value = true
    error.value = null
    try {
      const response = await axios.put(`/api/products/${id}`, productData)
      const index = products.value.findIndex(p => p.id === id)
      if (index !== -1) {
        products.value[index] = response.data.data
      }
      return response.data.data
    } catch (err) {
      error.value = err.response?.data?.message || 'Error actualizando producto'
      throw err
    } finally {
      loading.value = false
    }
  }

  const deleteProduct = async (id) => {
    loading.value = true
    error.value = null
    try {
      await axios.delete(`/api/products/${id}`)
      products.value = products.value.filter(p => p.id !== id)
    } catch (err) {
      error.value = err.response?.data?.message || 'Error eliminando producto'
      throw err
    } finally {
      loading.value = false
    }
  }

  const updateFilters = (newFilters) => {
    filters.value = { ...filters.value, ...newFilters, page: 1 }
  }

  const setPage = (page) => {
    filters.value.page = page
  }

  return {
    // Estado
    products,
    selectedProduct,
    loading,
    error,
    filters,
    pagination,
    // Getters
    filteredProducts,
    hasProducts,
    totalProducts,
    // Actions
    fetchProducts,
    fetchProduct,
    createProduct,
    updateProduct,
    deleteProduct,
    updateFilters,
    setPage,
  }
})
```

---

## 3.6 Frontend Vue 3 - Componentes

### 3.6.1 ProductList.vue (Lista con Filtros)

**`resources/js/components/ProductList.vue`:**

```vue
<template>
  <div class="space-y-4">
    <!-- Filtros -->
    <div class="card flex gap-4 flex-wrap items-end">
      <!-- Búsqueda -->
      <div class="flex-1 min-w-64">
        <label class="block text-sm font-medium mb-2">Buscar</label>
        <input
          v-model="localFilters.search"
          type="text"
          placeholder="Nombre o descripción..."
          @keyup.debounce="applyFilters"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <!-- Categoría -->
      <div class="min-w-48">
        <label class="block text-sm font-medium mb-2">Categoría</label>
        <select
          v-model="localFilters.category_id"
          @change="applyFilters"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option :value="null">Todas</option>
          <option value="1">Papelería</option>
          <option value="2">Electrónica</option>
          <option value="3">Libros</option>
        </select>
      </div>

      <!-- Ordenar -->
      <div class="min-w-48">
        <label class="block text-sm font-medium mb-2">Ordenar por</label>
        <select
          v-model="localFilters.sort_by"
          @change="applyFilters"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option value="created_at">Más recientes</option>
          <option value="name">Nombre (A-Z)</option>
          <option value="price">Precio (menor)</option>
        </select>
      </div>

      <!-- Botón crear -->
      <router-link
        to="/productos/crear"
        class="btn-primary"
      >
        + Nuevo Producto
      </router-link>
    </div>

    <!-- Estado de carga -->
    <div v-if="productStore.loading" class="text-center py-8">
      <p class="text-gray-500">Cargando productos...</p>
    </div>

    <!-- Tabla de productos -->
    <div v-else-if="productStore.hasProducts" class="overflow-x-auto">
      <table class="w-full text-sm">
        <thead class="bg-gray-100 border-b-2 border-gray-300">
          <tr>
            <th class="px-4 py-3 text-left">Producto</th>
            <th class="px-4 py-3 text-center">Precio</th>
            <th class="px-4 py-3 text-center">Stock</th>
            <th class="px-4 py-3 text-center">Categoría</th>
            <th class="px-4 py-3 text-center">Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="product in productStore.products"
            :key="product.id"
            class="border-b hover:bg-gray-50 transition"
          >
            <td class="px-4 py-3">
              <div>
                <p class="font-semibold text-gray-900">{{ product.name }}</p>
                <p class="text-xs text-gray-500">{{ product.description?.substring(0, 50) }}...</p>
              </div>
            </td>
            <td class="px-4 py-3 text-center">
              <span class="font-bold text-blue-600">{{ product.price_formatted }}</span>
            </td>
            <td class="px-4 py-3 text-center">
              <span
                :class="[
                  'px-3 py-1 rounded-full text-xs font-semibold',
                  product.stock > 10 ? 'bg-green-100 text-green-800' :
                  product.stock > 0 ? 'bg-yellow-100 text-yellow-800' :
                  'bg-red-100 text-red-800'
                ]"
              >
                {{ product.stock }}
              </span>
            </td>
            <td class="px-4 py-3 text-center">{{ product.category_name }}</td>
            <td class="px-4 py-3 text-center space-x-2">
              <router-link
                :to="`/productos/${product.id}/editar`"
                class="inline-block px-3 py-1 bg-blue-500 text-white rounded text-xs hover:bg-blue-600 transition"
              >
                Editar
              </router-link>
              <button
                @click="confirmDelete(product.id)"
                class="px-3 py-1 bg-red-500 text-white rounded text-xs hover:bg-red-600 transition"
              >
                Eliminar
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Sin resultados -->
    <div v-else class="card text-center py-12">
      <p class="text-gray-500">No hay productos disponibles</p>
    </div>

    <!-- Paginación -->
    <div v-if="productStore.pagination.last_page > 1" class="flex justify-center gap-2 mt-6">
      <button
        v-for="page in productStore.pagination.last_page"
        :key="page"
        @click="productStore.setPage(page); productStore.fetchProducts()"
        :class="[
          'px-3 py-1 rounded border transition',
          page === productStore.pagination.current_page
            ? 'bg-blue-600 text-white border-blue-600'
            : 'border-gray-300 hover:border-blue-600'
        ]"
      >
        {{ page }}
      </button>
    </div>

    <!-- Modal confirmación -->
    <div
      v-if="showConfirmDelete"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50"
    >
      <div class="bg-white rounded-lg p-6 max-w-md">
        <h3 class="text-lg font-bold mb-4">Confirmar eliminación</h3>
        <p class="text-gray-600 mb-6">¿Está seguro que desea eliminar este producto?</p>
        <div class="flex gap-4">
          <button
            @click="showConfirmDelete = false"
            class="btn-secondary flex-1"
          >
            Cancelar
          </button>
          <button
            @click="executeDelete"
            class="btn-primary flex-1 bg-red-600 hover:bg-red-700"
          >
            Eliminar
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { useProductStore } from '@/stores/productStore'

const productStore = useProductStore()
const showConfirmDelete = ref(false)
const productToDelete = ref(null)

const localFilters = reactive({
  search: productStore.filters.search,
  category_id: productStore.filters.category_id,
  sort_by: productStore.filters.sort_by,
})

const applyFilters = () => {
  productStore.updateFilters(localFilters)
  productStore.fetchProducts()
}

const confirmDelete = (id) => {
  productToDelete.value = id
  showConfirmDelete.value = true
}

const executeDelete = async () => {
  try {
    await productStore.deleteProduct(productToDelete.value)
    showConfirmDelete.value = false
    productToDelete.value = null
  } catch (err) {
    alert('Error: ' + err.message)
  }
}

onMounted(() => {
  productStore.fetchProducts()
})
</script>
```

### 3.6.2 ProductForm.vue (Formulario Crear/Editar)

**`resources/js/components/ProductForm.vue`:**

```vue
<template>
  <form @submit.prevent="handleSubmit" class="card space-y-6 max-w-2xl">
    <!-- Nombre -->
    <div>
      <label for="name" class="block text-sm font-semibold mb-2">Nombre del Producto *</label>
      <input
        id="name"
        v-model="form.name"
        type="text"
        placeholder="Ej: Cuaderno A4 80 hojas"
        class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        @blur="validateField('name')"
      />
      <span v-if="errors.name" class="text-red-500 text-sm">{{ errors.name[0] }}</span>
    </div>

    <!-- Descripción -->
    <div>
      <label for="description" class="block text-sm font-semibold mb-2">Descripción</label>
      <textarea
        id="description"
        v-model="form.description"
        rows="4"
        placeholder="Detalles del producto..."
        class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
    </div>

    <!-- Precio y Stock -->
    <div class="grid grid-cols-2 gap-4">
      <!-- Precio -->
      <div>
        <label for="price" class="block text-sm font-semibold mb-2">Precio (€) *</label>
        <input
          id="price"
          v-model.number="form.price"
          type="number"
          step="0.01"
          min="0"
          placeholder="0,00"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          @blur="validateField('price')"
        />
        <span v-if="errors.price" class="text-red-500 text-sm">{{ errors.price[0] }}</span>
      </div>

      <!-- Stock -->
      <div>
        <label for="stock" class="block text-sm font-semibold mb-2">Stock *</label>
        <input
          id="stock"
          v-model.number="form.stock"
          type="number"
          min="0"
          placeholder="0"
          class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          @blur="validateField('stock')"
        />
        <span v-if="errors.stock" class="text-red-500 text-sm">{{ errors.stock[0] }}</span>
      </div>
    </div>

    <!-- Categoría -->
    <div>
      <label for="category" class="block text-sm font-semibold mb-2">Categoría *</label>
      <select
        id="category"
        v-model.number="form.category_id"
        class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        @blur="validateField('category_id')"
      >
        <option :value="null">Seleccionar categoría</option>
        <option value="1">Papelería</option>
        <option value="2">Electrónica</option>
        <option value="3">Libros</option>
      </select>
      <span v-if="errors.category_id" class="text-red-500 text-sm">{{ errors.category_id[0] }}</span>
    </div>

    <!-- Botones -->
    <div class="flex gap-4 justify-end">
      <router-link
        to="/productos"
        class="btn-secondary"
      >
        Cancelar
      </router-link>
      <button
        type="submit"
        :disabled="isSubmitting"
        class="btn-primary disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {{ isSubmitting ? 'Guardando...' : isEditing ? 'Actualizar' : 'Crear' }}
      </button>
    </div>

    <!-- Error global -->
    <div v-if="globalError" class="bg-red-50 border border-red-200 text-red-800 px-4 py-3 rounded-lg">
      {{ globalError }}
    </div>
  </form>
</template>

<script setup>
import { ref, reactive, onMounted, computed } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useProductStore } from '@/stores/productStore'

const router = useRouter()
const route = useRoute()
const productStore = useProductStore()

const isEditing = computed(() => !!route.params.id)
const isSubmitting = ref(false)
const globalError = ref('')
const errors = reactive({})

const form = reactive({
  name: '',
  description: '',
  price: null,
  stock: null,
  category_id: null,
})

const validateField = (field) => {
  // Validación básica del lado cliente
  if (field === 'name' && !form.name) {
    errors.name = ['El nombre es requerido']
  } else if (field === 'price' && (form.price === null || form.price <= 0)) {
    errors.price = ['El precio debe ser mayor a 0']
  } else if (field === 'stock' && form.stock === null) {
    errors.stock = ['El stock es requerido']
  } else if (field === 'category_id' && !form.category_id) {
    errors.category_id = ['La categoría es requerida']
  } else {
    delete errors[field]
  }
}

const handleSubmit = async () => {
  isSubmitting.value = true
  globalError.value = ''

  try {
    if (isEditing.value) {
      await productStore.updateProduct(route.params.id, form)
      await router.push('/productos')
    } else {
      await productStore.createProduct(form)
      await router.push('/productos')
    }
  } catch (err) {
    if (err.response?.data?.errors) {
      Object.assign(errors, err.response.data.errors)
    } else {
      globalError.value = err.response?.data?.message || 'Error al guardar'
    }
  } finally {
    isSubmitting.value = false
  }
}

onMounted(async () => {
  if (isEditing.value) {
    await productStore.fetchProduct(route.params.id)
    const product = productStore.selectedProduct
    if (product) {
      Object.assign(form, {
        name: product.name,
        description: product.description,
        price: product.price,
        stock: product.stock,
        category_id: product.category_id,
      })
    }
  }
})
</script>
```

---

## 3.7 Frontend Vue 3 - Páginas y Router

### 3.7.1 Configurar Vue Router

**`resources/js/router.js`:**

```javascript
import { createRouter, createWebHistory } from 'vue-router'

// Páginas
import Dashboard from '@/pages/Dashboard.vue'
import ProductsPage from '@/pages/ProductsPage.vue'
import CreateProduct from '@/pages/CreateProduct.vue'
import EditProduct from '@/pages/EditProduct.vue'
import NotFound from '@/pages/NotFound.vue'

const routes = [
  {
    path: '/',
    name: 'dashboard',
    component: Dashboard,
  },
  {
    path: '/productos',
    name: 'products',
    component: ProductsPage,
  },
  {
    path: '/productos/crear',
    name: 'create-product',
    component: CreateProduct,
  },
  {
    path: '/productos/:id/editar',
    name: 'edit-product',
    component: EditProduct,
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: NotFound,
  },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router
```

### 3.7.2 Página: Dashboard

**`resources/js/pages/Dashboard.vue`:**

```vue
<template>
  <div class="space-y-6">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-gray-900">Dashboard</h1>
      <p class="text-gray-600 mt-1">Bienvenido a Multiprecios Productos</p>
    </div>

    <!-- Tarjetas de estadísticas -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <!-- Total productos -->
      <div class="card">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-600 text-sm font-medium">Total Productos</p>
            <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.totalProducts }}</p>
          </div>
          <div class="text-4xl text-blue-500">📦</div>
        </div>
      </div>

      <!-- Valor inventario -->
      <div class="card">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-600 text-sm font-medium">Valor Inventario</p>
            <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.totalValue }}</p>
          </div>
          <div class="text-4xl text-green-500">💰</div>
        </div>
      </div>

      <!-- Stock bajo -->
      <div class="card">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-gray-600 text-sm font-medium">Stock Bajo</p>
            <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.lowStock }}</p>
          </div>
          <div class="text-4xl text-red-500">⚠️</div>
        </div>
      </div>
    </div>

    <!-- Botones de acción -->
    <div class="flex gap-4">
      <router-link
        to="/productos"
        class="btn-primary"
      >
        Ver Todos los Productos
      </router-link>
      <router-link
        to="/productos/crear"
        class="btn-primary"
      >
        Crear Nuevo Producto
      </router-link>
    </div>

    <!-- Productos recientes -->
    <div class="card">
      <h2 class="text-xl font-bold mb-4">Productos Recientes</h2>
      <div v-if="recentProducts.length > 0" class="space-y-3">
        <div
          v-for="product in recentProducts"
          :key="product.id"
          class="flex items-center justify-between p-3 bg-gray-50 rounded"
        >
          <div>
            <p class="font-semibold">{{ product.name }}</p>
            <p class="text-sm text-gray-500">{{ product.created_at }}</p>
          </div>
          <span class="text-blue-600 font-bold">{{ product.price_formatted }}</span>
        </div>
      </div>
      <div v-else class="text-center py-6 text-gray-500">
        No hay productos aún
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useProductStore } from '@/stores/productStore'

const productStore = useProductStore()

const stats = computed(() => ({
  totalProducts: productStore.totalProducts,
  totalValue: '€ ' + (productStore.products.reduce((sum, p) => sum + p.price, 0)).toFixed(2),
  lowStock: productStore.products.filter(p => p.stock < 5).length,
}))

const recentProducts = computed(() =>
  productStore.products.slice(0, 5)
)

onMounted(async () => {
  await productStore.fetchProducts()
})
</script>
```

### 3.7.3 Página: ProductsPage

**`resources/js/pages/ProductsPage.vue`:**

```vue
<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">Productos</h1>
    <ProductList />
  </div>
</template>

<script setup>
import ProductList from '@/components/ProductList.vue'
</script>
```

### 3.7.4 Páginas: Crear y Editar

**`resources/js/pages/CreateProduct.vue`:**

```vue
<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">Crear Nuevo Producto</h1>
    <ProductForm />
  </div>
</template>

<script setup>
import ProductForm from '@/components/ProductForm.vue'
</script>
```

**`resources/js/pages/EditProduct.vue`:**

```vue
<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">Editar Producto</h1>
    <ProductForm />
  </div>
</template>

<script setup>
import ProductForm from '@/components/ProductForm.vue'
</script>
```

### 3.7.5 App.vue (Contenedor Principal)

**`resources/js/App.vue`:**

```vue
<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Navegación -->
    <nav class="bg-white shadow-sm">
      <div class="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between">
        <router-link to="/" class="text-2xl font-bold text-blue-600">
          📊 Multiprecios
        </router-link>
        <ul class="flex gap-6">
          <li><router-link to="/" class="text-gray-700 hover:text-blue-600">Dashboard</router-link></li>
          <li><router-link to="/productos" class="text-gray-700 hover:text-blue-600">Productos</router-link></li>
        </ul>
      </div>
    </nav>

    <!-- Contenido principal -->
    <main class="max-w-7xl mx-auto px-4 py-8">
      <router-view />
    </main>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import { useProductStore } from '@/stores/productStore'

const productStore = useProductStore()

onMounted(() => {
  productStore.fetchProducts()
})
</script>

<style scoped>
.router-link-active {
  @apply text-blue-600 font-semibold;
}
</style>
```

### 3.7.6 main.js (Entrada de la aplicación)

**`resources/js/main.js`:**

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'
import '../css/app.css'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')
```

---

## 3.8 Ejecutar Proyecto Completo

### 3.8.1 Comando: Iniciar en Docker

```bash
# Construir y iniciar
docker compose up --build

# En otra terminal: Ejecutar migrations
docker compose exec app php artisan migrate --seed

# Verificar acceso
# Backend: http://localhost:8000
# Frontend: http://localhost:5173
# API: http://localhost:8000/api/products
```

### 3.8.2 Comando: Desarrollo Local (sin Docker)

```bash
# Terminal 1: Backend Laravel
php artisan serve

# Terminal 2: Frontend Vite
npm run dev

# Terminal 3 (opcional): Base de datos
# Tener MySQL corriendo en puerto 3306
```

### 3.8.3 Verificar Instalación

```bash
# Probar API
curl http://localhost:8000/api/products

# Response esperado:
{
  "success": true,
  "data": [],
  "meta": {
    "total": 0,
    "per_page": 15,
    "current_page": 1,
    "last_page": 1
  }
}
```

---

## 3.9 Seeders y Datos Iniciales

**`database/seeders/ProductSeeder.php`:**

```php
<?php

namespace Database\Seeders;

use App\Models\Product;
use App\Models\Category;
use Illuminate\Database\Seeder;

class ProductSeeder extends Seeder
{
    public function run(): void
    {
        // Crear categorías
        $categories = Category::create([
            'name' => 'Papelería',
            'description' => 'Productos de papelería y oficina',
        ]);

        // Crear productos de ejemplo
        Product::create([
            'name' => 'Cuaderno A4 80 hojas',
            'description' => 'Cuaderno de papel blanco, encuadernación rústica',
            'price' => 5.99,
            'stock' => 50,
            'category_id' => $categories->id,
        ]);

        Product::create([
            'name' => 'Bolígrafos BIC azules (pack 10)',
            'description' => 'Bolígrafos retráctiles de tinta azul',
            'price' => 3.49,
            'stock' => 120,
            'category_id' => $categories->id,
        ]);

        Product::create([
            'name' => 'Marcadores permanentes (pack 12)',
            'description' => 'Marcadores de colores variados, punta fina',
            'price' => 8.99,
            'stock' => 30,
            'category_id' => $categories->id,
        ]);
    }
}
```

**Ejecutar seeder:**

```bash
php artisan db:seed --class=ProductSeeder
```

---

# PARTE 4: TABLA DE REFERENCIAS RÁPIDAS

## 4.1 Atajos Cursor AI

| Atajo | Acción | Ejemplo |
|-------|--------|---------|
| `Ctrl+K` | Apply - Generar cambios | Escribir: "Crear método delete" |
| `Ctrl+I` | Inline - Editar línea actual | Escribir: "Agregar validación" |
| `Ctrl+L` | Chat - Ventana conversación | Preguntar: "¿Cómo hago paginación?" |
| `Ctrl+Shift+L` | Chat con código seleccionado | Seleccionar código + Chat |
| `Ctrl+Espacio` | Composer - Autocompletado | Dentro del editor automático |
| `Alt+\` | Toggle panel Cursor | Ver/ocultar panel |
| `Ctrl+/` | Comentar/descomentar | Líneas de código |
| `Alt+Up/Down` | Mover línea | Reorganizar código |

---

## 4.2 Comandos Docker Esenciales

| Comando | Función |
|---------|---------|
| `docker compose up -d` | Iniciar servicios en background |
| `docker compose down` | Detener servicios |
| `docker compose logs -f` | Ver logs en tiempo real |
| `docker compose exec app php artisan migrate` | Ejecutar migraciones |
| `docker compose exec app php artisan tinker` | Consola interactiva Laravel |
| `docker compose ps` | Ver estado de contenedores |
| `docker compose build` | Reconstruir imágenes |

---

## 4.3 Comandos Artisan (Laravel)

| Comando | Función |
|---------|---------|
| `php artisan migrate` | Ejecutar todas las migraciones |
| `php artisan migrate:fresh` | Resetear y ejecutar migraciones |
| `php artisan migrate:fresh --seed` | Resetear + seeders |
| `php artisan db:seed` | Ejecutar seeders |
| `php artisan make:model Nombre` | Crear model |
| `php artisan make:migration crear_tabla` | Crear migration |
| `php artisan make:controller NombreController --api` | Controller API |
| `php artisan make:request StoreRequest` | Form Request |
| `php artisan make:resource NombreResource` | API Resource |
| `php artisan tinker` | Consola interactiva |
| `php artisan serve` | Servidor desarrollo |
| `php artisan cache:clear` | Limpiar caché |

---

## 4.4 Comandos npm/Vite (Frontend)

| Comando | Función |
|---------|---------|
| `npm install` | Instalar dependencias |
| `npm run dev` | Iniciar Vite en desarrollo |
| `npm run build` | Compilar para producción |
| `npm run preview` | Previsualizar build |
| `npm update` | Actualizar paquetes |
| `npm list` | Listar paquetes instalados |

---

## 4.5 Rutas API Disponibles

| Método | Ruta | Función |
|--------|------|---------|
| `GET` | `/api/products` | Listar productos (con paginación) |
| `GET` | `/api/products/{id}` | Obtener producto individual |
| `POST` | `/api/products` | Crear nuevo producto |
| `PUT` | `/api/products/{id}` | Actualizar producto |
| `DELETE` | `/api/products/{id}` | Eliminar producto |
| `POST` | `/api/products/{id}/restore` | Restaurar producto eliminado |

**Parámetros GET para lista:**
```
?search=texto&category_id=1&sort_by=created_at&sort_order=desc&per_page=15&page=1
```

---

## 4.6 Estructura de Respuestas API

**Respuesta exitosa (lista):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Producto",
      "price": 10.99,
      "price_formatted": "€ 10,99",
      "stock": 50,
      "created_at": "20/01/2026 14:30"
    }
  ],
  "meta": {
    "total": 100,
    "per_page": 15,
    "current_page": 1,
    "last_page": 7
  }
}
```

**Respuesta error:**
```json
{
  "success": false,
  "message": "Validación fallida",
  "errors": {
    "name": ["El nombre es requerido"],
    "price": ["El precio debe ser mayor a 0"]
  }
}
```

---

## 4.7 Validaciones Requeridas

### Backend (Form Requests)
- **name:** `required|string|max:255|unique:products`
- **price:** `required|numeric|min:0.01|max:999999.99`
- **stock:** `required|integer|min:0`
- **category_id:** `required|exists:categories,id`
- **description:** `nullable|string|max:1000`

### Frontend (Inputs)
- Validación en tiempo real con `@blur`
- Mensajes de error personalizados
- Deshabilitación de botones durante envío

---

## 4.8 Mejores Prácticas Implementadas

### Backend Laravel
✅ PSR-12 coding standards  
✅ Form Requests para validación  
✅ API Resources para formato  
✅ Soft deletes para datos sensibles  
✅ Relaciones Eloquent definidas  
✅ Query scopes para filtrados  
✅ Error handling centralizado  
✅ Indices en base de datos  

### Frontend Vue 3
✅ Composition API (setup)  
✅ Pinia para state management  
✅ Router para navegación  
✅ Axios para HTTP  
✅ TailwindCSS para estilos  
✅ Props tipados  
✅ Emits explícitos  
✅ Error handling en formularios  

### DevOps/Docker
✅ Contenedores separados por servicio  
✅ Volúmenes para persistencia  
✅ Health checks configurados  
✅ Variables .env para configuración  
✅ Nginx/PHP-FPM separados  
✅ MySQL con puerto mapeado  

---

## 4.9 Troubleshooting Común

### Error: "Connection refused" en API

```bash
# Verificar que contenedor está corriendo
docker compose ps

# Reiniciar
docker compose down
docker compose up -d

# Verificar logs
docker compose logs app
```

### Error: "CORS error" desde frontend

```php
# Verificar CORS en config/cors.php
# Asegurar que 'http://localhost:5173' esté en allowed_origins

# O limpiar caché
php artisan config:cache
```

### Error: "Table not found" en migraciones

```bash
# Resetear base de datos
php artisan migrate:fresh --seed

# O en Docker
docker compose exec app php artisan migrate:fresh --seed
```

### Vue no carga componentes

```javascript
// Verificar en router.js que componentes están importados correctamente
import Dashboard from '@/pages/Dashboard.vue' // Ruta correcta
```

---

## 4.10 Recursos Adicionales

### Documentación Oficial
- [Laravel](https://laravel.com/docs)
- [Vue 3](https://vuejs.org/)
- [Cursor AI](https://cursor.sh/docs)
- [Tailwind CSS](https://tailwindcss.com/)
- [Pinia](https://pinia.vuejs.org/)

### Tutoriales Recomendados
- Curso Laravel API con autenticación
- Vue 3 Composition API patterns
- Docker para desarrollo
- PostgreSQL vs MySQL en producción

---

# CONCLUSIONES Y PRÓXIMOS PASOS

## Qué has aprendido en este curso

1. ✅ Instalar y configurar Cursor AI para máxima productividad
2. ✅ Usar atajos clave (Ctrl+K, Ctrl+I, Ctrl+L) efectivamente
3. ✅ Construir API REST profesional con Laravel
4. ✅ Crear frontend moderno con Vue 3 + Vite
5. ✅ Implementar CRUD completo (Create, Read, Update, Delete)
6. ✅ Usar Docker para reproducibilidad
7. ✅ Aplicar validaciones y error handling
8. ✅ Trabajar con paginación y filtrados
9. ✅ Formatear moneda y fechas según región
10. ✅ Responsive design con TailwindCSS

---

## Proyectos siguientes sugeridos

### Nivel 2: Autenticación y Seguridad
- Implementar autenticación con Laravel Sanctum
- JWT tokens para APIs
- Políticas de autorización (Authorization)
- Two-factor authentication

### Nivel 3: Escalabilidad
- Implementar caché con Redis
- Colas (Queues) para procesos pesados
- Búsqueda full-text con Elasticsearch
- Versionamiento de API

### Nivel 4: DevOps/Producción
- CI/CD con GitHub Actions
- Deployment a AWS/DigitalOcean
- Monitoring y logging
- Base de datos en producción

---

**Versión:** 1.0  
**Fecha Actualización:** Enero 2026  
**Contacto/Soporte:** Documentación inline en código  
**Licencia:** MIT

---

*Fin del Curso Técnico - Programar con Cursor AI*

**Ahora tienes todas las herramientas para construir aplicaciones web modernas, escalables y eficientes usando Cursor AI como tu co-piloto de programación.**

---

## APÉNDICE: Script Instalación Automática

Crea `setup.sh` para instalación rápida:

```bash
#!/bin/bash

echo "🚀 Iniciando instalación del proyecto..."

# Clonar/crear proyecto
laravel new multiprecios-productos
cd multiprecios-productos

# Copiar archivos Docker
cat > docker-compose.yml << 'DOCKER'
[Contenido completo docker-compose.yml - ver sección 1.5.1]
DOCKER

# Instalar dependencias
composer install
npm install

# Generar clave
php artisan key:generate

# Ejecutar en Docker
docker compose up -d
docker compose exec app php artisan migrate:fresh --seed

echo "✅ Instalación completada!"
echo "📱 Frontend: http://localhost:5173"
echo "🔧 Backend:  http://localhost:8000"
```

---
