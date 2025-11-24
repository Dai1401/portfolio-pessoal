# 💼 Portfólio Pessoal

Portfólio pessoal moderno e responsivo com tema claro/escuro, construído com HTML5, CSS3 e JavaScript vanilla.

## ✨ Características

- 🌓 **Tema Claro/Escuro** - Alternância suave entre temas com preferência salva
- 📱 **100% Responsivo** - Design adaptável para todos os dispositivos
- 🎨 **Design Moderno** - Interface limpa e profissional
- ⚡ **Performance Otimizada** - Carregamento rápido, código otimizado
- 🎯 **Animações Suaves** - Transições e efeitos visuais elegantes
- 🔍 **SEO Otimizado** - Meta tags completas para melhor indexação
- ♿ **Acessível** - Segue boas práticas de acessibilidade web

## 📂 Estrutura do Projeto

```
portfolio-pessoal/
├── index.html              # Página principal
├── css/
│   └── styles.css         # Estilos CSS
├── js/
│   └── main.js            # JavaScript principal
├── assets/
│   ├── favicon.svg        # Ícone do site
│   ├── profile.jpg        # Foto de perfil
│   ├── og-image.jpg       # Imagem para redes sociais
│   ├── icons/             # Ícones de tecnologias
│   │   ├── html.svg
│   │   ├── css.svg
│   │   ├── javascript.svg
│   │   ├── react.svg
│   │   ├── nodejs.svg
│   │   ├── python.svg
│   │   ├── mysql.svg
│   │   ├── mongodb.svg
│   │   ├── git.svg
│   │   ├── github.svg
│   │   ├── vscode.svg
│   │   ├── figma.svg
│   │   └── tailwind.svg
│   └── projects/          # Screenshots dos projetos
│       ├── pixelforge.jpg
│       ├── project2.jpg
│       └── project3.jpg
└── README.md              # Este arquivo
```

## 🚀 Seções

1. **Hero** - Apresentação inicial com foto e links sociais
2. **Sobre** - Descrição pessoal e estatísticas
3. **Skills** - Tecnologias e ferramentas organizadas por categoria
4. **Projetos** - Galeria de projetos com filtros interativos
5. **Experiência** - Timeline de experiências profissionais e educação
6. **Contato** - Formulário de contato com validação

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização avançada
  - Custom Properties (variáveis CSS)
  - CSS Grid & Flexbox
  - Animações e transições
  - Media queries para responsividade
- **JavaScript (ES6+)** - Interatividade
  - Alternância de tema
  - Navegação mobile
  - Filtros de projetos
  - Validação de formulário
  - Animações no scroll (Intersection Observer)
  - Smooth scroll

## 📋 Como Usar

### Opção 1: Abrir Localmente

1. Clone ou baixe este repositório
2. Abra o arquivo `index.html` em seu navegador
3. Pronto! O site está funcionando

### Opção 2: Hospedar Online

#### GitHub Pages:

1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Vá em Settings > Pages
4. Selecione a branch `main` e pasta `/root`
5. Salve e aguarde o deploy

#### Netlify:

1. Arraste a pasta do projeto para [netlify.com/drop](https://app.netlify.com/drop)
2. Seu site estará online instantaneamente

#### Vercel:

1. Instale a CLI do Vercel: `npm i -g vercel`
2. Na pasta do projeto, execute: `vercel`
3. Siga as instruções para fazer o deploy

## ✏️ Personalização

### 1. Informações Pessoais

Edite o arquivo `index.html` e substitua:

- `Seu Nome` → Seu nome completo
- `seu.email@exemplo.com` → Seu email
- Links das redes sociais (GitHub, LinkedIn)
- Descrições e textos pessoais

### 2. Foto de Perfil

Substitua o arquivo `assets/profile.jpg` pela sua foto (recomendado: 400x400px)

### 3. Projetos

Adicione screenshots dos seus projetos na pasta `assets/projects/` e atualize as referências no HTML.

### 4. Cores e Tema

Edite as variáveis CSS em `css/styles.css`:

```css
:root {
  --accent: #3b82f6;        /* Cor principal */
  --accent-dark: #2563eb;   /* Cor escura */
  --accent-light: #60a5fa;  /* Cor clara */
}
```

### 5. Skills

Adicione ou remova tecnologias na seção Skills do `index.html` e inclua os ícones correspondentes em `assets/icons/`.

## 📱 Responsividade

O site é totalmente responsivo com breakpoints em:

- **Desktop**: > 900px
- **Tablet**: 600px - 900px
- **Mobile**: < 600px

## 🎨 Recursos de Design

- **Fonte**: Inter (sans-serif system font)
- **Paleta de Cores**:
  - Tema Claro: Brancos e cinzas claros
  - Tema Escuro: Slate (azul escuro)
  - Accent: Azul (#3b82f6)
- **Ícones**: SVG customizados
- **Animações**: Transições suaves de 0.3s

## 📦 Funcionalidades JavaScript

- ✅ Alternância de tema com persistência (localStorage)
- ✅ Menu mobile responsivo
- ✅ Scroll spy (destaque do link ativo)
- ✅ Animações no scroll com Intersection Observer
- ✅ Filtros de projetos por categoria
- ✅ Validação de formulário em tempo real
- ✅ Botão "Voltar ao topo"
- ✅ Smooth scroll para âncoras

## 🔧 Melhorias Futuras

- [ ] Adicionar mais projetos ao portfólio
- [ ] Integrar formulário com backend (EmailJS, Formspree)
- [ ] Adicionar animações mais complexas (GSAP, Framer Motion)
- [ ] Implementar blog pessoal
- [ ] Adicionar modo de acessibilidade avançado
- [ ] Suporte a múltiplos idiomas (i18n)

## 📄 Licença

Este projeto é de código aberto. Sinta-se livre para usar como base para seu próprio portfólio!

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## 📞 Contato

- **Email**: seu.email@exemplo.com
- **LinkedIn**: [seu-perfil](https://linkedin.com/in/seu-perfil)
- **GitHub**: [seu-usuario](https://github.com/seu-usuario)

---

Desenvolvido com 💙 por [Daiane Rodrigues]
