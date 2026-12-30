# aiNutri 🥗🥙🍏🍪
Plugin do ChatGPT que ajuda você a **seguir sua dieta**, registrar refeições, controlar calorias e acompanhar seus objetivos!

Envie para o(a) nutri o relatório da sua alimentação com as notas dadas pela IA às suas refeições! 🟢🟡🔴

Em construção

## Um pouquinho do aiNutri no dia a dia

Uma banana também conta! Neste exemplo real de uso, o aiNutri estimou os nutrientes, atualizou o diário alimentar e mostrou como estava o acompanhamento do dia.

<img src="docs/images/ainutri-registro-banana.png" alt="Exemplo real de registro de uma banana no aiNutri, com estimativa de nutrientes e resumo parcial do dia" width="360">

Cada acompanhamento é pessoal: os valores e as metas da imagem são apenas um exemplo. Ficou com vontade de conhecer? Veja abaixo [como instalar e usar](#como-instalar-e-usar).

## Como instalar e usar

Nunca usou o aiNutri? Siga as instruções abaixo. Se já usa e quer uma versão mais recente, veja [como atualizar](#atualizar-o-ainutri-no-chatgpt).

Primeiro, baixe o arquivo do aiNutri:

1. Acesse a [versão mais recente do aiNutri](https://github.com/andrearanha/aiNutri/releases/latest).
2. Na seção **Assets** (arquivos), selecione **aiNutri.zip** para baixá-lo. Se a lista estiver fechada, toque em **Assets** para abri-la. Escolha **aiNutri.zip**, não os arquivos chamados **Source code**.
3. Guarde o arquivo baixado sem descompactá-lo. Em seguida, escolha abaixo o assistente que deseja usar e siga as instruções.

### Instalar no ChatGPT

1. Abra o [ChatGPT](https://chatgpt.com) no navegador e entre na sua conta.
2. Na barra lateral, abra **Plugins**. Selecione **Adicionar** (o botão **+** no celular) e depois **Enviar arquivo compactado do plugin**.

   ![Menu de Plugins do ChatGPT com a opção de enviar um arquivo compactado](docs/images/chatgpt-plugins-menu.png)

3. Na janela **Novo plugin**, clique em **clique para fazer upload** ou arraste o arquivo `.zip` para a área indicada. Quando o nome do arquivo aparecer, selecione **Adicionar plugin**.

   ![Janela Novo plugin do ChatGPT, pronta para receber um arquivo compactado](docs/images/chatgpt-upload-plugin.png)

4. Depois da instalação, comece uma nova conversa e digite `@aiNutri`. Escolha o plugin na lista e inicie com: **Quero configurar meu acompanhamento alimentar.**

O envio de arquivos compactados pode depender das permissões da conta ou do espaço de trabalho. Se a opção não aparecer, consulte o administrador do espaço de trabalho ou a [ajuda oficial do ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

### Instalar no Claude

1. Abra o [Claude](https://claude.ai) no navegador e entre na sua conta. Abra o menu lateral e selecione **Customize**.

   ![Menu lateral do Claude com Customize destacado](docs/images/claude-customize.png)

2. Selecione a aba **Plugins**.

   ![Página Customize do Claude com a aba Plugins destacada](docs/images/claude-plugins.png)

3. Selecione **Add** e depois **Upload plugin**.

   ![Menu Add do Claude com Upload plugin destacado](docs/images/claude-upload-menu.png)

4. Na tela **Upload a plugin**, toque na área **Plugin file**, escolha o arquivo baixado e selecione **Upload**. Aguarde a confirmação do Claude.

   ![Tela de envio de plugin do Claude com a área para selecionar o arquivo](docs/images/claude-upload.png)

5. Após a instalação, inicie uma conversa e peça: **Quero usar o aiNutri para configurar meu acompanhamento alimentar.**

## Atualizar o aiNutri no ChatGPT

1. Baixe o **aiNutri.zip** da [versão mais recente](https://github.com/andrearanha/aiNutri/releases/latest), sem descompactá-lo.
2. No ChatGPT, abra **Plugins** e selecione o aiNutri que você já usa. Se aparecer **Upload new version** (enviar nova versão), escolha essa opção e envie o ZIP.
3. Se essa opção não estiver disponível, adicione o novo ZIP seguindo os passos de [instalação no ChatGPT](#instalar-no-chatgpt). Depois de confirmar que a nova versão está disponível, desinstale a cópia anterior na área **Plugins** para evitar versões duplicadas.

A opção de enviar uma nova versão depende das permissões e do espaço de trabalho. Adicionar um ZIP como novo plugin cria uma cópia separada, que não recebe atualizações automáticas. Consulte a [ajuda oficial do ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) para mais detalhes.
