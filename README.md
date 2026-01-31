# MCODE - Email for Developers

Uma landing page de uma plataforma de email para desenvolvedores. Projeto feito durante um curso de férias pra aprender e consolidar conhecimentos em React, CSS moderno e interatividade web.

## O que é esse projeto?

Basicamente, é o site de apresentação de um serviço de email (tipo SendGrid ou Mailgun) focado em desenvolvedores. A ideia é mostrar uma solução que ajuda a entregar emails de forma confiável sem cair nas pastas de spam.

## Tecnologias

O projeto foi construído com as seguintes tecnologias:

- **React 19.2.0** - Biblioteca JavaScript para construção de interfaces de usuário
- **Vite 7.2.4** - Build tool moderno e otimizado
- **Tailwind CSS 3.4.19** - Framework CSS utilitário
- **Spline** - Plataforma para integração de modelos 3D
- **AOS 3.0.0-beta.6** - Biblioteca para animações ao scroll
- **Boxicons 2.1.4** - Conjunto de ícones em SVG
- **ESLint** - Ferramenta de linting para manutenção de qualidade de código

## Estrutura do Projeto

```
src/
├── components/
│   ├── Header.jsx      → Cabeçalho com navegação responsiva
│   └── Hero.jsx        → Seção principal com elemento 3D
├── App.jsx             → Componente raiz da aplicação
├── main.jsx            → Ponto de entrada
└── index.css           → Estilos globais
```

## Como Executar

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

### Produção

```bash
npm run build          # Gera o build otimizado
npm run preview        # Visualiza o build localmente
npm run lint           # Verifica qualidade do código
```

## Características Principais

- Navegação completamente responsiva para diferentes tamanhos de tela
- Animações suavizadas e bem sincronizadas
- Integração com modelo 3D interativo
- Interface limpa e bem estruturada
- Otimizado para performance

## Aprendizados

Este projeto permitiu consolidar conhecimentos em:

- Componentização com React
- Design responsivo com Tailwind CSS
- Integração de bibliotecas externas
- Otimização de performance em build
- Animações web e interatividade

---

Projeto desenvolvido como atividade educacional.
