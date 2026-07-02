# 🌐 Configuração de Roteador Sem Fio e Clientes - Cisco Packet Tracer

## 📝 Descrição do Projeto
Este repositório contém uma simulação prática desenvolvida no **Cisco Packet Tracer**. O objetivo do laboratório é projetar e configurar do zero uma infraestrutura de rede doméstica, estabelecendo a comunicação entre a rede do provedor de serviços (ISP) e os dispositivos finais locais (cabeados e sem fio).

## 🎯 Objetivos da Simulação
A atividade foi dividida em três etapas principais:

1. **Conexão Física dos Dispositivos (Camada 1):**
   - Conexão do serviço de Internet e Vídeo via cabeamento coaxial usando divisores (Splitters).
   - Interligação do Cable Modem ao roteador sem fio doméstico.
   - Conexão de computadores de mesa (PCs) ao switch integrado do roteador via cabos UTP (Ethernet).

2. **Configuração do Roteador Sem Fio:**
   - Acesso e configuração via interface gráfica (GUI) baseada em web.
   - Limitação do escopo de IP do servidor DHCP.
   - Configuração de credenciais de administração e práticas de segurança.
   - Habilitação da rede Wi-Fi (2.4 GHz) com definição de SSID personalizado.
   - Implementação de segurança **WPA2 Personal** com chave pré-compartilhada (PSK).

3. **Configuração de Endereçamento IP e Testes de Conectividade:**
   - Configuração de clientes cabeados (PCs) e sem fio (Laptops) para obtenção automática de IP via **DHCP**.
   - Verificação de Gateway Padrão.
   - Teste de conectividade fim-a-fim acessando um servidor web externo (`skillsforall.srv`).

## 🛠️ Tecnologias e Protocolos Abordados
* **Infraestrutura:** Cabeamento Coaxial, Cabeamento Ethernet (Straight-Through), Cable Modem, Access Point/Wireless Router.
* **Protocolos:** IPv4, DHCP, HTTP.
* **Segurança:** WPA2 Personal (AES), Gerenciamento de SSID, Controle de Acesso Administrativo.

## 🚀 Como Executar esta Simulação
1. Certifique-se de ter o [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) instalado na sua máquina.
2. Faça o clone deste repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git](https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git)
