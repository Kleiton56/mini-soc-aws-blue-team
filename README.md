# mini-soc-aws-blue-team
• Laboratório prático de Segurança Defensiva (Blue Team / SOC) na AWS com detecção e bloqueio automático de ataques SSH.

🛡️ Mini-SOC na Nuvem (AWS): Detecção e Bloqueio Ativo de Força Bruta SSH

Projeto prático de Segurança Defensiva (Blue Team / SOC Nível 1) desenvolvido em ambiente de nuvem (AWS EC2 - Ubuntu Linux), com foco em análise de logs de autenticação, engenharia de detecção (Regex), automação de relatórios e resposta automatizada a incidentes (IPS).

🎯 Objetivo do Projeto

Simular um cenário corporativo real onde um servidor Linux exposto na internet sofre tentativas de acesso não autorizado via SSH (Brute Force), implementando mecanismos para:
1. Monitorar eventos de autenticação em tempo real (systemd journal / rsyslog).
2. Detectar padrões de ataque por meio de regras customizadas de expressão regular (Regex).
3. Mitigar automaticamente a ameaça bloqueando o endereço IP malicioso no firewall antes que o invasor obtenha acesso.
4. Automatizar a triagem inicial de alertas por meio de um script de monitoramento em Bash.

🛠️ Tecnologias e Ferramentas Utilizadas

• Cloud Computing: AWS EC2 (Instância Ubuntu Server) & AWS Budgets (Governança e controle de custos).
• Segurança & Defesa (IDS/IPS): Fail2Ban (Prevenção de Intrusão) e Auditd (Auditoria de sistema).
• Sistema Operacional & Automação: Linux (Ubuntu), Bash Scripting, Expressões Regulares (Regex) e análise de logs com journalctl.

⚙️ Arquitetura e Implementação


1. Hardening e Política de Bloqueio (/etc/fail2ban/jail.local)

Configuração de política restritiva para mitigar tentativas repetidas de autenticação:
• Limite de tentativas (maxretry): 3 falhas consecutivas.
• Janela de tempo (findtime): 600 segundos (10 minutos).
• Tempo de banimento (bantime): 600 segundos (10 minutos).

2. Engenharia de Detecção (Tuning de Filtro Customizado)

Durante os testes em ambiente Ubuntu moderno, identificou-se que o daemon SSH registra eventos sob o processo sshd-session. Foi desenvolvido um filtro dedicado (/etc/fail2ban/filter.d/sshd-modern.conf) para garantir a captura precisa das tentativas de enumeração de usuários inválidos e falhas de senha:
ini
[Definition]
failregex = ^.*Invalid user .* from <HOST> port \d+.*$
            ^.*Failed password for .* from <HOST> port \d+.*$
ignoreregex =

3. Script de Triagem Rápida (painel-soc.sh)

Desenvolvimento de script em Bash para consolidar o status do IPS e os últimos eventos suspeitos nos logs do sistema:
bash
#!/bin/bash
echo "=================================================="
echo "       RELATÓRIO DE MONITORAMENTO - MINI-SOC      "
echo "=================================================="
echo "Data da Análise: $(date)"
echo "Servidor Monitorado: $(hostname)"
echo ""
echo "[+] Status do Sistema de Prevenção (Fail2Ban):"
sudo fail2ban-client status sshd | grep -E "Currently failed|Total failed|Currently banned|Banned IP list"
echo ""
echo "[+] Últimas Tentativas de Acesso Suspeitas (Logs SSH):"
sudo journalctl -u ssh | grep -iE "Failed|Invalid user|Connection closed" | tail -n 5
echo "=================================================="

📊 Evidência de Execução e Resposta ao Incidente

Após simular um ataque controlado de força bruta contra um usuário inexistente (admin), o sistema identificou as 5 tentativas consecutivas, aplicou a regra de mitigação e bloqueou automaticamente o IP atacante:

<img width="1650" height="552" alt="image" src="https://github.com/user-attachments/assets/e4d02dae-b3b4-4701-ac89-dc13c7159fdb" />

📚 Principais Aprendizados

• Análise de Logs & Investigação: Identificação de indicadores de comprometimento (IoCs) e tentativas de brute force em serviços SSH.
• Troubleshooting & Detection Engineering: Ajuste fino de regras de detecção quando os padrões nativos não correspondem ao formato atual dos logs do sistema operacional.
• Resposta Automatizada (SOAR/IPS): Redução do tempo de resposta a incidentes por meio do bloqueio automático na camada de rede.
