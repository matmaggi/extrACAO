# ExtrAÇÃO

**Extraia legendas queimadas no vídeo e gere um arquivo de legenda editável.**

O ExtrAÇÃO encontra as legendas gravadas na imagem, marca os tempos de entrada e saída e lê o texto com IA. O vídeo é varrido no seu computador: só os recortes das legendas são enviados para leitura.

## Funcionalidades

### Vídeo
- Aceita MP4, MOV, MKV e WebM. Se o navegador não abrir o vídeo (AVI, WMV ou H.265 sem suporte), converta para MP4 H.264, por exemplo no HandBrake.
- **Fila de vídeos:** escolha ou arraste vários de uma vez. Eles são extraídos um de cada vez, com a mesma região, idioma e opções. Se a cota grátis acabar no meio, os demais ainda são varridos, e depois falta só a leitura.
- **Predefinições:** guarde a região, o idioma, os nomes e termos, as opções de detecção e a conferência de uma série, para não refazer tudo a cada episódio. A chave não entra.
- Mais de 35 idiomas, com detecção automática.
- Campo de **nomes e termos** opcional, para ajudar a leitura. Palavras quase iguais às da lista são apontadas, com a troca pronta.
- Campos de **início e fim**, para extrair só um trecho ou testar antes do vídeo inteiro.

### Detecção das legendas
- Marque com a caixa verde onde as legendas aparecem. Dá para usar até três regiões, para legendas que mudam de lugar (no topo, por exemplo).
- A página detecta, quadro a quadro, quando um texto aparece, muda ou some. É daí que vêm os tempos.
- O vídeo é varrido em até quatro partes ao mesmo tempo, conforme o processador, e a leitura já começa durante a varredura.
- Texto claro ou escuro, com três níveis de **sensibilidade**.
- **Unir recortes repetidos:** quando a cena corta atrás de uma legenda, o texto é lido uma vez só, o que economiza pedidos.
- **Ignorar o que não é legenda:** descarta créditos, letreiros, placas, logotipos e marcas-d'água.

### Motores de leitura
- **Gemini 3.5 Flash-Lite** (recomendado), 3.1 Flash-Lite, 3.8 Flash ou outro modelo do Gemini. Se um dos Flash-Lite falhar ou ficar sem cota, a página passa sozinha para o outro.
- **Local (no seu PC):** Tesseract, sem custo e sem enviar nada para a internet, mas com bem mais erros, sobretudo em fundo claro ou movimentado.
- **Plano grátis:** com uma chave grátis do Gemini, são 500 pedidos por dia em cada Flash-Lite, e cada pedido lê até 40 recortes. Nos testes, episódios de 45 a 62 minutos usaram de 50 a 126 pedidos, contando os que falharam no Google. A página mostra quantos já foram feitos no dia. Os limites são do Google e podem mudar.
- **Recortes trocados:** às vezes a IA devolve o texto de uma legenda no lugar de outra. A página desconfia quando o texto não combina com o recorte e relê aquele trecho sozinha, em pedidos menores.
- Custo estimado exibido antes de extrair, com a data dos preços de referência, e o valor calculado pelo uso real no fim.
- **Cancelar** a extração a qualquer momento (o que já foi enviado ao Google pode ser cobrado).
- **Continuar leitura:** se a leitura parar no meio, por cota ou internet, ela segue de onde parou, sem varrer o vídeo de novo.

### Conferência (opcional)
- **Tesseract, no seu PC (só para hebraico):** compara as letras da imagem com a leitura do Gemini e corrige palavras trocadas por outras parecidas. É grátis e não gasta pedidos. Nos outros idiomas fica bloqueada, porque atrapalharia.
- **Leitura dupla:** outro modelo do Gemini ou o Google Cloud Vision lê tudo de novo. Onde os dois discordam, uma terceira leitura desempata, palavra por palavra.
- O que ficar em dúvida é marcado para conferir.

### Edição
- Lista de legendas com texto e tempos editáveis e o **recorte original ao lado**, para conferir de olho. Há botões para ouvir, reler a imagem, dividir, unir e excluir.
- **Filtros** para ver só as legendas para conferir, as que têm outra leitura e as que têm palavras parecidas com um nome da lista.
- **Localizar e substituir.**
- **Atalhos de teclado** (Alt = Option no Mac): Alt+P tocar/pausar, Alt+R ouvir a legenda, Alt+I e Alt+O marcar início e fim no tempo atual, Alt+S dividir no tempo atual, Alt+U unir com a próxima, Alt+↑/↓ legenda anterior/próxima, Alt+J/L voltar/avançar 2 s, Alt+, e Alt+. voltar/avançar 1 quadro.
- **↩ Desfazer** até 100 passos (também com Ctrl+Z fora dos campos de texto).
- **Trabalhos salvos:** cada vídeo vira um trabalho guardado no navegador, com as legendas e os recortes, salvo sozinho enquanto você edita. Dá para reabrir ou excluir quando quiser. O vídeo não é guardado: para vê-lo de novo, carregue-o outra vez.
- No trabalho aberto (só o **Reler trocados** gasta pedidos):
  - **Conferir com o Tesseract:** confere legendas já extraídas (só hebraico).
  - **Reler trocados:** procura legendas com o texto de outro momento do vídeo, relê só esses trechos no Gemini e remonta a lista, substituindo as edições feitas à mão. Se a releitura parar no meio, o trecho que faltou fica como estava, e basta clicar de novo para continuar.
  - **Remontar legendas:** refaz a lista a partir das leituras salvas e substitui as edições feitas à mão.
  - **Baixar diagnóstico:** gera um arquivo com tempos, textos e parte dos recortes, para investigar erros.

### Aviso na aba
- Enquanto trabalha, o título da aba mostra a porcentagem, como **46% · ExtrAÇÃO**.
- Quando termina, pisca entre **✅ PRONTO!** e o número de legendas até você voltar para a aba.
- Se parar por erro ou cota, pisca **⚠️ PAROU**.
- Se você já estiver na aba, nada pisca. Numa fila, o aviso vem só no fim de todos os vídeos.
- Se você tentar fechar a aba no meio de uma extração, o navegador pede confirmação.

### Exportação
SRT, VTT, TTML e TXT, com marcas de direção opcionais para hebraico, árabe, persa e urdu, e a opção de fechar intervalos menores que 1 segundo.

## Privacidade
O vídeo nunca sai do seu computador. Com o Gemini, só os recortes das legendas e a lista de nomes e termos são enviados ao Google; com o Cloud Vision, só os recortes. No plano grátis do Gemini, o Google pode usar o conteúdo enviado para melhorar os produtos dele. **Não use o plano grátis com material confidencial ou ainda não lançado.** Com o Tesseract, nada é enviado. A chave de API só fica guardada no navegador se você marcar essa opção. Os trabalhos salvos e as predefinições ficam só neste navegador.

Use só com vídeos que você tem direito de legendar.

## Créditos
A lista de palavras usada na conferência do hebraico vem do [FrequencyWords](https://github.com/hermitdave/FrequencyWords), de Hermit Dave (CC BY-SA 4.0).
