---
name: network-diagnosis
description: Roteiro de diagnóstico de rede e fibra óptica para provedor de internet e para o conteúdo do Ping Perfeito. Use ao analisar lentidão, ping alto, perda de pacotes ou falha de link.
---

# Network Diagnosis

## Antes de concluir qualquer coisa
Coletar os fatos: quem é afetado (um cliente, um bairro, um link), desde quando, o que mudou, e se é intermitente ou constante. Diagnóstico sem esse recorte vira chute.

## Roteiro básico
1. **Ping contínuo** para o gateway e para um destino externo: medir latência média, variação (jitter) e perda de pacotes. Perda no primeiro salto = problema local/última milha; perda só fora = rota ou upstream.
2. **Traceroute/mtr:** localizar em qual salto a latência sobe ou a perda começa. Comparar com o caminho esperado.
3. **Teste de velocidade** com cabo, direto no roteador/ONU, sem Wi-Fi no meio. Wi-Fi 2.4 GHz congestionado imita "internet lenta".
4. **Fibra:** nível de sinal óptico (RX/TX) dentro da faixa do equipamento, conector limpo, curvatura e emenda suspeitas, porta da OLT e alarmes. Sinal degradando aos poucos sugere fibra/conector, não configuração.
5. **Equipamento do cliente:** roteador antigo, porta negociando em 100 Mbps, cabo Cat5, firmware desatualizado, muitos dispositivos saturando o upload.
6. **Lado do provedor:** utilização do link de trânsito, filas no BNG/roteador de borda, rota assimétrica, DNS lento, CGNAT e porta esgotada em horário de pico.
7. **Horário:** problema só no pico da noite aponta capacidade/congestionamento; problema o dia todo aponta físico ou configuração.

## Documentar a ocorrência
Registrar: sintomas, testes feitos com números (ping, perda, sinal óptico), hipótese, ação tomada e resultado. Documentação clara facilita o escalonamento N1 → N2 → campo e evita repetir teste.

## Para conteúdo (Ping Perfeito)
Transformar o diagnóstico em guia prático: causa provável, teste que o usuário faz em casa, quando é problema do provedor e o que pedir no suporte. Sem prometer velocidade que o plano não entrega.
