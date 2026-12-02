# Meow (Miau) - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 0)
* **Sistema Operacional:** Linux (Ubuntu)
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão com a rede do laboratório via OpenVPN e iniciar a instância alvo, o primeiro passo foi testar a conectividade com o host através de solicitações de eco ICMP:

```bash
ping -c 4 <IP_DO_ALVO>
```

Com o host ativo e respondendo, foi realizada uma varredura de portas e detecção de serviços utilizando o Nmap:

```bash
nmap -sV <IP_DO_ALVO>
```

### Resultado relevante:
* **`23/tcp open telnet`**: O serviço Telnet encontra-se ativo e exposto para conexões remotas em texto plano.

---

## 2. Exploração (Acesso Inicial)

O protocolo Telnet não utiliza criptografia e, em ambientes mal configurados, pode permitir autenticação com credenciais padrão ou sem senha. A conexão foi iniciada a partir do terminal:

```bash
telnet <IP_DO_ALVO> 23
```

Ao solicitar o nome de usuário (`Meow login:`), foi testado o usuário administrativo padrão **`root`**, deixando o campo da senha em branco. O sistema concedeu acesso imediato com privilégios máximos (`root@Meow:~#`).

---

## 3. Pós-Exploração e Captura da Flag

Já autenticado no diretório `/root` do servidor alvo, os arquivos locais foram listados e o conteúdo da bandeira foi extraído:

```bash
ls
cat flag.txt
```

* **Flag:** `flag{********************************}`

---

## 4. Mitigação

* **Desativar o Telnet:** Substituir o serviço Telnet pelo protocolo **SSH (Secure Shell)**, que garante comunicação criptografada.
* **Política de Autenticação:** Bloquear o login remoto direto do usuário `root` e exigir senhas fortes ou autenticação baseada em chaves criptográficas.
