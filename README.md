# Simulacao de Ataques de Forca Bruta com Kali Linux e Medusa

Projeto desenvolvido como parte do desafio pratico da **DIO**, com o objetivo de documentar cenarios de testes de seguranca ofensiva em ambiente controlado, compreendendo ataques de forca bruta e *password spraying*, alem de propor medidas praticas de mitigacao.

> **Aviso Legal:** Todas as tecnicas e comandos documentados aqui tem finalidade exclusivamente educacional e devem ser executados apenas em laboratorios isolados e autorizados.

---

## Objetivos
- Compreender o funcionamento de ataques de forca bruta em diferentes servicos (**FTP**, **Web** e **SMB**).
- Utilizar o **Medusa** no **Kali Linux** para auditoria de senhas em ambiente controlado.
- Reconhecer vulnerabilidades associadas a credenciais fracas e propor medidas de mitigacao.

---

## Arquitetura do Laboratorio
Para garantir isolamento total da rede real, o ambiente e estruturado com duas maquinas virtuais no **VirtualBox**:

| Maquina Virtual | Sistema | Funcao | Rede |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Enumeracao e execucao dos testes (Nmap, Medusa) | Host-Only (Rede Interna) |
| **Alvo** | Metasploitable 2 (com DVWA) | Ambiente intencionalmente vulneravel | Host-Only (Rede Interna) |

### Descoberta do alvo (Enumeracao)
Identificacao da faixa de rede local e varredura de hosts ativos e servicos abertos:
```bash
# Verificar IP da interface do Kali Linux
ip a

# Descobrir o IP do Metasploitable 2 na rede Host-Only
sudo nmap -sn 192.168.56.0/24

# Enumerar portas e servicos abertos no alvo
nmap -sV -p 21,80,445 <IP_ALVO>