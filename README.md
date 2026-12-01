<p align="center">
  <img src="banner.png" alt="Sinaleiro, contas do mês: seus gastos, receitas e investimentos em um só lugar" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/sinaleiro-contas/sinaleiro-download/releases/latest"><img src="https://img.shields.io/github/v/release/sinaleiro-contas/sinaleiro-download?label=vers%C3%A3o&color=43A047" alt="Versão mais recente" /></a>
  <a href="https://github.com/sinaleiro-contas/sinaleiro-download/releases"><img src="https://img.shields.io/github/downloads/sinaleiro-contas/sinaleiro-download/total?label=downloads&color=1F2933" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Android-7%2B-3DDC84?logo=android&logoColor=white" alt="Android 7 ou mais novo" />
</p>

<h3 align="center">
  <a href="https://sinaleiro-contas.web.app/baixar">📲 Baixar o Sinaleiro para Android</a>
</h3>

<p align="center">
  <a href="https://sinaleiro-contas.web.app">Conheça o app e teste as cores no site</a>
</p>

---

O **Sinaleiro** é um app de finanças pessoais que funciona como uma planilha mensal: você registra o que entra e o que sai, e a cor do mês mostra se as suas contas estão em dia.

Sem integração com banco: você lança tudo manualmente e o app nunca pede senha de banco.

> **Versão beta:** o app está em testes com um grupo pequeno. Se encontrar algum erro, conte pelo próprio app, em **Ajustes → Enviar sugestão**.

<p align="center">
  <img src="como-funciona.png" alt="Verde: bateu as metas. Amarelo: não bateu as metas, mas não ficou no negativo. Vermelho: saiu mais dinheiro do que entrou." width="100%" />
</p>

<p align="center">
  <img src="telas.png" alt="Telas do app: resumo do mês, contas do mês, gráfico do ano e novo lançamento" width="100%" />
</p>

## O que o app faz

- **Receitas, despesas, cartão e investimentos**, com compras parceladas e fatura no mês seguinte
- **Vencimento das contas e da fatura**, com a data na lista ("Vence 10/12") e **lembrete por notificação** no dia ou alguns dias antes
- **Tela da fatura** com as compras e os adiantamentos que formam o valor
- **Cor do mês** (verde, amarelo ou vermelho) com metas que você pode ajustar e a dica do que falta para o verde
- **Aba Início** com o resumo e os gráficos do mês atual
- **Visão anual** e histórico de qualquer mês
- **Gráficos** de entradas e saídas do ano e de despesas por categoria do mês
- **Arrastar para marcar como paga ou excluir**, com opção de desfazer
- **Copiar lançamentos do mês anterior**, para não digitar tudo de novo
- **Temas sistema, claro e escuro**
- **Bloqueio com digital ou senha do celular**, se você quiser
- **Funciona offline**: o que você lança sem internet sincroniza quando a conexão volta
- **Atualização dentro do app**: o app avisa da versão nova, baixa e abre a instalação
- **Login com Google ou e-mail**: os dados ficam salvos na sua conta e aparecem em outro celular

### Sinaleiro Plus

- **Relatório em PDF** por mês, ano ou período, com os gráficos
- **Pôr na agenda**: o vencimento vai para a agenda do celular (Google Agenda, por exemplo)
- **Modo noturno, preto (AMOLED) e mais 7 cores de destaque** (além do azul)

Durante o beta, o Plus está liberado para todos.

## Como instalar

1. No celular, abra **[sinaleiro-contas.web.app/baixar](https://sinaleiro-contas.web.app/baixar)** e toque em **Baixar para Android**.
2. Abra o arquivo baixado.
3. Se o celular pedir, permita instalar apps desta origem.
4. Toque em **Instalar**. Se o Play Protect avisar, toque em **Mais detalhes** → **Instalar mesmo assim**. O aviso aparece porque o app não vem da Play Store.

**Para atualizar:** quando houver versão nova, o app avisa ao abrir. Toque em **Atualizar**: o app baixa a versão nova e abre a instalação do Android. Na primeira vez, o Android pede para permitir que o Sinaleiro instale apps. Os seus dados continuam na sua conta. Na versão 1.4.0 ou anterior, baixe pela página e instale por cima, sem desinstalar.

**Requisitos:** Android 7 ou mais novo, processador de 64 bits e serviços do Google (Play Store).

## Segurança

Baixe o Sinaleiro somente pela [página oficial](https://sinaleiro-contas.web.app/baixar) ou pelas [releases deste repositório](https://github.com/sinaleiro-contas/sinaleiro-download/releases).

Todas as versões são assinadas com o mesmo certificado. Para conferir, use o `apksigner` do Android SDK:

```bash
apksigner verify --print-certs sinaleiro.apk
```

O resultado precisa mostrar este SHA-256:

```
92:ED:4D:C8:91:C1:2B:1A:B6:F8:9E:0E:E7:DA:34:9B:09:84:FC:CA:7E:AA:11:5D:23:A6:0E:B0:A1:46:E3:BB
```

## Privacidade

- Cada pessoa acessa só os próprios dados.
- Você pode excluir a conta e todos os dados pelo próprio app, ou seguindo [estas instruções](https://sinaleiro-contas.web.app/excluir-conta).

## Licença

O Sinaleiro é gratuito para uso pessoal. Os arquivos de instalação não podem ser redistribuídos em outros sites ou lojas, nem modificados. Veja os termos completos em [LICENSE](LICENSE).

## Contato

Dúvidas, problemas para instalar ou sugestões: **[sinaleiro.contas@gmail.com](mailto:sinaleiro.contas@gmail.com)**

---

<sub>Este repositório guarda apenas os arquivos de instalação do app. O código-fonte não é público.</sub>
