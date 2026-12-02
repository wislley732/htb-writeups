# Sequel - Hack The Box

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
* `3306/tcp open mysql`: Serviço de banco de dados MariaDB/MySQL exposto na rede.

---

## 2. Enumeração e Acesso ao Banco de Dados

Para testar se a instância do MariaDB permitia login com o usuário padrão (`root`) sem senha, foi utilizado o cliente de linha de comando `mysql` especificando o host (`-h`), o usuário (`-u`) e a flag `--skip-ssl`:

```bash
mysql -h <IP_DO_ALVO> -u root --skip-ssl
```

O acesso foi concedido sem solicitação de senha, abrindo o shell interativo do MariaDB (`MariaDB [(none)]>`).

---

## 3. Exploração e Captura da Flag

Dentro do MariaDB, os bancos de dados disponíveis foram listados com o comando:

```sql
SHOW DATABASES;
```

Além dos bancos padrão (`information_schema`, `mysql` e `performance_schema`), foi identificado o banco exclusivo **`htb`**. Em seguida, o banco foi selecionado e suas tabelas foram enumeradas:

```sql
USE htb;
SHOW TABLES;
```

Com a tabela `config` identificada, todo o seu conteúdo foi extraído usando o curinga `*`:

```sql
SELECT * FROM config;
```

A consulta retornou a entrada `flag` contendo o valor necessário para a conclusão da máquina.
