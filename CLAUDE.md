# LearnFlow — contexto

Tutora de IA que muda a representação quando o aluno não entende (ver
`README.md`). Frontend num único `index.html` (zero build), proxy serverless
em `api/`, testes em `tests/` (`npm test`).

- Não altere a lógica do tutor/fallback de IA sem pedido explícito.
- README bilíngue: `README.md` (EN) e `README.pt-BR.md` — mantenha os dois
  em sincronia. A UI é multilíngue (8 idiomas, pt-BR padrão — audiência
  local primeiro).
- Identidade: caminho com nós (mudar de representação = mudar de rota)
  sobre verde-escuro sólido (`logo.svg`); Fraunces + Atkinson Hyperlegible;
  esmeralda/ciano/âmbar sólidos, sem gradiente.

# Regras de design
- Nada de gradiente roxo/azul genérico; use cores sólidas com contraste de verdade.
- Nada de fonte padrão sem graça; escolha uma fonte com personalidade pros títulos.
- Nada de hero centralizado com título genérico; layout assimétrico, texto à esquerda.
- Nada de emoji como ícone; use formas, linhas ou SVG simples.
- Nada de cards todos iguais em fileira; varie tamanhos e espaçamentos.
