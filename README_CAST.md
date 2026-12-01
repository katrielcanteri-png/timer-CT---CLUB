# Transmissão do cronômetro para Chromecast / Google Cast

O projeto agora contém um remetente Google Cast e uma tela receptora dedicada. O recurso transmite o estado do cronômetro (treino, descanso, repetição, pausa e tempo restante) para Chromecast e TVs com **Google Cast integrado**.

> Isso não transforma qualquer Smart TV em Chromecast. TVs sem Google Cast integrado, AirPlay ou Miracast não aparecem na lista do Cast. O Cast pela página também depende de um navegador compatível; o Chrome no iOS não oferece suporte ao Web Sender.

## Configuração necessária uma única vez

1. Publique o site por HTTPS (por exemplo, GitHub Pages). A página receptora precisa estar acessível publicamente.
2. Abra o [Google Cast SDK Developer Console](https://cast.google.com/publish/) e registre uma conta de desenvolvedor Google Cast. A documentação atual informa uma taxa única não reembolsável de US$ 5.
3. No console, escolha **Add new application** e depois **Custom Receiver**.
4. Informe como URL do receptor o endereço publicado de `cast-receiver.html`. Para GitHub Pages no endereço padrão deste repositório, a URL é:
   `https://katrielcanteri-png.github.io/timer-CT---CLUB/cast-receiver.html`
   Se o site usa domínio próprio ou outro caminho de publicação, informe a URL real.
5. Copie o Application ID criado pelo Google e cole em `cast-config.js`, substituindo `COLE_AQUI_O_APP_ID_DO_GOOGLE_CAST`.
6. Para testes antes da publicação do app receptor, registre o dispositivo Chromecast/TV no mesmo console (Add new device). Para uso público, conclua a publicação do receptor no console.

## Como usar

1. Abra o cronômetro no Chrome, em uma rede Wi-Fi onde o Chromecast/TV também esteja conectado.
2. Pressione **Transmitir para TV** e selecione o dispositivo.
3. Inicie, pause ou reinicie o cronômetro normalmente. O visor da TV acompanha a contagem e as trocas entre treino e descanso.

## Arquivos

- `cast-config.js`: Application ID do seu app Google Cast.
- `cast-receiver.html`: página exibida no Chromecast/TV.
- `index.html`: botão de transmissão e sincronização do cronômetro.
- `sw.js`: cache dos arquivos necessários para o PWA.

## Observações

- O cronômetro continua sendo controlado pelo celular/computador remetente; a TV exibe a contagem sincronizada.
- A detecção e conexão dependem do SDK Google Cast, do navegador, da rede e da disponibilidade do dispositivo.
- O app receptor deve estar hospedado em HTTPS e o Application ID precisa corresponder ao receptor cadastrado no console.
