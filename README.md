# Ford EcoSport 2019/2020 no Brasil • SYNC 3 e Apple CarPlay

Quando o CarPlay não abria na minha EcoSport, testei três cabos. Guardei os três para repetir o teste depois da atualização. Também guardei o XML da central, que me ajudou a conferir os dados do módulo.

São três relatos de um único carro, com um resumo em inglês no fim de cada um. Os testes no carro foram da versão 3.0.17276 para a 3.4.21265. A 3.4.23188 ficou só na análise de arquivos no PC.

1. [CarPlay não abria por USB. O que aconteceu com os mesmos cabos?](#carplay-usb)
2. [PKG_ERR04 no Interrogator e campos Blank no XML](#interrogator)
3. [Cortes de áudio no CarPlay sem fio com a smartBox](#smartbox)

<a id="carplay-usb"></a>
## 1. CarPlay por USB antes e depois da atualização do SYNC 3

Liguei o iPhone direto à porta USB da EcoSport. Na **3.0.17276**, o CarPlay não abriu com nenhum dos três cabos. Depois da atualização por pendrive para a **3.4.21265**, repeti o teste com os mesmos cabos. **O CarPlay abriu com os três.**

| Cabo que testei | SYNC 3.0.17276 | SYNC 3.4.21265 |
| --- | --- | --- |
| [Baseus USB para Lightning](https://www.mercadolivre.com.br/cabo-usb-p-lightning-baseus-iphone-24a-rapido-1m-cor-preto/p/MLB25413271?pdp_filters=item_id:MLB3936436287), preto, 1 m, 2,4 A | Não abriu | Abriu |
| [i2GO Lightning](https://www.mercadolivre.com.br/cabo-lightning-i2go-certificado-mfi-2m-24a-preto/p/MLB28202552?pdp_filters=item_id:MLB4085054761), preto, 2 m, 2,4 A, anunciado como certificado MFi | Não abriu | Abriu |
| Lightning para USB-A, branco, comprado na iPlace | Não abriu | Abriu |

Na loja da iPlace só tinha o branco. Paguei **R$ 129 em dezembro de 2026**. Foi o mais caro dos três. Achei os cabos originais da Apple caros demais, então não comprei nem testei nenhum.

O que conferi aqui foi se o CarPlay abria com cada cabo. Ainda não comparei a estabilidade do áudio em sessões longas. Também consegui usar o CarPlay sem fio com um adaptador na USB.

Usei o [Syn3 Updater da CyanLabs](https://github.com/cyanlabs/Syn3Updater) 3.0.3 para preparar o pendrive. Para conferir o que de fato ficou instalado, comparei o XML de antes com duas leituras posteriores e com a tela de diagnóstico do carro.

| Onde conferi | Antes | Depois |
| --- | --- | --- |
| Versão do SYNC | 3.0.17276 | 3.4.21265_PRODUCT na tela |
| Código do aplicativo no campo `8033` | `JR3T-14G381-AJ` | `5U5T-14G381-EU` |

Se eu tivesse descartado os cabos na primeira tentativa, teria perdido essa comparação. Eles conseguiram transmitir dados com a nova instalação. Como a reformatação também trocou voz, mapas, voz da navegação e Gracenote, não consegui isolar o que fez o CarPlay abrir. A compatibilidade da atualização e do método de instalação precisa ser conferida para cada central.

**English · Wired CarPlay** — I tested a 1 m Baseus cable, a 2 m i2GO cable advertised as MFi certified and a white Lightning to USB-A cable bought at an iPlace store in Brazil. None launched CarPlay on SYNC 3.0.17276. All three did on 3.4.21265 over direct USB. I didn't test any Apple-branded cables or compare long-term audio stability. Several packages changed during the update, so I couldn't isolate the cause.

<a id="interrogator"></a>
## 2. PKG_ERR04 no Interrogator e XML incompleto na 3.4.21265

O erro apareceu quando tentei **ler os dados da central depois da atualização**. O CarPlay já funcionava. Mesmo depois de conseguir gerar o XML, ainda precisei conferir o que faltava nele.

### Como consegui gerar o arquivo

O registro do Syn3 Updater mostrava uma cópia do Interrogator `GB5T-14G386-AA`. Encontrei esse código na lista de pacotes bloqueados da 3.4.21265. O [guia da CyanLabs para o Interrogator](https://community.cyanlabs.net/t/apim-interrogator-utility-create-interrogator-log/1856) indica `GB5T-14G386-AD` para essa versão do SYNC.

Depois que o programa verificou o pacote **AD**, consegui gerar o XML. Essa sequência dá uma pista sobre o erro. O registro da cópia, sozinho, não prova qual pacote a central executou na tentativa que falhou.

### O que ainda faltava no XML

Nas duas leituras da 3.4.21265, encontrei os mesmos problemas.

- Os campos `D704`, `D705` e `DE00` a `DE06` vieram como `Blank`.
- Havia seis caracteres de controle `0x0B`, um em cada campo `F110`, `F111`, `F113`, `F124`, `F188` e `F18C`. O leitor XML em modo estrito parou na linha 66, coluna 28 dos dois arquivos.

Preservei os originais e marquei os caracteres inválidos só na memória durante a análise. Isso permitiu examinar o restante do arquivo. Os campos vazios continuaram vazios.

O que ajudou foi abrir **APIM → Part Numbers** no diagnóstico da central e comparar a tela com o XML antigo. Os códigos do conjunto, hardware, software VMCU e calibração coincidiam com a leitura da 3.0. Já o código do aplicativo tinha mudado, como esperado. A tela não mostrava os blocos de configuração As-Built `DE00` a `DE06`, então não consegui confirmar se eles permaneceram iguais.

**English · Interrogator log** — After PKG_ERR04, I obtained an XML log following verification of the AD package. Both post-update logs still had nine blank fields and six invalid `0x0B` characters each. The APIM Part Numbers screen let me cross-check four identifiers against my old log. It didn't show the raw As-Built blocks.

<a id="smartbox"></a>
## 3. Música cortando no CarPlay sem fio com a smartBox

Na 3.4.21265, com o adaptador na USB, eu ouvia cortes breves na música. Não percebi a tela do CarPlay travar ao tocar nos controles. O adaptador foi vendido como **Magic Link Racing Box** e aparece como **smartBox**. A opção que alterei fica no painel do adaptador.

| Ajuste | Antes | Depois de reconectar |
| --- | --- | --- |
| Audio streaming mode | Default (`aud=0`) | Mode 1 (`aud=1`) |
| Canal Wi-Fi | 36 | 36 |
| Firmware do adaptador | `25123020.7101.2` | `25123020.7101.2` |

Abri o painel, mudei **Audio streaming mode** de **Default** para **Mode 1** e reconectei o adaptador. Conferi duas vezes se o valor tinha ficado salvo. Nas duas leituras apareceu `aud=1`.

Desde a mudança, percebi menos interrupções. Ainda não contei os cortes nem medi o tempo de cada sessão. Também não ouvi música por tempo suficiente com o cabo direto para saber se o problema é exclusivo do adaptador.

### Como comparar os resultados

Para testar o efeito do ajuste, a comparação que falta é entre Default e Mode 1 no mesmo adaptador. O cabo direto ajuda a responder outra pergunta, se o áudio também corta sem a smartBox. Para quem quiser repetir o teste, deixo a ficha em branco. A ideia é usar o mesmo iPhone, a mesma porta USB e a mesma sequência de músicas baixadas pelo mesmo tempo.

| Conexão | Minutos ouvidos | Quantos cortes, inclusive zero | Aviso de navegação, pausa ou desconexão? |
| --- | --- | --- | --- |
| Cabo direto | | | |
| smartBox em Default | | | |
| smartBox em Mode 1 | | | |

**English · Wireless CarPlay audio dropouts** — I noticed fewer dropouts after switching the smartBox Audio streaming mode from Default to Mode 1. Firmware and Wi-Fi channel stayed the same. I verified that the setting persisted, but I haven't measured dropout rates or ruled out interruptions over direct USB.

Se você passou por algo parecido, qual era a versão do SYNC e o que aconteceu quando repetiu o teste? Para comparar, bastam os dados do teste. Evite publicar o XML bruto, o chassi, números de série ou fotos que identifiquem o veículo.
