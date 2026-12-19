# Brief comum: versões de design da Zyra AI PT

Objetivo: uma landing de UMA página, só frontend (HTML + CSS inline + JS mínimo, sem frameworks, sem dependências externas a não ser fontes Google opcionais), para o Fran escolher o design. Texto em português de Portugal, simples. NUNCA usar travessões (— ou –): usa vírgulas ou dois pontos. Sem emojis.

Ficheiro: public/versoes/vN/index.html (um só ficheiro). No <head>: <meta name="robots" content="noindex">. Responsivo (mobile e ecrãs grandes até 2560px, a ocupar a largura como a referência). Links "Marcar demo" vão para https://zyra-ai.pt/#demo. "Entrar" vai para https://zyra-ai-crm.pt/auth.

Imagens disponíveis (caminhos absolutos no site, usar estes): 
- /img/crm-agenda.webp (1600x1000, agenda semanal do CRM, escuro)
- /img/crm-voz.webp (chamada transcrita no CRM, escuro)
- /img/crm-whatsapp.webp (conversas WhatsApp no CRM, escuro)
- /img/crm-ficha.webp (ficha clínica com odontograma, escuro)
- /img/hero-phone.webp (420x889, iPhone com conversa WhatsApp da Zyra)
- /img/zyra-mark-128.webp (logótipo Z, prateado)
Podes também desenhar mockups em HTML/CSS de conversas (bolhas de chat) se a referência o pedir.

Conteúdo obrigatório (podes reorganizar conforme a referência):
1. Nav: logo "Zyra" + links O agente, Preços, Perguntas, Sobre + Entrar + botão Marcar demo.
2. Hero: "A receção que nunca fecha." Sub: "A Zyra atende o telefone e o WhatsApp da sua clínica em português de Portugal e marca na agenda real." Botões Marcar demo / Ver preços. Nota: "14 dias de teste. Sem fidelização. Arranque em 48 horas."
3. Prova: "Já atende pacientes numa clínica de quiropraxia em Lisboa e na Parede." Números: 205 chamadas atendidas, 666 respostas no WhatsApp, 70 pessoas atendidas.
4. O que faz (3 blocos): Voz (atende, marca, remarca e cancela; cada chamada fica escrita), WhatsApp (responde com vagas reais e confirma sozinha), Zyra AI CRM (agenda, ficha do paciente, lembretes SMS e email, faturação certificada via InvoiceXpress).
5. História curta: "São 22h14. A clínica já fechou." conversa: Paciente "Boa noite, queria marcar uma consulta para esta semana." Zyra "Tenho quinta às 10h00 ou sexta às 9h30. Qual prefere?" Paciente "Sexta às 9h30." Zyra "Feito. Envio-lhe um lembrete na véspera."
6. Como arranca: 1 Mostramos com o seu caso (20 min), 2 Tratamos da configuração, 3 Liga o reencaminhamento (mesmo número), 4 A Zyra começa a atender.
7. Preços (sem IVA): Consultório 129 €/mês, 120 chamadas, depois 1,20 €, 1 a 3 profissionais. Clínica 249 €/mês (mais escolhido), 250 chamadas, depois 1,00 €, 3 a 10 profissionais, integração Cliniko e Cal.com. Grupo 449 €/mês, 500 chamadas, depois 0,85 €, várias moradas. Sem custo de arranque (Grupo: 299 € de arranque, grátis no anual).
8. FAQ (4): Fala mesmo português de Portugal? Sim, e muda para inglês se a pessoa falar inglês. Tenho de mudar de número? Não, configuramos o reencaminhamento. E se a Zyra não souber responder? Passa à equipa ou deixa recado escrito. Há fidelização? Não, cancela quando quiser.
9. CTA final: "Veja a Zyra a atender a sua clínica." botão Marcar demo.
10. Rodapé: Zyra AI, Leiria, Portugal. contact@zyra-ai.pt, +351 919 657 717.

Qualidade: tem de parecer de agência de topo, fiel à linguagem visual da referência (tipografia, cores, ritmo, layout, animações discretas), mas com a marca Zyra (o nome e logo da referência NUNCA aparecem). Não copiar textos nem imagens da referência. Respeitar prefers-reduced-motion.

