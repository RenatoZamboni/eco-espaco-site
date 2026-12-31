# Site do Eco Espaço & Lazer

Site estático de uma página, no ar em https://ecoespacoelazer.com.br/. Publicado com GitHub Pages a partir da pasta raiz deste repositório.

- `index.html`: a página inteira (textos, estilo e funcionamento).
- `img/`: fotos reais tratadas. Cada foto que aparece na página tem a versão `.webp` (mais leve, usada pelos navegadores atuais) e a `.jpg` (reserva e foto ampliada), com versão `-640` para celular.
- `robots.txt` e `sitemap.xml`: ajudam o Google a ler o site.

Para atualizar, edite `index.html` e envie para a branch `main`. O site atualiza sozinho em alguns minutos.

## Links por canal

Para saber de onde veio cada contato, use o link do site com `?o=` no final. A mensagem que abre no WhatsApp passa a dizer o canal, por exemplo "Vi o Eco Espaço & Lazer no Google, entrei no site e quero agendar uma visita."

| Onde o link vai ficar | Link |
| --- | --- |
| Perfil da empresa no Google | `https://ecoespacoelazer.com.br/?o=google` |
| Bio do Instagram | `https://ecoespacoelazer.com.br/?o=instagram` |
| Página do Facebook | `https://ecoespacoelazer.com.br/?o=facebook` |
| Anúncio pago | `https://ecoespacoelazer.com.br/?o=anuncio` |
| Anúncio do Google Ads | `https://ecoespacoelazer.com.br/?o=gads` |
| OLX | `https://ecoespacoelazer.com.br/?o=olx` |
| Mercado Livre | `https://ecoespacoelazer.com.br/?o=ml` |
| Mensagem ou status do WhatsApp | `https://ecoespacoelazer.com.br/?o=whatsapp` |
| Placa ou QR code na casa | `https://ecoespacoelazer.com.br/?o=placa` |

Sem o `?o=`, o site ainda reconhece quem chega pela busca do Google, pelo Instagram ou pelo Facebook. Nos outros casos a mensagem diz "Vim pelo site". A lista de canais fica em `ONDE`, no fim do `index.html`.

## Preços e feriados

Os preços aparecem nos textos da página e também no formulário de orçamento, que calcula o valor de referência pela data:

- sábado, domingo e feriado: tabela cheia (`TABELA`);
- sexta à noite: o valor divulgado para até 50 convidados (`SEXTA`); com mais convidados, o formulário pede para consultar;
- segunda a quinta, quando não é feriado: metade da tabela;
- véspera de feriado e datas especiais (24, 25 e 31 de dezembro): valor diferenciado, sem número.

Os feriados fixos ficam em `FERIADOS` (nacionais, 25/01 da cidade e 09/07 do estado). Carnaval (segunda e terça), Sexta-feira Santa e Corpus Christi são calculados a partir da Páscoa e valem para qualquer ano. Ao mudar um preço, troque nos textos e em `TABELA`.

## Fotos

As versões `.webp` foram geradas a partir das fotos tratadas em tamanho cheio, no mesmo tamanho dos `.jpg`, com qualidade igual ou melhor que a deles. Ao trocar uma foto, gere de novo os dois formatos, nos dois tamanhos.

A galeria "Um passeio pela casa" é uma fila só, de arrastar para o lado, logo depois da capa. Cada foto é um `<li class="shot">` em `index.html` e aparece uma vez, na ordem dos `<li>`: para mudar a ordem, mude a ordem deles. O `data-g` diz o ambiente (`jardim`, `salao`, `noite` ou `apoio`) e liga a foto ao botão de cima; o `data-lb` é a foto grande que abre ao tocar, e o `data-cap` é o título dela.

## Fundo claro ou escuro

A página abre clara. No topo há um botão redondo (lua no modo claro, sol no escuro) para quem prefere o modo escuro. A escolha fica guardada no navegador da pessoa (chave `eco-tema`) e vale para as próximas visitas dela.

O modo de abertura se escolhe na primeira linha do `index.html`, na tag `<html>`:

- `data-theme="light"` abre a página clara, mesmo em celular no modo escuro. Com `data-theme="dark"` ela abre escura. Sem ele, acompanha o celular. Em qualquer caso, quem usou o botão continua vendo o modo que escolheu.
- `data-faixas="claras"` deixa as faixas da Agenda e do Onde fica em tom de areia. Sem ele, as duas ficam escuras.

O rodapé e a foto ampliada são sempre escuros.

## Cores e contraste

As cores ficam no começo do `<style>`: um bloco para o modo claro e dois iguais para o escuro (um para quem escolheu no botão, outro para quando a página acompanha o celular). Ao mudar uma cor do escuro, mude nos dois.

O site é lido no celular, muitas vezes no sol e por gente mais velha, então o texto segue o contraste reforçado da W3C (WCAG 1.4.6): pelo menos 7 para 1 em texto normal e 4,5 para 1 em texto grande. Na prática:

- texto principal em `--ink`, texto de apoio em `--ink-2`;
- dourado de letra pequena em `--brass-ink` e dourado de título em `--brass-tit`. O `--brass` é só enfeite (ícones e marcadores), nunca letra;
- preço sempre em `--ink`, dentro de uma caixa com contorno em `--ink` (capa, tabela de preços e Agenda);
- campos do formulário com contorno em `--line-2`, que fica preto quando o campo está em uso;
- nenhuma letra menor que 14px. Texto corrido tem 15px ou mais.

## Domínio

O site responde em `https://ecoespacoelazer.com.br/`. O domínio está ligado em Settings > Pages > Custom domain, com "Enforce HTTPS" marcado. No DNS do domínio, quatro registros A apontam para o GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153 e 185.199.111.153) e o `www` é um CNAME para `renatozamboni.github.io`.

O endereço antigo, `https://renatozamboni.github.io/eco-espaco-site/`, leva sozinho para o novo e mantém o `?o=`.

O endereço aparece escrito em `index.html` (canonical, `og:url`, `og:image` e os dados estruturados), em `sitemap.xml` e em `robots.txt`. Se o domínio mudar um dia, troque nesses lugares.
