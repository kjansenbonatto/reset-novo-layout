# Atualizações de 22/12/2026 — pra levar pro app original

Pedido da Kamila em 22/12/2026: guardar esta lista pra quando for fazer no app original.
Tudo abaixo foi feito e aprovado no layout novo (repo kjansenbonatto/reset-novo-layout, link ?v=48).
App original (kjansenbonatto.github.io) intocado. Não migrar durante o teste da Play Store.

## Os dois links (confusão da noite de 22/12/2026)
- Versão do app / original, a das testadoras e a que ela quer usar por enquanto: https://kjansenbonatto.github.io/
- Versão de teste / layout novo aprovado ("tá maravilhoso", deixar bem visível pra quando ela precisar): https://kjansenbonatto.github.io/reset-novo-layout/?v=48
- Como os dois moram no mesmo endereço, clicar no link de teste no celular dela abriu a versão nova dentro do aplicativo instalado — ela achou que o app tinha mudado. Não mudou: o ícone abre o original; só quem clica no link de teste cai na versão nova. Quando ela pedir "manda o link", confirmar qual dos dois (ou mandar rotulado), pra não repetir a confusão.

## App Reset — layout novo
- Roda da Vida refeita: nomes legíveis por fora, notas nas fatias, lista das áreas da menor pra maior, sem apontar qual é a pior, centro limpo (sem "Minha roda"), texto "Observando essas notas, qual área tu escolhe?...".
- Tela inicial nova: carinhas "Como tu tá se sentindo hoje?" (5 faces, registro rápido do dia, não abre o diário), conteúdos gratuitos (Desacelera, Resetando, Aula pra ti), banner da Comunidade Emocionadas e Aulas da Comunidade rolando na horizontal com cadeados.
- Prática com todos os exercícios (+ Meu Reset Diário se tiver acesso); Comunidade abrindo as aulas do Kiwify (não o grupo).
- Desacelera sem a escrita (escrita só no Resetando). Carta para o Futuro ficou no Desacelera por enquanto.
- Coisas do app original trazidas pro novo: aceite de privacidade ("Li e concordo"), aviso de crise (CVV 188 / SAMU 192), login salvo, sair da conta e pedir exclusão dos dados, ajuste Android.
- Login com Google (Firebase, projeto reset-emocional, conta dela): "Entrar com Google" + "Explorar primeiro". Quem entra com Google fica registrado em `interessadas`; quem tá em `acessos` vê tudo liberado (Meu Reset Diário, Roda da Vida, Aulas). Cadeado abre convite pra comunidade, não pede código.
- Aula pra ti: "Eu disse sim. Mas eu queria ter dito não" (YouTube não listado Zp0boi4l4nY), trechos aprox. 0:40–6:50, 11:50–17:20, 22:30–28:00 em sequência, botões de velocidade 1x/1,5x/2x, convite pra comunidade no fim. Conferir tempos quando as legendas do YouTube saírem.
- Correção da tela vazando pro lado no celular (overflow-x travado).
- Banner da comunidade aponta pra página nova: https://kjansenbonatto.github.io/reset-novo-layout/comunidade.html

## Pendências antes de migrar pro original
- Diário ainda identifica pelo código antigo na planilha; decidir identificação por e-mail.
- Automação de compra (InfinitePay/Kiwify) pra liberar acesso sem adicionar e-mail na mão — por enquanto a Ema adiciona quando a Kamila pede.
- Documentação do login Google: ~/workspace/app-reset-layout/documentacao-login-google-firebase.pdf

## Páginas (feitas hoje, fora do app)
- Página nova da Comunidade Emocionadas publicada (três planos, trilha dos próximos meses, sem bônus de sessão).
- Página de atendimentos no link curto https://kjansenbonatto.github.io/paginakb/ (bio do Instagram), link da comunidade atualizado.
- Arte da comunidade guardada pra capa de destaque: ~/workspace/comunidade-2027/banner-comunidade-mockup.png

