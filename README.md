# Ear Lab 1.0 — guia de uso e publicação

Aplicativo pessoal de percepção musical em português brasileiro, escrito do zero em HTML/CSS/JavaScript. Sem biblioteca externa, servidor de aplicação, conta, anúncios, assinatura ou API paga. O áudio é sintetizado no navegador; nenhum arquivo de música comercial é usado. Os dados são armazenados no localStorage do navegador, não enviados a um servidor. O código e o nome são próprios do projeto, não do Pitch Trainer.

## Começar agora

A versão `Ear-Lab.html` (distribuída separadamente) contém HTML, CSS e JavaScript em um único arquivo. Abra em navegador convencional (Chrome no computador, por exemplo), clique em Ouvir para ativar o áudio. O visualizador de anexos do ChatGPT pode não executar JavaScript. No Android, a maneira confiável de usar e instalar é publicar a PWA em HTTPS. A versão avulsa não tem service worker, instalação ou garantia de acesso ao microfone e persistência em file://. O histórico da versão avulsa não passa automaticamente para o site: exporte e importe o JSON.

## Publicar gratuitamente (GitHub Pages)

1. Descompacte Ear-Lab-codigo-fonte.zip. Entre em https://github.com/ e crie um repositório **público** chamado `ear-lab` (a modalidade gratuita de GitHub Pages exige repositório público).
2. Na raiz do repositório, envie os arquivos `index.html`, `style.css`, `core.js`, `app.js`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`. Não é necessário instalar Node, npm ou build. README.md e testes são opcionais; não envie backups de progresso.
3. Em Settings → Pages → Build and deployment, selecione Deploy from a branch, branch `main`, pasta `/ (root)`, Save.
4. Aguarde o endereço que o GitHub exibir em Settings → Pages. Abra-o via HTTPS e habilite Enforce HTTPS se disponível. A URL normalmente segue `https://SEU-USUARIO.github.io/ear-lab/` (exemplo, não URL publicada).
5. No Chrome Android, abra o site → menu ⋮ → Instalar aplicativo ou Adicionar à tela inicial, conforme a versão. Se aparecer o botão Instalar do próprio app, também pode usá-lo. No desktop, use a opção de instalação do Chrome/Edge quando disponível. Abra o app uma vez conectado, depois verifique o funcionamento offline.
6. Para afinação, permita microfone no site. Use fones e ambiente silencioso. Não é necessário criar conta no Ear Lab. O GitHub é necessário só para publicar.

Documentação: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site ; https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https ; https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia

## Executar localmente no computador

Na pasta descompactada: `python -m http.server 8000`. Abra `http://localhost:8000/`. Localhost é considerado contexto seguro por navegadores compatíveis; permissões continuam necessárias. Não use o IP da máquina no celular como substituto de HTTPS para microfone/PWA. Para interromper, Ctrl+C.

## Treino recomendado

- Dia 1: diagnóstico de 42 questões antes de ouvir exemplos ou notas externas. Doze questões de notas, seis em cada um dos outros cinco módulos de identificação. O teste não corrige durante sua execução e não altera níveis. Ele não mede voz, ritmo e memória; acompanhe-os em sessões separadas.
- Dias 2–14: 15 minutos por dia. O modo diário alterna quatro habilidades conforme o dia, quatro questões por bloco. O algoritmo escolhe itens dentro do nível, favorecendo itens com menor precisão e revisão vencida. A prática livre permite escolher nível e conteúdo, mas não altera o nível adaptativo.
- A cada 14 dias: novo diagnóstico, antes da prática musical. Use volume, ambiente e fones semelhantes; não use instrumento para descobrir respostas. A seleção de classes de notas e categorias permanece constante, mas ordem, alturas e alguns contextos variam. Não é uma medida psicométrica validada.
- A cada semana: tente tirar uma linha de baixo, melodia ou progressão de uma música real de sua escolha usando instrumento externo. Compare gravação e execução. Esta tarefa de transferência é manual, não automatizada pelo aplicativo.
- A cada 8 semanas: avalie a evolução nos testes e na transferência. 15 minutos/dia por 8 semanas = 14 horas totais; parte disso é treino de notas, portanto dose menor que protocolos dedicados a ouvido absoluto.

## Laboratórios

