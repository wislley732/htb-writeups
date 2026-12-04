# Crocodile - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 1)
* **Sistema Operacional:** Linux
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão via OpenVPN e iniciar a máquina alvo, foi realizada uma varredura de portas com detecção de versões de serviços (`-sV`) e execução de scripts padrão (`-sC`) utilizando o Nmap:

```bash
nmap -sC -sV <IP_DO_ALVO>
```

**Resultados relevantes:**
* `21/tcp open ftp`: Serviço `vsftpd 3.0.3` com login anônimo (`anonymous`) habilitado.
* `80/tcp open http`: Servidor web Apache rodando uma aplicação em PHP.

---

## 2. Enumeração do Serviço FTP

Com a permissão de acesso anônimo identificada pelo Nmap, foi realizada a conexão ao servidor FTP utilizando o usuário `anonymous`:

```bash
ftp <IP_DO_ALVO>
```

Ao listar os arquivos do diretório remoto com `ls`, foram encontrados dois arquivos contendo credenciais expostas, os quais foram transferidos para a máquina local com o comando `get`:

```text
get allowed.userlist
get allowed.userlist.passwd
exit
```

Para visualizar os usuários e suas respectivas senhas lado a lado no terminal, foi utilizado o comando `paste`:

```bash
paste allowed.userlist allowed.userlist.passwd
```

A análise revelou o usuário administrativo **`admin`** associado à sua senha correspondente na quarta linha dos arquivos.

---

## 3. Enumeração Web e Captura da Flag

Para localizar o painel de autenticação da aplicação web, foi realizada uma enumeração de diretórios e arquivos `.php` utilizando o **Gobuster**:

```bash
gobuster dir -u http://<IP_DO_ALVO> -w /usr/share/wordlists/dirb/common.txt -x php
```

A varredura identificou o arquivo **`/login.php`** (HTTP `200`). Ao acessar `http://<IP_DO_ALVO>/login.php` pelo navegador e realizar a autenticação com o usuário `admin` e a senha obtida no servidor FTP, o acesso ao painel administrativo foi concedido, exibindo a flag na tela.
