# 💖 Portfólio Pessoal - Daiane Rodrigues

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/GitHub_Pages-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages"/>
</div>

<br/>

## 📖 Sobre o Projeto

Site portfólio pessoal desenvolvido com HTML, CSS e JavaScript vanilla, apresentando um design moderno e responsivo com tema dark personalizado em tons de azul petróleo e rosa.

🔗 **Site ao vivo:** [dai1401.github.io/portfolio-pessoal](https://dai1401.github.io/portfolio-pessoal/)

## ✨ Características

- 🎨 **Design Moderno**: Interface limpa com cores personalizadas (azul petróleo #0a1f2e + rosa #ff1493)
- 🌓 **Tema Dark/Light**: Alternância entre temas com persistência no localStorage
- ✨ **Animações Suaves**: Pontos flutuantes com efeito twinkle no fundo
- 📱 **Totalmente Responsivo**: Adaptado para desktop, tablet e mobile
- 🎯 **Performance Otimizada**: CSS e JavaScript minificados
- ♿ **Acessibilidade**: Marcação semântica e suporte a leitores de tela

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Estilização avançada com custom properties e animações
- **JavaScript ES6+**: Funcionalidades interativas
- **GitHub Pages**: Hospedagem gratuita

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

1. **Hero**: Apresentação inicial com foto e links sociais
2. **Sobre**: Informações pessoais e estatísticas
3. **Skills**: Tecnologias e ferramentas que domino
4. **Projetos**: Galeria de projetos com filtros interativos
5. **Experiência**: Timeline de experiências e educação
6. **Contato**: Formulário funcional e informações de contato

## 🎨 Paleta de Cores

```css
/* Tema Dark */
--accent: #ff1493;          /* Rosa (Hot Pink) */
--bg-primary: #0a1f2e;      /* Azul Petróleo Escuro */
--bg-secondary: #0d2939;    /* Azul Petróleo Médio */
--bg-card: #10334a;         /* Azul Petróleo Claro */
--text-primary: #ffffff;    /* Branco */
```

## 📱 Responsividade

Breakpoints configurados:
- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

## 📋 Como Usar

### Visualizar Localmente

1. Clone o repositório:
```bash
git clone https://github.com/Dai1401/portfolio-pessoal.git
```

2. Abra o arquivo `index.html` no navegador

### Personalizar

1. Edite as informações pessoais no `index.html`
2. Ajuste as cores no arquivo `css/styles.css` (variáveis CSS no `:root`)
3. Adicione seus próprios projetos substituindo o conteúdo da seção projects
4. Substitua a foto de perfil em `assets/profile.jpg`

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

## 👩‍💻 Autora

**Daiane Rodrigues**

- 🌐 Portfolio: [dai1401.github.io/portfolio-pessoal](https://dai1401.github.io/portfolio-pessoal/)
- 💼 LinkedIn: [daiane-r-373952163](https://www.linkedin.com/in/daiane-r-373952163/)
- 📧 Email: dai_1123@hotmail.com
- 🐙 GitHub: [@Dai1401](https://github.com/Dai1401)

---

<div align="center">
  <b>✨ Desenvolvido com 💕 por Daiane Rodrigues ✨</b>
  
  <br/><br/>
  
  ⭐ Se você gostou deste projeto, deixe uma estrela!
</div>

Sugestões e melhorias são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.

## 📞 Contato

- **Email**: seu.email@exemplo.com
- **LinkedIn**: [seu-perfil](https://linkedin.com/in/seu-perfil)
- **GitHub**: [seu-usuario](https://github.com/seu-usuario)

---

Desenvolvido com 💙 por [Daiane Rodrigues]
