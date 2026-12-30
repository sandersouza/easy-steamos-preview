<div align="center">

# Easy SteamOS Preview

**SteamOS 3.10.3** · UEFI x86-64 · GPT · Sistemas A/B

Restaure o SteamOS em um SSD ou em uma unidade USB. No primeiro boot, o sistema amplia a partição de dados para ocupar o espaço disponível.

[Baixar a imagem](#download) · [Gravar com Etcher](#balenaetcher) · [Gravar pelo terminal](#linux) · [Primeiro boot](#primeiro-boot) · [Testes](#testes)

</div>

> [!CAUTION]
> **A gravação apaga todas as partições do disco escolhido.** Salve os dados antes de começar. Desconecte unidades desnecessárias e confira o modelo, o número de série e a capacidade do destino.

<a id="download"></a>
## Baixar a imagem de restauração

As imagens de restauração serão publicadas como **artefatos na seção Releases** deste repositório. Cada versão seguirá o padrão `release-x.y.z`, por exemplo, `release-3.10.3`. Clonar o repositório ou baixar o código-fonte não inclui a imagem.

1. Abra **Releases** e escolha a versão desejada.
2. Em **Assets**, baixe a imagem e o arquivo de verificação `.md5` da mesma versão. Se a imagem estiver dividida, baixe todas as partes e siga as instruções da release para recompor o arquivo `.img.xz`.
3. Guarde o `.img.xz` e o `.md5` na mesma pasta, em uma unidade diferente daquela que será apagada.

Os nomes de arquivo, tamanhos e valores MD5 e SHA-256 deste guia correspondem à versão **3.10.3**. Para outras versões, use os dados da respectiva release.

## Antes de começar

| Item | O que você precisa |
| --- | --- |
| Imagem | `SteamOS-3.10.3-Backup.img.xz` · **8,71 GB** |
| Destino | **32 GB ou mais** recomendados · setores lógicos de 512 bytes |
| Tamanho descompactado | 16.108.224.512 bytes · uma unidade de 16 GB é pequena demais |
| Computador | Firmware UEFI x86-64 e hardware compatível com o SteamOS |
| Verificação | Arquivo `.md5` disponível nos [artefatos da release](#download) |

> [!NOTE]
> O backup preserva os arquivos da instalação de origem. Revise contas, credenciais e dados pessoais antes de compartilhar a imagem. Para obter a mídia oficial, consulte o [suporte da Valve](https://help.steampowered.com/pt-br/faqs/view/65B4-2AA3-5F37-4227).

<a id="balenaetcher"></a>
## Opção 1 · balenaEtcher

**[Baixar para Windows, macOS ou Linux](https://etcher.balena.io/)** · [Versões oficiais no GitHub](https://github.com/balena-io/etcher/releases/latest)

1. Abra o Etcher e clique em **Flash from file**. Selecione o arquivo `.img.xz` diretamente.
2. Clique em **Select target**. Compare o modelo e a capacidade com os da unidade que você quer apagar.
3. Clique em **Flash!** e autorize a operação no sistema.
4. Aguarde a gravação e a validação. Se aparecer um aviso pedindo para formatar a unidade, **cancele**.

Com a validação concluída, siga para o [primeiro boot](#primeiro-boot).

<a id="linux"></a>
## Opção 2 · Terminal Linux

Use Bash, GNU Coreutils, util-linux e XZ Utils. A imagem é descompactada durante a gravação, sem criar um arquivo intermediário de 16 GB. Para substituir o disco que executa o Linux atual, inicialize primeiro por outra mídia.

### 1. Confira o arquivo e identifique o disco

Abra o terminal na pasta da imagem. O primeiro comando deve indicar `OK`. Se falhar, interrompa o processo.

```bash
md5sum -c SteamOS-3.10.3-Backup.img.xz.md5
lsblk -e 7 -o NAME,PATH,TYPE,TRAN,SIZE,LOG-SEC,MODEL,SERIAL,MOUNTPOINTS
```

Escolha a linha com `TYPE=disk` e `LOG-SEC=512`. Os nomes podem mudar a cada boot. Nunca escolha a unidade que contém `/`, `/boot`, `/home` em uso ou o próprio arquivo de backup.

| Tipo de destino | Disco inteiro para gravar | Exemplo de partição para desmontar |
| --- | --- | --- |
| USB ou SATA | `/dev/sdX` | `/dev/sdX1` |
| NVMe | `/dev/nvmeXnY` | `/dev/nvmeXnYp1` |

### 2. Desmonte as partições do destino

Feche os arquivos abertos na unidade. Substitua os exemplos pelos caminhos encontrados acima. Repita o comando de desmontagem para cada partição montada do destino. Se houver swap ativo, volumes criptografados abertos, RAID ou LVM em uso, pare e libere a unidade antes de prosseguir.

```bash
# Exemplo para uma partição USB montada
sudo umount /dev/sdX1
```

### 3. Grave e valide

Execute o bloco inteiro em **Bash** na pasta da imagem. Ele pede o caminho do disco, exibe os dados da unidade e solicita uma segunda confirmação. A leitura final verifica somente os bytes da imagem, antes da expansão no primeiro boot.

```bash
(
  set -euo pipefail
  imagem=SteamOS-3.10.3-Backup.img.xz
  bytes=16108224512
  esperado=58bbce1a48d21707b2acf1be06025198e2c36110bb12ea3d34084d57ebe9b52f

  printf '%s  %s\n' db737cfbdd67094fc65e04e2348d4ef1e7cdbee1e971268cc9f23456800acb8d "$imagem" | sha256sum -c -
  read -r -p 'Caminho do disco inteiro a apagar > ' disco
  [[ -b "$disco" && "$(lsblk -dnro TYPE "$disco")" == disk ]] || exit 1
  lsblk -o PATH,TYPE,SIZE,MODEL,SERIAL,MOUNTPOINTS "$disco"
  [[ "$(lsblk -dnro LOG-SEC "$disco")" == 512 ]] || exit 1
  [[ "$(lsblk -bdnro SIZE "$disco")" -ge "$bytes" ]] || exit 1
  montagens=$(lsblk -nro MOUNTPOINTS "$disco")
  if [[ -n "${montagens//[[:space:]]/}" ]]; then
    echo 'Disco em uso. Confira as montagens e o swap.'
    exit 1
  fi

  read -r -p "Digite APAGAR $disco para confirmar > " resposta
  [[ "$resposta" == "APAGAR $disco" ]] || exit 1
  sudo -v
  xz -dc -- "$imagem" | sudo dd of="$disco" bs=4M iflag=fullblock conv=fsync,nocreat status=progress

  echo 'Conferindo os dados gravados…'
  obtido=$(sudo head -c "$bytes" "$disco" | sha256sum)
  if [[ "${obtido%% *}" != "$esperado" ]]; then
    echo 'Falha na validação. Não inicialize por esta unidade.'
    exit 1
  fi
  echo 'Gravação verificada. Pode desligar o computador.'
)
```

Se o bloco terminar sem a mensagem **Gravação verificada**, confira o caminho, a capacidade, o tamanho do setor e as mensagens do terminal antes de tentar novamente.

## Primeiro boot

1. Desligue o computador. Desconecte o disco de origem e outras cópias do backup, pois compartilham os mesmos identificadores de partição.
2. Abra o menu de boot do firmware e selecione a entrada **UEFI** da unidade restaurada.
3. Aguarde a expansão automática da `/home` e a recriação do arquivo de troca de 1 GiB. Evite interromper essa etapa.
4. No terminal do SteamOS, use `df -h /home` para conferir o espaço e `swapon --show` para verificar a troca.

## Testes

A imagem contém oito partições. A `/home` começa com **4,125 GiB**. Nos testes em QEMU com UEFI, a partição e o sistema de arquivos ext4 cresceram juntos.

| Disco virtual | Tamanho final da partição `/home` | Swap recriado |
| --- | ---: | :---: |
| USB de 32 GB | 20,32 GB | Sim |
| NVMe de 128 GB | 116,32 GB | Sim |

O SHA-256 da imagem descompactada coincidiu com o da imagem testada. O Gamescope apresentou falhas na GPU virtual. A compatibilidade do modo de jogo depende do hardware. Os testes não incluíram uma gravação física pelo Etcher.

<details>
<summary><strong>Integridade e detalhes do backup</strong></summary>

- Sistema A · SteamOS 3.10.3
- Sistema B · SteamOS 3.9.10
- Partições · `esp`, `efi-A`, `efi-B`, `rootfs-A`, `rootfs-B`, `var-A`, `var-B`, `home`
- ext4 da cópia · journal de 128 MiB e reserva de blocos de 1%

**MD5 do arquivo compactado**

`e7bc8ab08f111433cee9e2306e4d545c`

**SHA-256 do arquivo compactado**

```text
db737cfbdd67094fc65e04e2348d4ef1e7cdbee1e971268cc9f23456800acb8d
```

**SHA-256 da imagem bruta**

```text
58bbce1a48d21707b2acf1be06025198e2c36110bb12ea3d34084d57ebe9b52f
```

</details>

