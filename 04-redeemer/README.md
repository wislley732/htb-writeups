# Redeemer - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 0)
* **Sistema Operacional:** Linux
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão via OpenVPN e iniciar a máquina alvo, foi realizada uma varredura completa de portas (`-p-`) com detecção de versões de serviços (`-sV`) usando o Nmap:

```bash
nmap -p- -sV <IP_DO_ALVO>
```

**Resultado relevante:**
* `6379/tcp open redis`: Redis key-value store (banco de dados em memória sem autenticação configurada).

---

## 2. Enumeração e Exploração (Acesso Inicial)

Com o serviço Redis exposto na porta 6379, foi utilizada a ferramenta `redis-cli` para conectar diretamente ao servidor sem necessidade de senha:

```bash
redis-cli -h <IP_DO_ALVO>
```

Uma vez conectado, foram obtidas as informações e estatísticas do servidor — incluindo a seção `Keyspace`, que indicou a presença de chaves armazenadas no banco de dados `db0`:

```bash
info
```

---

## 3. Captura da Flag

Ainda dentro do shell do `redis-cli`, o banco de dados de índice `0` foi selecionado, todas as chaves disponíveis foram listadas e o valor da chave `flag` foi extraído:

```bash
select 0
keys *
get flag
```

O comando `get flag` retornou diretamente a sequência de caracteres do sinalizador para conclusão da máquina.