## RONDA 2 (100 sites): regras extra, mais importantes que as de cima
- Ficheiro: public/versoes/vNNN/index.html (o número que te derem).
- Réplica AUTÊNTICA da referência dada: estuda-a a sério (WebFetch do URL e, se houver, das páginas de CSS), copia a estrutura de secções, o sistema tipográfico (fontes Google equivalentes), a paleta, os espaçamentos, as animações e as interações. Só mudas a marca para Zyra e o conteúdo para o nosso (brief acima). Nunca uses o nome, logo, textos ou imagens da referência.
- O Fran achou as 10 primeiras demasiado brancas e pobres em imagem: dá prioridade a imagens grandes e bonitas. Se a referência for clara, mantém-na clara mas rica em fotografia.
- Banco de imagens gerado para nós (usa várias, grandes): /versoes/img/rececao-noite.png (receção escura com telemóvel menta), /versoes/img/rececionista.png, /versoes/img/quiropraxia.png, /versoes/img/dentista.png, /versoes/img/paciente-telemovel.png, /versoes/img/onda-voz.png (3D abstrato menta em preto), /versoes/img/fisioterapia.png, /versoes/img/aurora.png (gradiente para fundos), /versoes/img/leiria.png. Mais as do CRM (/img/crm-*.webp, /img/hero-phone.webp). Se alguma não existir, ignora-a.
- Qualidade de agência de topo. Mobile perfeito. Ocupa a largura do ecrã como a referência.
- No fim responde só: caminho do ficheiro + 1 frase sobre o que replicaste.

## IMAGENS À MEDIDA (regra nova, obrigatória)
O Fran quer imagens MUITO parecidas com as do site original. Para cada imagem/visual importante da referência (hero, secções, fundos, fotos, renders 3D):
1. No HTML usa o caminho /versoes/vNNN/img/NOME.png (o teu número), com width/height e alt.
2. Cria /Users/franciscopereira/Developer/zyra-ai-pt/public/versoes/vNNN/images.json, uma lista [{"file":"NOME.png","ratio":"16:9","ref":"URL da imagem original se a encontrares","prompt":"prompt em português, muito detalhado, para gerar uma imagem quase igual em composição, enquadramento, luz, paleta, estilo e materiais à da referência, mas no contexto Zyra (clínicas em Portugal, receção, telemóvel, voz, WhatsApp, agenda). Sem texto, sem logótipos."}]. Entre 3 e 6 imagens.
3. Enquanto a imagem não existir, o layout tem de continuar bonito (fundo de cor/gradiente igual ao tom da imagem no elemento que a contém).

## FIDELIDADE MÁXIMA (regra do Fran)
- Imagens: o prompt de cada imagem descreve a imagem ORIGINAL quase ao detalhe (o mesmo objeto, a mesma composição, a mesma luz e as mesmas cores). Se o original tem um planeta, o nosso tem um planeta quase igual, só com pequenas diferenças (por exemplo um brilho menta, uma órbita com um telemóvel ou uma onda de voz). Quando houver pessoas ou produtos, troca-os pelo contexto Zyra mantendo a pose e o enquadramento.
- Texto: espelha a estrutura do texto original, bloco a bloco: o mesmo número de palavras, o mesmo ritmo, o mesmo tipo de título, de etiqueta, de CTA e de lista. Escreve-o de raiz em pt-PT para a Zyra, sem frases traduzidas à letra. Usa sempre os factos do brief (preços, números, contactos) e nunca inventes números.

## PROIBIDO usar o browser/Chrome (bh, browser-harness, computer use): está ocupado a gerar imagens. Estuda a referência só com WebFetch/curl.

## Sem testemunhos inventados: nunca ponhas citações de clientes. Se a referência tem testemunhos, usa no lugar factos reais do brief (números, clínica de quiropraxia em Lisboa e na Parede).

## GOSTO DO FRAN (prioridade a partir da v055)
Prefere: fundo escuro, acento menta, efeitos 3D fortes (anel de cartões a rodar, painel do CRM inclinado que se endireita no scroll, palavras gigantes que se afastam com o telemóvel no meio), cartões que aparecem com animação, preços com números enormes e fundo com render 3D, secções fáceis de entender (texto à esquerda, screenshot à direita). Texto sempre legível por cima de imagens.
