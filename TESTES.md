# Leitor Universal — Testes da versão funcional 1

Data: 25/12/2026

## Como foi testado

- Arquivos de teste reais gerados na máquina: DOCX e XLSX criados por script (python-docx e openpyxl), PPTX criado por script (python-pptx, com slide de texto e slide com imagem), PDF/ODT/DOC convertidos do DOCX pelo LibreOffice, ODS/XLS convertidos do XLSX pelo LibreOffice, ODP/PPT convertidos do PPTX pelo LibreOffice, EPUB montado no formato padrão (2 capítulos), ZIP com 3 arquivos dentro, PNG/JPG gerados, MP3/MP4 gerados com ffmpeg, TXT/MD/JSON/XML/HTML/CSV/RTF escritos à mão, PDF protegido com senha (pikepdf) e arquivos corrompidos de propósito (PDF e DOCX quebrados).
- Cada arquivo foi aberto no leitor em Chromium headless (Playwright), tela de celular 412×915, pelo mesmo caminho do botão "Abrir documento" (input de arquivo). O teste conferiu o texto/elemento renderizado na tela de leitura e capturou erros de console.
- Resultado: **28 de 28 verificações passaram**, sem erro de console. Conferências extras também passaram: valores e troca de aba na planilha, zoom do PDF aumentando a página, senha do PDF cancelada mostrando aviso, segundo slide do PPTX, segundo capítulo do EPUB, abrir arquivo de dentro do ZIP e voltar para a lista do ZIP.
- `localStorage` conferido vazio depois dos testes: nenhum documento nem histórico salvo, como pedido.
- Capturas da tela inicial e da leitura de PDF conferidas visualmente: visual retrô e fundo vivo preservados, tela inicial só com o essencial.

## Formato por formato

| Formato | Resultado | Observação |
|---|---|---|
| PDF | ✅ Abre | Páginas renderizadas em canvas, zoom com botões, contador de páginas |
| PDF com senha | ✅ Abre com a senha | Pede a senha; cancelando, mostra aviso claro e não trava |
| DOCX | ✅ Abre | Texto, títulos e tabela; formatação aproximada (ver limitações) |
| XLSX | ✅ Abre | Abas clicáveis, valores conferidos (Estoque/Resumo) |
| XLS (antigo) | ✅ Abre | A biblioteca de planilha lê o formato binário antigo |
| ODS | ✅ Abre | Abas e valores |
| CSV | ✅ Abre | Vira tabela; separador ; ou , |
| PPTX | ✅ Abre | Slides com texto e imagem; layout simplificado (ver limitações) |
| ODT | ✅ Abre | Título, parágrafos e tabela |
| ODP | ✅ Abre | Slides com texto e imagem |
| EPUB | ✅ Abre | Capítulos na ordem do livro |
| ZIP | ✅ Abre | Lista o conteúdo, abre arquivo interno e volta |
| RTF | ✅ Abre | Extração de texto com parágrafos |
| TXT / MD / JSON / XML / HTML | ✅ Abre | MD com títulos/negrito/lista; JSON formatado; HTML sanitizado (script removido) |
| PNG / JPG | ✅ Abre | Toque amplia/reduz |
| MP3 | ✅ Abre | Reprodutor de áudio |
| MP4 | ✅ Abre | Reprodutor de vídeo |
| DOC (antigo) | ⚠️ Não abre, avisa | Mensagem clara pedindo DOCX; não trava |
| PPT (antigo) | ⚠️ Não abre, avisa | Mensagem clara pedindo PPTX; não trava |
| PDF corrompido | ⚠️ Não abre, avisa | Mensagem clara com detalhe técnico; não trava |
| DOCX corrompido | ⚠️ Não abre, avisa | Mensagem clara com detalhe técnico; não trava |

## Limitações reais (honestidade)

- **Não é "100% sem erros" para qualquer arquivo do mundo.** É 100% nos arquivos de teste acima. Arquivo real pode vir com recurso que o leitor simplifica ou não alcança; nesses casos ele mostra o que consegue ou avisa, sem travar.
- **PPTX/ODP:** mostra texto e imagens de cada slide, mas não reproduz o layout exato (posição dos elementos, fundos, animações, gráficos e tabelas de slide ficam de fora ou simplificados).
- **DOCX/ODT:** leitura semântica (títulos, parágrafos, listas, tabelas, imagens). Fonte, espaçamento e paginação originais não são reproduzidos fielmente.
- **Planilhas:** mostra valores; não recalcula fórmula, não mostra gráfico nem formatação de célula. Mostra até 500 linhas e 40 colunas por aba, avisando quando corta.
- **PDF:** páginas como imagem renderizada; sem busca de texto nem seleção de texto nesta versão. PDF muito grande (centenas de páginas) pode demorar e pesar na memória do celular, porque renderiza página por página.
- **EPUB:** mostra até 60 capítulos; livro com DRM (proteção de loja) não abre.
- **Imagem HEIC/TIFF e vídeo MKV/AVI:** dependem do navegador/aparelho; quando não suporta, mostra aviso. JPG/PNG/MP3/MP4 testados funcionam.
- **RAR/7Z/TAR:** ainda não abre; mostra aviso. ZIP funciona.
- **DOC/PPT antigos (antes de 2007):** não abre; mostra aviso pedindo o formato atual. XLS antigo abre.
- **Arquivo com senha** fora PDF (ZIP/Office protegidos): ainda não pede senha; mostra aviso de erro.
- **Abrir pelo "Abrir com"** do WhatsApp/e-mail ainda não existe: isso depende do aplicativo Android (APK) com os tipos de arquivo declarados, etapa seguinte. Hoje abre pelo botão "Abrir documento".
- **Offline:** as bibliotecas estão locais em `lib/` (PDF.js, Mammoth, SheetJS, JSZip), sem CDN em tempo de execução. O conjunto pesa cerca de 3 MB.

## Arquivos

- `index.html` — leitor funcional (visual retrô do protótipo preservado)
- `lib/pdf.min.js`, `lib/pdf.worker.min.js` — PDF.js 3.11.174
- `lib/mammoth.browser.min.js` — Mammoth 1.8.0
- `lib/xlsx.full.min.js` — SheetJS 0.18.5
- `lib/jszip.min.js` — JSZip 3.10.1
- `TESTES.md` — este registro