## Comunidade e conteúdo (hoje)
- Card da aula recap 28/12 aprovado, no Drive "Trilha da comunidade".
- Esboço da recap refeito com a ponte: app pra todas em janeiro, temas dos próximos meses, enquete seg 14h ou qua 17h. Não vender a trilha, mostrar o que esperar.
- Davianny 28/12 às 18h (agenda e Zoom ajustados).
- Teste "Quem tu vira nas tuas relações?" refeito com os temas certos; plano de lançamento em PDF aguardando aprovação.
- Roteiros jan–mar/2027 e mensagens jan–mar/2027 guardados.

## Contas (hoje)
- GitHub conectado e conferido (4 repos). Firebase criado na conta dela.

## Play Store — o que mais precisa (levantado 22/12/2026 a pedido dela)
- Teste fechado: 12 testadoras por 14 dias contínuos (começou 16/12, fecha ~30/12). Depois, pedir acesso à produção no Play Console respondendo o questionário do Google.
- Login com Google dentro do app Android: testar o entrar com Google dentro do aplicativo baixado da loja (não só no navegador) — pode precisar registrar a assinatura do app no Firebase.
- Exclusão de conta: como agora tem login, o Google exige caminho pra excluir a conta dentro do app E uma página pública de exclusão. A seção Conta já tem pedir exclusão; página pública pronta 22/12/2026: https://kjansenbonatto.github.io/reset-novo-layout/exclusao.html
- Política de privacidade pública e atualizada (login Google, e-mail das interessadas, registros emocionais) — a atual é do app original, revisar antes de publicar a versão nova.
- Formulário de segurança de dados (Data Safety) no Play Console: declarar e-mail, nome e registros que o app coleta.
- Ficha da loja: descrição, prints das telas novas, ícone, classificação etária, declaração de anúncios (não tem) e de app de saúde/bem-estar se o Google pedir.
- Aviso de crise CVV 188/SAMU 192 já está no app — manter, é importante pra app emocional.
- Não vender nada dentro do app: o acesso completo continua vindo de fora (comunidade/Kiwify), sem botão de compra dentro do aplicativo — isso evita a taxa e as regras de pagamento do Google.
- Antes de enviar a versão nova: testar no celular dela o fluxo inteiro (explorar, entrar com Google, liberada e não liberada, aula, roda, registro).
- Proteção contra cópia (preocupação dela 22/12/2026): hoje o código está em repositório público e qualquer pessoa com o link acessa/vê. Antes de publicar na Play Store: mover pra hospedagem fechada (só o app acessa), restringir chaves/login Google aos endereços do app. Dados e acessos já protegidos no Firebase. Cópia da casca não copia ela/comunidade/aulas ao vivo.
- Alerta do GitHub por e-mail em 22/12/2026 (17h08): "Google API Key" detectada no `index.html` do `reset-novo-layout`. É a chave web do Firebase, que por desenho fica dentro do app/página — não é senha e não apagar/trocar às cegas, senão o login quebra. O cuidado certo, junto da migração: no Google Cloud, restringir essa chave aos endereços do app (HTTP referrer) e só às APIs do Firebase que ela usa, e fechar o alerta no GitHub como chave pública restrita.
- Botão voltar do telefone (anotado 22/12/2026 noite, não fazer agora): hoje ele volta tudo/sai; precisa voltar só uma página/ação anterior dentro do aplicativo. O "voltar" de cima da tela funciona; o do aparelho é que tem que arrumar (histórico interno de telas).

