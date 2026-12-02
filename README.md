# Site de exemplo · Pais e Cuidadores são Construtores de Cérebros

Protótipo do site do programa de parentalidade positiva do CAEN/UFC, inspirado no ParentData (conteúdo para famílias) e no The Human Project (parceiros e impacto).

## Como abrir

Abra `index.html` no navegador, ou sirva a pasta:

```
python -m http.server 8765
```

e acesse http://localhost:8765. A página de parceiros fica em `#parceiros`.

## O que tem

Um arquivo, quatro páginas (trocadas pelo `#` do endereço):

- `#inicio`: apresentação, os dois módulos (Gestação e Primeira infância), como funciona (componentes Progresso e Card de encontro), números com fonte, citação, quem apoia e perguntas frequentes.
- `#sobre`: para quem, onde e como, teoria da mudança, os encontros dos dois módulos, linha do tempo curva (2020 a 2026, com os 9 grupos) e equipe.
- `#projetos`: os dois projetos em destaque (Gestação e Primeira infância).
- `#pesquisa`: estudos do CAEN/UFC, com os textos integrais em PDF (pasta `artigos/`), que abrem num leitor dentro do site ou em outra aba; projetos de pesquisa e materiais. Os PDFs vêm do modelo LaTeX em `textos-academicos`.
- `#parceiros`: IPREDE como parceiro institucional, universidades, fomento e territórios.
- `#entrar`, `#participante`, `#questionario` e `#equipe`: **demonstração** da área restrita. O participante entra com código e senha, vê os questionários e responde um por tela (com áudio). A equipe entra com e-mail e código e abre direto no painel de acompanhamento (o mesmo aprovado, com filtros de módulo, ano, território, grupo e momento da coleta). Depois vêm resumo, presença, coleta (com escores calculados), dados e permissões. Nada é enviado nem salvo: os dados ficam só na memória do navegador. As perguntas são as dos instrumentos da equipe (`dados.js`, gerado do dicionário de variáveis no repositório privado questionarios-teste).

O visual segue o design system do Figma: as variáveis CSS têm os mesmos nomes das variáveis do Figma (`--cor-bg-canvas`, `--espaco-4`, `--raio-lg`...), os estilos de texto são as classes `.t-*` e os componentes são `.botao`, `.tag`, `.card`, `.encontro`, `.passo`, `.aviso` e `.campo`. Tema único, claro, como no design system.

## Pendências (marcadas no site como "a confirmar")

- Número de famílias atendidas e lista de CRAS.
- Depoimentos de famílias (com autorização).
- Resumo dos achados da tese (2025) e do TCC de Samira Melo (2025).
- E-mail de contato, redes sociais, política de privacidade (LGPD).
- Gratuidade para as famílias.
- Logotipos oficiais dos parceiros e secretarias municipais parceiras.
- Os formulários ainda não enviam: falta ligar a um serviço (e-mail, planilha ou WhatsApp).

## Fontes do conteúdo

Glossário e Relatos do projeto, dissertação de Camila Guedes Corrêa (2023) e títulos dos trabalhos do CAEN/UFC.
