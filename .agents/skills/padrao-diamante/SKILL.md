---
name: padrao-diamante
description: Diretrizes de Auditoria e Otimização para Design Web de Elite (Awwwards/CSSDA), SEO Semântico e Indexação por Motores de Busca e Modelos de IA.
---

# Padrão Diamante: Diretrizes de Elite para Design, SEO e Indexação de IA

Esta skill define o conjunto de critérios técnicos e estéticos exigidos para que os artefatos do ecossistema atinjam nota 8.0+ ("Website of the Day" / "Special Kudos") nas rubricas internacionais, garantindo ao mesmo tempo legibilidade ideal para buscadores tradicionais (Google) e inteligências artificiais (Perplexity, ChatGPT, Gemini, Claude crawlers).

---

## 🎨 1. UI & Visual Craft (Estética de Elite)

- **Escala Tipográfica via Tokens**: Sempre defina e reutilize fontes consistentes via variáveis CSS no `:root`.
- **Paleta Restrita e Limpa**: Evite poluição visual com múltiplas cores competitivas. Defina uma única cor de destaque (ex: dourado/amarelo `--gold` ou verde-selva `--gr`) e cores neutras escuras para o fundo.
- **Espaçamento Rítmico**: Utilize paddings e margens múltiplos de 4px ou 8px para consistência visual.
- **Hover & Focus**: Todos os elementos interativos (links, chips, botões, células) devem ter transições suaves (`transition: all 0.2s;`) e feedbacks claros ao interagir.

---

## 🧭 2. UX & Acessibilidade

- **Performance de Fontes**: NUNCA utilize `@import` para carregar fontes externas no CSS. Mova as fontes para tags `<link rel="preconnect">` e `<link rel="stylesheet">` no `<head>` do HTML.
- **Tabelas Semânticas**: Toda tabela de dados densos deve ter estrutura explícita `<thead>` e `<tbody>`.
- **Acessibilidade ARIA**: Elementos interativos não-nativos devem possuir atributos ARIA apropriados (ex: `aria-pressed`, `aria-expanded`).
- **Scroll Mobile Confinado**: Em tabelas ou matrizes largas, utilize contêineres `.table-scroll` com `overflow-x: auto;` e `-webkit-overflow-scrolling: touch`. Mantenha a primeira coluna fixa via `position: sticky; left: 0` para preservar contexto.
- **Mensagem de Estado Vazio**: Buscas e filtros em tempo real devem exibir feedback claro ("Nenhum resultado encontrado para '...'") em vez de renderizar uma tela vazia ou quebrada.

---

## 💡 3. Inovação & Assinatura de Interação

- **Matrizes e Gráficos Cruzados**: Transforme listas longas ou tabelas em matrizes de dados interativas que mostram correlações.
- **Navegação Inteligente**: Adicione interações de foco dinâmico, como clicar em uma célula para rolar suavemente (`scrollIntoView({ behavior: 'smooth' })`) com efeitos temporários de realce visual (animações `@keyframes glow`).

---

## 🔍 4. SEO e Indexação de IA (AI-Friendly Crawler Optimization)

Para facilitar a digestão e indexação do conteúdo por ferramentas de busca e crawlers de IA:

### A. Tags Semânticas HTML5 estruturadas
- Utilize apenas uma tag `<h1>` descritiva por página.
- Utilize `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>` para delimitar escopo.
- Estruture metadados Open Graph (OG) e Twitter Cards completos.

### B. Structured Data JSON-LD (Essencial para Google & IA Rich Cards)
Insira metadados estruturados em formato JSON-LD para categorizar dados no grafo do buscador:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Nome do Projeto",
  "url": "https://url-do-projeto.app",
  "description": "Descrição detalhada para indexação",
  "creator": {
    "@type": "Organization",
    "name": "Nome da Organização",
    "url": "https://url-do-criador.com"
  }
}
</script>
```

### C. Descrição de Propósito e Resumo de IA (AI Anchor Summary)
Insira uma seção colapsável de sumário ou metadados descritivos na "dobra" da página (acima da listagem detalhada). Isso ajuda os LLMs de busca a lerem rapidamente o resumo do contexto e o propósito editorial antes de indexar os elementos filhos.