## Adição 25/12/2026 — teste dentro do app (só layout novo)
- Aprovado pela Kamila em 25/12/2026: teste “Quem tu vira nas tuas relações?” dentro do app, SOMENTE na versão de teste/layout novo, porque na migração ela vai copiar tudo que estiver nela. App original e testadoras intocados.
- Card gratuito na tela inicial, junto dos conteúdos gratuitos (sem login, sem cadeado): “Quem tu vira nas tuas relações? — 6 cenas do dia a dia pra tu te reconhecer”.
- Tela interna do teste: abertura, 6 cenas uma por vez com 4 alternativas, progresso, voltar uma etapa por vez (botão da tela e voltar do telefone), resultado só do tema dela (empate pelo primeiro tema jan–jun), aviso “não é diagnóstico”, convite claro da Comunidade Emocionadas paga (a partir de R$ 39,90/mês, botão pra página da comunidade) e botão de refazer. Resultado guardado só no aparelho, nada em servidor.
- Em janeiro ela vai dizer pras mulheres da comunidade baixarem o app pra fazer o teste lá dentro; lançamento pra fora continua precisando do link na bio.
- Plano de lançamento do teste aprovado em 25/12/2026 (11–17/01/2027, stories em 3 dias).
- Ajuste 25/12/2026: botão “Quero entrar na comunidade” do final do teste leva direto pra seção de valores/planos (comunidade.html#planos), pra quem acabou de fazer o teste não cair na página longa de explicação. Banner da tela inicial continua pra página da comunidade como estava.
- Ajuste 25/12/2026 (página curta): criada `entrar.html` no layout novo — página curtinha de entrada na comunidade (título, uma frase, 3 planos com botão “Quero esse” pros links InfinitePay, rodapé @eukamilabonatto, nada mais). Motivo: sem planos/pagamento dentro do app (risco Play Store) e sem cair na página longa de explicação. Botão “Quero entrar na comunidade” do final do teste passa a apontar pra `entrar.html`; banner da tela inicial continua como estava.

## Adição 25/12/2026 — ferramenta de emoções dentro do app (só layout novo)
- Aprovado pela Kamila em 25/12/2026: ferramenta “O que tu tá sentindo?” dentro do app, SOMENTE na versão de teste/layout novo. App original e testadoras intocados.
- Objetivo: quando a mulher não sabe o que tá sentindo, ajudar ela a colocar em palavras normais. Base: Emocionário (definição), Daniel Goleman (estrutura/autoconsciência) e roda das emoções que ela mandou (mapa). Correção dela: nunca supor causa (raiva não é automaticamente limite ultrapassado) — a ferramenta pergunta contexto antes de interpretar.
- Card gratuito novo na tela inicial, junto dos conteúdos gratuitos, depois do teste das relações e antes do banner da comunidade: “O que tu tá sentindo?”.
- Fluxo: 1) palavras dela em cartões de 2 colunas nas cores da marca — Cansada, Esgotada, Frustrada, Me cobrando, Precisando de aprovação, Me comparando, Pesada, Cabeça que não para, Vazia, Não dou conta, Culpada, Ansiosa, Tô assim, Não sei (palavras novas vieram de comentários de perfis do nicho: Jaque, Ana Vidal, Lia Takemoto). 2) pergunta de contexto com opções. 3) resultado “Pode ser...” com emoção provável, definição e fonte em bloco oliva, pergunta prática, “Faz sentido 🧡” / “Não é isso”. 4) “Registrado 🧡” com a frase do Goleman.
- Registro guardado só no aparelho (localStorage `re-emocoes-registros`: palavra, resposta, emoção confirmada, data). Com acesso completo, oferece guardar no Meu Reset Diário; sem acesso, convite curto pra comunidade apontando pra `entrar.html`, sem bloquear o uso gratuito.
- Tema claro e escuro, voltar do telefone volta uma etapa por vez, sem rolagem lateral.
- Base da pesquisa salva em `ferramenta-emocoes-base.md` e `ferramenta-emocoes-palavras-instagram.md` (não publicados no app).
- Correção 25/12/2026 (?v=57): card “O que tu tá sentindo?” conferido na tela inicial publicada — fica em Conteúdos gratuitos, depois do card do teste das relações e antes do banner da comunidade, visível pra visitante sem login. Ferramenta ligada ao registro: ao tocar “Guardar no Meu Reset Diário”, o registro abre direto na lista de emoções com a emoção confirmada já marcada (tristeza, ansiedade, culpa, vergonha, inveja, tédio conforme a palavra/resposta) e aviso do que foi guardado; emoções sem equivalente na lista (frustração, desalento, confusão, insegurança) não forçam marcação — a palavra+emoção ficam guardadas no registro e ela escolhe a mais perto. Lista continua aparecendo pra trocar. Ícones de Medo/Inveja/Tédio trocados (😰/👀/😴) porque os antigos viravam quadradinho vazio no computador.
- Ligação emoção→necessidade 25/12/2026 (?v=58): aprovada pela Kamila, do jeito mais simples pra não enrolar. Depois que ela confirma a emoção (“Faz sentido 🧡”), entra UMA pergunta a mais: “O que tu tá precisando agora?” com 5 opções em palavra normal — Descansar / cuidar do corpo (Corpo), Me sentir segura / ter chão (Segurança), Conversar / me sentir acompanhada (Conexões), Me sentir suficiente / respeitada (Valor), Me reencontrar / ter sentido (Crescimento). Ao guardar no Meu Reset Diário, o registro abre com emoção E necessidade já marcadas, com aviso do que foi guardado; a lista de necessidades abre marcada na próxima tela pra ela conferir/trocar. Registro no aparelho guarda palavra+resposta+emoção+necessidade+data.
- Layout dos gratuitos 25/12/2026 (?v=58, junto com a necessidade, numa mudança só como ela pediu): título “Começa por aqui, é gratuito 🧡” (gratuito em laranja) e os dois cartões lado a lado — esquerda creme “Teste gratuito 🧡 / Quem tu vira nas tuas relações? / 6 cenas do dia a dia”, direita oliva “Ferramenta gratuita 🧡 / O que tu tá sentindo? / Coloca em palavras”. Substituem os cartões grandes empilhados. Tema claro e escuro, sem rolagem lateral.
- Registro em palavras simples 25/12/2026 (?v=59, numa mudança só, aprovado pela Kamila): preocupação dela era se quem nunca ouviu falar entende o registro diário. Entrada “Conta o que aconteceu, nomeia o que tu sentiu e escolhe um cuidado pra ti. Leva 2 minutos”; “Como tu tá agora?” sem falar em necessidade suprida/atendida; “Conta rapidinho o que aconteceu”; “Onde tu sente isso no corpo?”; “Qual palavra chega mais perto do que tu sente?”; necessidade vira “O que tu tá precisando agora?” com frase grande + nome técnico pequeno embaixo (Descansar/cuidar do corpo·Corpo, Me sentir segura/ter chão·Segurança, Conversar/me sentir acompanhada·Conexões, Me sentir suficiente/respeitada·Valor, Me reencontrar/ter sentido·Crescimento); pergunta extra sem rótulo “Refinando”, em “tu”; abertura sem “diagnóstico emocional”: “Vamos descobrir o que tu tá precisando. Pensa nas últimas 24h e responde sim ou não, sem pensar muito”, com “Pensa nas últimas 24h” pequeno no topo de cada grupinho; cabeçalhos simples (Descansar·Corpo, Ter chão·Segurança, Me sentir acompanhada·Conexões, Me sentir suficiente·Valor, Ter sentido·Crescimento) e “Parte X de 5”; empate “Duas coisas apareceram juntas. Qual combina mais contigo agora?” com frase grande + técnico pequeno; resultado “O que tu tá precisando agora:” em “tu”; releitura em “tu”; ações de cuidado reescritas em “tu” (“Ou escreve a tua”); gratidão “Pra fechar: 3 coisas boas de hoje. Pode ser coisa pequena”, OBRIGATÓRIA preencher as 3 (decisão dela); fim “Obrigada por cuidar de ti 🧡” com “O que tu sentiu / O que tu precisava / Hoje eu vou:”. Por dentro continua salvando Corpo/Segurança/Conexões/Valor/Crescimento igual.
- Perguntas das necessidades simplificadas 25/12/2026 (?v=59, junto): as 45 variações em “tu” + hoje/últimas 24h, sem mudar o que cada pergunta mede nem a pontuação. As duas de Crescimento que olhavam pra longe foram reformuladas a pedido dela (uma mede contentamento, outra crescimento): “Se tu continuasse vivendo do jeito que viveu hoje, tu ficaria contente?” e “Tu sente que tá andando, mesmo que devagar, ou tá parada no mesmo lugar?”. SEM opção “não se aplica” — decisão dela em 25/12/2026: não agora, pra não mudar a pontuação; se elas continuarem travando, volta no assunto. Listas salvas em `registro-palavras-simples.md` e `perguntas-necessidades-simplificadas.md` (não publicados no app). Ligação ferramenta→registro conferida: emoção e necessidade continuam chegando marcadas.
- Layout da tela inicial 25/12/2026 (?v=60): tirada a repetição “Conteúdos gratuitos” + “Começa por aqui, é gratuito”. Fica UM título só, “Começa por aqui, é gratuito 🧡”, logo abaixo de “Como tu tá se sentindo hoje?”, com os dois cartões lado a lado (teste das relações + ferramenta “O que tu tá sentindo?”) e depois Desacelera / Resetando / Aula pra ti com as imagens reais deles. Banner da comunidade e resto da página iguais. Feito direto no app de teste, preservando imagens, ícones e fontes reais — desenho solto descartado a pedido dela (flor/fonte diferentes do layout real).

