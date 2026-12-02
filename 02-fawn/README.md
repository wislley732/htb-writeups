# Fawn (Fulvo) - Hack The Box

* **Plataforma:** Hack The Box (Starting Point - Tier 0)
* **Sistema Operacional:** Unix / Linux
* **Dificuldade:** Muito Fácil

---

## 1. Reconhecimento e Conectividade

Após estabelecer a conexão com a rede do laboratório via OpenVPN e iniciar a instância alvo, foi realizada uma varredura de portas e detecção de versões de serviços utilizando o Nmap:

```bash
nmap -sV <IP_DO_ALVO>
