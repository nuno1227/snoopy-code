<div align="center">

<img src="images/snoopycode.png" alt="" width="84">

# Snoopy Code

Editor, terminal e assistentes de IA num só lugar, para Windows x64.

[**Baixar o Snoopy Code**](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) · [Novidades e SHA-256](https://github.com/nuno1227/snoopy-code/releases) · [Agents Hotel](https://github.com/nuno1227/agents-hotel)

</div>

![Início do Snoopy Code: saudação, cartão para continuar a última conversa, busca e projetos](images/snoopy-code-inicio.png)

## Comece

1. Clique em **Abrir projeto** e escolha uma pasta. Em **Configurações → Provedores**, conecte o serviço de IA que você usa.
2. Abra **Nova sessão** e peça o que precisa. Confira os arquivos no editor e rode o projeto no terminal.
3. Para voltar depois, use **Continuar** na tela inicial ou **Buscar sessões**.

![Conversa com o pedido em balão, a resposta com título e código e o campo de pedido flutuante](images/snoopy-code-conversa.png)

> Experimente: “Confira por que o checkout perde o foco quando o CEP é inválido. Corrija, rode os testes e diga o que ainda precisa ser verificado no navegador.”

## Escuro ou claro

São dois temas: **Escuro**, tinta, e **Claro**, papel. O botão com sol e lua na barra lateral faz a troca, e a cor nova entra num círculo que nasce do próprio botão. Também dá para trocar em **Configurações → Aparência**.

![Snoopy Code trocando do tema Escuro para o Claro, com a cor nova chegando em círculo](images/snoopy-code-tema-claro-escuro.png)

## Agents Hotel

Para trabalhar com uma equipe de agentes, abra **Agents Hotel**. Cada função ocupa um andar de um prédio art déco em 3D, à beira de um canal. A equipe chega de elevador, senta para trabalhar e vai ao café nas pausas. O andar com trabalho acende, e o que precisa de você fica vermelho. No tema Escuro é noite; no Claro, dia.

![Prédio 3D do Agents Hotel à noite, com a equipe trabalhando em dois andares e a cidade refletida no canal](images/snoopy-code-hotel-3d.jpg)

Clique num andar para a câmera entrar na sala. Ali dá para ver quem está trabalhando, arrastar, aproximar e pedir algo só para aquela função. **Editar sala** abre a versão em pixel, onde ficam os móveis, e o painel lateral lista as últimas tarefas do andar. Em **Tarefas**, confira os arquivos alterados, os testes e o que ficou em aberto. **Preparar continuação** monta o próximo pedido para você revisar antes de enviar.

Os pedidos não enchem sua lista de conversas: cada projeto tem um único chat "Agents Hotel", com cada pedido e seus agentes dentro dele.

![Sala de Análise em 3D, com duas pessoas no trabalho, a barra para pedir algo ao andar e o painel com as sessões](images/snoopy-code-sala-3d.jpg)

<details>
<summary><strong>Equipe, acessos e memória</strong></summary>

- **Trabalho em paralelo:** em **Ajustes da execução → Limite por projeto**, escolha de 1 a 8 agentes (o padrão é 4). Tarefas independentes rodam em cópias temporárias e são revisadas antes de entrar no projeto.
- **Arquivos e terminal:** **Só analisar** não altera nada. Em **Editar original**, os agentes modificam arquivos e rodam comandos. Revise os acessos antes de autorizar.
- **Memória:** o **Cérebro** guarda as notas do projeto e pode usar a pasta do seu Vault do Obsidian. Trechos consultados podem ser enviados ao modelo.
- **Habilidades:** digite `/` na área do pedido para ver as disponíveis.
- **Desempenho do 3D:** a qualidade se ajusta à placa de vídeo. Sem suporte a 3D, o prédio em pixel aparece no lugar.

</details>

## Instalação e atualizações

[Baixe o instalador](https://github.com/nuno1227/snoopy-code/releases/latest/download/Snoopy-Code-Setup-x64.exe) e execute. Ele ainda não tem assinatura digital; o SHA-256 está na [página da versão](https://github.com/nuno1227/snoopy-code/releases/latest). Salve o trabalho e espere as tarefas terminarem antes de instalar.

O editor avisa quando sai uma versão nova. **Atualizar** baixa e confere o instalador antes de reiniciar. Se um atalho abrir a versão antiga, abra o **Snoopy Code** pelo menu Iniciar e fixe o ícone de novo.

---

As imagens usam projetos de demonstração. Este repositório distribui o aplicativo compilado e a documentação. O [Agents Hotel independente](https://github.com/nuno1227/agents-hotel) tem código aberto e também funciona no VS Code e no Antigravity.
