CONVERSOR PS1 CHD
=================

Conversor de jogos de PlayStation 1 para Windows 10 e 11. Ele pega os arquivos BIN/CUE do seu jogo e gera um arquivo CHD, que ocupa menos espaço no computador. Jogos com vários discos podem ser reunidos em um único CHD.

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Escolher os arquivos
   - Clique na área "Clique ou arraste aqui", ou arraste os arquivos para dentro dela.
   - Selecione os arquivos .cue e .bin juntos (de todos os discos do jogo, se houver mais de um).
   - O programa aceita vários arquivos de uma vez.

2) Leitura automática dos discos
   - Lê o arquivo .cue para descobrir as faixas de cada disco (dados e áudio).
   - Se você selecionar um .bin sem o .cue, o programa trata como um disco de uma faixa só.
   - Cada jogo aparece em um cartão com o nome, a quantidade de discos e a quantidade de faixas de cada disco.

3) Agrupamento de jogos com vários discos
   - O programa reconhece nomes como "Disc 1", "Disc 2", "CD 1", "CD 2" e agrupa os discos do mesmo jogo.
   - Os discos são colocados na ordem certa, pelo número.

4) Juntar discos em um único CHD
   - Opção "Juntar discos do mesmo jogo em um único CHD", que já vem marcada.
   - Se você desmarcar, cada disco vira um CHD separado.

5) Converter
   - Botão "Converter" gera o CHD de cada jogo (ou de cada disco).
   - Cada conversão mostra uma barra de progresso com a porcentagem.
   - O arquivo sai com o nome do jogo e a extensão .chd.

6) Baixar e comparar tamanhos
   - Ao terminar, aparece o botão "Baixar CHD".
   - O programa mostra o tamanho do BIN original, o tamanho do CHD e a porcentagem de espaço economizada (por exemplo: BIN: 650,0 MB -> CHD: 420,0 MB).

7) Avisos de erro
   - Se algo estiver errado, o programa avisa no próprio cartão, por exemplo:
     * quando o .cue aponta para um .bin que você não selecionou;
     * quando o .cue não tem nenhuma faixa;
     * quando o modo da faixa não é suportado.

8) Detalhes técnicos da conversão
   - Gera CHD versão 5, com compressão zlib.
   - Suporta faixas de dados MODE1/2352 e MODE2/2352, além de faixas de áudio.
   - Grava as informações das faixas no arquivo e confere a integridade com SHA-1.
   - Tudo é feito no seu próprio computador. Os arquivos do jogo não são enviados para nenhum servidor.


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do programa vem embutido nele mesmo.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, confortável para os olhos.


OBSERVAÇÕES IMPORTANTES
-----------------------

- O programa precisa de conexão com a internet, porque carrega a biblioteca de compressão (pako) de um servidor externo. Sem internet, a conversão não funciona e aparece um aviso.
- Só funcionam faixas com 2352 bytes por setor (MODE1/2352, MODE2/2352 e áudio). Outros formatos de .cue, como MODE1/2048, não são suportados.
- O CHD é montado na memória do computador antes de ser baixado. Jogos grandes, ou vários discos juntos, podem usar bastante memória e demorar mais.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro
- pako (compressão zlib)
