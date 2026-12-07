# Manager Pro Desktop

Cliente de acesso para técnicos de rede: **SSH, Telnet e console serial** aos roteadores, switches e OLTs, com cadastro de equipamentos, snippets, SFTP e assistente de IA. Funciona no seu computador (modo **Local**) ou pelo servidor da sua empresa (modo **Manager Pro**).

## Baixar

Os instaladores da versão mais nova estão em **[Releases → Latest](../../releases/latest)**.

| Sistema | Arquivo | Requisitos |
| --- | --- | --- |
| Windows | `ManagerPro-Desktop-<versão>-windows-x64.zip` | Windows 10 ou 11, 64 bits |
| Linux | `ManagerPro-Desktop-<versão>-linux-x64.tar.gz` | Distribuição de 64 bits com glibc 2.30 ou mais nova (Ubuntu 20.04 em diante) |
| macOS | `ManagerPro-Desktop-<versão>-macos.dmg` | macOS 14 ou mais novo, Apple Silicon ou Intel |

Cada versão traz o arquivo `SHA256SUMS.txt`, para conferir que o download veio inteiro.

## Instalar

**Windows.** Extraia o `.zip` e abra `ManagerPro-Desktop.exe`. Na primeira vez o Windows pode mostrar *"O Windows protegeu o computador"*: clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o programa ainda é novo para o Windows, não por causa do conteúdo.

**macOS.** Abra o `.dmg` e arraste o **Manager Pro Desktop** para **Aplicativos**.

**Linux.**

```bash
tar -xzf ManagerPro-Desktop-*-linux-x64.tar.gz
chmod +x managerpro-desktop
./managerpro-desktop
```

## Atualizações

O app avisa quando existe uma versão nova ao ser aberto e leva até esta página.

## Problemas e dúvidas

Abra uma *issue* neste repositório, dizendo o sistema, a versão do app (rodapé da janela principal) e o que aconteceu.
