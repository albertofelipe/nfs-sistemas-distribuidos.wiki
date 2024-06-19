4. Cliente

## Introdução

Bem-vindo à seção de configurações do lado do cliente do nosso projeto. Nesta página, você encontrará todas as informações necessárias para configurar a parte do usuário. Detalharemos os passos para a instalação e configuração do nosso serviço NFS, garantindo uma interação intuitiva e eficiente com a aplicação. Explore cada seção e utilize os recursos disponíveis para facilitar o processo de configuração do seu ambiente cliente.

## 4.1 Instalação

```bash
sudo
apt-get install nfs-common
```

## 3.2 Criando diretórios

1. Criação do diretório "intranet".

```bash
sudo mkdir /media/intranet
```

## 3.3 Configuração do serviço

1. Edição do arquivo de montagem das tabelas de partição do linux

```bash
nano /etc/fstab
```

2. Deve-se adicionar o link para o nosso servidor:

```bash
ip-servidor:/intranet /media/intranet nfs rw 0 0
```

**Detalhamento do comando:**

- **`ip-servidor`** - O endereço IP do servidor onde o sistema de arquivos NFS está localizado. Pode ser substituído pelo nome de host do servidor.
- **`/intranet`** - O diretório no servidor que está sendo compartilhado via NFS.

- **`/media/intranet`** - O ponto de montagem no sistema cliente onde o diretório compartilhado (`/intranet` no servidor) será acessível. Neste caso, o diretório será montado em `/media/intranet` no cliente.

- **`nfs`** - Especifica que o tipo de sistema de arquivos a ser montado é NFS (Network File System).

- **`rw`** - Indica que o sistema de arquivos será montado com permissões de leitura e escrita (read/write).

- **`0`** - Este campo é utilizado pelo comando `dump` para determinar se o sistema de arquivos deve ser despejado (dumped) para backup. `0` significa que o sistema de arquivos não será incluído no dump.

- **`0`** - Este campo é utilizado pelo comando `fsck` para determinar a ordem em que os sistemas de arquivos devem ser verificados durante a inicialização. `0` significa que o sistema de arquivos não será verificado.


3. Montando nosso diretório:

- O comando "montará o diretório de compartilhamento do servidor no cliente" significa que estamos conectando um diretório compartilhado do servidor ao sistema de arquivos do cliente. Essencialmente, estamos criando um ponto de acesso no cliente que permite visualizar, acessar e manipular arquivos e diretórios armazenados no servidor como se eles estivessem localmente no cliente.

```bash
mount ip-servidor:/intranet /media/intranet
```