| Módulo | Conteúdo | Progressão |
|---|---|---|
| Notas | 12 classes cromáticas, três oitavas, referência opcional | 3, 5, 7, 9, 12 classes |
| Intervalos | Uníssono até oitava, ascendente, descendente, simultâneo | 3, 5, 8, 11, 13 categorias |
| Ouvido funcional | Sete graus, cadência I–IV–V–I em tonalidades variadas | 3 a 7 graus |
| Acordes | 11 qualidades, incluindo tríades, sus e tétrades | 2 a 11 tipos, inversões a partir do nível 3 |
| Progressões | Oito padrões incluindo ii–V–I e blues de 12 compassos | 2 a 8 padrões |
| Escalas | 14 escalas/modos | 2 a 14 tipos |
| Memória | Reprodução por teclas com primeira nota fornecida | 3 a 7 notas |
| Ritmo | Reprodução de ataques por toque, tempo em ms | padrões e BPM progressivos |
| Voz | Detecção monofônica, erro em cents, alvo sustentado | tolerância 35, 30, 25, 20, 15 cents |

Cinco timbres sintéticos: piano, guitarra, baixo, sintetizador, seno. São aproximações por síntese aditiva, não amostras realistas de instrumentos. O motor usa temperamento igual, Lá4 = 440 Hz. O detector vocal usa correlação normalizada, limiar de energia e interpolação do pico; não identifica acordes ou voz sobre acompanhamento. O ritmo mede intervalos relativos ao primeiro toque, não sincronização absoluta com metrônomo. O tempo de sessão é tempo decorrido, inclusive pausas/segundo plano; não equivale necessariamente a tempo ativo.

## Adaptação e métricas

- Peso de cada item = 1 + 4 × (1 − (acertos+1)/(tentativas+2)) + 3 se revisão vencida. Sorteio ponderado, não modelo de IA. Itens ainda não vencidos podem aparecer. Erro agenda revisão em 5 minutos; sequências corretas agendam 1, 3, 7, 14 ou 30 dias. Não há notificações de revisão.
- Para módulos de identificação, cada item do conjunto atual precisa de quatro tentativas, precisão acumulada mínima de 80% e dois acertos consecutivos antes de avançar. Nos outros módulos, sete acertos nas oito últimas tentativas adaptativas do nível. São heurísticas originais, não parâmetros clinicamente ou pedagogicamente validados.
- O dashboard mostra precisão agregada de prática (mistura dificuldades e não é diretamente comparável ao longo do tempo), minutos dos últimos sete dias, nível por habilidade, matriz 12×12 de confusão, diagnósticos e conquistas. Registros brutos incluem tempo de resposta após áudio, timbre e resultado; podem ser exportados como JSON.
- A avaliação sem feedback usa as categorias de nível máximo. Evita notas de referência externas, mas não exclui estratégias internas de ouvido relativo. Não diagnostica ouvido absoluto ou qualquer condição clínica.

## Dados, privacidade e backup

Em Configurações → Exportar JSON, salve periodicamente o histórico. Para migrar, use Importar JSON no novo dispositivo. Isso substitui o histórico atual: exporte antes. Não há sincronização automática. Limpeza de dados do navegador pode apagar o progresso. Não publique o backup em repositório público. O microfone é processado localmente e desligado ao finalizar ou sair do exercício; nenhum áudio é gravado pelo app.

## Testes executados e pendências

- `node test-core.cjs`: sete grupos de testes, incluindo 4.500 perguntas geradas (9 × 5 × 100), fórmulas de frequência, intervalos, acordes, escalas, separação de oitavas em testes, detecção de sinais sintéticos de 80 a 880 Hz a 44,1 e 48 kHz, ritmo e regras adaptativas. Todos passaram.
- `python test-interface.py`: teste isolado em Chromium com DOM e armazenamento simulado, sem navegação de rede. Exercícios com áudio agendado, feedback, gravação de dados simulada, dashboard, avaliação sem feedback, melodia, ritmo, preferências e nove lições passaram sem erros JavaScript detectados. Requer Playwright e Chromium instalado; altere o caminho do executável se necessário. Não é teste acústico de saída de som.
- A política do navegador gerenciado bloqueou navegação HTTP/file e microfone real; não foi possível verificar instalação PWA, cache offline, permissões reais, persistência após reload em origem real, nem desempenho no Android. Após publicação, valide: áudio audível, instalar, reabrir offline, microfone com voz e notas conhecidas, persistência após fechar/reabrir, exportação/importação, um diagnóstico inteiro, tempo diário e execução em desktop/celular.
- Não houve ensaio educacional em usuários; os testes verificam lógica do software, não a eficácia em desenvolver habilidades. Não foi inspecionado código, assinatura ou execução interna do Pitch Trainer.

