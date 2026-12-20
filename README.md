# Análise de Ameaças e Defesa: Ransomware e Keylogger

> **Aviso Legal:** Este repositório tem finalidade exclusivamente educacional, documentando conceitos teóricos, fluxos de funcionamento e medidas de mitigação contra malwares em ambiente controlado.

---

## Objetivo do Projeto

Documentar o funcionamento conceitual de **Ransomware** e **Keylogger**, identificar os vetores de ataque e falhas humanas que essas ameaças exploram e estruturar medidas práticas de detecção, prevenção e resposta a incidentes.

---

## 1. Ransomware: Funcionamento Conceitual

O ransomware é um tipo de malware projetado para bloquear o acesso a arquivos ou sistemas — geralmente por meio de criptografia — e exigir um pagamento (resgate) para a liberação da chave de descriptografia.

### Fluxo típico de atuação
1. **Infecção inicial:** Geralmente ocorre via phishing (anexos maliciosos ou links comprometidos), exploração de vulnerabilidades em serviços expostos ou credenciais fracas em acessos remotos (como RDP).
2. **Descoberta e enumeração:** O malware mapeia diretórios locais e compartilhamentos de rede em busca de extensões de alto valor (documentos, bancos de dados, planilhas e backups).
3. **Criptografia:** Utiliza algoritmos simétricos (como AES/Fernet) para criptografar rapidamente os arquivos e, em variantes reais, criptografia assimétrica (como RSA) para proteger a própria chave simétrica.
4. **Nota de resgate:** Gera um arquivo de texto ou altera o papel de parede informando o ocorrido e as instruções para contato/pagamento.

### Indicadores de comportamento (IoCs)
* Alto volume de leitura, escrita e renomeação de arquivos em curto intervalo de tempo.
* Criação de arquivos de instrução de resgate em múltiplos diretórios.
* Tentativas de exclusão de cópias de sombra (*Volume Shadow Copies*) ou desativação de serviços de backup.

---

## 2. Keylogger: Funcionamento Conceitual

O keylogger é uma ferramenta ou malware focado na captura silenciosa das teclas pressionadas pelo usuário com o objetivo de coletar informações sensíveis, como credenciais, dados bancários e mensagens privadas.

### Fluxo típico de atuação
1. **Execução e persistência:** O programa é executado em segundo plano e, em cenários maliciosos, tenta se manter ativo após a reinicialização do sistema (ex.: pastas de inicialização ou tarefas agendadas).
2. **Captura de eventos:** Intercepta entradas do teclado em nível de sistema operacional (APIs/hooks de entrada) e armazena os dados em arquivos locais ou em memória.
3. **Exfiltração:** Envia os registros periodicamente para um servidor externo controlado pelo atacante — seja via e-mail (SMTP), requisições HTTP ou webhooks.

### Indicadores de comportamento (IoCs)
* Processos desconhecidos monitorando eventos de entrada do sistema.
* Criação recorrente de arquivos de log ocultos ou com nomes genéricos.
* Conexões de saída suspeitas e periódicas em portas de e-mail (ex.: 465, 587) ou para domínios não reconhecidos.

---

## 3. Estratégias de Defesa, Detecção e Mitigação

| Camada de Defesa | Medidas Práticas |
| :--- | :--- |
| **Backup (Regra 3-2-1)** | Manter 3 cópias dos dados, em 2 mídias diferentes, com 1 cópia *offline* (desconectada da rede) ou imutável para impedir que o ransomware criptografe os backups. |
| **Antivírus e EDR** | Utilizar soluções com detecção comportamental (*heurística*) capazes de identificar e encerrar processos que criptografam arquivos em massa ou realizam *hooking* de teclado. |
| **Firewall e Rede** | Aplicar segmentação de rede, bloquear tráfego de saída não autorizado (*egress filtering*) e restringir portas administrativas (RDP, SMB, SMTP externo). |
| **Sandboxing** | Executar arquivos e anexos suspeitos em ambientes isolados (VMs ou sandboxes) antes de abri-los em máquinas de produção. |
| **Autenticação e Privilégio** | Adotar o princípio do menor privilégio (usuários sem permissão de administrador no dia a dia) e habilitar autenticação multifator (MFA) para mitigar o impacto de credenciais vazadas por keyloggers. |
| **Atualizações (Patching)** | Manter sistema operacional, navegadores e softwares atualizados para corrigir vulnerabilidades exploradas na entrega de malwares. |
| **Conscientização** | Treinar usuários para reconhecer tentativas de phishing, evitar downloads de fontes não confiáveis e verificar extensões de arquivos antes da execução. |

---

## 4. Conclusão e Aprendizados

O estudo de ransomware e keyloggers deixa claro que a segurança da informação não depende de uma única barreira, mas de **defesa em profundidade**. Combinar controles técnicos (EDR, firewall, backups offline e menor privilégio) com conscientização do usuário reduz drasticamente a superfície de ataque e o impacto em caso de incidente.