## Adição 26/12/2026 — Meu diário dentro do app (só layout novo, ?v=61)
- Aprovado pela Kamila em 26/12/2026: “Meu diário” no app, SOMENTE na versão de teste/layout novo. App original e testadoras intocados. Ideia baseada na matéria “Diário: um amigo de confiança” que ela mandou — só a ideia, nas palavras dela, sem copiar texto da matéria.
- Card na tela inicial, depois de Desacelera/Resetando/Aula pra ti e antes do banner da comunidade: “Pra ti, no teu ritmo 🧡 / Meu diário / Escreve livre e guarda uma foto do momento, pra reler depois” (ícone ic-diario.png). Sem cadeado, abre pra visitante e pra quem tem acesso.
- Tela do diário: abertura em palavras simples (escrever sem se preocupar com gramática, só ela lê, reler depois pra enxergar o que se repete, não é compromisso — escreve quando quiser e retoma de onde parou), botão “✍️ Escrever agora” e lista das anotações, mais novas primeiro, datadas (dia da semana, data e hora), com foto e trecho do texto.
- Escrever: texto livre (perguntas-guia no campo: o que aconteceu, como afetou, quem viu), foto da galeria/câmera opcional com prévia e opção de tirar, guardar exige texto ou foto. Rascunho do texto fica guardado no aparelho e volta quando ela reabre a escrita (“retomamos de onde tu parou”); some ao guardar.
- Reler: anotação aberta com data, foto grande e texto inteiro; botão “Apagar esta anotação” com confirmação.
- Guardado só no aparelho (IndexedDB `reset-meu-diario`): foto comprimida antes de guardar (máx. 1200px, JPEG) pra não encher o celular. Aviso dentro da tela, na lista e na escrita: fica guardado neste celular; se trocar de aparelho ou apagar o aplicativo, perde. Nada vai pra servidor. Pensar depois, se as mulheres usarem: guardar na conta dela (custo/privacidade a avaliar).
- Tema claro e escuro, voltar do telefone volta uma etapa por vez (ler/escrever → lista → tela inicial), sem rolagem lateral.