## Referências de pesquisa e benchmarks

- Pitch Trainer: https://www.trypitchtrainer.app/ ; https://apps.apple.com/us/app/pitch-trainer-ear-training/id6758199236 ; https://play.google.com/store/apps/details?id=com.eartraining.pitchtrainer — cinco módulos, lições curtas, treino adaptativo, estatísticas; referência funcional, não cópia.
- Complete Ear Trainer: https://completeeartrainer.com/ — progressão por domínio.
- Functional Ear Trainer: https://www.miles.be/ — percepção de graus e contexto tonal como referência de desenho.
- EarMaster: https://www.earmaster.com/component/content/article/earmaster-for-all-musicians.html?Itemid=114&catid=8 — memória melódica, canto e ritmo.
- ToneGym: https://www.tonegym.co/ — hábito diário e exercícios.
- Wong et al. (2025). Learning fast and accurate absolute pitch judgment in adulthood. Psychonomic Bulletin & Review. https://doi.org/10.3758/s13423-024-02620-2 — 12 músicos adultos, 8 semanas, dois chegaram a domínio rápido e preciso das 12 classes; grande variação individual. Inspira acréscimo gradual, oitavas variadas, avaliação separada. Não reproduzimos todo o protocolo experimental.
- Wong et al. (2020). Is it impossible to acquire absolute pitch in adulthood? https://pubmed.ncbi.nlm.nih.gov/31686378/ — 6/43 chegaram a 90% ou mais nas 12 classes; 12–40 horas de treinamento. Não é garantia individual.
- Van Hedger et al. (2019). Absolute pitch can be learned by some adults. https://doi.org/10.1371/journal.pone.0223047 — parte dos adultos alcançou desempenho elevado, maioria com ganhos modestos.
- Cepeda et al. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. https://doi.org/10.1037/0033-2909.132.3.354 — evidência geral de prática distribuída, não valida o algoritmo musical.
- Roediger et al. (2021). Practicing Retrieval Facilitates Learning. https://doi.org/10.1146/annurev-psych-010419-051019 — recuperação ativa como princípio geral; aplicação musical é extrapolação.
- Estudo de treino auditivo em adultos com perda auditiva (2017), https://pubmed.ncbi.nlm.nih.gov/28787475/ — não encontrou benefício de espaçamento sobre treino concentrado naquele contexto, razão para não extrapolar sem validação.
- Web Audio API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API — síntese sonora local.

## Arquitetura

`core.js` = teoria, geração, detector de altura, avaliação e adaptação; `app.js` = UI, áudio, microfone, persistência; `style.css` = tema responsivo; `sw.js` = cache estático; manifesto e ícones = instalação. Para publicar uma atualização, incremente o identificador CACHE em sw.js. O aplicativo não precisa de React, Tone.js ou Pitchy; preferiu-se dependência zero em vez da arquitetura inicial sugerida. Dados pessoais não devem ir no código ou em backups publicados.

## Versão 2.0 (10/12/2026)

- Visual claro em azul (estilo Apple), modo escuro automático e ícones novos.
- Exercícios em uma tela só: pergunta e botão de ouvir no centro; respostas e "Continuar" no mesmo lugar, perto do polegar. O som toca sozinho em cada questão (pode desligar em Configurações; na avaliação nunca toca sozinho). Acerto avança sozinho; no erro, o app espera você comparar.
- Animações: troca de questão deslizando (View Transitions), abertura animada de cada bloco/lição (text scramble) e borda iluminada nos cards (spotlight). Respeitam "reduzir movimento" do sistema.
- Teclado no computador: espaço = ouvir, 1–9 = responder, Enter = continuar.
- Correção: o contador de questões não avançava (adaptativo não terminava em 12, avaliação repetia a 1ª questão, treino diário não trocava de bloco).
- Service worker busca a versão nova quando há internet; offline usa o cache.
