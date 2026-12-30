<div align="center">

# Easy SteamOS Preview

**SteamOS** · UEFI x86-64 · GPT · Sistemas A/B

Restaure o SteamOS em um SSD ou em uma unidade USB. No primeiro boot, o sistema amplia a partição de dados para ocupar o espaço disponível.

[Baixar a imagem](#download) · [Unir e validar](#unir) · [Gravar com Etcher](#balenaetcher) · [Gravar pelo terminal](#linux) · [Primeiro boot](#primeiro-boot)

</div>

> [!CAUTION]
> **A gravação apaga todas as partições do disco escolhido.** Salve os dados antes de começar. Desconecte unidades desnecessárias e confira o modelo, o número de série e a capacidade do destino.

<a id="download"></a>
## Baixar a imagem de restauração

1. Abra as [Releases do projeto](https://github.com/sandersouza/easy-steamos-preview/releases). Consulte nas notas da versão escolhida a capacidade do disco, os requisitos de hardware, os tamanhos e as somas de verificação.
2. Em **Assets**, baixe todas as partes numeradas e o arquivo `.img.xz.md5` correspondente. Os pacotes de código-fonte não incluem a imagem.
3. Guarde os arquivos de uma única release em uma pasta vazia e preserve os nomes originais. Use outra unidade que não seja o destino da gravação.

Reserve pelo menos o dobro do tamanho compactado para armazenar as partes e o arquivo reunido. Use um sistema de arquivos que comporte a imagem final, como ext4, NTFS, exFAT ou APFS.

<a id="unir"></a>
## Unir as partes e validar o MD5

Abra o terminal na pasta dos downloads. Execute apenas o bloco do seu sistema. Os comandos identificam a imagem pelo nome do único arquivo `.img.xz.md5` e unem as partes em ordem numérica. O arquivo de verificação fica separado.

### Linux · Bash

```bash
(
  set -eC
  set -- ./*.img.xz.md5
  [[ $# == 1 && -f "$1" ]] || { echo 'Use uma pasta com um único arquivo MD5.'; exit 1; }
  img=${1%.md5}
  cat "$img".[0-9][0-9][0-9] > "$img"
  atual=$(md5sum "$img")
  [[ "${atual%% *}" == "$(awk 'NR==1 {print $1}' "$1")" ]] || { echo 'MD5 divergente. Pare.'; exit 1; }
  echo "MD5 OK — $atual"
)
```

### Windows · PowerShell

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $somas = @(Get-ChildItem -File -Filter '*.img.xz.md5')
    if ($somas.Count -ne 1) { throw 'Use uma pasta com um único arquivo MD5.' }
    $img = $somas[0].BaseName
    $md5 = ((Get-Content -LiteralPath $somas[0].FullName -Raw) -split '\s+')[0]
    $partes = @(Get-ChildItem -File | Where-Object {
        $_.Name -match ('^' + [regex]::Escape($img) + '\.[0-9]{3}$')
    } | Sort-Object Name)
    if (!$partes.Count) { throw 'Nenhuma parte encontrada.' }
    $destino = [IO.File]::Open((Join-Path $PWD.Path $img), 'CreateNew', 'Write')
    try {
        foreach ($parte in $partes) {
            $origem = $parte.OpenRead()
            try { $origem.CopyTo($destino) } finally { $origem.Dispose() }
        }
    } finally { $destino.Dispose() }
    $atual = (Get-FileHash -LiteralPath $img -Algorithm MD5).Hash
    if ($atual -ne $md5) { throw 'MD5 divergente. Não grave a imagem.' }
    "MD5 OK — $atual"
}
```

### macOS · Zsh

```zsh
(
  set -eC
  set -- ./*.img.xz.md5
  [[ $# == 1 && -f "$1" ]] || { echo 'Use uma pasta com um único arquivo MD5.'; exit 1; }
  img=${1%.md5}
  cat "$img".[0-9][0-9][0-9] > "$img"
  esperado=$(awk 'NR==1 {print $1}' "$img.md5")
  atual=$(md5 -q "$img")
  [[ "$atual" == "$esperado" ]] || { echo "MD5 divergente. Não grave a imagem."; exit 1; }
  echo "MD5 OK — $atual"
)
```

### Antes de gravar

Só prossiga se aparecer **MD5 OK** e o valor coincidir com o publicado nas notas da release. Confira também o tamanho do arquivo `.img.xz` reunido.

> [!IMPORTANT]
> **Se a validação falhar, pare.** Confira os nomes e tamanhos das partes, baixe novamente as que estiverem incorretas e mova a imagem incompleta para outra pasta antes de repetir a união. Os comandos evitam sobrescrever uma imagem existente.

Com o MD5 confirmado, use **somente o arquivo final `.img.xz`** no [Etcher](#balenaetcher) ou no [terminal Linux](#linux). Mantenha a imagem compactada. Nunca grave as partes individualmente.

## Requisitos para gravação

| Item | O que você precisa |
| --- | --- |
| Imagem | Arquivo `.img.xz` reunido e verificado |
| Destino | Capacidade indicada nas notas da release · setores lógicos de 512 bytes |
| Computador | Firmware UEFI x86-64 e hardware compatível com o SteamOS |
| Verificação | Arquivo `.md5` disponível nos [artefatos da release](#download) |

> [!NOTE]
> O backup preserva os arquivos da instalação de origem. Revise contas, credenciais e dados pessoais antes de compartilhar a imagem. Para obter a mídia oficial, consulte o [suporte da Valve](https://help.steampowered.com/pt-br/faqs/view/65B4-2AA3-5F37-4227).

<a id="balenaetcher"></a>
## Opção 1 · balenaEtcher

**[Baixar para Windows, macOS ou Linux](https://etcher.balena.io/)** · [Versões oficiais no GitHub](https://github.com/balena-io/etcher/releases/latest)

1. Abra o Etcher e clique em **Flash from file**. Selecione o arquivo `.img.xz` após [unir as partes e validar o MD5](#unir).
2. Clique em **Select target**. Compare o modelo e a capacidade com os da unidade que você quer apagar.
3. Clique em **Flash!** e autorize a operação no sistema.
4. Aguarde a gravação e a validação. Se aparecer um aviso pedindo para formatar a unidade, **cancele**.

Com a validação concluída, siga para o [primeiro boot](#primeiro-boot).

<a id="linux"></a>
## Opção 2 · Terminal Linux

Use Bash, GNU Coreutils, util-linux e XZ Utils. A imagem é descompactada durante a gravação, sem criar um arquivo intermediário descompactado. Para substituir o disco que executa o Linux atual, inicialize primeiro por outra mídia.

### 1. Confira o arquivo e identifique o disco

Após [validar o MD5](#unir), liste os discos conectados.

```bash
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

Execute o bloco inteiro em **Bash** na pasta da imagem. Tenha em mãos o **SHA-256 da imagem bruta** publicado nas notas da release. O bloco calcula o tamanho descompactado, pede o caminho do disco, exibe os dados da unidade e solicita uma segunda confirmação. A leitura final verifica somente os bytes da imagem, antes da expansão no primeiro boot.

```bash
(
  set -euo pipefail
  set -- ./*.img.xz
  [[ $# == 1 && -f "$1" ]] || { echo 'Use uma única imagem reunida.'; exit 1; }
  imagem=$1
  atual=$(md5sum "$imagem")
  [[ "${atual%% *}" == "$(awk 'NR==1 {print $1}' "$imagem.md5")" ]] || { echo 'MD5 divergente.'; exit 1; }
  bytes=$(xz --robot --list "$imagem" | awk '$1=="totals" {print $5}')
  [[ "$bytes" =~ ^[1-9][0-9]*$ ]] || exit 1
  read -r -p 'SHA-256 da imagem bruta (.img) > ' esperado
  [[ "$esperado" =~ ^[a-fA-F0-9]{64}$ ]] || exit 1
  esperado=${esperado,,}
  original=$(xz -dc -- "$imagem" | sha256sum)
  [[ "${original%% *}" == "$esperado" ]] || { echo 'SHA-256 divergente. Gravação cancelada.'; exit 1; }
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
3. Aguarde a expansão automática da `/home` e a recriação do arquivo de troca. Evite interromper essa etapa.
4. No terminal do SteamOS, use `df -h /home` para conferir o espaço e `swapon --show` para verificar a troca.
