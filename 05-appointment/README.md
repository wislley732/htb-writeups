# Appointment - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 1)
* **Sistema Operacional:** Linux
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão via OpenVPN e iniciar a máquina alvo, foi realizada uma varredura de portas com detecção de versões de serviços (`-sV`) usando o Nmap:

```bash
nmap -sV <IP_DO_ALVO>
```

**Resultado relevante:**
* `80/tcp open http`: Servidor web Apache hospedando uma página de login.

---

## 2. Enumeração e Exploração (SQL Injection)

Ao acessar `http://<IP_DO_ALVO>` pelo navegador, foi identificada uma tela de autenticação vulnerável a **SQL Injection** (classificada como **A03:2021-Injection** no OWASP Top 10).

Como a aplicação não sanitizava adequadamente a entrada do usuário antes de enviá-la ao banco de dados MySQL, foi possível manipular a consulta SQL utilizando o caractere de comentário `#` para ignorar a verificação de senha:

* **Username:** `admin'#`
* **Password:** `123` (qualquer valor)

---

## 3. Captura da Flag

Ao submeter o formulário com o payload `admin'#`, a autenticação como administrador foi realizada com sucesso sem a necessidade de conhecer a senha. A página seguinte exibiu a mensagem de confirmação (`Congratulations`) contendo a flag para conclusão da máquina.
