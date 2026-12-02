# Fawn (Fulvo) - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 0)
* **Sistema Operacional:** Unix / Linux
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão com a rede do laboratório via OpenVPN e iniciar a instância alvo, foi realizada uma varredura de portas e detecção de versões de serviços utilizando o Nmap:

```bash
nmap -sV <IP_DO_ALVO>
```

**Resultado relevante:**
* `21/tcp open ftp vsftpd 3.0.3`: O serviço FTP (File Transfer Protocol) encontra-se ativo e exposto na porta padrão, trafegando dados em texto plano.

---

## 2. Exploração (Acesso Inicial)

Servidores FTP mal configurados frequentemente permitem acesso anônimo (`anonymous`) sem necessidade de senha. A conexão foi iniciada pelo terminal:

```bash
ftp <IP_DO_ALVO>
```

Ao solicitar as credenciais, foi utilizado o usuário `anonymous` com o campo de senha em branco. O servidor retornou o código **`230 Login successful.`**, concedendo acesso direto ao diretório do FTP.

---

## 3. Pós-Exploração e Captura da Flag

Dentro da sessão interativa do FTP (`ftp>`), os arquivos foram listados e o arquivo da flag foi transferido para a máquina local:

```bash
ls
get flag.txt
exit
```

De volta ao terminal local, o conteúdo do arquivo foi lido para obter o sinalizador:

```bash
cat flag.txt
```
