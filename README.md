# Printai

Rede local de impressão 3D guiada para quem não tem impressora nem conhecimento técnico.

A ideia é simples: você não precisa entender de arquivo, material e tolerância para conseguir uma peça impressa. O Printai conecta quem quer imprimir, quem tem impressora parada no bairro e quem modela a peça a partir de foto, ideia ou peça quebrada.

Este repositório é o protótipo clicável de vitrine. Todos os dados são fictícios. Nenhum pedido, pagamento ou cadastro real acontece aqui.

## O que o protótipo mostra

- Entrada limpa, com criar conta e entrar, uma decisão por tela.
- Escolha de papel: cliente, maker com impressora ou modelador.
- Nível de auxílio só para quem vai imprimir: ajuda completa, orientação rápida ou já sei o que preciso.
- Guia visual com foto comparando FDM, resina e industrial pelo uso, não pela sigla.
- Criar pedido por quatro caminhos: arquivo pronto, foto da peça, desenho ou ideia e peça quebrada.
- Questionário simples de uso: peso, calor, água, movimento, encaixe, teto de preço e prazo.
- Recusa honesta de peça perigosa: freio e segurança, gás, rede elétrica, calor alto e alta rotação.
- Comparação de makers com preço aberto: material, máquina, modelagem, acabamento, entrega e taxa separados.
- Chat fechado por pedido, cartão de evidência com foto e paquímetro e pagamento retido liberado só depois da evidência aprovada e do recebimento confirmado.
- Cadastro de impressora do maker: modelo, tamanho máximo, materiais, cores, sobras, calibração, agenda e bairro sem endereço completo.
- Área do modelador: especialidade, programas, formatos entregues, preço e licença do arquivo.
- Biblioteca de padrões de reparo com busca, medidas, material, relatos de sucesso e falha e licença de reuso.
- Tela de segurança e administração com o desenho do servidor e a auditoria.

Pedido, impressora e perfil criados na demonstração aparecem na tela na hora, com editar e excluir do lado do registro. Os dados vivem só enquanto a página está aberta: recarregou, voltou ao começo.

## Como abrir

Abra o arquivo `index.html` no navegador, do seu jeito. Não precisa instalar nada, não precisa de servidor e nada abre sozinho.

As imagens ficam na pasta `assets`. A logo é o P tridimensional em camadas roxas, rosas e azuis, sem mascote, porque tela limpa não combina com personagem ocupando espaço.

## Segurança pensada no desenho

A versão real foi desenhada antes da tela bonita, porque servidor é porteiro, cofre e testemunha:

- API no servidor conferindo permissão, preço, chat e status a cada pedido.
- Senha com hash Argon2id, sessão segura e passkey opcional.
- Acesso por papel e por pedido: maker só vê o pedido que aceitou.
- Arquivo 3D privado por padrão, com link temporário e download só do maker aceito.
- Verificação de arquivo com limite de tamanho, tipo permitido e prévia isolada.
- Chat e evidência ligados ao pedido; moderação só em denúncia ou disputa.
- Pagamento por provedor autorizado, com retenção e split. O Printai não guarda cartão nem segura Pix em conta própria.
- HTTPS, criptografia em repouso e backup com teste de restauração.
- LGPD com coleta mínima: bairro público, endereço completo escondido, documento só para receber pagamento, exportação e exclusão dos dados.
- Auditoria de download, mudança de status e liberação de pagamento.

Tabelas do desenho: usuários, credenciais, perfis de maker e modelador, pedidos, arquivos, propostas, chats, mensagens, evidências, avaliações, disputas, pagamentos, repasses, padrões de reparo, sobras de filamento, auditoria, bloqueios e consentimentos.

## Tecnologia deste protótipo

HTML, CSS e JavaScript puros em um arquivo só, sem framework e sem comentários no código. A regra de tela é a mesma do produto: muita informação no app, pouca informação por tela.

## Limites honestos

Isto é vitrine, não é o produto no ar. Não tem servidor, banco de dados, login de verdade, envio de arquivo, chat em tempo real nem pagamento de verdade. Essas partes estão desenhadas na tela de segurança e entram na versão real, nessa ordem: primeiro o servidor segura, depois a tela encanta.

## Direitos

© 2026 Jackeline Oliveira. Todos os direitos reservados.

Este código é portfólio. Não é licença aberta: não copie, não redistribua e não use comercialmente sem autorização por escrito.
