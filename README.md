# Site demonstrativo — VN Bueno Site Factory

Estrutura gerada localmente para Academia. Não representa uma página oficial da empresa.

## Arquivos
- index.html — página responsiva pronta
- styles.css — tema com variáveis CSS
- script.js — menu acessível e ano do rodapé
- site.config.json — dados empresariais VERIFICADOS; null indica ausência
- BRIEFING.md — contexto e lacunas
- DADOS_EMPRESA.md e ESCOPO_SITE.md — dados e requisitos
- MODELO_SEGMENTO.md, DESIGN_SYSTEM.md, SEO.md e SEGURANCA.md — base reutilizável
- PROMPT_CLAUDE.md e PROMPT_CODEX.md — instruções para adaptar a marca
- CHECKLIST.md — aprovação e publicação responsável

## Testar
Abra index.html diretamente no navegador. Para testar com servidor HTTP local:

python3 -m http.server 8080

Acesse http://localhost:8080. Não há dependências npm nem chamadas de API obrigatórias.

## Antes de publicar
Revise os campos pendentes no site.config.json e no CHECKLIST.md.
Não atribua dados não verificados à empresa. Substitua apenas conteúdos confirmados e obtenha autorização para representar a marca.
