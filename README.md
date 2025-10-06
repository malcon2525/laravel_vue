# Sistema de Funcionários - Curso Laravel + Vue.js

## 📋 Pré-requisitos
- PHP 8.1+
- Composer
- Node.js 16+
- MySQL/PostgreSQL

## 🚀 Instalação Rápida

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/curso-funcionarios.git
cd curso-funcionarios
```

### 2. Instale dependências PHP
```bash
composer install
```

### 3. Configure o ambiente
```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configure o banco de dados
```bash
# Edite o .env com suas credenciais
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=curso_funcionarios
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Execute as migrations
```bash
php artisan migrate
php artisan db:seed
```

### 6. Instale dependências Node.js
```bash
npm install
```

### 7. Compile os assets
```bash
npm run dev
```

### 8. Execute o servidor
```bash
php artisan serve
```

## ✅ Acesse: http://localhost:8000/funcionarios

## 📚 Sobre o Curso

Este projeto é parte do curso "Desenvolvimento Full-Stack com Laravel + Vue.js" onde você aprenderá:

### Backend (Laravel)
- Estrutura MVC do Laravel
- Controllers Web e API
- Models e Eloquent ORM
- Migrations e Seeders
- Validações e Error Handling
- Sistema de Autenticação

### Frontend (Vue.js)
- Composition API
- Componentização
- Formulários complexos com abas
- Validação em tempo real
- Integração com API
- Interface responsiva

## 🏗️ Estrutura do Projeto

```
curso-funcionarios/
├── app/
│   ├── Http/Controllers/
│   └── Models/
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── views/
│   └── js/components/
└── routes/
```

## 📞 Suporte

Para dúvidas sobre o curso, entre em contato através do repositório.
